# React Native (Expo) — platform notes for the ITG integration skill

Owner: Android platform owner (Android side), Apple platform owner (iOS side)

> Only things the agent cannot learn from the Developer Guide belong here.
> **No SDK facts** (class names, artifact coordinates, versions) — those stay in GitBook.

Covers: React Native apps built with Expo, for Android and iOS. The guide does not cover TV targets
(react-native-tvos), web, or bare React Native without Expo modules.

**Android rules:** apply the [Android host-controls and input rules](android.md#android-rules-host-controls-and-input)
to both JS host code and the native Android view.

**How ITG works in React Native — read this first.** There is no npm package and no JS API. ITG is integrated
in **native code** inside an **Expo native module view** (Kotlin for Android, Swift for iOS): the native view
holds a native player with the ITG overlay on top, and JS only renders that view and passes props.
The JavaScript layer never talks to ITG. So this file works together with `platforms/android.md` and
`platforms/apple.md` — read both.

## Guide pages (always latest)

Base: `https://inthegame.gitbook.io/inthegame-docs/developers-guides/`

| Purpose | Path |
|---|---|
| Integration | `integration-by-platform/react-native-expo/quick-integration-react-native-expo.md` |
| Init parameters | `integration-by-platform/react-native-expo/init-parameters-react-native-expo.md` |
| Platform overview | `integration-by-platform/react-native-expo.md` |
| Android side (details this page leaves out) | `integration-by-platform/android-tv-and-mobile/android-quick-integration.md` |
| Apple side (details this page leaves out) | `integration-by-platform/apple-tv-and-ios/quick-integration-apple.md` |
| Player adapters | `sdk-interface/plugins-and-adapters/video-player-adapters.md` |
| Analytics listener (native) | `analytics/event-listener-setup/android-tv-and-mobile.md`, `analytics/event-listener-setup/apple-tv-and-ios.md` |
| **Android native player recipe (Expo module, Media3 + ITG)** | `integration-by-platform/react-native-expo/android-native-player-recipe.md` — the step-by-step for the Android side; versions and class names live there, not here |
| **Known issues & limitations** | `integration-by-platform/react-native-expo/known-issues-react-native.md` (plus the Android and Apple pages) |
| **Verify your integration** | `integration-by-platform/react-native-expo/verify-react-native.md` |

## Extra questions to ask the user

- Android, iOS, or both? For Android: mobile, TV (`react-native-tvos`), or both? Do not convert a mobile app into a
  TV app unless asked; a TV target keeps its existing tvos setup and build flags (recipe page).
- **The app's current player is a JS-level package (see detection). ITG needs a native player inside a native
  module view. Is replacing the player screen's video component acceptable?** Ask before writing anything.
- **How is the app built — Expo Go, or development builds / prebuild (EAS or local)?** Native code cannot run in
  Expo Go; if the team only uses Expo Go, they must move to development builds first.

## How to detect the setup from the code

- **Project:** `package.json` (`expo`, `react-native` versions, player package), `app.json` / `app.config.*`
  (plugins, `newArchEnabled`), `eas.json`; whether `android/` and `ios/` are committed (bare / prebuilt) or
  generated (managed — native edits there are lost on the next prebuild).
- **Player package:** `expo-video`, `expo-av`, `react-native-video`, or an existing native module view.
- **Local modules:** a `modules/` folder with `expo-module.config.json` — the place a new native view belongs.
- **Player screen:** the component that renders the video and receives the title (slug source); the navigation
  library (expo-router / React Navigation) that mounts and unmounts it.

## Loading the SDK

- **Put ITG in a local Expo module** (e.g. created with the Expo module scaffolding under `modules/`), not by
  hand-editing generated `android/` / `ios/` folders — in a managed project those edits are wiped by prebuild.
- **Android:** dependencies go in the module's (or app module's) `build.gradle` as the guide lists — core,
  the Media3 adapter, Media3. ITG's Maven repository must also be visible to the build; in a managed project
  that needs a config plugin or `expo-build-properties`, not a manual edit. Rules in `platforms/android.md` apply.
- **iOS:** the Apple SDK is installed with **Swift Package Manager** — there is no CocoaPods option. If a page
  shows a pod dependency line, ignore it. The guide does not yet say how an Expo native module links the
  Swift package: **ask ITG support for those steps before writing the iOS side**, and do the Android side
  meanwhile. Do not invent a linking method.
