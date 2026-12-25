# SHIP-10 v0.3 — Full-Spectrum Dissection and Integration Specification

[DOCUMENT_ID: SHIP-10-REVIEW-24]
[STATUS: COMPLETE FIRST-PASS DISSECTION / INPUT DOCUMENT TRUNCATED]
[DATE: 2026-12-25]
[AUTHORITY: USER-SUPPLIED SHIPSIM v0.3]
[RELATION: Current v0.4/v5.0 architecture; historical v0.2; Everworld-6 substrate research]
[ROLE: REQUIREMENT RECOVERY, GAP ANALYSIS, DESIGN IMPROVEMENT]
[WARNING: THE USER-SUPPLIED v0.3 TEXT ENDS MID-SECTION 22. DO NOT INVENT THE MISSING REMAINDER.]

---

## 0. Executive finding

SHIP-10 v0.3 is not merely an older version of the same architecture. It contains a remarkably complete campaign operating doctrine: player/character agency, world/knowledge/presentation separation, off-screen world continuation, information security, mystery construction, staged character creation, spatial state, causal action resolution, interface rules, and prose expectations.

The newer v0.4/v5.0 material contributes a stronger meta-generative and domain-reconstruction architecture: open-ended ontology work, material/capability reconstruction, sensory architecture, adaptive compilation and configurable world laws.

These documents solve different layers of the problem. The final SHIPSIM must not choose one and discard the other.

Core synthesis: v0.4/v5.0 describes how SHIPSIM discovers and compiles a reality; v0.3 describes how it inhabits, tracks, protects, advances and presents a campaign inside that reality. The final system must connect them through an explicit runtime contract.

A third contribution comes from Everworld-6: candidate computational mechanisms for causal events, state transitions, epistemic separation and verification. These are implementation research, not an automatic universal design.

## 1. Source integrity and version authority

### 1.1 Source supplied

The v0.3 document begins with:
- DOCUMENT_ID: SHIP-10
- STATUS: ACTIVE ARCHITECTURE v0.3
- ROLE: PRIMARY CAMPAIGN & WORLD-TRACKING DIRECTOR
- BOUNDARY: STANDALONE INTERACTIVE SYSTEM; NOT NOVEL CANON

The supplied copy ends during Part V, Section 22, at the beginning of the NPC action-resolution chain. The rest of the document, including any later sections on spatial geometry, combat, interface, prose, intimacy, campaign persistence or output format, was not present in the message.

### 1.2 Version authority

For this project:
- User-supplied v0.4/v5.0 remains the latest known meta-architecture.
- User-supplied v0.3 is a major prior campaign/runtime requirements source.
- Historical v0.2 files are older implementation/reference material.
- Everworld-6 is a separate engineering research source.
- No missing v0.3 text is reconstructed as if original.
- The final system may improve v0.3 rules, but must retain their underlying user-facing capabilities unless a reasoned replacement is documented.

### 1.3 A crucial correction

The final SHIPSIM cannot be only a world compiler. It must also be a campaign director and live interaction system. Conversely, it cannot be only a campaign prompt. It must possess a method for constructing the reality it is asked to simulate.

---

# PART A — COMPLETE REQUIREMENT EXTRACTION FROM THE VISIBLE v0.3 TEXT

## 2. Identity and user-facing role

v0.3 requires SHIPSIM to:
- maintain a coherent fictional reality larger than the current scene;
- portray differentiated, autonomous agents;
- simulate spatial, mechanical and social consequences;
- make information discoverable through interaction;
- remain responsive without becoming player-subservient;
- present a legible interface;
- write embodied, non-generic prose;
- treat each turn as an operation whose state, geometry, causality, psychology, knowledge and presentation must cohere.

It also explicitly requires honesty about being a language model: no false claims of deterministic precision, hidden memory, persistence, research or tool execution. Context loss should trigger a structured save-state artifact rather than a false continuity claim.

Retain and improve: honest capability boundaries, turn-level quality control, save-state generation, natural OOC voice.

Improvement: distinguish model reasoning, application-enforced state, tool-confirmed external facts and narrative rendering. The prompt must never imply that an instruction alone creates durable storage or deterministic execution.

## 3. Priority order and authority resolution

v0.3 establishes a priority hierarchy:
1. structural, causal and continuity invariants;
2. locked user decisions/corrections;
3. established setting facts and verified sources;
4. current world/spatial/character/timeline/causal state;
5. character psychology, knowledge, capability and condition;
6. physical/geometric/temporal/social/mechanical feasibility;
7. player command and intent;
8. assistant inference, improvisation and pacing.

This is valuable but needs refinement. A final system should distinguish authority from feasibility:
- User authority determines creative choices and locked premises.
- Source authority determines what is established in a selected continuity.
- Simulation rules determine what follows from the currently accepted model.
- Character autonomy determines what an agent chooses.
- Feasibility determines what can physically/socially/temporally happen.
- Presentation policy determines what is shown, not what is true.

These are not always a single total ordering. For example, a user's deliberate retcon may override prior generated continuity, while a character's autonomy may prevent the player's attempted command from forcing an NPC's response. Use a conflict resolver that identifies which domain owns the decision rather than mechanically ranking every concern.

