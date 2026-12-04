# Construction Crush — Specification

## Purpose
Construction Crush is a fast-paced, cartoony material-yard browser game where players fulfill incoming contractor truck orders under time pressure. Players drag and drop standard US customary material bundles (lumber, concrete, rebar/steel) into waiting trucks to match exact order quantities before the contractor loses patience and drains the player's life bar. The player wants to play for as long as possible and collects a higher score as the game goes on, and the scores are recorded so that the high score can be seen at the end of each game.
Fulfilled Order: An order is fulfilled with zero error when every required material's loaded quantity equals its target and there are no wrong-material bundles. Submitting an order with a short or overfilled material quantity, or with wrong materials, counts as an imperfect/incorrect order and deals life-bar damage proportional to the combined quantity error.
Units/Interchangeability: Each material uses a single fixed unit shown on both the order ticket and the bundle labels—2x4 Lumber in linear feet (ft), Concrete in bags (bags), and Steel Rebar in linear feet (ft). Units are not interchangeable
Goal:The game is primarily for fast-paced entertainment; practicing quick mental addition and spotting standard bundle sizes is a secondary side effect rather than a formal lesson. High scores persist in browser localStorage on the player's device across page reloads (with a fallback to in-memory session storage if localStorage is unavailable) and are displayed on the Title Screen and Game Over Screen.
## Users
Primary users: Construction management and civil engineering students, plus general casual players looking for a quick, arcade-style challenge
Assumed knowledge: Basic familiarity with US customary construction units (linear feet, cubic yards/bags, pounds/sticks) and mental addition. No prior CAD or estimating software experience required. Each material bundle displays its unit and value clearly on the card/bin, and the Title Screen provides a 3-step visual guide plus a Relaxed / Standard pace toggle Pace modes: Relaxed and Standard differ throughout the entire game, not just at the start: Relaxed starts with longer truck patience timers and applies smaller wave-to-wave timer reductions (slower decay), while Standard starts with tighter timers and steeper timer reductions as waves advance
## Platform and structure
Platform: Single-file client-side web app (index.html containing HTML, CSS, and vanilla JavaScript) deployed on GitHub Pages with no external backend. High scores store locally in localStorage.
Repository vs. published site: index.html is the published site; spec.md, AGENTS.md, prompt-logs/, the historical prompts.md, and README.md remain in the GitHub repository for documentation, prompt logging, and grading.
Responsive layout & input modes: Designed for desktop, tablet, and mobile viewports (down to 360px wide) using mouse drag-and-drop, touch tap-to-place, and keyboard navigation:
Keyboard workflow: Press Tab / Shift+Tab (or arrow keys within a group) to move focus across yard bundle buttons, truck slots, loaded bundle chips, Clear Truck, and Ship Truck. Press Enter or Space on a bundle to select/place it into the active truck, press Enter or Space on a loaded bundle chip inside a truck to remove that bundle, press Enter or Space on a truck slot to make it active, and press Enter or Space on Ship Truck to submit a non-exact load and accept its penalty. Exact loads ship automatically when completed.
Accessibility: The interface must include visible keyboard focus indicators, a visible mute control, reduced-motion behavior that removes nonessential movement, and text/ARIA status announcements for score, HP, active-truck changes, shipments, and timeouts. Touch controls must provide at least 44 px by 44 px targets.
Pacing: Relaxed and Standard are title-screen choices only. The selected mode persists for the entire run and resets to no active run when returning to the title.
## Inputs
Bundle types, units & stock: Infinite stock of standard bundles per material (cannot be split; multiple bundles can be combined in one truck):
2x4 Lumber (ft): 10 ft, 8 ft, 4 ft, 2 ft, 1 ft
Concrete (bags): 50 bags, 20 bags, 10 bags, 5 bags, 1 bag
Steel Rebar (ft): 20 ft, 10 ft, 5 ft, 2 ft, 1 ft
Truck queue, active selection & mixed materials: Up to 3 trucks can wait in the bay at once. Each truck displays its own distinct order ticket with one or more required material types, target quantities, and units, plus an individual patience bar. New trucks arrive on a wave-based spawn timer when fewer than 3 trucks are waiting; if a truck's patience hits zero, it leaves angry and deals timeout damage. Clicking/tapping a truck makes it the active truck (if no truck is explicitly selected yet, the oldest waiting truck defaults to active; if that active truck leaves on timeout, selection moves to the next waiting truck, or none if the bay is empty). Other waiting trucks continue counting down their patience timers while one truck is active. A truck can hold mixed materials if the player drops them in, and any bundle whose material is not required by that truck's order counts as a wrong-material error (excluded from all ordered material sums and penalized separately).
The first three trucks spawn immediately when Start or Play Again begins a run. The spawn timer starts after those trucks appear and resets after each successful spawn. If the bay is full when the timer expires, the timer waits and retries at the next spawn interval. Completing an order does not reset or extend the spawn countdown. When a departure leaves the bay empty, halve the current remaining spawn countdown; do not restart it. If the countdown has already expired, the next truck may spawn immediately. Spawn timers pause with the game. When no truck is explicitly selected, the oldest waiting truck is active. After a successful shipment or timeout, the oldest remaining waiting truck becomes active.
Shipping, clearing & recovery: Clicking/tapping a loaded bundle inside a truck removes that single bundle; dragging it onto its matching material stack also removes it, whether the bundle was correct or wrong for the order. An invalid drag slides back to its original position; a valid drag to stock animates the bundle back to that material's stock. Clear Truck removes all bundles from the active truck. When every required material's bundles exactly equal its target and there are no wrong-material bundles, the truck ships automatically, the score increases, and the next waiting truck (if any) becomes active. The spawn countdown continues from its current remaining time after a successful shipment. Clicking Ship Truck submits a non-exact active load:
Empty, short, overfilled, or wrong-material load: Life bar takes damage per the calculation rules; the player can remove/add bundles or click Clear Truck and submit again as long as the truck's patience timer has not expired and life remains above 0.
Repeated bad submissions: A bad ship attempt starts a 500 ms Ship Truck input cooldown, but it does not remove or replace the truck. The cooldown blocks further bad submissions, but never delays automatic completion of an exact load. A repeated bad submission may deal damage again only after the cooldown and only if the load or truck state has changed since the previous accepted bad submission.
Repeated-submission signature: A load change means the active truck's matching and wrong-material bundle counts changed. Selecting another truck is also a truck-state change. Repeated attempts on the same truck with the same bundle counts remain blocked after the cooldown. Switching away and back does not change the current load signature and does not permit another repeated attempt.
Game state controls:
Start: Begins a new run (0 score, 100 HP, Wave 1), fills the bay with three trucks, and starts timers.
Pause / Resume: Freezes truck arrival timers, truck patience timers, departure and feedback animations, the 500 ms Ship Truck cooldown, and active visual effects while preserving current loads and HP until resumed.
Restart: Resets score (0), life (100 HP), Wave 1, waiting trucks, and timers back to initial game start, immediately fills the bay with three trucks, and keeps saved high scores in localStorage.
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

