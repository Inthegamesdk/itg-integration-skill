# Apple TV & iOS — platform notes for the ITG integration skill

Owner: Apple platform owner

> Only things the agent cannot learn from the Developer Guide belong here.
> **No SDK facts** (class names, package URLs, versions) — those stay in GitBook.

Covers: tvOS and iOS / iPadOS apps (Swift, UIKit or SwiftUI), **quick integration only**: ITG's ready-made player
controller takes the host's player and puts the ad overlay on top. The custom path is not covered here. When the
user said yes to **home screen ads**, integrate them with the **Home Screen Integration** section of the same
integration page (table below).

**Read this first.**
- **Change only integration code:** the project file or package manifest (to add the package), the lines where the
  host shows its player, new file(s) with the ITG code, and the points where the next title starts or the player
  screen closes. No refactoring, re-layout, build settings, deployment target or other dependencies, and no edits
  to the host's remote, focus, PiP or player-delegate code. If more seems needed, stop and tell the user.
- **The installed package is the reference.** Where the guide is silent or a sample does not compile, read the
  package checkout (DerivedData → `SourcePackages/checkouts/`): interface files and supporting source files show
  every initializer, option and callback. Tell the user which guide page disagreed; never guess a name.

## Guide pages (always latest)

Base: `https://inthegame.gitbook.io/inthegame-docs/developers-guides/`

| Purpose | Path |
|---|---|
| Integration | `integration-by-platform/apple-tv-and-ios/quick-integration-apple.md` |
| Home screen ads (only if the user said yes) | `integration-by-platform/apple-tv-and-ios/quick-integration-apple.md` → **Home Screen Integration** |
| Init parameters | `integration-by-platform/apple-tv-and-ios/init-parameters-apple.md` |
| Platform overview | `integration-by-platform/apple-tv-and-ios.md` |
| Player adapters | `sdk-interface/plugins-and-adapters/video-player-adapters.md` |
| Analytics listener | `analytics/event-listener-setup/apple-tv-and-ios.md` |
| **Known issues & limitations** | `integration-by-platform/apple-tv-and-ios/known-issues-apple.md` |
| **Verify your integration** | `integration-by-platform/apple-tv-and-ios/verify-apple.md` |
| Plugins, only if the host uses that ad stack | `sdk-interface/plugins-and-adapters/{google-ima,aws-mediatailor,datazoom}.md` |

## Extra questions to ask the user

- Which Xcode targets should get ITG (tvOS, iOS, or both)? List the app targets you found and let the user pick.
- Shall I add the Swift package to those targets, or will you add it yourself in Xcode?
- (The verification slug is collected in `SKILL.md` step 1 — do not ask twice.)

## How to detect the setup from the code

- **Project:** `*.xcodeproj/project.pbxproj` — targets, `SDKROOT` / `SUPPORTED_PLATFORMS`, deployment targets,
  package references; folders synchronized with the file system (a new file joins the target by itself) or files
  listed one by one; whether tvOS and iOS targets share source files. A generator file (`project.yml`,
  `Project.swift`) → edit that instead. A `Podfile` / `.xcworkspace` only means: build through the workspace.
- **Player:** `AVPlayer` + `AVPlayerViewController`, `AVPlayerLayer` in a host view, SwiftUI `VideoPlayer`, Bitmovin,
  Mediastream, other. Where the player and its item are created (the slug is known there) and `play()` is called.
- **How it is shown:** presented, pushed, child view controller, or its view added to a screen (the root screen?).
  Where the next title starts and where the player screen closes.
- **tvOS:** own Menu / Play-Pause / Select handlers on the player screen, use of the player view controller's
  delegate. **iOS:** PiP, the host's own close or back control. **Ad stack:** Google IMA, MediaTailor, Datazoom.

## Loading the SDK

- **Swift Package Manager only** — never CocoaPods or copied frameworks. An app that uses CocoaPods for other
  libraries still gets ITG as a Swift package on the app project; leave the `Podfile` untouched.
- Link **only what is used**: the core product of each platform (tvOS and iOS differ) and the player-controller
  product. A wrapper, adapter or plugin product only when that path is taken and the host already has that
  vendor's SDK — otherwise the app fails to build or crashes at launch.
- **Product names and import names are spelled differently:** products from Xcode's list / the package manifest,
  imports from the guide. A product on the wrong target (tvOS ↔ iOS) gives "no such module".
- **You add the package, to the targets the user named** — unless the user chose to add it. Generator file or
  local `Package.swift` → add it there. Otherwise edit `project.pbxproj`: the package reference, a product
  dependency per target and its entry in that target's frameworks phase (copy the shape of a package the project
  already has). First make sure the file can be restored (git, or a copy kept outside the project). Then resolve
  and build each target; two failures → restore the file and give the user the Xcode steps instead.
- If the user adds it (File → Add Package Dependencies; URL and products from the guide): wait, then read the
  project file back and confirm each target lists its products.
- Deployment target below the minimum of a linked product (guide, or the framework's `Info.plist`) → stop.

## Player: which path, container, fullscreen

- **Path:** `AVPlayer` shown by `AVPlayerViewController` or by a host view → the guide's AVPlayer adapter (it takes
  either). SwiftUI → the guide's SwiftUI wrapper, the player view inside a hosting controller. Bitmovin → its
  adapter. Mediastream → Mediastream's own ITG support, as the guide says. Anything else → stop.
