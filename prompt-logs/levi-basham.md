# Levi Basham's Prompt Log

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** If the user says a prompt to you, will it be recorded under their name in `prompts.md`?
- **Changed:** Recorded this prompt-log question and explained the repository workflow.
- **Worked:** Yes; future prompts are recorded under the Git user's name.

- **Entered by:** Levi Basham
- **Asked:** Read `spec.md` and review the design without writing code, point out problems, and suggest improvements.
- **Changed:** No game code. Reviewed the full specification for design problems and improvement opportunities; recorded this request.
- **Worked:** Yes; design review findings are provided in the response.

- **Entered by:** Levi Basham
- **Asked:** Make the suggested specification changes, including largest-percentage-worst-mistake, title-only pace selection, the centered red block title and subtitle, truck sizing, animation limits, and wave target caps.
- **Changed:** Updated `spec.md` with clarified scoring, spawn, truck selection, repeated-submission, target-generation, storage, accessibility, layout, animation, team workflow, validation, and design-review rules. No game code changed.
- **Worked:** Yes; specification validation and the Git diff check passed before commit.

- **Entered by:** Levi Basham
- **Asked:** Read `spec.md` again and identify any remaining problems or suggested improvements without writing code.
- **Changed:** No game code or specification text changed. Reviewed the specification for remaining ambiguity and implementation risks; recorded this request.
- **Worked:** Yes; design-review findings are provided in the response.

- **Entered by:** Levi Basham
- **Asked:** Which opinions were needed for the remaining specification changes?
- **Changed:** No game code or specification text changed. Recorded the requested decision categories and the user's preferred behaviors.
- **Worked:** Yes; design decisions were collected for the repeat-signature, timeout, mobile-truck, game-over, cooldown, sound, spawn, and pause rules.

- **Entered by:** Levi Basham
- **Asked:** Review the validation plan, make necessary changes, resolve any needed opinions, and add extra cases.
- **Changed:** Updated `spec.md` with explicit repeated-submission signatures, pause behavior, timeout error calculation, required generated sound and mute behavior, mobile truck stacking, final lethal animation limits, and validation cases V18-V25. No game code changed.
- **Worked:** Yes; specification and validation-plan changes passed the Git diff check before commit.

- **Entered by:** Levi Basham
- **Asked:** Check whether every Calculation and Output item has a test and whether blank, zero, negative, and huge-input edge cases are covered.
- **Changed:** No specification or game-code text changed. Audited the `Calculations` and `Outputs` sections against validation cases V1-V25 and recorded this review request.
- **Worked:** Yes; the coverage audit findings are provided in the response.

- **Entered by:** Levi Basham
- **Asked:** Whether changes are needed after the Calculations and Outputs coverage audit.
- **Changed:** No specification or game-code text changed. Recorded that validation-plan additions are recommended to close edge-case gaps.
- **Worked:** Yes; the change recommendation is provided in the response.

- **Entered by:** Levi Basham
- **Asked:** Add the missing calculation/output edge-case validation and ask for an opinion if needed.
- **Changed:** Updated `spec.md` to define zero-event accuracy, valid numeric fixture rules, patience-bar color thresholds, exact life-bar pulse boundaries, expanded high-score invalid-data coverage, and validation cases V26-V28 for life/HP limits, patience colors, and blank/zero/negative/huge values. No game code changed.
- **Worked:** Yes; spec consistency and diff checks passed before commit.

- **Entered by:** Levi Basham
- **Asked:** Commit the current specification changes with the message `Levi Spec` and push them to GitHub.
- **Changed:** Preserved the pending team responsibilities/workflow update in `spec.md` and recorded this commit request.
- **Worked:** Yes; documentation diff checks passed before commit and push.

## 2026-12-03 16:32:17 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  lets go ahead and make a prompt log for my prompts in specific under the prompt-logs called levi-basham.md like the other ones in there. only log my prompts in there and copy the prompts that are currently in prompts.md with my name on it into the levi-basham.md part until now.
  ```
- **Summary:** Created this Levi-only prompt log with all ten historical entries attributed to Levi Basham in `prompts.md`, and recorded this request.
- **Files changed:** `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Yes; the historical entries and this request are recorded in the member log.

## 2026-12-03 16:34:58 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  perfect, now stop recording my entries in prompt.md, just record it in levi-basham.md
  ```
- **Summary:** Requested that future prompts be recorded only in this member log, not the shared historical log.
- **Files changed:** `prompt-logs/levi-basham.md`.
- **Worked:** Yes; the request is recorded in this member log.

## 2026-12-03 16:38:01 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  run the validation cases for the app we have built as of now
  ```
