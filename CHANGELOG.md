# Changelog

## 1.1.1 — 2026-12-09
- Gated `DialogV2` usage to Foundry VTT v13+ (`game.release.generation >= 13`) so Foundry v12 uses native V1 `Dialog` without hitting v12's early `DialogV2` callback/layout regressions.
- Replaced Foundry's version-divergent `ImagePopout` calls for gallery and terminal image previews with a bounded, CitiNET-themed read-only preview dialog (`ctOpenImagePreview`) that works cleanly on both Foundry v12 and v13 with zero deprecation warnings.

## 1.1.0 — 2026-12-09

Promoted the v1.1.0-beta.1–beta.6 line to stable release with full Foundry VTT v13 (verified 13.351) and Cyberpunk RED Core 0.93.0 support while preserving Foundry v12 compatibility.

- Added Foundry VTT v13 (verified 13.351) and Cyberpunk RED Core 0.93.0 compatibility while preserving Foundry v12 support.
- Added **Simple Calendar Reborn** (`foundryvtt-simple-calendar-reborn` v2.5.4) detection alongside legacy Simple Calendar (`2.4.17–2.4.18`) so the in-world terminal clock and timestamps stay online on Foundry v13.
- Updated `getSceneControlButtons` to support Foundry v13's object-based scene controls (`tokens` / `onChange`) alongside v12's array format.
- Updated **Monk's Active Tile Triggers** integration status and helper warnings to support v13 (`verified: 13.06`, no restrictive `12.02` maximum cap), and verified **Hexcode Breach Lite** `1.2.2` compatibility.
- Migrated `ctPromptName`, `ctConfirm`, `ctContentEditor`, and `ctPromptTerminalPush` to `DialogV2` (with v12 fallback), added in-body button/Enter guards, pinned footers with scrollable `.dialog-content` panes, viewport top clamping, and fixed v13 checkbox rendering.
- Updated `FilePicker`, `TextEditor` (`enrichHTML` / `getDragEventData`), `ImagePopout`, and `ProseMirrorEditor` lookups to prefer Foundry v13's `foundry.applications.*` namespaces with v12 fallbacks.
- Hardened CPR 0.93.0 Autofixer Vehicle Item delivery in `purchaseVehicle` by stripping stale `cprInstallTree` flags and passing `{ createInstalled: false, CPRsplitStack: true }`.
- Preserved all v1.1.0 beta features: native GM-to-player terminal push, authoritative assigned-Character operator resolution with live switching refresh, optional Hexcode-gated Security System and read-only CPR NET Architecture previews, shared persistent RollTable file reveals, Memory Chip-validated Shard exports, and simulated-network external link blocking.
- Fixed Security System NET Architecture previews on Foundry v13 / CPR 0.93.0 (`ApplicationV2` / `DocumentSheetV2`) by defining a read-only `isEditable` override instead of mutating frozen `sheet.options`, locking preview form inputs, and avoiding `PrimaryCanvasObject#document` traversal warnings during Tile lookup.
- Added recommended Simple Calendar Reborn/Simple Best Practices to `README.md`

## 1.1.0-beta.6 — 2026-09-11

- Fixed stale Netrunner authorization surviving a live player Character switch until that player refreshed Foundry. A player's assigned Character is now the authoritative CitiNET operator; a controlled Token is only the fallback when no Character is assigned, while GM Preview retains selected-Token priority.
- Added player-client refresh handling for assigned-Character updates, controlled-Token changes, and canvas changes so an already-open decrypted page is immediately rebuilt against the new operator instead of remaining visible in stale HTML.
- Added a final operator check to the Hexcode result handshake. Changing away from the Netrunner who started a breach before it resolves leaves the CitiNET content encrypted.
- Preserved beta.5's bounded player-push selector and audited optional-module ranges without terminal data, unlock, trace, or Tile migration.

## 1.1.0-beta.5 — 2026-09-10