- **Where the video comes from — pick one and say which:** (1) *the host's loaded player* (default): pass the
  player the host already creates, keep the host's `play()`, never create a second player; (2) *start through the
  adapter*: only where the host builds the player right there and gets the URL later (e.g. from an ad session);
  (3) *the channel's stream*, played by ITG: only if the user asks, off by default. The guide's sample builds an
  empty player — without (2) or (3) the screen stays black.
- **How ITG's controller is shown — mirror the host, change only those lines:**
  - Host presents or pushes its player → present or push ITG's controller instead (iOS: full-screen style; the
    default is a sheet). It then closes itself: Menu on tvOS, its own close button on iOS — keep that visible.
  - Host embeds the player in a screen → add ITG's controller's view there, filling the player area. The host
    keeps its own exit: hide ITG's iOS close button (before its view loads); on exit remove the view, release it.
  - Either way the player view moves into ITG's controller (its control and gravity settings are reset — report
    it): the host no longer presents, pushes or adds the player view controller itself.
- **Lifetime:** presentation, navigation stack, child containment or a stored property must hold ITG's controller;
  in a local variable it is released at once — the player pauses, the video disappears. One at a time: release
  the old one and remove its view before creating the next.
- **Order:** the controller's own options before its view loads; its overlay (extras, plugins) only after it was
  presented or its view added — earlier the overlay does not exist and the call silently does nothing.
- **Container / fullscreen / PiP:** ITG's controller view is the container — fills the player area, fixed frame.
  `AVPlayerViewController`'s own full-screen and PiP show the video without ITG: leave the settings, tell the user.
- **New title:** same player object → the controller's reload call with the same adapter and every option again
  (omitted ones reset). New player object → release ITG's controller, create a new one.
- **Listener:** analytics and deeplink callbacks are methods of ITG's controller — subclass, override, call `super`,
  create the subclass. The SwiftUI wrapper cannot do this: say so, verify by console.
- **Also:** code shared by tvOS and iOS imports the core module conditionally (`#if os(tvOS)`); in SwiftUI create
  the adapter once, in a model object, never inside `body`.

## tvOS remote and focus

- ITG's controller handles Menu, Play/Pause, Select and the focus hand-off between ad and player. Add nothing.
  Menu closes an open ad first; otherwise it leaves the screen ITG's controller was presented or pushed on.
- Host handlers for these buttons on the player screen, or use of the player view controller's delegate (the
  adapter takes it over on tvOS) → do not edit them; stop and tell the user.

## Process traps

SDK limitations (PiP, native fullscreen, background/foreground, ad breaks changing mid-playback) are on the
**Known issues & limitations** page — read it in step 3 and treat it as fact. Below: only process traps.

- Values copied from a sample: account ID, slug, placeholder user ID or vars. Options the user did not ask for
  (user reset, channel stream) stay at their defaults.
- Vars take plain values (text, numbers, booleans) — a dictionary of `Any` does not compile. Ad-break metadata is
  a typed value from the package, not a dictionary.
- No runtime "SDK missing" guard: the SDK is linked at build time. `xcodebuild -list` also lists the package's own
  schemes — build the app's.
- Where the guide is silent, do not improvise — ask ITG support.

## When to stop and send the customer to ITG support

- No adapter for the player; the host cannot hand its player view to ITG's controller; the host needs its own
  Menu / Play-Pause / Select handling or the tvOS player delegate on that screen; PiP must stay.
- The project cannot take a Swift package; a deployment target is too low; a SwiftUI host needs the callbacks.
- The integration needs changes outside the allowed list, or an ITG compile error remains after checking the package.
- No ITG log output after the user confirmed account ID and slug; or the channel loads but no creative renders.
- Hand the user, for support: resolved SDK version, Xcode and OS version, console log, account ID, slug.

## Verification specifics

**With the ITG Admin MCP connected.** `SKILL.md` step 5 runs the test: the user says what they saw, then you
confirm from the account. These are the Apple parts of it.

- **Loaded:** the package resolves and each target that got ITG builds for a simulator.
- **Ad:** pause (iOS: tap pause; tvOS: Play/Pause) → pause ad over the player.
- **Exit and re-entry:** leave the player the host's usual way (tvOS: Menu with no ad open) → screen closes, audio
  stops, as before. Open again → one player, one overlay, video plays. The diff holds only the allowed edits.
- You cannot see the screen: drive a simulator, or ask the user to run it. Simulator first, then a real Apple TV —
  focus and the remote behave differently on device.

**Troubleshooting, and the path without the MCP.** Use these when a check in step 5 fails, or as the checks
themselves when the MCP is not connected.

- **Init:** logging flag on in debug. Seconds after the player opens, ITG log output appears in the Xcode console:
  channel init, channel loaded, a session-open event — which the listener, if wired, also gets.
- **Silence:** no ITG log output at all, with the logging flag on and ITG's controller on screen, means the channel
  was not found — a wrong slug or account ID (case-sensitive) gives no error. Have the user check both in the
  Admin Panel before you change more code.
- **Ad in the log:** a pause ad leaves an impression entry in the ITG log. No ad → find the no-show or error entry
  and look its code up in the guide.
- Where you cannot read the Xcode console yourself, ask the user to run and paste the ITG log output.