- **Summary:** Ran the embedded validator and browser checks against the current app. Found a reproducible V19 patience-expiry race; no app code was changed.
- **Files changed:** `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Partially. All 29 embedded checks passed and multiple browser cases passed, but V19 failed: a same-timestamp Ship click after timeout damages the newly active truck. Several physical-device and extended-duration cases remain unverified.

## 2026-12-03 16:45:25 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  be sure that when you commit things from my prompts that Levi is included in the message of what was done
  ```
- **Summary:** Added a repository rule requiring commit subjects for work from Levi Basham's prompts to include `Levi` and describe the change.
- **Files changed:** `AGENTS.md`; `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Yes; the commit-message convention is documented for future work.

## 2026-12-03 16:49:52 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  when the correct amount of material is loaded in a truck/order give the score and let the order move off screen for the next one
  ```
- **Summary:** Changed exact orders to score and depart automatically when the matching load is complete, with the next waiting truck selected. Incorrect loads still require submission; removing wrong material can complete an exact load.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Yes; all 31 embedded checks passed. Browser checks confirmed automatic scoring/departure and next-truck selection, and that wrong-material loads wait until corrected.

## 2026-12-03 17:24:52 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  does the patience go down? if so, by how much?
  do trucks ever have more than one material on their order at a time?
  why does the screen go to the top everytime you put a material in the order?
  when you finish the last order on the screen, the space where the truck is should remain open.
  start the game with a shorter patience time. make the order more complicated as waves go on. also make the patience shorter faster as the waves go.
  ```
- **Summary:** Shortened starting patience, increased wave-based patience decay, added multi-material orders from later waves, fixed focus-related scrolling, kept a completed bay slot open for a full spawn interval, and fixed same-tick timeout inputs.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Yes; all 33 embedded checks passed. Browser checks verified multi-material order display/loading, automatic scoring/departure and spawn reset, scroll preservation, the timeout race guard, and the 360 px mobile layout. Physical-device, long-session, and assistive-technology cases remain unverified.

## 2026-12-03 18:01:12 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  when the game starts, start it off with 3 trucks, then continue as normal. the start is too slow
  ```
- **Summary:** Changed new runs, restarts, and Play Again to fill all three truck bays immediately, then continue using the existing wave-based spawn interval.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Yes; all 34 embedded checks passed. Browser checks confirmed three trucks start with full patience timers, the spawn interval remains unchanged, and a full bay does not receive a fourth truck.

## 2026-12-03 18:05:24 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  dont restart the new truck timer when an order gets completed
  ```
- **Summary:** Kept the existing spawn countdown unchanged when an exact order completes and updated the specification and validation check.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`; `prompts.md`.
- **Worked:** Yes; all 34 embedded checks passed. Browser validation confirmed an exact shipment preserves the remaining 3210 ms on the spawn countdown.

## 2026-12-03 18:40:46 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  when there are no more trucks/orders to fill cut the new truck timer in half so the next truck appears fasater.
  when a bundle in placed in an order allow for the user to click and drag it out to remove it, whether the bundle be correct or not. also if the bundle is not placed in the proper location use an animation to slide it back to where the bundle came from as if it were returning to the stock pile.
  also include an similar amount of wood, steel, and concrete options throughout the waves, though keep the kind orders materials random.
  put the score, life, wave and next truck timer in their own box directly above the order section so the user can see it easier.
  Add and animation when the user makes it to the next wave. make the number go 4x as big in gold font and shrink for 3 second returning to it's normal black font
  when a new highscore is reached make a confetti explosion around the high score value that lasts 3 seconds.
  ```
- **Summary:** Halved the remaining spawn countdown when the bay empties; added drag-to-stock removal for loaded bundles and slide-back feedback for invalid drops; retained uniform random material selection; moved the key run stats into a dedicated order-overview box; added the 3-second wave-up and new-high-score confetti animations.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`.
- **Worked:** Yes; all 37 embedded checks passed. Browser checks confirmed correct and wrong bundle removal, invalid-drop return animation, the mobile HUD layout, empty-bay countdown halving, wave animation timing, and high-score confetti duration.

