# Better Flags for LMU

Better Flags is a lightweight SimHub plugin that provides reliable, LED-ready flag states for **Le Mans Ultimate**. It is designed for dashboards, flag displays, RGB matrices and other SimHub profiles that need clear `0/1` outputs instead of broad or inconsistent in-game warnings.

**[Download BetterFlags.dll](https://raw.githubusercontent.com/Sidyk/BetterFlags/main/BetterFlags.dll?v=1.3.3.2)**

Current version: **1.3.3.2 — Further performance improvements** — [changelog](CHANGELOG.md)

## What it does

LMU's native Yellow Flag may warn for an entire sector or the whole track. Better Flags follows cars physically ahead of the player, confirms their movement over multiple samples and displays a local warning only when the incident is inside the configured range.

The plugin provides:

- **Yellow Flag** for a confirmed stopped or very slow car ahead
- **Double Yellow** when multiple confirmed incidents form a nearby cluster
- **Slow Car / White Flag (testing)** for a significantly slower moving car ahead
- **Blue Flag** from LMU's native signal, optionally extended by **Enhanced Blue Awareness** for faster-class traffic approaching from behind
- **Green Flag** at the race start and optionally after passing a local Yellow incident
- **Last Lap** detection for timed races
- **Checkered Flag** near the finish of the player's final lap
- **Meatball** for punctures, detached wheels, fully damaged suspension or a missing rear wing

All detection profiles, confirmation times, display distances and expert speed thresholds can be configured from the plugin's settings page.

## How flag detection works

Better Flags scans up to 30 cars in their physical order ahead on track. Pit and pit-lane cars are ignored. A single unusual telemetry sample is not enough to activate a flag: the plugin measures each car over time and requires repeated confirmation before creating an incident.

Default behavior:

- cars are scanned up to **1000 m** ahead
- Yellow is displayed within **400 m**
- White is displayed within **400 m**
- two Yellow incidents within **50 m** produce Double Yellow
- Yellow confirmation takes approximately **1 second**
- White confirmation takes approximately **4 seconds**
- Green after passing Yellow remains active for **3 seconds**

The runtime priority is:

**Yellow > White > Blue > Green > Clear**

Only the highest-priority color flag is exposed at a time. `LastLap`, `Checkered` and `Meatball` are independent outputs and do not participate in this priority chain.

## Last Lap and Checkered

For timed Race sessions, Better Flags compares the overall leader's predicted finish with the player's upcoming start/finish crossings. It uses recent representative lap times and timing-based track progress, with an uncertainty range. Predictions are revised as the leader and pace change. Last Lap is an estimate: ambiguous or missing data can delay or suppress the warning.

Last Lap behavior:

- it can activate within **300 m** of the start/finish line
- a consistent prediction remains active until the player crosses the line to begin the predicted final lap
- it stays active for another **4 seconds** after that crossing
- notifications are tracked per lap; a revised prediction may identify a different final lap
- brief telemetry gaps preserve the race history, while unavailable data hide the output

`LMUFlags.Checkered` is independent of the Last Lap prediction. For a player behind the overall leader, a confirmed leader finish enables Checkered within the configured distance (default **300 m**). If the player leads, the race timer must have actually expired. The player's own finished status also activates Checkered, even when confirmation arrives at the line. It remains active after finishing and clears on returning to the garage or a session reset. Finish decisions are recorded in the SimHub log for troubleshooting.

## Enhanced Blue Awareness

Enhanced Blue Awareness is a stable feature in 1.2. It supplements LMU's native Blue Flag during live races when faster-class traffic on the same or fewer completed laps approaches from behind.

- Default time gap: **1.0 second**, adjustable from **0.1 to 5.0 seconds** in settings.
- Physical scan range: **500 metres**.
- Activation requires a shrinking physical gap observed for at least **200 ms**.
- Once active, the warning can remain visible within the configured gap even if the approaching car temporarily stops closing.
- Cars beyond the configured gap for 2 seconds are released, followed by the approximately 1-second hold.
- Cars that pass, disappear, enter the pits or leave the scan range stop being tracked.

LMU's native Blue Flag continues to work normally.

## Meatball

A single **Enabled/Disabled** option controls the damage advisory. It activates for:

- a punctured tyre;
- a detached wheel;
- fully damaged suspension at any wheel (**100% damage**);
- a missing rear wing (excluded for Corvette and Porsche Hypercar/963).

The same detection rules and part mapping apply across all vehicle classes. Rear-wing loss mapping was verified on the tested Oreca; not every vehicle model has been tested.

Partial suspension damage, body dents, steering offset and engine failure do not trigger Meatball in 1.2. A stopped healthy engine can expose the same basic telemetry values as a destroyed engine.

An active Meatball is hidden while the car is stopped at its pit service position with a selected **Repair Body** or **Repair All** plan. Damage is checked again on departure: if repairs were interrupted and a qualifying fault remains, the warning returns. Returning to the garage clears the warning.

**Slow Car / White Flag remains a testing feature.** Enhanced Blue Awareness and Last Lap are no longer marked experimental/testing.

## SimHub properties

Enhanced Blue recognizes `HY`, `Hyper`, `Hypercar`, `LMH` and `LMDH` as the fastest class, followed by LMP2 (including `ELMS_LMP2`), LMP3 and GT3/GTE. Class-name matching is case-insensitive.

| Property | Values | Meaning |
|---|---:|---|
| `LMUFlags.Yellow` | `0`, `1`, `2` | Clear, single Yellow, or Double Yellow |
| `LMUFlags.White` | `0`, `1` | Slow Car warning (testing) |
| `LMUFlags.Blue` | `0`, `1` | Native LMU Blue Flag or optional Enhanced Blue Awareness |
| `LMUFlags.Green` | `0`, `1` | Race-start Green or Green after passing Yellow |
| `LMUFlags.LastLap` | `0`, `1` | Final lap warning in a timed race |
| `LMUFlags.Checkered` | `0`, `1` | Checkered Flag at the end of the race |
| `LMUFlags.Meatball` | `0`, `1` | Serious damage advisory, suppressed during planned pit service |
| `LMUFlags.State` | text | `CLEAR`, `GREEN`, `BLUE`, `WHITE`, `YELLOW` or `DOUBLE YELLOW` |
| `LMUFlags.IncidentDistance` | metres | Distance to the currently displayed local incident |
| `LMUFlags.IncidentDriver` | text | Driver associated with the current local incident |

Additional troubleshooting values are available through the `LMUFlags.Debug.*` properties.

## Safe session handling

Flag outputs are enabled only while the player's car is directly controlled by the player. Lobby, observer, replay, AI control and unavailable control data clear the outputs.

Flags are also held clear during formation and before the session has genuinely started. In Private Qualifying, detected through LMU's local read-only REST API, opponent-based color flags are disabled and opponent scanning is skipped.

## Settings

The plugin includes three detection profiles:

- **Fast** — quicker confirmation
- **Balanced** — default behavior
- **Conservative** — slower, more cautious confirmation

Advanced settings expose Yellow and White sample intervals, required confirmations and track scanning distance. The Flag Display section controls when confirmed warnings appear and how long they remain visible. Expert settings unlock Double Yellow cluster distance and speed thresholds. Contextual `?` tooltips explain the effect of each option.

Green at race start can be disabled or shown for the first sector, half lap or complete first lap. Green after Yellow and Enhanced Blue Awareness can be enabled or disabled separately.

## iFlag LED Profile

The plugin includes an installable **iFlag 8×8 RGB Matrix** profile with animated Green, Yellow, Double Yellow, Blue, Slow Car, Meatball, Last Lap and Checkered displays. In LMU it uses Better Flags outputs; other games keep using their native SimHub flags.

The profile installer:

- installs and selects the profile without creating duplicates
- backs up the profile before replacement
- updates the installed profile automatically when its embedded definition changes
- preserves the user's Gear, native Flags and Spotter Overlay enable/disable choices
- can restore the previous backup or switch the profile to native SimHub flags only
- provides **EXPORT IFLAG PROFILE** to save the bundled profile as a `.ledsprofile` file at a chosen location, even before installation

## On-screen overlay and OBS

Both the in-game overlay and the OBS browser source are off by default. You can enable each one independently in the **Overlay** tab.

Select **Enable flag overlay** and choose a style from the preview list. Enable **Preview / unlock position**, drag the flag below your virtual mirror, then untick Preview to lock it. Position and appearance are saved automatically. Scale the block uniformly or unlock its aspect ratio to adjust X and Y independently. Text size is adjustable. **Informative** always shows text and hides its distance line at zero or when unavailable. The **Flag colors** section offers a spectrum picker and **Reset to default**. Optional **Blink flags** shows a speed slider. Double Yellow, Pit Request and SG/DT are excluded from extra blinking. Peripheral Warning has no background and animates its arrows inward. Motorsport retains grey LEDs during the off phase. In Minimal and Motorsport, the background remains visible while flag elements blink. These custom colors and additional blinking affect only the in-game overlay. OBS retains its standard appearance. The default Blue is now brighter (#009DFF).

Available styles are **Classic**, **Minimal**, **Motorsport**, **Compact**, **Informative** and **Peripheral Warning**. Informative shows incident distance when available. Pit requests use a lime wrench, and SG/DT penalties use red indicators. The player overlay has three independent slots: track flags, Pit Request and SG/DT. Active blocks are centred as a group. OBS displays one flag, prioritising Yellow/Double Yellow, Blue, Meatball, Green, Slow Car, Finish, Last Lap, Pit Request, then SG/DT.

Use **Windowed** or **Borderless** for the in-game overlay. Detected fullscreen blocks overlay activation. If LMU's own flag labels are enabled, a warning offers to disable them. This action closes LMU, backs up its settings, modifies only the flag-label value and restarts the game through Steam. The menu icon shows a red dot while either configuration warning applies.

For streaming, enable **OBS browser source** and copy the URL into an OBS Browser source on the same PC. Start with a source size of **800 × 200 px**. OBS has its own style, size, aspect lock and text settings and works independently of the in-game overlay. Use **Preview in OBS** to keep a selected flag visible until switched off, or use the five-second test. Both are marked PREVIEW. **Open in browser** opens the local source directly.

## Installation

1. [Download `BetterFlags.dll`](https://raw.githubusercontent.com/Sidyk/BetterFlags/main/BetterFlags.dll?v=1.3.3.2).
2. Close SimHub.
3. Copy the DLL to `C:\Program Files (x86)\SimHub`.
4. If Windows blocks the file, open its **Properties** and select **Unblock**.
5. Start SimHub and enable **Better Flags for LMU** under **Settings > Plugins**.

No additional libraries are required beyond a normal SimHub installation.

## Updates and network access

The plugin checks this repository's `version.json` once at startup and shows a one-time notification when a newer version is available. **Update & Restart** downloads the DLL, validates its SHA-256 checksum and assembly version, installs it with rollback protection and restarts SimHub.

Better Flags uses these network connections:

- read-only requests to LMU's local REST API for Private Qualifying, damage, repair-plan and steering diagnostics
- requests to this GitHub repository for update information and the DLL when an update is requested

- a read-only connection to LMU's local LiveStandings WebSocket for SG/DT penalties
- a loopback-only browser-source server on port 18765 while OBS support is enabled

Network failures do not interrupt local telemetry processing. Unavailable or stale penalty data clears the penalty indicator.

## Support

[Join Discord](https://discord.com/invite/hf6hjW5jpz)

[Support via PayPal](https://www.paypal.com/paypalme/MrSIdyk)

### New in 1.3.3.2

Further performance improvements.

### New in 1.3.3.1

Improving performance: reduced per-update allocations and diagnostic work, cached telemetry member lookups and HUD settings reads, and avoided redundant overlay positioning.

### New in 1.3.3

Minimal always shows colored text. Symbols preserve their proportions with independent X/Y scaling. Enable **Multi flag display** to show multiple track flags in the player overlay; use **Multiple flags** in Preview to inspect the layout. OBS continues to show one flag.

Meatball includes **Experimental engine failure detection**, off by default. It requires prior driving with the engine running, engine stoppage outside the pits, ignition on, fuel and reported damage. Existing damage can qualify, so a stall may cause a false warning. This feature still needs live LMU validation.
