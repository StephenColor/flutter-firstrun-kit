# FirstRun Kit for Flutter

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**Onboarding, permission priming and a spotlight tour that survive real devices.**
A carousel with painted artwork, a permission flow that knows the difference
between "not now" and "never again", and coach marks that follow the widget they
point at — with **zero third-party dependencies**.

<p align="center">
  <img src="showcase/nine-screens.png" alt="Nine screens: onboarding light and dark, permission primer, permanent-denial recovery, home, and two spotlight tour steps" width="900">
</p>

> **This repository is the showcase.** The full source is a commercial kit:
> **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-firstrun-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-firstrun-kit)** ·
> [Codester — $15](https://www.codester.com/items/77939/firstrun-kit-flutter-onboarding-tour-ui)

## Why another onboarding kit

Every app has to answer the same three questions in its first minute, and almost
every app answers them badly:

1. **What is this?** A carousel is easy to build and easy to get wrong: it
   overflows at a 3.0× text scale, the illustration is a placeholder PNG, and
   Skip is missing on the last page.
2. **Can I trust you?** A raw system prompt with no explanation gets denied — and
   on iOS the first denial is already permanent: the system shows the dialog once
   and only Settings can undo it (Android 11+ stops asking after the second
   denial). The reason has to come first, and a permanent denial has to lead
   somewhere other than a dead end.
3. **Where is everything?** A tour whose card covers the button it explains is
   worse than no tour.

FirstRun Kit implements the awkward states instead of skipping them: the
permanently denied permission, the widget that scrolled away, the 320 dp phone at
3.0× text, the user who taps Next twice.

<p align="center">
  <img src="showcase/screen-1-onboarding-welcome.png" width="250">
  <img src="showcase/screen-2-onboarding-privacy-dark.png" width="250">
  <img src="showcase/screen-6-permission-recovery-dark.png" width="250">
</p>

## What is in the kit

| | |
| --- | --- |
| **Onboarding** | Swipe or buttons, progress dots, Skip, Back, five `CustomPainter` illustrations (no image assets), responsive artwork, optional controller with progress and outcome |
| **Permissions** | One honest reason per permission, "Not now", busy guard against double prompts, retry when the platform call fails, permanent-denial recovery with the Settings path, automatic re-check on app resume, pluggable `PermissionGateway` |
| **Feature tour** | Coach marks anchored to any `GlobalKey`, a real path-subtracted spotlight, automatic above/below card placement, scroll-into-view, safe-area and keyboard handling, missing-anchor fallback |
| **First-run gate** | Versioned JSON record, onboarding and tour completion flags, serialised writes, replay from Settings, pluggable store interface |
| **Theme** | Light and dark from one seed colour, optional font family, status and navigation bar styling, 48 dp touch targets |
| **Demo** | *Lumen*, a habit tracker running the whole flow, including a permanently denied camera prompt |
| **Quality** | `flutter analyze` clean, **180 tests**, 320 dp at 2.0× and 3.0× text, light/dark, RTL, keyboard insets, ZIP re-tested from a clean directory |

## The parts that are usually skipped

**Permanent denial is not a denial.** After the OS stops showing the dialog —
immediately on iOS, after the second refusal on Android 11+ — the card becomes the
Settings path, an "Open Settings" button, "I turned it on", and
"Not now" — and the status is re-read when the app resumes.

**A failed platform call is not a skip.** If the gateway throws, the request stays
on screen with Retry. Two taps produce one system prompt.

**The tour measures, it does not guess.** A missing anchor, a target that
scrolled away, or a target smaller than 24 px on screen centres the card and
draws no spotlight, instead of pointing at a stale rectangle.

**The gate writes before it navigates.** `FirstRunGate` waits for the record to be
written, serialises writes so a tour completion cannot overwrite the onboarding
version, and shows the app rather than trapping a user when storage fails.

## How it is tested

```bash
flutter pub get
flutter analyze        # No issues found!
flutter test           # 180 tests
```

The suite covers controller transitions, tour geometry at nine screen sizes,
every permission outcome, storage corruption and concurrent writes, and widget
layout at 320 dp with 2.0×/3.0× text in light, dark and RTL. The deliverable ZIP
is unpacked into a clean directory and re-tested before each release.

## Screens

<p align="center">
  <img src="showcase/screen-3-onboarding-setup.png" width="200">
  <img src="showcase/screen-5-permission-primer.png" width="200">
  <img src="showcase/screen-8-tour-streak.png" width="200">
  <img src="showcase/screen-9-tour-add-dark.png" width="200">
</p>

More in [`showcase/`](showcase).

## Requirements

Flutter 3.35+ / Dart 3.9+, Material 3. Works under `Navigator`, `go_router` or a
custom shell. No permission plugin is bundled: implement three methods with the
plugin your app already uses.

## Licence

Commercial licence. One purchase, unlimited applications, modification allowed,
closed-source distribution allowed; reselling or publishing the source is not.
The full terms ship with the kit.

Flutter and Dart are trademarks of Google LLC. This kit is not affiliated with
Google.

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,731 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-firstrun-kit) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-firstrun-kit">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | **FirstRun Kit** *(this kit)* | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
