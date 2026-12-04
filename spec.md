# Construction Crush — Specification

## Purpose
Construction Crush is a fast-paced, cartoony material-yard browser game where players fulfill incoming contractor truck orders under time pressure. Players drag and drop standard US customary material bundles (lumber, concrete, rebar/steel) into waiting trucks to match exact order quantities before the contractor loses patience and drains the player's life bar. The player wants to play for as long as possible and collects a higher score as the game goes on, and the scores are recorded so that the high score can be seen at the end of each game.
Fulfilled Order: An order is fulfilled with zero error when every required material's loaded quantity equals its target and there are no wrong-material bundles. Short, overfilled, or wrong-material loads remain in the truck until corrected; an uncorrected order times out and deals the standard timeout damage.
Units/Interchangeability: Each material uses a single fixed unit shown on both the order ticket and the bundle labels—2x4 Lumber in linear feet (ft), Concrete in bags (bags), and Steel Rebar in linear feet (ft). Units are not interchangeable
Goal:The game is primarily for fast-paced entertainment; practicing quick mental addition and spotting standard bundle sizes is a secondary side effect rather than a formal lesson. High scores persist in browser localStorage on the player's device across page reloads (with a fallback to in-memory session storage if localStorage is unavailable) and are displayed on the Title Screen and Game Over Screen.
## Users
Primary users: Construction management and civil engineering students, plus general casual players looking for a quick, arcade-style challenge
Assumed knowledge: Basic familiarity with US customary construction units (linear feet, cubic yards/bags, pounds/sticks) and mental addition. No prior CAD or estimating software experience required. Each material bundle displays its unit and value clearly on the card/bin, and the Title Screen provides a 3-step visual guide plus a Relaxed / Standard / Rush Hour mode toggle. Each mode's patience and arrival timers differ throughout the run.
## Platform and structure
Platform: Single-file client-side web app (index.html containing HTML, CSS, and vanilla JavaScript) deployed on GitHub Pages with no external backend. High scores store locally in localStorage.
Repository vs. published site: index.html is the published site; spec.md, AGENTS.md, prompt-logs/, the historical prompts.md, and README.md remain in the GitHub repository for documentation, prompt logging, and grading.
Responsive layout & input modes: Designed for desktop, tablet, and mobile viewports (down to 360px wide) using mouse drag-and-drop, touch tap-to-place, and keyboard navigation:
Keyboard workflow: Press Tab / Shift+Tab (or arrow keys within a group) to move focus across yard bundle buttons, named truck selectors, and loaded bundle chips. Press Enter or Space on a bundle to select/place it into the active truck, press Enter or Space on a loaded bundle chip inside a truck to remove that bundle, and press Enter or Space on a named truck selector to make it active. Exact loads ship automatically when completed.
Accessibility: The interface must include visible keyboard focus indicators, a mute control in the pause menu, reduced-motion behavior that removes nonessential movement, and text/ARIA status announcements for score, HP, active-truck changes, shipments, and timeouts. Touch controls must provide at least 44 px by 44 px targets.
Pacing: Relaxed, Standard, and Rush Hour are title-screen choices only. The selected mode is displayed as the Game mode during play, persists for the entire run, and resets to no active run when returning to the title.
## Inputs
Bundle types, units & stock: Infinite stock of standard bundles per material (cannot be split; multiple bundles can be combined in one truck):
2x4 Lumber (ft): 10 ft, 8 ft, 4 ft, 2 ft, 1 ft
Concrete (bags): 50 bags, 20 bags, 10 bags, 5 bags, 1 bag
Steel Rebar (ft): 20 ft, 10 ft, 5 ft, 2 ft, 1 ft
Truck queue, active selection & mixed materials: Any number of trucks may wait in line. The first three are visible in the bay; later arrivals queue off-screen and slide into visible spots in arrival order. Every truck has a distinct order ticket and patience bar. Patience begins only when a truck becomes visible; off-screen trucks do not lose patience. The queue heading reports the total line size. Trucks use rotating first names (for example, John, Bill, and Bob) for selection. New trucks arrive on a wave-based spawn timer even when all visible spots are occupied. A visible truck whose patience reaches zero leaves angrily and deals timeout damage. Clicking/tapping a named truck makes it active; after a departure, the oldest remaining truck becomes active. Other visible trucks continue counting down while one is active. A truck can hold mixed materials if the player drops them in, and any bundle whose material is not required by that truck's order counts as a wrong-material error and is excluded from ordered material sums.
The first three trucks arrive immediately when Start or Play Again begins a run. The spawn timer starts after those trucks arrive and resets after each arrival, including arrivals that join the off-screen queue. Completing an order does not reset or extend the spawn countdown. When the entire line becomes empty, halve the current remaining spawn countdown; do not restart it. If the countdown has already expired, the next truck may arrive immediately. Spawn timers pause with the game.
Loading and recovery: Clicking/tapping a loaded bundle removes that bundle; dragging it onto its matching material stack also removes it, whether correct or wrong for the order. An invalid drag slides back to its original position; a valid drag animates it back to stock. When every required material exactly equals its target and no wrong-material bundle remains, the order scores and the named truck leaves automatically. Inexact loads stay in the truck and can be corrected by adding or removing individual bundles; if not corrected, the truck times out. There are no Clear Truck or Ship Truck buttons.
Game state controls:
Start: Begins a new run (0 score, 100 HP, Wave 1), fills the bay with three trucks, and starts timers.
Pause / Resume: Freezes truck arrival timers, visible-truck patience timers, departure and feedback animations, and active visual effects while preserving current loads and HP until resumed. Restart, mute, and Return to Title are available in the pause menu; there are no Restart or Mute controls during active play.
Restart: Resets score (0), life (100 HP), Wave 1, waiting queue, and timers back to initial game start, immediately fills the visible bay with three trucks, and keeps saved high scores in localStorage.
## Calculations
**Order generation (always solvable):** Orders require one material in Waves 1-3, two materials in Waves 4-6, and all three materials from Wave 7 onward. The total bundle budget remains 2 + floor((Wave - 1) / 2), up to 6 bundles per order; each required material gets at least one bundle, and remaining bundles are distributed among the required materials. Each material's target is the sum of its generated bundles, rerolled when the sum exceeds its wave target cap, so every requirement can be built exactly. Target caps increase with waves to keep mental addition readable:
Required materials are independently and uniformly randomly selected from lumber, concrete, and steel rebar. There is no quota or forced rotation: the expected counts are similar over many orders, while short-term streaks remain possible.

