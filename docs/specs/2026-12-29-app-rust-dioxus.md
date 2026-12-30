# `app-rust`: the Dioxus front-end on desktop and mobile: spec

Status: **SPECIFIED**. Nothing in this file is built. Everything cryptographic this front-end uses is `UNAUDITED`.
Every section carries its own tag; a figure that was not measured is marked **unmeasured**, and a statement about a
third-party tool that was not checked on a device is marked **to verify** with the task that verifies it.

`app-rust` is the Rust front-end of scaas-app, built with Dioxus (D3). It implements
[the view-model contract](../../app-common/viewmodel/view-model-contract.md) (cited as "VM §n") over `app-core-rust`
([the app-core contract](../../app-common/spec/app-core-contract.md), "contract §n"), which it links as a crate. Its
tasks are group X of [the Rust plan](../plans/2026-11-17-scaas-app-rust.md).

## 0. Rulings this spec stands on — SPECIFIED

| Id | Ruling |
|---|---|
| D3 | `app-rust` is Dioxus and links `app-core-rust` as a crate. No other toolkit is compared here |
| D35 (owner 2026-12-29) | View models and front-ends learn from the Status app, read as source; a close translation of a file stays MPL-2.0 in its own file; never its name, logo or brand assets |
| D36 (owner 2026-12-29) | `app-rust` serves **desktop (Linux, Windows, macOS) and mobile (Android, iOS)** as equal targets, with one set of view models. This supersedes "desktop first; mobile is Flutter's" for `app-rust`. Group F (Flutter) stays planned as it is |
| D17, D18 | Four front-ends; the web and the browser extension are the React UI's (group T), not `app-rust`'s |
| ARCH-POS-0027 (SCaaS) | No built binaries on GitHub: source, build and verify scripts only. Stores and channels outside GitHub are allowed |
| CLI-TUI-0035, 0036, 0037; ARCH-POS-0013 | No notification of a received note or payment; scans and lists on the user's request; nothing follows from a decrypted value |