**Error %:** Error % = sum of each required material's `|Loaded - Target|` / sum of all required targets x 100. Wrong-material bundles remain separate and are penalized per bundle. An empty truck is 100% error. For a timeout, use each material's current matching loaded sum; an empty timeout is 100%.

**Damage per accepted bad Ship Truck click (HP, 0-100 scale):**

| Condition | Damage |
|---|---|
| Error = 0% | 0 HP |
| 0% < Error <= 10% | 10 HP |
| 10% < Error <= 25% | 20 HP |
| Error > 25% | 35 HP |
| Each wrong-material bundle | +15 HP |
| Truck patience hits 0 (timeout) | 30 HP |

Total damage = quantity damage + wrong-material damage. Damage applies on every accepted bad Ship Truck submission. HP is clamped between 0 and 100. The game ends when HP <= 0.

**Score:** Points per exact order = (100 + 5 x floor(seconds of patience left)) x streak multiplier, rounded down to the nearest whole point. The streak multiplier uses the streak from before the successful order: min(1 + 0.1 x streak, 2.0). The streak then goes up 1 per exact order and resets to 0 on any bad ship or timeout. Patience seconds are clamped at zero when calculating points.

**Waves and difficulty:** Wave = floor(orders completed / 3) + 1.

| Setting | Relaxed | Standard |
|---|---|---|
| Starting patience | 30 s | 20 s |
| Patience reduction per wave | 10% | 15% |
| Patience floor | 12 s | 8 s |
| Starting truck spawn interval | 18 s | 12 s |
| Spawn interval floor | 8 s | 5 s |

