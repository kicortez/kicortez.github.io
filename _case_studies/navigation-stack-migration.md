---
title: Moving a retail app to NavigationStack
summary: Replacing a UIKit navigation layer that pushed view controllers onto whatever was on screen with a typed, per-tab NavigationStack router, in a live multi-brand app, without freezing feature work.
hero: /assets/images/navigation-refactor/hero.svg
hero_alt: "Architecture diagram: entry points call router.push(route, on: tab); AppRouter keeps a NavigationPath per tab; TabNavigationStack resolves each route through RouteResolver into a destination wrapper that injects dependencies into the screen."
role: Senior iOS Developer · RipeConcepts, Inc. · Architecture owner
timeline: 11 weeks · 2026
platforms: [iOS 17+]
stack: [SwiftUI, NavigationStack, UIKit interop, Dependency injection, XCTest]
order: 2
featured: true
---

<p class="muted"><em>Part 1 of 2. Continued in <a href="/case-studies/removing-app-singleton/">Removing a singleton that wasn't one</a>, which uses the destination wrappers below to remove a global singleton.</em></p>

<div class="stats">
  <div><strong>36</strong><span>typed routes replace ad-hoc pushes</span></div>
  <div><strong>39 → 8</strong><span>direct UIKit push call sites</span></div>
  <div><strong>13 → 0</strong><span>deprecated <code>NavigationView</code>s</span></div>
  <div><strong>44</strong><span>router unit tests</span></div>
</div>

**TL;DR.** I designed and led the move of a large multi-brand shopping app from UIKit's `UINavigationController` to SwiftUI's `NavigationStack`. It's built on a typed `Route` enum, one `NavigationPath` per tab owned by a single `AppRouter`, and a resolver layer that later made it possible to remove a global singleton. I wrote the base architecture and 96 of the 131 commits on the migration branch, and teammates moved their feature areas onto it in parallel. It shipped in a normal release, and users saw no change in how they move through the app, which was the goal.

*Code on this page is rewritten from the production source, with names simplified and business details removed. The structure and decisions are real.*

## Context

The app serves several retail brands from one codebase, each a separate App Store app with its own scheme and remote config. It started as UIKit, and the team had been adopting SwiftUI screen by screen for about four years. By 2026 most screens were SwiftUI, but each was still wrapped in a `UIHostingController` and pushed onto a `UINavigationController` subclass that existed only to keep swipe-back from freezing the UI.

So the screens were SwiftUI, but navigation was still UIKit, and every new screen had to be wrapped and pushed the old way.

## The problem

Navigation had no model. "Go to X" meant: find whatever UIKit thinks is on top, build a view controller, and push it. That logic was copied into dozens of places.

<p class="code-label before">Before: navigating meant guessing at the view hierarchy</p>

```swift
// DeepLinkManager: one of 39 call sites that pushed UIKit controllers directly
static func goToProductPage(id: String?, optionID: String? = nil) {
  guard let productID = id else { return }

  // "Is this product already showing?" Answered by down-casting whatever is on top.
  if let top = tabBarTopViewController as? ProductDetailHostingController,
     top.rootView.controller.productID == productID {
    return
  }
  // "Is it one screen back?" Answered by indexing into UIKit's stack.
  else if let nav = activeTabBarNavigationController,
          let previous = nav.viewControllers[safe: nav.viewControllers.count - 2]
            as? ProductDetailHostingController,
          previous.rootView.controller.productID == productID {
    nav.popToViewController(previous, animated: true)
    return
  }

  let screen = ProductDetailHostingController(appContext: AppContext.shared, productID: productID, optionID: optionID)
  pushToViewController(screen)
}

private static func pushToViewController(_ vc: UIViewController, animated: Bool = true) {
  let nav = (tabs.tabBarController?.selectedViewController ?? rootViewController) as? UINavigationController
  // If that cast fails, nothing happens: no error, no log, no navigation.
  nav?.pushViewController(vc, animated: animated)
}
```

The symptoms, in order of cost:

