# Tool Landscape and Integration Options

[ID: TL-18]
[STATUS: INITIAL VERIFIED LANDSCAPE / NO STACK SELECTED]
[DATE: 2026-12-25]
[UPSTREAM: RP-02, RP-03, GHF-16]
[DOWNSTREAM: Runtime design, prototype selection, tool registry]
[EVIDENCE: OFFICIAL DOCUMENTATION AND REPOSITORY INSPECTION]

## 1. Decision rule

No single framework is SHIPSIM. Tools solve particular classes of problems. SHIPSIM must own the conceptual contracts and decide which tool is appropriate for each job.

The current landscape is a set of candidates to test, not a locked technology stack. Selection depends on the minimum playable prototype, actual host, performance, cost, reliability, portability, licensing and user experience.

## 2. Model and agent orchestration

### OpenAI Responses API — model/tool interface candidate
Official documentation:
- https://developers.openai.com/api/docs/guides/function-calling
- https://developers.openai.com/api/docs/guides/tools
- https://developers.openai.com/api/docs/guides/tools-connectors-mcp
- https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling

The current API documentation describes function tools with JSON schemas, custom text tools, built-in web/file/code/computer-use tools, remote MCP servers and programmatic tool orchestration. Tool calling is an application-controlled loop: model requests a tool, application executes it, tool output returns to the model, and the model continues. The application remains responsible for permissions, execution, validation and limits.

**SHIPSIM use:** research, repository operations, domain-tool access, structured action proposals, and multi-step orchestration.

**Risks:** tool calls are not proof of correct results; schemas can constrain or distort unfamiliar concepts; model/tool availability varies by model and deployment; untrusted tool output needs validation; side effects need permission and recovery.

### LangGraph — stateful agent workflow candidate
Official documentation: https://docs.langchain.com/oss/python/langgraph/overview

LangGraph describes itself as a low-level orchestration runtime for long-running stateful agents. It supports graph-defined workflows, deterministic and model-driven steps, persistence/checkpointing, streaming and human-in-the-loop pauses.

**SHIPSIM use:** explicit research and compilation workflows, durable checkpoints, human review at consequential decisions, recoverable multi-step tasks.

**Boundary:** it orchestrates workflows; it does not itself define the ontology, causal semantics, character cognition or simulation truth.

### Temporal — durable workflow execution candidate
Official documentation:
- https://docs.temporal.io/durable-execution
- https://docs.temporal.io/temporal

Temporal documents durable workflow execution, event history and recovery after transient failures or process restarts.

**SHIPSIM use:** long-running research/compilation jobs, durable external operations, scheduled work and recovery from tool/network failure.

**Boundary:** durable orchestration is not a world simulator. It does not decide what a character can do or what a fictional law means.

**Selection question:** LangGraph and Temporal address overlapping but different concerns. Prototype a small workflow in each only if durable orchestration is a demonstrated need; do not adopt both by default.

## 3. Agent-based and discrete-event simulation

### Mesa — agent-based modelling candidate
Official documentation: https://mesa.readthedocs.io/stable/index.html

Mesa is a Python framework for building, analysing and visualising agent-based models. Its documented components include agent/model management, spatial grids, scheduling, browser-based visualisation and data collection. The current docs also include a discrete-event simulation tutorial.

**SHIPSIM use:** research experiments for population behavior, institutions, ecology, social interaction, cooperation, competition and emergent macro-patterns.

**Boundary:** Mesa is a research/simulation framework, not a ready-made believable NPC brain or natural-language roleplay runtime. Its agent rules must be authored and validated.

### SimPy — process-based discrete-event simulation candidate
Official documentation: https://simpy.readthedocs.io/en/stable/

SimPy models active processes using Python generator functions and events in a simulation environment. Its event dispatcher orders events by simulation time, priority and event ID. It is useful for resource contention, queues, transport and process scheduling.

Its own project description notes that it does not provide specialised continuous-simulation features. Do not mistake discrete-event process scheduling for a continuous physical solver.

**SHIPSIM use:** logistics, production, travel schedules, queues, resource contention, communication networks and long-duration processes where discrete events are the right abstraction.

## 4. Knowledge representation and graph systems

### W3C OWL 2
Official standard: https://www.w3.org/TR/owl2-overview/

OWL 2 is a logic-based ontology language with formal semantics for classes, properties, individuals and data values. It supports machine reasoning about consistency and implicit knowledge.

**SHIPSIM use:** optional formal modules for domains whose concepts fit OWL's representational assumptions; source-aligned domain ontologies; interoperability.

**Boundary:** OWL is not a universal representation of all possible realities. A formal ontology language cannot guarantee that its vocabulary matches an unfamiliar ontology. It should be one available representation, not the engine's compulsory metamodel.

### JSON-LD 1.1
W3C Recommendation: https://www.w3.org/TR/json-ld11/

JSON-LD provides a JSON-based serialization for linked data, intended to integrate with web applications and services.

**SHIPSIM use:** portable exchange of linked semantic records and source-backed knowledge.

**Boundary:** serialization format is not ontology discovery, reasoning or simulation semantics.

### Neo4j property graph and Graph Data Science
Official documentation:
- https://neo4j.com/docs/getting-started/graph-database/
- https://neo4j.com/docs/graph-data-science/current/introduction/

Neo4j's property graph represents nodes, typed directed relationships and properties. Graph Data Science provides graph algorithms and machine-learning pipelines, with documented maturity tiers.

**SHIPSIM use:** exploratory relationship graphs, provenance navigation, dependency queries, social networks and graph analytics.

**Risks:** a property graph's required relationship typing and labels may encourage premature classification; graph storage does not by itself enforce rich temporal, causal or epistemic semantics. Benchmark against relational/event-store alternatives before selecting.

