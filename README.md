##Rabbits & Wolves · Extended Forest Lab
A grid-based educational agent ecosystem simulation that connects vegetation → rabbits → wolves and expands the system to include a fourth-level consumer.

In free exploration mode, you can introduce the red fox to experiment with a food web connecting rabbits and plant-based food sources. Foxes do not replace any of the existing third-level consumers.

#Running Locally
bash
npm install
npm run dev
Open http://localhost:5173/predator-prey-simulation-2/ in a browser.

##Model Structure
Each animal is an individual agent with a position, energy, age, and species.
SpeciesConfig defines the food sources, trophic level, movement, energy consumption, reproduction conditions, and lifespan.
Rabbits eat vegetation, wolves eat rabbits, third-level consumers eat wolves, and fourth-level consumers eat third-level consumers.
Wolves and higher-level predators use one shared predator-processing routine.
Occupancy maps keyed by grid coordinates and neighbor-cell searches are used, so the entire set of agent pairs does not need to be compared at every step.
The seeded random-number generator is initialized from a seed string, ensuring that identical seeds and parameters produce identical results.

#Red Foxes and the Food Web
In free exploration mode, “＋ Red Fox” introduces four foxes at the beginning of the current step.
Introducing a fox opens a dialog and pauses the simulation. The simulation remains paused after confirmation.
Allowed food relationships are rabbit → red fox and plant-based food → red fox.
Foxes do not directly attack wolves. Foxes and wolves compete indirectly for the same resource: rabbits.
Biological fact: Red foxes are omnivores that eat small mammals, rabbits, berries, and other plant-based foods. United States National Park Service
#Model simplification: The model does not reproduce the full diet of an actual red fox. Plant-based food is simplified using the current vegetation resources. The vegetation → fox relationship is represented through the fox consuming vegetation resources directly.
A fox tries to hunt nearby rabbits when candidates are available. If successful, it eats one rabbit and ends feeding for that step. If unsuccessful, feeding ends for that step. If no rabbit candidates exist, it consumes plant-based food instead.
When foxes exist, a seeded RNG is used every step to randomly determine whether wolves or foxes process their population first with a 50:50 probability. If no foxes exist, no additional random selection occurs, preserving the existing trajectory.
Once foxes are introduced, a real-time trophic structure and fox graph appear.
The graph calculates rabbit-versus-plant-food ratios using the actual transferred energy over the most recent 50 steps.
Reset restores the original initial conditions and RNG, clears foxes and intervention history, and returns to the original ecological pyramid. It does not introduce foxes as part of the initial conditions.
Energy consumption, acquisition, reproduction thresholds, and hunting success probability are unitless educational parameters. They should not be used to estimate real physiological values, hunting success rates, population densities, or natural diets.
The final numerical results, exact regression comparisons against the baseline commit, 50-seed calibration, and Edge testing are documented in the Phase 2 implementation and verification report. Rabbit and fox comparison plots are included in that report.

##Energy Transfer Efficiency
A user-selected transfer efficiency from 5% to 30% is applied only once to the available model energy supplied by food.

The existing rabbitFoodEnergy and wolfFoodEnergy settings represent meals based on 10% efficiency.

#Text
Available model energy = 10%-baseline gain ÷ 0.10
Actual gain = Available model energy × Selected transfer efficiency
Therefore, the default 10% preserves the energy behavior and deterministic trajectory of the existing rabbit and wolf simulation. The same feeding event is not subject to the efficiency calculation twice.

##Real-Time Ecological Pyramid
Population: Consumers use the actual agent population. Vegetation is represented by the sum of the current growth stages across all grid cells (forestAbundance) rather than the number of individual trees.
Energy flow: The transferred energy from feeding events during the most recent 20 steps is totaled and divided by the elapsed number of steps, producing model energy/step.
To make the small values of higher trophic levels visible, bar widths use a square-root scale and a minimum visible width, while the actual values remain displayed unchanged.
Population Removal Experiments and Graphs
In free exploration mode, “Ecosystem Intervention” allows users to introduce or reintroduce animals or remove 10% or more of the current population.

The removal dialog presents the current population and percentage-based options for selected species.

Experimental removals are not included in statistics for natural death or predation. Intervention history is recorded using { kind, step, species, amount, resultingCount } and displayed as vertical lines and quantity labels on the graph.

The graph legend consists of buttons, allowing each series to be shown or hidden by touch without requiring hover interaction.

##Challenge Mode · Apex Survival
Unlike free exploration mode, Apex Survival records how many logical steps all trophic levels—from vegetation through fourth-level consumers—remain active simultaneously.

The challenge configuration fixes the food-chain depth at four trophic levels and uses the seed 260903 from APEX_CHALLENGE_CONFIG.
Selecting Start Challenge saves a snapshot of the current parameters and starts a new simulation from step 0.
After every logical step, forestAbundance and the populations of all four consumer types are checked. If any of them reaches zero for the first time at that step, that step is not included in the score.
During gameplay, settings that affect the result are locked. They are unlocked immediately after the challenge ends.
Editing parameters in Parameters mode for the next challenge does not affect the final score, forest, or graph for the completed challenge.
Visual simulation speed ranges from 1 to 40 steps per second, with 8 being the default. This does not affect score calculation.
Species-removal experiments are disabled in Apex Survival but remain available in free exploration mode.
At the end of a challenge, the final forest, graph, ecological pyramid, and settings are preserved, and the collapse step is marked on the graph.
Personal Best is stored in browser localStorage together with the score, parameter snapshot, challenge seed, simulation version, and completion timestamp.
In the result view, Modify and Challenge opens Parameters for edit-and-start-challenge. After validation, Apply Settings and Start Challenge initializes the challenge once through the standard challenge-start flow.
Replay with Same Conditions uses every parameter from the completed challenge’s parameterSnapshot and the same seed. It is unaffected by settings edited for the next challenge.
Record schemas are defined as ChallengeRecord<SimulationParameters> and ApexSurvivalRecord. The central leaderboard submission payload directly reuses these structures.