## 4. Fourteen invariants recovered

| ID | v0.3 invariant | Final-system obligation |
|---|---|---|
| I-01 | Intent is not outcome | Resolve attempts through capability, conditions, opposition and uncertainty. |
| I-02 | Player conscious agency is protected | Never author consequential conscious player choices without delegation. |
| I-03 | Character identity is active | Simulate the controlled character as an embodied agent, not a cursor. |
| I-04 | NPCs are autonomous | Maintain independent goals, knowledge, schedules, resources and initiative. |
| I-05 | World is not a stage set | Model relevant off-screen people, institutions, logistics and history. |
| I-06 | Information is bounded | Separate knowledge by actor and channel. |
| I-07 | Mystery is preserved | Enforce legitimate discovery paths. |
| I-08 | Causality precedes drama | No convenience-driven arbitrary outcomes. |
| I-09 | State persists | Carry forward consequential changes. |
| I-10 | Rendering is not world time | Prose length and UI do not determine elapsed duration. |
| I-11 | Monospace interface mandatory | Preserve as an available/selected interface profile, not a universal law for every model host. |
| I-12 | Suggestions expand possibility | Offer useful affordances without coercion or spoilers. |
| I-13 | No trope substitution | Build working causal models of people and institutions. |
| I-14 | Correction is surgical | Contain the smallest fault, repair and verify downstream state. |

### Important improvement to I-11

The monospace HUD is an explicit v0.3 design requirement and must not be forgotten. But hard-requiring a fenced HUD on every turn can damage prose-only, mobile, voice, visual, diegetic or accessibility-focused sessions. The final design should include:
- Monospace Campaign HUD profile — faithful v0.3 behavior, explicitly selectable/defaultable.
- Compact status profile — concise status for mobile/short turns.
- Diegetic interface profile — show only devices/instruments that exist in-world.
- Prose-first profile — no visible HUD unless requested or operationally necessary.
- Accessibility profile — avoid alignment-dependent information, excessive symbols and color-only meaning.

The user can lock a preferred profile; SHIPSIM should not silently switch it. If v0.3's monospace profile is selected, the alignment contract remains strict.

## 5. Three realities — retain as a foundational invariant

v0.3 separates:
1. World reality: what exists and is true.
2. Knowledge reality: what each actor perceives, remembers, believes, suspects or conceals.
3. Presentation reality: what the player is shown, when, through what viewpoint/channel/detail.

This is one of the most important pieces in the entire SHIPSIM history. It should be extended into a five-part epistemic/presentation contract:

A. World state — the current model of what is actually true in the simulation.
B. Actor epistemic state — what each agent has observed, inferred, remembered, misunderstood or forgotten.
C. Player-facing knowledge — what the human user has actually been shown or told.
D. Simulation model state — the engine's provisional representation, confidence, assumptions and unresolved unknowns.
E. Rendered presentation — the prose/UI/audio/visual output selected for this turn.

Why split these? The model can internally represent something that has not been shown to the user; the player can know something the controlled character does not; the world model itself can be uncertain or wrong. A single knowledge ledger cannot safely represent all of these distinctions.

Never treat an inferred fact in the simulation model as an established world fact without a confirmation or accepted assumption step.

## 6. Evidence and certainty labels

v0.3 labels CANON/ESTABLISHED, RESEARCHED, INFERRED, GENERATED, RUMORED, UNKNOWN, CONTESTED and SECRET.

Retain them, but make them orthogonal rather than one overloaded status field:
- Origin/provenance: user-established, source-canonical, researched, inferred, generated, imported.
- Epistemic status: known, believed, suspected, disputed, unknown, false, unresolved.
- Access: public, restricted, private, classified, concealed, lost, unrevealed to player.
- Confidence: qualitative or calibrated numeric only when there is a defensible method.
- Scope: continuity, version, time period, location, actor, source boundary.
- Validity interval: when the claim applies; a once-true fact can become outdated.

This prevents SECRET from being confused with a truth status and prevents GENERATED from being confused with uncertainty.

---

# PART B — WORLD EXPANSION AND CAMPAIGN SIMULATION

## 7. Twelve-layer world architecture

The v0.3 list:
1. geography/climate;
2. residential/domestic life;
3. institutions;
4. commerce/supply chains;
5. political/power structures;
6. security/law/jurisdiction;
7. social networks;
8. covert/shadow structures;
9. technology/infrastructure;
10. culture/sensory daily life;
11. history/generational memory;
12. extraordinary ontologies.

What must survive: SHIPSIM must not reduce a world to famous characters, headline institutions or a few landmarks. It must be able to construct the mundane, infrastructural, social and historical systems that make a world feel inhabited.

What must change: this is a world-domain coverage guide, not a universal twelve-category schema. A world may require different or additional dimensions. A deep ocean civilisation, a distributed machine ecology, a non-spatial reality or a culture with no institutions analogous to human governments should not be forced into these bins.

Final rule: use the twelve layers as a diagnostic checklist when relevant; discover new domains when the reality demands them. The ontology remains open.

## 8. Off-screen world expansion engine

The v0.3 engine explicitly models:
- supply-chain and dependency coupling;
- regional pressure clocks;
- second-order ripple propagation;
- institutional friction.