- **You couldn't see what was on a stack.** The only way to know was to walk the view controller tree, so deep links had to cast their way through it. A cast to the wrong type meant the link silently did nothing.
- **Building screens and navigating were mixed together.** About two dozen `UIViewController` extension helpers (`showHelp()`, `showOrderDetails()`, `showRewardsMembership()`, …) each built its own hosting controller and pulled dependencies from `AppContext.shared`. None could be unit-tested without a window.
- **SwiftUI screens couldn't navigate natively.** A SwiftUI button had to reach out through `DeepLinkManager.tabBarTopViewController?.navigationController`. Thirteen screens still used the deprecated `NavigationView`.
- **Everything depended on the singleton.** `AppContext.shared` appeared 122 times in production code, much of it because navigation had no other way to give a screen its dependencies.

## Constraints

These shaped the decisions more than the API did:

1. **Releases every two weeks.** Feature teams kept merging to `master` the whole time, and the branch pulled in `master` more than 30 times. Freezing features for a rewrite wasn't an option.
2. **The tab bar stays UIKit.** It's driven by remote config (tab order and content vary per brand), and rewriting it was out of scope.
3. **Some screens stay UIKit for now.** Product detail, cart and package tracking are large hosting controllers with their own lifecycles. They had to be routable without being rewritten.
4. **Deep links are the contract.** Push notifications, universal links, the search bar and marketing URLs all go through one deep-link manager, and every path in the URL routing table had to keep working.
5. **UI tests run on real devices.** Nightly per-brand UI suites on BrowserStack query the accessibility tree, so identifiers and back-button labels had to stay the same.

## The architecture

{% include figure.html src="/assets/images/navigation-refactor/hero.svg" alt="Entry points call push on AppRouter, which owns one NavigationPath per tab. TabNavigationStack binds to that path and resolves routes via RouteResolver into destination wrappers that inject dependencies into the screen." caption="One way in (`push(_:on:)`), one source of truth, one place that turns a route into a screen." %}

There are four pieces.

### 1. `Route`: a typed vocabulary for "where"

```swift
/// Every place the app can push to. Hashable so it can live in a NavigationPath.
enum Route: Hashable {
  case productDetail(productID: String, optionID: String?)
  case search(SearchRouteData)
  case listDetail(list: WishList)
  case orderDetails(orderID: String, orderToken: String?)
  case cart(showCheckoutOnAppear: Bool = false)
  case inAppBrowser(url: URL, webViewType: WebViewType = .normal)
  // …30 more
}
```

A route is plain data. It can be compared, logged, checked in a test, and built from a URL by code that knows nothing about SwiftUI. When a destination needs many parameters, they go into a value type (`SearchRouteData`) with factories like `.keyword("sofa")` and `.url(...)`, so call sites stay one line.

### 2. `AppRouter`: per-tab state, one owner

```swift
@MainActor
final class AppRouter: ObservableObject {
  /// One stack per tab, so navigating in Lists never disturbs Home.
  @Published var paths: [TabType: NavigationPath] = [:]

  /// NavigationPath is opaque. This mirror is what lets deep links ask what's on screen.
  private(set) var routes: [TabType: [Route]] = [:]

  func push(_ route: Route, on tab: TabType) {
    paths[tab, default: NavigationPath()].append(route)
    routes[tab, default: []].append(route)
  }

  func topRoute(for tab: TabType) -> Route? { routes[tab]?.last }

  func path(for tab: TabType) -> Binding<NavigationPath> {
    Binding(
      get: { self.paths[tab, default: NavigationPath()] },
      set: { newPath in
        self.paths[tab] = newPath
        // Back button and swipe-back write here directly, never calling pop().
        self.trimRoutes(for: tab)
      }
    )
  }
  // pop(from:animated:completion:), popToRoot(for:…), replaceLast(with:on:) …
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
    .environment(\.currentTab, tab)
  }
}
```

Each tab root is now `TabNavigationStack(tab: .lists) { ListsView(…) }`. Nobody writes a bare `NavigationStack`, and destinations get their tab from the environment.

### 4. `RouteResolver` + destination wrappers: route → screen, with dependencies

