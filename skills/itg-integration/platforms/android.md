# Android TV & Mobile — platform notes for the ITG integration skill

Owner: Android platform owner

> Only things the agent cannot learn from the Developer Guide belong here.
> **No SDK facts** (class names, artifact coordinates, versions) — those stay in GitBook.

Covers: Android TV, Fire TV, Android phones and tablets (Kotlin/Java, Views or Compose).

## Android rules: host controls and input

`SKILL.md` defers to this file for remote, focus, Back, PiP and control handling. These rules apply to Android
Views and Compose, including the Android side of Flutter and React Native.

- **Preserve host controls:** never hide or disable player controls, dismiss playback dialogs, or suppress
  host input just because ITG content appears. Do not use ad-visibility callbacks or polling for this.
  If controls overlap a creative, inspect the documented container/layering setup; do not hide the controls
  as a workaround.
- **SDK-managed input:** preserve normal Android key dispatch and existing host handlers. Leave the SDK's
  key and focus handling to the SDK. Do not impose a blanket "ITG gets keys first" policy, manually forward
  keys, gate host shortcuts on ad visibility, or add focus save/restore logic that duplicates SDK handling.
- **Documented hooks only:** add host key/focus/Back hooks only when the live guide explicitly requires them
  for the selected integration path; see "TV remote and Back" below. Container and fullscreen layout fixes
  are the only player changes allowed beyond the guide. Do not modify unrelated code.

## Guide pages (always latest)

Base: `https://inthegame.gitbook.io/inthegame-docs/developers-guides/`

| Purpose | Path |
|---|---|
| Integration (Views: Activity / Fragment) | `integration-by-platform/android-tv-and-mobile/android-quick-integration.md` |
| Integration (Media3 + Jetpack Compose) | `integration-by-platform/android-tv-and-mobile/android-media3-compose-integration.md` |
| Custom integration | `integration-by-platform/android-tv-and-mobile/custom-integration-android-tv-and-mobile.md` |
| Init parameters | `integration-by-platform/android-tv-and-mobile/init-parameters-android.md` |
| Platform overview | `integration-by-platform/android-tv-and-mobile.md` |
| Session & lifecycle | `sdk-interface/session-and-lifecycle.md` |
| Visibility / blocking (required for PiP) | `sdk-interface/visibility-controls.md` |
| Player adapters | `sdk-interface/plugins-and-adapters/video-player-adapters.md` |
| Analytics listener | `analytics/event-listener-setup/android-tv-and-mobile.md` |
| **Known issues & limitations** | `integration-by-platform/android-tv-and-mobile/known-issues-android.md` |
| **Verify your integration** | `integration-by-platform/android-tv-and-mobile/verify-android.md` |

## Extra questions to ask the user

- TV, mobile, or both from one codebase?
- Only if not clear from the code: which player, and is the player screen Views or Compose?

## How to detect the setup from the code

- **Build:** `settings.gradle(.kts)` (repositories), module `build.gradle(.kts)`, `gradle/libs.versions.toml`.
- **Player:** dependencies `androidx.media3:*` (Media3), `com.google.android.exoplayer:*` (legacy ExoPlayer),
  Bitmovin, Kaltura, or something else. Find where the player is built and released.
- **UI:** `setContent { }` / `@Composable` player screen → Compose; `PlayerView` in XML / Fragment → Views.
- **TV:** `android.software.leanback` / `LEANBACK_LAUNCHER` in `AndroidManifest.xml`, Leanback or Compose-for-TV libs.
- **Ad stack:** IMA extension (`media3-exoplayer-ima`), MediaTailor URLs, other ad SDKs.
- **Lifecycle point:** the Activity / Fragment / Composable that owns the player; where the media item is set
  (that is where the title — and so the channel slug — is known).

## Loading the SDK

- Follow the selected live integration page for build setup in the module that owns the player screen.
  Keep installation details in the guide; follow the project's Groovy / KTS / version-catalog style.
- Run a Gradle sync/build to confirm resolution before writing SDK calls.

## Player: which path, container, fullscreen

- **Path:** Media3 + Compose screen → the Compose page. Media3 / ExoPlayer / Bitmovin / Kaltura with Views →
  the quick integration page (Fragment or Activity variant, matching the host). Any other player → the custom
  integration page (the host reports play / pause with position itself and forwards lifecycle).
- **Container:** the ITG component and the player view must share one container that keeps a fixed size
  (e.g. a `FrameLayout` / `Box` filling the player area) — not `wrap_content` inside a scrolling list —
  because squeeze-back formats resize the video inside it. Place the component in the order the guide shows.
