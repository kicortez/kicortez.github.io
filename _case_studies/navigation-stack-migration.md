---
title: Moving a retail app to NavigationStack
summary: Replacing a UIKit navigation layer that pushed view controllers onto whatever was on screen with a typed, per-tab NavigationStack router, in a live multi-brand app, without freezing feature work.
hero: /assets/images/navigation-refactor/hero.svg
hero_alt: "Architecture diagram: entry points call router.push(route, on: tab); AppRouter keeps a NavigationPath per tab; TabNavigationStack resolves each route through RouteResolver into a destination wrapper that injects dependencies into the screen."
role: Senior iOS Developer · RipeConcepts, Inc. · Architecture owner
platforms: [iOS 17+]
stack: [SwiftUI, NavigationStack, UIKit interop, Dependency injection, XCTest]
order: 2
featured: true
---

<p class="muted"><em>Part 1 of 2. Continued in <a href="/case-studies/removing-app-singleton/">Replacing a global AppContext with dependency injection</a>, which uses the destination wrappers below to remove a global singleton.</em></p>

**TL;DR.** I designed and led the move of a large multi-brand app from UIKit's `UINavigationController` to SwiftUI's `NavigationStack`. It's built on a typed `Route` enum, one `NavigationPath` per tab owned by a single `AppRouter`, and a resolver layer that later made it possible to remove a global singleton. I wrote the base architecture, and teammates moved their feature areas onto it in parallel on the same branch. It shipped in a normal release, and users saw no change in how they move through the app, which was the goal.

*Code on this page is illustrative. It's simplified and renamed, and it isn't production source. The structure and decisions are real.*

## Context

The app serves several brands from one codebase, each shipped as its own App Store app with its own scheme and remote config. It started as UIKit, and the team had been adopting SwiftUI screen by screen for about four years. By 2026 most screens were SwiftUI, but each was still wrapped in a `UIHostingController` and pushed onto a `UINavigationController` subclass that existed only to keep swipe-back from freezing the UI.

So the screens were SwiftUI, but navigation was still UIKit, and every new screen had to be wrapped and pushed the old way.

## The problem

Navigation had no model. "Go to X" meant: find whatever UIKit thinks is on top, build a view controller, and push it. That logic was copied into dozens of places.

<p class="code-label before">Before: navigating meant guessing at the view hierarchy</p>

```swift
static func goToItem(id: String) {
  // "Is this item already showing?" Answered by down-casting whatever is on top.
  if let top = topViewController as? ItemHostingController, top.itemID == id {
    return
  }
  let screen = ItemHostingController(appContext: AppContext.shared, itemID: id)
  // If this cast fails, nothing happens: no error, no log, no navigation.
  (selectedViewController as? UINavigationController)?.pushViewController(screen, animated: true)
}
```

The symptoms, in order of cost:

- **You couldn't see what was on a stack.** The only way to know was to walk the view controller tree, so deep links had to cast their way through it. A cast to the wrong type meant the link silently did nothing.
- **Building screens and navigating were mixed together.** A large set of `UIViewController` extension helpers each built its own hosting controller and pulled dependencies from `AppContext.shared`. None could be unit-tested without a window.
- **SwiftUI screens couldn't navigate natively.** A SwiftUI button had to reach out through a static manager to find UIKit's navigation controller. Several screens still used the deprecated `NavigationView`.
- **Everything depended on the singleton.** `AppContext.shared` was read throughout production code, much of it because navigation had no other way to give a screen its dependencies.

## Constraints

These shaped the decisions more than the API did:

1. **Releases every two weeks.** Feature teams kept merging to `master` the whole time, and the branch kept merging `master` in. Freezing features for a rewrite wasn't an option.
2. **The tab bar stays UIKit.** It's driven by remote config (tab order and content vary per brand), and rewriting it was out of scope.
3. **Some screens stay UIKit for now.** A few large screens are hosting controllers with their own lifecycles. They had to be routable without being rewritten.
4. **Deep links are the contract.** Push notifications, universal links, the search bar and marketing URLs all go through one deep-link manager, and every path in the URL routing table had to keep working.
5. **UI tests run on real devices.** Nightly per-brand UI suites query the accessibility tree, so identifiers and back-button labels had to stay the same.

## The architecture

{% include figure.html src="/assets/images/navigation-refactor/hero.svg" alt="Entry points call push on AppRouter, which owns one NavigationPath per tab. TabNavigationStack binds to that path and resolves routes via RouteResolver into destination wrappers that inject dependencies into the screen." caption="One way in (`push(_:on:)`), one source of truth, one place that turns a route into a screen." %}

There are four pieces.

### 1. `Route`: a typed vocabulary for "where"

```swift
/// Every place the app can push to. Hashable so it can live in a NavigationPath.
enum Route: Hashable {
  case itemDetails(itemID: String, optionID: String?)
  case search(SearchRouteData)
  case collectionDetail(Collection)
  case settings
  // …and the rest
}
```

A route is plain data. It can be compared, logged, checked in a test, and built from a URL by code that knows nothing about SwiftUI. When a destination needs many parameters, they go into a value type (`SearchRouteData`) with factories like `.keyword("sofa")`, so call sites stay one line.

