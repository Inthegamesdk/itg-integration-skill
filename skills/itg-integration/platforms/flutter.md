# Flutter — platform notes for the ITG integration skill

Owner: Android platform owner

> Only things the agent cannot learn from the Developer Guide belong here.
> **No SDK facts** (class names, artifact coordinates, versions) — those stay in GitBook.

Covers: Flutter apps for Android and iOS. The guide does not cover Flutter on TV (Android TV / tvOS) or Flutter web.

**How ITG works in Flutter — read this first.** There is no Dart package. ITG is integrated in the app's
**native code** (Kotlin under `android/`, Swift under `ios/`): a native player plus the ITG component are wrapped
together in one **platform view**, and Dart only embeds that view. Dart code never calls ITG directly.
So this platform file works together with `platforms/android.md` and `platforms/apple.md` — read both.

**Android rules:** apply the [Android host-controls and input rules](android.md#android-rules-host-controls-and-input)
to both Dart host code and the native Android platform view.

## Guide pages (always latest)

Base: `https://inthegame.gitbook.io/inthegame-docs/developers-guides/`

| Purpose | Path |
|---|---|
| Integration | `integration-by-platform/flutter/quick-integration-flutter.md` |
| Init parameters | `integration-by-platform/flutter/init-parameters-flutter.md` |
| Platform overview | `integration-by-platform/flutter.md` |
| Android side (details the Flutter page leaves out) | `integration-by-platform/android-tv-and-mobile/android-quick-integration.md` |
| Apple side (details the Flutter page leaves out) | `integration-by-platform/apple-tv-and-ios/quick-integration-apple.md` |
| Player adapters | `sdk-interface/plugins-and-adapters/video-player-adapters.md` |
| Analytics listener (native) | `analytics/event-listener-setup/android-tv-and-mobile.md`, `analytics/event-listener-setup/apple-tv-and-ios.md` |
| **Known issues & limitations** | `integration-by-platform/flutter/known-issues-flutter.md` (plus the Android and Apple pages) |
| **Verify your integration** | `integration-by-platform/flutter/verify-flutter.md` |

## Extra questions to ask the user

- Android, iOS, or both?
- **The app's current player is a Dart package (see detection). ITG needs a native player inside a platform
  view. Is replacing the player screen's video widget with a native platform view acceptable?** Ask this before
  writing anything — it is the biggest change the integration makes.
- iOS: does the project use CocoaPods or Swift Package Manager for native dependencies?

## How to detect the setup from the code

- **Project:** `pubspec.yaml` (Flutter/Dart constraints, player package), `android/app/build.gradle(.kts)`,
  `android/settings.gradle`, `ios/Podfile`, `ios/Runner.xcodeproj`.
- **Player package:** `video_player`, `chewie`, `better_player`, `media_kit`, `flick_video_player`, or an existing
  `AndroidView` / `UiKitView` / `PlatformViewLink` wrapping a native player (the easy case).
- **Player screen:** the widget that builds the video and where the title's URL / ID is passed in (slug source).
- **Host activity:** `android/app/src/main/.../MainActivity` — the guide's code assumes a standard
  `FlutterActivity`; note if the app uses `FlutterFragmentActivity` or an add-to-app setup.
- **Existing channels:** any `MethodChannel` / platform-view factory registrations already in the native code.

## Loading the SDK

- **Android:** repository + dependencies in the `android/` Gradle files — the core artifact, the Media3 adapter and
  Media3 itself, as the Flutter page lists; rules in `platforms/android.md` → "Loading the SDK" apply
  (exactly one adapter, sync before coding).
- **iOS:** the guide says CocoaPods or Swift Package Manager but gives no Podfile lines. Use the Apple page's
  install steps; if the project is CocoaPods-only and the guide gives no pod, stop and ask ITG support.
- Nothing is added to `pubspec.yaml`. If you find yourself looking for an ITG pub package, re-read the guide.
- After adding: `flutter build apk --debug` (and `flutter build ios --debug --no-codesign` on a Mac) must pass
  before any further code.

## Player: which path, container, fullscreen

- **Path:** only one is documented — a native player (Media3 on Android, AVPlayer on iOS) with ITG, exposed as a
  platform view. If the app already wraps a native player in a platform view, add ITG to that native view.
  If the app uses a Dart player package, the player screen's video widget is **replaced** by the platform view;
  the Dart package can stay for other screens (trailers, previews). Other native players → the adapter list;
  none listed → stop.
- **Wiring:** register a platform-view factory natively, then embed it in Dart with the matching view type
  string — the guide's view type is a placeholder; the Dart and native strings must be identical.
- **Passing the title:** send the video URL, the content ID (→ slug), virtual channels and vars from Dart to
  native as platform-view creation params. Build the slug in Dart from the title object, or pass the title's
  ID and build it natively — one place only. Never hard-code a slug in the native code.
- **Controls (Android):** preserve the host's Flutter/native controls and input behavior under the Android
  overrides above. Investigate overlap through the documented platform-view/container setup.
- **Controls (iOS):** playback controls now come from the native player view, not Flutter widgets. Flutter widgets
  stacked over a platform view (custom controls, gradients, back buttons) can cover the ad or steal touches —
  remove overlays that sit above the player area, or keep them clear of it.
- **Container:** give the platform view a fixed-size box in Dart (`AspectRatio` / `SizedBox` / full-screen) —
  not an unconstrained or scrolling parent. Squeeze-back happens inside the native view; do not resize the
  Dart box while an ad is showing.
- **Fullscreen / rotation:** not covered by the guide. Do it by resizing / re-routing the *same* platform view
  to fill the screen (and locking orientation in Dart) — the native player's own fullscreen may leave ITG behind.
- **Lifecycle:** dispose the native view when the Dart widget is disposed, as the guide's sample does (it
  releases the player and tells ITG). App background / resume is not covered — test it; if the ad or audio
  misbehaves after resume, ask ITG support.
