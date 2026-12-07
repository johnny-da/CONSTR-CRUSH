# Prompt Log

## 2026-11-30
- **Entered by:** Johnny Anderson
- **Asked:** Read `spec.md` and review the design without writing code; analyze only purpose, users, platform and structure, and inputs, and give problems and suggestions.
- **Changed:** No game code. Reviewed the requested design areas; recorded this request.
- **Worked:** Yes; review findings are provided in the response.
- **Asked:** Re-read `spec.md` and review only purpose, users, platform and structure, and inputs; identify problems and suggest improvements without writing code.
- **Changed:** No game code. Reviewed the updated design in the requested areas; recorded this request.
- **Worked:** Yes; updated review findings are provided in the response.
- **Asked:** Commit the updated `spec.md` and push it to GitHub.
- **Changed:** Prepared the specification and this prompt log for a documentation commit.
- **Worked:** Yes; the documentation changes were committed and pushed.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** If the user says a prompt to you, will it be recorded under their name in `prompts.md`?
- **Changed:** Recorded this prompt-log question and explained the repository workflow.
- **Worked:** Yes; future prompts are recorded under the Git user's name.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Read `spec.md` and review the design without writing code, point out problems, and suggest improvements.
- **Changed:** No game code. Reviewed the full specification for design problems and improvement opportunities; recorded this request.
- **Worked:** Yes; design review findings are provided in the response.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Make the suggested specification changes, including largest-percentage-worst-mistake, title-only pace selection, the centered red block title and subtitle, truck sizing, animation limits, and wave target caps.
- **Changed:** Updated `spec.md` with clarified scoring, spawn, truck selection, repeated-submission, target-generation, storage, accessibility, layout, animation, team workflow, validation, and design-review rules. No game code changed.
- **Worked:** Yes; specification validation and the Git diff check passed before commit.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Read `spec.md` again and identify any remaining problems or suggested improvements without writing code.
- **Changed:** No game code or specification text changed. Reviewed the specification for remaining ambiguity and implementation risks; recorded this request.
- **Worked:** Yes; design-review findings are provided in the response.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Which opinions were needed for the remaining specification changes?
- **Changed:** No game code or specification text changed. Recorded the requested decision categories and the user's preferred behaviors.
- **Worked:** Yes; design decisions were collected for the repeat-signature, timeout, mobile-truck, game-over, cooldown, sound, spawn, and pause rules.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Review the validation plan, make necessary changes, resolve any needed opinions, and add extra cases.
- **Changed:** Updated `spec.md` with explicit repeated-submission signatures, pause behavior, timeout error calculation, required generated sound and mute behavior, mobile truck stacking, final lethal animation limits, and validation cases V18-V25. No game code changed.
- **Worked:** Yes; specification and validation-plan changes passed the Git diff check before commit.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Check whether every Calculation and Output item has a test and whether blank, zero, negative, and huge-input edge cases are covered.
- **Changed:** No specification or game-code text changed. Audited the `Calculations` and `Outputs` sections against validation cases V1-V25 and recorded this review request.
- **Worked:** Yes; the coverage audit findings are provided in the response.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Whether changes are needed after the Calculations and Outputs coverage audit.
- **Changed:** No specification or game-code text changed. Recorded that validation-plan additions are recommended to close edge-case gaps.
- **Worked:** Yes; the change recommendation is provided in the response.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Add the missing calculation/output edge-case validation and ask for an opinion if needed.
- **Changed:** Updated `spec.md` to define zero-event accuracy, valid numeric fixture rules, patience-bar color thresholds, exact life-bar pulse boundaries, expanded high-score invalid-data coverage, and validation cases V26-V28 for life/HP limits, patience colors, and blank/zero/negative/huge values. No game code changed.
- **Worked:** Yes; spec consistency and diff checks passed before commit.

## 2026-12-01
- **Entered by:** Levi Basham
- **Asked:** Commit the current specification changes with the message `Levi Spec` and push them to GitHub.
- **Changed:** Preserved the pending team responsibilities/workflow update in `spec.md` and recorded this commit request.
- **Worked:** Yes; documentation diff checks passed before commit and push.