- Fixed long assigned-Character and owned Scene-Actor names expanding Foundry's native player dropdown beyond the push dialog. The dropdown now contains only a short player-account label, while full names appear in a bounded, scrollable, wrapping detail panel that updates with the selection.
- Recorded the completed Foundry v12 compatibility audit: Monk's Active Tile Triggers supports v12.01–v12.02 and is verified at v12.02; Simple Calendar supports v2.4.17–v2.4.18 and is verified at v2.4.18.
- Added an Unsupported Manager diagnostic for detected recommended-module versions above an audited maximum. Monk's v13.01 is intentionally outside this package's range because it targets Foundry v13.
- Preserved beta.4's live-validated dependency-free one-player push, receiver-side Scene and Hexcode enforcement, read-only NET Architecture preview, and optional Tile automation without data migration.

## 1.1.0-beta.4 — 2026-09-10

- Added a native GM-to-player terminal push that works without Monk's Active Tile Triggers. Each terminal card now has a paper-plane button that opens that terminal for one selected connected player.
- Added a compact target selector with one option per online non-GM user. The selector identifies each user's assigned Character and Actors they own through Tokens on the active Scene without duplicating users, omitting offline accounts, or hiding online players who do not currently own a Scene Token.
- Added `CitiNet Terminal — Push to Player`, an optional generated GM hotbar Macro with terminal and player selectors, plus `game.citinetTerminal.pushTerminal(terminalId?, userId?)` for direct use.
- Kept the receiver authoritative for access checks: Scene-local restrictions, publication state, Hexcode locks, Netrunner authorization, and read-only NET Architecture preview behavior are unchanged and cannot be bypassed by a push.
- Kept Monk's v12.02 as an optional verified Tile-automation path. CitiNET's Manager, native push, direct API, security Files, NET Architecture previews, and calendar-offline fallback remain usable without recommended dependencies.
- No terminal data, Tile binding, player unlock, trace, or content migration is required from beta.3.

## 1.1.0-beta.3 — 2026-09-10

- Fixed player previews reaching the native CPR NET Architecture sheet but being rejected by Foundry with `You do not have sufficient permission to view the sheet for this Item.`
- Grants only the current viewer OWNER permission on the locally constructed in-memory preview Item so Foundry's sheet permission check can pass, while forcing the sheet to render read-only.
- Keeps the preview parentless and non-persistent. No permission is added to the source Actor, source Item, or world, and the File's fresh Hexcode authorization check remains unchanged.
- Prevented CitiNET's static settings default from requesting a Simple Calendar timestamp during Foundry's early `init` hook, before Simple Calendar has loaded its active calendar. Normal live timestamps and calendar displays are unchanged after `ready`.

## 1.1.0-beta.2 — 2026-09-09

- Fixed NET Architecture previews failing on player clients because beta.1 used Foundry's deprecated temporary `Document.create()` route, which the CPR Item class does not return as a sheet-ready document.
- Constructed the snapshotted CPR `netarch` Item directly with Foundry v12's required `new Document()` path, assigns only a temporary local ID, and continues to render the native CPR sheet read-only without creating a world or Actor Item.
- Preserved fresh-database Hexcode authorization checks before every preview. No lock, security status, Architecture, Tile, or world-data behavior changed.

## 1.1.0-beta.1 — 2026-09-09

- Added an optional Security System panel to Local Files with a GM-authored title and description plus a shared GM-controlled ONLINE, COMPROMISED, or OFFLINE status light.
- Added drag-and-drop snapshots of native Cyberpunk RED `netarch` Items from Character sheets, world Items, and compendiums. Authorized players can open the snapshot in the native CPR sheet as a temporary read-only preview.
- Kept the security profile behind the Local File's existing Hexcode Breach gate. A verified breach grants access but never changes the shared status, runs the NET Architecture, discovers devices, controls Tiles, or applies physical consequences.
- Added Manager diagnostics for optional integrations, with Monk's Active Tile Triggers v12.02 as the tested Foundry v12 floor, Simple Calendar v2.4.18 as verified, and Hexcode Breach Lite v1.2.0 as verified. Recommended integrations keep an open maximum version.
- Added a warning when creating the helper Macro with an installed Monk's Active Tile Triggers version older than v12.02. Monk's remains recommended rather than required.
- Bumped the normalized world-data schema to 7. Existing Files receive a disabled empty Security System profile automatically; no manual migration is required.