##Central Leaderboard
Apex Survival results can be submitted after entering a school → student number → name combination. Schools must be entered manually and are initially blank.

School names are trimmed of whitespace and limited to 80 characters. Student numbers are trimmed and limited to 20 characters.

National rankings include schools other than HAFS, while the HAFS ranking includes only HAFS. Both sections are displayed together under the shared tabs Ecosystem Guardians / AI RED TEAM.

Published rows contain rank / school / partially masked name / score. The existing server-submission time is also displayed in the details.

After a student number and full name are looked up, the name is hidden on screen and excluded from public views.

The same participant is identified using school_key + normalized student_number. Names are not used as identities. For entries that are not marked as hidden, manipulated submissions are detected for the same challenge/version/seed, school, and student number.

HAFS and registered aliases for schools such as Hankuk University of Foreign Studies Foreign Language High School and Yongin Hankuk University of Foreign Studies Foreign Language High School are included in the registry.

Submissions are sent to the original table using Prefer: return=minimal. School names and student names and numbers are not included in the simulation payload hash. The score, parameters, challenge, version, and seed use the existing submission integrity checks.

##Database Installation and Production Transition
Production status must be verified separately. For a newly empty database, use supabase/schema.sql. For an existing database, use the preflight and related sections in the migration runbook.

Writing to the production database and deploying Pages require separate approval steps. Committing and pushing feature branches is not deployment.
Legacy records without a verified school source should not be assumed to be HAFS records. An administrator must approve an ID-specific mapping or verify the source for all unidentified legacy HAFS records.
Expansion uses bounded locks and a single transaction, and compares every existing value for each ID. If a normalization duplicate or unexpected trigger or permission issue is encountered, it rolls back. Records are not deleted.
A temporary HAFS default is not installed. After expansion, older clients fail if a school name is omitted, so the maintenance period and a page-refresh notice should be used.
The transition to a privacy-safe system is not complete until the old apex_leaderboard_public view and every other public view or RPC that exposes personal data are disabled. Finalization is not part of automatic migrations.
Recovery is handled as a forward fix that preserves both the original records and privacy boundaries. Old private views are not restored, and records from other schools are not deleted.
Environment Variables and Pages
Use .env.example to configure VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY. Do not place the service role or secret key in the frontend. If these variables are absent, only the central leaderboard is disabled.

The original endpoint is the default apex_leaderboard table, while the public endpoint is ${VITE_LEADERBOARD_TABLE}_public_v2.

If VITE_LEADERBOARD_PUBLIC_VIEW is specified, it must point to a v2 endpoint. The previous _public override is not supported.

Pages must retain main-push and manual-run settings. The deployment job runs only when main and LEADERBOARD_V2_DB_READY=true are both satisfied.

##Dashboard and Modals
Inside the Forest card, STEP, vegetation quantity (sum of growth stages), active consumers, and recent population changes over the last five steps are displayed.

The right side shows the current mode/score, followed by the ecological pyramid and the national/HAFS Top 10 lists.

Full rankings: Display national and HAFS rankings together. Each region maintains a Top 10 list and includes all tied players at the boundary.
Data retrieval and submission: Viewing and submission are separate operations. Submission is available only for completed challenges with the original parameter snapshot.
Parameters: Copies the next challenge settings and opens them as temporary edits. Cancel, close, and Escape discard changes. Apply Settings reflects changes only after full validation and one commit.
No changes: If no values changed, the dialog closes without updating state.
The left side of Parameters displays sliders for initial population and density in the order fourth-level consumer → third-level consumer → wolf → rabbit → vegetation. Cards show trophic levels only, not population proportions.
Desktop: Uses a two-pane layout with independent scrolling on the right. Below 760px, detailed settings are displayed below the initial configuration.
Bottom controls: Reset, cancel, and apply buttons remain accessible at all times.
Locked settings: During active or paused Apex Survival challenges, settings are locked and become available immediately after the challenge ends.
Applying settings after completion: Changes affect only the next challenge; they do not alter the score, personal best, collapse information, submission snapshot, or final forest and graph.
A native dialog is created only once and is shared with focus cycling, focus restoration, and page-scroll locking/unlocking. Tick operations do not recreate inputs or requery rankings.
The browser fixture is tests/browser.html and is not included in the production build. It verifies synthetic data and in-memory storage only. Server execution, screen size, browser console output, and a list of implemented features are also checked.

##Educational Assumptions and Limitations
The basic model is a linear food chain. In free exploration mode, introducing red foxes creates a simple food web with two additional feeding relationships.
Real ecosystems are usually composed of complex food webs with many interacting species.
Higher trophic levels generally provide less available energy.
Ten percent is not a universal natural law, but a commonly used educational representative value.
Transfer efficiency between trophic levels varies by ecosystem and species.
Energy values in this simulation are model-internal values, not measured joules.
Changes after species removal are model projections based on assumptions and parameters—not predictions about real ecosystems.
Verification
bash
npm test
npm run test:fox
npm run calibrate:fox
npx tsc --noEmit
npm run build
Tests use a real PostgreSQL WASM engine to verify school resolution, masking, preservation, rollback, and anon/authenticated permissions. Transport behavior also verifies the public contract, pagination, asynchronous scope state, and other data-handling behaviors.