Patience = max(floor, start x (1 - reduction)^(Wave - 1)). Spawn interval uses the same formula with its own values. Both patience and spawn intervals become shorter more quickly in Standard mode as waves advance.

**Accuracy %:** Exact orders / (accepted bad submissions + exact shipments + timeouts) x 100.
Every accepted bad submission, timeout, and exact shipment counts once toward this calculation. Results are rounded to a whole percentage for display. Before any counted event, accuracy displays as 0%.

**High score:** If final score > saved high score, save it to localStorage. The storage key is `constr-crush-high-score`. Persist the value as a decimal integer string. If localStorage is unavailable, contains invalid data, or contains a negative/non-integer/unsafe-integer value, treat the saved high score as 0 and use in-memory session storage; remove or replace invalid stored data when possible. The in-memory fallback lasts only for the current page session. A new record triggers a 3-second confetti burst around the high-score value; reduced-motion mode suppresses the nonessential effect. Numeric game quantities and test fixtures must be finite nonnegative safe integers; targets must be positive. Cumulative quantities must also remain safe integers. Reject blank, fractional, negative, non-finite, or unsafe-integer fixture values without changing game state. Large but safe values must not produce `NaN`, infinity, or wrapped totals.
## Outputs
- **Life bar:** Green at 60-100 HP, yellow at 30-59 HP, red below 30 HP. It animates smoothly when HP changes. The pulse speeds up as HP drops: no pulse at 60 HP or above, 1.0-second pulse at 30-59 HP, and 0.5-second pulse below 30 HP. HP is always clamped to 0-100.
- **Truck patience bar:** Each truck's bar shrinks as time runs out. Color is based on the percentage of that truck's starting patience remaining: green above 60%, yellow above 30% through 60%, and red at or below 30%.
- **Correct order:** As soon as every required material's matching bundles equal its target and there are no wrong-material bundles, the truck bounces happily, a green checkmark appears, and a "+points" pop-up floats up as the truck drives away.
- **Wrong order or timeout:** The contractor shakes, the screen flashes red, a "-HP" number pops up, and (on timeout) the truck drives off angry.
- **HUD:** Score, high score, wave, streak/multiplier, orders completed, life bar, and each truck's order ticket listing every required material, target, and unit.
- **Order overview:** A distinct, prominent box directly above the truck-order section displays score, life, next-truck countdown with a patience-style remaining-time bar, and wave, in that order. The bar's accessible value tracks the countdown.
- **Truck selection and load display:** Truck buttons show the truck number only; active selection is indicated by the existing blue treatment and `aria-pressed` state, while inactive buttons remain yellow. The order ticket shows required target quantities and units, and the bed shows loaded bundles as material-coded chips. Do not show a textual loaded-total summary or wrong-material count in the bed.
- **Game over summary:** Final score, high score, orders filled, accuracy %, and a "worst mistake" line. Worst mistake is the largest quantity Error % from an accepted bad ship attempt or timeout; an empty truck is 100% error for this statistic.
- **Sound:** Short honk and ding effects are generated in code. No audio files are used. A visible mute control is available on title and in-game screens.
- **Animation timing:** Ordinary feedback animations must last no more than 1 second. The final lethal truck animation may last up to 5 seconds, but the game ends and the game-over summary is shown after that animation completes. The UI may use shorter durations for responsiveness and must disable nonessential motion when reduced-motion mode is enabled.
- **Wave-up animation:** On each wave increase, the wave number grows to 4 times its normal size in gold, then shrinks to its normal black appearance over 3 seconds. Reduced-motion mode suppresses the animation.
## Screens
**Title screen:** Cartoony yard background with the title centered, followed by a smaller subtitle centered directly underneath it. The title and subtitle use red text and a heavy block font. The title screen includes a 3-step visual "How to Play," Relaxed / Standard pace toggle, high score, and a Start Shift button. Pace can be changed only on the title screen; it cannot be changed during gameplay or from the pause overlay.
2. **Gameplay screen:** Top: life bar, score, wave, streak. Middle: loading bay with up to 3 trucks, each with an order ticket and patience bar. Bottom: material yard with color-coded bundle stacks (Lumber, Concrete, Steel). Controls: Clear Truck, Ship Truck, Pause. Each truck should occupy approximately 12.5% of the gameplay viewport width on large screens and enough vertical space to remain readable. On viewports below 600 px wide, waiting trucks stack in a scrollable or vertically expanded bay with wider cards instead of each remaining at 12.5% width.
3. **Pause overlay:** Dims the game, shows Resume and Restart buttons. Timers and animations freeze.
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

