---
title: Rebuilding my first app, twelve years later
summary: My first App Store app, from 2014, rebuilt from scratch in SwiftUI after the source was lost. I treated it like a production codebase, with a backend-ready architecture, designed failure states, focused tests and a written decision log.
hero: /assets/images/get-certified/hero.png
hero_alt: "Left: two screens from the 2014 app, a category menu and an inquiry form that asks only for a name and phone number. Right: two screens from the rebuild, a course grid and a Book tab with a training summary and a Submit Request button."
role: Personal project · Design, architecture and build
timeline: 2014 original · rebuilt November 2026
platforms: [iOS 18+]
stack: [SwiftUI, Observation, Swift Concurrency, Swift Testing, Claude Code]
order: 5
featured: false
before_shots:
  - src: /assets/images/get-certified/before/home-button-navigation.png
    caption: Every screen has a "Home" link and no way back one step
  - src: /assets/images/get-certified/before/catalog-browsing.png
    caption: The catalog is a menu of category headers
  - src: /assets/images/get-certified/before/inquiry-form.png
    caption: The inquiry form asks who you are, not what you want
  - src: /assets/images/get-certified/before/not-full-screen.png
    caption: Letterboxed, never updated for newer screen sizes
  - src: /assets/images/get-certified/before/app-icon.png
    caption: A bordered icon, cut again by the system mask
after_shots:
  - src: /assets/images/get-certified/after/app-icon.jpg
    caption: An icon designed for the current mask
  - src: /assets/images/get-certified/after/launch-screen.png
    caption: A branded launch screen
  - src: /assets/images/get-certified/after/home.png
    caption: Home, with sections that load and fail on their own
  - src: /assets/images/get-certified/after/catalog.png
    caption: A searchable course grid
  - src: /assets/images/get-certified/after/course-detail.png
    caption: Course details, one push deep
  - src: /assets/images/get-certified/after/training-list.png
    caption: The training list, with totals first
  - src: /assets/images/get-certified/after/training-list-empty.png
    caption: An empty state that points back to Courses
  - src: /assets/images/get-certified/after/submit-request.png
    caption: "One request: what, who and when"
  - src: /assets/images/get-certified/after/submission-finished.png
    caption: A confirmation with a reference number
a11y_shots:
  - src: /assets/images/get-certified/after/catalog.png
    caption: Catalog, default text size
  - src: /assets/images/get-certified/after/catalog-larger-text.png
    caption: Catalog, larger text
  - src: /assets/images/get-certified/after/course-detail.png
    caption: Course detail, default text size
  - src: /assets/images/get-certified/after/course-detail-larger-text.png
    caption: Course detail, larger text
---

**TL;DR.** In 2014 I shipped Get Certified, an Objective-C app for Power Mac Center's Apple Authorized Training Center. It never got another update, and its source is gone. I rebuilt it from scratch in SwiftUI. It's now a tab-based app where you browse 28 courses, add the ones you want to a training list, and send one booking request. I ran the rebuild like a production codebase:

- every data source sits behind a protocol where a real backend would plug in
- loading and error states have their own UI
- tests cover the logic that actually runs on the device
- every significant choice is written down as a decision record, with the alternatives and the cost

