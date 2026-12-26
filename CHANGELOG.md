# Changelog

App releases use [Semantic Versioning](docs/versioning.md). Research checkpoints on `dev` may precede the next release.

## Unreleased

## 1.1.1 — 2026-12-26

- Raise the development and CI Node.js minimums to the December security releases and pin local development to Node 24.24.0.
- Refresh the service-worker cache for the patch release.

## 1.1.0 — 2026-11-29

- Rename uploaded recordings without breaking their existing mixes. Search saved mixes by mix or sound name, mark favourites, and restore favourite marks from all-mix ZIP backups.
- Add custom sleep timers from 1 minute to 12 hours and adjustable fades, including no fade. Preserve these settings when saving and sharing a mix.
- Add stereo placement and a centre reset to selected sound layers, including radio. Preserve binaural routing and carry stereo settings through saved mixes and version 2 links and ZIPs.
- Raise development and CI minimums to the November Node.js security releases. Refresh Nginx and Alpine packages at container build time and report high and critical image findings in CI. Rebuild the default branch image weekly.
- Document the roadmap for reliability, optional sound packs, library recovery and longer-term research.

## 1.0.0 — 2026-10-22

- Publish the first stable OpenAmbience release: local mixing, fifteen recordings, six generated textures, eight binaural presets, radio, saved mixes, sleep timers, media controls and offline use.
- Include individual mix links/ZIPs and all-mix ZIP backups with custom audio and radio metadata, selective restore, drag-and-drop imports and device storage management.
- Establish the 1.x compatibility contract for documented version 1 links/archives and stable sound IDs. Upgrading from 0.9.3 keeps the existing storage and mix formats; this release adds no playback changes or migration.
- Add release notes and a GitHub Release publishing job after successful container validation and image publication. Retain the documented accessibility announcement quirks and device-validation gaps as follow-up work.

## 0.9.3 — 2026-10-22

- Remove redundant pressed/unpressed semantics from Play/Pause and Mute/Unmute, which already announce their changing action names. Keep pressed states for sound-selection buttons with stable names.
- Align existing browser-check expectations with those action names and record an initial Windows Narrator/Firefox check: Space playback, Escape dismissal and popup announcements work. The reported “padding” announcement beneath the logo remains unconfirmed.

## 0.9.2 — 2026-10-22

- Add Space to toggle playback when focus is outside interactive controls and no dialog is open. Preserve native button/checkbox activation, text entry, slider keys and modified shortcuts; holding Space does not repeatedly toggle playback.
- Make Skip to sounds open the library and explicitly move focus there, including from My mixes. Keep the link hidden until focused and inset its focus outline from the viewport edges.
- Record user-confirmed backup/restore, offline cold starts, keyboard navigation/slider adjustment and positive listening feedback over several weeks. Screen-reader and targeted interruption/locked-timer checks remain separate.

## 0.9.1 — 2026-10-22

- Require patched Node.js releases for development tooling: 22.23.4, 24.22.1 or 26.12.1 and newer patches in those supported lines. Set the default local version to 24.22.1 in `.node-version`.
- Make CI select the latest Node 22/24 patches above the October 21 security-release minimums, including the container validation workflow. The shipped application image runs Nginx and does not contain Node.js.

## 0.9.0 — 2026-10-21

- Add Download all mixes: one ZIP for every saved mix with shared recordings stored once, plus selective import into the existing library without replacing mixes or interrupting playback.
- Keep individual mix ZIP/link formats compatible, preserve empty saved entries in collections, enforce merged library limits, and reject concurrent state/library changes before committing a collection import.

## 0.8.1 — 2026-10-21

- Give mix ZIP imports a visible drop area, matching audio imports, with a styled file picker and the dropped filename retained for review.
- Center sound-card add icons with SVG geometry and use a matching check icon for selected sounds.

## 0.8.0 — 2026-10-21

- Add drag-and-drop audio and mix ZIP import using the same review and validation flows as file pickers. Reject folders and mixed audio/ZIP batches without importing them.
- Add device storage management with recording sizes, categories and mix references, original recording downloads, browser usage estimates and an explicit retention-protection request.
- Replace sound deletion with an impact preview and explicit consent to remove referenced layers. Delete the recording and update recipes in one transaction, rejecting stale reference previews and rolling back storage failures.
- Record user-confirmed long-duration mobile listening, successful sleep-timer operation and 200% zoom usability; retain screen-reader and targeted device/audio audits as separate pending checks.

