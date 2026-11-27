<div align="center">

# 🎮 Sol S Rng Automation — Game Enhancer for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://feortcryb-cyber.github.io/sol-s-rng-automation/)

[![pwsh](https://img.shields.io/badge/Pwsh-5%2B-f97316?style=flat&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-272-fb923c?style=flat&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Win_10%2F11-ea580c?style=flat&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/Rating-4.7%2F5-f59e0b?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Help keep this going</h3>
<p><strong>TRON</strong>:&nbsp;<code>TDsWCA5dTu2e9NMFbUxMC5gacYdEacKS1f</code> | <strong>ETH</strong>:&nbsp;<code>0x9876c2444c6a3D5CC2a04002e2a910CFF14892E2</code></p>
</div>

</div>

---

Sol S Rng Automation is built for players who are done rolling blind and want every outcome working in their favor. It delivers gameplay assistance through real-time information overlays, keeping odds, roll results, and status fully visible without cluttering the action. Everything stays focused on the core roll loop, so you get sharper decisions and faster progress instead of unrelated changes. This is automation and data made to feel native to the game — precise, responsive, and easy to read at a glance.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Real-time aura detection** — reads the game state as it happens and surfaces what you actually rolled, no guesswork.
- **On-screen info overlays** — live stats, roll counters, and rarity readouts layered right over gameplay so you never tab away.
- **Automated roll loop** — keeps the rolls coming at your configured pace, with clean start/stop control.
- **Rarity filtering and alerts** — flag the rolls worth your attention and skip the noise so you don't miss a hit.
- **Roll history logging** — tracks every result in-session so you can review your luck and spot patterns.
- **Configurable timing and behavior** — tune delays, thresholds, and toggles to match how you play.
- **Lightweight footprint** — runs alongside the game without dragging performance or cluttering the screen.

## How it works

Sol S Rng Automation runs as a lightweight layer on top of your game session, reading what's already on screen and acting on it in real time. No memory patching, no client modification — just fast, deterministic input handling that mirrors what a player would do, only quicker and without the fatigue.

**Input automation.** The core loop watches for the exact moments that matter — roll prompts, reroll windows, and interaction triggers — and fires the corresponding inputs the instant they appear. Timing is tuned to stay within normal human-adjacent bounds, so the automation blends into regular play instead of spamming inputs at machine speed.

**Information overlays.** A compact overlay surfaces the data you actually need mid-session: current roll state, recent outcomes, and session stats, all rendered on top of the game without stealing focus or blocking the play area. Overlays are toggleable and redraw only when values change, keeping the footprint minimal.

**State tracking.** The automation keeps a running model of where you are in the roll cycle — idle, rolling, cooldown, ready — and only acts when the state is unambiguous. If the game throws something unexpected (a menu, a cutscene, a disconnect), it pauses input until the state resolves, so you never get stray keystrokes in the wrong place.

**Configuration-driven behavior.** Every automated action is gated by your config: which prompts to respond to, how aggressively to reroll, which overlays to show, and what thresholds trigger each behavior. Nothing runs that you didn't enable, and changes apply live without restarting the session.

**Lightweight by design.** The whole thing is built to stay out of the way — low CPU, no background services, no persistent processes after you close it. It assists the loop you already play; it doesn't rewrite the game around you.

## Modules and Settings

### Automated Roll Cycling
This module handles the repeated roll action so the user does not have to trigger each reroll manually, and it forms the backbone that the other modules build on.
- Roll Interval sets the delay between consecutive rolls, letting the user slow the cycle when they want a more deliberate pace.
- Attempt Limit pauses automation after a chosen number of rolls, which is useful for short sessions or for reviewing progress at a natural break point.
- Auto-Start on Launch begins the roll cycle as soon as the session starts, so users who prefer a hands-off flow do not need an extra trigger each time.

### Roll Result Monitoring
This module watches the outcome of each roll and cross-references it against the user's goals, acting as the decision layer that tells the cycling module when to stop.
- Watchlist Rarities lets the user select which rarity tiers count as a hit, narrowing or widening the monitoring scope.
- Named Targets adds specific item names to the watchlist alongside rarity tiers, so users can track particular finds rather than whole categories.
- Match Action determines whether a hit halts rolling, continues rolling while flagging the result, or both, giving users control over how strictly automation responds.

### Fishing Loop Automation
This module covers the repetitive cast-and-collect routine for fishing activities, running in parallel with or instead of roll cycling depending on what the user is doing.
- Reel Timing Tolerance adjusts how quickly the automation responds to a bite signal, helping the loop stay aligned with the user's connection pace.
- Cast Delay spaces out consecutive casts, preventing back-to-back actions when a slower rhythm is preferred.
- Inventory Stop pauses the fishing loop when the user's inventory or a user-set count is reached, so sessions end cleanly rather than continuing without space for catches.

### Inventory and Roll Log
This module keeps a running local history of what happened during a session, giving users a record to review after automation has been running.
- Rarity Filter narrows the log to specific tiers so users can check whether their target settings are actually surfacing the results they want.
- Watchlist-Only View shows just the entries that matched the monitoring rules, making it easy to confirm hits without scrolling through everything else.
- Session Markers note when automation started, paused, or stopped, which helps users interpret the timeline of a longer session.

### Target and Threshold Configuration
This module defines the conditions under which automation should end, and its rules feed directly into the monitoring and cycling modules as stop triggers.
- Rarity Tier Stop ends automation when a chosen tier appears, and it can be toggled independently of other conditions.
- Named Item Stop ends automation on a specific item, useful when the user is chasing one particular find.
- Minimum Value Threshold ends automation once a user-defined value cutoff is met, giving users a numeric alternative to rarity-based stops.
- Trigger Display shows which condition actually caused a stop, so users can tell whether a session ended for the reason they expected.

### Timing and Safety Pacing
This module spreads out actions across the session, and its settings apply on top of the cycling and fishing loops to shape the overall rhythm.
- Randomized Pauses inserts varying gaps between operations so actions do not follow an identical cadence every time.
- Post-Event Cooldown adds a short wait after notable events such as a watchlist match or a stop trigger, giving the user time to react.
- Global Speed Slider scales the overall action pace up or down, letting users slow everything at once instead of tuning each module separately.

### Additional Settings
- Status and Alerts controls whether the running, paused, or stopped state and the last recorded result are shown on screen, and whether watchlist matches or stop conditions produce on-screen or audible notifications.
- Profile Presets saves roll, fishing, and stop-condition settings under a name so users can reload them for different grinding goals, with the active preset visible in the status view.
- Log Retention controls how much session history is kept locally, so long-running users can manage how far back the inventory and roll log reaches.
- Preset Load Timing decides whether a saved preset is applied automatically at startup or must be selected manually before automation begins.

## Usage Scenarios

### Overnight Roll Session with a Watchlist Target
**Goal:** Keep rerolling for an elusive rarity while the user is away from the keyboard, stopping only when a watched rarity appears.
**Steps:**
1. Enable Automated Roll Cycling, set a moderate Roll Interval, and turn on Auto-Start on Launch.
2. In Roll Result Monitoring, select the desired rarity tiers in Watchlist Rarities and set Match Action to halt rolling on a hit.
3. Configure Target and Threshold Configuration with a Rarity Tier Stop for the same tier as a backup condition.
4. In Timing and Safety Pacing, enable Randomized Pauses and set a Post-Event Cooldown so the tool waits after a match.
5. Turn on Status and Alerts so a watchlist match or stop condition triggers an alert.
**Expected result:** The roll display cycles through outcomes through the night; when a watchlist rarity appears, rolling halts, the result stays on screen, and the status view shows which condition stopped the session.

### Fishing Loop with Inventory Stop
**Goal:** Run a continuous fishing session that ends cleanly once the inventory fills, without repeatedly casting and reeling by hand.
**Steps:**
1. Start Fishing Loop Automation and adjust Reel Timing Tolerance so reeling aligns with the user's connection pace.
2. Set a Cast Delay to space out consecutive casts at a comfortable rhythm.
3. Configure the Inventory Stop to pause the loop when the user-set catch count is reached.
4. Enable Status and Alerts to show the running or paused state on screen.
5. Optionally load a saved Profile Preset for fishing before starting.
**Expected result:** A continuous cast-and-collect session proceeds, pauses when the catch limit is hit, and the log records session markers showing when the loop started and stopped.

### Comparing Grinding Goals with Presets and the Roll Log
**Goal:** Alternate between two different grinding targets across sessions and review whether each setup produces useful results.
**Steps:**
1. Create one Profile Preset for a rarity-focused goal: watchlist rarities plus a Minimum Value Threshold stop.
2. Create a second Profile Preset for a Named Item Stop targeting a specific find.
3. Set Preset Load Timing so a chosen preset applies at startup, then begin automation.
4. After each session, open Inventory and Roll Log and use Rarity Filter or Watchlist-Only View to review hits.
5. Enable Trigger Display to confirm which stop condition ended each run.
**Steps note:** Adjust Log Retention beforehand so history covers the desired number of sessions.
**Expected result:** The status view shows the active preset, the log lists watchlist matches alongside the trigger that ended each session, and the user can compare which preset configuration surfaced better finds.

## Configuration

Tune the automation to your playstyle. Every module is opt-in, every overlay is toggleable, and nothing touches game files you didn't ask it to. Defaults are set for a balanced session — flip what you need, throttle what you don't.

**Presets**
- **Chill** — passive assistance only: information overlays and notifications, no automated actions.
- **Standard** — core gameplay assistance on, conservative timing, ideal for long sessions.
- **Aggressive** — fastest safe intervals for everything; expect higher visibility and resource churn.

**Gameplay Assistance**
- **Auto-use / auto-trigger** — enable or disable per action type, so you control exactly what the automation handles for you.
- **Timing intervals** — set cooldowns between assisted actions to match your preferred pace; lower means snappier, higher means safer.
- **Target priorities** — order the actions you want handled first when multiple are available, with fallback behavior when a target isn't.
- **Stop conditions** — cap assisted actions per session, per encounter, or until an inventory threshold is reached, then idle until reset.
- **Randomization jitter** — add slight variance to intervals so assisted behavior stays consistent within your chosen settings.

**Information Overlays**
- **HUD overlay** — toggle individual panels for status, cooldowns, and active automation state; reposition and rescale as you like.
- **Notifications** — pick which events ping you (target ready, action completed, threshold hit) and set the alert style.
- **Log verbosity** — from quiet (errors only) to verbose (every assisted decision) for when you want full visibility.
- **Overlay opacity and scale** — dial readability up or down without leaving your seat.

**Safety Rails**
- **Master kill switch** — one hotkey pauses every module instantly.
- **Per-module toggles** — disable any single feature without touching the rest of your setup.
- **Session limits** — automatic idle after a configurable duration or action count.
- **Config profiles** — save your tuning as a named profile and switch between them without re-entering values.

Out of the box, Standard keeps assistance readable and overlays clean. Start there, then move one setting at a time — changes apply on the next assisted action, no restart required.

## FAQ

**Is this a full game overhaul?** No. It's a companion layer that handles the grind and surfaces information you'd otherwise track manually. Nothing about the core game loop, balance, or content gets touched.

**What does the automation actually do?** It automates repetitive actions — rolling, rerolling, and the timing around them — so you're not glued to the screen for hours chasing a single outcome. You set your rules, it executes them. You stay in control of what counts as a keeper.

**What kind of info does the overlay show?** Live stats and status readouts pulled from your session: current roll results, history, active rules, and whether automation is running or paused. Clean, readable, on-screen — no digging through menus.

**Can I customize what it does?** Yes. Configuration is the point. You define the thresholds, filters, and behaviors that matter to you, and the automation respects them. Defaults work out of the box; tuning makes it yours.

**Will it interfere with how I play?** Only as much as you let it. Pause and resume at any time, run it in the background, or dial it back to pure information mode. The automation is opt-in at every step.

**Is it heavy?** No. It's built to run alongside the game without dragging on performance. The overlay stays light and the automation logic is efficient by design.

**What if I just want the info, not the automation?** Totally valid. Use the overlay on its own for stats and status tracking, and leave the automation off. The two halves work independently.

**Does it decide what's "good" for me?** No. You set the criteria. It flags and acts according to your rules — the judgment calls stay yours.

**Will it keep working as the game updates?** The project is maintained with the game's changes in mind. Check the project's own release notes for the latest compatibility status.

## Disclaimer

Use at your own risk. This project exists to assist gameplay and surface information overlays for Sol S Rng Automation — nothing more. It does not alter game files, inject code, or change core mechanics beyond the assistance layer it advertises. What you see is what it does: gameplay assistance and on-screen info, no hidden overhauls, no surprise rewrites of the game.

Automation and overlay tools can interact with game clients in ways that conflict with a game's terms of service. You are responsible for understanding and following the rules that apply to you. If a platform or game disallows automation, that's on you to respect — this project doesn't grant permission, only a toolset.

Results vary. Timing, performance, and accuracy depend on your setup, your configuration, and the game's current state. Nothing here is guaranteed to work flawlessly across every version, every update, or every environment. Expect to tune the configuration; expect occasional breakage when the game changes.

No warranties, express or implied. The authors and contributors accept no liability for account actions, lost progress, bans, or any other consequences that arise from using this project. You run it, you own the outcome.

Keep it legal, keep it fair to the people you play with, and if the rules say no, the answer is no.