Load an exact order with no wrong-material bundles and do not click Ship Truck. Repeat with patience seconds chosen to exercise 0, 1, and larger values, and streak values 0, 1, and a value that reaches the 2.0 cap. Also load an exact matching total while a wrong-material bundle remains in the truck.

The exact load with no wrong materials ships automatically: every required material matches its target, the truck departs happy, no HP is lost, and points equal (100 + 5 × floor(patience seconds left)) × the pre-shipment multiplier, rounded down. Streak increases by one and wave changes only after every third completed order. The spawn countdown keeps its existing remaining time after shipment. An exact set of matching totals with any wrong-material bundle remains loaded and does not score or depart until the wrong bundle is removed.

V5

Quantity-damage thresholds

With controlled per-material targets whose combined total is 100, submit loads producing 100%, 90%, 89%, 75%, 74%, and 0% aggregate error. Include an empty truck.

Damage is 0 at exact quantities, 10 at 10%, 20 just above 10% and at 25%, and 35 above 25%; aggregate error is the sum of per-material absolute quantity errors divided by the combined targets. An empty load is 100% error and takes 35 HP. HP never drops below 0.

V6

Wrong-material and combined damage

Submit an otherwise exact load with one wrong-material bundle, then with multiple wrong-material bundles. Also combine a quantity error with wrong materials.

Add 15 HP damage per wrong-material bundle to the quantity damage. Exact quantity with one wrong bundle is not an exact shipment. Check that displayed HP and the damage pop-up agree.

V7

Bad shipment recovery and cooldown

Submit a bad load, click Ship repeatedly during the 500 ms cooldown, then retry unchanged after the cooldown. Change the load (or truck state) and retry after cooldown. After a bad submission, complete an exact load during the cooldown.

The click during cooldown is ignored. An unchanged bundle signature cannot cause another accepted damage event after the cooldown. Changing matching or wrong-material bundle counts can be accepted, and selecting a different truck is a truck-state change but switching away and back does not create a new signature. Completing an exact load during the cooldown still ships immediately with no damage. Bad attempts leave the truck in place, reset streak, and count once each when accepted. Clear Truck and correct the load before patience expires to confirm recovery remains possible.

V8

Patience, timeout, and active truck

Let a non-active truck's timer expire, then test the active truck timing out, including when it is the only truck.

All waiting trucks count down. A timeout removes that truck, deals 30 HP once, calculates quantity error across all required materials, resets streak, records one timeout, and selects the oldest remaining truck or none. Try rapid selection changes and verify the selected truck's load stays with that truck.

V9

Arrival and full bay

Confirm all three trucks appear immediately at Start or Play Again. Wait for the first spawn interval while the bay is full, then ship or time out one truck. Empty the bay while part of the spawn countdown remains.

No fourth truck appears while full. The spawn timer retries at the next interval and a new truck appears when there is space. A successful spawn resets the interval. After an exact shipment, the vacated slot can be filled when the existing spawn countdown expires; completing the order does not reset that countdown. When the final truck leaves, the current remaining countdown is halved exactly once and the next arrival is faster; if the timer had already expired, arrival may happen immediately. A partial bay does not get this acceleration.