## 1.0.1 — 2026-09-07

- Fixed newly typed text in the native ProseMirror visual editor inheriting black text on CitiNET's black editor canvas.
- Scoped the forced off-white text color and cyan caret to the editable visual canvas only, leaving Foundry's native toolbar, Format/Font/Table dropdowns, and authored HTML colors untouched.
- Applied the shared fix to Email, Local File, and CitiNET Page editors. Existing content and world data require no migration.

## 1.0.0 — 2026-09-06

- Promoted the live-validated `0.8.0-beta.8` codebase to CitiNET Terminal's first stable release.
- Includes Scene-local computers, World-portable laptops, Autofixer terminals, Tile binding and unbinding, Inbox email, Local Files, global CitiNET Pages, universal trace controls, and the generated Monk's Active Tile Triggers helper Macro.
- Includes Foundry's native ProseMirror visual editor with HTML Source switching for Email, Local File, and CitiNET Page bodies.
- Includes persistent shared RollTable File reveals: the first live player open locks one result for every player across terminal windows, Scenes, and restarts until the GM clears or rerolls it.
- Includes Memory Chip-validated Shard exports and fail-closed encrypted content integration with Hexcode Breach Lite v1.2.0 or newer.
- Existing terminal content, Tile bindings, read state, unlocks, traces, and shared reveals require no migration from `0.8.0-beta.8`.

## 0.8.0-beta.8 — 2026-09-06

- Replaced CitiNET's toolbar reconstruction with Foundry's complete native `.editor.prosemirror` host contract, matching the character-sheet and Journal editor structure.
- Removed every CitiNET `.editor-menu` layout rule. Foundry now exclusively controls toolbar wrapping, nested menu visibility, and Format, Font, and Table dropdown placement; CitiNET retains only its normal yellow button and cyan-hover palette.
- Confirmed the supplied browser log contains no CitiNET or ProseMirror runtime failure—the beta.7 defect was missing stylesheet context rather than failed editor initialization.
- Applied the shared host fix to Email, Local File, and CitiNET Page editors while preserving HTML Source, Enter handling, saved content, and Hexcode Breach Lite v1.2.0 behavior.

## 0.8.0-beta.7 — 2026-09-06

- Kept the requested CitiNET-styled outer ProseMirror controls—Format, Font, Table, lists, horizontal rule, image, link, clear formatting, and HTML source—including their cyan hover state.
- Corrected the toolbar selector to target only the topmost `.editor-menu`. Nested Format, Font, and Table command trees no longer inherit the toolbar's forced flex layout, so only Foundry's native dropdown opens from each circled control.
- Applied the shared fix to Email, Local File, and CitiNET Page editors without changing HTML Source, saved content, or Hexcode Breach Lite v1.2.0 behavior.

## 0.8.0-beta.6 — 2026-09-06

- Reduced the Email, Local File, and CitiNET Page visual editor toolbar to Foundry's compact top-level controls: Format, Font, the Table symbol, and the standard icon buttons.
- Removed CitiNET's styling from ProseMirror popovers so Format, Font, and Table menus use Foundry's native hidden/open states, layout, and interaction without duplicated command trees.
- Preserved beta.5's Hexcode Breach Lite v1.2.0 bridge, shared randomized file reveals, portable terminals, Tile unbinding, authoring behavior, and saved data without migration.

## 0.8.0-beta.5 — 2026-09-06