| Wave | Lumber (ft) | Concrete (bags) | Rebar (ft) |
|---|---:|---:|---:|
| 1-3 | 30 ft | 150 bags | 40 ft |
| 4-6 | 60 ft | 300 bags | 80 ft |
| 7-9 | 60 ft | 300 bags | 120 ft |
| 10+ | 60 ft | 300 bags | 120 ft |

**Loaded quantity:** For each required material, Loaded = sum of bundle sizes in the truck that match that material. Bundles whose material is not required are wrong-material bundles and are not included in any ordered material's loaded quantity.

**Exact match:** Every required material's Loaded == Target AND zero wrong-material bundles.

**Error %:** Error % = sum of each required material's `|Loaded - Target|` / sum of all required targets x 100. Wrong-material bundles are excluded from ordered sums and prevent an exact shipment, but do not cause immediate damage. An empty truck is 100% error. For a timeout, use each material's current matching loaded sum; an empty timeout is 100%.

**Timeout damage (HP, 0-100 scale):**

| Condition | Damage |
|---|---|
| Truck patience hits 0 (timeout) | 30 HP |

Timeouts deal 30 HP. Inexact and wrong-material loads do not deal damage directly; they remain aboard until corrected or the truck times out. HP is clamped between 0 and 100. The game ends when HP <= 0.

**Score:** Points per exact order = (100 + 5 x floor(seconds of patience left)) x streak multiplier, rounded down to the nearest whole point. The streak multiplier uses the streak from before the successful order: min(1 + 0.1 x streak, 2.0). The streak then goes up 1 per exact order and resets to 0 on timeout. Patience seconds are clamped at zero when calculating points.

**Waves and difficulty:** Wave = floor(orders completed / 3) + 1.

| Setting | Relaxed | Standard | Rush Hour |
|---|---|---|---|
| Starting patience | 30 s | 20 s | 14 s |
| Patience reduction per wave | 10% | 15% | 20% |
| Patience floor | 12 s | 8 s | 5 s |
| Starting truck spawn interval | 18 s | 12 s | 9 s |
| Spawn interval reduction per wave | 5% | 10% | 15% |
| Spawn interval floor | 8 s | 5 s | 3 s |

Patience = max(floor, start x (1 - reduction)^(Wave - 1)). Spawn interval uses the same formula with its own values. Rush Hour starts with shorter patience and arrival intervals than Standard and reduces them faster each wave.

**Accuracy %:** Exact orders / (exact shipments + timeouts) x 100.
Each exact shipment and timeout counts once toward this calculation. Results are rounded to a whole percentage for display. Before any counted event, accuracy displays as 0%.