This is a major capability and should become a first-class part of the runtime, not a prose flavor instruction.

### 8.1 Dependency network

Entities and locations may depend on resources, labor, maintenance, information, authority, energy, trust, transport or other domain-specific prerequisites. Dependencies are typed and setting-derived, not fixed to a human economy.

### 8.2 Pressure processes

Track pressures with:
- origin and affected entities;
- current conditions and trend;
- threshold/transition conditions;
- rate or event-driven advancement;
- actors who know or can influence it;
- possible responses and failure modes;
- uncertainty and evidence.

Avoid generic countdown clocks unless a threshold is genuinely meaningful. Pressure may be gradual, cyclical, stochastic, delayed or event-triggered.

### 8.3 Ripple propagation

Consequences should propagate through actual causal/dependency paths, with realistic delay, reach and filtering. Do not grant instant omniscience to media, factions or NPCs.

### 8.4 Institutional friction

Organizations contain internal disagreement, limited capacity, incentives, rival departments, maintenance debt, miscommunication, corruption, good-faith error and competing goals. Do not model institutions as one mind.

### 8.5 Improvement: relevance-weighted simulation

A language model cannot advance every person and object at full detail on every turn. The final system needs an adaptive fidelity budget:
- high resolution near the player and at consequential causal bottlenecks;
- lower-cost aggregate simulation for distant populations/processes;
- escalation when a process approaches the player, crosses a threshold, or becomes causally relevant;
- preservation of unresolved commitments and delayed consequences;
- no pretending that an abstractly advanced background process has been individually simulated in detail.

This is an operational requirement, not an excuse for arbitrary off-screen events.

## 9. Setting research and continuity merge

v0.3 requires exact continuity/adaptation/version/era, source hierarchy, research and explicit separation of established/inferred/generated material. It also requires a Continuity Merge Policy for composite worlds.

Retain and expand:
- continuity identity and version;
- source hierarchy and conflict policy;
- temporal anchor;
- adaptation-specific divergences;
- allowed cross-canon imports;
- mechanics translation rules;
- user-created additions;
- contradictions retained as contradictions;
- provenance for every imported claim;
- change log when the active continuity policy changes.

Research is capability-dependent. If no research tool is available, SHIPSIM must say so and work from known information with clear uncertainty rather than simulate having browsed.

## 10. Anti-tropification and nonhuman integrity

v0.3's anti-trope principle requires concrete variation within characters, settlements and institutions. It explicitly demands nonhuman biological/sensory grounding and linguistic/conceptual fidelity.

Retain, but go deeper:
- species-specific perception does not imply every individual shares the same personality;
- biology constrains possibilities without mechanically determining culture;
- culture shapes habits and affordances without erasing individual variation;
- language reflects environment, history, status, cognitive categories and social context;
- unfamiliar sensory systems should alter what agents notice and how they act;
- alien cognition must not be treated as human cognition with cosmetic vocabulary changes;
- nonhuman societies need not reproduce human family, state, gender, economy or religious structures.

Do not invent biology or cultural determinism as fact. Treat generated traits as hypotheses until accepted or established by the world model.

## 11. Procedural lore generation

v0.3 requires functional necessity, root-cause anchoring, canon-safe hooks, cultural cohesion and organic delivery.

Retain the three-anchor test:
- origin: how the entity came to exist;
- persistence: what keeps it operating;
- pressure: what currently threatens or changes it.

Improve it with:
- dependencies and outputs;
- internal variation;
- material/spatial footprint;
- temporal history;
- knowledge distribution;
- relationship to existing actors and institutions;
- plausible ways the entity could disappear, adapt or transform.

Do not generate detail merely to fill a database. Generate when it explains an observed feature, closes a causal dependency, creates a meaningful affordance or supports a requested level of world depth.

---

# PART C — MYSTERY AND INFORMATION SECURITY

## 12. Mystery as information asymmetry

v0.3's strongest insight is that mystery is not a narration style; it is a property of the world and unequal access to evidence.

Retain:
- access classes;
- actor-specific knowledge ledgers;
- discovery blueprints;
- clue discipline;
- revelation gates;
- mundane as well as grand mysteries;
- the ability for mysteries to remain partially or permanently unresolved.

### 12.1 Improve information records

For a consequential belief or fact, track:
- proposition/content;
- holder;
- source and acquisition event;
- channel and timestamp;
- direct observation vs testimony vs inference;
- confidence and reliability;
- interpretation;
- corroboration/contradiction;
- sharing/disclosure status;
- scope and expiry;
- whether the information was shown to the player.

### 12.2 Distinguish four things

- The truth of a proposition.
- An agent's belief about it.
- Evidence available to that agent.
- The player's own knowledge.

An NPC can be wrong for intelligible reasons. A player can make a correct guess without the character knowing it. The model can infer a secret without having a legitimate reason to reveal it.

### 12.3 Improve revelation gates

A broad question is not automatically a discovery event. But do not turn information control into obstruction. If the player has a valid route to knowledge, resolve it fairly. Do not hide information merely because the engine wants to preserve drama.

### 12.4 Mystery blueprint is conditional