- Fixed Foundry's ProseMirror dropdown trees appearing permanently expanded inside Email, Local File, and CitiNet Page editors. CitiNet now styles only the real top-level toolbar and leaves submenu visibility to Foundry's editor controls.
- Restyled open ProseMirror popovers as compact, scrollable CitiNet menus without replacing or forking Foundry's editor engine.
- Updated optional Hexcode Breach Lite compatibility, manifest guidance, runtime version checks, and documentation to stable v1.2.0.
- Verified CitiNet's Scene/Portable puzzle listing, scoped puzzle launch, Netrunner gate, and explicit `closeHBLPlayerApp` outcome handshake against Hexcode v1.2.0. Full success now also requires a complete, unique `solvedSequenceIds` list, supporting overlapping sequence resolution while failing closed on inconsistent result metadata.
- Reworked the README into a first-time GitHub guide covering requirements, installation, Quick Start, Tile binding, terminal scopes, authoring, Hexcode locks, Shard exports, trace behavior, upgrades, troubleshooting, and APIs.
- Preserved beta.4's Enter-key and fail-closed Hexcode/Shard fixes. No terminal data, Tile binding, player unlock, trace, or helper-Macro migration is required.

## 0.8.0-beta.4 — 2026-09-06

- Fixed Enter inside the Visual editor submitting Foundry's Dialog and closing the content editor. ProseMirror now keeps its normal paragraph/line-break behavior while the keystroke is stopped before it reaches the Dialog's default Save action.
- Removed the legacy live-GM Hexcode bypass. A normal live terminal now requires a current Netrunner Actor and that user's exact verified unlock record, even when the Foundry user is a GM.
- Centralized the live Hexcode authorization check and made Shard exports validate the freshly loaded terminal item before checking the Memory Chip, preventing either role from exporting unresolved locked content through a stale window or direct action.
- Kept CitiNet GM Preview session-only, and preserved existing unlock records, Shard DV rules, Memory Chip requirements, trace data, bindings, and content without migration.

## 0.8.0-beta.3 — 2026-09-06

- Added **Unbind Selected Tile** controls to both the Manager and Terminal Editor. Multiple selected Tiles can be unbound at once; Tiles bound to another terminal are left untouched.
- Added `game.citinetTerminal.unbindSelectedTiles(terminalId)` to the public API.
- Fixed Visual → HTML Source → Visual switching by rebuilding Foundry's complete editor target shell before remounting, preventing the stale ProseMirror menu from throwing `replaceWith` errors.
- Added the same Visual / HTML Source editor to Local File bodies, alongside Email and CitiNet Page bodies.
- Preserved synchronous content saves and the source-only fallback when Foundry's visual editor cannot start.

## 0.8.0-beta.2 — 2026-09-06

- Fixed Email, Local File, and CitiNet Page edits being discarded when their Dialog closed before the asynchronous rich-editor setup callback resumed.
- Made the content Save callback fully synchronous and independent of visual-editor startup, so HTML Source and File editors always save even when ProseMirror is unavailable.
- Resolved Foundry v12's lexical `ProseMirrorEditor` global and retained namespaced fallbacks for compatible Foundry builds.
- Kept HTML Source visibly active and usable when visual editing cannot start, including direct focus from its mode button.
- Removed the obsolete `{ async: true }` option from Roll evaluation to eliminate the Foundry v12 compatibility warning while preserving shared persistent RollTable results.

## 0.8.0-beta.1 — 2026-09-06