## 2026-12-02
- **Entered by:** Johnny Anderson
- **Asked:** Add a Build stages section to `spec.md` containing the six previously proposed stages.
- **Changed:** Added the six-stage plan to `spec.md` and recorded this request. No game code changed.
- **Worked:** Yes; verified the six stages and documentation diff.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** Shorten truck patience, make orders require more materials as waves advance, prevent the page from jumping after loading, and keep a vacated bay slot open after shipment.
- **Changed:** Updated `index.html` with faster wave-based patience decay, multi-material order generation and scoring, per-material order/load summaries, scroll-preserving focus, a full spawn interval after exact shipments, and protection from stale truck actions after timeouts. Updated `spec.md` and this prompt log.
- **Worked:** Yes; all 33 embedded checks passed, and browser checks confirmed the requested behaviors. Physical-device, long-session, and assistive-technology cases remain unverified.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** Start each run with three trucks instead of one, then continue the normal spawn process.
- **Changed:** Updated `index.html` to fill all three truck bays at run start and `spec.md` to document and validate the initial bay behavior.
- **Worked:** Yes; all 34 embedded checks passed, and browser checks confirmed the full initial bay and regular spawn interval.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** lets go ahead and make a prompt log for my prompts in specific under the prompt-logs called levi-basham.md like the other ones in there. only log my prompts in there and copy the prompts that are currently in prompts.md with my name on it into the levi-basham.md part until now.
- **Changed:** Created `prompt-logs/levi-basham.md` with the ten historical prompts attributed to Levi Basham and this request.
- **Worked:** Yes; the requested Levi-only prompt log was created and the request was recorded.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** perfect, now stop recording my entries in prompt.md, just record it in levi-basham.md
- **Changed:** Recorded the request in `prompt-logs/levi-basham.md`.
- **Worked:** Yes; the request is recorded in the member log.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** run the validation cases for the app we have built as of now
- **Changed:** Ran the embedded validator and browser checks; recorded results in `prompt-logs/levi-basham.md`. No app code changed.
- **Worked:** Partially. The 29 embedded checks passed; V19 failed on a same-timestamp Ship click after timeout, which damaged the newly active truck. Some physical-device and extended-duration cases remain unverified.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** be sure that when you commit things from my prompts that Levi is included in the message of what was done
- **Changed:** Added a rule to `AGENTS.md` requiring commit subjects for work from Levi Basham's prompts to include `Levi` and describe the change.
- **Worked:** Yes; the convention is documented for future commits.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** when the correct amount of material is loaded in a truck/order give the score and let the order move off screen for the next one
- **Changed:** Updated `index.html` to automatically score and ship exact loads, and updated `spec.md` to document the behavior and its validation cases.
- **Worked:** Yes; the 31 embedded checks passed and browser interactions confirmed automatic completion, next-truck selection, and no completion while wrong material remains loaded.

## 2026-12-03
- **Entered by:** Levi Basham
- **Asked:** Do not restart the new-truck timer when an order is completed.
- **Changed:** Updated `index.html` so exact shipments preserve the current spawn countdown and `spec.md` to document and validate it.
- **Worked:** Yes; all 34 embedded checks passed and browser validation confirmed the remaining spawn time was unchanged after an exact shipment.

## 2026-12-04
- **Entered by:** Levi Basham
- **Asked:** Write the top-level `README.md` with the app purpose and audience, usage instructions and at least two screenshots, run instructions, team contributions summarized from the responsibilities and prompt logs, and outside resources and data sources.
- **Changed:** Replaced the placeholder README with the requested documentation and added title-screen and gameplay screenshot files under `screenshots/`.
- **Worked:** Yes; the README includes all requested sections and both screenshots, `git diff --check` passed, and all 40 embedded app validation checks passed.

## 2026-12-07
- **Entered by:** Johnny Anderson
- **Asked:** Pull the latest changes from GitHub.
- **Changed:** Fast-forwarded the local main branch from GitHub and recorded this request. No game code changed.
- **Worked:** Yes; the pull succeeded and the embedded game validation checks passed. The full manual validation plan was not rerun.