## 5. Persistence and transaction foundations

### PostgreSQL WAL
Official documentation: https://www.postgresql.org/docs/current/wal-intro.html

PostgreSQL documents write-ahead logging as recording changes before data pages are written, enabling recovery through redo after a crash.

**SHIPSIM use:** durable state and event storage, crash recovery, transactional writes.

**Boundary:** database WAL is a storage recovery mechanism. It is not equivalent to SHIPSIM's semantic causal ledger. A database transaction can be atomic while the model's causal explanation is wrong.

### SQLite
Official documentation: https://www.sqlite.org/docs.html

SQLite should be evaluated for a local prototype where deployment simplicity matters. Its transaction, WAL and JSON features may be useful, but concurrency, file handling, migration and long-running multi-user needs must be measured.

**Selection question:** local single-user prototype, hosted multi-user service and distributed simulation may need different storage choices. Do not overengineer the first slice.

## 6. Visual and material design tools

### Blender Python API
Official documentation: https://docs.blender.org/api/current/

Blender's Python API exposes scene, mesh, particle, rendering, data and tool operations. It can support reproducible asset generation and inspection.

**SHIPSIM use:** geometry studies, vehicle/creature silhouettes, material tests, spatial layouts, lighting and rendered references.

**Boundary:** Blender is an authoring/rendering tool, not a physical truth engine. A rendered object does not prove its material or mechanical behavior.

### Other tools to evaluate
- Godot or another real-time engine for interactive spatial prototypes and visualisation.
- CAD tools for engineered structures and assembly logic.
- GIS tools for planetary/geographic scale.
- Audio analysis and spatial-audio tools for acoustic staging.
- Blockbench and similar tools for low-poly/game-asset pipelines.

These require separate evaluation against the target output and device constraints.

## 7. Research and evidence tools

- GitHub: source recovery, branching, diffs, commits, review and regression history.
- Scholarly search/indexes: discovery of research papers; each record still requires source screening.
- Official standards/documentation: authoritative interface and behavior contracts.
- Python/notebooks: reproducible calculations, data analysis, experiments and model comparisons.
- Automated tests and CI: repeatable validation of code and invariants.
- Human review: creative authority, usability, prose quality, immersion and value judgments.

The initial Consensus research thread demonstrated the value and risk of scholarly discovery: it returned useful sources, but a fetched record also exposed an AI-coauthored speculative paper that should not be treated as foundational peer-reviewed evidence. Every research tool therefore needs an evidence-screening step.

## 8. Proposed layered tool architecture

This is a candidate architecture, not an approved stack:

1. **Model interface:** one or more language models with structured tool calling.
2. **Orchestration:** explicit workflow runtime for long-running, recoverable tasks.
3. **Research:** web, scholarly search, official docs and repository retrieval.
4. **Knowledge:** source register plus flexible graph/relational representations as appropriate.
5. **Simulation:** domain-specific deterministic solvers and agent-based/discrete-event tools where justified.
6. **Persistence:** transactional state/event storage with snapshots and provenance.
7. **Validation:** unit, property-based, integration, adversarial and long-horizon tests.
8. **Presentation:** prose renderer plus optional visual, audio, spatial and interface tools.
9. **Human authority:** author decisions, irreversible choices, values, aesthetic acceptance and review.

Do not assume that one framework should own all nine layers.

## 9. Tool evaluation protocol

For each candidate, create a small proof-of-capability:
- exact problem it solves;
- minimal example;
- integration cost;
- data model constraints;
- determinism/reproducibility;
- failure and recovery behavior;
- latency and resource use;
- licensing and deployment;
- observability and testability;
- portability and exit cost.

Keep a tool only if it solves a demonstrated problem better than a simpler alternative.

## 10. Immediate experiments

1. Model one agent's schedule and a shared resource in Mesa.
2. Model a delayed process and resource queue in SimPy.
3. Compare a small SHIPSIM relation/provenance dataset in SQLite/PostgreSQL and a graph database.
4. Test JSON-LD/OWL as optional exports for a domain that fits their semantics.
5. Prototype a durable research workflow in LangGraph; compare with Temporal only if recovery requirements justify it.
6. Define a model-tool call contract with explicit approval, schema validation and result verification.
7. Generate a simple scene/asset with Blender scripting and compare it with a manually authored reference.
8. Build one CI test that proves a state invariant and one that proves an agent cannot access an unobserved fact.

## 11. Sources

- OpenAI, Function calling: https://developers.openai.com/api/docs/guides/function-calling
- OpenAI, Tools: https://developers.openai.com/api/docs/guides/tools
- OpenAI, MCP servers: https://developers.openai.com/api/docs/guides/tools-connectors-mcp
- OpenAI, Programmatic Tool Calling: https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling
- LangGraph overview: https://docs.langchain.com/oss/python/langgraph/overview
- LangGraph persistence: https://docs.langchain.com/oss/python/langgraph/persistence
- Temporal durable execution: https://docs.temporal.io/durable-execution
- Mesa documentation: https://mesa.readthedocs.io/stable/index.html
- SimPy documentation: https://simpy.readthedocs.io/en/stable/
- W3C OWL 2: https://www.w3.org/TR/owl2-overview/
- W3C JSON-LD 1.1: https://www.w3.org/TR/json-ld11/
- Neo4j graph database: https://neo4j.com/docs/getting-started/graph-database/
- Neo4j Graph Data Science: https://neo4j.com/docs/graph-data-science/current/introduction/
- PostgreSQL WAL: https://www.postgresql.org/docs/current/wal-intro.html
- Blender Python API: https://docs.blender.org/api/current/

## 12. Status

Official documentation was consulted for the listed candidates on 2026-12-25. No candidate has been installed, benchmarked, integrated or selected by this document. All stack choices remain open.
