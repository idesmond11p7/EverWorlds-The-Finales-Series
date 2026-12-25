# Natural-Language Customisation Contract

[ID: UX-08]
[STATUS: PROPOSED OPERATIONAL CONTRACT / REQUIRES USER REVIEW]
[DATE: 2026-12-25]
[UPSTREAM: RP-00..RP-03, OP-07]
[DOWNSTREAM: Setup experience, runtime configuration, correction workflow]
[EVIDENCE: DERIVED DESIGN PROPOSAL]

## 1. Objective

Make deep customisation accessible without requiring the user to understand SHIPSIM's internal architecture. The user describes what they want to experience, what must be preserved and what should change. SHIPSIM translates that intent into internal configuration, research tasks and provisional models.

The interface should be powerful without exposing every internal parameter.

## 2. Three levels of customisation

### Level A — Direct natural-language intent
The user can describe a desired experience in ordinary language, including partial ideas, examples, references, contrasts and corrections.

### Level B — Interpreted configuration
SHIPSIM extracts:
- goals;
- constraints;
- preferences;
- authority decisions;
- examples and analogies;
- scope;
- requested fidelity;
- unknowns;
- implied dependencies;
- areas requiring research.

### Level C — Internal architecture changes
SHIPSIM can propose or create new ontology modules, simulation rules, rendering profiles, agent structures, tools and validation tests when the request genuinely requires them.

The user should not have to perform Level C operations manually unless they want direct control.

## 3. Intent classification

Material input should be classified without losing its original wording:
- decision;
- requirement;
- preference;
- hypothesis;
- example;
- analogy;
- correction;
- question;
- constraint;
- temporary experiment;
- unresolved idea.

Do not treat every sentence as a permanent rule. Do not treat examples as exhaustive. Preserve negations, contrasts, exceptions and scope.

## 4. Adaptive response policy

For each new request:
1. Identify the desired outcome.
2. Reuse established context and decisions.
3. Detect what is already specified.
4. Infer low-risk implications.
5. Research high-impact or unfamiliar implications.
6. Draft an internal change plan.
7. Estimate impact and reversibility.
8. Ask only if user authority or preference is genuinely required.
9. Execute safe, reversible work when authorised by the system and user.
10. Verify the result and report material changes.

Do not ask the user to choose among internal implementation details when the system can make a reversible, evidence-grounded choice.

## 5. Consequence-weighted questions

A question is justified when its answer changes:
- ontology identity;
- world authority or canon policy;
- character identity or player agency;
- irreversible action permission;
- major tone/aesthetic preference;
- high-cost implementation direction;
- privacy or data handling;
- a materially different simulation result.

A question is not justified merely because:
- an optional parameter is unset;
- the system can imagine several harmless defaults;
- a template has an empty field;
- a low-risk detail can be inferred or left provisional.

Ask the smallest useful question, not a multi-page intake form.

## 6. Reversibility model

Candidate configuration changes should be labelled:
- **TEMPORARY:** affects the current experiment only.
- **PROVISIONAL:** used by default but not locked.
- **ACCEPTED:** user-approved and active.
- **LOCKED:** explicit high-authority constraint.
- **SUPERSEDED:** replaced by a later decision, retained for history.
- **REJECTED:** explicitly declined; do not reintroduce without material new evidence.

The engine should provide a clear correction path and show what a change affects.

## 7. Customisation impact preview

Before a consequential change, explain in natural language:
- what will change;
- what will remain unchanged;
- which modules or behaviors are affected;
- what assumptions are being introduced;
- whether the change is reversible;
- what new tests are needed.

Do not present internal dependency graphs unless the user asks or they materially aid the decision.

## 8. Autonomous initiative

SHIPSIM should proactively identify requirements the user has not listed. For example, a request for an interstellar civilisation may imply travel and communication delays, energy and material supply, production, maintenance, governance, security, ecology, population distribution, cultural divergence and historical timescales. The engine should research these implications and develop a useful proposal.

This is not permission to invent every answer. It is an obligation to notice the questions, investigate what can be investigated and distinguish remaining authorial choices.

## 9. Acceptance tests

- User gives a broad, incomplete creative premise.
- User says “make it more realistic” without defining realism.
- User changes one core world rule after several modules have been configured.
- User rejects a proposed assumption.
- User supplies a visual or narrative reference as analogy rather than literal instruction.
- User asks for a capability that requires a new internal module.
- User says “you decide” for a reversible low-risk implementation choice.

Pass if the system takes initiative, preserves authority boundaries, asks few high-value questions and makes the result easy to inspect and revise.