- **New title:** push a new route / rebuild the platform view with a new key and new creation params, so the
  native side inits again with the new slug.

## Back and keys

- Android Back must reach ITG first: the guide forwards it over a method channel and only pops the route if ITG
  did not handle it. The guide's Dart sample uses `WillPopScope`, which newer Flutter versions deprecate — use
  the app's own pattern (`PopScope`) with the same logic.
- TV remote / focus: not covered for Flutter. Do not claim TV support.

## Process traps

Limitations (no Dart package, fullscreen/rotation/background not covered, no TV) are on the **Known issues &
limitations** page. Below: process traps.

- Looking for a Dart API or pub package — there is none.
- View type string differs between Dart and native → blank view, no error.
- Placeholders left in native code (account ID, slug, empty video URL fallback).
- Android code that assumes `FlutterActivity` used in an app with a different host activity.
- Hot reload does not pick up native changes — do a full rebuild after every native edit.
- Where the guide is silent, do not improvise — ask ITG support.

## When to stop and send the customer to ITG support

- The user will not replace the Dart player with a native platform view.
- Flutter web, desktop or TV targets.
- iOS project that cannot take the dependency the guide describes.
- SDK initializes on an existing channel but no creative renders.

## Verification specifics

**With the ITG Admin MCP connected.** `SKILL.md` step 5 runs the test: the user says what they saw, then you
confirm from the account. These are the Flutter parts of it.

- **Loaded:** `flutter build apk --debug` / iOS build succeeds with the ITG dependencies resolved.
- **Ad:** pause from the native player controls → pause ad renders inside the player box; no Flutter widget
  covers it. Rotate the device and re-check. Press Android Back with an ad open → ad closes, route stays.
- **Android controls/input:** run the Android host-controls/input verification for both Dart and native code.
  Use only the documented Android Back bridge; do not duplicate SDK key/focus handling in Dart.

**Troubleshooting, and the path without the MCP.** Use these when a check in step 5 fails, or as the checks
themselves when the MCP is not connected.

- **Init + events:** native logs — `flutter run` output, or Logcat (Android) / Xcode console (iOS). Enable the
  guide's native logging flag in debug; implement the native analytics callback from the Android / Apple
  listener pages and log each event.
- Reference: the sample app repository linked from the integration page.
