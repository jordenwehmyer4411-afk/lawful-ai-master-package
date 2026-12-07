# MANIFEST — Lawful AI Master Package

Built 2026-12-07 by order of the owner: one package an AI can be handed to build the best Lawful AI to his exact standard — **looks, knowledge, and function**. Read `03-BRIEF/README-FOR-THE-AI.md` first, then the blueprint.

## Contents

| Section | What is in it | Counts |
|---|---|---|
| `00-BLUEPRINT/` | **LAWFUL-AI-COMPLETE-BLUEPRINT.pdf** — the complete blueprint: the product, the fidelity law, the thinking requirement and five-layer architecture, the knowledge and its gate, the 42-probe test and scoring law, the approved looks, and the build commission. 17 pages. Author: Lawful Awareness | SHA-256: `34fb7d46708d8686c5e3e1a623c05a97caed5917d1663bbfcd6f1b3667296786` |
| `01-KNOWLEDGE/` | The full knowledge library: 17 corpus ZIPs (base library, 11 expansion collections with the archive collection shipping as text + embeddings, extracted source texts, the full-read guide library, and the per-file provenance manifests), plus `KNOWLEDGE-MANIFEST-AND-COMPLETENESS-AUDIT.md` and the ingestion `status/` snapshot | **42,579 documents / 818,444 chunks / 162,653 aliases**; 2,318,050,191 bytes in this section |
| `02-CONTEST/` | The test: `probes-runA.json` (42 probes, verbatim), `probes-runB.json` (42 variant probes), `DEFECT-AND-BATTERY.md` (the defect record and scoring law) | 42 + 42 probes |
| `03-BRIEF/` | `README-FOR-THE-AI.md` — the cover brief to the receiving AI | 1 file |
| `05-GITHUB/` | The text form of this package, laid out for the public GitHub repository `lawful-ai-master-package`: README, the blueprint in markdown, the brief, the contest files, and this manifest. The heavy knowledge data stays in the Drive ZIP; the repo points to it | 7 files |

## Verification

- Corpus counts match the knowledge manifest inside `01-KNOWLEDGE/`: 42,579 documents, 818,444 chunks. Every chunk is an exact substring of its source document (build-time verbatim gate); per-file provenance (original path + SHA-256) is in `provenance-manifests.zip`.
- The blueprint PDF's SHA-256 is recorded above; verify it after any transfer.

## Named exclusions and pending items (nothing silent)

- **The Hermes instance seed (`.hermes-structured/`) is NOT in this package.** It is one specific agent instance's profile/config seed, not needed to build Lawful AI, and its config values could not be re-verified line by line at this build, so it was excluded rather than risk carrying credential material. No credentials, API keys, or secrets are anywhere in this package.
- **828 audio/video files** (about 19 GB) are pending transcription and join the library later, as their own delivery.
- The archive collection (32,127 documents / 733,556 chunks) is loaded but was **not yet gate-verified** at package build: the full-load report and ship gate are still owed. See the completeness audit in `01-KNOWLEDGE/`.
- Derivative works built from the materials are excluded from the corpus by the owner's standing rule; they are not source material.