V10

Pause, resume, and restart

Pause while trucks have partial loads, timers, feedback animations, and the 500 ms cooldown are active; wait; resume. Then restart during a run.

During pause, patience, arrivals, departure and feedback animations, visual pulses, and the 500 ms cooldown freeze; loads and HP remain. Resume continues the remaining timers and animations. Restart clears the old bay and run state, then immediately spawns three trucks with 0 score, 100 HP, Wave 1, initial timers, and no remaining cooldown or animation. Saved high scores remain unchanged.

V11

Waves and difficulty formulas

Check patience and spawn intervals at wave 1 and later waves for both pace modes, including values below each floor.

Values match max(floor, start × (1 - reduction)^(Wave - 1)) with the documented mode-specific constants: patience starts at 30 s in Relaxed and 20 s in Standard, reduces by 10% and 15% respectively per wave, and floors at 12 s and 8 s. They never pass below the floor; Relaxed remains slower than Standard as waves advance.

V12

Accuracy and worst mistake

Create a known mix of exact shipments, accepted bad submissions, and timeouts. Include bad submissions at different error rates, a timeout with mixed-material Loaded quantity, and an empty truck.

Accuracy equals exact shipments divided by all counted events, rounded to a whole percent. Worst mistake is the largest aggregate quantity error among accepted bad shipments/timeouts: timeout Loaded uses each required material's matching bundles, and an empty load contributes 100%. Wrong-material bundles remain a separate damage penalty. A click rejected by cooldown is not counted.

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

Place, remove, clear, select, and ship bundles using mouse drag-and-drop, touch tap-to-place, and keyboard only. Drag loaded correct and wrong bundles from a truck to their matching material stack to remove them; drop yard bundles outside a truck and confirm they slide back to stock. Test Tab/Shift+Tab and arrow navigation within groups; activate controls with Enter and Space.

Each method performs the same game action once. Focus is visible and reaches bundle buttons, trucks, loaded chips, Clear, and Ship. Loading or removing a bundle preserves the page's scroll position instead of jumping to the top. Invalid drag drops slide the dragged bundle back to its source without changing the order. Truck buttons omit the words "Active" and "Select" while selection remains clear through blue/yellow styling and `aria-pressed`. The bed has no red wrong-material count or "Loaded: ..." summary. Rapid taps/keypresses must not duplicate a bundle or shipment.

V15

Touch targets and narrow screens

Check desktop, tablet, 600 px, and 360 px-wide mobile layouts, portrait and landscape. Measure interactive targets and truck-card overflow.

No essential control is clipped or overlaps another; all touch targets are at least 44 × 44 px. Desktop and tablet may show three trucks across the bay at approximately 12.5% width. Below 600 px, cards stack or expand wider in a readable bay without hiding order, unit, loaded bundle chips, or patience information. Repeatedly add remove controls to confirm no fixed-width overflow.

V16

Accessibility status and motion

Use keyboard navigation and a screen reader/accessibility tree. Change score, HP, active truck, shipment, and timeout. Advance a wave and create a new high score; enable reduced-motion mode and use mute.

Focus indicators are visible; status changes are announced with text/ARIA; mute is visible and works. Reduced motion removes nonessential movement while preserving readable state and feedback. The wave-up animation lasts 3 seconds and reaches 4 times normal size in gold before returning to black; a new-record confetti burst lasts 3 seconds. Both effects are suppressed for reduced motion. Ordinary feedback animations last no more than 1 second; the final lethal animation may last up to 5 seconds and honors reduced-motion settings.

V17

Screens and pace selection

Check title, gameplay, pause, and game-over screens; choose each pace and play through several waves. Confirm the separate score/life/next-truck/wave box sits directly above the order section and the next-truck countdown has a patience-style bar. Try to change pace during play and from pause.

Title has the centered red block-font title/subtitle, 3-step guide, pace toggle, high score, and Start. Pause offers Resume/Restart and freezes play. Game over shows all required stats, navigation, and three-second confetti around a newly achieved high-score value. Pace is selectable only on title and affects timer values throughout the run.