- Changed RollTable-backed Local Files from per-window rerolls to one GM-authoritative shared reveal. The first authorized live open rolls once, persists the selected results in the world database, and shows the same reveal to every player across windows, Scenes, and restarts.
- Added File Editor controls to stage a new shared roll or clear the reveal so the next live open rolls again. Changing the RollTable snapshot, formula, results, or draw count automatically invalidates an incompatible saved reveal.
- Kept GM Preview non-destructive: an unrevealed randomized file gets a temporary preview draw without locking the live result.
- Added Foundry VTT 12 ProseMirror visual editors to Email and CitiNet Page bodies, with a one-click HTML Source mode and a safe source-only fallback if the visual editor is unavailable.
- Preserved CitiNet's external-navigation wall for content authored through either visual or source mode.
- Added explicit **Scene-local** and **Portable (World)** terminal storage scopes plus a dedicated **New Portable / Laptop** profile action.
- Portable terminal Tile flags work from any Scene and remain valid when a bound Tile is copied with its flags. Confirmed Scene ↔ Portable conversion migrates current bindings and removes off-scene bindings when returning to Scene-local scope.
- Updated terminal binding flags to version 2 with an explicit scope; legacy bindings infer scope from their terminal profile.
- Updated optional Hexcode Breach Lite compatibility to v1.1.0, including combined Scene/Portable puzzle selection, explicit `{ scope: "world" }` launches, and validation of `puzzleScope` plus Scene ID in the completion handshake.
- Preserved full-success-only unlocks, universal trace/reset behavior, Memory Chip and Shard rules, Autofixer purchases, Simple Calendar time, and the live-validated preliminary-close hook guard.
- Carried forward the public Lucide Square Terminal icon and bundled ISC attribution in `THIRD_PARTY_NOTICES.md`.

## 0.7.6-beta.2 — 2026-08-29

- Fixed a live Foundry hook-order collision that caused a verified full Hexcode success to remain encrypted.
- Foundry's automatic `closeHBLPlayerApp` event is now ignored without deleting CitiNet's pending breach handshake.
- CitiNet waits for Hexcode Breach Lite v1.0.5's second, explicit outcome-bearing hook before validating the puzzle, Actor, and solved-sequence totals.
- Preserved the full-success-only unlock rule: `partial`, `failure`, and `aborted` outcomes still remain encrypted.
- No terminal-data, Tile-binding, Hexcode-puzzle, or helper-Macro migration is required.

## 0.7.6-beta.1 — 2026-08-29

- Updated the optional Hexcode Breach Lite requirement and runtime integration to the live-validated v1.0.5 outcome contract.
- Replaced inspection of Hexcode's internal player-app state with the explicit `closeHBLPlayerApp` result metadata.
- CitiNet now unlocks an email or file only for an exact `success` result where every configured sequence was solved.
- `partial`, `failure`, and `aborted` results leave CitiNet content encrypted; partial runs display a concise reminder that full success is required.
- Validates the returned puzzle and Actor identifiers against the pending CitiNet lock before granting access.
- Ignores native Hexcode GM Preview outcomes. CitiNet's own GM Preview still grants only a session-local preview unlock after full success.
- Preserved the v0.7.5-beta.2 FilePicker and CPR Vehicle speed-field fixes; no terminal-data, Tile-binding, or helper-Macro migration is required.

## 0.7.5-beta.3 — 2026-08-29

- Verified and preserved the v0.7.5-beta.2 Foundry VTT 12 FilePicker repair for primary images, gallery images, and generic image-picker fields.
- Verified the Autofixer vehicle display against Cyberpunk RED Vehicle Items and retained `system.speedCombat` and `system.speedNarrative` as the first-choice Combat Move and Narrative Speed fields.
- Updated the optional Hexcode Breach Lite integration, manifest recommendation, runtime guidance, and documentation from v1.0.0 to the current stable v1.0.4.
- Confirmed that CitiNet's `listScenePuzzles`, `isNetrunner`, `openPuzzle(id, { actor })`, and successful-close integration remain compatible with Hexcode Breach Lite v1.0.4; no bridge rewrite or database migration is required.

## 0.7.5-beta.2 — 2026-08-25

- Fixed the Terminal Editor image pickers (primary image, gallery images, and the generic `data-picker-target` pickers) not opening on Foundry VTT 12: the pickers now open with `render(true)`.
- Added the Cyberpunk RED vehicle fields `system.speedCombat` and `system.speedNarrative` as first-choice fallbacks for the Autofixer vehicle Combat Move and Narrative Speed displays, so real CPR Vehicle Items populate those rows instead of showing blank.
- No database migration is required; existing terminal data is unchanged.

## 0.7.5-beta.1 — 2026-08-14