## 2026-12-03 18:46:53 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  remove the red text in the bundle drop spot.
  swtich the spot of the new truck timer with the wave counter, and give the next truck timer a bar like the patience one has for the orders.
  get rid of the Active and Select words on the orders, keep the function, the selection should be intuitive based on the blue and yellow colors.
  get rid of the text below the patience timer "Loaded: ....."
  ```
- **Summary:** Removed the red wrong-material count and loaded-total line from each truck card, removed the visible Active/Select button suffixes while preserving selection styling and accessibility state, swapped the wave and next-truck positions, and added a patience-style spawn countdown bar with accessible remaining-time text.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`.
- **Worked:** Yes; all 37 embedded checks passed. Browser checks confirmed the HUD order, synchronized timer text/bar progression, blue/yellow selection with `aria-pressed`, absence of removed text, and no horizontal overflow at 360 px.

## 2026-12-03 21:03:36 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  get rid of the clear truck and ship truck buttons on the bottom. they do nothing now.
  get rid of the text that generates above the white box that contains the highscore and such. the text above that box and below the selected pace wording should be gone.
  also change out selected pace for game mode.
  Make another pace that is called rush hour. make it faster than standard by reducing start time and reducing patience timer and new truck timer. if there are more than 3 trucks that end up getting lined up, allow them to stack up off screen and slide in.
  get rid of the Truck 1 of 3 thing on top and instead put names of males on them. for example John, Bill, or Bob.
  put mute sound and return to title and restart only available when you pause the game. put it in the pause menu.
  as the patience bar goes down, make the beige background color of the order go more and more red until it bursts into pieces
  ```
- **Clarification:** Patience for queued trucks starts when they become visible.
- **Summary:** Removed obsolete in-game controls and extra visible status copy, renamed Selected pace to Game mode, added Rush Hour pacing, unbounded off-screen truck queueing, named trucks, pause-only run controls, and red ticket urgency with timeout bursts. Updated the specification and kept live announcements accessible while visually hiding them.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`.
- **Worked:** Yes; all 40 embedded checks passed. Browser checks verified the three named Rush Hour trucks and timers, queued arrivals, pause controls, hidden status presentation, ticket timeout bursts, and the 360 px layout.

## 2026-12-03 21:38:03 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  get rid of the instructions at the bottom of the game play page.
  add a button on starting menu to show the instructions
  ```
- **Summary:** Removed the gameplay-bottom instruction paragraph and moved its loading, removal, and keyboard guidance into a title-screen instructions panel controlled by an accessible Show/Hide button. Updated the guide and validation case V33.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`.
- **Worked:** Yes; all 40 embedded checks passed. Browser checks verified the panel starts hidden, toggles with click and keyboard while keeping `aria-expanded` synchronized, and is absent from gameplay.

## 2026-12-03 21:39:48 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  also center the names of the people on the orders
  ```
- **Summary:** Centered the named-truck selection labels and updated the specification.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`.
- **Worked:** Yes; browser validation confirmed centered text alignment for the named-truck buttons.

## 2026-12-03 21:41:09 -07:00
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  put the show instructions button in the bottom right of the main menu page and in the pause menu
  dont forget to add Levi to the commit
  ```
- **Summary:** Positioned the title-menu instructions button at the bottom-right, added an instructions button to the pause menu, and made both open the same dialog. Updated the specification and validation case V33.
- **Files changed:** `index.html`; `spec.md`; `prompt-logs/levi-basham.md`.
- **Worked:** Yes; all 40 embedded checks passed. Browser checks verified both buttons open/close the dialog, the title button's bottom-right alignment, and the paused timer remains unchanged while instructions are open.

## 2026-12-04
- **Entered by:** Levi Basham
- **Verbatim prompt:**
  ```
  The README.md at the top of the repository should have:
  - What the app does and who it is for
  - How to use it, with at least two screenshots
  - How to run it: the GitHub Pages address, or the packages to install and the command to start it
  - A report of how each team member contributed (use the Repsonsibliites under the Team workflow part in the spec.md and look at the different prompt-logs and summarize what each person did (jake, johnny, and levi))
  - Links to any outside resources and data sources you used
  write it out in the README.md, making each bullet point a section
  ask me any questions if you need my opinions or any more information
  ```
- **Summary:** Replaced the placeholder README with purpose, usage, screenshots, run, contribution, and resources sections; added title and gameplay screenshot files.
- **Files changed:** `README.md`; `prompts.md`; `prompt-logs/levi-basham.md`; `screenshots/title-screen.png`; `screenshots/gameplay-screen.png`.
- **Worked:** Yes; documentation is complete, both screenshots exist, `git diff --check` passed, and all 40 embedded app validation checks passed.
