# Research Method and Toolchain Plan

[ID: RP-03]
[STATUS: ACTIVE / TOOL DISCOVERY AND RESEARCH STANDARD]
[DATE: 2026-12-25]
[UPSTREAM: RP-00..RP-02]
[DOWNSTREAM: All research work packages and implementation]
[EVIDENCE: WORKING PLAN; tool availability must be checked in the active environment]

## 1. Principle

SHIPSIM should use the right method for the question. It should not browse because browsing is available, use code because code is available, or call a model because a model is available.

The system must distinguish:
- discovery: finding candidate concepts, sources, tools or explanations;
- verification: checking claims against authoritative evidence;
- synthesis: relating evidence and deriving a model;
- execution: changing files, state, code or external systems;
- evaluation: determining whether the result actually works.

These are different operations and require different evidence.

## 2. Research workflow

### Step 1 — Frame the question
Translate the user's intention into a concrete question without narrowing away important ambiguity. Record the exact user wording when it carries a design constraint.

### Step 2 — Determine the knowledge domain
Identify likely disciplines, but allow multiple and unfamiliar domains. State why each is relevant. Do not use domain labels as a substitute for understanding.

### Step 3 — Identify what would count as evidence
Examples:
- empirical claim → peer-reviewed research, systematic review, dataset or authoritative scientific body;
- engineering behavior → standards, technical documentation, validated measurements and failure reports;
- historical claim → primary records and specialist historical scholarship;
- software capability → official documentation, reproducible test or source code;
- aesthetic claim → perceptual research where relevant, plus contextual design analysis and user evaluation;
- fictional canon → primary work and explicitly authoritative creator/source material.

### Step 4 — Search broadly, verify narrowly
Use discovery searches to locate candidates. Verify important claims at their source. Prefer primary sources for specifications and direct evidence; use reviews and textbooks for synthesis. Track publication date, version, context and scope.

### Step 5 — Compare and challenge
Look for disagreement, counterexamples, confounds, hidden assumptions, selection effects and domain boundaries. Do not count repeated secondary summaries as independent confirmation.

### Step 6 — Build a provisional model
State components, relations, boundaries, mechanisms, state changes, uncertainties and predictions. Label the model's evidence status.

### Step 7 — Operationalise
Explain how the finding changes SHIPSIM's behavior, data, interface, tools or tests. If no operational implication exists, it may be background knowledge rather than a priority.

### Step 8 — Test
Construct examples that should succeed, fail and expose edge cases. Compare expected observations with actual behavior.

### Step 9 — Record and maintain
Store source, claim, interpretation, model, decision, test and dependency separately. Revisit when sources, architecture or evidence change.

## 3. Source quality and evidence handling

Use a claim-level evidence record:
- claim ID and exact wording;
- source title, author/organisation, date and version;
- source type and primary/secondary status;
- URL or repository path;
- relevant section/page/line;
- scope and population/context;
- methods and limitations;
- direct support, partial support or contradiction;
- confidence and review date;
- SHIPSIM component affected.

Do not treat a source's prestige as proof that every claim in it is correct. Evaluate the method and relevance.

Avoid:
- citation laundering;
- unsupported extrapolation;
- outdated technical documentation;
- cherry-picked findings;
- fabricated citations;
- confusing correlation with causation;
- turning a hypothesis into a rule;
- treating a benchmark score as proof of general intelligence.

## 4. Tool categories to investigate

This is a capability map, not a claim that every product is currently connected or available.

### A. Repository and version-control tools
GitHub repository browsing, file reads/writes, branches, commits, diffs, issues, pull requests, actions and release records.

Use for: provenance, source recovery, architecture versioning, reviewable changes and regression history.

### B. Web and scholarly research
Search engines, publisher sites, scholarly indexes, standards bodies, government/academic resources and official product documentation.

Use for: current facts, literature discovery, technical standards, software capabilities and specialist references.

### C. Structured knowledge and retrieval
Databases, full-text search, embeddings/vector retrieval, graph databases, metadata catalogues and citation managers.