V18

Lethal shipment and final feedback

Reduce HP to 10 or less, then submit a bad load that deals enough damage to reach 0. Repeat with a timeout that reaches 0.

The lethal action locks further gameplay, plays its feedback for no more than 5 seconds, and then shows the game-over summary. No second timeout or shipment damages or counts during the feedback. The final summary preserves the score, high score, orders, accuracy, and largest quantity mistake.

V19

Ship, timeout, and spawn race conditions

At the same timestamp, add the final bundle for an exact load while patience expires and test a timeout while a truck is departing or a spawn slot becomes available.

Only one outcome is accepted for the expiring truck: patience zero resolves as timeout unless its automatic exact shipment was processed first. Truck-control inputs in the same timer tick after a timeout are ignored; the next truck can be selected and submitted after the next timer tick. The truck leaves exactly once, no duplicate points or HP damage occur, and the spawn timer uses one available slot.

V20

Wrong-material bundle removal

Load one or more wrong-material bundles, ship or clear the truck, and remove each wrong-material chip individually.

Only the selected wrong-material chip is removed. Matching loaded quantity does not change when a wrong chip is removed, while wrong-material damage is recalculated at the next accepted submission.

V21

Streak and accuracy reset boundaries

At streak 0, 9, and 10, submit an exact order, then submit a bad order and timeout. Record accuracy after every event.

The exact order uses the pre-shipment streak multiplier and changes streak to 1, 10, or 11. A bad submission or timeout resets streak immediately to 0. Exact, bad, and timeout event counting follows V12 without counting cooldown-rejected clicks.

V22

Cap boundary and reroll behavior

Seed or fixture-generate orders at Wave 3, 4, 9, and 10, covering every material used by the order. Force randomly chosen sums both below and above each material's target cap.

Order material counts follow the one/two/three-material wave progression. No per-material target exceeds its wave cap. A combination above the cap is rerolled until it fits; rerolls do not change bundle count or violate the available bundle list.

V23

Generated audio and reduced motion

Trigger a shipment, wrong submission, timeout, and mute toggle. Also enable the browser's reduced-motion setting.

Honk/ding effects use no external files and remain silent after mute is enabled. Muting persists only within the expected page/session state; reduced motion removes nonessential truck movement and pulses while preserving essential status changes.

V24

Final-screen persistence after reload

Complete a run with a new high score, reload the page, and test Back to Title, Play Again, and browser Back/Forward navigation.

The high score remains under constr-crush-high-score, Play Again starts a reset run, Back to Title preserves the saved high score, and browser navigation never corrupts loads or restores a stale run.

V25

Rapid input and long sessions

Rapidly tap/click/keypress Ship, Clear, bundle add, and truck selection for 60 seconds. Leave the game running for several spawn cycles until the bay fills and empties.

No bundle duplicates, negative HP, extra shipments, spawn overflow, or timer drift occurs. Clearing and selecting remain tied to the intended truck, and all three slots stay the only waiting-truck limit.

V26

Life-bar threshold and HP-clamp boundaries

Use a fixture to set HP to 100, 61, 60, 59, 30, 29, 1, and 0. Apply damage that would reduce HP below 0 and healing or a test adjustment that would raise it above 100.

The bar is green at 60-100 HP, yellow at 30-59 HP, and red at 0-29 HP. Pulsing is off at 60 HP and above, 1.0 second at 30-59 HP, and 0.5 second below 30 HP. HP clamps at 0-100 and never wraps or becomes negative.

V27

Patience-bar color boundaries

With a controlled starting patience duration, inspect the bar at 100%, 61%, 60%, 31%, 30%, 1%, and 0% remaining. Repeat for both pace modes and after pause/resume.

Color is green above 60%, yellow above 30% through 60%, and red at or below 30%. The bar decreases monotonically to 0%; it does not become negative or jump on resume.

V28

Blank, zero, negative, and huge numeric fixtures