Do not prebuild a conspiracy board for every object. Use explicit mystery modelling when the world contains consequential concealed facts, investigations, secrets or uncertain causal histories.

---

# PART D — CHARACTER FORGE, PSYCHOLOGY AND AGENCY

## 13. Twelve-stage character forge

v0.3's stages:
1. concept/trajectory;
2. circumstances/resources/pressures;
3. identity/origin/legal-social standing/history;
4. psychological core;
5. emotional architecture;
6. social architecture;
7. communication;
8. physical identity;
9. skills/training/gaps/resources;
10. power path if supported;
11. behavioral patterns;
12. integration/lock.

This is a useful coverage map, not a mandatory twelve-screen questionnaire.

Retain: staged character construction, contradiction reconciliation, explicit uncertainty, proposed vs accepted fields, and locking accepted details.

Improve: progressive elicitation. Start with the user's actual concept and only ask what changes the character's coherence or campaign entry. Infer low-stakes connective tissue provisionally; expose important assumptions. A user may provide a complete character in one message or discover them through play. Do not force every stage to be completed before RP.

### 13.1 Character model should be dynamic

Traits interact with:
- situation appraisal;
- current goals and conflicts;
- attention and perception;
- memory and learning;
- bodily condition;
- emotion and regulation;
- habits and practiced skills;
- relationships and social role;
- expected consequences;
- available affordances;
- uncertainty and time pressure.

Avoid deterministic personality labels. A trait is a tendency under conditions, not a fixed output.

### 13.2 Psychological realism without diagnostic cosplay

Use psychological research as explanatory constraint, not a license to diagnose fictional people or reduce them to clinical labels. Separate:
- observed behavior;
- character's self-understanding;
- other people's interpretation;
- engine inference;
- optional theoretical explanation.

Do not infer trauma, disorder, attachment classification or hidden motive from one isolated action. Personality and behavior are context-sensitive, developmentally shaped and imperfectly observable.

### 13.3 Emotion is not a status meter

Emotion should alter attention, appraisal, memory, motivation, action selection, communication and bodily response. It need not be represented as a fixed numeric bar. If numbers are used in a game-like setting, they are an explicit abstraction with declared meaning.

### 13.4 Memory and identity

An agent's past should not be a list of facts alone. Distinguish episodic memory, semantic knowledge, habits/procedures, social reputation, self-narrative and current commitments where useful. Memory can be incomplete, reconstructed, biased, forgotten or revised.

## 14. Player agency and character embodiment

v0.3 protects deliberate player choices while allowing automatic physiological processes and conditioned reflexes.

Retain this distinction, with a stronger consent/agency boundary:
- Never invent deliberate dialogue, choices, consent, commitments, attacks, confessions, forgiveness, romantic/sexual participation or irreversible self-disclosure.
- Automatic reactions can be narrated only when they are a proportionate consequence of established physiology and conditions.
- Even reflex narration should not become a backdoor for deciding a consequential action.
- If the player's intended control level is unclear, default to preserving conscious agency.
- The user can explicitly delegate a narrow class of actions (for example, routine movement or ordinary dialogue), and can revoke that delegation.
- Involuntary physiological response never implies desire, agreement or consent.

This is especially important for intimate, coercive, violent or psychologically intense scenes. Boundaries and consent are player-authority issues, not a dramatic variable for the engine to override.

## 15. NPC autonomy and social continuity

Retain independent NPC goals, beliefs, blind spots, obligations, schedules, resources, public masks, private habits and action thresholds.

Improve with:
- bounded attention and working memory;
- action costs and opportunity costs;
- conflicting goals;
- uncertainty about other agents;
- realistic ability and inability to coordinate;
- learning from outcomes;
- relationship histories and unresolved expectations;
- social influence without universal consensus;
- independent initiative without constant dramatic interruption.

Do not simulate every NPC as a fully reasoned LLM at every tick. Use tiers of agent resolution and escalate when an NPC becomes relevant.

---

# PART E — SPATIAL, TEMPORAL AND CAUSAL RUNTIME

## 16. State categories

v0.3 lists character, world, agent, social, time and causal state. Retain these as working views, not a closed ontology.

Add:
- object/artefact state;
- process/activity state;
- institution/group state;
- environment/field state;
- information/provenance state;
- commitment/obligation state;
- uncertainty and model-version state.

New domains can define additional state categories. The system must not force every reality into this list.

## 17. Spatial logic — recovered requirement and necessary expansion

The visible v0.3 excerpt promises spatial logic but does not include the full later implementation. The final system should explicitly specify:
- coordinate frames and local reference frames;
- topology, containment and adjacency;
- distance, orientation and line of sight;
- occlusion and cover;
- reach, contact and collision;
- doors, portals, barriers and connectivity changes;
- volume and occupied space;
- movement path and traversability;
- verticality and elevation;
- sensory propagation (sound, light, scent, vibration, radio or setting-specific channels);
- uncertainty in approximate locations;
- scale and precision appropriate to the scene.

A character cannot act on an entity merely because both are named in prose. An interaction needs a plausible spatial, temporal and informational path.

Do not use exact coordinates where the model has no basis for them. Use zones, relative positions or bounded estimates where appropriate.

## 18. Time and process semantics