## 0.7.1 — 2026-10-21

- Consolidate mix success feedback in one shared notification component for presets, saved mixes, saves, edits and imports. Presets and saved mixes use the same loading function. Keep consistent compact sizing, expiry, interaction pauses, focus restoration and error-message persistence.

## 0.7.0 — 2026-10-21

- Make save and saved-mix loading confirmations compact, with a success icon, aligned dismissal control, and a five-second fade that waits while hovered or keyboard-focused.
- Give mix saving its own compact dialog, organize Mix options into spaced action rows, and align save/import controls on My mixes. Saved cards show sound summaries and dedicated Load/Share controls, with editing and deletion in a separate details dialog and an explicit delete confirmation. Use consistent dialog sizing, mobile insets, full-size touch targets and responsive action layouts.
- Add versioned mix links with a preview before loading, including sound levels, master volume, sleep timer, binaural presets and radio station metadata. Mixes with local recordings use ZIP downloads.
- Add one-file ZIP download and restore of mix settings and referenced custom recordings, with hash-based reuse, ID remapping, audio validation and explicit incomplete-archive errors.
- Persist mix state alongside recordings in IndexedDB so ZIP restore commits settings and audio together. Migrate existing localStorage recipes without deleting the original data. Saved mixes now retain their selected sleep-timer duration.

## 0.6.0 — 2026-10-11

- Expand Binaural beats to eight selectable presets: 2, 4, 6, 8, 10, 14, 20, and 30 Hz, including the requested 20 Hz Beta option. Add searchable Delta, Theta, Alpha, and Beta labels; migrate older saved frequencies to their matching cards without changing volume.
- Add short, searchable listening descriptions to each binaural preset and show a single Stereo headphones tag beside the category heading. Refresh the offline cache for the release.
- Add Docker and Compose deployment with an unprivileged Nginx image, container smoke checks, and automatic amd64/arm64 image publishing to GitHub Container Registry.
- Publish the site owner's Google Search Console HTML verification file.

## 0.5.1 — 2026-10-05

- Fix the offline footer checking an outdated cache name after a service-worker update. Ask the active worker to verify its complete cached library and report unavailable or incomplete storage explicitly.
- Add Open Graph and Twitter card metadata using the existing PNG logo for shared-link previews.
- Add a canonical URL, descriptive search title and summary, crawlable introductory text, and a sitemap for the public app.
- Document search indexing verification and sitemap submission; refresh the offline shell for the updated page.

## 0.5.0-alpha.2 — 2026-10-05

Promoted to `main` with the expanded sound library, binaural presets, and update reminder.

- Give binaural beats their own category with three mobile-friendly preset cards (2, 6, and 10 Hz), replacing the dropdown. Preserve exact frequencies and levels in older saved mixes.
- Sort sound cards alphabetically within each category, including imported sounds and radio stations.
- Keep cards aligned at the top at their natural height, so the binaural controls do not stretch neighboring cards.
- Replace the deferred update text link with a square bell button and a softly pulsing red dot. Reduced-motion preferences keep the dot still.

## 0.5.0-alpha.1 — 2026-10-05

Development preview on `dev` for listening feedback.

- Added Rain on tent, Evening birds, and Train carriage recordings with source licences, checksums, and preparation details. Longer 60-second bird/train loops reduce the repeat frequency.
- Renamed Birdsong to Morning birds while retaining its original sound ID, audio file, and saved-mix compatibility.
- Added original binaural generation with separate left/right tones, a headphones hint, and a saved beat-difference selector from 2 to 30 Hz.
- Include all 22 sounds and the new tone module offline; retain layer volume, master/mute, timer, and media controls.
- Added real stereo-render, frequency-change, oscillator-cleanup, saved-mix, offline, and Firefox checks. Human listening and physical-device validation of the new sounds remain pending.

## 0.4.0-alpha.7 — 2026-10-05