### 2. `AppRouter`: per-tab state, one owner

```swift
@MainActor
final class AppRouter: ObservableObject {
  /// One stack per tab, so navigating in one never disturbs another.
  @Published var paths: [TabType: NavigationPath] = [:]

  /// NavigationPath is opaque. This mirror is what lets deep links ask what's on screen.
  private(set) var routes: [TabType: [Route]] = [:]

  func push(_ route: Route, on tab: TabType) {
    paths[tab, default: NavigationPath()].append(route)
    routes[tab, default: []].append(route)
  }

  func topRoute(for tab: TabType) -> Route? { routes[tab]?.last }
  // path(for:) binding, pop, popToRoot, replaceLast …
}
```

### 3. `TabNavigationStack`: the only way a tab gets a stack

```swift
struct TabNavigationStack<Content: View>: View {
  let tab: TabType
  @EnvironmentObject private var router: AppRouter
  @ViewBuilder let content: () -> Content

  var body: some View {
    NavigationStack(path: router.path(for: tab)) {
      content()
        .navigationDestination(for: Route.self) { RouteResolver(route: $0) }
    }
  }
}
```

Each tab root is now `TabNavigationStack(tab: .collections) { CollectionsView(…) }`. Nobody writes a bare `NavigationStack`, and destinations get their tab from the environment.

### 4. `RouteResolver` + destination wrappers: route → screen, with dependencies

```swift
struct RouteResolver: View {
  let route: Route

  var body: some View {
    // Exhaustive: add a Route case and the compiler shows you where to handle it.
    switch route {
    case .collectionDetail(let c):  CollectionDetailDestination(collection: c)
    case .search(let data):         SearchDestination(data: data)
    // …
    }
  }
}
```

The resolver is thin. The work happens in the destination wrappers, one per route (see decisions 3 and 4 below).

## Key decisions and tradeoffs

<div class="decision" markdown="1">

### 1. One typed `Route` enum, not `NavigationLink(destination:)`

**Chose:** every push goes through `router.push(.someRoute, on: tab)`. Inline `NavigationLink { SomeView() }` is not used for app-level navigation.

**Why:** deep links, push notifications and the search bar all navigate from outside the view tree. Destinations built inside views can't be triggered from there, inspected or tested. A route value can.

**Cost:** every feature touches one central enum, so merge conflicts land in one file. Associated values must be `Hashable`, so a few models needed new conformances. I was fine with that: a conflict in an enum takes five seconds to fix, and a navigation bug you can't reproduce doesn't.

</div>

<div class="decision" markdown="1">

### 2. A readable mirror alongside an opaque `NavigationPath`

**Problem:** `NavigationPath` is type-erased. You can append to it and count it, but you can't read what's in it. So the deep-link code's main question ("is this item already on top, or one screen back?") had no answer.

**Chose:** keep a parallel `[Route]` per tab, updated on every router change. The binding setter trims it when SwiftUI pops on its own (back button, swipe-back, long-press back menu).

**Cost:** two sources of truth, which I'd normally avoid. I kept it contained: the mirror is `private(set)`, it only ever follows the path, and it's treated as best effort when a few legacy `navigationDestination(isPresented:)` sites add entries it doesn't know about. Tests enforce that a mismatch never crashes and never overwrites a route the mirror does track.

<p class="code-label after">After: the same deep-link check, as pattern matching on data</p>

```swift
if case .itemDetails(let topID, _) = router.topRoute(for: tab), topID == id {
  return  // Already on top. No casts, no view hierarchy.
}
router.push(.itemDetails(itemID: id, optionID: nil), on: tab)
```

</div>

<div class="decision" markdown="1">

### 3. Destination wrappers own object lifetimes

**Problem found in QA:** search results and category pages randomly lost their scroll position and filters. The single `AppRouter` publishes on every push or pop in any tab, which re-runs every `navigationDestination` closure. A controller created inline there and passed to an `@ObservedObject` was rebuilt each time, because `@ObservedObject` doesn't keep it alive.

**Chose:** every route that needs a controller gets a small wrapper that holds it in `@StateObject`, so SwiftUI keeps it alive across re-renders:

```swift
/// Holds the controller in @StateObject so router-driven re-renders don't rebuild it.
struct SearchDestination: View {
  @EnvironmentObject private var appContext: AppContext
  let data: SearchRouteData

  var body: some View { Body(data: data, appContext: appContext) }

  private struct Body: View {
    @StateObject private var controller: ResultsController

    init(data: SearchRouteData, appContext: AppContext) {
      _controller = StateObject(wrappedValue: ResultsController(
        type: data.type, network: appContext.network))
    }

    var body: some View { ResultsView(controller: controller) }
  }
}
```

**Cost:** a small wrapper type for every route that needs a controller. They turned out to be useful in a way I hadn't fully planned: each wrapper is the one place a screen gets its dependencies. That let me do [a follow-up](/case-studies/removing-app-singleton/) that removed `AppContext.shared` from feature code by passing dependencies down from the wrappers, without touching navigation again.