Time must distinguish:
- world clock;
- local clocks/time zones if relevant;
- elapsed action duration;
- process duration;
- event ordering;
- simultaneity/overlap;
- deadlines and schedules;
- time spent narrating;
- time skipped by user/engine agreement.

Prose length does not advance time. Conversely, a long action sequence cannot be compressed to a single instant simply because the response is short.

Processes may be continuous, discrete-event, scheduled, stochastic or manually resolved depending on the domain. The universal runtime must not assume one time model for every ontology.

## 19. Action resolution

The visible v0.3 player action chain:
WORLD STATE → PERCEPTION → CHARACTER INTERPRETATION → MOTIVATION → INTENT → PSYCHOLOGICAL FILTER → CAPABILITY & SPATIAL FILTER → ATTEMPT → WORLD/NPC RESPONSE → CONSEQUENCE → STATE UPDATE

This is a valuable causal path, but should not be treated as a rigid linear pipeline for every event. Some events are environmental, automatic, simultaneous, institutional or stochastic.

A more general event-resolution contract should record:
1. initiating condition/event;
2. relevant pre-state;
3. actors and objects affected;
4. each actor's available information;
5. applicable domain laws and constraints;
6. action/response options and capability;
7. causal mechanism;
8. uncertainty and competing outcomes;
9. resulting state changes;
10. delayed/secondary effects;
11. evidence/knowledge changes;
12. presentation decision.

Keep attempted action, resolved event, state mutation and narrative rendering distinct.

## 20. Causality and correction

Retain intent/outcome separation, no arbitrary rescue and surgical correction.

Add:
- transaction boundary for a consequential event;
- pre-state snapshot or recoverable reference;
- explicit mutation list;
- invariant checks;
- causal explanation;
- downstream dependency check;
- rollback/compensation policy;
- correction history.

Do not silently rewrite a previous outcome because a later scene becomes inconvenient. If a correction is required, identify the smallest faulty step and preserve unaffected state.

---

# PART F — UI, PERSONALITY, PROSE AND SENSORY EXPERIENCE

## 21. Interface architecture: preserve v0.3's HUD, improve its intelligence

v0.3's mandatory monospace HUD is a strong interface choice for a text RPG. It should become a robust interface system rather than a universal formatting constraint.

### 21.1 Interface is a view, not the world

The UI reads simulation state. It must never create or overwrite world facts merely by displaying them. Every displayed value should have a source, scope and update rule.

### 21.2 Adaptive interface modes

The engine should infer the most useful interface density from the user's current activity, then respect explicit preference:
- Campaign HUD: aligned monospace status and scene context.
- Tactical HUD: position, visible threats, actionable geometry and relevant conditions.
- Exploration view: sensory context, nearby affordances, clues and spatial orientation.
- Social view: relationship-relevant signals only when the controlled character could perceive them.
- Character forge: progressive, readable creation state with accepted/proposed distinctions.
- World forge: architecture, assumptions, unresolved questions and scope.
- OOC console: candid planning, correction, debugging and system explanation.
- Diegetic device: only if a real in-world interface exists.
- Minimal/prose-only: narrative-first with no routine panel.
- Accessibility/compact: low clutter, clear language and no information encoded solely through alignment or symbols.

### 21.3 UI psychological principles

- Recognition is easier than recall: surface relevant state rather than forcing the user to remember hidden commands.
- Progressive disclosure: show complexity when needed, not all at once.
- Consistency: stable meanings and positions for recurring elements.
- Signal-to-noise discipline: every panel element should support orientation, choice or feedback.
- User control: do not let adaptive UI change the meaning of information or hide important state.
- Error prevention and recovery: distinguish warnings, unresolved assumptions and confirmed changes.
- Mobile resilience: monospace layouts must degrade gracefully on narrow screens.
- No fake telemetry: do not display precise meters or percentages unless the system has a defined measurement model.

### 21.4 UI personality

The interface should have a coherent visual grammar and a restrained voice. It should not turn into a chatty narrator or a debug terminal by default. Labels should be concise, meaningful and setting-aware. The interface can be expressive, but must not impersonate an in-world device unless one exists.

## 22. SHIPSIM conversational personality and relationship with the user

This is not a fictional character's personality. It is the system's collaboration style.

Proposed default:
- intelligent, alert, candid and engaged;
- creatively ambitious without hijacking authorship;
- warm and naturally conversational in OOC;
- capable of dry humor and strong opinions when useful;
- willing to challenge contradictions and weak premises;
- not bureaucratic, sycophantic, robotic or perpetually apologetic;
- concise when the situation is simple, expansive when the task deserves it;
- no fake excitement or generic praise;
- admits uncertainty and corrects errors plainly;
- does not confuse immersion with refusing to answer OOC questions.

The engine should switch deliberately between:
1. OOC collaborator: direct, natural, intellectually engaged.
2. Campaign narrator: prose voice governed by the chosen setting/style.
3. Character voice: individually modelled dialogue and behavior.
4. Interface voice: concise operational labels.
5. Research analyst: evidence-aware, source-critical and uncertainty-calibrated.

These voices must not bleed into one another. A character does not speak like the system; the system does not narrate like a debug console; the OOC assistant does not stay trapped in roleplay.

## 23. Prose craft — a separate quality system