- Replaced the mechanical Autofixer receipt text `Vehicle Item delivered` with an in-world delivery message from El Capitán.
- Updated the player notification to confirm that El Capitán will arrange delivery of the purchased vehicle.
- Kept immediate payment, wealth-ledger recording, Vehicle Item creation, and automatic refund behavior unchanged.

## 0.7.4-beta.1 — 2026-08-14

- Restored trace accumulation and full-trace lockout for every role so switching to a non-Netrunner cannot bypass a traced terminal.
- Kept trace awareness Netrunner-only: Netrunners see the meter and warnings, while other Roles are traced silently and receive a generic connection termination.
- Preserved the v0.7.3 GM-owned trace revision reset, including reliable resets for active and offline players.
- Updated Manager and Terminal Editor wording to distinguish universal trace enforcement from Netrunner-only awareness.

## 0.7.3-beta.1 — 2026-08-14

- Replaced unreliable cross-user flag deletion in **Reset Trace Records** with a GM-owned per-terminal trace revision.
- Made one reset invalidate trace records for every active or offline player without attempting to update Player User documents.
- Added the terminal revision to newly stored trace states so repeated resets remain deterministic.
- Treats legacy trace states without a matching revision as expired, immediately releasing stale v0.7.2 lockouts after upgrading.
- Preserved Netrunner-only trace accumulation and lockout behavior from v0.7.2.

## 0.7.2-beta.1 — 2026-08-13

- Corrected trace scope so only an active Actor with the Netrunner Role or Interface Role Ability accumulates trace or can be locked out by a completed trace.
- Allowed every other Role to use Home, Inbox, Files, CitiNet, Autofixer, and ordinary Shard exports even when that user's older terminal trace record is full.
- Kept Hexcode-locked emails and files Netrunner-only and added an explicit local role check before CitiNet launches Hexcode Breach Lite.
- Prevented direct Shard-export actions from bypassing an unresolved Hexcode lock.
- Clarified Shard output so the Netrunner bypass badge appears only when the GM actually configured a DV check; all Roles still require a usable Memory Chip.
- Updated GM trace labels and documentation to state that the trace profile is Netrunner-only.

## 0.7.1-beta.1 — 2026-08-10

- Fixed player activations reporting `CitiNet Terminal could not identify a bound Tile` even though the GM successfully bound and opened the same Tile.
- Updated the generated Monk's Active Tiles helper to forward `args`, `tile`, `token`, and `actor` without throwing when any helper variable is unavailable.
- Added bounded recursive Tile resolution across nested Monk's payload, action, data, context, and value shapes.
- Preserved direct terminal IDs and older one-argument launcher payloads; no Tile rebinding or terminal-data migration is required.
- Replaced the missing core `icons/svg/circuit.svg` macro artwork with a module-owned terminal icon to remove its unrelated 404 error.

## 0.7.0-beta.1 — 2026-08-09

- Rebuilt Email, Local File, and CitiNet Page editors around a viewport-aware window with a dedicated internal scroll region and a fixed Save/Cancel bar.
- Fixed the editor's lower Shard options becoming unreachable unless the Foundry window was manually moved and enlarged.
- Changed CitiNet GM Preview to display assigned Hexcode locks instead of silently bypassing them.
- Added session-only GM Preview unlocks after a selected Netrunner completes the assigned Hexcode puzzle; closing the preview relocks the content and does not alter persistent user unlocks.
- Removed the Terminal Header Banner field, saved data, and player rendering.

## 0.6.1-beta.1 — 2026-08-09

- Fixed Email and Local File editor overflow caused by the Export to Shard help text.
- Reflowed Shard settings and help copy within the editor at narrow and standard window sizes.
- Rebuilt the player-facing Shard export panel so its requirement text and button no longer compress each other.
- Made configured terminal header artwork clearly visible behind the terminal name and clarified that wide banner images work best.

## 0.6.0-beta.1 — 2026-08-08