Promoted to `main` with the quiet update notice and optional deferral.

- Show a quiet, nonmodal card below the header when an update is ready, with Update & reload and Later actions and a clear playback warning.
- Later hides the card for the current visit and leaves a small Update available button to reopen it, without interrupting audio or taking focus on arrival.
- Listen for activation before requesting it; only the tab choosing Update & reload pauses and reloads. Other tabs keep playing and remove stale update notices.
- Added an integration check using real service-worker upgrades on an isolated local origin, covering deferral, persistence, layout, and two-tab playback.

## 0.4.0-alpha.6 — 2026-10-05

Promoted to `main` with the vertical volume popout and refined playback controls.

- Reduced Options and Volume to 44px circles, vertically centered beside the 52px Play button.
- Moved the selection count and countdown into Mix options, removing loose text from the resting player.
- Keep routine playback feedback available to screen readers and other action messages in a dismissible notice above the controls.

## 0.4.0-alpha.5 — 2026-10-05

Development preview on `dev`, refining the player layout.

- Centered Play between circular Mix options (left) and speaker (right) buttons, all with 52px targets.
- The speaker opens the vertical volume popout; the percentage and mute/unmute action now live inside it.
- Keep the speaker icon in sync with mute state and close the popout when keyboard focus leaves its controls.

## 0.4.0-alpha.4 — 2026-10-05

Development preview on `dev` for volume-control feedback.

- Moved master volume into a vertical popout with a large percentage above the track and a persistent percentage button in the player.
- Kept one-tap mute/unmute alongside it; added Escape, outside-click, and focus-leave dismissal with keyboard and touch adjustment.
- Size the slider to available height on short screens and refresh the offline shell for the new controls.

## 0.4.0-alpha.3 — 2026-10-05

- Fixed Firefox media-control activation by giving the control track non-silent decoded samples and routing them through a dedicated zero-gain node before they can reach the mix.
- Added a Firefox/Linux integration check for real MPRIS Pause/Play/Stop commands and exact silence at the control track's output.
- User testing confirmed media controls on iOS/Safari, iOS/Chrome, Android/Chrome, Android/Firefox, Linux/Chrome, and Linux/Firefox, plus lock-screen operation.

## 0.4.0-alpha.2 — 2026-10-05

- Fixed missing system media controls by starting a silent local media element with the Web Audio mixer, establishing persistent browser audio focus even for generated-only mixes.
- Request Safari's playback audio mode so the iPhone silent switch does not mute the mix; start both audio APIs directly from the Play gesture.
- Pause the media element with the mixer and release its source on stop/reset. Hide its synthetic duration from media-session position metadata.
- Added a Linux integration check that verifies persistent audio focus and sends actual MPRIS Pause/Play/Stop commands through a private D-Bus session.
- Updated GitHub Actions to Node 24 compatible action releases, pinned the runner to Ubuntu 24.04, and added checks on both Node 22 and Node 24.

## 0.4.0-alpha.1 — 2026-10-05

- Added optional Media Session play, pause, and stop controls with selected-sound names and app artwork.
- Keep system playback state aligned with the mixer, sleep timer, empty selections, and browser audio interruptions. Stop preserves the mix and cancels the timer.
- Prevent a pause during loading from restarting playback; include the new module in the offline cache.

## 0.3.0-alpha.8 — 2026-09-30

- Removed the media-type picker hint so imports request general file browsing on mobile browsers.
- Clarified that unreadable or unsupported files are skipped and improved audio-decoding feedback; valid files in a mixed batch still import.
- Removed GitHub Pages deployment instructions from the README.

## 0.3.0-alpha.7 — 2026-09-30

- Prepared GitHub Pages publishing from main with a static `.nojekyll` site and a public app link.
- Added a touch-friendly GitHub repository link in the app footer.
- Added an AI usage disclosure to the README and explained the separate storage used by the hosted app.

## 0.3.0-alpha.6 — 2026-09-30

Development preview on `dev`; 0.3.0-alpha.5 was promoted to `main` at `856ac84` and tagged.

