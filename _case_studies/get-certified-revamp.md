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

## The revamp

I'm rebuilding the app in SwiftUI instead of patching the old Objective-C project. The plan comes straight from the findings: every change below fixes something on that list.

### 1. A new app icon

The old icon was clipped incorrectly by the system. The new one is designed for the current iOS icon grid and mask, so it sits correctly on the Home Screen and adapts to the system's light, dark, and tinted appearances.

### 2. A real launch screen, edge to edge

The app still opened on the default launch screen from the base project, and it didn't fill the display. I'm replacing it with a branded launch screen and making the app full screen, edge to edge, with content laid out within the safe areas.

### 3. Conventional navigation

Getting around depended on a Home button, which isn't how iOS apps work. The revamp uses standard push navigation throughout: you drill into a screen, and the back button or a swipe takes you back to where you came from.

### 4. Reworking the key screens

This is the biggest part of the work:

- **Home**: a proper starting point for the app.
- **Search**: find a course directly instead of browsing for it.
- **Catalog listing**: a modern list that replaces the dated catalog browsing.
- **The small things**: no more truncated text, a centered loading indicator, no awkward switch and footer, and consistent alignment and spacing across every screen.

## Results
