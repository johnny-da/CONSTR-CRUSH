# Jake Fuller's Prompt Log

## 2026-12-02 21:41:46.693 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Read AGENTS.md. Confirm it tells you to log my prompts in prompt-logs/ under my own file, named from git config user.name. Create prompt-logs/jake-fuller.md if it doesn't exist, using the same entry format as prompt-logs/johnny-anderson.md (date and time, verbatim prompt, summary, files changed). Don't change any game code.
  ```
- **Summary:** Read `AGENTS.md` and Johnny Anderson's prompt log format; created this member log. No game code changed.
- **Files changed:** `prompt-logs/jake-fuller.md` (created).
- **Worked:** Yes; the requested prompt and summary are recorded. `git diff --check` passes. This documentation-only change does not affect gameplay, so browser validation was not rerun.

## 2026-12-03 07:19:39.799 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Checked the working tree and found no tracked project changes pending; only `.DS_Store` was untracked. No project changes were available to commit or push.
- **Files changed:** `prompt-logs/jake-fuller.md` (appended this entry).
- **Worked:** The absence of pending project changes was confirmed. This prompt-log update is the only new change; it is documentation-only, so game/browser validation was not rerun.

## 2026-12-03 07:20:39.799 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Implement Stage 3 only, as described in the Build stages section of spec.md. Follow spec.md and AGENTS.md. Don't start Stage 4, 5, or 6. Keep the damage, error %, and wrong-material logic in clearly named functions so they can be tested.
  ```
- **Summary:** Implemented shipment evaluation, score and streak updates, HP damage/clamping, bad-submission cooldown/signatures, wave and event statistics, a gameplay HUD, and `window.runSpecValidation()` in `index.html`. No Stage 4–6 features were added.
- **Files changed:** `index.html`.
- **Worked:** Browser interaction checks for V1–V7 were performed. The last completed deterministic run passed 16/16 checks; a later run after adding the controlled multi-wave order check was interrupted. The deterministic fixture's wave/material cap arithmetic and `git diff --check` were verified; the current full validator result remains unconfirmed.

## 2026-12-03 08:45:03.669 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Prepared the Stage 3 implementation and its prompt-log record for commit and push.
- **Files changed:** `index.html`; `prompt-logs/jake-fuller.md`.
- **Worked:** `git diff --check` passed. The browser interaction checks and prior 16-check validator result are recorded above; the latest full validator run remains unconfirmed.

## 2026-12-03 08:50:54.442 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Pull the latest changes from GitHub first and summarize what changed. Then implement Stage 4 only, as described in the Build stages section of spec.md. Follow spec.md and AGENTS.md. Don't start Stage 5 or 6. Keep the timer, spawn, and patience logic in clearly named functions so they can be tested.
  ```
- **Summary:** Pulled `origin/main` (already up to date), implemented Stage 4 timers, wave-based truck spawning, patience timeouts, three-truck queue limits and retries, active-truck fallback, Pause/Resume, and Restart. Added deterministic timer checks and updated the Stage 4 restart and per-member prompt-log guidance. No Stage 5 or 6 features were started.
- **Files changed:** `AGENTS.md`; `index.html`; `spec.md`; `prompt-logs/jake-fuller.md`.
- **Worked:** Yes. Embedded JavaScript parsed successfully; `window.runSpecValidation()` passed 22/22 checks, including active and non-active timeouts, in a simulated DOM runtime. UI simulation passed immediate start, pause/resume timer freezing, fractional-clock exact shipment, and restart checks. Integrated-browser attachment timed out, so visual/manual browser checks remain unverified. `git diff --check` passed.

## 2026-12-03 11:06:04.104 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Fix only the V28 failure: a negative patience value must be rejected and must not change state, cause a timeout, or reduce HP. Don't change anything else and don't start Stage 5. Then rerun the V28 fixtures and show expected vs. actual.
  ```
- **Summary:** Added an upfront timer-state validation that rejects non-finite or negative truck patience before any run state can advance. Added a deterministic regression case that places a negative patience value after a valid truck and confirms the entire state remains unchanged. No Stage 5 work was started.
- **Files changed:** `index.html`; `prompt-logs/jake-fuller.md`.
- **Worked:** Yes. `window.runSpecValidation()` passed 23/23 checks. The V28 fixtures matched expected outcomes, including negative patience rejection with unchanged run time, spawn timer, truck patience, timeout count, and HP. `git diff --check` passed.