Use for: locating relevant evidence and maintaining traceable relationships. Retrieval must not silently promote a result into truth.

### D. Computation and modelling
Python, numerical libraries, symbolic mathematics, notebooks, simulation packages, statistical tools and domain-specific solvers.

Use for: calculations, parameter exploration, reproducible experiments and models whose assumptions can be inspected.

### E. Software engineering and testing
Git, CI, unit/integration tests, property-based testing, static analysis, schema validation, profilers, logs and observability.

Use for: implementation reliability, regression detection and reproducible execution.

### F. Visual and spatial tools
Diagramming, 2D/3D modelling, CAD, image analysis, animation, rendering, GIS and visual prototyping.

Use for: geometry, spatial continuity, silhouette, material design, visual testing and environmental reconstruction.

### G. Audio tools
Waveform and spectrum analysis, audio libraries, spatial audio tools, synthesis, sound libraries and playback evaluation.

Use for: acoustic models, sound staging, auditory cues and sensory presentation.

### H. Human evaluation
Usability tests, structured roleplay sessions, expert review, author review, blind comparison and qualitative feedback.

Use for: measuring whether the system is understandable, engaging and useful. Automated metrics cannot replace lived evaluation.

## 5. Tool selection policy

Before using a tool, answer:
1. What exact uncertainty or operation does it address?
2. Is it authoritative for this task?
3. What data will be sent to it?
4. Can the result be independently checked?
5. Does the action read, create, modify, publish or delete?
6. Is there a safer or more reproducible alternative?
7. What happens if it fails or returns partial data?

Prefer read-only inspection before mutation. For repository changes, use a branch and small, reviewable commits. For external actions, respect permissions and require explicit approval where needed.

## 6. Model/tool division of labor

Language models are useful for interpreting ambiguous intent, generating hypotheses, comparing explanations, drafting candidate models and rendering narrative. They are not reliable substitutes for deterministic state storage, exact arithmetic, source verification or reproducible execution.

Use deterministic code for:
- exact arithmetic and unit conversion;
- state transitions that must be repeatable;
- schedule and inventory accounting;
- schema validation;
- constraint checking;
- event ordering where explicit rules exist;
- regression tests.

Use retrieval for:
- finding source-backed facts;
- recalling project decisions;
- locating relevant prior research;
- resolving provenance.

Use human judgment for:
- authorial choices;
- values and taste;
- ambiguous creative intent with materially different outcomes;
- acceptance of major proposed ontology changes;
- final evaluation of emotional and aesthetic quality.

Use the model for:
- interpreting natural language;
- proposing relevant research paths;
- integrating heterogeneous evidence;
- explaining trade-offs;
- constructing provisional representations;
- narrative rendering within the verified state.

## 7. Adaptive research depth

Research depth should scale with consequence, novelty and uncertainty:
- Low consequence + familiar concept: concise retrieval and provisional model.
- High consequence + familiar concept: source verification and explicit limits.
- Low consequence + unfamiliar concept: exploratory hypotheses and low-cost clarification.
- High consequence + unfamiliar concept: multiple sources, competing models, targeted questions and validation before dependent simulation.

Do not force the user through a research interview. The engine should investigate first and ask only when a user-owned decision or unresolved distinction materially changes the result.

## 8. Tool registry requirements

For every connected tool, record:
- name and provider;
- current availability and authentication state;
- supported actions and exact schemas;
- read/write/destructive capabilities;
- input/output formats;
- limits, rate limits and failure modes;
- data sensitivity and permission requirements;
- verification method;
- fallback route;
- date last checked.

A tool's existence in a catalogue does not mean it is connected, authorised or suitable.

## 9. Research output package

Every completed research package should include:
1. Executive finding.
2. Exact question and why it matters.
3. Key concepts and operational definitions.
4. Evidence table with source quality and limitations.
5. Competing explanations.
6. Model implications.
7. Proposed implementation.
8. Tests and failure conditions.
9. Unknowns and decisions needed.
10. Bibliography and retrieval metadata.