```swift
struct RouteResolver: View {
  let route: Route

  var body: some View {
    // Exhaustive: add a Route case and the compiler shows you where to handle it.
    switch route {
    case .listDetail(let list):           ListDetailDestination(list: list)
    case .search(let data):               SearchDestination(data: data)
    case .productDetail(let id, let opt): ProductDetailDestination(productID: id, optionID: opt)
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

**Problem:** `NavigationPath` is type-erased. You can append to it and count it, but you can't read what's in it. So the deep-link code's main question ("is this product already on top, or one screen back?") had no answer.

**Chose:** keep a parallel `[Route]` per tab, updated on every router change. The binding setter trims it when SwiftUI pops on its own (back button, swipe-back, long-press back menu).

**Cost:** two sources of truth, which I'd normally avoid. I kept it contained: the mirror is `private(set)`, it only ever follows the path, and it's treated as best effort when a few legacy `navigationDestination(isPresented:)` sites add entries it doesn't know about. Tests enforce that a mismatch never crashes and never overwrites a route the mirror does track.

<p class="code-label after">After: the same deep-link logic, as pattern matching on data</p>

```swift
static func goToProductPage(id: String?, optionID: String? = nil) {
  guard let productID = id, let tab = tabs.selectedTabType else { return }

  // Already on top? No casts, no view hierarchy.
  if case .productDetail(let topID, let topOptionID) = router.topRoute(for: tab),
     topID == productID, optionID == nil || optionID == topOptionID {
    return
  }
  // One screen back? Pop to it instead of stacking a duplicate.
  if let stack = router.routes[tab], stack.count >= 2,
     case .productDetail(let previousID, _) = stack[stack.count - 2], previousID == productID {
    router.pop(from: tab)
    return
  }

  router.push(.productDetail(productID: productID, optionID: optionID), on: tab)
}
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
    @StateObject private var controller: SearchResultsController

    init(data: SearchRouteData, appContext: AppContext) {
      _controller = StateObject(wrappedValue: SearchResultsController(
        type: data.type,
        networkController: appContext.networkController
      ))
    }

    var body: some View { SearchResultsView(controller: controller) }
  }
}
```

**Cost:** about 25 small boilerplate types. They turned out to be useful in a way I hadn't fully planned: each wrapper is the one place a screen gets its dependencies. That let me do [a follow-up](/case-studies/removing-app-singleton/) that removed `AppContext.shared` from feature code (122 → 3 reads) by passing dependencies down from the wrappers, without touching navigation again.

</div>

<div class="decision" markdown="1">

### 4. Bridge UIKit screens, don't rewrite them

**Chose:** the big legacy screens (product detail, cart, package tracking, daily deals) are routed through `UIViewControllerRepresentable` wrappers. The tab bar stays a `UITabBarController`, with `TabNavigationStack` roots in its tabs instead of navigation controllers.

**Why:** the goal was one navigation model. Rewriting the product page in the same change would have made the PR impossible to review and any regression hard to trace.

**Cost:** new people have to understand a mix of a UIKit tab bar, SwiftUI stacks and some UIKit screens. Each of those screens can be rewritten later behind the same `Route` case without changing any caller.

</div>

<div class="decision" markdown="1">

### 5. I added a feature flag, then removed it three weeks in

**Started with:** a remote-config flag (`navigationUsesSwiftUI`) so the new stack could roll out per brand and roll back without a release.

**Learned:** a tab is either a `UINavigationController` or a `NavigationStack`, never half of each. So the flag split tab setup and every push site into two code paths, and both had to keep working while `master` kept changing. Removing it deleted 572 lines in one commit.

**Chose instead:** a long-lived branch kept up to date with `master` (merged in 30+ times), teammates moving their own feature areas onto it in parallel, and the full per-brand UI regression run on branch builds before merge. Rolling back would have meant reverting a release. That's less safe, but I thought a migration stuck maintaining two paths might never finish.

</div>

<div class="decision" markdown="1">

### 6. Navigation completions don't depend on views disappearing

**Problem:** the first version called `pop` completions from the popped view's `onDisappear`. That broke in two ways. `popToRoot` on a tab that isn't on screen (common in deep links: switch tab, reset it, push) has no view to disappear, so the completion never ran. And chained deep links raced animations that were still running.

**Chose:** completions run on the next main-queue turn after the path changes, and deep links pass `animated: false` (through a `Transaction` with `disablesAnimations`) when more navigation follows right away. It behaves the same whether or not the tab is visible, and it can be unit-tested.

</div>

## Applying the pattern: one feature

Each feature area went through the same steps: wrap the tab root in `TabNavigationStack`, add `Route` cases and destination wrappers, and replace the pushes. Here's Lists:

<p class="code-label before">Before</p>

```swift
Button("Find a List") {
  // A SwiftUI view reaching out to the deep-link manager to find UIKit's navigation controller
  DeepLinkManager.tabBarTopViewController?.navigationController?
    .navigate(to: FindListViewHostingController(appContext: appContext))
}
Button("Create List") {
  DeepLinkManager.tabBarTopViewController?.navigationController?
    .navigate(to: ListCreateAndEditViewHostingController(list: $createdList, navigationTitle: "Create List"))
}
// The result came back through a binding threaded into a UIKit controller
.onReceive(Just(createdList)) { … }
```

<p class="code-label after">After</p>

```swift
var body: some View {
  TabNavigationStack(tab: .lists) { content }
}