- Nothing ITG-related is added to `package.json`.
- After adding: `npx expo prebuild` (managed) and a development build for each platform must succeed before
  any further code (`npx expo run:android`, `npx expo run:ios`).

## Player: which path, container, fullscreen

- **Path:** only one is documented — a native player (Media3 on Android, AVPlayer on iOS) created inside the
  Expo module view, with ITG attached through the matching adapter. A JS-level player on the player screen is
  **replaced** by this native view; it can stay on other screens. Other native players → the adapter list;
  none listed → stop.
- **Props:** expose the video URL, content ID (→ slug), virtual channels and vars as view props from JS.
  Build the slug in JS from the title object, or pass the ID and build it natively — one place only.
  Never hard-code a slug or the guide's placeholder URL in native code.
- **Controls:** playback controls come from the native player. RN components absolutely positioned over the
  native view (custom controls, headers) can cover the ad or take touches — keep them out of the player area.
- **Container:** give the native view a fixed-size style in JS (explicit `aspectRatio` / `height`, or `flex: 1`
  in a full-screen container) — not auto-height inside a `ScrollView`. The guide's Android sample includes a
  layout workaround for views resized from JS; keep it.
- **Fullscreen / rotation:** not covered by the guide. Resize the same native view to fill the screen from JS
  (and lock orientation with the app's orientation library); avoid the native player's own fullscreen, which
  may leave the overlay behind.
- **Lifecycle:** the Android sample ties ITG to the view's attach / detach and releases the player on detach.
  The iOS sample has no teardown — release the player and ITG controller when the view is removed, and check
  audio stops after navigating away. App background / resume is not covered — test it.
- **New title:** remount the view (`key={title.id}`) so the native side inits again with the new slug, unless
  the guide documents a prop-driven switch.

## Back and keys

- Not covered by the guide for React Native. On Android, hardware Back should close an open ad before the
  screen: apply the Android page's back-press call from the native view / host activity and only let JS
  navigation handle Back when ITG did not. If this cannot be wired cleanly, say so and ask ITG support.
- TV remote / focus: not covered. Do not claim TV support.

## Process traps

Limitations (Expo Go, iOS package linking, fullscreen, TV) are on the **Known issues & limitations** page.
Below: process traps.

- Trying to `npm install` an ITG package or call ITG from JS — neither exists.
- Running in Expo Go → native module missing / blank view.
- Native edits made in a generated `android/` or `ios/` folder → lost on the next prebuild.
- Placeholders left in native code (video URL, account ID, slug).
- **iOS sample values:** take the environment value and the import name from the Apple quick integration page.
  If the React Native page disagrees with it, the Apple page wins. If the import still does not compile, say so
  and ask ITG support for the current module name.
- Sample IDs in code: never keep an account ID or channel slug that came from a sample — use the user's.
- JS reload does not rebuild native code — rebuild the development build after every native edit.
- New Architecture (Fabric) is not mentioned by the guide — if `newArchEnabled` is on and the view misbehaves,
  report it rather than switching the app's architecture.
- The recipe page's dependency versions are an observed combination at the time of writing, not a contract — use
  the versions the current guide states; keep Media3 artifacts aligned.
- Where the guide is silent, do not improvise — ask ITG support.

## When to stop and send the customer to ITG support

- The user will not replace the JS player with a native view, or cannot move off Expo Go.
- Bare React Native without Expo modules, react-native-tvos, or web targets.
- iOS: no documented way to link the Swift package from the Expo module (ask for the steps; do not improvise).
- SDK initializes on an existing channel but no creative renders.

## Verification specifics

**With the ITG Admin MCP connected.** `SKILL.md` step 5 runs the test: the user says what they saw, then you
confirm from the account. These are the React Native parts of it.

- **Loaded:** prebuild and the development build succeed on each platform with ITG dependencies resolved.
- **Ad:** pause from the native player controls → pause ad renders inside the view; no RN component covers it.
  Rotate and re-check. Navigate away and back → one player, one overlay, no leftover audio.

**Troubleshooting, and the path without the MCP.** Use these when a check in step 5 fails, or as the checks
themselves when the MCP is not connected.

- **Init + events:** native logs — Logcat (Android) / Xcode console (iOS); the Metro console shows nothing from
  ITG. Enable the native logging flag in debug; implement the native analytics callback from the Android /
  Apple listener pages and log each event.
- Reference: the sample app repository linked from the integration page (it has a dedicated Expo branch).