## 2026-12-03 11:08:10.148 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Confirmed the V28 fix was already committed and pushed as `1ff65ad`; no source changes were pending. The only pre-existing untracked file was `.DS_Store`.
- **Files changed:** `prompt-logs/jake-fuller.md`.
- **Worked:** The prior implementation commit was already present on `origin/main`. This request's prompt-log entry is being committed and pushed separately; `.DS_Store` remains untouched.

## 2026-12-03 11:20:19 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Pull the latest changes from GitHub first and summarize what changed. Then implement Stage 5 only, as described in the Build stages section of spec.md. Follow spec.md and AGENTS.md. Don't start Stage 6. Keep the high score, life bar, and game-over logic in clearly named functions so they can be tested.
  ```
- **Summary:** Pulled `origin/main` (already up to date) and implemented Stage 5 game-over summaries and navigation, local high-score persistence with in-memory fallback, an animated life bar, truck/contractor feedback, generated sound with mute controls, and reduced-motion behavior. Expanded the deterministic checks; Stage 6 was not started.
- **Files changed:** `index.html`; `prompt-logs/jake-fuller.md`.
- **Worked:** Yes. `window.runSpecValidation()` passed 29/29 checks in a local JavaScript runtime. Simulated lethal shipment and timeout flows, high-score persistence, event locking, summary rendering, and Back to Title passed; HTML IDs were unique and `git diff --check` passed. Integrated browser visual/accessibility checks remain unverified because the shared browser connection timed out.

## 2026-12-03 11:30:12 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Confirmed the Stage 5 implementation was already committed and pushed as `e77b5b3`; no source changes were pending. Recorded this commit/push request in the per-member prompt log.
- **Files changed:** `prompt-logs/jake-fuller.md`.
- **Worked:** The requested Stage 5 code was already on `origin/main`; this request only adds its prompt-log entry. The pre-existing untracked `.DS_Store` remains untouched.

## 2026-12-03 12:19:18 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Add a short validation results note to spec.md listing which cases failed during the build and how they were fixed. Don't change anything else.
  ```
- **Summary:** Added a short build-validation note to `spec.md` documenting the confirmed V28 negative-patience failure and its fix. No application code was changed.
- **Files changed:** `spec.md`; `prompt-logs/jake-fuller.md`.
- **Worked:** Yes. The recorded V28 fix rejects invalid patience before timer state can advance and has a regression check for unchanged state after rejection.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  What is my `git config user.name` and `user.email`
  ```
- **Summary:** Reported the repository/global Git identity configuration available in the project environment.
- **Files changed:** None.
- **Worked:** The prompt was answered without changing project files.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Set my git config globally: jakefuller-27 and user.email "fuller27@byu.edu." Then show me the values to confirm.
  ```
- **Summary:** Set and confirmed the initial global Git username and email values.
- **Files changed:** None.
- **Worked:** The global Git configuration was updated and confirmed.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  spec.md is read-only in my editor. Check the file permissions and where this repository is located, and tell me why it can't be edited. Don't change anything until I approve.
  ```
- **Summary:** Checked the `spec.md` attachment location and filesystem permissions and explained that editor presentation as a read-only attachment was the likely cause.
- **Files changed:** None.
- **Worked:** No files were changed; the read-only diagnosis was reported.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Committed and pushed the calculation-rules specification changes.
- **Files changed:** `spec.md`.
- **Worked:** The commit was pushed to `main` as `1bb3deb`.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Committed and pushed the game-feedback and HUD specification changes.
- **Files changed:** `spec.md`.
- **Worked:** The commit was pushed to `main` as `7e48db7`.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Committed and pushed the game-screen specification changes.
- **Files changed:** `spec.md`.
- **Worked:** The commit was pushed to `main` as `afdf356`.

## 2026-12-01 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Committed and pushed the out-of-scope specification changes.
- **Files changed:** `spec.md`.
- **Worked:** The commit was pushed to `main` as `453659a`.

## 2026-12-02 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Pull the latest changes from GitHub and summarize what my teammates changed since my last session.
  ```
- **Summary:** Pulled `main` and summarized teammate specification, prompt-log, and Stage 1/2 implementation changes.
- **Files changed:** None.
- **Worked:** The repository was already up to date and a summary of teammate changes was provided.