Button("Find a List")   { router.push(.findList, on: .lists) }
Button("Create List")   { router.push(.createEditList(nil, title: "Create List"), on: .lists) }

// The result comes back through shared state; the destination pops itself via the router
.onChange(of: listsController.lastCreatedList) { _, newList in handleListCreated(newList) }
```

That deleted three hosting controllers from this tab. Across all tabs, the app went from 34 hosting controllers to 24, and the custom swipe-back `UINavigationController` subclass was deleted.

## Verification

Navigation bugs are rarely crashes. Usually it's the wrong screen, a duplicate screen or no screen, and tests catch those better than code review does. The router has 44 unit tests covering tab isolation, completion timing, mirror/path sync, and pops that SwiftUI makes without going through the router:

```swift
// SwiftUI writes to the path binding on swipe-back and never calls pop().
// The mirror must follow, or the next deep link makes decisions on stale data.
func testSwipeBackViaBindingTrimsRoutes() {
  router.push(.notifications, on: .home)
  router.push(.dailyDeals, on: .home)

  var binding = router.path(for: .home)
  var swiped = binding.wrappedValue
  swiped.removeLast()
  binding.wrappedValue = swiped

  XCTAssertEqual(router.routes[.home]?.count, 1)
  XCTAssertEqual(router.topRoute(for: .home), .notifications)
}
```

On top of that, every PR on the branch ran the unit tests and per-brand smoke UI tests on BrowserStack, and the full regression ran on branch builds before merge. Several late fixes kept UI-test queries working (back-button labels, search-field focus) so the existing regression suite could be trusted without rewriting it to pass.

## Results

- Buttons, deep links, push notifications and the search bar all navigate with `router.push(route, on: tab)`. Direct UIKit pushes went from 39 to 8, and the rest are presentation edge cases.
- Deep links are readable and testable. The duplicate-screen check is pattern matching on values instead of casting view controllers.
- No `NavigationView` is left (13 → 0), and the custom swipe-back navigation controller is gone.
- The destination wrappers made the [`AppContext.shared` removal](/case-studies/removing-app-singleton/) (122 → 3) possible.
- Teammates moved Home, Search, product page flows and Lists onto the new setup in parallel. After one walkthrough, the pattern (route case, wrapper, push) needed no more explanation.

## What I'd do differently

- **Use `@Observable` instead of `ObservableObject`.** With iOS 17 as the minimum, an `@Observable` router would only update views that read the path that changed. That would fix the re-render problem directly instead of working around it with wrappers. I kept `ObservableObject` to match the rest of the codebase during the migration, and it's the first follow-up I'd do.
- **Split `Route` by domain.** 36 cases in one enum is fine, but 80 won't be. Nested enums (`.account(.orders)`, `.lists(.detail(list))`) would keep each area's routes together and still be exhaustive.
- **Remove the last `NotificationCenter` hops.** A few flows, like re-opening "write a review" on a product page that's already open, still post notifications instead of using a route. They work, but they're the last untyped navigation in the app.
- **Make the deep-link manager an instance.** It's still a static type configured with an `AppContext` at launch. An injected instance would let URL routing be tested end to end without global setup.

<p class="muted"><em>Thanks to my teammates, who moved their feature areas onto the router and caught many of the edge cases above in review.</em></p>