Attempt test fixtures with a blank value, zero target, zero bundles, negative bundle count, negative load, negative patience, and non-finite values. Then test a large safe-integer bundle count and score, plus values at and above the JavaScript safe-integer limit.

Blank, fractional, negative, non-finite, zero-target, and unsafe-integer fixtures or unsafe cumulative totals are rejected without changing game state; a zero bundle count is allowed and represents an empty load. Large finite safe-integer values remain exact, do not produce NaN or infinity, and all damage still clamps HP to 0. Large wrong-material counts produce finite damage values and do not bypass the game-over transition.

V29

Truck HUD and status-text cleanup

Start a run and inspect the order overview and each truck card. Observe the next-truck countdown and bar as time elapses, after the bay empties, after a truck spawns, and after pause/resume. Load both matching and wrong-material bundles, then select another truck.

The overview order is Score, Life, Next truck, Wave. The next-truck bar drains consistently with the displayed countdown and reflects the halved remaining countdown when the bay empties without resetting its full-interval baseline; full-bay retry and new-spawn resets remain synchronized. Truck buttons contain no "Active" or "Select" words, but active/inactive blue/yellow styles and `aria-pressed` state remain correct. The truck bed shows loaded chips without a red wrong-material count or "Loaded: ..." summary.

Release evidence

For each case, record pass/fail, browser/device and viewport, pace, relevant setup values, observed result, and a screenshot or short screen recording for visual or interaction checks. Log any mismatch with the case ID and steps to reproduce. Do not mark the build validated until all required cases pass and failures are corrected or documented as intentional specification changes. Manual playtests should also review pace balance, repeated bad-submission damage, score progression, and local-storage failure behavior as described in Design review.

- Verify each bundle and material target uses the documented fixed US customary unit.
- Verify every generated per-material target is solvable from that material's available bundles and within its wave target cap, and that orders progress from one to two to three required materials at the documented waves.
- Verify exact, short, overfilled, empty, and wrong-material shipments apply the documented damage.
- Verify patience timeout, spawn, pause, resume, restart, and active-truck-selection rules.
- Verify scoring, streak multipliers, wave advancement, accuracy, worst-mistake, and high-score calculations at boundary values.
- Verify both pace modes, title-only pace selection, local-storage fallback, and invalid saved-data handling.
- Run desktop, tablet, mobile 360 px, keyboard-only, touch, and reduced-motion checks.
- Verify the title layout, 44 px touch targets, truck bay sizing, ordinary animations at or below 1 second, final lethal animation at or below 5 seconds, and focus announcements.
- Verify life-bar color/pulse boundaries, patience-bar color boundaries, blank/zero/negative fixture handling, and large safe-integer calculations without overflow.

## Build validation results
- **V28 — negative patience:** Initially failed because a negative patience fixture could advance timers and affect HP. Fixed by rejecting non-finite or negative truck patience before timer state advances, with a regression check confirming rejection leaves run state unchanged. The check passed afterward.

## Design review
- The design prioritizes quick readable decisions: only three materials, fixed bundle sizes, three waiting trucks, and capped targets.
- The title, HUD, truck queue, yard, and result feedback should remain visually distinct and uncluttered on a 360 px-wide screen.
- Before release, review the pace balance, repeated bad-submission damage, score progression, and local-storage failure behavior with manual playtests.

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
- Open the page directly and verify the title layout, guide, and both pace choices.
- Check desktop and 360 px layouts for readable, unclipped controls.
- Confirm Start enters the gameplay shell and pace cannot be changed there.

### Stage 2 — Truck orders and loading

**Goal:** Generate solvable orders and let players select and load trucks.

**Files or sections**
- Extend `index.html` with material definitions, order generation, truck cards, active selection, bundle chips, removal, and Clear Truck.
- Add mouse **drag-and-drop**, including snap-back on invalid drops, plus touch tap-to-place and keyboard controls.
- Provide two or three sample trucks, or a temporary test-spawn button, so multi-truck behavior can be tested before timed spawning exists. Remove the temporary mechanism in Stage 4.
- Update the applicable prompt log.

