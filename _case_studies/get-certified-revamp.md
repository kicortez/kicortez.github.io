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

**TL;DR.** In 2014 I shipped Get Certified, an Objective-C app for Power Mac Center's Apple Authorized Training Center. It never got another update, and its source is gone. I rebuilt it from scratch in SwiftUI. It's now a tab-based app where you browse a catalog of 28 courses, collect the ones you want into a training list, and send a single booking request. The UI isn't the interesting part. I ran the rebuild the way I'd run a production codebase:

- every data source sits behind a protocol where a real backend would plug in
- failure states are designed in, not just logged
- tests cover the logic that actually runs on the device
- every significant choice is written down as a decision record, with its alternatives and its cost

There are 15 of those records, and I later reversed three of them when review showed they were wrong. The code and the [decision log](https://github.com/kicortez/GetCertified/tree/main/docs/decisions) are [public on GitHub](https://github.com/kicortez/GetCertified).

## Context

Get Certified was the first app I ever built. It's Power Mac Center's app for its Apple Authorized Training Center (AATC). You could read about the center, browse its training courses by category, add courses to a training list, and send an inquiry. I wrote it in 2014 with the standard iOS stack of the time: Objective-C, UIKit, storyboards and XIBs. After it shipped, it was never updated, and it's still on the App Store today.

I was proud of it back then. Looking at it now, it's a little embarrassing to bring up. So this case study goes back to it, looks honestly at what has aged, and rebuilds it to the standard I'd hold a client app to today.

There was one hard constraint from the start: **the original source is lost.** I had no code to read, no data model and no API docs, only the App Store build running on a current iPhone. Every "before" on this page is a behavior or a screenshot, not a diff.

## Findings

I used the 2014 build as a user would and listed what was wrong. The list started at nine items. Most were symptoms of four problems:

{% include shots.html items=page.before_shots %}

1. **Navigation doesn't work like iOS.** Every screen has a "Home" text link in its header, which returns you to the start. There's no back stack, no swipe back and no tab bar, so you can only go all the way home, never one step back.
2. **The catalog is a menu, not a catalog.** You reach courses through a list of category headers, with no search. Each category is one long page of text blocks, each with an "Add to training list" switch. A fixed footer with the running totals and a "Send to AATC" link covers the bottom of every catalog screen.
3. **The inquiry form doesn't ask what you want.** "Send Inquiries" asks for your name and contact number, then "Proceed". It never asks which courses you're interested in or when you'd like to start, so the center has to call you back just to find out. This is a product problem, not a visual one, and it drove the biggest change in the rebuild: the training list and the request became one flow.
4. **General UI issues.** The app runs letterboxed, scaled up from an older screen size. The icon artwork has its own border and corner radius, so the system mask frames it a second time. The launch screen is the base project's default. Text truncates, and the loading spinner sits off-center. Each of these is small, but together they show an app that was never updated after 2014.

## Constraints and scope

- **No source.** The rebuild is a new codebase, not a port. The 2014 app could only be compared by behavior, so the decision to rebuild was effectively made for me. What I did decide was [the framework and the minimum iOS version](https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0001-rebuild-instead-of-port.md).
- **No backend.** I don't have access to whatever served the original app. The catalog content is bundled as JSON, the training list is saved to a local file, and booking goes to a mock service. The architecture therefore had to make the seam explicit: one place per data source where a real backend replaces the stand-in, with no view or controller changes.
- **iOS 18 minimum.** That's the current version minus two, and the lowest version with SwiftUI's `Tab` API. Older devices keep the last compatible build, which is the 2014 app, still on the App Store.
- **No third-party dependencies.** SwiftUI, Observation and Swift Testing cover everything an app this size needs.
- **Built solo, with an AI pair.** I set the architecture, the conventions and the product decisions, and Claude Code implemented them in small phases that I reviewed before each commit. More on how that worked [below](#working-with-ai).
- **Not rebuilt:** the static "What's New", "About Us" and "Contact Us" screens. Contact details are now part of the booking request, where the center actually needs them.

## What changed for users

Each change answers one of the findings.

### 1. Tabs and a back stack

The app has three tabs: Home, Courses and Book. Each tab has its own `NavigationStack`. Tapping a course pushes its details, and the back button or a swipe returns you one step. Each tab keeps its place when you switch away and back. There's no "Home" link anywhere, because the tab bar does that job.

### 2. A catalog you can search

Courses is a grid of all 28 courses, each with its own icon, and a search field that filters by name. A course's detail screen shows its category, hours and description, with a single "Add to training" button. That button replaces the switch that every course had in 2014. Home's "Popular" and "New" rows open the same detail screen.

### 3. One flow from "I want this" to "the center knows"

The training list and the inquiry form are now one flow. Courses you add appear in the Book tab under a summary of trainings, days and hours. The summary keeps the 2014 footer's rule of 8 hours to a training day. You swipe to remove a course. "Submit Request" opens a sheet with the selected trainings and their total, your contact details, a preferred start date and notes, and it returns a reference number. The request now says what you want, who you are and when you'd like to start, so nobody has to call you back just to ask.

### 4. The general fixes

The app runs full screen, edge to edge, with content inside the safe areas. The icon is built in Icon Composer for the current system mask, and the launch screen uses the brand color and logo. Text scales with Dynamic Type. Body text wraps instead of truncating, and grid cards cap course names at two lines so the grid stays even, with the full name one tap away (see [Accessibility](#accessibility)). Loading and error states are standard system views (`ProgressView`, `ContentUnavailableView`), so they're centered by construction.

{% include shots.html items=page.after_shots %}

## Architecture

Every feature folder (`Home/`, `Courses/`, `Book/`) is layered the same way:

```
View  ──▶  Controller (@Observable)  ──▶  Service protocol  ──▶  implementation
                                                                  (bundled JSON, local file, mock)
```

- **Views** own their controllers as `@State` and hold no data logic.
- **Controllers** are `@Observable`. Each one gets its service through `init`, behind a protocol, and exposes what the screen needs as state.
- **Services** are the only code that touches data. Each one is the single place where a real backend would replace today's stand-in.
- **Shared state** is kept to one object. Courses writes to the training list and Book reads it, so a single `TrainingListController` is owned by the `App` and injected with `.environment(_:)`. Nothing else crosses features.
- **Concurrency:** the target sets `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`. UI-facing types are main-actor by default, without `@MainActor` spread through the code, and anything that has to leave the main actor must be marked `nonisolated` explicitly.

The training list's protocol shows the seam. It offers only the operations a backend would, and every one returns the whole list with its totals:

```swift
protocol TrainingListServiceProtocol {
  func fetch() async throws -> TrainingList
  func add(_ item: TrainingListItem) async throws -> TrainingList
  func remove(ids: Set<TrainingListItem.ID>) async throws -> TrainingList
}
```

## Key decisions and tradeoffs

Every decision with a credible alternative is written down in the repo as a [decision record][log], with the options I considered, what I chose and what it costs. Here are the ones that shaped the app. The three I reversed are the most useful, so they're here too.

<div class="decision" markdown="1">

### 1. Rebuild in SwiftUI, with iOS 18 as the minimum

**Chose:** a new SwiftUI app targeting iOS 18 ([0001][0001]).

**Why:** with no source, a "port" would have meant recreating screens the review had already marked for redesign. The app is small and has little custom UI, so SwiftUI's defaults (tabs, push navigation, search, sheets) cover nearly all of it, and it's what I work in every day. iOS 18 is the current version minus two, and the lowest with the `Tab` API. iOS 17 would have reached one more year of devices, but at the cost of the older `.tabItem` API. UIKit would have given me layout control that an app this size doesn't need.

**Cost:** there's no code lineage, so this page can't show diffs. Devices that can't run iOS 18 keep the 2014 build. I'll revisit the minimum when the app needs a newer API, or when iOS 18 falls more than two versions behind.

</div>

<div class="decision" markdown="1">

### 2. A protocol in front of every data source, even static JSON

**Chose:** the same View → Controller → service protocol → implementation layering for every feature, including Home's bundled JSON, which gets one service per section ([0002][0002]). The services also own the business rules. In the training list, that's no duplicates, removal by ID, and the summary totals ([0004][0004], [0009][0009]).

**Why:** one pattern applied everywhere is simpler than deciding case by case which data source deserves a seam. The protocol is where a backend plugs in, and it's also what the tests fake. The rules a server would enforce live where the server call would be, so they'd move out of the app along with it. Moving the summary into the service also removed a real bug risk: the Book tab and the Submit Request sheet each calculated their own totals, and they could disagree.

**Cost:** more types than a JSON-only app strictly needs, especially in Home. Every change to the list is a full read-modify-write of a file, which is fine for a handful of courses and wouldn't be for hundreds.

</div>

<div class="decision" markdown="1">

### 3. I reversed how the training list is saved

**Started with:** saving full `Course` values in the training list ([0003][0003]). `Course` was already `Codable`, so saving was a single encode call, and the list rendered without loading the catalog first.

**Review found:** the save format *was* the catalog model. Adding or renaming a required field on `Course` would make every saved list fail to decode, so a user's list would be lost, not just out of date. And Book reads only five of the fields it was saving. I hadn't considered the schema coupling when I made the first call.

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

**Cost:** the displayed fields can go stale, so a backend should validate the IDs it receives. Lists saved in the old format don't decode. That was acceptable only because the rebuild hadn't shipped, and it's the kind of thing I'd never accept after release.

</div>

<div class="decision" markdown="1">

### 4. I removed a safety net nobody asked for, in two steps

**Started with:** a confirmation dialog for every deletion ([0006][0006]), because a swipe is easy to trigger by accident.

**Review found:** the confirmation was a UX default ("deletions should be confirmed"), not a fix for a problem anyone had observed. In Edit mode it asked twice: once with the Delete button, and again in the dialog. And the catalog is small and searchable, so re-adding a course removed by mistake is cheap.

**Then:** a "Remove" button on each row plus swipe, neither one confirmed ([0010][0010]). After building it, I could see that a red button on every row of a short list only duplicated the swipe.

**Chose:** swipe-to-delete only ([0011][0011]). It's the platform convention for lists, and it's one way to do one thing.

**Cost:** there's no undo, and removal is less discoverable for people who don't know about swipe. If that turns out to be a problem, the next step is a context menu, not a dialog. I rewrote one interaction twice, and the records are what made that cheap: once the reasoning was written down, it was easy to see it didn't hold up.

</div>

<div class="decision" markdown="1">

### 5. Failure is a state, not a log line

**Problem:** the first controllers caught errors and printed them. The Courses tab showed the same blank grid while loading as after a failure, with no way to retry. Tests could only check that an array was empty, which looks the same for "still loading", "failed" and "loaded an empty catalog".

**Chose:** one generic state type, shared by every controller that loads data ([0012][0012], [0013][0013]):

```swift
enum LoadState<Value: Codable> {
  case loading
  case success(Value)
  case error(String)
}
```

Views switch on it to show a spinner, the content, or an error view with "Try Again". I rejected separate `isLoading` / `error` / value properties, because they allow combinations that make no sense, such as loading with an error. It started as an enum on one controller and became shared when Home needed the same thing. Home gets a state per section instead of one for the whole screen, so a failed section fails on its own and "Try Again" reloads only that section.

The training list was harder, because it changes as well as loads ([0014][0014]). Every call goes through `.loading` to `.success` or `.error`, and the views that show the list keep the last successful value themselves, so a failed add doesn't blank the screen. A corrupt saved file throws on fetch, so the failure is visible, but the next add or remove starts a fresh list, so one bad file can't lock the user out of their list for good.

**Cost:** views keep their own copy of the last good list, and `LoadState` only holds `Codable` values. The services add a simulated delay of about a second, so these states actually show up in use instead of only in theory.

</div>

<div class="decision" markdown="1">

### 6. Test what runs on the device, and nothing else

**Chose:** controllers are tested through their protocols with fakes, and the only service tested directly is the training list's, because its rules run on the device ([0007][0007]). Anything that writes to disk uses a temporary location.

**Why:** the other services are stand-ins for backend calls. A test that reads the app's bundled JSON tests the data, not the code, and it breaks every time the content is edited. An early round of tests did exactly that, and I removed them.

**Cost:** content mistakes, like a Home row that points at a course ID that doesn't exist, only show up at runtime as a missing card. When a real backend arrives, its contract belongs in contract tests against that backend.

</div>

Smaller calls are in the log too. One example is bundling the 28 course icons as vector assets instead of fetching them, because the catalog is bundled already and there's no server to host them ([0015][0015]).

## Accessibility

I checked every screen at the default text size and at larger Dynamic Type sizes. Here are the two densest screens:

{% include shots.html items=page.a11y_shots %}

- **Every font is a text style** (`.headline`, `.subheadline` and so on), never a fixed point size, so all text scales with the user's setting.
- **The detail screen reflows.** The title wraps, the description wraps in full, and the "Add to training" button grows with its label.
- **The grid keeps two columns and caps course names at two lines,** so the cards stay aligned. That's a deliberate tradeoff, and the full name is always one tap away.
- **Course icons are decorative,** so they're hidden from VoiceOver. The course name next to each one is already text, and reading the icon too would only add noise.
- **Native components where possible:** the tab bar, search, swipe-to-delete, the form and the empty and error views all come with the system's accessibility behavior, which a custom control would have had to recreate.

## Verification

The suite has 36 tests in 7 suites, written with Swift Testing, and all of them pass. Controllers are tested through their protocols with small fakes: `Stub*Service` types that return a canned `Result`, and a `RecordingBookingService` that captures the request it was sent. Email validation uses parameterized tests over valid and invalid inputs.

The training list service is the one service tested directly, because its rules run on the device. This test pins down the recovery behavior from decision 5:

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

Some things are deliberately untested. Bundled content and the mock backend calls aren't tested, for the reasons in decision 6, and there are no UI tests yet. The suite runs locally; CI is next on the list.

## Working with AI

I built this with Claude Code, and I'd rather be specific about the split than vague. I owned the architecture, the conventions and every product decision, and I reviewed every change before committing it. The AI wrote most of the implementation and the first drafts of the docs. What made that work was making its output easy to review:

- **Scoped context.** A root [`CLAUDE.md`](https://github.com/kicortez/GetCertified/blob/main/CLAUDE.md) holds the project-wide rules: actor isolation, the project file format, conventions. Each feature folder has its own `CLAUDE.md` with that feature's layering and invariants, so the AI works with the rules for the code it's touching and not much else.
- **Phases that end in a commit.** Each phase was sized to one reviewable commit and stopped for me before the next one began. The [commit history](https://github.com/kicortez/GetCertified/commits/main) reads that way.
- **Decision records as the review surface.** Reasoning is hard to review when it's spread across a chat and a diff, and easy when it's one page with options, a choice and a cost. The first seven records were drafted after the fact from the code and the history, and I went through them one by one. Several gave reasons I'd never had. One was a confident rationale for putting the Book summary at the top, which was really a judgment call, and [the record now says so](https://github.com/kicortez/GetCertified/blob/main/docs/decisions/0005-book-summary-at-top.md). Reviewing them is also what surfaced the schema problem in decision 3 and the delete confirmation in decision 4. Both reversals came out of that review.

Concrete corrections I made along the way:

- **Tests:** an early batch asserted on the app's bundled JSON. They passed, and they tested nothing about the code, so I removed them and wrote the testing rule down (decision 6).
- **Naming:** the AI called the user's list a "cart". It's a training list. That's the center's word, and the 2014 app's own label, so it's now the name in the code too (`TrainingListService`, `TrainingListController`).

## What's next

- **A real backend.** Each service is the swap point. The training list would move its rules and totals to the server, and the backend's contract belongs in contract tests there. The server should also validate the IDs in saved snapshots, since those can go stale.
- **CI:** a GitHub Actions workflow that runs the suite on every push.
- **Course details from the Book tab.** The training list stores a slim snapshot, so opening a course from Book needs a lookup or a fetch by ID. That gets its own decision record when it's built.
- **Training list file I/O off the main actor** if lists ever grow past a handful of items.
- **Home at accessibility text sizes.** Home's horizontal course cards have a fixed size, and they're the next screen to check at the largest sizes.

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