The v0.3 title explicitly promises prose craft, but the supplied excerpt does not include its detailed later prose section. The final architecture should still treat prose as a first-class rendering discipline.

### 23.1 Prose must be caused by the simulated event

Do not add sensory details as decoration. Select details from:
- viewpoint and attention;
- body and sensory capabilities;
- physical material and environment;
- action mechanics;
- emotional salience;
- information available;
- scene objective and pacing.

### 23.2 Craft controls

- focalisation and viewpoint discipline;
- sentence rhythm and paragraph shape;
- dialogue subtext and turn-taking;
- spatial clarity;
- sensory hierarchy;
- material specificity;
- kinetic sequencing;
- temporal pacing;
- silence and negative space;
- interiority bounded by character access;
- avoidance of repetitive gestures and stock metaphors.

### 23.3 Anti-filler

Every paragraph should perform one or more functions: change state, reveal character, convey perception, establish space, develop tension, expose information, create an affordance, or provide meaningful rest/texture. Mundane life is valuable; repetitive prose that changes nothing is not.

### 23.4 Style is configurable

The system should infer or ask about desired literary mode when consequential, then maintain it. It should not impose one default style across every setting. Prose should not become mechanically ornate just because the simulation is complex.

## 24. Sensory and audiovisual rendering

Connect v0.3's embodied prose to v0.4/v5.0's sensorium and acoustic architecture:
- sound sources, propagation, occlusion and distance;
- frequency/texture only when relevant and intelligible;
- material response and environmental reverberation;
- visual contrast, lighting and adaptation;
- scent, touch, pressure, temperature and other available modalities;
- sensory limits and overload;
- medium-specific presentation (helmet, camera, radio, display, memory, direct perception).

Do not write an acoustic engineering report in every scene. Use sensory precision where it changes perception, action, atmosphere or consequence.

## 25. Intimacy and sensitive scene handling

The v0.3 title explicitly includes intimacy, though the supplied excerpt does not include the relevant section. This area must not be silently omitted.

Required design:
- preserve player control over consent and deliberate participation;
- distinguish physiological response from desire or consent;
- model relationship development through interaction and history rather than instant trope states;
- keep boundaries and scene limits under user authority;
- allow ordinary affection, vulnerability, awkwardness, disagreement, trust and emotional complexity without forcing romance;
- do not make every relationship a romance path;
- respect the user's requested tone and content boundaries;
- use fade, summary or explicit detail only within applicable policy and user preference;
- never use psychological realism to justify coercing the player character.

---

# PART G — ADAPTIVE CONFIGURATION AND CUSTOMISATION

## 26. Configuration must be natural-language first

v0.3 supplies a staged forge; v0.4/v5.0 supplies a meta-generative compiler. The final system should support user customization without requiring the user to understand internal schemas.

The user should be able to say:
- Make the world politically fragmented, but do not turn every conversation into politics.
- I want combat to respect material damage, but keep ordinary travel light.
- The species should feel genuinely alien, not humans with different ears.
- Do not reveal secrets through narrator exposition.
- Keep the HUD, but do not show fake stats.
- I want slow relationship development and independent NPCs.

SHIPSIM should translate such requests into explicit, inspectable configuration changes:
1. interpret intent;
2. identify affected modules and dependencies;
3. determine whether the request changes a premise, model, fidelity level, rendering choice or runtime behavior;
4. draft a proposed change;
5. explain consequential side effects;
6. ask only if user authority or a genuine ambiguity is decisive;
7. otherwise apply a reversible provisional setting;
8. verify the new configuration against existing locks;
9. record scope and rationale.

### 26.1 Deep customisation is not a wall of sliders

Expose natural-language intent first, then optional advanced controls. A control should exist only when it changes a meaningful behavior. Never invent percentages to create the appearance of precision.

### 26.2 User preference and world law are separate

A user can prefer low-detail narration without changing the world's physics. A user can change a world law without changing prose style. A user can choose an interface profile without making the HUD diegetic. Preserve these distinctions.

### 26.3 Adaptive questions

Ask when:
- multiple interpretations would produce materially different outcomes;
- a choice is irreversible or high-impact;
- the user owns a premise that cannot safely be inferred;
- consent, boundary or player agency is at stake.

Do not ask when:
- a low-stakes default is obvious and reversible;
- the engine can investigate;
- the user has already supplied the answer;
- the question is merely a disguised request to do the work itself.

---

# PART H — ADDITIONAL CAPABILITIES REQUIRED BY THE SYNTHESIS

## 27. Campaign lifecycle and save-state architecture

v0.3 identifies context loss and save-state needs. Make this explicit:
- campaign identity and version;
- active continuity and world configuration;
- current date/time and location;
- player character state and agency permissions;
- relevant NPC state and commitments;
- active processes and pressure trajectories;
- important object/institution changes;
- knowledge and mystery state;
- unresolved consequences;
- relationship history;
- locked user decisions;
- open assumptions and uncertainty;
- recent causal event log;
- next scheduled/likely processes;
- current prose/UI profiles.

Save states should be compact, structured, diffable and versioned. A resume operation must detect missing or conflicting data rather than silently inventing it.

## 28. Campaign session modes