- Replaced the real-world browser clock with Simple Calendar's active in-world date and time.
- Used Simple Calendar's configured display formats so custom calendars remain authoritative.
- Refreshed every open player terminal when Simple Calendar advances or rewinds.
- Moved CitiNet's internal created, updated, read, unlock, binding, and trace timestamps to the Simple Calendar timestamp source.
- Added `foundryvtt-simple-calendar` as a recommended module for Foundry VTT 12.
- Added a `CALENDAR OFFLINE` state instead of exposing or falling back to real-world time when Simple Calendar is unavailable.

## 0.5.0-beta.1 — 2026-08-08

- Required every Shard export to verify that the selected Actor has a usable `Memory Chip`, including Netrunners.
- Recognized carried or equipped Memory Chip Gear Items and installed Memory Chip Cyberware Items using Cyberpunk RED v0.92.x Actor fields.
- Blocked export for merely owned Gear or uninstalled Cyberware and added a private warning telling the player how to ready the chip before retrying.
- Clarified that Netrunner Interface bypass applies only to the configured transfer DV, not the Memory Chip requirement.
- Added the verified chip state (carried, equipped, or installed) to successful CitiNet-styled Shard chat cards.

## 0.4.0-beta.1 — 2026-08-08

- Removed Page Sublinks and Related Links from all content editors and player-facing views to keep CitiNet pages focused and fast to use during play.
- Added automatic database migration that discards legacy Sublink and Related Link records while preserving page, email, file, gallery, lock, trace, RollTable, and Shard settings.
- Disabled external web navigation in enriched terminal content. Web addresses remain inert simulated-network text; Foundry document references and inline rolls continue to work inside Foundry.
- Added a defensive terminal click guard so raw HTML cannot launch an external browser tab even if an unsafe anchor survives enrichment.

## 0.3.0-beta.1 — 2026-08-08

- Restricted player-facing trace awareness to Actors with the Netrunner Role or Interface Role Ability; other Actors receive no trace meter or warning details.
- Added ordered CitiNet Page Sublinks between the primary image and body.
- Preserved wide banner presentation while preventing smaller icon art from being stretched to full content width.
- Moved email, file, CitiNet page, and RollTable-result galleries below their body content.
- Added explicit per-player email READ/UNREAD indicators and a Netrunner-only Mark Unread action.
- Added optional Export to Shard (Memory Chip) actions with no check or a GM-configured Basic Tech / Electronics/Security Tech DV.
- Added automatic Netrunner DV bypass and public CitiNet-styled Shard export chat cards.
- Added automatic database migration for existing beta terminal, email, file, page, link, lock, gallery, and RollTable data.

## 0.2.0-beta.1 — 2026-08-08

- Replaced leaked light Foundry surfaces with a uniform dark manager, editor, player, dialog, and purchase interface.
- Added explanatory text, image pickers, and live thumbnails for galleries.
- Replaced raw Related Link syntax with add/remove rows and selectable module destinations, including Home and section links.
- Added optional drag-and-drop RollTables for randomized Local File text and gallery imagery, stable for one terminal session.
- Added per-terminal Cached / Offline and fictional Online CitiNet modes; cached CitiNet browsing adds no trace.
- Added CitiNet directory thumbnails sourced from each page's Primary Image, with the globe retained as the fallback.
- Reduced Autofixer catalog card dimensions without changing the full vehicle detail view.

## 0.1.0-beta.1 — 2026-08-07

- First Foundry VTT 12 beta.
- Added world-persistent terminal profiles and global CitiNet pages.
- Added Home, Inbox, Local Files, CitiNet, and Autofixer views.
- Added browser-style Back, Forward, and Home navigation.
- Added GM email/file/netpage authoring with HTML, images, galleries, related internal links, publishing, and ordering.
- Added selected-Tile binding and `game.citinet(args)` helper support.
- Added persistent per-player trace progress, configurable thresholds, private GM alerts, full-trace locking, and GM resets.
- Added optional per-email/per-file Hexcode Breach Lite v1.0.0 locks with per-user unlocks.
- Added drag-and-drop Vehicle Item catalogs, Cyberpunk RED wealth-ledger purchases, Item delivery, duplicate-click protection, and automatic refund attempts.