## 2026-12-02 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Where are our six app stages documented? List every stage by number and name, mark which are already implemented in index.html, and tell me which one is the last. Don't change anything.
  ```
- **Summary:** Located the six build stages in `spec.md`, identified implemented and unimplemented stages, and identified Stage 6 as last.
- **Files changed:** None.
- **Worked:** The stage list and implementation status were reported without changing files.

## 2026-12-02 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Set my git config globally: user.name "Jake Fuller" and user.email "fuller27@byu.edu". Then show me both values to confirm. Don't change any files.
  ```
- **Summary:** Set the final global Git username and email values and confirmed both.
- **Files changed:** None.
- **Worked:** The global identity was set as `Jake Fuller` and `fuller27@byu.edu`; no project files changed.

## 2026-12-03 07:39:11 -06:00 (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Run the deterministic validator and the validation cases in spec.md. Show me each expected vs. actual result. Don't change anything.
  ```
- **Summary:** Ran the Stage 3 validator and manual V1-V7 checks and reported expected versus actual results.
- **Files changed:** None.
- **Worked:** The completed browser checks passed V1, V3, V4, V5, V6, and V7; V2 was partial, and no files were changed.

## 2026-12-03 time not recorded (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  You mentioned cooldown and signatures in Stage 3. Where are those in the Build stages section of spec.md, and what do they do? Don't change anything.
  ```
- **Summary:** Explained the cooldown and repeated-submission signature rules and their locations in `spec.md`.
- **Files changed:** None.
- **Worked:** The requested documentation explanation was provided; no files changed.

## 2026-12-03 10:39:14 -06:00 (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Run the deterministic validator and the validation cases in spec.md. Show me each expected vs. actual result. Don't change anything.
  ```
- **Summary:** Ran the Stage 4 deterministic validator and representative V1-V28 fixtures and reported expected versus actual results.
- **Files changed:** None.
- **Worked:** The deterministic runtime reported 22/22 checks passing; browser/device visual checks remained unverified.

## 2026-12-03 11:28:27 -06:00 (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Run the deterministic validator and the validation cases in spec.md. Show me each expected vs. actual result. Don't change anything.
  ```
- **Summary:** Ran the Stage 5 deterministic validator and all V1-V28 validation cases and reported expected versus actual results.
- **Files changed:** None.
- **Worked:** The local runtime reported 29/29 checks passing; browser/device validation could not be observed because the shared browser connection timed out.

## 2026-12-03 09:00:09 -06:00 (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Pull the latest changes from GitHub first and summarize what changed. Then implement Stage 4 only, as described in the Build stages section of spec.md. Follow spec.md and AGENTS.md. Don't start Stage 5 or 6. Keep the timer, spawn, and patience logic in clearly named functions so they can be tested.
  ```
- **Summary:** Pulled the latest repository state and implemented the Stage 4 timed truck queue and run controls.
- **Files changed:** `AGENTS.md`; `index.html`; `spec.md`; `prompt-logs/jake-fuller.md`.
- **Worked:** Implemented and validated the Stage 4 timer, spawn, patience, pause, resume, restart, and retry behavior without starting Stage 5 or 6.

## 2026-12-03 12:26:47 -06:00 (late-added)
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Add the missing prompts to prompt-logs/jake-fuller.md, in the same format as my existing entries (date and time, verbatim prompt, summary, files changed). Include every prompt from your audit list, plus the audit prompt itself. Use the exact prompt text and the real dates and times from the project history. If you don't know an exact time, write "time not recorded" instead of guessing. Mark these as late-added entries. Don't change any other file.
  ```
- **Summary:** Added the prompts identified by the project-history audit to Jake's prompt log, including the audit prompt itself, marked as late-added entries.
- **Files changed:** `prompt-logs/jake-fuller.md`.
- **Worked:** The audit entries were appended to the requested prompt log; no other files were changed.

## 2026-12-03 12:29:45.188 -06:00
- **Entered by:** Jake Fuller
- **Verbatim prompt:**
  ```
  Commit these changes and push them to GitHub.
  ```
- **Summary:** Recorded this commit/push request and prepared the missing-prompt audit changes for commit.
- **Files changed:** `prompt-logs/jake-fuller.md`.
- **Worked:** Yes. The prompt-log audit changes passed the Git diff check and are ready to commit and push.