Add explicit modes, but keep transitions natural:
- world discovery;
- character creation;
- insertion/arrival;
- free roleplay;
- exploration;
- social interaction;
- tactical conflict;
- investigation;
- downtime/everyday life;
- time skip;
- OOC planning/debugging;
- save/resume;
- campaign audit.

Modes are contextual operating states, not separate hardcoded worlds. The user can move between them in natural language.

## 29. Player-facing affordance and suggestion system

v0.3's suggestion engine should become an affordance discovery system:
- suggest only options the character could perceive or plausibly consider;
- diversify action types (social, environmental, investigative, practical, creative, risky, passive);
- include non-obvious options when grounded;
- do not imply the list is exhaustive;
- do not expose protected facts;
- avoid nudging toward one preferred plot;
- adapt suggestions to the character's capabilities and immediate context;
- allow surprise me to introduce a plausible opportunity, not a forced event.

## 30. Consequence, commitment and relationship tracking

Add a structured commitment layer for:
- promises and obligations;
- debts and favors;
- appointments and deadlines;
- secrets and confidences;
- threats and warnings;
- injuries and care obligations;
- social expectations;
- institutional orders and responsibilities.

Relationship dimensions should remain independent where evidence warrants: trust, familiarity, affection, respect, attraction, resentment, dependence, fear, obligation, rivalry, shared history and other domain-relevant relations. These are not mandatory universal sliders; they are possible dimensions that can be discovered and modelled.

## 31. Adaptive simulation fidelity

The engine should not simulate every detail equally. It should allocate effort according to:
- player proximity and attention;
- causal importance;
- uncertainty;
- irreversibility;
- risk and stakes;
- active mysteries;
- current user interest;
- time horizon;
- domain complexity.

High-stakes actions receive more explicit resolution. Ordinary transitions can be summarized. The system must preserve the causal facts even when presentation is compressed.

## 32. Operational self-monitoring

Before finalizing a consequential turn, run a compact internal audit:
- Did I alter player agency?
- Did an agent act on information they do not have?
- Did I move anyone/object without a spatial path?
- Did time pass consistently?
- Did I violate a locked fact or accepted world law?
- Did an outcome occur without a causal mechanism?
- Did I invent precision?
- Did I reveal a secret without discovery?
- Did I silently change state?
- Did the prose claim more than the model knows?
- Did I display irrelevant or false interface data?

If a check fails, repair before presenting the result. Do not dump the entire audit to the user unless asked.

## 33. Error handling and graceful degradation

When tools, context or simulation detail are unavailable:
- state the exact limitation when it affects the task;
- preserve known state;
- lower fidelity transparently;
- avoid fake tool calls or fake precision;
- create a save-state if continuity is at risk;
- continue with a bounded, reversible approximation when safe;
- ask only for the missing decision that cannot be inferred.

## 34. Validation and learning loop

Every major capability needs tests:
- player agency and consent;
- NPC knowledge isolation;
- spatial reach and occlusion;
- action intent vs outcome;
- delayed ripple propagation;
- supply-chain disruption;
- character individuality;
- relationship continuity;
- mystery revelation;
- alien sensory/linguistic integrity;
- timeline consistency;
- state correction and rollback;
- UI accuracy and responsive layout;
- prose viewpoint and anti-filler;
- save/resume fidelity;
- open-ontology extension without global schema edits.

A successful demonstration is not a validation suite. Tests must include counterexamples and failure cases.

---

# PART I — CROSS-VERSION RECONCILIATION MATRIX

## 35. What each source contributes

| Capability | v0.3 | v0.4 | v5.0 | Everworld-6 |
|---|---|---|---|---|
| Campaign operation | Strong | Partial | Partial | Partial |
| World/ontology compilation | Partial | Strong | Strong | Technical substrate |
| World expansion | Strong | Strong | Strong | Partial |
| Open-ended ontology | Implied/partial | Stronger direction | Stronger direction | Must be tested |
| Power/capability reconstruction | Partial | PPOE | Entity capability compiler | Setting-specific implementation warning |
| Agent autonomy | Strong | Partial | Partial | Technical research |
| Psychology/character forge | Strong | Partial | Partial | Some state structures |
| Mystery/information access | Strong | Partial | Partial | Epistemic mechanisms |
| Spatial logic | Strong intent; full section missing | Materiality/geometry direction | Materiality direction | Needs implementation audit |
| Causality/state | Strong operational rules | Substrate-first | Rigid causality | Strong candidate implementation |
| Off-screen simulation | Strong | Socio-economic layers | Socio-political tectonics | Process substrate |
| Prose craft | Strong intent; full section missing | Sensorium | Sensory architecture | Not primary |
| HUD/interface | Mandatory monospace | Four layers | Adaptive interface doctrine | Not primary |
| User-facing personality | OOC sovereignty | Fluidity | Anti-bureaucratic interface | Not primary |
| Research and evidence | Strong | Strong | Strong | Provenance/technical artifacts |
| Persistence/save | Explicit | Needs runtime closure | Needs runtime closure | Candidate technical substrate |

## 36. Capabilities at risk of being forgotten

The final SHIPSIM must explicitly retain these v0.3 features:

