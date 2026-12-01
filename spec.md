# Construction Crush — Specification

## Purpose
Construction Crush is a fast-paced, cartoony material-yard browser game where players fulfill incoming contractor truck orders under time pressure. Players drag and drop standard US customary material bundles (lumber, concrete, rebar/steel) into waiting trucks to match exact order quantities before the contractor loses patience and drains the player's life bar. The player wants to play for as long as possible and collects a higher score as the game goes on, and the scores are recorded so that the high score can be seen at the end of each game.
Fulfilled Order: An order is fulfilled with zero error when the sum of matching-material bundles loaded into that truck equals the order's target quantity (Loaded === Target). Submitting an order that is short (Loaded < Target), over (Loaded > Target), or contains wrong materials counts as an imperfect/incorrect order and deals life-bar damage proportional to the error.
Units/Interchangeability: Each material uses a single fixed unit shown on both the order ticket and the bundle labels—2x4 Lumber in linear feet (ft), Concrete in bags (bags), and Steel Rebar in linear feet (ft). Units are not interchangeable
Goal:The game is primarily for fast-paced entertainment; practicing quick mental addition and spotting standard bundle sizes is a secondary side effect rather than a formal lesson. High scores persist in browser localStorage on the player's device across page reloads (with a fallback to in-memory session storage if localStorage is unavailable) and are displayed on the Title Screen and Game Over Screen.
## Users
Primary users: Construction management and civil engineering students, plus general casual players looking for a quick, arcade-style challenge
Assumed knowledge: Basic familiarity with US customary construction units (linear feet, cubic yards/bags, pounds/sticks) and mental addition. No prior CAD or estimating software experience required. Each material bundle displays its unit and value clearly on the card/bin, and the Title Screen provides a 3-step visual guide plus a Relaxed / Standard pace toggle Pace modes: Relaxed and Standard differ throughout the entire game, not just at the start: Relaxed starts with longer truck patience timers and applies smaller wave-to-wave timer reductions (slower decay), while Standard starts with tighter timers and steeper timer reductions as waves advance
## Platform and structure
Platform: Single-file client-side web app (index.html containing HTML, CSS, and vanilla JavaScript) deployed on GitHub Pages with no external backend. High scores store locally in localStorage.
Repository vs. published site: index.html is the published site; spec.md, AGENTS.md, prompts.md, and README.md remain in the GitHub repository for documentation, prompt logging, and grading.
Responsive layout & input modes: Designed for desktop, tablet, and mobile viewports (down to 360px wide) using mouse drag-and-drop, touch tap-to-place, and keyboard navigation:
Keyboard workflow: Press Tab / Shift+Tab (or arrow keys within a group) to move focus across yard bundle buttons, truck slots, loaded bundle chips, Clear Truck, and Ship Truck. Press Enter or Space on a bundle to select/place it into the active truck, press Enter or Space on a loaded bundle chip inside a truck to remove that bundle, press Enter or Space on a truck slot to make it active, and press Enter or Space on Ship Truck to submit the active truck.
Accessibility: The interface must include visible keyboard focus indicators, a visible mute control, reduced-motion behavior that removes nonessential movement, and text/ARIA status announcements for score, HP, active-truck changes, shipments, and timeouts. Touch controls must provide at least 44 px by 44 px targets.
Pacing: Relaxed and Standard are title-screen choices only. The selected mode persists for the entire run and resets to no active run when returning to the title.
## Inputs
Bundle types, units & stock: Infinite stock of standard bundles per material (cannot be split; multiple bundles can be combined in one truck):
2x4 Lumber (ft): 10 ft, 8 ft, 4 ft, 2 ft, 1 ft
Concrete (bags): 50 bags, 20 bags, 10 bags, 5 bags, 1 bag
Steel Rebar (ft): 20 ft, 10 ft, 5 ft, 2 ft, 1 ft
Truck queue, active selection & mixed materials: Up to 3 trucks can wait in the bay at once. Each truck displays its own distinct order ticket (material type, target quantity, unit) and individual patience bar. New trucks arrive on a wave-based spawn timer when fewer than 3 trucks are waiting; if a truck's patience hits zero, it leaves angry and deals timeout damage. Clicking/tapping a truck makes it the active truck (if no truck is explicitly selected yet, the oldest waiting truck defaults to active; if that active truck leaves on timeout, selection moves to the next waiting truck, or none if the bay is empty). Other waiting trucks continue counting down their patience timers while one truck is active. A truck can hold mixed materials if the player drops them in, and any bundle whose material does not match that truck's order counts as a wrong-material error (excluded from the target material's loaded sum and penalized separately).
The first truck spawns immediately when Start or Play Again begins a run. The spawn timer starts after that truck appears and resets after each successful spawn. If the bay is full when the timer expires, the timer waits and retries at the next spawn interval. Spawn timers pause with the game. When no truck is explicitly selected, the oldest waiting truck is active. After a successful shipment or timeout, the oldest remaining waiting truck becomes active.
Shipping, clearing & recovery: Clicking/tapping a loaded bundle inside a truck removes that single bundle; Clear Truck removes all bundles from the active truck. Clicking Ship Truck evaluates the active truck's load against its order:
Exact match: Truck departs happy, score increases, and the next waiting truck (if any) becomes active.
Empty, short, overfilled, or wrong-material load: Life bar takes damage per the calculation rules; the player can remove/add bundles or click Clear Truck and re-ship as long as the truck's patience timer has not expired and life remains above 0.
Repeated bad submissions: A bad ship attempt starts a 500 ms Ship Truck input cooldown, but it does not remove or replace the truck. A repeated submission may deal damage again only after the cooldown and only if the load or truck state has changed since the previous accepted bad submission.
Game state controls:
Start: Begins a new run (0 score, 100 HP, Wave 1), spawns the first truck, and starts timers.
Pause / Resume: Freezes truck arrival timers, truck patience timers, and active animations while preserving current loads and HP until resumed.
Restart: Resets score (0), life (100 HP), Wave 1, waiting trucks, and timers back to initial game start while keeping saved high scores in localStorage.
## Calculations
**Order generation (always solvable):** Each order picks one material, then adds up 2 + floor((Wave - 1) / 2) randomly chosen bundles of that material (max 6). The bundle combination is rerolled when its sum exceeds the wave target cap. The sum is the Target, so every order can be built exactly. Target caps increase with waves to keep mental addition readable:

| Wave | Lumber (ft) | Concrete (bags) | Rebar (ft) |
|---|---:|---:|---:|
| 1-3 | 30 ft | 150 bags | 40 ft |
| 4-6 | 60 ft | 300 bags | 80 ft |
| 7-9 | 60 ft | 300 bags | 120 ft |
| 10+ | 60 ft | 300 bags | 120 ft |

**Loaded quantity:** Loaded = sum of bundle sizes in the truck that match the order's material. Wrong-material bundles are not counted in Loaded.

**Exact match:** Loaded == Target AND zero wrong-material bundles.

**Error %:** Error % = |Loaded - Target| / Target x 100. An empty truck is 100% error.

**Damage per Ship Truck click (HP, 0-100 scale):**

| Condition | Damage |
|---|---|
| Error = 0% | 0 HP |
| 0% < Error <= 10% | 10 HP |
| 10% < Error <= 25% | 20 HP |
| Error > 25% | 35 HP |
| Each wrong-material bundle | +15 HP |
| Truck patience hits 0 (timeout) | 30 HP |

Total damage = quantity damage + wrong-material damage. Damage applies on every Ship Truck click on a bad load. HP is clamped between 0 and 100. The game ends when HP <= 0.

**Score:** Points per exact order = (100 + 5 x floor(seconds of patience left)) x streak multiplier, rounded down to the nearest whole point. The streak multiplier uses the streak from before the successful order: min(1 + 0.1 x streak, 2.0). The streak then goes up 1 per exact order and resets to 0 on any bad ship or timeout. Patience seconds are clamped at zero when calculating points.

**Waves and difficulty:** Wave = floor(orders completed / 3) + 1.

| Setting | Relaxed | Standard |
|---|---|---|
| Starting patience | 40 s | 30 s |
| Patience reduction per wave | 5% | 10% |
| Patience floor | 20 s | 12 s |
| Starting truck spawn interval | 18 s | 12 s |
| Spawn interval floor | 8 s | 5 s |

Patience = max(floor, start x (1 - reduction)^(Wave - 1)). Spawn interval uses the same formula with its own values.

**Accuracy %:** Exact orders / (accepted bad submissions + exact shipments + timeouts) x 100.
Every accepted bad submission, timeout, and exact shipment counts once toward this calculation. Results are rounded to a whole percentage for display.

**High score:** If final score > saved high score, save it to localStorage. The storage key is `constr-crush-high-score`. Persist the value as a decimal integer string. If localStorage is unavailable, contains invalid data, or contains a negative/non-integer value, treat the saved high score as 0 and use in-memory session storage; remove or replace invalid stored data when possible. The in-memory fallback lasts only for the current page session.
## Outputs
- **Life bar:** Green at 60-100 HP, yellow at 30-59 HP, red below 30 HP. It animates smoothly when HP changes. The pulse speeds up as HP drops: no pulse above 60 HP, 1.0-second pulse in yellow, and 0.5-second pulse in red.
- **Truck patience bar:** Each truck's bar shrinks as time runs out and changes green to yellow to red.
- **Correct order:** Truck bounces happily, a green checkmark appears, and a "+points" pop-up floats up as the truck drives away.
- **Wrong order or timeout:** The contractor shakes, the screen flashes red, a "-HP" number pops up, and (on timeout) the truck drives off angry.
- **HUD:** Score, high score, wave, streak/multiplier, orders completed, life bar, and each truck's order ticket (material, target, unit).
- **Running total:** The active truck shows "Loaded: X of Target Y (unit)" and updates as bundles are added or removed.
- **Game over summary:** Final score, high score, orders filled, accuracy %, and a "worst mistake" line. Worst mistake is the largest quantity Error % from an accepted bad ship attempt or timeout; an empty truck is 100% error for this statistic.
- **Sound (optional):** Short effects (honk, ding) generated in code. No audio files.
- **Animation timing:** Feedback animations must last no more than 1 second. The UI may use shorter durations for responsiveness and must disable nonessential motion when reduced-motion mode is enabled.
## Screens
**Title screen:** Cartoony yard background with the title centered, followed by a smaller subtitle centered directly underneath it. The title and subtitle use red text and a heavy block font. The title screen includes a 3-step visual "How to Play," Relaxed / Standard pace toggle, high score, and a Start Shift button. Pace can be changed only on the title screen; it cannot be changed during gameplay or from the pause overlay.
2. **Gameplay screen:** Top: life bar, score, wave, streak. Middle: loading bay with up to 3 trucks, each with an order ticket and patience bar. Bottom: material yard with color-coded bundle stacks (Lumber, Concrete, Steel). Controls: Clear Truck, Ship Truck, Pause. Each truck should occupy approximately 12.5% of the gameplay viewport width and enough vertical space to remain readable, so three trucks fit comfortably across the loading bay.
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
## Team workflow
All implementation changes begin from this specification. The implementation owner changes only `index.html` for game code and updates the specification or documentation when behavior intentionally changes. After each implementation or documentation request, the prompt owner adds a dated entry to `prompts.md` containing their Git username, request, changes, and validation result. Documentation is committed and pushed after successful validation.

## Validation plan
- Verify each bundle and material target uses the documented fixed US customary unit.
- Verify every generated order is solvable from the selected material's available bundles and within its wave target cap.
- Verify exact, short, overfilled, empty, and wrong-material shipments apply the documented damage.
- Verify patience timeout, spawn, pause, resume, restart, and active-truck-selection rules.
- Verify scoring, streak multipliers, wave advancement, accuracy, worst-mistake, and high-score calculations at boundary values.
- Verify both pace modes, title-only pace selection, local-storage fallback, and invalid saved-data handling.
- Run desktop, tablet, mobile 360 px, keyboard-only, touch, and reduced-motion checks.
- Verify the title layout, 44 px touch targets, truck bay sizing, 1-second maximum animation durations, and focus announcements.

## Design review
- The design prioritizes quick readable decisions: only three materials, fixed bundle sizes, three waiting trucks, and capped targets.
- The title, HUD, truck queue, yard, and result feedback should remain visually distinct and uncluttered on a 360 px-wide screen.
- Before release, review the pace balance, repeated bad-submission damage, score progression, and local-storage failure behavior with manual playtests.