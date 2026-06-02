# MineProof

MineProof is a Codex skill for extracting reusable proof assets from curated theoretical papers and using them for project-level theorem planning, Level 3 proof-module extraction, human-in-the-loop proof repair, and paper-level proof drafting.

It is designed for theory-heavy research workflows where the goal is not a generic literature review, but a structured pipeline from papers to reusable proof modules and eventually to proof plans or LaTeX proof drafts.

## What MineProof Does

- Builds coarse proof-oriented paper maps and theorem maps.
- Selects entry results and candidate proof modules for a research idea or target theorem.
- Extracts Level 3 paper-draft proof modules from theoretical papers.
- Tracks reusable proof components, dependencies, assumptions, transfer risks, and gaps.
- Supports human-in-the-loop proof construction one proof work unit at a time.
- Produces proof plans, proof state, gap notes, and conditional LaTeX proof drafts.

## Core Workflow

```text
Curated papers
  -> coarse_extract_paper
  -> paper_map.md / theorem_map.md

Project idea or target theorem
  -> select_for_project
  -> theory_target_map.md / claim_triage.md / selected_theorems.md / fine_extraction_plan.md

Selected proof module
  -> fine_extract_proof_module
  -> proof_module_card.md / proof_component_map.md / proof_dependency_notes.md

Target theorem + proof modules
  -> draft_proof_from_modules
  -> proof_plan.md / proof_work_units.md / proof_state.md / proof_gap_notes.md / proof_draft.tex
```

## Installation

Copy or clone this folder into your Codex skills directory under the folder name `mineproof`, for example:

```text
C:\Users\<you>\.codex\skills\mineproof
```

The required skill entry file is:

```text
SKILL.md
```

## Repository Contents

```text
SKILL.md
agents/
workflows/
templates/
```

Local test papers, datasets, and private research notes should not be committed. The `.gitignore` excludes local `DROBSS/` test materials and `DROBSS.zip`.

## Default Principle

```text
Plan first.
Adapt explicitly.
Work one proof unit at a time.
Use human review for research choices.
Draft only with gap labels.
```

