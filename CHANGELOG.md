# Changelog

All notable changes to `flutter_firstrun_kit`. The kit is sold as source; each
release is a complete drop-in replacement for `lib/`.

## 1.0.0 — 2026-12-02

First release.

### Onboarding

- `OnboardingStep` — id, eyebrow, title, body and one of five
  `OnboardingArtwork` values. Copy is validated at assembly time.
- `OnboardingController` — index, progress, `next` / `back` / `skip` / `jumpTo`
  / `syncPage`, and a one-shot `OnboardingOutcome` (`completed` / `skipped`)
  that ignores further moves.
- `FirstRunOnboarding` — swipeable `PageView` with progress dots, Skip, Back and
  a two-line primary button. Ownership of the controller is optional.
- `OnboardingArtworkPainter` — orbit, shield, speed, library and spark drawn with
  `CustomPainter` from the `ColorScheme`; no image assets, no build step.

### Permission priming

- `PermissionKind` (eight common permissions) with icons, short labels and the
  Settings path for each.
- `PermissionStatus` — granted, denied, permanently denied, restricted, limited,
  unknown.
- `PermissionOutcome` — granted, limited, denied, permanentlyDenied, restricted,
  deferred, failed.
- `PermissionController` — one card at a time, outcomes per kind, busy guard
  against double prompts, platform-error retry, `openSettings`,
  `recheckAfterSettings`, `notNow`, `skipAll`, and a `PermissionSummary` passed
  to `onFinish` exactly once.
- `PermissionGateway` interface plus `ScriptedPermissionGateway` for demos and
  tests.
- `FirstRunPermissionFlow` — icon medallion, reason, footnote, error notice with
  Retry, persistent-denial recovery card, and `AppLifecycleState.resumed`
  re-check.

### Feature tour

- `TourStep` — `GlobalKey` anchor, copy, rounded/circle spotlight, padding,
  placement hint, `showBack`.
- `TourController` — steps, `next` / `back` / `skip` / `jumpTo`, one-shot
  `TourResult`.
- `TourGeometry` — pure functions for the spotlight rect (clamped, refused when
  the target is a sliver or has scrolled away) and the card placement (below,
  above or centred, with a maximum height).
- `FirstRunTourOverlay` — dimmed scrim with a path-subtracted cut-out, animated
  ring, card that measures the anchor every build, scrolls internally at large
  text scales, honours safe areas and keyboard insets, and traps the back
  gesture into Skip.
- `FirstRunTour.start` — inserts the overlay in the root overlay and resolves
  with the result.

### First-run gate

- `FirstRunRecord` — versioned onboarding state, tour flag, skipped flag,
  completion time; tolerant JSON parsing that never throws on corrupt data.
- `FirstRunStore` / `MemoryFirstRunStore` — persistence seam for
  `shared_preferences` or any database.
- `FirstRunService` — `needsOnboarding`, `completeOnboarding`, `completeTour`,
  `reset`, with serialised writes so two completions cannot lose each other.
- `FirstRunGate` — loading state, error fallback to the app, `replay()`.
- `FirstRunSettingsTile` — replay onboarding, replay tour, reset.

### Theme and demo

- `FirstRunTheme` — light and dark from one seed, optional `fontFamily`,
  status-bar and navigation-bar styling.
- *Lumen* demo app — a habit tracker running the full first-run flow, including a
  permanently denied camera prompt and a four-step tour with replay.

### Quality

- `flutter analyze`: no issues.
- 179 tests: controllers, geometry at nine screen sizes, permission outcomes,
  storage concurrency and corruption, widget layout at 320 dp with 2.0× and
  3.0× text in light, dark and RTL, keyboard insets.
- The deliverable ZIP is unpacked into a clean directory and re-tested before
  release.