There are 15 records. I later reversed three of them after review showed they were wrong. The code and the [decision log](https://github.com/kicortez/GetCertified/tree/main/docs/decisions) are [public on GitHub](https://github.com/kicortez/GetCertified).

## Context

Get Certified was the first app I built. It's Power Mac Center's app for its Apple Authorized Training Center (AATC): you could read about the center, browse courses by category, add courses to a training list, and send an inquiry. I wrote it in 2014 with the usual stack of the time (Objective-C, UIKit, storyboards and XIBs). It was never updated after launch, and it's still on the App Store.

I was proud of it then. Now it's a little embarrassing. This case study looks at what aged badly and rebuilds it to the standard I'd hold a client app to today.

The original source is lost. I had no code, no data model and no API docs, only the App Store build running on a current iPhone, so every "before" on this page is a screenshot or a description of behavior.

## Findings

I used the 2014 build as a user would and listed what was wrong. The nine items came down to four problems:

{% include shots.html items=page.before_shots %}

1. **Navigation doesn't work like iOS.** Every screen has a "Home" link in its header that takes you back to the start. There's no back button, swipe back or tab bar, so you can't go back just one step.
2. **Courses are hard to browse.** You reach them through a list of category headers, with no search. Each category is one long page of text blocks, each with an "Add to training list" switch. A fixed footer with the running totals and a "Send to AATC" link covers the bottom of every catalog screen.
3. **The inquiry form doesn't ask what you want.** "Send Inquiries" asks for your name and contact number, then "Proceed". It never asks which courses you want or when you'd like to start, so the center has to call you back to find out. This one drove the biggest change in the rebuild: the training list and the request became one flow.
4. **General UI issues.** The app runs letterboxed, scaled up from an older screen size. The icon artwork has its own border and corner radius, so the system mask frames it a second time. The launch screen is the project template's default. Text truncates, and the loading spinner sits off-center.

## Constraints and scope

- **No source.** With nothing to port, a rebuild was the only option. What I did decide was [the framework and the minimum iOS version](https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0001-rebuild-instead-of-port.md).
- **No backend.** I don't have access to whatever served the original app. The catalog content is bundled as JSON, the training list is saved to a local file, and booking goes to a mock service. Each data source needed one place where a real backend could replace the stand-in without changing views or controllers.
- **iOS 18 minimum.** That's two versions back from current, and the lowest with SwiftUI's `Tab` API. Older devices keep the 2014 app.
- **No third-party dependencies.** SwiftUI, Observation and Swift Testing are enough for an app this size.
- **Built solo, with Claude Code.** I set the architecture, conventions and product decisions. Claude Code implemented them in small phases that I reviewed before each commit (more [below](#working-with-ai)).
- **Not rebuilt:** the static "What's New", "About Us" and "Contact Us" screens. Contact details are now part of the booking request, which is where the center needs them.

## What changed for users

Each change answers one of the findings.

### 1. Tabs and a back stack

The app has three tabs: Home, Courses and Book. Each has its own `NavigationStack`, so it keeps its place when you switch away. Tapping a course opens its details, and back or a swipe takes you one step back. The tab bar replaces the old "Home" link.

### 2. A catalog you can search

Courses is a grid of all 28 courses, each with its own icon, plus a search field that filters by name. The detail screen shows a course's category, hours and description, and one "Add to training" button replaces the 2014 switch. Home's "Popular" and "New" rows open the same screen.

### 3. The training list and the request are one flow

Courses you add appear in the Book tab under a summary of trainings, days and hours. The summary keeps the 2014 rule of 8 hours to a training day. You swipe to remove a course. "Submit Request" opens a sheet with your trainings and their total, your contact details, a preferred start date and notes, and returns a reference number. The center now gets what you want, who you are and when you'd like to start, without having to call you.

### 4. The general fixes

The app runs full screen. The icon is made in Icon Composer for the current system mask, and the launch screen uses the brand color and logo. Text scales with Dynamic Type and wraps instead of truncating, except on grid cards, which cap names at two lines (see [Accessibility](#accessibility)). Loading and error states use system views (`ProgressView`, `ContentUnavailableView`), so they're always centered.

{% include shots.html items=page.after_shots %}

## Architecture

Every feature folder (`Home/`, `Courses/`, `Book/`) is layered the same way:

```
View  ──▶  Controller (@Observable)  ──▶  Service protocol  ──▶  implementation
                                                                  (bundled JSON, local file, mock)
```

- **Views** own their controllers as `@State` and hold no data logic.
- **Controllers** are `@Observable`. Each gets its service through `init`, behind a protocol, and exposes what the screen needs as state.
- **Services** are the only code that touches data, and the only place a real backend would plug in.
- **Shared state** is one object. Courses writes to the training list and Book reads it, so the `App` owns a single `TrainingListController` and injects it with `.environment(_:)`. Nothing else crosses features.
- **Concurrency:** the target sets `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, so UI types are main-actor by default without `@MainActor` everywhere. Anything that leaves the main actor has to be marked `nonisolated`.

Here's the training list's protocol. It has only the operations a backend would offer, and each returns the whole list with its totals:

```swift
protocol TrainingListServiceProtocol {
  func fetch() async throws -> TrainingList
  func add(_ item: TrainingListItem) async throws -> TrainingList
  func remove(ids: Set<TrainingListItem.ID>) async throws -> TrainingList
}
```

## Key decisions and tradeoffs

Every decision with a real alternative is in the repo as a [decision record][log]: the options, what I chose and what it costs. These are the ones that shaped the app, including the three I reversed.

<div class="decision" markdown="1">

### 1. Rebuild in SwiftUI, with iOS 18 as the minimum

**Chose:** a new SwiftUI app targeting iOS 18 ([0001][0001]).

**Why:** with no source, a "port" would have meant recreating screens I'd already decided to redesign. The app is small with little custom UI, so SwiftUI's defaults (tabs, push navigation, search, sheets) cover almost all of it, and it's what I use every day. iOS 18 is the lowest version with the `Tab` API. iOS 17 would have reached one more year of devices, but at the cost of the older `.tabItem` API. UIKit would have given me layout control that an app this size doesn't need.

**Cost:** there's no code lineage, so this page can't show diffs. Devices that can't run iOS 18 keep the 2014 build. I'll revisit the minimum when the app needs a newer API, or when iOS 18 falls more than two versions behind.

</div>

<div class="decision" markdown="1">

### 2. A protocol in front of every data source, even static JSON

**Chose:** the same View → Controller → service protocol → implementation layering for every feature, including Home's bundled JSON, which gets one service per section ([0002][0002]). The services also own the business rules. In the training list, that's no duplicates, removal by ID, and the summary totals ([0004][0004], [0009][0009]).

**Why:** one pattern everywhere is simpler than deciding case by case which data source gets a protocol. The protocol is where a backend plugs in and what the tests fake. Rules a server would enforce sit where the server call would be, so they'd move to the server with it. Moving the summary into the service also fixed a real risk: the Book tab and the Submit Request sheet each calculated their own totals, and they could disagree.

**Cost:** more types than a JSON-only app strictly needs, especially in Home. Every change to the list is a full read-modify-write of a file, which is fine for a handful of courses and wouldn't be for hundreds.

</div>

<div class="decision" markdown="1">

### 3. I reversed how the training list is saved

**Started with:** saving full `Course` values in the training list ([0003][0003]). `Course` was already `Codable`, so saving was a single encode call, and the list rendered without loading the catalog first.

**Review found:** the save format was the catalog model. Adding or renaming a required field on `Course` would make every saved list fail to decode, and users would lose their lists. Book also reads only five of the fields it saved. I hadn't thought about that coupling the first time.

**Chose instead:** a small snapshot type owned by Book, holding only what Book displays ([0008][0008]):

```swift
struct TrainingListItem: Codable, Identifiable, Hashable {
  let id: Course.ID
  let name: String
  let subtitle: String?
  let category: String
  let hours: Int
}
```

I didn't switch to storing IDs only. That would make the list depend on the catalog loading, and a course removed from the catalog would silently drop out of someone's list.

**Cost:** the displayed fields can go stale, so a backend should validate the IDs it receives. Lists saved in the old format don't decode, which was only acceptable because the rebuild hadn't shipped.

</div>

<div class="decision" markdown="1">

### 4. I removed the delete confirmation in two steps

**Started with:** a confirmation dialog for every deletion ([0006][0006]), because a swipe is easy to trigger by accident.

**Review found:** I'd added the confirmation out of habit ("always confirm deletions"), not because of a problem I'd seen. In Edit mode it asked twice, once with the Delete button and again in the dialog. And the catalog is small and searchable, so re-adding a course is easy.

**Then:** a "Remove" button on each row plus swipe, with no confirmation ([0010][0010]). Once it was built, a red button on every row of a short list just duplicated the swipe.

**Chose:** swipe to delete only ([0011][0011]), the standard way to delete from a list on iOS.

**Cost:** there's no undo, and people who don't know about swipe may not find it. If that becomes a problem, I'd add a context menu before bringing back a dialog. Having the reasoning written down is what made it easy to see it didn't hold up.

</div>

<div class="decision" markdown="1">

### 5. Loading and errors are explicit states

**Problem:** the first controllers caught errors and printed them. The Courses tab showed the same blank grid while loading and after a failure, with no way to retry. Tests could only check for an empty array, which looks the same whether the catalog is still loading, failed, or is actually empty.

**Chose:** one generic state type, shared by every controller that loads data ([0012][0012], [0013][0013]):

```swift
enum LoadState<Value: Codable> {
  case loading
  case success(Value)
  case error(String)
}
```

Views switch on it to show a spinner, the content, or an error with "Try Again". I didn't use separate `isLoading` / `error` / value properties because they allow combinations like loading with an error. It started on one controller and became shared when Home needed it. Home has a state per section, so one failed section doesn't take down the screen, and "Try Again" reloads just that section.

The training list was harder because it changes as well as loads ([0014][0014]). Every call goes from `.loading` to `.success` or `.error`, and the views keep the last good list themselves, so a failed add doesn't blank the screen. A corrupt saved file throws on fetch so the user sees the error, but the next add or remove starts a fresh list, so one bad file can't lock them out for good.

**Cost:** views keep their own copy of the last good list, and `LoadState` only holds `Codable` values. The services add a fake delay of about a second so you can actually see these states while using the app.

</div>

<div class="decision" markdown="1">

### 6. Test what runs on the device, and nothing else

**Chose:** controllers are tested through their protocols with fakes, and the only service tested directly is the training list's, because its rules run on the device ([0007][0007]). Anything that writes to disk uses a temporary location.

**Why:** the other services stand in for backend calls. A test that reads the bundled JSON tests the data instead of the code, and breaks whenever the content changes. An early round of tests did that, and I removed them.

**Cost:** content mistakes, like a Home row that points at a course ID that doesn't exist, only show up at runtime as a missing card. When a real backend arrives, its contract belongs in contract tests against that backend.

</div>

Smaller calls are in the log too, like bundling the 28 course icons as vector assets, since the catalog is already bundled and there's no server to host them ([0015][0015]).

## Accessibility

I checked every screen at the default text size and at larger Dynamic Type sizes. These are the two densest:

{% include shots.html items=page.a11y_shots %}

- Every font is a text style (`.headline`, `.subheadline` and so on), so all text scales with the user's setting.
- The detail screen reflows. The title and description wrap in full, and the "Add to training" button grows with its label.
- The grid keeps two columns and caps course names at two lines so the cards stay aligned. The full name is one tap away.
- Course icons are hidden from VoiceOver. The course name next to each one is already text, so reading the icon would only add noise.
- The tab bar, search, swipe to delete, the form and the empty and error views are all system components, so they get the system's accessibility behavior for free.

## Verification

There are 36 tests in 7 suites, written with Swift Testing, and they all pass. Controllers are tested through their protocols with small fakes: `Stub*Service` types that return a canned `Result`, and a `RecordingBookingService` that captures the request it was sent. Email validation uses parameterized tests over valid and invalid inputs.

The training list service is the only one tested directly, because its rules run on the device. This test covers the recovery behavior from decision 5:

```swift
@Test func unreadableFileFailsFetchAndIsReplacedOnAdd() async throws {
  try FileManager.default.createDirectory(
    at: fileURL.deletingLastPathComponent(), withIntermediateDirectories: true)
  try Data(#"[{"id":"old","unexpected":true}]"#.utf8).write(to: fileURL)

  await #expect(throws: TrainingListService.ServiceError.unreadable) {
    try await service.fetch()
  }

  _ = try await service.add(.fixture(id: "a"))
  #expect(try await service.fetch().items.map(\.id) == ["a"])
}
```

Bundled content and the mock backend calls aren't tested, for the reasons in decision 6, and there are no UI tests yet. The suite runs locally, and CI is next.

## Working with AI

I built this with Claude Code. I owned the architecture, conventions and product decisions, and reviewed every change before committing it. The AI wrote most of the code and the first drafts of the docs. Making its output easy to review is what made that work:

- **Scoped context.** A root [`CLAUDE.md`](https://github.com/kicortez/GetCertified/blob/main/CLAUDE.md) has the project-wide rules (actor isolation, the project file format, conventions). Each feature folder has its own `CLAUDE.md` with that feature's layering and rules, so the AI mostly sees the rules for the code it's changing.
- **One phase, one commit.** Each phase was sized to one reviewable commit and stopped for me before the next began. You can see this in the [commit history](https://github.com/kicortez/GetCertified/commits/main).
- **Decision records.** Reasoning spread across a chat and a diff is hard to review. One page with options, a choice and a cost is easy. The first seven records were drafted afterward from the code and history, and I went through each one. Several gave reasons I'd never had. One confidently justified putting the Book summary at the top, which was really a judgment call, and [the record now says so](https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0005-book-summary-at-top.md). This review is also where I caught the schema problem in decision 3 and the delete confirmation in decision 4.

Two other corrections:

- **Tests:** an early batch checked the app's bundled JSON. They passed but tested none of the code, so I removed them and wrote down the testing rule (decision 6).
- **Naming:** the AI called the user's list a "cart". The center and the 2014 app call it a training list, so that's the name in the code too (`TrainingListService`, `TrainingListController`).

## What's next

- **A real backend.** Each service is where it plugs in. The training list's rules and totals would move to the server, covered by contract tests there. The server should also validate the IDs in saved snapshots, since they can go stale.
- **CI:** a GitHub Actions workflow that runs the suite on every push.
- **Course details from the Book tab.** The training list stores a small snapshot, so opening a course from Book needs a lookup or a fetch by ID. It'll get its own decision record.
- **Training list file I/O off the main actor** if lists ever grow past a handful of items.
- **Home at accessibility text sizes.** Home's horizontal course cards have a fixed size, so Home is the next screen to check at the largest sizes.

[log]: https://github.com/kicortez/GetCertified/tree/main/docs/decisions
[0001]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0001-rebuild-instead-of-port.md
[0002]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0002-protocol-seam-on-every-service.md
[0003]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0003-store-course-snapshots.md
[0004]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0004-cart-rules-in-service.md
[0006]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0006-confirm-every-deletion.md
[0007]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0007-test-controllers-and-on-device-logic.md
[0008]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0008-store-slim-cart-snapshots.md
[0009]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0009-summary-in-service.md
[0010]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0010-remove-button-no-confirmation.md
[0011]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0011-swipe-only-removal.md
[0012]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0012-course-load-state-enum.md
[0013]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0013-shared-load-state.md
[0014]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0014-training-list-failures.md
[0015]: https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0015-bundle-course-icons.md
