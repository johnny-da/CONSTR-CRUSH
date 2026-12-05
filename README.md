# Construction Crush

## What the app does

- Construction Crush is a fast-paced, cartoony browser game for construction management and civil engineering students and casual players.
- Load lumber, concrete, and steel rebar bundles into named contractor trucks before patience expires.
- Match exact material quantities, build streaks, advance through waves, preserve HP, and set a high score that lasts in the player's browser.
- The app uses fixed US customary units and runs entirely in the browser with no account or backend.

## How to use it

- Choose Relaxed, Standard, or Rush Hour on the title screen, then select **Start Shift**.
- Select a named truck, then select a material bundle or drag it into the truck bed. Exact loads ship automatically.
- Remove an incorrect or extra bundle by selecting its chip or dragging it back to the material yard.
- Use the Pause menu to resume, restart, mute sound, open instructions, or return to the title.
- Controls support mouse, touch, and keyboard: Tab or arrow keys move focus, and Enter or Space selects or removes bundles.

### Title screen

![Construction Crush title screen](screenshots/title-screen.png)

### Gameplay screen

![Construction Crush gameplay with named trucks and material yard](screenshots/gameplay-screen.png)

## How to run it

- Published GitHub Pages address: [https://johnny-da.github.io/CONSTR-CRUSH/](https://johnny-da.github.io/CONSTR-CRUSH/)
- The repository is a single-file app. To run it locally, open a terminal in the repository folder and run:

  ```bash
  python3 -m http.server 8000
  ```

- Then visit [http://localhost:8000/index.html](http://localhost:8000/index.html). No package installation is required.

## Team contributions

- **Johnny Anderson:** Owned the design-phase Purpose, Users, and Platform and structure responsibilities. Johnny implemented Stage 1's title screen and app shell and Stage 2's truck orders and loading interactions. His work added solvable orders, active-truck selection, bundle chips, drag-and-drop, tap-to-place, keyboard controls, invalid-drop recovery, and browser validation.
- **Jake Fuller:** Owned the design-phase Screens and visual design, Inputs, Calculations (game mechanics), Outputs, and Out of scope responsibilities. Jake implemented the shipment and scoring logic in Stage 3, timed spawning and patience behavior in Stage 4, and the complete Stage 5 experience. His work included HP and streak calculations, wave progression, pause and restart behavior, game-over and high-score persistence, life-bar feedback, sound and reduced-motion support, and deterministic validation.
- **Levi Basham:** Owned the design-phase Design review, Validation plan, and Team workflow responsibilities. Levi audited the specification and identified and resolved ambiguity around pacing, worst-mistake scoring, truck behavior, accessibility, and validation edge cases. His implementation prompts added exact-load completion, shorter and wave-scaled pacing, mixed-material orders, scroll-safe loading, automatic truck arrivals, empty-bay timing, removal/return interactions, HUD redesign, named trucks, Rush Hour, pause controls, instructions, and wave/high-score animations.

## Outside resources and data sources

- [CONSTR-CRUSH repository](https://github.com/johnny-da/CONSTR-CRUSH)
- [Project specification](spec.md)
- [Team prompt logs](prompt-logs/)
- No third-party assets, external APIs, or external datasets are used by the app. Lumber, concrete, and rebar bundle sizes and order rules come from the project specification.
