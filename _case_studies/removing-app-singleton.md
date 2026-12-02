---
title: Removing a singleton that wasn't one
summary: Replacing reads of a global AppContext.shared with explicit dependencies, and finding out the "singleton" had been handing some callers a throwaway instance all along.
hero: /assets/images/di-overhaul/hero.svg
hero_alt: "Launch timeline: a placeholder AppContext exists until reset(loadData:) creates the configured one. Early reads of the placeholder are logged per call site. The configured context reaches screens through constructor injection in destination wrappers and long-lived services through configure(appContext:)."
role: Senior iOS Developer · RipeConcepts, Inc.
platforms: [iOS 17+]
stack: [Swift, SwiftUI, Dependency injection, Swift concurrency, XCTest]
order: 2.5
featured: false
---

<p class="muted"><em>Part 2 of 2. This builds on <a href="/case-studies/navigation-stack-migration/">Moving a retail app to NavigationStack</a>, whose destination wrappers became the place dependencies are injected from.</em></p>

**TL;DR.** The app had a global `AppContext.shared` that every layer reached into for its cart, lists, rewards and networking. Removing it looked like routine cleanup. But the "singleton" was a placeholder created at launch and replaced once remote config loaded, so anything that read it too early was holding a second, orphaned copy of app state. I moved the codebase to explicit dependencies in small, layer-by-layer changes and logged the remaining reads in production before deciding what to do with them. One change got the initialization order wrong, so I shipped it, reverted it and shipped it again. A few UIKit entry points are left, on purpose.

*Code on this page is rewritten from the production source, with names simplified and business details removed. The structure and decisions are real.*

## Context

After the [NavigationStack migration](/case-studies/navigation-stack-migration/), every screen was built inside a small destination wrapper that received an `AppContext` from the environment. For the first time, each screen had one place where it got its dependencies. But most of the code below that point still read `AppContext.shared` directly: views, controllers, managers, networking, logging and analytics.