**Manual validation**
- Check bundle sizes and units against the spec and rebuild generated targets from available bundles.
- Drag bundles onto trucks; drop them outside a valid target and verify snap-back without a load change.
- Use touch and keyboard to place and remove bundles.
- Select different trucks and confirm each retains its own load; wrong materials remain visible but do not increase the matching total.

### Stage 3 — Shipment rules and deterministic checks

**Goal:** Automatically complete exact loads, evaluate incorrect submissions, apply damage, and track score and streaks.

**Files or sections**
- Extend `index.html` with automatic exact-load scoring and departure, damage for submitted incorrect loads, HP clamping, cooldown and load signatures, streaks, wave advancement, and event statistics.
- Add `window.runSpecValidation()` to run deterministic calculation checks and print named pass/fail results. Use controlled inputs rather than waiting for random orders.
- Update the applicable prompt log.

**Manual validation — directly mapped to the spec**
- **V1–V2:** Check bundle units, wave-based order material counts, total bundle budgets, per-material caps, and solvability.
- **V3:** Add, remove, and clear matching and wrong-material bundles; verify loaded chips and ensure the removed summary/count text does not reappear.
- **V4:** Complete exact loads without clicking Ship Truck; verify automatic departure, points, pre-shipment streak multiplier, and wave advancement.
- **V5–V6:** Exercise quantity-error thresholds, wrong-material penalties, and combined damage.
- **V7:** Verify cooldown, unchanged-signature blocking, changed-load retries, and recovery.
- Run `window.runSpecValidation()` in the browser console and inspect its pass/fail output; also perform the interaction checks manually.

### Stage 4 — Timed truck queue and run controls

**Goal:** Make the yard operate as a timed run with spawning, patience, pause, and restart.

**Files or sections**
- Extend `index.html` with pace- and wave-based spawn and patience timers, timeouts, the three-truck limit, active-truck fallback, Pause/Resume, and Restart.
- Remove any temporary Stage 2 test-spawn mechanism.
- Reconcile the restart wording in `spec.md` and its V10 expectation: **restart clears the old bay and state, then immediately fills all three slots**, consistent with the new-run rule.
- Update the applicable prompt log.

**Manual validation**
- Start and restart runs in both pace modes; verify three trucks appear immediately with reset score, HP, wave, and timers.
- Fill the bay, verify the three-truck limit and retry interval, and test active and non-active timeouts.
- Pause with loaded trucks and verify timers, cooldown, and animations freeze and resume.
- Check wave-dependent timer formulas and shipment/timeout/spawn races.

### Stage 5 — Complete game experience

**Goal:** Finish game-over behavior, persistence, accessibility, and cartoony feedback.

**Files or sections**
- Extend `index.html` with the game-over summary, Play Again, Back to Title, high-score persistence and storage fallback.
- Add truck entry/exit motion, happy and angry contractor feedback, floating score/damage popups, and the color-shifting, pulsing life bar.
- Add generated audio, mute, focus indicators, status announcements, reduced-motion behavior, and final responsive refinements.
- Expand `window.runSpecValidation()` with deterministic checks for the remaining applicable cases. Visual, device, timing, storage-permission, and accessibility behavior still require manual checks.
- Update the applicable prompt log.

**Manual validation**
- Reach game over by both shipment damage and timeout; verify final statistics and that no further events are counted during lethal feedback.
- Test high scores across reloads, invalid saved values, and unavailable storage.
- Check animations, mute, reduced motion, keyboard navigation, announcements, touch targets, and 360 px layout.
- Run the expanded console checks and the applicable manual cases V8–V29, including boundary and rapid-input tests.

### Stage 6 — Documentation and deployment

**Goal:** Document the finished app and verify its published GitHub Pages build.

**Files or sections**
- Finalize `spec.md` so it matches the agreed and implemented behavior; document intentional changes.
- Write [README.md](./README.md) with an overview, how to play, at least two screenshots, the GitHub Pages link, outside resources, and each team member's contribution report.
- Add the screenshot files and update the applicable prompt log.

**Manual validation**
- Rerun **all V1–V29** against the finished build and record the spec's required evidence; do not mark the release validated while cases fail.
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