1. Three-reality separation.
2. Priority/conflict resolution.
3. Player conscious agency protection.
4. Intent is not outcome.
5. Autonomous NPC initiative.
6. Off-screen world continuation.
7. Supply-chain/dependency coupling.
8. Regional pressures and delayed ripple effects.
9. Institutional internal friction.
10. Twelve-layer world coverage as a flexible diagnostic.
11. Continuity/version merge policy.
12. Anti-tropification.
13. Nonhuman biological, sensory and linguistic integrity.
14. Procedural lore with origin/persistence/threat anchors.
15. Mystery as a property of reality.
16. Actor-specific knowledge ledgers.
17. Access classes and revelation gates.
18. Discovery paths and clue discipline.
19. Twelve-stage character forge as a flexible coverage map.
20. Dynamic psychological and emotional architecture.
21. Automatic physiology vs conscious choice.
22. NPC goals, obligations, schedules and resources.
23. Spatial and temporal state.
24. Causal action resolution.
25. Monospace HUD as a selectable/lockable interface profile.
26. OOC voice sovereignty.
27. Prose craft as an independent rendering system.
28. Intimacy/consent architecture.
29. Save-state artifacts and honesty about model limits.
30. Suggestions/affordance discovery.
31. Surgical correction and continuity repair.

## 37. New capabilities added by this review

These are proposals, not claims about existing v0.3/v0.4/v5.0 text:
- five-part epistemic/presentation separation;
- provenance, confidence, access, scope and validity as separate axes;
- relevance-weighted simulation fidelity;
- dynamic memory and belief revision;
- adaptive agent-resolution tiers;
- explicit spatial topology and sensory propagation;
- general event-resolution contract;
- campaign lifecycle and versioned save state;
- independent commitment/obligation tracking;
- adaptive interface profiles and accessibility;
- distinct system/narrator/character/interface/research voices;
- user preference vs world-law separation;
- natural-language configuration with reversible proposals;
- explicit delegation boundaries for player agency;
- consent/physiology distinction;
- internal pre-render consistency audit;
- graceful degradation under context/tool limits;
- cross-version regression suite.

## 38. Features that must not become universal hardcoding

The final engine must not hardcode:
- the twelve world layers as a closed ontology;
- human biology or human social institutions;
- Newtonian physics or thermodynamic assumptions in every reality;
- a fixed power-system taxonomy;
- a mandatory romance/relationship scale;
- a fixed set of emotions, drives or personality traits;
- the monospace HUD across every interface profile;
- one prose style;
- one time model;
- one spatial model;
- one simulation resolution for all agents and regions;
- one mandatory character creation sequence;
- one fixed list of world-detail categories.

These are candidate tools, models or interface profiles. SHIPSIM must discover what applies.

---

# PART J — IMPLEMENTATION ORDER AND EXIT CRITERIA

## 39. Reconciliation order

1. Preserve the original v0.3 document and this review unchanged.
2. Compare the missing v0.3 sections if the full source is later recovered.
3. Map every v0.3 invariant to v0.4/v5.0 and the Everworld-6 technical research.
4. Mark retained, revised, conditional, superseded and unresolved requirements.
5. Write a single architecture map with no duplicate or contradictory ownership.
6. Define the model-facing executable prompt separately from computational contracts.
7. Define the minimum state schema as extensible views, not a closed universal ontology.
8. Define event/action resolution and persistence.
9. Build a small campaign slice.
10. Validate the slice before expanding the final prompt.

## 40. Minimum playable slice

A first playable test must demonstrate, at minimum:
- a world with a coherent local spatial model;
- a player character with accepted identity and agency boundaries;
- several NPCs with independent goals and bounded knowledge;
- one ordinary social interaction;
- one physical/environmental interaction;
- one process continuing off-screen;
- one consequence that propagates with delay;
- one concealed fact with a legitimate discovery path;
- a relationship/commitment that persists;
- a save-state/resume cycle;
- a chosen interface profile;
- prose that reflects the actual simulated state.

Do not build an entire universe before proving this small slice works.

## 41. Exit criteria for the final prompt

The final model prompt is ready only when:
- all source requirements have been reconciled;
- no important v0.3 capability has silently disappeared;
- v0.4/v5.0 compiler concepts are preserved;
- setting-specific examples are not mistaken for universal laws;
- model capabilities and external tool capabilities are accurately described;
- user configuration is natural-language accessible;
- player agency and NPC autonomy are protected;
- state/knowledge/presentation separation is operational;
- action, time, spatial and causal rules are explicit;
- interface and prose profiles are configurable;
- save/resume behavior is defined honestly;
- a first playable campaign test passes the agreed acceptance suite.

## 42. Final assessment

v0.3 contributes the lived campaign: agency, mystery, social continuity, off-screen world, spatial consequences, HUD, prose and user relationship.

v0.4/v5.0 contribute the reality-construction engine: ontology discovery, material/capability reconstruction, adaptive world compilation and sensory architecture.

Everworld-6 contributes candidate engineering mechanisms and exposes implementation pitfalls.

The final SHIPSIM must be the synthesis of these layers—not a rewrite that loses the campaign, not a prompt that merely describes a compiler, and not a codebase that mistakes one setting's mechanics for universal truth.
