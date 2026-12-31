# Changelog

## 1.3.3.2

- Further performance improvements.

## 1.3.3.1 — Improving performance

- Improving performance.
- Reduced telemetry allocations and unnecessary diagnostic work.
- Cached telemetry member lookups and HUD settings reads.
- Avoided redundant overlay positioning and disabled penalty monitoring when neither overlay nor OBS is enabled.

## 1.3.3 — Overlay refinements and experimental engine detection

- Preserve symbol proportions when independently scaling overlay width and height, including Meatball circles, Motorsport LEDs, arrows and pit-request icons. Applies to player overlay and OBS.
- Minimal always displays text in the flag color, including Meatball and Pit Request.
- Improved SG/DT styling for Minimal, Motorsport and Informative.
- Added optional Multi flag display for the player overlay and a Multiple flags preview button. Disabled by default; OBS remains single-flag.
- Added optional experimental engine-failure detection to Meatball, disabled by default. A previously running, moving car losing engine operation outside the pits with ignition on, fuel remaining and reported damage triggers a suspected-failure warning immediately. Existing damage qualifies, so a stall may produce a false warning. Live LMU telemetry validation is still required.

## 1.3.2 — Overlay improvements and fixes

- Added Peripheral Warning: transparent background, central text and inward-moving arrows when personal blinking is enabled.
- Added three independent in-game slots: track flags, Pit Request, and SG/DT. Active blocks are centred as a group, with multi-flag preview controls.
- OBS continues to display one flag. Priority: Yellow/Double Yellow, Blue, Meatball, Green, Slow Car, Finish, Last Lap, Pit Request, SG/DT.
- Extra blinking excludes Double Yellow, Pit Request and SG/DT. Double Yellow retains its built-in animation.
- Motorsport keeps grey LEDs visible during the off phase and uses a grouped LED chequered finish pattern.
- Updated the pit-request wrench in every style except Peripheral Warning.
- Added finer position controls, a clearer drag-and-drop preview hint and a collapsed Flag Colors section.
- Fixed OBS incident distances appearing outside Informative.
- Excluded rear-wing detection for Corvette and Porsche Hypercar/963 to prevent false Meatball warnings. Other damage triggers remain active.

## 1.3.1 — Small tweaks and QOL

- Added persistent OBS Preview with a flag selector and an Open in browser button.
- Added optional blinking for the in-game overlay, with a Slow–Fast speed slider. Minimal and Motorsport keep their backgrounds visible while the flag elements blink.
- Added per-flag color selection with a full color spectrum and Reset to default. Personal colors and extra blinking apply only to the in-game overlay. OBS retains its standard flag colors and animations.
- Changed the default Blue to a brighter #009DFF. Existing custom colors are preserved, while the previous default migrates to the new blue.
- Informative always displays text, including pit-request and Meatball labels. Its distance line hides at zero or when distance is unavailable and stays hidden for an incident whose zero-distance point has been reached.
- Improved style-list proportions and the Informative thumbnail.



## 1.3

- Added an on-screen flag overlay with drag positioning, resolution-aware sizing, aspect locking, independent width/height controls and adjustable text size.
- Choose Classic, Minimal, Motorsport, Compact or Informative, with visual previews in the style selector.
- Added a transparent OBS browser source with independent style, size, aspect and text settings. Use http://127.0.0.1:18765/ on the same PC as SimHub.
- Added lime pit-request indicators with a wrench symbol and red SG/DT penalty indicators in the overlay and OBS. Penalty types use LMU's local LiveStandings WebSocket.
- Added fullscreen detection, prominent configuration warnings and a red menu-icon notification. In-game overlay activation is unavailable in detected fullscreen.
- Added a button to turn off LMU's in-game flag labels. It closes the game, backs up Settings.JSON, changes only Driver Overlay Flags, and relaunches LMU through Steam.
- Improved race-start Green handling for single-class and multiclass races and temporary missing position data.
- Updated the plugin icon spacing and the description to Enhance your awareness on track.

Validation includes automated engine tests, penalty-payload parsing, isolated JSON edits, overlay rendering and OBS browser-source tests. SG/DT activation during a live penalty and the complete LMU close/relaunch workflow still need gameplay verification.



## 1.2

- Added Meatball with one Enabled/Disabled switch: punctures, detached wheels, fully damaged suspension and a missing rear wing.
- Apply the same damage mapping across all vehicle classes; no class-specific rear-wing restriction.
- Hide active Meatball during planned pit repairs and reassess remaining faults on departure, including interrupted repairs.
- Exclude body dents, partial suspension damage, steering offset and engine failure from Meatball activation.
- Added the Meatball pattern to the bundled iFlag profile.
- Enhanced Blue defaults to a 1.0-second time gap, adjustable from 0.1 to 5.0 seconds.
- Enhanced Blue Awareness and Last Lap are no longer marked experimental/testing. Slow Car remains in testing.
- Version shown to users and the updater: 1.2.