- Added a file-import dialog with category selection, a suggestion from the current filter, and batch category assignment.
- Added Uploaded source badges and visible category labels to imported sound cards, including previously saved imports.
- Kept imported recordings alongside built-in sounds within their chosen category, with per-card category editing and the My sounds shortcut.
- Kept invalid/duplicate-file feedback in the import dialog and revealed successfully imported recordings in their selected category.

## 0.3.0-alpha.5 — 2026-09-30

- Changed category filters to checkboxes: matching any selected category includes a sound, with no duplicates for overlapping categories.
- No selections includes all categories; Clear filters resets both selections and search text.
- Persisted multiple selections and migrated the previous single-category preference without changing mixes or recordings.
- Added coverage for combined filters, overlapping matches, migration, and invalid filter storage.

## 0.3.0-alpha.4 — 2026-09-30

Development preview on `dev`; the previous player/options version was promoted to `main` at `99355ed` and tagged `v0.3.0-alpha.3`.

- Replaced the category button grid with a collapsed-by-default Filters disclosure and native single-choice controls.
- Kept the selected category and result count visible while collapsed; search and saved category selection continue to work together.
- Added Clear filters to reset category and search, and retained accessible touch targets and keyboard controls.

## 0.3.0-alpha.3 — 2026-09-30

- Replaced the player’s Mix text button with a three-dot Mix options icon, matching the panel’s secondary actions.
- Kept a 48px touch target, explicit accessible name, descriptive tooltip, and dialog association; renamed the panel to Mix options.
- Documented the UI hierarchy: direct playback controls, contextual mix actions, and visible library navigation.

## 0.3.0-alpha.2 — 2026-09-30

Development preview on `dev`; 0.3.0-alpha.1 was promoted to `main` at `0856981` and tagged.

- Replaced the wide text transport with a 52px play/pause icon button and accessible state labels.
- Moved master volume into the persistent player, with a larger slider thumb and a mute/unmute button that restores the previous audible level during the session.
- Kept mix saving and sleep-timer controls in the Mix panel, with selected-sound and timer information above the player.
- Verified touch target sizes, touch/keyboard volume, actual master gain on mute/unmute, offline recordings, and radio/timer behavior in Chromium.

## 0.3.0-alpha.1 — 2026-09-30

Development preview on `dev`; the preceding 0.2.0-alpha.1 state was promoted to `main` at `32c9afe`.

- Replaced the scrolling category strip with visible category buttons, counts, grouped browsing, and remembered navigation.
- Added Weather, Water, Wildlife, Indoors, Noise & textures, My sounds, Radio, and In your mix filters; local imports can be assigned a category.
- Added locally saved HTTPS radio URLs, shared mixing/volume/timer controls, connection status and retry, and per-station failure isolation.
- Kept radio online-only, with no stream recording/caching and no station requests when simply saving URLs.
- Documented local storage and a proposed offline-compatible sync architecture; no sync backend or uploads were added.

## 0.2.0-alpha.1 — 2026-09-30

Development preview on `dev`.

- Added twelve independently sourced CC0/CC BY recordings with edited loops, complete attribution, and offline caching.
- Reworked the mobile library with category filters, two-column cards, a compact player, and a mixer sheet.
- Added local multi-file audio imports in IndexedDB, duplicate detection, size/duration limits, and removal.
- Added saved-mix update, rename, and duplicate controls; retained existing mixes and procedural sound IDs.
- Added a six-layer limit, decoded-memory budget, and explicit update control.

### Research and project setup

- Established the `dev` branch and documented versioning, release tags, and regular checkpoint pushes.
- Inventoried 67 Ambiphone channels and independently checked the license labels on 60 directly credited sound-source pages; added Markdown, CSV, and JSON research artifacts.
- Proposed a 12-sound starter pack, five alternative sources, and acquisition/attribution steps; flagged noncommercial content, license discrepancies, and unresolved provenance.
- Documented the next feature scope around saved mixes and local custom-sound imports, including offline storage, migration, missing assets, and recipe portability. The research checkpoint preceded this implementation.

## 0.1.0 — 2026-09-30

- Initial static PWA starter with six procedural sound layers, local mixes, and a sleep timer.
- Ambiphone public-surface analysis, architecture, asset provenance, and roadmap.
- Offline app shell, original icons, automated tests, and CI configuration.
