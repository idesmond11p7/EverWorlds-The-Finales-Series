# Epistemic Separation and Persistence Model

[ID: EP-09]
[STATUS: PROPOSED OPERATIONAL CONTRACT / REQUIRES ARCHITECTURE REVIEW]
[DATE: 2026-12-25]
[UPSTREAM: RP-00..RP-03, OP-07]
[DOWNSTREAM: State model, continuity manager, agent cognition, renderer]
[EVIDENCE: DERIVED DESIGN PROPOSAL]

## 1. The central problem

A simulation can know something that a character does not. A character can believe something false. A player can be shown an interface value that the character never sees. A narrator can omit a fact without making it cease to exist. A source can establish a claim about canon without proving that the simulated character knows it.

If these information states collapse into one text context, omniscience, continuity errors and accidental spoilers become likely.

## 2. Proposed knowledge planes

### Reality/model plane
The current best representation of what exists and what has happened in the simulated reality. It contains uncertainty and source status; it is not metaphysical certainty.

### Agent epistemic plane
For each agent: observations, testimony, memories, beliefs, confidence, misunderstandings, suspicions, unknowns and information channels.

### Player knowledge plane
What the player has been told or has directly observed through the interface. This may exceed or differ from the controlled character's knowledge.

### Presentation plane
What the current response renders, hides, summarises, delays or frames. Omission from prose does not erase state.

### Evidence/provenance plane
Where each material claim originated, what supports it, what conflicts with it and which interpretations depend on it.

These planes must be related but not merged.

## 3. Proposed claim record

A material claim may carry:
- stable identifier;
- proposition/content;
- scope and context;
- originator/source;
- time asserted and applicable time;
- evidence links;
- status: established, researched, inferred, proposed, unknown or conflicted;
- confidence or uncertainty representation where meaningful;
- affected entities/events/models;
- visibility permissions;
- supersession and correction history.

Avoid numerical confidence where the number has no calibrated meaning. Qualitative confidence may be more honest.

## 4. Agent knowledge updates

An agent may acquire information through:
- direct perception;
- communication or testimony;
- records, media or instruments;
- inference from known observations;
- institutional access;
- memory or prior experience.

Every knowledge update should have a plausible channel and timing. The system should track not only what an agent knows, but how they came to know it and whether they may have misunderstood.

## 5. Temporal distinction

Separate:
- when an event occurred;
- when it was observed;
- when information was communicated;
- when a belief was formed or revised;
- when the simulator recorded or corrected it;
- when the player was shown it.

This is especially important for delayed communication, unreliable testimony, historical reconstruction and large-scale settings.

## 6. Persistence components

Candidate persistent records:
1. world/setting definition;
2. current world state;
3. entity and agent definitions;
4. agent-specific memory and belief;
5. event history;
6. source and evidence register;
7. user decisions and constraints;
8. provisional assumptions;
9. unresolved questions and conflicts;
10. presentation preferences;
11. active plans and commitments;
12. test outcomes and known defects.

Use stable identifiers and small update units. Do not rewrite a complete world document for a local state change.

## 7. Correction and dependency propagation

A correction should:
1. preserve the original claim and correction wording;
2. identify the affected record;
3. determine whether it is a factual correction, interpretation change, retcon or rule change;
4. identify downstream events and models;
5. mark affected outputs stale;
6. re-evaluate only the dependent scope;
7. preserve unaffected history;
8. record the repair and regression tests.

A correction is not complete merely because the latest prose uses the new fact.

## 8. Uncertainty and conflict

Unknown, inferred and conflicted are not synonyms.
- UNKNOWN: insufficient evidence.
- INFERRED: a reasoned but non-authoritative conclusion.
- CONFLICTED: incompatible claims remain active.
- PROVISIONAL: a working assumption used for progress.
- RETRACTED: a previously held claim is withdrawn.
- SUPERSEDED: replaced by a later or higher-authority claim.

Do not resolve conflicts by averaging incompatible sources or selecting the most recent text without checking authority.

## 9. Acceptance tests

- Two agents witness different parts of an event.
- An agent receives false testimony.
- A character learns a secret after a communication delay.
- The player sees a status panel the character cannot see.
- The narrator withholds an event's cause for suspense.
- A user corrects an earlier location or relationship fact.
- Two source authorities disagree about a setting rule.
- A long session resumes from a saved snapshot and event log.

Pass if reality/model state, agent knowledge, player knowledge, presentation and provenance remain distinguishable and consistent.