The goals were testability (you can't swap in a mock for something a view reads from a global) and getting ready for Swift 6 strict concurrency, which rejects unprotected global mutable state. The project builds in Swift 5 mode with several upcoming Swift 6 features turned on, and the global was one of the things blocking the switch.

## The problem: the singleton wasn't single

<p class="code-label before">Before: a global that gets swapped out after launch</p>

```swift
final class AppContext: ObservableObject {
  /// Created the first time anything touches it, long before remote config has loaded.
  static var shared = AppContext.make(loadData: false)

  /// Called once launch has fetched remote config and the storefront is known.
  static func reset(loadData: Bool) -> AppContext {
    let context = AppContext.make(loadData: loadData)
    shared = context
    return context
  }
}
```

`reset` replaces the instance. Code that reads `AppContext.shared` each time it needs it is fine. Code that reads it once and keeps the result isn't, and Swift makes that easy to do by accident:

```swift
struct RecommendationsGrid: View {
  init(controller: RecommendationsController,
       // Evaluated wherever and whenever the view is built. Usually after reset. Not always.
       listsController: ListsController = AppContext.shared.listsController) { … }
}
```

A default argument that reads a global hides two things from the caller: that the dependency exists, and which instance they'll get. Anything that captured the placeholder kept updating a cart, lists and rewards that the rest of the app never looked at. Nothing crashed, and the changes were silently lost.

## Constraints

1. **Feature work didn't stop.** Two-week releases kept going, so every step had to be mergeable on its own, without a long-lived branch.
2. **Reviewable diffs.** The change cut across the whole codebase, so each PR covered one layer.
3. **Some objects live as long as the app.** Deep-link routing, push notification handling and the login service exist before any screen and are called from the app delegate and system callbacks, so they can't get dependencies through a view's initializer.
4. **The launch order was fixed.** Remote config has to load before the real context can be built, and changing that was out of scope.

## The approach: outside in, one layer per PR

| Step | Layer | Notes |
|---|---|---|
| 1 | Straightforward view call sites | Prove the pattern |
| 2 | Destination wrappers, network controller | Wrappers become the composition root |
| 3 | Daily deals, reviews, cart | Each screen gets its own network controller so loading spinners stop leaking between screens |
| 4 | Remaining feature views | Fixed the favorites regression (decision 2) |
| 5 | Controllers, managers, networking, logging, analytics | `configure` methods for cart and Apple Pay managers |
| 6 | **Revert:** login service dependency capture | See *The revert* below |
| 7 | Cart manager fix | Removed a duplicate cart refresh in the rewards-membership flow |
| 8 | Deep links, push notifications, instrumentation | Production logging of early reads, plus guarded late binding |
| 9 | Login and push notifications, properly | `configure(appContext:)` with a regression test |
| 10 | App extensions | Same pattern, applied last |

Starting at the views meant each PR moved one layer further from the UI. By the time I reached the managers, every caller above them already passed dependencies explicitly, so a manager's new initializer parameter had something to receive.

## Key decisions and tradeoffs

<div class="decision" markdown="1">

### 1. Measure the remaining reads before removing them

**Problem:** after the first several layers, the obvious call sites were gone. The rest ran at launch, from system callbacks, or on paths QA rarely hits, and I couldn't tell from the code which ones ever got the placeholder.

**Chose:** have the accessor tell me. The configured instance is marked, and any read that gets the placeholder is logged to production monitoring once per call site:

<p class="code-label after">After: the global logs reads of the placeholder</p>

```swift
private static nonisolated(unsafe) var _shared = AppContext.make(loadData: false)
fileprivate(set) var isConfigured = false

static var shared: AppContext {
  let context = _shared
  if !context.isConfigured {
    logUnconfiguredAccess()
  }
  return context
}

@inline(never)
private static func logUnconfiguredAccess() {
  // Return addresses are stable within a launch and far cheaper than symbolicating.
  let callerAddress = Thread.callStackReturnAddresses.dropFirst(2).first?.uintValue ?? 0
  let isNewCallSite = lock.withLock { loggedCallSites.insert(callerAddress).inserted }
  guard isNewCallSite else { return }

  // Only symbolicate the first time a given call site is seen.
  let callSite = Thread.callStackSymbols.dropFirst(2).first ?? "unknown"
  Logger.shared.warning(.appContextAccessedBeforeConfiguration, source: callSite)
}
```

**Why:** it turned "remove every reference" into a ranked list. Call sites that never logged could wait, and the ones that did went first. It also catches new code that brings the problem back.

**Cost:** unconfigured reads take a lock and a stack walk (configured reads only check a `Bool`), and the backing store is marked `nonisolated(unsafe)`, which is accurate. Deduplicating on raw return addresses and only symbolicating new ones keeps the cost low.

</div>

<div class="decision" markdown="1">

### 2. Required dependencies, not optional ones

**Regression:** the heart (favorite) button disappeared from recommendation grids and dynamic content rows. Partway through the migration, several views took the lists controller as an optional:

<p class="code-label before">Before: the compiler can't tell you a caller forgot</p>

```swift
struct RecommendationsGrid: View {
  let listsController: ListsController?

  init(controller: RecommendationsController, listsController: ListsController? = nil) { … }

  var body: some View {
    // …
    if let listsController {
      FavoriteButton(product: product, listsController: listsController)
    }
  }
}
```

Call sites that didn't pass it still compiled, and the button just didn't show. Nothing crashed or logged.

**Chose:** dependencies are non-optional with no default. The destination wrapper supplies them, and every intermediate view passes them on:

<p class="code-label after">After: forgetting it is a build error</p>

```swift
struct RecommendationsGrid: View {
  let listsController: ListsController

  init(controller: RecommendationsController, listsController: ListsController) { … }
}

// The destination wrapper is the only place that knows where it comes from
RecommendationsGrid(controller: controller, listsController: appContext.listsController)
```

**Cost:** more parameters on views that only pass them along. That's an acceptable tradeoff: a long initializer shows up in review, while a missing button only shows up if someone notices.

</div>

<div class="decision" markdown="1">

### 3. A `configure` step for objects created before any screen

**Problem:** the deep-link manager is a static type, and the login service is an `actor` exposed as `static let shared`. Both exist before the configured context does, and I don't control when they're created, so initializer injection doesn't work.

**Chose:** an explicit `configure(appContext:)` step, called once from launch right after the context is built, with a guard at every use:

```swift
// Launch, after remote config: build the context once, then hand it out.
let appContext = AppContext.reset(loadData: true)
CartManager.shared.configure(couponWallet: appContext.couponWallet, cart: appContext.cart)
DeepLinkManager.configure(appContext: appContext)
await LoginService.shared.configure(appContext: appContext)
PushNotificationService.configure(appContext: appContext)
```

```swift
private static func requireAppContext(caller: String = #function) -> AppContext? {
  guard let appContext else {
    // A deep link arriving before launch finishes is a real case; log it, don't crash.
    Logger.shared.error(.deepLinkDependencyMissing, source: caller)
    return nil
  }
  #if DEBUG
  // Catches the original bug class: holding a context that reset() has since replaced.
  assert(appContext === AppContext.shared || !AppContext.shared.isConfigured,
         "Stale AppContext. Call configure(appContext:) after reset.")
  #endif
  return appContext
}
```

**Why:** the order is written out in one place at launch, instead of depending on when a default argument happened to run. A missing dependency gets logged instead of silently falling back to the placeholder.

**Cost:** these types only work after a call the compiler doesn't enforce. The guard and debug assert reduce the risk but don't remove it (see *What I'd do differently*).

</div>

<div class="decision" markdown="1">

### 4. Leave the last few reads on purpose

**Chose:** stop at the last few call sites, in the scene delegate and a UIKit navigation bar protocol extension.

**Why:** both are UIKit entry points with no initializer I own and no view above them to inject from. Removing them meant another `configure` step for a protocol extension or restructuring scene setup, and both were riskier than the problem. The logging from decision 1 covers them, so if either reads the placeholder in production, it shows up in monitoring.

**Cost:** the global still exists, so it still blocks Swift 6. I documented that instead of calling the job finished.

</div>

## The revert

While moving the controllers and managers, I gave the login service initializer injection, the same approach that had worked for the views, except that I let default arguments read the global:

<p class="code-label before">Shipped, then reverted</p>

```swift
actor LoginService {
  static let shared = LoginService(networkController: NetworkController())

  private let cart: CartDataController
  private let lists: ListsController
  private let rewards: RewardsController

  init(networkController: NetworkController,
       cart: CartDataController = AppContext.shared.cart,
       lists: ListsController = AppContext.shared.lists,
       rewards: RewardsController = AppContext.shared.rewards) { … }

  func logout() async {
    cart.cart = nil
    lists.reset()
    rewards.memberDetails = nil
  }
}
```

It looks right. But `static let shared` is created on first access, and that can happen before `reset`. When it did, the default arguments captured the placeholder's controllers. Logout then cleared a cart, lists and rewards profile that no screen showed, and the user's real ones stayed on screen after signing out.

**What I did, in order:**

1. **Reverted** back to reading the global each time. It was ugly but correct, and it got login and logout, which touch user data, back to a known good state first.
2. **Added the logging** (decision 1) to see which other call sites had the same problem in production.
3. **Re-shipped with late binding:**

<p class="code-label after">Shipped properly</p>

```swift
actor LoginService {
  static let shared = LoginService(networkController: NetworkController())

  private var appContext: AppContext?

  func configure(appContext: AppContext) {
    self.appContext = appContext
  }

  func logout() async {
    guard let appContext else {
      Logger.shared.warning(.appContextAccessedBeforeConfiguration, source: #function)
      return
    }
    await MainActor.run {
      appContext.cart.cart = nil
      appContext.lists.reset()
      appContext.rewards.memberDetails = nil
    }
  }
}
```

4. **Pinned it with a test** that sets real state, configures the service, logs out, and asserts the *configured* context was cleared:

```swift
func testLogoutClearsCartListsAndRewards() async throws {
  let context = AppContext.shared
  context.cart.cart = try XCTUnwrap(Stub.cart())
  context.lists.hasFetchedInitialData = true

  let sut = makeSUT()
  await sut.configure(appContext: context)
  await sut.logout()

  XCTAssertNil(context.cart.cart)
  XCTAssertFalse(context.lists.hasFetchedInitialData)
  XCTAssertNil(context.rewards.memberDetails)
}
```

What I took from it: a default argument on a lazily created shared object will eventually capture the wrong instance. The favorites regression was a sibling of this: another implicit dependency, in a less dangerous place. The fix was the same in both: make it impossible to get a dependency implicitly.

## Results

- The remaining reads are deliberate (decision 4) and covered by production logging. Everything else gets its dependencies explicitly.
- Reads of the placeholder are reported from production once per call site, and long-lived services holding a stale context trip an assert in debug builds.
- Views and controllers take their dependencies through `init`, so tests pass mocks (new ones for lists and coupon wallet) instead of changing global state. Tests now build their subjects explicitly.
- I found and fixed a duplicate cart refresh in the add-rewards-membership flow along the way.
- The global state that Swift 6 strict concurrency would reject is down to one `nonisolated(unsafe)` store and a few known readers. The project isn't on Swift 6 yet, but it's much closer.

## What I'd do differently

- **Add the logging first, not partway through.** It would have flagged the login service before I wrote the version I had to revert. Next time, it goes in the first PR.
- **Replace `configure` with real injection for services that live as long as the app.** `static let shared` plus `configure(appContext:)` is safer than a default argument, but it's still two-step setup the compiler can't check. The next step is creating these services at launch and passing them down, so "not configured yet" can't happen.
- **Make the deep-link manager an instance.** It's still a static type with a stored context. An injected instance would let URL routing be tested end to end without global setup or `resetForTesting()`.
- **Then turn on Swift 6 mode.** With one store and a few readers left, strict concurrency checking would force the rest of the cleanup.

<p class="muted"><em>Thanks to QA and to my teammates for reviewing a long run of initializer changes while shipping their own work.</em></p>
