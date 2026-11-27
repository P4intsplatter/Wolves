# Rabbits & Wolves · Extended Forest Lab

An educational ecosystem lab that extends the existing grid-based agent-based ecosystem simulation (vegetation → rabbits → wolves) up to quaternary consumers.

In Free Exploration, you can also introduce the **Red Fox** and experiment with a food web that links rabbits and plant-based food. The fox is an independent species that does not replace the existing tertiary consumer, and it does not appear in Apex Survival.

## Running Locally

```bash
npm install
npm run dev
```

Open `http://localhost:5173/predator-prey-simulation-2/` in your browser.

## Model Structure

- Each animal is an individual agent with a position, energy, age, and species.
- `SpeciesConfig` defines food type, trophic level, movement, energy consumption, reproduction conditions, and lifespan.
- Rabbits eat vegetation, wolves eat rabbits, tertiary consumers eat wolves, and quaternary consumers eat tertiary consumers.
- Wolves and higher consumers share a single common predator-handling routine.
- The simulation uses an occupancy map keyed by grid coordinates and neighbor-cell lookups, so it does not compare every pair of agents on every step.
- The random number generator is initialized from a seed string, so the same seed and parameters always produce the same result.

## Red Fox and the Food Web

- In Free Exploration, `＋ Red Fox` introduces 4 foxes by default at the current step. If the simulation is running, it pauses while the dialog is open and stays paused after confirmation. It uses the same partial/full removal, reintroduction, and graph markers as the [existing ecosystem interventions](docs/runtime-ecosystem-interventions.md).
- The allowed links are **rabbit → red fox** and **plant-based food → red fox**. Foxes and wolves do not attack each other directly; they compete indirectly through their shared prey, the rabbit. The feeding relationships of higher consumers are unchanged.
- **Biological fact:** The red fox is an omnivore that eats small mammals and lagomorphs as well as plant-based foods such as fruit. See the [U.S. National Park Service](https://home.nps.gov/articles/red-fox.htm) and the [Indiana Department of Natural Resources](https://secure.in.gov/dnr/fish-and-wildlife/wildlife-resources/animals/red-fox/).
- **Model simplification:** The model does not reproduce the red fox's full real-world diet. Plant-based food is simplified as the current vegetation resource. `vegetation → fox` does not mean the fox grazes on grass; when it feeds, the actual vegetation growth stage decreases by 1.
- If there are nearby rabbit candidates, the fox attempts to hunt. On success it eats one rabbit; on failure its feeding for that step ends. It uses plant-based food only when there are no candidates, so there is no double feeding.
- Only while a fox is alive, a seeded RNG decides each step, with a 50:50 chance, whether the wolves or the foxes are processed first. If there are no foxes, no extra random draw occurs and the existing trajectory is preserved.
- Once a fox has been introduced, the **live trophic structure** and fox graphs appear. The rabbit / plant-based food ratio is calculated using the energy actually transferred over the last 50 steps as the denominator; if there has been no feeding, it shows `No recent feeding`. Even after removal or extinction, the count stays at 0 and the history is retained.
- Reset restores the original initial conditions and random numbers, and clears the foxes and the intervention history. It returns to the existing ecological pyramid and does not add foxes to the initial conditions.
- Energy consumption/gain, reproduction thresholds, and hunting success probability are **unitless educational tuning values**. They do not predict real physiological values, hunting success rates, population densities, or diet proportions in natural ecosystems.

Final figures, the exact regression comparison against the baseline commit, the 50-seed calibration, and Edge verification are documented in the [Phase 2 Implementation and Verification Report](docs/red-fox-food-web.md). In the rabbit + fox condition, foxes survived to step 600 in 27 of 50 seeds, while long-term coexistence in the default full food web was rare. The plants-only condition had 0 reproductions even at maximum transfer efficiency.

## Energy Transfer Efficiency

The transfer efficiency selected by the user (5–30%) is applied exactly once to the available model energy that food provides. The existing `rabbitFoodEnergy` and `wolfFoodEnergy` settings are preserved as per-meal gains at the 10% baseline, and are computed consistently internally as follows:

```text
available model energy = gain at 10% baseline ÷ 0.10
actual gain = available model energy × selected transfer efficiency
```

At the default 10%, the energy behavior and deterministic trajectories of the existing rabbit–wolf simulation are therefore preserved, and efficiency is never applied twice to the same feeding event.

## Live Ecological Pyramid

- **Population**: Consumers use the actual agent count. Vegetation is not the number of individual trees but the sum of the current growth stages of all grid cells (`forestAbundance`).
- **Energy flow**: The transferred energy of feeding events that actually occurred over the last 20 steps is summed and divided by the elapsed steps, giving `model energy/step`.
- To keep small values at higher trophic levels visible, bar widths use a square-root scale with a minimum visible width, but the actual numbers are displayed unchanged.

## Removal Experiments and Graphs

Under "Ecosystem Intervention" in Free Exploration, you can introduce or reintroduce animals, or remove part or all of the current population. The removal dialog defaults to 10% of the current population and provides numeric input, −/＋ buttons, a slider, and 10% / 25% / 50% / All buttons. Partial removal selects individuals randomly without duplicates using the simulation's seeded RNG, and preserves the ID, position, age, and energy of surviving individuals. Full removal does not consume the selection RNG.

Experimental removals are not counted in natural-death or predation-death statistics. They are recorded as an intervention history of `{ kind, step, species, amount, resultingCount }`, along with vertical lines and quantity labels on the graph, and the before and after samples within the same step are retained. After confirmation the simulation stays paused, and cancel/ESC restores the running state from before the dialog was opened. Initial settings are not changed, and Reset restores the initial populations and clears the intervention history. New individuals can be reintroduced even after a full removal. See the [implementation and verification document](docs/runtime-ecosystem-interventions.md).

Graph legend items are buttons, so each series can be shown or hidden by touch without mouse hover.

## Challenge Mode · Apex Survival

`Apex Survival`, which is separate from Free Exploration, records the number of logical steps for which all trophic levels, from vegetation through quaternary consumers, are maintained simultaneously.

- The challenge settings fix the food chain depth to quaternary consumers and use seed `260903` from `APEX_CHALLENGE_CONFIG`.
- Pressing `Start Challenge` saves a snapshot of the current parameters and starts a new simulation at step 0.
- Immediately after each logical step, the vegetation `forestAbundance` and the four consumer populations are checked. The step in which any one of them first reaches 0 is not included in the score.
- While a challenge is in progress, settings that affect the result are locked, and they are unlocked automatically as soon as it ends. Even if you modify the conditions for the next challenge in Parameters, the final result and the forest/graphs are kept until a new challenge begins. After the end, the primary `Edit & Challenge` and the secondary `Replay Same Conditions` buttons are shown. On desktop they are placed in the same row; on narrow mobile screens they are stacked vertically.
- The on-screen speed is 1–40 steps/s (default 8) and is not used in score calculation.
- Species removal experiments are disabled in Apex Survival and work as before in Free Exploration.
- At the end, the final forest, graphs, ecological pyramid, and settings are preserved, and the collapse step is marked on the graph.
- Personal Best is stored in the browser's `localStorage` together with the score, parameter snapshot, challenge seed, simulation version, and time of achievement.
- `Edit & Challenge` in the results opens Parameters with the purpose `edit-and-start-challenge`; `Apply Settings and Start Challenge` validates the settings and initializes once through the existing challenge start path. You can start without changing any values, and canceling keeps the results and returns focus to the original button. Closing the modal restores the regular `edit` purpose.
- `Replay Same Conditions` in the results uses all parameters stored in the completed challenge's `parameterSnapshot` and the same seed. Even if you have edited the settings for the next challenge, it immediately starts with the conditions of the completed challenge.

The record schemas are defined as `ChallengeRecord<SimulationParameters>` and `ApexSurvivalRecord`, and the submission payload of the central leaderboard below reuses this structure as is.

## Central Leaderboard

From the Apex Survival results, submit by entering **school → student ID → name**. The school is typed in directly and is initially blank. School names are trimmed of whitespace and limited to 80 characters; the student ID is a string that preserves leading zeros. For browsers that already have a stored student ID and name, those are kept and only the school is promoted to blank. Personal Best saving behavior is unchanged.

The national ranking covers **schools other than HAFS**, and the HAFS ranking covers **HAFS only**. Both areas are displayed at the same time and switched together with the shared **Ecosystem Guardians / AI RED TEAM** tabs. The summary shows up to 3 rows, and the detail view shows the top 10 positions plus all players tied at the boundary score. Ties are ranked 1, 1, 3 and ordered by server submission time, then id. The two scopes are queried from the server independently, and an error in one does not erase the results of the other.

Public rows show **rank / school / partially masked name / score**, and the detail view also shows the existing server submission time. The approach of querying the student ID and full name and then hiding them on screen is not used.

| Target | Student permissions and contract |
| --- | --- |
| `apex_leaderboard` | INSERT only on the existing allowed submission columns + `school_name`. No SELECT/UPDATE/DELETE on the source table. Cannot specify `school_key`, `board_group`, server time, or verification columns |
| `apex_leaderboard_public_v2` | SELECT only. `id`, `challenge_id`, `simulation_version`, `seed`, `score`, `school_name`, `display_name`, `submitted_at`, `board_group`, `is_hafs` |
| `apex_schools`, `apex_school_aliases` | Admin-only registry. Students cannot read or tamper with it |

The DB's criterion for the same participant is `school_key + normalized student_number`. The name is not an identity. Excluding hidden rows, if a manipulator exists for the same challenge/version/seed/school/student ID, protector rows are excluded, and then the representative best record is chosen by `score DESC, submitted_at ASC, id ASC`. All original submissions are preserved. If a teacher reverts all manipulator designations, the preserved protector records are shown again. There is no classification UI for students.

HAFS and its registered aliases (외대부고, 용인외대부고, 한국외대부고, 용인한국외대부고, 한국외국어대학교부설고등학교, 용인한국외국어대학교부설고등학교) are linked to `hafs` / `HAFS`. Other schools can submit even when unregistered, and their internal keys use the `free:` prefix. Registering an alias does not automatically re-key existing records. Entering HAFS is not proof of enrollment, and other abbreviations of unregistered schools are not automatically merged. Partially masked names are not complete anonymization.

Submissions are POSTed to the source table with `Prefer: return=minimal`. The school name, student ID, and name are not included in the simulation payload hash. The existing SHA-256 rules for score, parameters, and challenge/version/seed are retained. The hash is neither server-side score verification nor an authentication feature. The verification columns remain private.

### DB Setup and Production Transition

**The production status requires separate confirmation.** For a new, empty DB, use [`supabase/schema.sql`](supabase/schema.sql); for an existing DB, follow the [transition runbook](supabase/LEADERBOARD_V2_RUNBOOK.md) in this order: **preflight → approved expand → v2 frontend → approved manual finalize → actual REST/permission checks**. Do not upgrade an existing DB by pasting schema.sql again.

- Production writes and Pages deployment are separate approval steps. Committing/pushing a feature branch is not a deployment.
- Legacy rows whose school origin is unconfirmed are not presumed to be HAFS. Either an admin-approved per-id mapping or confirmation that all school-unknown legacy rows originate from HAFS is required.
- The expand step uses a bounded lock / single transaction and compares every existing value per id. If it encounters normalization duplicates or unexpected triggers/permissions, it rolls back. Conflicts are not resolved by deleting rows or modifying scores/hashes.
- No temporary HAFS default is installed. After the expand, old clients' submissions without a school will fail, so switch over during a maintenance window and tell users to refresh.
- Until the old `apex_leaderboard_public` and any other views/RPCs exposing personal information are closed, the privacy transition is not complete. Finalize is outside the automatic migrations.
- Recovery is a forward-fix that preserves the source table and the privacy boundary. It does not reopen the old personal-information views or delete other schools' records.

### Environment Variables and Pages

Refer to `.env.example` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Never put the service_role/secret key in the frontend. If the settings are missing, only the central leaderboard is disabled and Personal Best is retained.

The source table defaults to `apex_leaderboard`, and the public endpoint is `${VITE_LEADERBOARD_TABLE}_public_v2`. If you specify `VITE_LEADERBOARD_PUBLIC_VIEW`, it must be a v2 endpoint, and any existing `_public` override must be removed or fixed. There is no legacy fallback on error. Check the same repository variables on GitHub Pages as well.

Pages keeps its main push / manual run triggers, but runs the deploy job **only when on main and `LEADERBOARD_V2_DB_READY=true`**. The operator who has completed the approved production expand and the actual v2 API verification sets this variable. Feature branch pushes do not run a deployment. The files to apply, teacher classification, alias/re-key, conflict diagnostics, failure recovery, and commands to reproduce verification are detailed in the [runbook](supabase/LEADERBOARD_V2_RUNBOOK.md).


## Dashboard and Modals

The Forest card shows STEP, vegetation amount (sum of growth stages), active consumers, and the net change over the last 5 steps. The right side is ordered as current mode/score → ecological pyramid → national/HAFS Top 3 → controls. The full grid is scaled to fit the screen height without changing its logical size or species counts, and on narrow screens the page scrolls normally.

- View full rankings: Displays national and HAFS together, and each area keeps its Top 10 plus all boundary ties. Viewing and submitting are separate, and submission uses the source record of the finished challenge.
- Parameters: Copies the current next-challenge settings for temporary editing. Cancel, close, and Escape discard the changes, and only Apply Settings commits them once after full validation. If nothing has changed, no initialization occurs. Clicking the backdrop does not close it.
- The left side of Parameters groups the initial population and density sliders in the order quaternary → tertiary → wolf → rabbit → vegetation. Card width only represents the trophic level and is not proportional to the values. Inactive levels are also shown, with only their inputs locked. Selecting a title button shows that group's movement, feeding/hunting, reproduction, and mortality settings on the right. The common environment gathers the grid, food chain levels, transfer efficiency, seed, and toroidal boundary.
- Desktop uses a 2-pane layout with an independent scroll on the right; at 760px and below, the detailed settings are placed below the initial configuration. The bottom restore/cancel/apply buttons are always accessible. Resetting to initial values and to default settings is also reflected only in the temporary edit, and values and input elements are preserved when switching sections.
- Apex settings are locked while a challenge is running or paused. Applying after the end changes only the next design, and preserves the score, PB, collapse information, submission snapshot, and final forest/graphs.
- The native dialog is created only once, and focus cycling/return and page scroll locking/restoration are shared. On each tick, inputs are not recreated and rankings are not re-queried.

The browser fixture is `tests/browser.html` and is not included in the production build. It is tested only with synthetic data and an in-memory store. For running the server, screen sizes, browser checks, and result paths, follow the [runbook](supabase/LEADERBOARD_V2_RUNBOOK.md#로컬-검증-재현).

## Educational Assumptions and Limitations

1. The base model is a linear food chain, and introducing the red fox in Free Exploration turns it into a simple food web with two additional feeding links.
2. In real ecosystems, most species form interconnected food webs.
3. Available energy tends to become more limited at higher trophic levels.
4. 10% is a commonly used educational representative value, not a universal law of nature.
5. Actual transfer efficiency between trophic levels varies by ecosystem and species.
6. The energy values in this simulation are internal model values, not measured Joules.
7. Changes after removing a species are results arising from this model's assumptions and parameters, not predictions for real ecosystems.

## Verification

```bash
npm test
npm run test:fox
npm run calibrate:fox
npx tsc --noEmit
npm run build
```

The tests run the school resolver, masking, preservation, rollback, and anon/authenticated permissions on a real PostgreSQL WASM engine, and check the transport's public contract, pagination, asynchronous scope state, storage, and regressions in the existing model/seed/challenge/personal best/parameters/modal. Production Supabase/PostgREST and multi-connection concurrency are subject to separate verification.