- **Compose:** the guide requires the host to supply and apply the video scale; bind both to one piece of
  state so the player and ITG stay in sync.
- **Fullscreen / rotation:** keep the ITG component inside the same container that goes fullscreen
  (do not move only the player view to a fullscreen dialog). Forward saved-state as the guide says.
- **Picture-in-picture (PiP):** block all ITG overlays, including pause ads, when Android confirms PiP entry;
  unblock them when PiP exits. Read the Visibility Controls page for both blocking and unblocking arguments;
  use its per-session operation, not persistent mute.
  Ensure an already visible creative is removed on entry too; if blocking only prevents future creatives,
  use the guide's close operation for the active creative. Keep normal player teardown when PiP is dismissed.
- Bind blocking to the actual PiP mode callback/state so a failed or cancelled entry cannot leave ads blocked.
  Apply the current PiP state to a component created or recreated while already in PiP. In Compose, retain
  the component from the guide's creation callback and synchronize state without recreating it for each toggle.
- **Player hand-off:** tell the adapter when the player is ready and when it is released, exactly as the guide
  shows. Skipping the release call leaks the overlay into the next playback session.
- **New title:** when the host loads another title in the same player screen, call init again with
  that title's channel slug, virtual channels and vars. Keep the normal player lifecycle hooks.

## TV remote and Back

- Back: let ITG handle it first (the guide's back-press call); only run host back logic if ITG did not consume it.
  In Compose, do not add a second back handler that duplicates the one the guide wires.
- D-pad and focus: ITG handles them internally. Apply the Android overrides above; the documented Back
  hook is separate from D-pad handling and does not justify additional key routing or focus restoration.

## Analytics

- Read the analytics page together with the selected integration page: identify the callback's owner,
  not just its signature.
- **Views quick integration:** create the playback component with an override of its analytics callback,
  then initialize that component normally. Keep the superclass callback and forward the event to the
  host's analytics handler. A same-named function on the Activity or Fragment does not register a listener.
- Keep the component's internal overlay listener intact; replacing it to capture analytics also replaces
  the SDK's player, focus and layout handling.
- If the guide shows only the callback, inspect the public declaration/source for the exact resolved SDK
  or the guide-linked sample to confirm the owning type, imports and overridable signature. Compile the
  override before using it. This verifies the guide's callback; do not invent a registration API.
- **Compose:** supply the analytics callback exposed by the Compose wrapper.

## Process traps

SDK behaviour and limitations (PiP, lifecycle, sample-variant differences, units) are on the **Known issues &
limitations** page — read it in step 3 and treat it as fact. Below: only traps in the integration *process*.

- Account ID or slug left as the sample's placeholder.
- Activity sample copied into a Fragment (or the reverse) — the two variants take different arguments.
- A same-named function on the Activity or Fragment does not register a listener (see Analytics above).
- Where the guide is silent, do not improvise — ask ITG support.

## When to stop and send the customer to ITG support

- Player with no adapter in the guide and no way to report playback state (other commercial adapters exist on request).
- Dependency conflicts that the guide's exclusions do not resolve.
- SDK initializes on an existing channel but no creative renders.

## Verification specifics

**With the ITG Admin MCP connected.** `SKILL.md` step 5 runs the test: the user says what they saw, then you
confirm from the account. These are the Android parts of it.

- **Loaded:** Gradle sync and `assembleDebug` succeed with the ITG artifacts resolved.
- **Ad:** pause playback (mobile: tap pause; TV: Play/Pause or D-pad center) → pause ad renders over the player,
  video squeezes inside its container. Check landscape and, on mobile, rotation.
- **Host controls/input:** confirm the integration adds no ad-driven hiding/disabling of controls, dialog
  dismissal, input suppression, or duplicate host key/focus handling.
- **TV:** verify interaction, Back and focus behavior against the selected guide using the SDK handling
  and documented host hooks; the player must still respond after the ad closes.
- **PiP:** enter with a creative visible and confirm it disappears; trigger an overlay/pause ad while in PiP
  and confirm suppression. Expand back to the player and confirm a subsequent eligible creative can render.
  Repeat entry/exit and check a component initialized while already in PiP; a failed entry must not block ads.

**Troubleshooting, and the path without the MCP.** Use these when a check in step 5 fails, or as the checks
themselves when the MCP is not connected.

- **Init + events:** enable the guide's logging flag in debug builds; watch Logcat filtered by the app package.
  Wire the callback as described under Analytics and confirm it receives an event. SDK logging alone
  does not prove the host analytics callback is connected.
- Reference: the sample app repository linked from the integration page.