**High score:** If final score > saved high score, save it to localStorage. The storage key is `constr-crush-high-score`. Persist the value as a decimal integer string. If localStorage is unavailable, contains invalid data, or contains a negative/non-integer/unsafe-integer value, treat the saved high score as 0 and use in-memory session storage; remove or replace invalid stored data when possible. The in-memory fallback lasts only for the current page session. A new record triggers a 3-second confetti burst around the high-score value; reduced-motion mode suppresses the nonessential effect. Numeric game quantities and test fixtures must be finite nonnegative safe integers; targets must be positive. Cumulative quantities must also remain safe integers. Reject blank, fractional, negative, non-finite, or unsafe-integer fixture values without changing game state. Large but safe values must not produce `NaN`, infinity, or wrapped totals.
## Outputs
- **Life bar:** Green at 60-100 HP, yellow at 30-59 HP, red below 30 HP. It animates smoothly when HP changes. The pulse speeds up as HP drops: no pulse at 60 HP or above, 1.0-second pulse at 30-59 HP, and 0.5-second pulse below 30 HP. HP is always clamped to 0-100.
- **Truck patience bar:** Each truck's bar shrinks as time runs out. Color is based on the percentage of that truck's starting patience remaining: green above 60%, yellow above 30% through 60%, and red at or below 30%.
- **Correct order:** As soon as every required material's matching bundles equal its target and there are no wrong-material bundles, the truck bounces happily, a green checkmark appears, and a "+points" pop-up floats up as the truck drives away.
- **Timeout:** The contractor shakes, the screen flashes red, a "-HP" number pops up, and the truck drives off angry. As patience falls, the beige order ticket progressively turns red; at timeout, it bursts into animated pieces before disappearing.
- **HUD:** Score, high score, wave, streak/multiplier, orders completed, life bar, and each truck's order ticket listing every required material, target, and unit.
- **Order overview:** A distinct, prominent box directly above the truck-order section displays score, life, next-truck countdown with a patience-style remaining-time bar, and wave, in that order. The bar's accessible value tracks the countdown.
- **Truck selection and load display:** The three visible truck buttons show centered first names; active selection is indicated by the existing blue treatment and `aria-pressed` state, while inactive buttons remain yellow. The line heading reports the total queued trucks. Additional trucks wait off-screen and slide into visible spots in arrival order. The order ticket shows required target quantities and units, and the bed shows loaded bundles as material-coded chips. Do not show a textual loaded-total summary or wrong-material count in the bed.
- **Game over summary:** Final score, high score, orders filled, accuracy %, and a "worst mistake" line. Worst mistake is the largest quantity Error % among timeouts; an empty truck is 100% error for this statistic.
- **Sound:** Short honk and ding effects are generated in code. No audio files are used. Mute is available only in the pause menu during a run.
- **Animation timing:** Ordinary feedback animations must last no more than 1 second. The final lethal truck animation may last up to 5 seconds, but the game ends and the game-over summary is shown after that animation completes. The UI may use shorter durations for responsiveness and must disable nonessential motion when reduced-motion mode is enabled.
- **Wave-up animation:** On each wave increase, the wave number grows to 4 times its normal size in gold, then shrinks to its normal black appearance over 3 seconds. Reduced-motion mode suppresses the animation.
## Screens
**Title screen:** Cartoony yard background with the title centered, followed by a smaller subtitle centered directly underneath it. The title and subtitle use red text and a heavy block font. The bottom-right of the title menu has a "Show instructions" button that opens the 3-step visual "How to Play" guide and material-loading controls. The menu also includes a Relaxed / Standard / Rush Hour mode toggle, high score, and a Start Shift button. Mode can be changed only on the title screen; it cannot be changed during gameplay or from the pause overlay.
2. **Gameplay screen:** Top: life bar, score, wave, streak. Middle: loading bay with three visible named trucks, each with an order ticket and patience bar; any additional queue waits off-screen and slides into view as slots open. Bottom: material yard with color-coded bundle stacks (Lumber, Concrete, Steel). The only active-play control is Pause; exact orders ship automatically and loaded chips can be removed individually. Do not display an instruction paragraph at the bottom.
3. **Pause overlay:** Dims the game and shows Resume, Restart, Mute sound, Return to title, and Show instructions. The instructions button opens the same guide as the title-menu button. Timers and animations freeze.
4. **Game over screen:** Final stats (see Outputs), high score, and a Play Again button that returns to gameplay, plus a link back to the title screen.
## Out of scope
- Multiplayer or online leaderboards (high scores are local to the player's browser only)
- User accounts or cloud-saved progress
- Splitting or cutting bundles into partial amounts
- Unit conversions between materials (e.g., ft to bags)
- Truck-bed physics or weight limits
- More than three materials, or user-uploaded materials or audio
- Realistic pricing, estimating, or code-compliance accuracy; this is entertainment, not training

## Validation plan

Use the browser build of index.html and a clean browser profile for each run unless a case explicitly seeds saved data. Record the pace, wave, order, load, HP, score, streak, and accuracy before and after each action. A case passes only when the observed result matches the expected result and no unrelated game state changes. Use deterministic/random-seed support or a temporary test fixture for numeric boundary cases; do not rely on waiting for a rare random order. These are validation procedures, not implementation requirements.

Core game rules and calculations

ID

What to test

Steps and expected result

How to know it worked / break attempt

V1

Units and bundle labels

Inspect every lumber, concrete, and rebar bundle and order ticket. Lumber and rebar are labeled in ft; concrete is labeled in bags. Values match the listed standard bundle sizes.

Compare all labels against Inputs. Try to place one material into an order for another: units never convert and that bundle is treated as wrong material.

V2

Order generation and solvability

Generate orders across Waves 1, 2, 3, 4, 6, 7, 9, and 10+, covering each material. Orders use one required material in Waves 1-3, two in Waves 4-6, and three from Wave 7 onward. The total bundle budget remains 2 + floor((Wave - 1) / 2), up to 6, with at least one bundle assigned per required material. Over repeated orders, verify each material has equal selection probability without a forced rotation.

Rebuild every per-material target from that material's available bundle sizes and confirm each is exact and within that wave's cap. Confirm the per-material bundle counts sum to the order's total bundle budget. Repeatedly generate orders at the highest waves to catch cap/reroll failures.

V3

Loaded quantity and mixed materials

Add and remove bundles of matching and nonmatching materials, including multiple bundles of the same size.

Each ordered material's loaded quantity is calculated only from its matching bundles. Wrong materials remain visible as material-coded chips but do not increase ordered quantities. Truck cards show no "Loaded: ..." summary or red wrong-material text in the drop area.

V4

Exact shipment and scoring

Load an exact order with no wrong-material bundles. Repeat with patience seconds chosen to exercise 0, 1, and larger values, and streak values 0, 1, and a value that reaches the 2.0 cap. Also load an exact matching total while a wrong-material bundle remains in the truck.

The exact load with no wrong materials ships automatically: every required material matches its target, the truck departs happy, no HP is lost, and points equal (100 + 5 × floor(patience seconds left)) × the pre-shipment multiplier, rounded down. Streak increases by one and wave changes only after every third completed order. The spawn countdown keeps its existing remaining time after shipment. An exact set of matching totals with any wrong-material bundle remains loaded and does not score or depart until the wrong bundle is removed.

V5

Inexact-load retention and correction

Load a short, overfilled, and wrong-material order. Remove individual chips and add replacements; do not make an exact load until ready.

Inexact orders never ship or deal immediate damage. Matching and wrong-material chips can be corrected individually; exact completion ships automatically. If left uncorrected, only a timeout causes 30 HP damage.

V6

Timeout damage and error record

Let an empty, short, overfilled, and mixed-material visible truck time out. Record its loaded quantities, HP, streak, timeout count, and worst-mistake value.

Each timeout deals exactly 30 HP once, resets streak, records one timeout, and calculates worst mistake from aggregate quantity error. Wrong materials do not add separate damage. An empty truck contributes 100% error.

V7

No manual clear or submit controls

Inspect active play with keyboard and mouse. Verify the bottom of the yard has no Clear Truck or Ship Truck buttons and that no hidden focusable control remains. Correct an inexact load by removing and replacing individual chips.

The only active-play control is Pause. Exact loads still auto-ship; partial and wrong-material loads remain loaded until corrected or timeout. Pause menu exposes Restart, Mute sound, and Return to title.

V8

Patience, timeout, and active truck

Let a non-active truck's timer expire, then test the active truck timing out, including when it is the only truck.

All visible trucks count down. Off-screen trucks retain full patience until visible. A timeout removes that truck, deals 30 HP once, calculates quantity error across all required materials, resets streak, records one timeout, and selects the oldest remaining truck or none. Try rapid selection changes and verify the selected truck's load stays with that truck.

V9

Arrival and off-screen queue

Confirm three named trucks appear immediately at Start or Play Again. Wait for multiple arrival intervals without clearing the visible bay, then let a visible truck depart by exact shipment or timeout. Inspect the line count and the next truck as it slides into view.

Every spawn interval adds a truck, even when all three visible spots are occupied. Off-screen trucks wait in arrival order without losing patience; a newly visible truck starts its full patience timer and slides in. The queue heading reports the total line size. A successful shipment does not reset the existing spawn countdown. When the entire line becomes empty, the remaining spawn countdown is halved exactly once.

V10

Pause, resume, and restart

Pause while trucks have partial loads, timers, and feedback animations are active; wait; resume. From pause, test Restart, Mute sound, and Return to title.

During pause, patience, arrivals, departure and feedback animations, and visual pulses freeze; loads and HP remain. Resume continues the remaining timers and animations. Restart clears the old queue and run state, then immediately spawns three named trucks with 0 score, 100 HP, Wave 1, and initial timers. Saved high scores remain unchanged. Restart, mute, and title-return controls are absent during active play.

V11

Waves and difficulty formulas

Check patience and spawn intervals at wave 1 and later waves for Relaxed, Standard, and Rush Hour, including values below each floor.

Values match max(floor, start × (1 - reduction)^(Wave - 1)) with the documented mode-specific constants. Rush Hour starts faster and reduces patience and spawn intervals more quickly than Standard; none of the modes passes below its floor.

V12

Accuracy and worst mistake

Create exact shipments and timeouts, including a timeout with mixed-material loads and an empty truck.

Accuracy equals exact shipments divided by exact shipments plus timeouts, rounded to a whole percent. Worst mistake is the largest aggregate quantity error among timeouts: loaded quantity uses each required material's matching bundles, and an empty load contributes 100%.

V13

High-score persistence and bad storage

Finish runs below, equal to, and above a seeded high score; reload the page. Repeat with localStorage disabled, an empty string, whitespace, malformed text, a negative number, a decimal, a nonnumeric value, a large safe-integer score, and an integer above the safe-integer limit.

Only a new higher final score replaces the stored value; an equal or lower score leaves it unchanged. It is a nonnegative safe-integer string under constr-crush-high-score and appears on the title and game-over screens. A new high score triggers a 3-second confetti burst around its value on the game-over screen; reduced-motion mode suppresses the effect. Empty, whitespace, malformed, negative, decimal, nonnumeric, and above-safe-integer values are invalid: treat them as 0 and use the in-memory fallback for the page session without crashing. A large valid safe integer remains exact and does not become scientific notation or a rounded value.

Interaction, accessibility, and layout

ID

What to test

Steps and expected result

How to know it worked / break attempt

V14

Mouse, touch, and keyboard workflows

Place and remove bundles using mouse drag-and-drop, touch tap-to-place, and keyboard only. Drag loaded correct and wrong bundles from a truck to their matching material stack to remove them; drop yard bundles outside a truck and confirm they slide back to stock. Test Tab/Shift+Tab and arrow navigation within groups; activate controls with Enter and Space.

Each method performs the same game action once. Focus is visible and reaches bundle buttons, named trucks, and loaded chips; no Clear Truck or Ship Truck button is present. Loading or removing a bundle preserves the page's scroll position instead of jumping to the top. Invalid drag drops slide the dragged bundle back to its source without changing the order. The selected truck has blue styling and `aria-pressed`; others are yellow. The bed has no red wrong-material count or "Loaded: ..." summary. Rapid taps/keypresses must not duplicate a bundle or shipment.

V15

Touch targets and narrow screens

Check desktop, tablet, 600 px, and 360 px-wide mobile layouts, portrait and landscape. Measure interactive targets and truck-card overflow.

No essential control is clipped or overlaps another; all touch targets are at least 44 × 44 px. Three named trucks may appear across the desktop/tablet bay. Below 600 px, the three visible trucks stack in a readable bay without hiding order, unit, loaded bundle chips, or patience information. Additional queue members stay off-screen and slide into the bay when a slot opens. Confirm no fixed-width overflow.

V16

Accessibility status and motion

Use keyboard navigation and a screen reader/accessibility tree. Change score, HP, active truck, shipment, and timeout. Advance a wave and create a new high score; enable reduced-motion mode and toggle mute from pause.

Focus indicators are visible; status changes are announced with text/ARIA; pause-menu mute is visible and works. Reduced motion removes nonessential movement while preserving readable state and feedback. The wave-up animation lasts 3 seconds and reaches 4 times normal size in gold before returning to black; a new-record confetti burst lasts 3 seconds. Ticket color intensifies with declining patience, and a timeout bursts the ticket into pieces; reduced motion suppresses the burst. Ordinary feedback animations last no more than 1 second; the final lethal timeout animation may last up to 5 seconds and honors reduced-motion settings.

V17

Screens and pace selection

Check title, gameplay, pause, and game-over screens; choose each mode and play through several waves. Confirm the score/life/next-truck/wave box sits directly above the order section and the next-truck countdown has a patience-style bar. Verify only Pause is available during play and that mode cannot be changed from pause.

Title has the centered red block-font title/subtitle, 3-step guide, three-mode toggle, high score, and Start. Pause offers Resume, Restart, Mute sound, and Return to title, and freezes play. Game over shows all required stats, navigation, and three-second confetti around a newly achieved high-score value. Mode is selectable only on title and affects timer values throughout the run.

V18

Lethal timeout and final feedback

Reduce HP to 30 or less, then allow enough visible trucks to time out to reach 0.

The lethal timeout locks further gameplay, plays its feedback for no more than 5 seconds, and then shows the game-over summary. No second timeout or shipment damages or counts during the feedback. The final summary preserves the score, high score, orders, accuracy, and largest quantity mistake.

V19

Ship, timeout, and spawn race conditions

At the same timestamp, add the final bundle for an exact load while patience expires and test a timeout while a truck is departing or another truck joins the queue.

Only one outcome is accepted for the expiring truck: patience zero resolves as timeout unless its automatic exact shipment was processed first. Truck-control inputs in the same timer tick after a timeout are ignored; the next truck can be selected after the next timer tick. The truck leaves exactly once, no duplicate points or HP damage occur, and the spawn timer continues adding arrivals to the line.

V20

Wrong-material bundle removal

Load one or more wrong-material bundles and remove each wrong-material chip individually.

Only the selected wrong-material chip is removed. Matching loaded quantity does not change when a wrong chip is removed; no extra damage occurs unless the truck times out.

V21

Streak and accuracy reset boundaries

At streak 0, 9, and 10, complete exact orders and allow a truck to time out. Record accuracy after every event.

The exact order uses the pre-shipment streak multiplier and changes streak to 1, 10, or 11. A timeout resets streak immediately to 0. Exact and timeout event counting follows V12.

V22

Cap boundary and reroll behavior

Seed or fixture-generate orders at Wave 3, 4, 9, and 10, covering every material used by the order. Force randomly chosen sums both below and above each material's target cap.

Order material counts follow the one/two/three-material wave progression. No per-material target exceeds its wave cap. A combination above the cap is rerolled until it fits; rerolls do not change bundle count or violate the available bundle list.

V23

Generated audio and reduced motion

Trigger a shipment and timeout, toggle Mute sound from the pause menu, and enable the browser's reduced-motion setting.

Honk/ding effects use no external files and remain silent after mute is enabled. Mute is not offered during active play or on the title screen. Reduced motion removes nonessential truck movement, ticket shatter, and pulses while preserving readable status changes.

V24

Final-screen persistence after reload

Complete a run with a new high score, reload the page, and test Back to Title, Play Again, and browser Back/Forward navigation.

The high score remains under constr-crush-high-score, Play Again starts a reset run, Back to Title preserves the saved high score, and browser navigation never corrupts loads or restores a stale run.

V25

Rapid input and long sessions

Rapidly tap/click/keypress bundle add, loaded-chip removal, and truck selection. Leave the game running for several spawn cycles until off-screen trucks queue.

No bundle duplicates, negative HP, extra shipments, spawn overflow, or timer drift occurs. Selection remains tied to the intended named truck; queued patience remains frozen until each truck slides into view.

V26

Life-bar threshold and HP-clamp boundaries

Use a fixture to set HP to 100, 61, 60, 59, 30, 29, 1, and 0. Apply damage that would reduce HP below 0 and healing or a test adjustment that would raise it above 100.

The bar is green at 60-100 HP, yellow at 30-59 HP, and red at 0-29 HP. Pulsing is off at 60 HP and above, 1.0 second at 30-59 HP, and 0.5 second below 30 HP. HP clamps at 0-100 and never wraps or becomes negative.

V27

Patience-bar color boundaries

With a controlled starting patience duration, inspect the bar at 100%, 61%, 60%, 31%, 30%, 1%, and 0% remaining. Repeat for Relaxed, Standard, and Rush Hour, including after pause/resume.

Color is green above 60%, yellow above 30% through 60%, and red at or below 30%. The bar decreases monotonically to 0%; it does not become negative or jump on resume.

V28

Blank, zero, negative, and huge numeric fixtures

Attempt test fixtures with a blank value, zero target, zero bundles, negative bundle count, negative load, negative patience, and non-finite values. Then test a large safe-integer bundle count and score, plus values at and above the JavaScript safe-integer limit.

Blank, fractional, negative, non-finite, zero-target, and unsafe-integer fixtures or unsafe cumulative totals are rejected without changing game state; a zero bundle count is allowed and represents an empty load. Large finite safe-integer values remain exact, do not produce NaN or infinity, and all damage still clamps HP to 0. Large wrong-material counts produce finite damage values and do not bypass the game-over transition.

V29

Truck HUD and status-text cleanup

Start a run and inspect the order overview and each named truck card. Observe the next-truck countdown and bar as time elapses, after the line empties, after a truck spawns, and after pause/resume. Load both matching and wrong-material bundles, then select another named truck.

The overview order is Score, Life, Next truck, Wave. No generated status text appears between Game mode and the white stats box; status announcements remain available to assistive technology. The next-truck bar drains consistently with the displayed countdown and reflects the halved remaining countdown when the entire line empties without resetting its full-interval baseline. Buttons show centered names instead of truck numbers; active/inactive blue/yellow styles and `aria-pressed` state remain correct. The truck bed shows loaded chips without a red wrong-material count or "Loaded: ..." summary.

V30

Rush Hour pacing and queued arrivals

Select Rush Hour and start/restart a run. Verify its first three named trucks, patience and spawn timers; let the line exceed three trucks, then make visible slots available.

Rush Hour starts at 14 s patience and a 9 s spawn interval, with faster wave reductions and floors of 5 s patience and 3 s spawn. Every interval adds to the off-screen queue when the three visible spots are full. Queued trucks do not lose patience until they slide into view, and each arriving card animates in.

V31

Pause-only game controls

Inspect title, active gameplay, pause, and game-over screens. During gameplay verify that Pause is the only run control. Pause and use Restart, Mute sound, and Return to title.

Clear Truck and Ship Truck controls are absent from gameplay and keyboard focus order. Restart, in-game mute, and Return to title appear in the pause menu and are absent from active gameplay. The title screen has no mute button; game-over navigation remains available.

V32

Order-ticket urgency and timeout burst

In Rush Hour, watch a visible order ticket at full patience, near half patience, near zero, and timeout. Repeat with reduced motion enabled.

The beige ticket progressively shifts red as patience falls. At timeout it bursts into separate animated pieces while the truck exits angrily; reduced motion suppresses the nonessential burst while preserving the timeout result and readable status.

V33

On-demand title instructions

Open the title screen and inspect the bottom-right instruction control. Activate it, inspect the guide and loading/removal directions, then close it with its button. Start a game, pause, and open and close the same guide using the pause-menu instruction control.

The title and pause menus both open the same accessible instructions dialog; the title button is at the menu's bottom-right. The dialog closes with its button, leaves game timers paused when opened from Pause, and includes exact-load, bundle-removal, and keyboard-loading directions. No instruction paragraph appears at the bottom of gameplay.

Release evidence

For each case, record pass/fail, browser/device and viewport, mode, relevant setup values, observed result, and a screenshot or short screen recording for visual or interaction checks. Log any mismatch with the case ID and steps to reproduce. Do not mark the build validated until all required cases pass and failures are corrected or documented as intentional specification changes. Manual playtests should also review pace balance, score progression, and local-storage failure behavior as described in Design review.

- Verify each bundle and material target uses the documented fixed US customary unit.
- Verify every generated per-material target is solvable from that material's available bundles and within its wave target cap, and that orders progress from one to two to three required materials at the documented waves.
- Verify exact loads auto-ship, inexact loads can be corrected, and timeouts apply the documented damage.
- Verify visible-truck patience, off-screen queueing, spawn, pause, resume, restart, and active-truck-selection rules.
- Verify scoring, streak multipliers, wave advancement, accuracy, worst-mistake, and high-score calculations at boundary values.
- Verify all three modes, title-only mode selection, pause-menu controls, local-storage fallback, and invalid saved-data handling.
- Run desktop, tablet, mobile 360 px, keyboard-only, touch, and reduced-motion checks.
- Verify the title layout, 44 px touch targets, truck bay sizing, ordinary animations at or below 1 second, final lethal animation at or below 5 seconds, and focus announcements.
- Verify life-bar color/pulse boundaries, patience-bar color boundaries, blank/zero/negative fixture handling, and large safe-integer calculations without overflow.
- Verify off-screen queue growth, queued patience start, pause-only controls, and the order-ticket urgency/burst behavior.
- Verify title and pause instructions open the same keyboard-accessible dialog, with the title button at bottom-right, and are absent from the gameplay screen.

## Build validation results
- **V28 — negative patience:** Initially failed because a negative patience fixture could advance timers and affect HP. Fixed by rejecting non-finite or negative truck patience before timer state advances, with a regression check confirming rejection leaves run state unchanged. The check passed afterward.

## Design review
- The design prioritizes quick readable decisions: only three materials, fixed bundle sizes, three visible trucks, and capped targets.
- The title, HUD, truck queue, yard, and result feedback should remain visually distinct and uncluttered on a 360 px-wide screen.
- Before release, review pace balance, score progression, and local-storage failure behavior with manual playtests.

## Build stages

**Prompt-log policy:** Use separate per-member files under `prompt-logs/` for implementation prompts; do not combine prompts in one shared log. Keep `prompts.md` as a historical log.

**Across every stage:** Keep game code in `index.html`. Before implementation begins, update [AGENTS.md](./AGENTS.md) and the workflow section of [spec.md](./spec.md) to replace the single-file prompt-log requirement with per-member files under `prompt-logs/`. Log each implementation prompt in its member's file, including the request, changes, and validation result. Pull before starting; validate, commit, and push each completed stage.

### Stage 1 — Title screen and app shell

**Goal:** Build the responsive single-page shell and title-screen experience.

**Files or sections**
- Add `index.html` with the title screen, three-step guide, pace selector, high-score display, and Start Shift control.
- Add the initial gameplay, pause, and game-over containers and screen-navigation state.
- Update the applicable `prompt-logs/` member file.

**Manual validation**
- Open the page directly and verify the title layout, guide, and all three mode choices.
- Verify the bottom-right title button and pause-menu button open the instructions dialog and gameplay has no instruction paragraph at the bottom.
- Check desktop and 360 px layouts for readable, unclipped controls.
- Confirm Start enters the gameplay shell and pace cannot be changed there.

### Stage 2 — Truck orders and loading

**Goal:** Generate solvable orders and let players select and load trucks.

**Files or sections**
- Extend `index.html` with material definitions, order generation, named truck cards, active selection, bundle chips, and removal.
- Add mouse **drag-and-drop**, including snap-back on invalid drops, plus touch tap-to-place and keyboard controls.
- Provide two or three sample trucks, or a temporary test-spawn button, so multi-truck behavior can be tested before timed spawning exists. Remove the temporary mechanism in Stage 4.
- Update the applicable prompt log.

**Manual validation**
- Check bundle sizes and units against the spec and rebuild generated targets from available bundles.
- Drag bundles onto trucks; drop them outside a valid target and verify snap-back without a load change.
- Use touch and keyboard to place and remove bundles.
- Select different trucks and confirm each retains its own load; wrong materials remain visible but do not increase the matching total.

### Stage 3 — Shipment rules and deterministic checks

**Goal:** Automatically complete exact loads and track score, streaks, and shipment statistics.

**Files or sections**
- Extend `index.html` with automatic exact-load scoring and departure, timeout damage, HP clamping, streaks, wave advancement, and event statistics.
- Add `window.runSpecValidation()` to run deterministic calculation checks and print named pass/fail results. Use controlled inputs rather than waiting for random orders.
- Update the applicable prompt log.

**Manual validation — directly mapped to the spec**
- **V1–V2:** Check bundle units, wave-based order material counts, total bundle budgets, per-material caps, and solvability.
- **V3:** Add and remove matching and wrong-material bundles; verify loaded chips and ensure removed summary/count text does not reappear.
- **V4:** Complete exact loads; verify automatic departure, points, pre-shipment streak multiplier, and wave advancement.
- **V5–V7:** Verify inexact-load correction, timeout-only damage, and the absence of manual clear/submit controls.
- Run `window.runSpecValidation()` in the browser console and inspect its pass/fail output; also perform the interaction checks manually.

### Stage 4 — Timed truck queue and run controls

**Goal:** Make the yard operate as a timed run with spawning, patience, pause, and restart.

**Files or sections**
- Extend `index.html` with pace- and wave-based spawn and patience timers, timeouts, an off-screen truck queue, active-truck fallback, Pause/Resume, and Restart.
- Remove any temporary Stage 2 test-spawn mechanism.
- Reconcile restart behavior in `spec.md`: **restart clears the old queue and state, then immediately fills the three visible spots**, consistent with the new-run rule.
- Update the applicable prompt log.

**Manual validation**
- Start and restart runs in all three modes; verify three named trucks appear immediately with reset score, HP, wave, and timers.
- Fill the visible spots, verify arrivals accumulate off-screen with patience paused, and test active and non-active timeouts.
- Pause with loaded trucks and verify timers and animations freeze and resume.
- Check wave-dependent timer formulas and shipment/timeout/spawn races.

### Stage 5 — Complete game experience

**Goal:** Finish game-over behavior, persistence, accessibility, and cartoony feedback.

**Files or sections**
- Extend `index.html` with the game-over summary, Play Again, Back to Title, high-score persistence and storage fallback.
- Add truck entry/exit motion, ticket urgency and shatter, happy and angry contractor feedback, floating score/damage popups, and the color-shifting, pulsing life bar.
- Add generated audio, pause-menu mute, focus indicators, status announcements, reduced-motion behavior, and final responsive refinements.
- Expand `window.runSpecValidation()` with deterministic checks for the remaining applicable cases. Visual, device, timing, storage-permission, and accessibility behavior still require manual checks.
- Update the applicable prompt log.

**Manual validation**
- Reach game over by repeated timeouts; verify final statistics and that no further events are counted during lethal feedback.
- Test high scores across reloads, invalid saved values, and unavailable storage.
- Check animations, pause-menu mute, reduced motion, keyboard navigation, announcements, touch targets, and 360 px layout.
- Run the expanded console checks and the applicable manual cases V8–V33, including boundary and rapid-input tests.

### Stage 6 — Documentation and deployment

**Goal:** Document the finished app and verify its published GitHub Pages build.

**Files or sections**
- Finalize `spec.md` so it matches the agreed and implemented behavior; document intentional changes.
- Write [README.md](./README.md) with an overview, how to play, at least two screenshots, the GitHub Pages link, outside resources, and each team member's contribution report.
- Add the screenshot files and update the applicable prompt log.

**Manual validation**
- Rerun **all V1–V33** against the finished build and record the spec's required evidence; do not mark the release validated while cases fail.
- Review the README's screenshots, links, resources, and contribution reports with the team.
- Open the live GitHub Pages URL and verify the deployed version loads and plays correctly, including persistence, responsive layout, and input controls. Investigate and fix any bugs found before declaring the release complete.

## Team workflow

**Responsibilities (design phase)**
- Johnny: Purpose, Users, Platform and structure
- Jake: Screens and visual design, Inputs, Calculations (game mechanics), Outputs, Out of scope
- Levi: Design review, Validation plan, Team workflow

**How we work**
- Keep implementation prompts in separate per-member files under `prompt-logs/`; `prompts.md` is historical only.
- Before each session, we agree on who is working on what and tell each other when we start and finish.
- Everyone pulls before starting and pushes after each change, committing from their own GitHub account.
- If two people need the same file (such as spec.md), we take turns.
- If a merge conflict happens, we ask the agent to explain both versions and recommend a fix, then check with the other person before approving it.

All implementation changes begin from this specification. The implementation owner changes only `index.html` for game code and updates the specification or documentation when behavior intentionally changes. After each request, the prompt owner adds a dated entry to their own file in `prompt-logs/` containing their Git username, request, changes, and validation result. The existing `prompts.md` remains a historical log. Documentation is committed and pushed after successful validation.