## 1.1.0.5 — HOTFIX

- Enhanced Blue now requires a shrinking physical gap over an observation interval of at least 200 ms before activation within 0.8 seconds behind.
- Prevents passing a stationary faster-class car from triggering Enhanced Blue merely because it is nearby.
- Once activated, the warning remains active within 0.8 seconds even if the car temporarily stops closing; existing release delays remain unchanged.
- Native Blue and other flag logic are unchanged.

## 1.1.0.4 — HOTFIX

- Added recognition of the SimHub class names HY and Hyper for Enhanced Blue Awareness, alongside Hypercar, LMH and LMDH.
- Faster-class traffic using these names can now trigger the warning behind LMP2 on the same lap or fewer completed laps.
- Activation and release thresholds are unchanged.

## 1.1.0.3 — HOTFIX

- Re-enable Enhanced Blue Awareness once when this hotfix is first loaded; later manual choices remain saved across restarts.
- Fixed Enhanced Blue Awareness remaining active after a faster-class car fell behind or crashed.
- A tracked car now releases its warning after staying more than 0.8 seconds behind for 2 seconds, followed by the existing approximately 1-second release hold.
- Recheck the 500 m scan range and valid telemetry for tracked cars; remove cars that pass, disappear or enter the pits.
- Reactivate when eligible traffic returns within 0.8 seconds; another nearby car can still keep the warning active.
- Native Blue and the other flag algorithms are unchanged.

## 1.1.0.2

- Reworked timed-race Last Lap prediction around the overall leader, recent representative lap times and finish-order uncertainty.
- Separated Checkered activation from Last Lap predictions to prevent a forecast from authorizing an early finish flag.
- Preserved finish history across temporary telemetry interruptions and added finish diagnostics.
- Added EXPORT IFLAG PROFILE with a save dialog for the bundled SimHub LED profile.
- Added a Discord button to the plugin footer.
- Slow Car, Last Lap and Enhanced Blue Awareness remain in testing.

## 1.1.0.1

- Fixed Last Lap prediction when the race timer will expire during the lap about to begin.
- Last Lap now appears before the relevant start/finish crossing and remains visible for the configured duration afterward.

## 1.1

- Added the installable iFlag 8×8 RGB Matrix profile with animated flag previews.
- Added automatic iFlag profile updates with backups and stable profile assignments.
- Added actions to restore the previous profile or return to native SimHub flag conditions.
- Added Enhanced Blue Awareness for faster-class traffic approaching from behind during races.
- Improved Last Lap and Checkered detection for timed races.
- Reorganized the settings menu into Flag Settings and iFlag Profile views.
- Added editable Flag Display distances and durations with clearer tooltips.
- Updated the plugin menu icon and refreshed the default settings.
- Marked Slow Car, Last Lap and Enhanced Blue Awareness as testing or experimental features.
- Added a one-time startup notification when a plugin update is available.

## 1.0.5

- Added `LMUFlags.LastLap` for timed races.
- Added `LMUFlags.Checkered` with persistent activation near the finish line.
- Added stable overall-leader finish tracking for cars behind the race leader.
- Prevented Last Lap from activating one lap too early when the timer is still positive at the next S/F crossing.
- Prevented transient telemetry dropouts from retriggering Last Lap or clearing Checkered.
- Added configurable Last Lap enablement and detailed diagnostics.

## 1.0.4

- Added immediate contextual help tooltips for Yellow and White sample intervals.
- Added help tooltips for required sample counts and estimated reaction times.
- Added help tooltips for track scan, Yellow display and White display distances.

## 1.0.3

- Replaced the manual Download action with `Update & Restart` when the update manifest includes SHA-256.
- Added asynchronous download and checksum/assembly-version verification before installation.
- Added an embedded elevated updater that closes SimHub, replaces the plugin with rollback protection, and restarts SimHub.
- Retained manual download as a safe fallback for manifests without a valid checksum.

## 1.0.2

- Expert-setting help tooltips now appear immediately on hover.
- Expanded the hover target to the complete `?` badge and added a help cursor.

## 1.0.1

- Added editable Double Yellow cluster distance.
- Added editable expert thresholds for Yellow and Slow Car detection.
- Added an `Unlock expert settings` safety checkbox; expert values remain locked by default.
- Added contextual `?` tooltips explaining every expert setting.
- Improved the alignment and label of the collapsible Advanced settings section.

## 1.0.0

- Initial public release of Better Flags for LMU.
