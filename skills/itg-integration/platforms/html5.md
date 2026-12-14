# Smart TV & Web (HTML5) — platform notes for the ITG integration skill

Owner: HTML5 platform owner

> Only things the agent cannot learn from the Developer Guide belong here.
> **No SDK facts** (method names, config keys, versions) — those stay in GitBook.

Covers: desktop/mobile web, and Smart TV web apps — Samsung (Tizen), LG (webOS), Hisense (VIDAA),
Vizio (SmartCast), X1. Supported models and OS versions: see the platform overview page.

## Guide pages (always latest)

Base: `https://inthegame.gitbook.io/inthegame-docs/developers-guides/`

| Purpose | Path |
|---|---|
| Integration | `integration-by-platform/web-and-smart-tv-html5/quick-integration.md` |
| Init parameters | `integration-by-platform/web-and-smart-tv-html5/init-parameters.md` |
| Platform overview (supported TVs) | `integration-by-platform/web-and-smart-tv-html5.md` |
| Session & lifecycle | `sdk-interface/session-and-lifecycle.md` |
| Player adapters (clocks) | `sdk-interface/plugins-and-adapters/video-player-adapters.md` |
| Google IMA plugin | `sdk-interface/plugins-and-adapters/google-ima.md` |
| AWS MediaTailor plugin | `sdk-interface/plugins-and-adapters/aws-mediatailor.md` |
| Analytics listener | `analytics/event-listener-setup/web-and-smart-tv-html5.md` |
| Migration 2.6 → 2.7 | `integration-by-platform/web-and-smart-tv-html5/migration-2.6-to-2.7.md` |
| **Known issues & limitations** | `integration-by-platform/web-and-smart-tv-html5/known-issues-html5.md` |
| **Verify your integration** | `integration-by-platform/web-and-smart-tv-html5/verify-html5.md` |

## Extra questions to ask the user

- Web, Smart TV, or both? Which TV brands? (decides the device value and whether device info must be passed)
- Only if not clear from the code: is playback a plain `<video>` element or a player library / TV-native player?

## How to detect the setup from the code

- **Player:** a bare `<video>`; or a library that still renders into a `<video>` (hls.js, Shaka, video.js, dash.js);
  or a TV-native player with no `<video>` (e.g. Tizen AVPlay, `<object>` players).
- **Build:** plain files, or a bundler/framework (Vite, webpack, React, Vue, Angular). In a SPA, find the
  route/component that mounts and unmounts the player — that is the lifecycle point.
- **Ad stack:** IMA (`ima3.js`), MediaTailor URLs, other ad SDK script tags.

## Loading the SDK

- Add the script tag from the guide to the app's entry HTML (`index.html`), before the host scripts that call it.
- Framework apps: put the tag in the root HTML template, not inside a component, unless the guide says otherwise.
- Packaged TV apps: follow the **Packaged TV apps** note under *Smart TV specifics* on the Integration page.

## Player: clocks, container, fullscreen

- **Clocks:** a real `<video>` element (including hls.js / Shaka / video.js rendering into one) → the guide's
  Auto mode, pointing at that element's id (give the element an id if it has none). No `<video>` element
  (TV-native players) → the guide's Manual mode; the host reports play / pause / buffering itself.
- **Lifecycle, container, fullscreen, stacking:** follow *Player: lifecycle, container, fullscreen* on the
  Integration page. In a SPA, apply it at the mount/unmount point found above.

## Smart TV specifics

Follow *Smart TV specifics* on the Integration page (packaged-app network access, device info, remote keys
and focus, compatibility).

## Process traps

SDK behaviour and limitations are on the **Known issues & limitations** page — read it in step 3. Below: process traps.

- The SDK script tag or hooks never reached the entry file → nothing loads, no errors. Re-read the file on disk.
- Opening the app as `file://` works for a quick check; if requests are blocked, serve it from `http://localhost`.
- Where the guide is silent, do not improvise — ask ITG support.

## When to stop and send the customer to ITG support

- TV-native player where Manual clocks cannot get play/pause/position.
- A TV model or OS version below the overview page's supported list.
- SDK script loads and init succeeds on a channel that exists, but no creative ever renders.

## Verification specifics

Run the **Verify your integration** page's checks in order.
