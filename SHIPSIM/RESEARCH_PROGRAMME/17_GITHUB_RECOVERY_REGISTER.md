# GitHub Recovery Register — SHIPSIM and Related Sources

[ID: SRC-17]
[STATUS: ACTIVE / INITIAL RECOVERY PASS]
[DATE: 2026-12-25]
[UPSTREAM: GitHub repository trees, branches, path history and file reads]
[DOWNSTREAM: RP-05, GHF-16, architecture reconciliation]
[EVIDENCE: DIRECT REPOSITORY INSPECTION]

## 1. Repositories inspected

### Primary SHIPSIM host
Repository: https://github.com/idesmond11p7/EverWorlds-The-Finales-Series
Default branch: main
Observed main commit at inspection: 08c971a0b984360d7f730ce5ce2b7326734d7b09
Relevant branch created for this programme: shipsim/research-programme-2026-12

### Related technical substrate
Repository: https://github.com/idesmond11p7/Everworld-6
Default branch: main
Contains a substantial forensic and implementation package described in GHF-16.

### Setting ontology and canon reference
Repository: https://github.com/idesmond11p7/The-Lorekeeper
Default branch: main
Contains setting-specific ForeverWorlds / Ur-Worlds ontology records.

### Archive and provenance
Repository: https://github.com/idesmond11p7/The-Ledger
Default branch: main
Contains project records; preserve archive/provenance role.

## 2. Primary SHIPSIM path history

GitHub path history for SHIPSIM returned the following relevant commits:
- 2026-11-11 18:06:26 UTC — 08c971a0b984360d7f730ce5ce2b7326734d7b09 — “Add SHIPSIM v0.2 targeted regression tests”
- 2026-11-11 18:05:47 UTC — d0ec95f5697eb6890ad924387aabed95076565c5 — “Add SHIPSIM executable prompt candidate v0.2”
- 2026-11-11 16:25:07 UTC — 3a117a2f94b784f6395fdbcec1fc380fa7d5c899 — “Add SHIPSIM executable prompt candidate v0.1”
- 2026-11-11 15:40:04 UTC — 63da4cf0bc1e1f2be08e84761dd2874faa4ccae0 — “Add isolated SHIPSIM successor architecture workstream”

The parent tree before the first SHIPSIM workstream commit was inspected and contained no path matching SHIPSIM. The next historical tree contains the SHIPSIM directory and its earlier documents.

## 3. Important recovery finding

The v0.4 and v5.0 source documents were **not located in the inspected primary repository path history**. The available v0.4/v5.0 material remains the user-supplied, interleaved excerpt recorded in RP-05.

This is a bounded finding, not proof that no copy exists anywhere. It means:
- the current primary repository history does not provide a clean recovered v0.4/v5.0 file;
- the excerpt must not be represented as a complete original document;
- older v0.1/v0.2 material remains historical support;
- related Everworld-6 documents are separate technical work, not substitute v0.4/v5.0 artifacts.

## 4. Branch inspection

The primary repository branch listing at inspection contained:
- akame-rpg-ccv3-research
- archive/opaque-2026-09-25
- main
- shipsim/research-programme-2026-12

No separate branch explicitly named v0.4 or v5.0 was present in that listing.

## 5. Search coverage and limitations

- Repository search for SHIPSIM under the inspected account did not return another repository with that name.
- Text searches for SHIPSIM v0.4, SHIPSIM v5.0, PPOE and six-pass world compiler in Everworld-6 returned no matches.
- Text search for SHIPSIM in The-Lorekeeper and The-Ledger returned no matches.
- Search indexing can miss content; recursive tree and file inspection are stronger for known repositories, but the account-wide repository list has not been exhaustively paged through every possible private/unlisted source.

## 6. Current programme branch

Branch: shipsim/research-programme-2026-12
All research programme documents are being added in SHIPSIM/RESEARCH_PROGRAMME/.
Main branch has not been modified by this programme.

## 7. Next recovery operations

1. Inspect full commit trees and historical versions of each SHIPSIM v0.1/v0.2 document.
2. Read the complete old executable prompt and validation addendum, then classify reusable behavior versus superseded behavior.
3. Inspect all relevant commits and implementation notes in Everworld-6, not only main-branch snapshots.
4. Inspect Lorekeeper provenance and source authority before using it as a test fixture.
5. Search the remaining account repositories if additional project names or links are discovered.
6. Ask for original v0.4/v5.0 source files only if no repository or archive route recovers them; do not block all other work on that gap.
