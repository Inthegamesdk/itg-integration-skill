# Roku — platform notes for the ITG integration skill

Owner: Roku platform owner

> Only things the agent cannot learn from the Developer Guide belong here.
> **No SDK facts** (node names, fields, URIs, versions) — those stay in GitBook.

Covers: Roku SceneGraph channels (BrightScript + XML components).

## Guide pages (always latest)

Base: `https://inthegame.gitbook.io/inthegame-docs/developers-guides/`

| Purpose | Path |
|---|---|
| Integration | `integration-by-platform/roku/quick-integration-roku.md` |
| Home screen ads (only if the user said yes) | `integration-by-platform/roku/quick-integration-roku.md` → **Home screen mode** and **Using both modes** |
| Init parameters | `integration-by-platform/roku/init-parameters-roku.md` |
| Platform overview | `integration-by-platform/roku.md` |
| Session & lifecycle | `sdk-interface/session-and-lifecycle.md` |
| Roku Ads Framework plugin (only if the host uses RAF) | `sdk-interface/plugins-and-adapters/roku-ads-framework.md` |
| AWS MediaTailor plugin (only if the host uses it) | `sdk-interface/plugins-and-adapters/aws-mediatailor.md` |
| Flexi limits (Roku) | `flexi/memory-validation/roku.md` |
| Analytics listener | `analytics/event-listener-setup/roku.md` |
| **Known issues & limitations** | `integration-by-platform/roku/known-issues-roku.md` |
| **Verify your integration** (diagnostic ladder) | `integration-by-platform/roku/verify-roku.md` |

## Extra questions to ask the user

- Does the channel use the Roku Ads Framework (RAF) for video ads?
- Only if not clear from the code: one player screen, or several components that create a `Video` node?

## How to detect the setup from the code

- **Project:** `manifest` (note `ui_resolutions`, `bs_libs_required`), `source/main.brs`, `components/*.xml` + `.brs`.
  BrighterScript projects have `bsconfig.json` and `.bs` files — write ITG code in the language the app uses.
- **Scene:** the component extending `Scene` (created in `main.brs`) — the library is loaded from its init.
- **Player:** every `Video` node (`createObject("roSGNode", "Video")` or `<Video>` in XML); the component that owns
  it; where `content` is set (the title — and so the slug — is known there); whether the app **restores a saved
  playback position** (it matters for verification).
- **Keys:** each `onKeyEvent` between the `Video` node and the Scene, and who calls `setFocus`.
- **Ad stack:** `Roku_Ads()` / `roku_ads_lib` → RAF; MediaTailor URLs.

## Loading the SDK

- The SDK is a remote component library, loaded **once at app start from the Scene**, not from the player screen.
  Follow the guide: create the library node and wait for its load status.
- **Library URI: the general one from the guide. Do not ask the user for it.** Every integration uses the
  library location the guide's integration page gives. Show it to the user in the step 4 summary. If the guide
  shows only a placeholder, stop and tell the user to get the URI from ITG support — never invent one.
- Loading is asynchronous: start ITG from the player only once the library status is ready, using the pattern on
  the Known issues page. If loading fails, skip ITG and keep the app running.
- Manifest: add the ads-library line only when using the RAF plugin. The resolution passed to ITG must match
  `ui_resolutions`.

## Player: overlay, state, lifecycle

- **Path:** native `Video` node → the quick integration page, handing the `Video` node to the overlay as the guide
  shows. RAF / MediaTailor → the plugin page as well. Quick integration only: the custom path is not covered here.
- **Overlay placement:** create the overlay in the player component, after the `Video` node (later sibling), so it
  is drawn above the video.
- **Lifecycle:** create the overlay when the player opens and set the account/channel route; on leaving the player
  end it as the guide's integration page shows (Terminate) and clear the reference. Create a new one for the next title.
- **Playback state and pause ads:** follow the guide's integration page.
- **Squeeze-back:** the SDK resizes the `Video` node during an L-band and restores it afterwards. The host
  must not touch the `Video` node's `translation` / `width` / `height` while an ad is shown.
- **RAF:** RAF takes over screen and keys during video ads; follow the plugin page.
- **Fullscreen:** not applicable — Roku apps are always full screen.

## Remote and focus

- Wire key routing and focus exactly as the guide's integration page shows (**Handle remote key presses**, **Focus**);
  add no other key routing. Use the manual focus option only if the app must choose where focus goes.
- Only the focused chain receives keys: the handler you edit must be on the component that has focus during playback.

## Process traps

SDK behaviour and limitations are on the **Known issues & limitations** page — read it in step 3. Below: process traps.

- Library URI left as the placeholder, or taken from anywhere other than the guide.
- Account ID left as a sample value. **A wrong account ID raises no error** — the library loads and the overlay is
  created; only the Verify page's channel-loaded check shows it.
- Verification run from a saved playback position → timed creatives before that point are skipped (`510`).
- Overlay created on every player open without removing the previous one → duplicates.
- `print event.getData()` shows only the object type; use `FormatJSON(event.getData())` to see the payload.
- Where the guide is silent, do not improvise — ask ITG support.

## When to stop and send the customer to ITG support

- The guide gives no library URI (only a placeholder).
- Legacy non-SceneGraph channel (`roVideoScreen` / `roVideoPlayer` only).
- The app cannot hand its `Video` node to the overlay (it needs the custom path).
- Library never reaches ready on a device with working network.
- Account ID and slug confirmed correct, but the channel-loaded check still fails.
- Channel resolves (events carry a channel identifier) but no creative renders.

## Verification specifics

**With the ITG Admin MCP connected.** `SKILL.md` step 5 runs the test: the user says what they saw, then you
confirm from the account. These are the Roku parts of it.

- **Build / sideload:** zip the channel and sideload to a Roku in developer mode (project deploy script or the
  VS Code BrightScript extension). Test on a real device.
- **Start from 0:00:** clear the app's resume data before testing timed creatives.
- **Ad:** Play/Pause → pause ad appears, disappears on resume. The picture itself is for the user to confirm (5b).
- **Interactive creative:** ask the user to check on the TV — arrows move inside the ad, Back closes it, the remote
  still controls the player afterwards.

**Troubleshooting, and the path without the MCP.** Use these when a check in step 5 fails, or as the checks
themselves when the MCP is not connected.

Run the **Verify your integration** page's ladder in order; these are the Roku tools for it.

- **Debug console:** `telnet <roku-ip> 8085`. Close any stale telnet session first — a second client sees nothing.
- **Node tree:** ECP `http://<roku-ip>:8060/query/sgnodes/all` shows whether the overlay exists above the `Video`
  node, whether the presenter gained a child at the scheduled time, and the `Video` node's bounds (squeeze and
  restore). ECP `query/media-player` shows state and position.
- **Channel loaded:** the Verify page's channel-loaded check is the success signal after init.
- **Events:** observer from the guide's listener page, printed with `FormatJSON`.
- **Timed creative:** at the scheduled time → presenter gains a child, `Video` bounds shrink, then restore.