</div>

<div class="decision" markdown="1">

### 4. Bridge UIKit screens, don't rewrite them

**Chose:** the big legacy screens are routed through `UIViewControllerRepresentable` wrappers. The tab bar stays a `UITabBarController`, with `TabNavigationStack` roots in its tabs instead of navigation controllers.

**Why:** the goal was one navigation model. Rewriting those screens in the same change would have made the PR impossible to review and any regression hard to trace.

**Cost:** new people have to understand a mix of a UIKit tab bar, SwiftUI stacks and some UIKit screens. Each of those screens can be rewritten later behind the same `Route` case without changing any caller.

</div>

<div class="decision" markdown="1">

### 5. I added a feature flag, then removed it early

**Started with:** a remote-config flag so the new stack could roll out per brand and roll back without a release.

**Learned:** a tab is either a `UINavigationController` or a `NavigationStack`, never half of each. So the flag split tab setup and every push site into two code paths, and both had to keep working while `master` kept changing. Removing it deleted a whole layer of branching.

**Chose instead:** a long-lived branch kept continuously up to date with `master`, teammates moving their own feature areas onto it in parallel, and the full per-brand UI regression run on branch builds before merge. Rolling back would have meant reverting a release. That is the less safe option on paper, but a migration stuck maintaining two paths risked never finishing.

</div>

<div class="decision" markdown="1">

### 6. Navigation completions don't depend on views disappearing

**Problem:** the first version called `pop` completions from the popped view's `onDisappear`. That broke in two ways. `popToRoot` on a tab that isn't on screen (common in deep links: switch tab, reset it, push) has no view to disappear, so the completion never ran. And chained deep links raced animations that were still running.

**Chose:** completions run on the next main-queue turn after the path changes, and deep links pass `animated: false` (through a `Transaction` with `disablesAnimations`) when more navigation follows right away. It behaves the same whether or not the tab is visible, and it can be unit-tested.

</div>

## Applying the pattern

Each feature area went through the same steps: wrap the tab root in `TabNavigationStack`, add `Route` cases and destination wrappers, and replace the pushes. Buttons that used to reach out to a static manager for UIKit's navigation controller became one-line `router.push(...)` calls. Results that used to come back through a binding threaded into a UIKit controller now come back through shared state, and the destination pops itself via the router. That removed the hosting controllers each tab only needed for navigation, and across all tabs the custom swipe-back `UINavigationController` subclass is gone.

## Verification

Navigation bugs are rarely crashes. Usually it's the wrong screen, a duplicate screen or no screen, and tests catch those better than code review does. The router's unit tests cover tab isolation, completion timing, mirror/path sync, and pops that SwiftUI makes without going through the router:

```swift
// SwiftUI writes to the path binding on swipe-back and never calls pop().
// The mirror must follow, or the next deep link makes decisions on stale data.
func testSwipeBackViaBindingTrimsRoutes() {
  router.push(.notifications, on: .home)
  router.push(.settings, on: .home)

  var swiped = router.path(for: .home).wrappedValue
  swiped.removeLast()
  router.path(for: .home).wrappedValue = swiped

  XCTAssertEqual(router.topRoute(for: .home), .notifications)
}
```

On top of that, every PR on the branch ran the unit tests and per-brand smoke UI tests on real devices, and the full regression ran on branch builds before merge. Several late fixes kept UI-test queries working (back-button labels, search-field focus) so the existing regression suite could be trusted without rewriting it to pass.

## Results

- Buttons, deep links, push notifications and the search bar all navigate with `router.push(route, on: tab)`. The few remaining direct UIKit pushes are presentation edge cases.
- Deep links are readable and testable. The duplicate-screen check is pattern matching on values instead of casting view controllers.
- No deprecated `NavigationView` is left, and the custom swipe-back navigation controller is gone.
- The destination wrappers made the [`AppContext.shared` removal](/case-studies/removing-app-singleton/) possible.
- Teammates moved several feature areas onto the new setup in parallel. After one walkthrough, the pattern (route case, wrapper, push) needed no more explanation.

## What I'd do differently

- **Use `@Observable` instead of `ObservableObject`.** With iOS 17 as the minimum, an `@Observable` router would only update views that read the path that changed. That would narrow which views re-render, though the wrappers would stay: they own controller lifetimes and are where dependencies are injected. I kept `ObservableObject` to match the rest of the codebase during the migration, and it's the first follow-up I'd do.
- **Split `Route` by domain.** One flat enum is fine at this size, but it won't scale indefinitely. Nested enums (`.account(.orders)`, `.collections(.detail(c))`) would keep each area's routes together and still be exhaustive.
- **Remove the last `NotificationCenter` hops.** A few flows still post notifications instead of using a route. They work, but they're the last untyped navigation in the app.
- **Make the deep-link manager an instance.** It's still a static type configured with an `AppContext` at launch. An injected instance would let URL routing be tested end to end without global setup.

<p class="muted"><em>Thanks to my teammates, who moved their feature areas onto the router and caught many of the edge cases above in review.</em></p>