Both decision rows are recorded in [the Rust plan](../plans/2026-11-17-scaas-app-rust.md#decisions-recorded-here).

## 1. Scope — SPECIFIED

In scope: every screen of the view-model contract (VM §2 to §12), on five platforms, from one crate; the shells that
make that crate an application on each platform; key storage through the operating system; the app's lifecycle; the
hardening of the WebView; input in Vietnamese; English and Vietnamese text; accessibility; tests; packaging.

Out of scope: the web (wasm in a browser tab) and the browser extension, which D18 gives to the React UI; a native
(non-WebView) renderer, which Dioxus marks experimental (section 2); any change of a view-model name, which is made in
the contract first.

## 2. What Dioxus supports today — facts read 2026-12-29

Versions: the library crates (`dioxus`, `dioxus-desktop`, `manganis`) are at **0.7.10** (2026-07-30); the newest
stable tag is **v0.7.12** (2026-12-10), a release of the CLI `dx` only; **0.8.0-alpha.4** (2026-11-27) is a
pre-release and is not used. Licence: `MIT OR Apache-2.0`. Minimum Rust: 1.83.0 for `dioxus` 0.7.10, 1.82.0 for
`dioxus-cli` 0.7.12 (crates.io metadata). The SCaaS research `pqchat-client-options.md` §11.3 recorded 0.7.10 on
2026-11-17; it is still the library's current stable.
Sources: <https://crates.io/api/v1/crates/dioxus>, <https://crates.io/api/v1/crates/dioxus-cli>,
<https://github.com/DioxusLabs/dioxus/releases>. Source-file facts below are from the tag `v0.7.12`, under
`https://github.com/DioxusLabs/dioxus/blob/v0.7.12/packages/` (written `pkg:`).

| Target | What the stable release gives | Source |
|---|---|---|
| Desktop, all | Rendered in the system WebView through `wry` 0.53.5 and `tao` 0.34.0; "your Rust code runs natively" (it is not WebAssembly); browser APIs are not available to the Rust side; the UI reaches JavaScript through `document::eval` | <https://dioxuslabs.com/learn/0.7/guides/platforms/desktop>, the tag's root `Cargo.toml` |
| Linux | WebKitGTK (`libwebkit2gtk-4.1`), plus `xdotool`. Open Wayland issues (#4505, #3100, #4425, #4571, #3736). Camera capture in the WebView is denied (#5037, open) | <https://dioxuslabs.com/learn/0.7/getting_started/>, <https://github.com/DioxusLabs/dioxus/issues/4505> |
| Windows | WebView2; the evergreen bootstrapper is the recommended install mode | the same getting-started page |
| macOS | WKWebView, no extra dependency | the same |
| Bundles (desktop) | `.deb`, `.rpm`, `.appimage`, `.msi`, `.exe` (NSIS), `.app`, `.dmg`; a bundle is built on its own host platform only | <https://dioxuslabs.com/learn/0.7/tutorial/bundle> |
| Mobile, both | "Mobile apps are rendered with either the platform's WebView or experimentally with WGPU"; no native widgets. The docs call Android and iOS a first-class target | <https://dioxuslabs.com/learn/0.7/guides/platforms/mobile> |
| Android | The app is a native library loaded by `WryActivity` (`class MainActivity : WryActivity()`); `dx serve --platform android`; outputs `.apk` (docs) and `aab` (CLI source); gradle `minSdk` 24, target and compile SDK 34, while the linker's default is 28 (an inconsistency in the tool); JVM target 17; the docs' NDK example is 25.2. An Android build on Linux is not stated in the docs; an issue reports one on Ubuntu 24.04 | `pkg:desktop/src/mobile.rs`, `pkg:cli/src/build/android.rs`, `pkg:cli/src/config/bundle.rs` |
| iOS | "Building iOS apps requires a device running macOS with XCode"; default deployment target 16.0; outputs `.app`, and `.ipa` from a signed `.app` | <https://dioxuslabs.com/learn/0.7/getting_started/>, `pkg:cli/src/bundler/ios.rs` |
| Signing | The tutorial says Dioxus has no built-in signing. The CLI source has `[android.signing]` (keystore file, alias, **passwords in plain text in `Dioxus.toml`**) and Apple codesign with a provisioning profile | `pkg:cli/src/config/manifest.rs`, `pkg:cli/src/build/apple.rs` |
| Native code | Android: `manganis::android::with_activity(\|env, activity\| …)` over `ndk-context` and `jni` 0.21. The app may supply its own `AndroidManifest.xml`, `MainActivity`, `Info.plist` and entitlements (`[application] android_manifest`, `android_main_activity`, `ios_info_plist`, `ios_entitlements`); `[permissions]`, `[deep_links]`, `[android]`, `[ios]` sections exist in the CLI source but not in the docs' config page. iOS interop in 0.7 is `objc` 0.2 | `pkg:manganis/manganis/src/android/activity.rs`, `pkg:cli/src/config/app.rs`, `pkg:cli/src/config/manifest.rs` |
| Lifecycle | `use_wry_event_handler` passes `tao` events, which include `Suspended` and `Resumed`; there is no public low-memory event | `pkg:desktop/src/hooks.rs`, <https://docs.rs/tao/0.34.0/tao/event/enum.Event.html> |
| Desktop `Config` | `with_custom_head`, `with_custom_index`, `with_custom_protocol`, `with_navigation_handler` (return false to block), `with_disable_context_menu`, `with_disable_drag_drop_handler`, `with_data_directory`, `with_resource_directory`. No method sets a content-security policy; devtools is the cargo feature `devtools`, **on by default** | <https://docs.rs/dioxus-desktop/latest/dioxus_desktop/struct.Config.html>, <https://docs.rs/crate/dioxus-desktop/0.7.10/features> |
| Android WebView | Assets are served by `wry`'s custom protocol behind `WebViewAssetLoader`, base `https://dioxus.index.html/`; WebView debugging is compiled in with `debug_assertions` or the `devtools` feature; `wry` turns geolocation on in the WebView's settings; the template adds the `INTERNET` permission. The WebView's version is the device's, outside the app's control | `pkg:desktop/src/protocol.rs`, `pkg:desktop/src/webview.rs`, <https://developer.android.com/develop/ui/views/layout/webapps/managing-webview> |
| Tests | An official guide: components by `dioxus_ssr::render_element`; hooks by a hand-made harness over `VirtualDom` (`rebuild_in_place`, `wait_for_work`, `render_immediate`); end to end with Playwright for the web | <https://dioxuslabs.com/learn/0.7/guides/testing/web> |
| Accessibility | `dioxus-html` exposes `role` and the `aria_*` attributes; no official accessibility guide was found | <https://docs.rs/dioxus-html/0.7.10/dioxus_html/trait.GlobalAttributesExtension.html> |
| i18n | `dioxus-i18n` 0.6.0 (2026-10-12), MIT, Fluent-based, a community crate, depends on `dioxus ^0.7` | <https://crates.io/api/v1/crates/dioxus-i18n> |
| Native renderer | `dioxus-native` (Blitz) is experimental ("work in progress") | <https://github.com/DioxusLabs/dioxus/releases/tag/v0.7.0> |
| Web (for the record; not this spec's target) | wasm32 with `dioxus-web`; server rendering, hydration, server functions, static generation and wasm code splitting exist | <https://dioxuslabs.com/learn/0.7/guides/platforms/web> |

**Open defects that touch this spec** (GitHub issues of `DioxusLabs/dioxus`, read 2026-12-29): #5786 Android `onclick`
not firing; #5251 Android release build fails in gradle; #3685 and #5794 Android icons and iOS bundle and certificates;
#3420 splash screen; #5853 apps built with the Xcode 27 / iOS 27 SDK fail to launch (`tao` 0.34 has no `UIScene`);
#5246 Korean IME on Windows breaks after the window moves. No issue on `composition*` events or on Vietnamese input was
found, which proves nothing. Task X0 (the plan) reproduces each on the pinned version and records the result; a defect
that stands is worked around by the smallest native piece section 13 names, and reported upstream.

## 3. Crate layout — SPECIFIED

```text
app-rust/
  Cargo.toml            dioxus = "=0.7.10" (features per target), app-core-rust by path (whole), app-viewmodel by path
  Dioxus.toml           bundle ids, [permissions], [deep_links]; no signing secret
  rust-toolchain.toml   the shared one
  src/
    main.rs             picks the shell by target; enters the library's runtime; launches
    shell/              one module per platform: desktop.rs, android.rs, ios.rs (lifecycle, key gate, secure screen, files)
    bridge/             the only code that calls app-core-rust: actions in, snapshots and events out (section 4)
    nav/                destination, selection, open stack, back (VM §2), read from the presenter
    components/         the shared components of section 6, one file each
    screens/            one module per VM section: onboarding, accounts, assets, send, receive, activity, settings,
                        backup, chat, and under scaas/: review, profiles, ua, tokens, zether, pqz, zether_pool,
                        pqz_pool, tax, dex, admin, pqchat, pqvault, fee_accounts
    text/               inert-text rendering (VM §1.1), amount display, the i18n loader
    js/                 every fixed script the app evaluates, as string constants, each with its reason (section 11)
    derived/            MPL-2.0 files closely translated from the Status app, if any; empty at the start (section 22)
  assets/
    style/              tokens.css (colours, sizes), layout.css (wide and narrow), components.css
    icons/              our own set (section 22)
    i18n/               en.ftl, vi.ftl
  platform/
    android/            AndroidManifest.xml, MainActivity.kt and the small Kotlin pieces of section 13
    ios/                Info.plist, entitlements, the small Swift pieces of section 13
  tests/                render tests per fixture state, at both widths (section 20)
```

Properties: only `bridge/` names `app-core-rust`; only `shell/` and `platform/` hold code for one platform; a screen
module names no platform and no window size; nothing outside `js/` evaluates script; `derived/` is the only place a
file that is not under this repository's licence may sit.

## 4. State, events and the runtime — SPECIFIED

```mermaid
flowchart LR
  C["components (RSX)"] -->|"action: name + named parameters"| B["bridge"]
  B -->|"input"| P["presenter (app-viewmodel)"]
  P -->|"effect"| D["driver (app-core-rust, VM5)"]
  D -->|"calls"| CORE["app core / scaas-sdk / app cores / scaas-matrix"]
  CORE -->|"results, events"| D --> P
  P -->|"snapshot of a screen's view model"| B -->|"signal"| C
  SH["shell (platform)"] -->|"appBackgrounded / appForegrounded / appWillTerminate, deep link, file picked"| B
```

- **State lives in the presenter**, not in components. A component reads a snapshot of its screen's view model and
  sends actions; it calls nothing else. The presenter is the crate `app-viewmodel`, used directly (no binding hop).
- **One writer.** One task of the bridge applies the presenter's outputs to the signals the components read, in
  order. A component never writes a view-model signal.
- **What a component may hold itself:** layout state only (a scroll position, an opened menu, the text of a field
  that is not secret while it is being typed, which review lines were drawn). It reports `reviewLinesShown` to the
  presenter; it never decides `confirmLive`.
- **The runtime.** The process has one tokio runtime, the library's (the plan's ruling 5). `main` enters it before
  Dioxus launches. Required property, tested: no future of the core, the SDK or the Matrix client is polled on another
  runtime; if the pinned Dioxus insists on a runtime of its own for the UI's futures, the bridge hands every core call
  to the library's runtime through its handle and awaits the answer. Proofs, key derivation and scans run off the UI's
  thread (the SDK already runs them off its async workers, CLI-SDK-0011).
- **Events** arrive on a bounded channel; when the SDK reports `Lagged`, the bridge asks the presenter to read the
  lists again. The UI never blocks the core, and the core never waits for the UI.
- **Back-pressure of rendering:** lists are windowed (only the rows near the viewport are in the DOM), so a room of
  1,024 rows or an activity list costs the same to draw as a short one.

## 5. Navigation and the two layouts — SPECIFIED

One component tree serves both form factors; the view model is the same (VM §2.1). The layout is chosen by the width
of the window, not by the platform and not by the orientation: a phone in landscape, a tablet, a foldable and a narrow
desktop window all follow the same rule.

| Rule | Value | Learned from |
|---|---|---|
| `narrow` | the app's content box is under **760 CSS px** wide | the Status app switches at 752 px (900 px when the screen is in portrait): `ui/StatusQ/src/StatusQ/Core/Theme/ThemeUtils.qml` `portraitBreakpoint`, used by `ui/StatusQ/src/StatusQ/Layout/StatusSectionLayout.qml`. One threshold is kept; the second is not needed when the width alone decides |
| Who knows it | CSS (a container query on the root). The Rust side holds no "is narrow" value and the core is never told | VM §2.1: `layoutClass` is never a value of the contract |
| List and detail | both are in the tree. `wide`: side by side. `narrow`: the detail when `selection` is set, the list when it is not | Status: a `SwipeView` in `StatusSectionLayoutPortrait.qml`, a `SplitView` in `StatusSectionLayoutLandscape.qml`, the same three panel items given to both. Not taken: its pane index kept in the view and persisted |
| A third pane (members of a room, a token's detail) | an entry of `open`. `wide`: a side pane. `narrow`: a pushed page | Status: the right panel of the section layout; the wallet's detail as a stack inside the centre panel |
| Destinations | `wide`: a rail on the left edge. `narrow`: a bar on the bottom edge with the four destinations | Status draws one sidebar component that is a permanent rail when wide and an edge-swipe drawer when narrow (`ui/app/mainui/panels/PrimaryNavSidebar.qml`); its bottom dock is commented out, and its own requirement text asks for bottom navigation (`docs/FURPS/mobile-build.md`). A bottom bar is taken: four fixed destinations fit one, and an edge swipe collides with the system's back gesture |
| Dialogs | `wide`: a centred dialog, at most 560 px wide and 80 % of the height. `narrow`: a sheet from the bottom edge, at most 90 % of the height; a flow of several steps (send, backup, a review) is a full-screen page | Status: `ui/StatusQ/src/StatusQ/Popups/Dialog/StatusDialog.qml` (`bottomSheet`, `fullScreenSheet`, `fillHeightOnBottomSheet`), `StatusAdaptiveDialog.qml` |
| The signing review | never a small sheet: full-screen when `narrow`, a dialog that cannot be closed by a click outside it when `wide`; "reject" is always on screen | Status's `SignTransactionModalBase.qml` (`NoAutoClose`); its sheet form hides the reject button, which is not taken |
| Menus | `wide`: a menu at the pointer. `narrow`: a sheet | Status: `ui/StatusQ/src/StatusQ/Controls/StatusDropdown.qml` (`bottomSheetAllowed`) |

**Back.** One function, `back`, asked for by every input: the Android back button and gesture, the iOS edge swipe,
Esc, Alt+Left and the mouse's back button on a desktop, the header's back control. Order (VM §2.1): the top entry of
`open`; else the `selection`; else, on Android, the app goes to the background; elsewhere nothing. The same order holds
in both layouts (Status's wide layout handles the wallet's detail back only through its header button; that difference
is not taken). The shell must deliver the platform's back to `back` itself: Status's own sources disagree on whether
the toolkit routes the Android back key to an open popup, so no automatic routing is assumed (`to verify`, XM1).

**Insets and sizes.** The page declares `viewport-fit=cover` and pads by `env(safe-area-inset-*)`. The software
keyboard's height reaches CSS as a variable so that the composer and a form's primary action stay above it:
`interactive-widget=resizes-content` where the WebView honours it, else the fixed script of section 11 over
`visualViewport`, else a native inset read (section 13). Every control a finger uses is at least **44 × 44 CSS px**
with 8 px between neighbours; hover is never the only way to reach an action; a long press opens what a right click
opens.

## 6. Shared components — SPECIFIED

Built first (plan XC2), since every screen uses them. Each is written again in RSX and CSS; the StatusQ control named is
what its behaviour was learned from (paths under `ui/StatusQ/src/StatusQ/` unless they start with `ui/`), at upstream
commit `0c1b85ece5`. "Keys" is the keyboard, "pointer" the mouse, "touch" a finger.

| Component | Modelled on | States | Keys | Pointer | Touch |
|---|---|---|---|---|---|
| `ListItem` | `Components/StatusListItem.qml`, `Controls/StatusItemDelegate.qml` | default, hovered, selected, disabled, loading (a skeleton in place of the value), error (with its code) | arrows move the selection in its list, Enter opens, the menu key opens its menu | hover, click, right click for the menu | tap; long press for the menu |
| `AmountInput` | `ui/imports/shared/popups/send/views/AmountToSend.qml`, `ui/imports/shared/controls/CurrencyAmountInput.qml` | empty, well-formed, malformed (`AmountInvalid`), above the balance (a `quoteWarning`), read-only | digits and one decimal separator; a group separator and a letter are refused, not dropped silently; both `.` and `,` are taken as the separator | wheel does nothing | the numeric keyboard (`inputmode="decimal"`) |
| `AddressInput` / `RecipientPicker` | `ui/app/AppLayouts/Wallet/controls/SendRecipientInput.qml`, `ui/app/AppLayouts/Wallet/panels/RecipientSelectorPanel.qml` | empty, checking, valid, invalid (`AddressInvalid`), own account (a note) | typing filters the three groups; arrows and Enter pick; paste takes a whole address | click a row; a clear control | a scan control beside the field (section 13) |
| `AccountPicker` | `ui/imports/shared/controls/AccountSelector.qml` | closed, open, the chosen row, a row that cannot sign (not selectable) | arrows, Enter, Esc | click | a sheet when `narrow` |
| `TokenPicker` | `ui/app/AppLayouts/Wallet/controls/TokenSelector.qml`, `ui/app/AppLayouts/Wallet/panels/{TokenSelectorPanel,SearchableAssetsPanel}.qml` | groups open or closed per chain, `unlisted` marked, loading more | typing searches; Enter picks the first result; arrows move | click | scrolling loads more; a sheet when `narrow` |
| `ChainPicker` | `ui/app/AppLayouts/Wallet/controls/NetworkFilter.qml`, `ui/app/AppLayouts/Wallet/popups/NetworkSelectPopup.qml` | single or multiple choice | arrows, Space toggles | click | a sheet when `narrow` |
| `MessageBubble` | `Components/StatusMessage.qml`, `ui/imports/shared/views/chat/MessageView.qml` | sending, sent, failed (with retry), undecryptable, unverified device, edited, deleted (a tombstone), a reply (with its preview's state), mentions the user, `pqchatNeedsScaasBuild` | arrows move between messages when the list has focus; the menu key opens the actions | hover shows the actions; right click the full menu | long press opens the actions. Status has no swipe-to-reply; none is added now |
| `Composer` | `ui/imports/shared/status/StatusChatInput.qml` | idle, replying, editing, over the limit, sending | Enter sends and Shift+Enter breaks the line on a desktop; **with a software keyboard, Enter breaks the line and the send control sends**; Esc leaves reply or edit; Up in an empty field edits the user's last message; **no key acts while an input method is composing** (section 14) | — | the send control |
| `Dialog` / `Sheet` | `Popups/Dialog/StatusDialog.qml`, `Popups/Dialog/StatusAdaptiveDialog.qml` | open, busy (no input), holds a secret field (cleared when it closes) | focus is trapped inside; Esc is `back`; Tab cycles | a click outside is `back`, except on a review | the system's back is `back`; a sheet may be dragged down to close, except a review |
| `NavBar` | `ui/app/mainui/panels/PrimaryNavSidebar.qml`, `ui/app/mainui/controls/PrimaryNavSidebarButton.qml` | the current destination; a badge (`unreadTotal`, a dot, "99+") | Ctrl+1 to Ctrl+4 | click; a tooltip with the name | tap; a rail when `wide`, a bottom bar when `narrow` |
| `Toast` | `Components/StatusToastMessage.qml`, `ui/app/mainui/ToastsManager.qml` | info, error (a code and its message), with an action, timed or staying | reachable by Tab; announced to assistive technology | click, close | tap; never used for an operation's end state, which stays in its row |
| `EmptyState`, `LoadingState` | `Components/{LoadingComponent,LoadingSkeletonGroup,LoadingErrorComponent}.qml`, `ui/app/AppLayouts/Chat/panels/EmptyChatPanel.qml` | empty, loading (a skeleton only before the first answer), failed (a code and a retry) | — | — | — |
| `Button` | `Controls/{StatusBaseButton,StatusButton,StatusFlatButton}.qml` | default, hovered, pressed, focused, disabled, busy; primary, plain, danger | Enter and Space | hover, click | tap |
| `TextField`, `SecretField` | `Controls/{StatusInput,StatusBaseInput}.qml`, `Controls/StatusPasswordInput.qml`, `ui/imports/shared/views/PasswordView.qml` | `TextField`: pristine, valid, invalid (a message), with a counter. `SecretField`: empty or not empty and nothing else while it is typed (no validity, no counter, no strength per key: its value is read only by an action, section 10); its message comes with the action's answer; it never shows its value unless the user asks, and is cleared when its dialog closes | Enter moves on | a show control | no suggestions, no autocorrect, no capitalisation (section 10) |
| `SeedWordsInput` | `ui/imports/shared/panels/EnterSeedPhrase.qml` | per word while typing: empty or not empty, nothing else. **No suggestions and no per-key check**: the words are secret fields, read once at submit; the answer then marks which positions are not words of the list (the core's check) and the user corrects those. Status's suggestions are not taken | Space, Tab and Enter move to the next field; a pasted phrase is split over the fields by a fixed script inside the form, never sent to the Rust side before submit | — | one, two or three columns by the width; "show the words I type" |
| `SeedWordsReveal` | `ui/imports/shared/panels/SeedPhrase.qml` | covered until the user uncovers; uncovered only while held open | — | — | — |
| `QrImage`, `QrScanner` | `ui/app/AppLayouts/Wallet/popups/ReceiveModal.qml`, `Components/StatusQrCodeScanner.qml` | scanner: asking for the camera, denied (with what to do), scanning, read, not ours | Esc closes | — | — |
| `Menu` | `Popups/StatusMenu.qml`, `Controls/StatusSecondaryActionHandler.qml` | open; a disabled entry stays visible with its reason | arrows, Enter, Esc | right click | long press |
| `Tabs` | `Controls/StatusTabBar.qml` | the current tab, a badge | arrows | click | tap, swipe is not used |
| `SearchField` | `ui/imports/shared/controls/SearchBox.qml` | empty, with text, no result | Esc clears, then closes; Down goes to the list | a clear control | not focused by itself when `narrow` (the keyboard would cover the list) |
| `Badge` | `Components/StatusBadge.qml` | a dot for 0-with-activity, a number, "99+" | — | — | — |
| `DateSeparator`, `UnreadLine` | `Components/StatusDateGroupLabel.qml`, `ui/imports/shared/views/chat/NewMessagesMarker.qml` | from `startsDay` and `firstUnreadEventId` (VM §11.3), by the device's local day | — | — | — |
| `Avatar` | none | initials on a colour derived from the id, our own rule | — | — | — |
| `ReviewDocument` | none in Status (it shows raw request text) | every line of VM §12.1's `signReview`, numbered; lines drawn are reported; confirm disabled until `confirmLive` | Page Down and arrows scroll; **no key confirms by default**: confirm is its own control, focused only by the user | click | tap; the confirm control is not under the thumb's resting place when the page opens |

Not modelled on anything of Status, by rule: the avatar (its identicon and emoji hash are its brand), colours, icons,
illustrations, the font.

## 7. Screens: what each layout is learned from — SPECIFIED

Sources are in the upstream Status checkout at commit `0c1b85ece5` (the fork has no diff in these files). Prefixes:
`L/` = `ui/app/AppLayouts/`, `M/` = `ui/app/mainui/`, `I/` = `ui/imports/shared/`, `S/` = `ui/StatusQ/src/StatusQ/`;
`.qml` is left off. "Story" names the page under `storybook/pages/` that shows the source in isolation. Where Status
uses one file for both form factors, the last column says how it switches; "SSL" is its section layout of section 5.

| Screen (VM §) | Wide and narrow learned from | Story | How Status switches |
|---|---|---|---|
| Onboarding, unlock (§4) | `L/Onboarding/{OnboardingLayout,OnboardingFlow,CreateNewProfileFlow,UseRecoveryPhraseFlow}`, `L/Onboarding/pages/{WelcomePage,CreatePasswordPage,SeedphrasePage,LoginScreen}`, `I/popups/EnableBiometricsPopup` | `OnboardingLayoutPage`, `LoginScreenPage`, `EnterSeedPhrasePage` | one file each: a stack of pages whose column is `min(340–610, available)` |
| Backup (§10) | `L/Onboarding/pages/BackupSeedphrase{Intro,Reveal,Verify,Outro}`, `L/Profile/popups/BackupSeedModal` | `BackupSeedModalPage` | a dialog that becomes a sheet |
| Accounts, assets (§5.1, §5.2) | `L/Wallet/WalletLayout`, `L/Wallet/views/{LeftTabView,RightTabView,AssetsDetailView}`, `I/views/AssetsView`, `L/Wallet/panels/WalletAccountHeader` | `AssetsViewPage`, `WalletAccountHeaderPage`, `AssetsDetailViewPage` | SSL; the header turns compact under 600 px |
| Hidden assets, order (§5.3) | `L/Profile/views/wallet/ManageTokensView`, `L/Wallet/panels/{ManageAssetsPanel,ManageHiddenPanel}` | `ManageAssetsPanelPage` | SSL of the settings |
| Saved addresses (§5.4) | `L/Wallet/views/SavedAddressesView`, `L/Wallet/popups/{AddEditSavedAddressPopup,RemoveSavedAddressPopup}` | — | dialog or sheet |
| Send (§6) | `L/Wallet/popups/simpleSend/SimpleSendModal`, `L/Wallet/panels/{RecipientSelectorPanel,SimpleTransactionsFees}`, `L/Wallet/views/{RecipientView,TransactionSettings}`, `I/popups/send/views/AmountToSend`, `L/Wallet/popups/simpleSend/SendSignModal` | `SimpleSendModalPage`, `SendSignModalPage`, `AmountToSendPage` | one modal; a sheet when narrow |
| Receive (§7) | `L/Wallet/popups/ReceiveModal` | `ReceiveModalPage` | dialog or sheet |
| Activity (§8) | `I/views/HistoryView`, `L/Wallet/panels/ActivityFilterPanel`, `I/controls/TransactionDelegate`, `L/Wallet/popups/ActivityFilterMenu` | `TransactionDelegatePage`, `ActivityFilterMenuPage` | the same list inside the SSL's centre. Status has no detail page for a row; ours opens VM §6's decoded view |
| Settings (§9) | `L/Profile/ProfileLayout`, `L/Profile/views/{SettingsLeftTabView,SettingsContentBase,LanguageView,AboutView,ChangePasswordView}`, `L/Profile/views/wallet/{NetworksView,EditNetworkForm}` | `SettingsLeftTabViewPage`, `LanguageViewPage`, `AboutViewPage`, `NetworksViewPage` | SSL; narrow opens on the menu with nothing selected |
| Chat list, conversation (§11.2, §11.3) | `L/Chat/ChatLayout`, `L/Chat/views/{ChatView,ContactsColumnView,ChatColumnView,ChatContentView,ChatMessagesView,ChatHeaderContentView,CreateChatView}`, `I/views/chat/MessageView`, `I/status/StatusChatInput` | `ChatLoaderPage`, `MessageViewPage`, `StatusMessagePage`, `StatusChatInputPage` | SSL: list left, conversation centre, members right |
| Members, pins, search (§11.5) | `L/Chat/panels/UserListPanel`, `L/Chat/popups/PinnedMessagesPopup`, `M/AppSearch`, `S/Popups/StatusSearchPopup` | `UserListPanelPage`, `PinnedMessagesPopupPage` | the right panel; a popup |
| Verification, recovery (§11.4) | none (Status has no device verification by comparison) | — | ours: a flow of `open` entries |
| Shell, destinations (§2) | `M/AppMain`, `M/panels/PrimaryNavSidebar` | `PrimaryNavSidebarPage`, `StatusSectionLayoutPage` | `alwaysVisible: !isPortraitMode` |
| Signing review (§12.1) | `L/Wallet/popups/SignTransactionModalBase`, `I/popups/walletconnect/DAppSignRequestModal`, `L/Wallet/panels/{SignInfoBox,SignAccountInfoBox}` | `DAppSignRequestModalPage`, `SendSignModalPage` | a dialog that becomes a sheet. Learned: the frame (account, chain, fee, reject). Not its content, which is raw request text |
| QR scan (§7, §12.9) | `I/controls/QRCodeScanner`, `S/Components/StatusQrCodeScanner`, `I/popups/QRCodeScannerDialog` | `QRCodeScannerDialogPage` | a dialog whose height is uncapped as a sheet |
| Every SCaaS screen (§12.2 to §12.14) | nothing in Status: forms use the shared components; lists follow the accounts and activity screens; PqChat follows the chat screens; PqVault's item list follows the assets list | — | section 5's rules |

A separate, older Status mobile app exists (React Native, repository `status-im/status-mobile`). It is not on the build
machine and nothing here depends on it. It is named as a place to look, when a mobile screen task starts, for two
things the current app lacks: bottom-tab navigation in use, and a swipe on a message to reply.

## 8. Build features — SPECIFIED

| Feature of `app-rust` | Forwards to `app-core-rust` | Effect |
|---|---|---|
| (default) | `native-core` | native accounts, Matrix chat, user profiles; no SCaaS screen, no entry to one, no stub |
| `scaas` | `scaas` | VM §12.1 to §12.4, §12.14 |
| `pqchat` | `pqchat` (implies `scaas`) | VM §12.12 |
| `pqvault` | `pqvault` (implies `scaas`) | VM §12.13 |
| `zether`, `zether-anon`, `pqz`, `dex`, `admin` | the SDK's features of the same names (each implies `scaas`) | VM §12.5, §12.7, §12.6 and §12.8, §12.10, §12.11 |
| `devtools` | — | the WebView's developer tools; **never in a release build** (a build check, section 11) |

Variants are by Cargo features and compile-time constants only; nothing is generated to drop a screen. A screen whose
feature is off does not exist in the binary: its module is not compiled, and a symbol test holds that. The platform
is chosen by the target, never by a feature a user could mix.

## 9. The locked state and the lifecycle — SPECIFIED

Three things can be closed, each apart (VM §1, §11.1, §12.2): a **seed** (locked: no `derive`, no `sign`), the **user
profile** (locked: every seed locked, the Matrix client closed, every model emptied), and a **vault** of PqVault.

| Moment | What the app does | Why |
|---|---|---|
| The user locks | `lockProfile`; the unlock screen replaces every screen; `open` and `selection` are emptied | no screen of the profile stays drawn behind the lock |
| Idle for `autoLockMinutes` | the same, except while a proof runs: [the contract's rule on a lock and a running operation](../../app-common/viewmodel/view-model-contract.md#lock-and-proof), which is stated there once and not repeated here | VM §2.2, §9.2 |
| The app goes to the background (`appBackgrounded`) | every revealed secret is dropped at once and its screen leaves `reveal`; a cover is drawn over the app before the system takes its switcher snapshot (section 13); the auto-lock clock starts | the system keeps a picture of the last frame |
| The app returns (`appForegrounded`) | locks if the time away exceeds `autoLockMinutes`; a proof that ran meanwhile follows the same rule of the contract (measured on the monotonic clock, which a user cannot set back) | VM §2.2 |
| The system kills the process in the background | nothing to do: no secret outlives the process, the profile is locked at the next start by construction; operations already signed are in the SDK's state and resume from the chain (`op resume`) | CLI-SDK-0009, CLI-SDK-0018 |
| A proof or a prepare is interrupted (the app suspended or killed in `proving`) | nothing was signed and nothing was sent: the SDK's prepare returned no value. After a suspension the proof continues if the process lived, and the screen shows `proving` still; after a kill the user starts the operation again from an empty form (a form is not persisted: it can hold a plaintext amount) A lock of the profile during a flow follows the contract's rule linked above: only the user's own lock ends a proof; **a device lock is `appBackgrounded`**, and on Android the short foreground service lets the proof finish behind the lock screen | VM §2.2, §12.1 |
| A scan of a pool is interrupted | the scan ends without a result or with what the SDK kept; the view shows the last scan the SDK kept and its block; **the app does not start it again by itself** at return | CLI-TUI-0035 (3): a scan only on the user's request |
| A signed operation's send is interrupted | the row stays `inFlight` (`signed`); the SDK sends it at the next open; never drawn as failed | VM §12.1 |
| Chat while the seeds are locked | stays available (D23); it closes with the profile | VM §11.1 |

The profile being locked is the default state of every cold start on every platform. There is no "stay logged in"
setting of the app's own (Status has one; it is not taken). **With platform unlock turned on, the gate is the
platform's:** a prompt on macOS, Android and iOS; on Windows a yes-or-no prompt; **on Linux no prompt at all**, the
profile opens at start for whoever runs in the session, which is what section 12 says of it.

## 10. Secrets — SPECIFIED, with what a WebView keeps stated plainly

**The rule.** No mnemonic word, passphrase, key byte, recovery key, view key or revealed vault field is:

1. in a component's state, a signal, a context or a view-model snapshot, beyond the one action that carries it;
2. in the WebView's storage: no `localStorage`, `sessionStorage`, IndexedDB, cookie, Cache API or service worker is
   used at all, and the WebView's data directory is app-private and emptied at start;
3. in a log line, an error, a panic message or a crash report: the types that carry a secret implement neither
   `Debug` nor `Display`, and the WebView's console is not forwarded in a release build;
4. on the clipboard, except by the user's own act on a control that says so (VM §9.2, §12.13), with the clear the
   contract names;
5. in a URL, a deep link, a QR payload, a notification, a share or a file name.

**How a secret is typed.** A secret field is an uncontrolled input: its value is bound to no signal, **no handler runs
on its key or input events**, and it is read once, by the action the user starts (submit), which hands it to the core
as a zeroising buffer and clears the field. So nothing that needs the value at every key exists for a secret field: no
suggestion, no per-word state, no live strength meter. The passphrase's hint (VM §4 `passphraseHint`) and the words'
check are answers of the action. Its attributes ask the
platform to learn nothing from it: `type="password"`, `autocomplete="off"`, `autocapitalize="none"`,
`autocorrect="off"`, `spellcheck="false"`. The seed-word fields are `type="password"` too, so that a phone's keyboard
neither predicts nor learns them; "show the words I type" changes how the field is drawn, not its type (**to
verify** on each WebView, XM3: the CSS property that uncovers a password field's text).

**Autofill is turned off by the shell, not asked for by the page.** A password field invites the platform's autofill
and "save this password" offer, which `autocomplete="off"` does not stop: Android's autofill framework would offer to
save a passphrase or a seed word to the user's cloud password manager, and WebView2's general autofill keeps typed
names and addresses in its profile folder. The Android shell marks the WebView and its descendants as not important
for autofill; the Windows shell turns off WebView2's password-save and general-autofill settings; WKWebView and
WebKitGTK are checked for an offer (**to verify**, X4 and XM3: no save offer and no suggestion appears on any secret
field, and no typed value is in the WebView's data directory).

**How a secret is shown.** The words of a seed, a recovery key and a revealed vault field must be drawn, so they pass
through the WebView. They are sent for one frame's use, are removed from the page when the screen leaves `reveal`, at
`appBackgrounded` and after the contract's time limit, and are never in a snapshot that a test fixture or a debugger
of the view model reads.

**What the app cannot do, said honestly.** A WebView is a browser engine:

- A typed or shown secret exists for a time in the WebView's memory: in the page's text nodes or the input's value,
  in JavaScript strings (immutable, moved and freed by a garbage collector at a time of its choosing), in the
  engine's rendering structures, and in the buffers of the channel between the WebView and the Rust side. **None of
  those can be overwritten by the app.** Removing the element makes the memory unreachable; it does not erase it.
- On Linux and macOS the page runs in a separate web-content process of the engine, on Windows in WebView2's
  processes, on Android in the system WebView's renderer, whose version the device decides. Their memory, their swap
  and their crash dumps are outside what the app zeroises or locks.
- **The app's own Rust process holds copies it cannot erase either.** The buffer handed to the core is zeroising and
  memory-locked where the platform allows it; but before it, the submit event's form values arrive deserialised as
  ordinary strings; a revealed secret is a text node of the VirtualDom; and the edits that carry that node to the
  WebView are serialised into a buffer. Those three are freed, not overwritten. So rule 1 has one stated exception:
  **a reveal's text is in a VNode for as long as the reveal is on screen**, and a typed secret is in an event's
  strings for the length of the submit handler. The zeroised buffer protects one copy of several, on the Rust side
  too.
- So this front-end's guarantee is weaker than the terminal UI's and the core's: it **shortens the time** a secret
  is in the WebView and **never stores** it, but it does not claim the secret is gone from memory after use. An
  attacker who can read the process's memory, or who has code running in the WebView, reads it. The second is what
  section 11 is for.
- The stronger form, a secret field drawn by the platform outside the WebView (a native dialog for the passphrase
  and the words), is possible with one small native piece per platform. It is an open question (Q-X1; default: not
  in the first version, the residual stated in the app's own security page).

**Keys never reach this layer at all.** The core holds seeds and keys; `app-rust` holds handles and public values.
The rule above is about what the user types and what is decrypted for the user's eyes.

## 11. WebView hardening — SPECIFIED

The WebView is a renderer of the app's own bundled page and of nothing else.

| Property | Means | Test |
|---|---|---|
| **No remote content.** The page, its scripts, styles, fonts and images come from the app's bundle through the custom protocol. No network request is ever made by the WebView: the node, the homeserver and every endpoint are spoken to by the Rust side | a content-security policy in the page's head (`with_custom_head` or `with_custom_index`; the API has no policy setter): target `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src` only what Dioxus's own channel needs; `object-src 'none'; base-uri 'none'; form-action 'none'; frame-src 'none'` On Android the shell also blocks every network load of the WebView in its settings, which is stronger than a policy (**to verify** at X0 that the custom protocol's assets still load under it) | a page that asks for a remote script, image, style, frame and fetch gets none (a local listener sees no request); recorded per WebView |
| The policy is as strict as the interpreter allows, and no stricter claim is made | Dioxus's interpreter may need an inline script and a loopback channel for its edits; X0 records exactly what the pinned version needs (a hash or a nonce for its script, the one `connect-src` origin) and the policy allows that and nothing more. `'unsafe-eval'` is not allowed; if the pinned version cannot run without it, that is reported before any screen is built | the policy string is a constant with a test that fails on `*`, `'unsafe-inline'` without a hash, `'unsafe-eval'`, `http:` or a remote host |
| **No navigation out.** The WebView never leaves the app's own origin | `with_navigation_handler` returns false for every other URL; a new-window request is denied; no `<a href>` to an outside URL exists in the tree | a script that sets `location` or calls `window.open` changes nothing |
| **Links are opened by the user, outside.** A link in a message is a span (VM §11.5), drawn as text | activating it opens a confirmation that shows the whole URL, its host in ASCII form, and only `https`; on confirm the Rust side hands it to the system browser. Nothing is fetched for a preview | a message with `javascript:`, `data:`, `file:`, a custom scheme, an IDN look-alike and a bidirectional override is drawn inert; only the `https` one offers the confirmation |
| **Text from others is text.** A message body, a room name, a token symbol, an invoice's reference, a node's `detail` | rendered as text nodes through one function (`text::inert`); `dangerous_inner_html` is used nowhere; Matrix's `formatted_body` is never parsed as HTML | a source check refuses `dangerous_inner_html` outside `derived/` and `js/`; a render test feeds markup, script tags and control characters and compares the DOM text |
| **The channel between the page and Rust is Dioxus's own and nothing more** | no custom protocol handler of the app's beyond bundled assets; no command exposed to the page by name; every script the app evaluates is a constant in `src/js/` with its reason; no script is built from a string that holds another party's text | a source check: `eval` only with a constant of `js/` |
| If the pinned Dioxus carries its edits over a loopback socket | it binds the loopback address only, on a port the system picks, behind a path or key made per session | X0 reads the pinned source and records it; a local client without the key is refused |
| **No developer tools in a release** | `dioxus-desktop`'s feature `devtools` is on by default: the release profile depends on it with `default-features = false`; the context menu is disabled (`with_disable_context_menu`); Android's WebView debugging is off | a release build's symbol and feature list holds no `devtools`; on a device, the WebView is not listed for remote inspection |
| **What the page may ask the platform** | camera only while the scanner is open (section 13); no geolocation (the WebView's setting is turned off, since `wry` turns it on), no microphone, no notifications from the page, no clipboard read from the page | a page script asking for each is denied |
| **Files** | drag and drop into the window is off (`with_disable_drag_drop_handler`) except on the one control that takes a file; a dropped or picked file is read by the Rust side, never navigated to | dropping an HTML file on the window does not load it |
| **The WebView's own data** | an app-private directory (`with_data_directory`), emptied at start; no cache of pages (there is no remote page to cache) | after a session with canaries typed into every secret field, no file under the app's directories holds one |
| **An old system WebView** | the WebView is the system's on every platform but none bundles it: the Android WebView, WebView2 and WebKitGTK versions are read at start (WKWebView's is the system's version); below the floor X0 fixes for each, the app says so and does not open a profile | a faked version string shows the refusal |

**The browser extension's bridge (CLI-SDK-0037 (I5); desktop only).** The extension holds no key at first: it forwards
a page's request to this app by the browser's native messaging. That surface is the Rust side's, not the WebView's,
and it is the one way a request from outside reaches the app besides a deep link:

- a small host binary (`app-rust/src/bin/` or a crate beside it), started by the browser, speaks length-prefixed JSON
  on its standard streams and passes each request to the running app over a local socket of the user's own, created
  with owner-only rights; nothing is queued while the app is not running or the profile is locked;
- **one pairing, confirmed in the app:** the extension's key is shown with a code the user compares; until then, and
  for every origin the user has not connected, the answer is one name (`BridgeUnavailable`) whatever the app's state,
  and no account or connected list is given. The host's manifest names the one extension id allowed; with no store
  channel that id is fixed by a key in the extension's own manifest, built from source like the rest;
- a request carries the asking page's origin, set by the extension, never by the page. **Residual, stated: the origin
  is a claim.** Any program of the user's session can read the browser's stored pairing key, open the socket without
  the host binary and name any origin; a check of the peer process is best effort and not relied on. So the review's
  first line reads "asked by `<origin>`, as claimed by the browser extension's bridge; not proven", and the user
  signs by the decoded data;
- a request is data, as a deep link is: bounded before parsing, one pending at a time, shown as a notice; the review
  is drawn **in this app's window** and confirm is the user's there;
- what is answered and what is refused by name is the contract's section 12.15 and nothing more; the bridge exists
  only in a `scaas` build (CLI-SDK-0037 (I2): the SDK signs);
- nothing but the result (a signature, a refusal's name) goes back; no key, and no account beyond those the user
  connected to that origin.

Fixed scripts the app may evaluate, all in `src/js/`: splitting a pasted phrase over the seed-word fields inside the
form (nothing leaves the form), reporting which lines of a review are in view (if the pinned
Dioxus has no element-visibility event), setting the keyboard's inset as a CSS variable, moving focus into a dialog,
and drawing camera frames to a canvas for the scanner. Each takes no argument made from outside text.

## 12. Key storage and the biometric gate — SPECIFIED

What the operating system holds is **one random 32-byte platform secret per user profile**, the input of
`open_platform` (`scaas-profile`; `ProfileUnlock::Platform`), and nothing else: never the passphrase, never a seed,
never a vault key (the SCaaS research `2026-11-27-mobile-key-storage.md`, summary). The passphrase always opens the
profile; the platform secret is a convenience the user turns on (VM §9.2 `biometricUnlock`, after the passphrase is
typed, CLI-UPR-0026). **CLI-UPR-0023 (the owner's ruling) accepts the risk** that everyone enrolled on the OS account
opens a profile whose platform unlock is on; and platform unlock **never opens a seed or an imported secret key that
carries its own passphrase**: that passphrase is only typed. A platform secret that is stale or gone (`ProfileKeychainStale`) falls back to the passphrase.
The profile root is excluded from cloud backup and device transfer on every platform (D29).

| Platform | Store | The gate | State of the Rust support (read 2026-12-29) | If it is not enough: the smallest native piece |
|---|---|---|---|---|
| Linux | the Secret Service (GNOME Keyring, KWallet) through the `keyring` crate | the desktop session's own unlock; there is no biometric gate we rely on | `keyring` 4.2.0 | none. **Residual: the Secret Service gives an unlocked collection's items to any program of the user's session, without a prompt.** With the option on, any program running as the user opens the profile without the passphrase. The option is off by default, and its switch says exactly that. Without a Secret Service it is not offered |
| Windows | Credential Manager (DPAPI) through `keyring`; Windows Hello as the gate where present | Windows Hello's prompt | `keyring` covers the store; the Hello prompt is **to verify** (X3) | a call to `UserConsentVerifier` from Rust. **Residual: that prompt is a yes-or-no answer, not a key released by the prompt, and DPAPI opens the item for any program running as the user.** The same sentence on the switch as on Linux; off by default. A key that Hello itself releases (a credential of the Windows Hello key store) would close it: not in the first version |
| macOS | Keychain, this device only, with an access-control flag for the current biometric set or the login password | Touch ID or the password, enforced by the Keychain item itself | `keyring` 4.2.0 feature `keychain` / `protected`; access-control flags **to verify** (X3) | a call into `Security.framework` for the item's access control |
| Android | Android Keystore (StrongBox where the device has it): an AES key that requires user authentication wraps the platform secret; the wrapped bytes sit in the app's private files | `BiometricPrompt` bound to that key (a `CryptoObject`): the secret cannot be unwrapped without the prompt succeeding. Class 3 (strong) biometrics or the device credential | `keyring` 4.2.0 feature `android` stores an item; a key **bound to authentication** and its prompt are not covered. `robius-authentication` 0.3.1 gives a yes-or-no prompt, which a modified device can skip, so it is not enough alone | **about one Kotlin file** (`platform/android/…/KeyGate.kt`): make the key with `setUserAuthenticationRequired(true)` and `setInvalidatedByBiometricEnrollment(true)`, show the prompt, wrap and unwrap; called through `manganis::android::with_activity`. Learned from the Status app's `mobile/android/qt6/src/app/status/mobile/SecureAndroidAuthentication.java` and `ui/StatusQ/src/keychain_android.cpp`; written again |
| iOS | Keychain item, `WhenPasscodeSetThisDeviceOnly`, access control `biometryCurrentSet` | Face ID or Touch ID, enforced by the Keychain item; `NSFaceIDUsageDescription` in `Info.plist` | `keyring` feature `keychain` / `protected` (`apple-native-keyring-store`) lists iOS; the access-control flags are **to verify on a device** (XM5, needs a Mac) | **one Swift or Objective-C file**: `SecItemAdd` / `SecItemCopyMatching` with `SecAccessControl`, as the Status app's `ui/StatusQ/src/keychain_apple.mm` does; written again |

Rules for every platform: a changed biometric enrolment invalidates the platform secret (the user types the passphrase
and turns the option on again); a failed or cancelled prompt leaves the profile locked; the option is **off by
default on every platform** and is turned on only after the passphrase is typed; where the store is not bound to the
prompt (Linux, Windows: the residual in the table) the switch states that any program of the session can then open
the profile, and the settings screen keeps the sentence beside it; no second, promptless store exists (Status's
"stay logged in" is not taken); turning the option off deletes
the platform secret first. What hardware does not do is said on the settings screen: it gates one secret on this
device, it does not protect a seed from code running inside the app.

## 13. The platform parts of a phone and a desktop — SPECIFIED

For each need: what the Status app does (learned at `0c1b85ece5`: `M:` = `mobile/`, `N:` = `ui/StatusQ/src/`,
`J:` = `mobile/android/qt6/src/app/status/mobile/`), what Dioxus 0.7 gives, and the smallest piece that fills a gap.
Every native piece is our own file under `platform/`, a few dozen lines, called from `shell/`.

| Need | Status solves it by | Dioxus 0.7 gives | Gap, and the smallest piece |
|---|---|---|---|
| App goes to the background or returns | Android `onPause` / `onResume` in `J:StatusQtActivity.java`; iOS a suspend bridge. It has no lock on return | `tao`'s `Suspended` / `Resumed` through `use_wry_event_handler` | none expected (**to verify** on both, XM1). Low memory is not delivered: not needed, the app keeps nothing it cannot lose |
| A long proof while the app is not in front | a separate always-running service process for its backend (`M:statusgo_service`, ADR 0001) | nothing | Android stops a background app's work after a short time. Smallest piece: a **foreground service of the short kind** that the shell starts when `proving` begins and stops when it ends, with a notice that says only that the app is working. iOS: `beginBackgroundTask`, which gives a short, system-chosen time; a longer proof is suspended and continues at return. No always-running service is taken. How long proofs take on a phone is **unmeasured** (section 18) |
| The secure-screen flag | nothing: no `FLAG_SECURE` and no screenshot protection was found in its sources | nothing | Android: `FLAG_SECURE` set on the window while a screen is marked secret, and for the whole app when the user chooses (one call through `with_activity`); it also blanks the switcher's picture. iOS has no public way to stop a screenshot: the shell draws a cover at "will resign active" so the switcher's picture is blank, hides secrets while the screen is being captured or mirrored, and VM §10's `captureRisk` warning is shown. Windows: exclude the window from capture while secret. macOS: the window's no-sharing mode, treated as best effort. Linux: none exists; the warning is shown |
| Deep links | `N:urlschemeevent.cpp`, intent filters in `J:StatusQtActivity.java`, an iOS URL scheme and associated domains | `[deep_links]` in `Dioxus.toml` writes the manifest and plist entries; delivery at run time is `tao`'s `Opened` event, not confirmed on Android | our scheme is the `scaas:` URI of the QR format (CLI-QR-0002) and nothing else. A link is **data**: it fills a form or opens an invoice's first screen, makes no request and signs nothing (VM §12.9). **A link never replaces or dismisses anything.** It is bounded (4 KiB, checked before any parsing) and held as **one pending item**: a second link while one is pending is dropped. It is shown as a notice ("a payment link is waiting") that the user opens or discards. While the profile is locked the notice waits behind the unlock and nothing of the link is parsed or shown before it; while a flow or a dialog is open (`open` not empty) the notice sits beside it and the flow is untouched. A form filled from a link says so on its first line. If delivery fails on Android: read the intent's data in `MainActivity` (a few lines). No web domain is claimed |
| QR by camera | `I/controls/QRCodeScanner` over a Qt camera module | on Android `wry` turns a page's camera request into the runtime permission; WKWebView grants capture; **Linux's WebView denies it** | one fixed script draws camera frames to a canvas and hands a grey-level frame to Rust a few times a second, where `scaas-qr`'s image layer decodes it (PLANNED there). The camera permission is declared (`CAMERA`, `NSCameraUsageDescription`) and asked for only when the scanner opens. On Linux the scanner takes an image file or a pasted image instead |
| Share out (an address, an invoice's text) | `N:shareutils_android.cpp`, `J:ShareUtils.java`, `N:shareutils_ios.mm` | nothing | Android: an `ACTION_SEND` intent (a few lines). iOS: `UIActivityViewController`. Desktop: copy. **Never a secret, never a view key, never a profile export** |
| Share in (text sent to the app) | intent filters, an iOS share extension | nothing | not in the first version. An iOS app extension is refused while the app holds the profile open (CLI-UPR-0014), so share-in on iOS would be a design of its own |
| Picking a file (an ASP list, a handoff file, a profile to import) | `S/Popups/Dialog/StatusFileDialog`, the Storage Access Framework (`J:SafHelper.java`), the iOS document picker | a file input works in the WebView on both (`wry` implements the chooser); `rfd` has no mobile support | desktop: `rfd`. Mobile: the WebView's file input for reading, the bytes read by the Rust side |
| **Writing a secret file** (a view key, a profile export) | — | nothing on mobile | the contract's rule (VM §12.7 rule 8): **a target the platform marks as synchronised is refused**. Android: the system's "create document" picker, then the chosen URI's provider is checked against an allow-list of **local** providers (device storage, downloads); any other provider (a cloud drive) is refused. iOS: the first version offers **only the app's own local documents folder**, marked as excluded from backup, which the user reaches through the Files app; a picker that could name iCloud Drive or a third-party provider is not offered, since iOS does not mark every synchronised provider. Desktop: the path the user names; refused where the system marks the place as a cloud-synchronised item (macOS's ubiquitous-item flag, a Windows sync root), and otherwise **no claim is made** that a folder is not synchronised by another program, and the screen says so. The file is created new, owner-only, in one step; an existing path or a link is refused |
| Paste | `S/Controls/StatusPasteButton` with the iOS paste control | the WebView's own paste into a focused field | none for fields. The app never reads the clipboard by itself |
| Copy with a clear | `N:clipboardutils.cpp` | not confirmed on mobile | Android: `ClipboardManager` with the "sensitive" mark for a vault field; iOS: `UIPasteboard` with an expiry. The clear runs at its time if the app is in front, else at the next return; the screen says so |
| Edge swipe | `S/Controls/NativeSwipeHandler` (it opens its drawer) | the system's back gesture reaches the shell | not needed: there is no drawer (section 5) |
| On-screen keyboard height | `J:KeyboardUtil.java`, iOS keyboard tracking, `adjustNothing` in the manifest | the template sets no soft-input mode | our manifest sets `adjustResize`; the page uses `interactive-widget=resizes-content` or the `visualViewport` script. If a WebView reports neither: read the IME inset in `MainActivity` and set the CSS variable |
| Safe areas | Qt's `SafeArea`, `J:StatusBarUtil.java` | CSS `env(safe-area-inset-*)` with `viewport-fit=cover` | **to verify** that the Android WebView reports the insets under edge-to-edge (XM1); else the same inset read as above |
| Local network permission (iOS) | `N:localnetworkpermission_ios.mm`, for pairing devices | — | not needed: the app pairs no device over the local network. A user's own node on the local network is an endpoint like any other; iOS then asks once, and `NSLocalNetworkUsageDescription` says why |
| Notifications | a foreground service that shows local notices decided by its backend (ADR 0002), with inline reply | a permission key only | section 19 |
| Haptics, shake, save to gallery, in-app update | small helpers | nothing | none taken |

Android manifest of the first version: `INTERNET`, `CAMERA` (asked when the scanner opens), `USE_BIOMETRIC`,
`POST_NOTIFICATIONS` (Android 13 and later show the proof's notice only with it; asked when the first proof starts, and
a refusal changes nothing but the notice),
`FOREGROUND_SERVICE` with its short-service type; `allowBackup="false"` and the data-extraction rules that exclude the
app's files (D29; Status sets `allowBackup="true"`). No `REQUEST_INSTALL_PACKAGES`, no NFC, no boot receiver.
iOS `Info.plist`: `NSCameraUsageDescription`, `NSFaceIDUsageDescription`, `NSLocalNetworkUsageDescription`; no
background modes.

## 14. Vietnamese input — SPECIFIED

Text is typed into the system WebView's fields, so the operating system's input method does the composing; the app
ships no input method of its own.

| Rule | Test |
|---|---|
| **A key acts only outside composition.** Enter-to-send, Tab-to-accept, Esc and every shortcut ignore a key event that arrives while an input method is composing (the event's composing mark, or between `compositionstart` and `compositionend`) | type "Tiếng Việt" with Telex (`Tieengs Vieetj`) and with VNI (`Tie61ng Vie65t`) into the composer, an account name, a memo and a search field; nothing is sent, moved or closed before the text is committed |
| **The value is taken at commit.** A field's text reaches the presenter from the input event after composition ends; the app never writes a field's value back while it is composing (that resets the input method's state and doubles or drops letters) | the committed text equals the expected string, in NFC, in every field above |
| **Limits count what is stored**: the contract's lengths are in Unicode scalar values of the NFC form, never in key presses or UTF-16 units | a name of 64 Vietnamese letters with stacked marks is accepted; 65 is refused |
| **Search is by the text as typed**, case-folded; a search without marks is not promised | "viet" does not have to find "Việt" |
| Secret fields take no input method (they are password fields) and are tested with ASCII and with a pasted non-ASCII passphrase; the BIP-39 passphrase's non-ASCII warning is shown (VM §4) | — |

Matrix to run (X4): Linux (IBus with Unikey or Bamboo, X11 and Wayland, WebKitGTK), Windows (the system's Vietnamese
Telex and VNI keyboards, UniKey; the known defect #5246 is Korean on Windows after a window move, so the test moves the
window first), macOS (the system's Vietnamese input sources), Android (Gboard Vietnamese, Laban Key), iOS (the system's
Vietnamese keyboards, Telex and VNI). Results go to the spike report (Qt plan C7), per WebView and input method.

## 15. Languages — SPECIFIED

English and Vietnamese, chosen by `setLanguage` (VM §9.2), `system` at first run. Texts are Fluent files in
`assets/i18n/` loaded by `dioxus-i18n` (pinned with `=`; a community crate: if it fails X0's check, the loader is forty
lines over the `fluent` crate, and nothing else changes).

- A message key exists for every error name, warning name, SDK code, state name and mark the contract lists; a test
  compares the key set with the names parsed from the contract, both ways, for both languages. A name with no text is
  a failed build, never a blank or the raw name on screen.
- One message for each name of the SDK, never one message for two names (VM §12).
- Amounts are never formatted by the locale's number rules: the decimal point is placed on the string (VM §1), with
  the locale's separator sign only.
- Dates and times follow the device's locale and time zone; day grouping is by the local day (VM §11.3).
- English is the reference text; the Vietnamese file is written by a person, reviewed, and never machine-filled at
  build time.
- A text from another party is never passed through a message template as markup.

## 16. Accessibility — SPECIFIED

The page is HTML, so the platform's assistive technology reads it through the WebView: semantic elements first
(`button`, `nav`, `main`, `dialog`, lists), `role` and `aria-*` where an element has none.

- Every action is reachable by keyboard alone on a desktop, in an order that follows the screen; focus is always
  visible; a dialog traps focus and returns it to what opened it.
- Nothing is told by colour alone: a mark is a word (`unlisted`, `unverified`, `delegated`), a state is a word.
- A change the user did not cause (an operation's new state, an incoming message, a refusal) is announced through a
  live region, politely; a secret is never announced, and a revealed secret's element is marked so that it is read
  only when the user moves to it.
- Text scales with the system's setting up to 200 % without a clipped control; the layouts hold at 320 CSS px of
  width.
- Contrast of text is at least 4.5 to 1 in both themes; touch targets as section 5; motion is reduced when the
  system asks.
- The review (VM §12.1) is readable line by line with a screen reader, and `confirmLive` counts a line as shown when
  it was drawn in view, whoever read it.

Tested by the render tests (roles and names present per state), by an automated check of the built page for contrast
and names, and by one pass with a screen reader per platform (VoiceOver needs a Mac; TalkBack runs on the emulator;
Orca on Linux; Narrator on Windows), recorded in the spike report.

## 17. Errors — SPECIFIED

- An action ends in success or one name (VM §1). The screen shows the message of that name in the user's language,
  beside the control that asked, and keeps what the user typed.
- An operation's end is its row's state, never a toast that disappears.
- A node's `detail` is shown only on request, framed as text from the node, as inert text.
- `Internal` and a panic: the app shows one screen that says so, writes a log line with the code and no secret, and
  locks the profile. No crash report leaves the device; none is sent anywhere.
- `AbiMismatch` (the view-model version or a feature bit differs from the library's) refuses to start and says which
  side is older.
- A refusal by name before a proof, where a chain cannot carry a form (VM §12.1), is shown with the SDK's figures;
  the app offers no smaller form by itself.

## 18. Proving and scanning on a phone — SPECIFIED as rules; every figure unmeasured

The SDK's documents in SCaaS `dev` hold gas figures and sizes; they hold **no measured time or memory for a proof, a
scan or a key derivation on a phone**. So no figure is given here.

- **The measurement comes before the pool screens** (plan XM0, a test binary with no screen; XM6 repeats it through
  the finished app). It measures, on at least one mid-range Android device and
  one iPhone, with the release profile: the time and the peak memory of each operation that proves (Zether transfer
  and unshield, PQZ transfer and unshield at the build's parameter set, each pool's withdraw), of a scan over a
  stated number of notes, of a vault's unlock, and of the profile's key derivation; and it records them in a run
  summary, with the device and the system version. Timing runs need the machine quiet; they are asked for first.
- Until then the screens are built with no expectation shown: `proving` says that it runs and cannot be cancelled,
  and shows no estimate and no percentage the SDK does not report.
- The profile's key-derivation cost is the profile layer's rule per device (CLI-UPR-0021): a cost the device cannot
  pay is a named refusal, not a slow screen.
- If an operation does not fit a phone's memory or the system's time for a foreground service, that is a finding
  with numbers for the SCaaS owner; the app does not lower a parameter and does not hide the operation by itself.
- The Zether pool's reference string (3,552,323 bytes, fetched once per release) is fetched when the user first opens
  the pool's screens, with its progress as the SDK reports it (VM §12.7).

## 19. Notifications — SPECIFIED: none in the first version

| Kind | Ruling | This front-end |
|---|---|---|
| A note received in a pool; a taxed payment received; anything a scan or a match found | never, by any channel (CLI-TUI-0035 (4), CLI-TUI-0036 (4)) | no code path exists that could raise one: the pools' and payments' models have no notification field (VM §12.7 rule 6) |
| A Matrix message | `scaas-matrix` registers no pusher by default; a push is `event_id_only`; none for a hidden profile (CLI-MTX-0008) | no push and no local notice in the first version. The badge on the Chat destination (`unreadTotal`) is inside the app only |
| A PqChat message | none by default; on the user's opt-in, `event_id_only` with a generic text, no sender, no session name (CLI-PQC-0019 G3) | **PLANNED**, with its own design: it needs the platforms' push services and a push gateway, which no ruling has placed yet (question Q-X3) |
| An operation's end | no ruling | inside the app only: the row's state and a live-region announcement |
| The foreground service's notice during a proof (Android requires one) | it reports no event | generic text ("scaas-app is working"), no amount, no name, removed when the work ends |

## 20. Tests — SPECIFIED

| Level | What | Runs on |
|---|---|---|
| Presenter | the flow fixtures of `app-viewmodel` (the plan's VM2, VM3) | any machine |
| Render | for every fixture state, the screen rendered to markup at a **wide** and at a **narrow** size shows every role the contract lists for that state, with its accessible name (the plan's VM7); inert text stays text | any machine (`dioxus-ssr`; no WebView). **This level computes no layout**: the same markup comes out at both sizes, so it proves the roles exist, not that they can be seen |
| Layout | per screen, in a real engine (headless Chromium over the rendered markup with the app's CSS; WebKitGTK for the hardening rows): at 1280 px and at 360 px every role the fixture lists is **visible, inside the viewport or reachable by scrolling its own pane, and not covered**; "reject", the confirm control and the detail pane by name | any machine with the headless browser, pinned |
| Hardening | section 11's table, against the real WebView | Linux for WebKitGTK and the Android emulator; a Windows machine for WebView2; a Mac for both WKWebViews |
| Secrets | canaries typed into every secret field and shown in every reveal; afterwards no canary in the app's directories, its logs, the clipboard or a view-model snapshot (required absent). A core dump of the app's own process taken after the reveal closed is scanned too and reported as **expected present, bounded in time**: the test records whether and how long a canary stays, and fails only if one is found in a signal or a snapshot | every platform's shell |
| Input | section 14's matrix | per platform |
| Lifecycle | background and return with a short and a long time away; a kill in the background; a proof interrupted; a scan interrupted; a rotation and a resize in the middle of a flow (the flow's state is unchanged, since no size is in it) | the Android emulator; an iOS simulator and one device |
| Key gate | a platform secret stored, read after the prompt, refused after a cancelled prompt, invalidated by a new enrolment | Android emulator (it has a simulated fingerprint); iOS needs a device for Face ID's real path |
| End to end | create, unlock, receive, send to review on a local chain; a Matrix message between two instances against a local homeserver under a memory cap | Linux desktop; then the emulator |
| Cross-front-end | the same mnemonic gives the same addresses as the Qt front-end; a vault written here opens there | Linux |

**What this Linux machine can run:** everything for the Linux desktop target; the Android build, the emulator
(x86-64 image) and instrumented tests, since the Android SDK and NDK are installed; TalkBack and Gboard on the
emulator. **What needs a Mac:** every iOS build, the simulator, a device run, VoiceOver, the macOS desktop target,
and both Apple bundles. **What needs Windows:** the WebView2 hardening and input rows and the Windows bundles (a
virtual machine serves). A physical Android phone is needed for the camera, a real fingerprint sensor, StrongBox, and
section 18's measurements.

Heavy builds run in the foreground under the memory cap, one at a time; an emulator is given its own memory limit.

## 21. Packaging and distribution — SPECIFIED as rules; channels are the owner's

- **Nothing built is published on GitHub**: no release asset, no package registry entry, no Pages build
  (ARCH-POS-0027). The repository holds source, build scripts and verify scripts; CI builds and tests, and publishes
  text and JSON only.
- **Versions pinned:** `dioxus` with `=`, `dx` at an exact version installed from source, the Android gradle plugin,
  SDK and NDK versions, each at least 14 days old when pinned, each recorded in the build script.
- **Signing keys are never in the repository, in `Dioxus.toml` or in CI on GitHub.** `dx`'s `[android.signing]`
  wants passwords in the project file and is therefore not used: the unsigned artefact is signed by the platform's
  own tool on the owner's machine or the owner's signing service.
- **Channels** (which ones is the owner's choice, questions Q1, Q3 and Q5 of the SCaaS research
  `2026-11-27-app-distribution.md`; default: build from source only, until the owner names a channel):

  | Platform | Channels that fit the rule | Note |
  |---|---|---|
  | Android | Google Play (an app bundle uploaded by the owner; Play signs the installs); the owner's own download or own F-Droid-format repository outside GitHub; a user's build from source | F-Droid's main repository builds from source but requires a free-software licence, which this repository's licence is not held to be |
  | iOS | the App Store and TestFlight, uploaded from a Mac | no other channel exists for the general public |
  | Linux | a user's or a distributor's build from source; a `.deb` / `.rpm` / AppImage on the owner's own server | Flathub requires a build from source without network and a free-software licence |
  | Windows, macOS | the owner's own server (signed, notarised on macOS); a store | `winget` and Homebrew casks point at a prebuilt binary's URL and hash, which must then be hosted outside GitHub |

- **Reproducible builds** are an aim, **unmeasured**: the verify script rebuilds from the tagged source with the
  pinned tools and compares hashes; where a platform's packaging is not reproducible (signatures, timestamps), the
  script says which bytes it leaves out. The published hash list is text, so it may be on GitHub.
- **Updates:** the store's on phones; none built into the app on a desktop in the first version (no self-updater, no
  update check that calls a server of ours).
- The licence page in `about` lists every dependency's licence and the MPL-2.0 notice of any file under
  `src/derived/`.

## 22. Icons, theme, and what is not taken from Status — SPECIFIED

- **Learning is the default.** Behaviour and structure are written again in RSX and CSS from reading the sources of
  sections 6 and 7. No QML file is translated line by line.
- **A close translation is a derived file.** If a task finds that one file's logic is worth translating closely, the
  result is a file of its own under `src/derived/`, licensed MPL-2.0, with a header naming the source file and the
  commit (`status-im/status-app` at `0c1b85ece5`), listed in the plan's task and on the app's licence page. **The
  plan names none today**; the only candidate anywhere is the message-formatting parser, which belongs to
  `app-viewmodel` or `scaas-matrix`, not to this crate (VM Appendix A.3, question Q5).
- **Never taken:** the Status name and marks, its logos, icons, illustrations, its identicon and emoji-hash look, its
  colour scheme, its emoji font, its sounds. No asset file of the fork or the upstream checkout is copied into this
  repository.
- **Icons:** one open set, bundled, pinned by its release and recorded with its licence text in `assets/icons/`.
  Default: **Lucide** (ISC licence; **to verify** at XC1 that the pinned release's licence file says so), drawn as
  inline SVG; where it lacks a symbol we draw our own in the same grid and license it as this repository.
- **Fonts:** none bundled: the system's interface font, and the system's fixed-width font for ids and addresses. This
  keeps Vietnamese marks correct on every platform and adds no font licence. The emoji of device verification are the
  system's.
- **Theme:** our own design tokens in `assets/style/tokens.css` (colour, space, radius, type sizes), light and dark,
  under this repository's licence. The app's name on screen and its bundle id are the Qt plan's B11 (the owner's).

## 23. Open questions — for the owner

| Id | Question | Default if not answered |
|---|---|---|
| Q-X1 | Secret fields drawn by the platform outside the WebView (section 10)? | no; the residual is stated on the app's security page |
| Q-X2 | Android: a short foreground service during a proof (section 13)? | yes, with the generic notice; without it a proof may be stopped when the app leaves the front |
| Q-X3 | PqChat pushes on opt-in: which push gateway, and who runs it (section 19)? | not built until ruled |
| Q-X4 | iOS export targets: only the app's own local folder (section 13)? | yes |
| Q-X5 | The bottom bar when narrow, instead of Status's drawer (section 5)? | yes |

The questions about the contract itself (watch-only accounts, topics, the parser's port) are in the
plan's [open questions](../plans/2026-11-17-scaas-app-rust.md#open-questions-for-the-owner).
