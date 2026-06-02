# Workflow: Select for Project

## Purpose

This workflow is used after the user has provided a project-level research context. Its purpose is to organize candidate theoretical targets, triage the proof difficulty of each claim, and select entry results and proof modules from existing coarse paper assets for later fine-grained extraction.

This workflow does not write final proofs. It does not re-summarize papers from scratch. It converts a project context into a structured set of theory-mining tasks.

This workflow produces four core outputs:

```text
theory_target_map.md
claim_triage.md
selected_theorems.md
fine_extraction_plan.md
```

* `theory_target_map.md` organizes the project context into candidate theoretical goals.
* `claim_triage.md` classifies each target claim by proof difficulty and determines whether it can be proved directly, by a standard template, with literature support, or is not yet ready.
* `selected_theorems.md` selects relevant entry results, candidate proof modules, and proof components from existing `paper_map.md` and `theorem_map.md` files.
* `fine_extraction_plan.md` specifies which minimal proof modules should be extracted in fine-grained detail and at what reconstruction depth.

---

## When to Use

Use this workflow when the user provides a project-level research context and wants MineProof to plan the theoretical proof work.

Typical inputs may include:

1. A developing research project.
2. A model setup.
3. An algorithm, estimator, policy, mechanism, or optimization method.
4. Empirical results, simulation results, data patterns, or observed phenomena.
5. Candidate theoretical results, conjectures, theorem structures, or proof ideas.
6. Existing coarse paper assets.
7. `paper_map.md` and `theorem_map.md` files generated from curated papers.

This workflow is especially useful when:

* The user has a model and method but is unsure which theoretical results should be proved.
* The user has proposed many possible theorems or lemmas and needs to identify which ones are provable or useful.
* The user wants to determine which claims can be proved directly by an LLM and which require literature-backed proof assets.
* The user wants to select theorem-level entry points and define the minimal proof modules needed for fine-grained extraction.
* The user wants to avoid having an LLM turn a proof outline into an unsupported full proof.

---

## Inputs

The input may include:

* `project_brief.md`.
* A natural-language project description.
* Model setup.
* Algorithmic or methodological description.
* Empirical or simulation results.
* Candidate theoretical claims or conjectures.
* A tentative theorem structure.
* Existing `paper_map.md` files.
* Existing `theorem_map.md` files.
* A folder of papers already processed by coarse extraction.

Recommended input structure:

```text
project_brief.md
papers/
  paper_id/
    paper_map.md
    theorem_map.md
```

If no formal `project_brief.md` is available, extract the project context from the user-provided description.

---

## Outputs

Generate the following files:

```text
theory_target_map.md
claim_triage.md
selected_theorems.md
fine_extraction_plan.md
```

Recommended file organization:

```text
project_workspace/
  theory_target_map.md
  claim_triage.md
  selected_theorems.md
  fine_extraction_plan.md
```

---

## Procedure

### Step 1: Parse the Project Context

Extract the core research context from the project materials.

Record:

* Project goal.
* Core mathematical model.
* Data, input, or observation structure.
* Unknown parameters, functions, distributions, structures, or mechanisms.
* Algorithm, estimator, policy, optimization procedure, or decision rule.
* Objective function, loss function, evaluation criterion, or target theoretical quantity.
* Information structure, such as offline, online, adaptive, partial feedback, or full information.
* Possible asymptotic regime.
* Empirical or simulation patterns.
* User-proposed candidate theoretical results.
* User-proposed proof ideas or theory structure.
* Available literature assets.

Do not immediately judge provability. Do not immediately match literature. First preserve the project’s intended theoretical direction.

---

### Step 2: Build the Theory Target Map

Convert the project context into a theory target map.

Write this to `theory_target_map.md`.

The theory target map should include:

1. The core mathematical setting of the project.
2. Candidate main theorems.
3. Candidate supporting claims.
4. Candidate technical lemmas.
5. Theoretical explanations for empirical phenomena, if applicable.
6. Algorithmic properties that may need to be proved.
7. Statistical properties that may need to be proved.
8. Optimization properties that may need to be proved.
9. Decision-theoretic, game-theoretic, or equilibrium properties that may need to be proved.
10. Missing definitions, assumptions, or theorem statements.

Possible theoretical targets include:

* Consistency.
* Convergence rate.
* Regret bound.
* Oracle inequality.
* Support recovery.
* Asymptotic normality.
* Computational complexity.
* Stability.
* Robustness.
* Identification.
* Lower bound.
* Perturbation bound.
* Dual reformulation.
* Algorithmic termination.
* Approximation guarantee.
* Structural characterization.
* Equilibrium characterization.

If a theoretical target is inferred by the model rather than explicitly proposed by the user, mark it as an `Inferred Candidate Claim`.

---

### Step 3: Decompose Theoretical Targets into Claims

Break candidate theoretical targets into more precise claims.

Each claim should ideally correspond to a theorem, proposition, lemma, or corollary.

For each claim, record:

* Claim ID.
* Claim name.
* Claim type.
* Informal statement.
* Expected conclusion.
* Supported main theorem.
* Required mathematical objects.
* Possible assumptions.
* Expected proof role.
* Whether the claim was user-proposed or inferred.

Avoid sending an overly broad theoretical target directly into proof drafting. Complex main theorems should be decomposed into supporting claims.

---

### Step 4: Perform Proof Difficulty Triage

For each claim, classify its proof difficulty.

Use one of the following four classes.

#### Class A: Directly Prove

The claim can be proved by an LLM with a complete and reliable short proof.

Typical cases include:

* Simple algebraic derivations.
* Standard norm inequalities.
* Direct uses of Cauchy-Schwarz, triangle inequality, Jensen’s inequality, Holder’s inequality, or similar tools.
* Basic matrix facts.
* Direct consequences of eigenvalue interlacing, Weyl’s inequality, PSD order, or related standard results.
* Direct proofs of convexity, Lipschitzness, monotonicity, or boundedness.
* Direct corollaries of known theorems.
* Short arguments that do not require complex event structures, rate assembly, or multi-layer lemma dependencies.

Action:

* Do not send this claim to literature fine extraction.
* It may be proved later during proof planning or proof drafting.
* Record the standard tools needed.
* If required conditions are not yet explicit, mark them as assumptions to verify.

---

#### Class B: Template-Based Prove

The claim can likely be proved using a standard proof template, but the required conditions must be verified.

Typical cases include:

* Standard concentration inequalities.
* Standard oracle inequalities.
* Standard perturbation arguments.
* Standard regret decompositions.
* Standard contraction arguments.
* Simple primal-dual or KKT arguments.
* Standard uniform convergence templates.
* Direct adaptations of known proof primitives.

Action:

* Fine-grained literature extraction is not always necessary.
* Record the proof template that may apply.
* Record the conditions that must be verified.
* If the conditions are unclear or the target setting has nonstandard features, reclassify the claim as Class C or include it in the fine-extraction plan.

---

#### Class C: Literature-Guided Prove

The claim cannot be reliably proved from general knowledge alone. It requires support from existing literature, entry results, proof modules, proof components, or fine-grained extraction.

Typical cases include:

* Convergence proof of a nonstandard algorithm.
* Complex support recovery.
* Proofs under adaptive data, filtrations, stopping times, or dependent samples.
* Sharp high-dimensional statistical rates.
* Complex empirical process or covering arguments.
* Nonstandard robust objectives, DRO arguments, duality, or reformulation steps.
* Sharp regret bounds.
* Minimax lower bounds.
* Main theorems that require multiple linked lemmas.
* Proof techniques that are themselves part of a paper’s theoretical contribution.

Action:

* Search the available `paper_map.md` and `theorem_map.md` files.
* Select relevant theorems, lemmas, or proof components.
* Record the selected items in `selected_theorems.md`.
* Add critical items to `fine_extraction_plan.md`.
* Fine-grained extraction is required before proof drafting.

---

#### Class D: Research Repair Needed

The available materials are insufficient to prove the claim, or the claim may be too strong, under-specified, or currently unsupported.

Typical cases include:

* The target theorem lacks clear mathematical objects.
* Key assumptions are missing.
* The claim may be false.
* The target rate appears stronger than what available tools can support.
* Existing literature frameworks do not match the target setting.
* A new technical lemma or counterexample analysis is needed.
* The proof depends on intermediate results that do not yet exist.

Action:

* Do not present the claim as established.
* Do not pretend that existing literature supports the claim.
* Mark the claim as `Research Repair Needed` in `claim_triage.md`.
* State what definitions, assumptions, weaker statements, proof components, or new lemmas are missing.
* Suggest repair options such as adding assumptions, weakening the conclusion, decomposing the claim, extracting deeper proof modules, switching proof routes, or creating proof work units.

---

### Step 5: Assign Theory Role and Proof Risk

In addition to proof difficulty, assign each claim a theory role and proof risk.

Theory Role should be one of:

```text
Core
Supporting
Auxiliary
Optional
```

* `Core`: a main theoretical contribution of the project.
* `Supporting`: an important intermediate result needed for a core theorem.
* `Auxiliary`: a technical or auxiliary result.
* `Optional`: an extension, robustness check, or nonessential theoretical result.

Proof Risk should be one of:

```text
Low
Medium
High
```

* `Low`: the proof route is clear and likely straightforward.
* `Medium`: the proof seems feasible but requires condition checking or literature support.
* `High`: the proof has significant uncertainty, transfer risk, or possible theoretical gaps.

This step should produce `claim_triage.md`.

---

### Step 6: Match Claims to Coarse Paper Assets

For all Class C claims, and for Class B or Class D claims that require confirmation, match the claims against existing `paper_map.md` and `theorem_map.md` files.

Perform matching at three levels.

#### 1. Paper-Level Match

Determine whether a paper’s overall framework can serve as a main reference for the target claim.

Record:

* Source paper.
* Framework relevance.
* Reason for relevance.
* Possible use.
* Limitations.

#### 2. Result-Level Match

Determine whether a theorem, proposition, corollary, or lemma from a paper directly supports the target claim.

Record:

* Target claim.
* Source paper.
* Source result.
* Result type.
* Expected use.
* Compatibility notes.

Treat the matched result as an entry point, not as the final extraction boundary. A theorem may require several propositions, lemmas, sublemmas, event constructions, or rate-assembly steps. A lemma may itself be the entry point for a reusable local proof module.

#### 3. Component-Level Match

Even if a paper’s overall framework is not relevant, check whether it contains a local proof component that may be useful.

Examples include:

* Concentration argument.
* Perturbation lemma.
* Coupling construction.
* Rate-assembly argument.
* Algorithmic complexity step.
* Stability argument.
* Duality reformulation.
* Lower-bound construction.

A paper may have:

```text
Paper-level relevance: Low
Component-level relevance: High
```

Do not ignore local proof components merely because the paper’s overall framework is not relevant.

#### 4. Proof-Module Match

For each important result-level or component-level match, identify the likely proof module that would need fine-grained extraction.

A proof module is the smallest connected proof subsystem that is sufficient to explain and transfer the key proof logic of an entry result. It may include:

* An entry theorem, proposition, lemma, or corollary.
* Supporting propositions, lemmas, sublemmas, or claims.
* A proof decomposition or reduction.
* A probability event structure.
* A rate, probability, or error assembly step.
* A construction, coupling, reformulation, or lower-bound argument.
* A small number of local technical facts that are necessary for the module to make sense.

A proof module should not include every appendix lemma by default. It should include only the dependencies needed to preserve the transferable proof logic.

Record:

* Entry result or component.
* Proposed module boundary.
* Included results or proof steps.
* Excluded local details and why they can be skipped.
* Transferable core logic.
* Transfer risk.

---

### Step 7: Select Entry Results and Candidate Proof Modules

Based on the matching results, select the entry results and candidate proof modules that require fine-grained extraction.

Select an item for fine extraction when:

* It supports a Class C claim.
* It is a bottleneck for the target theory.
* It uses a nonstandard proof technique.
* It involves delicate assumptions, quantifiers, rates, event structures, or dependencies.
* It must be transferred accurately from the source paper.
* An LLM is likely to produce an unreliable proof without it.
* It is a shared dependency of multiple target claims.
* It may become a reusable proof template or proof component.
* It has transfer risks that require checking the source proof.
* It sits at the root of a nontrivial proof dependency chain whose useful part must be extracted as a module.

Do not select an item for fine extraction if it is:

* Simple algebra.
* A standard inequality.
* Pure background.
* A one-off lemma tied only to local notation in the source paper.
* Already classifiable as Class A or straightforward Class B.

This step should produce `selected_theorems.md`.

In `selected_theorems.md`, distinguish:

* `Entry Result`: the theorem, proposition, lemma, corollary, or proof component that motivates extraction.
* `Candidate Proof Module`: the proposed minimal proof subsystem to extract.
* `Module Boundary`: what should be included and what should be excluded.
* `Extraction Depth`: default to Level 3 for modules needed to support paper-level proof drafting; use Level 2 only for routine or replaceable support; use Level 4 only when near-complete reconstruction is explicitly needed.

---

### Step 8: Generate the Fine Extraction Plan

Generate `fine_extraction_plan.md` from the selected assets.

The plan should specify:

* The proof module to extract.
* The entry result or proof component that motivates the module.
* Source paper and location.
* The target claim it supports.
* Why fine extraction is needed.
* The proposed module boundary.
* The intended extraction depth.
* What to examine during fine extraction.
* What information should be extracted.
* Which local appendix details should be ignored unless they become necessary.
* Whether there is transfer risk.
* Priority.

Fine extraction focus may include:

* Exact theorem statement.
* Exact assumptions.
* Proof decomposition.
* Key propositions, lemmas, and sublemmas inside the module.
* Event structure.
* Probability or rate assembly.
* Algorithmic details.
* Module boundary and omitted dependencies.
* Paper-draft proof details for bottleneck steps.
* Transfer conditions.
* Failure modes.
* Proof dependencies.
* Compatibility with the target project.

---

## Output File Descriptions

### `theory_target_map.md`

Records the project’s theory target map.

It should include:

* Source project.
* Core mathematical setting.
* Candidate main theorems.
* Candidate supporting claims.
* Candidate technical lemmas.
* Empirical phenomena that may need theoretical explanation.
* Candidate theory architecture.
* Theoretical bottlenecks.
* Missing definitions or assumptions.

---

### `claim_triage.md`

Records the proof difficulty triage for each claim.

It should include:

```text
Claim
Result Type
Theory Role
Difficulty Class
Proof Risk
Can LLM Prove Directly?
Needs Literature?
Reason
Next Action
```

---

### `selected_theorems.md`

Records the selected entry results, candidate proof modules, and proof components from existing literature assets.

It should include:

```text
Target Claim
Selected Paper
Entry Result / Component
Candidate Proof Module
Result Type
Relevance Type
Expected Use
Module Boundary
Extraction Depth
Compatibility Notes
Fine Extraction Priority
Reason for Selection
```

Relevance Type may include:

```text
Main framework
Direct theorem support
Analogous proof structure
Local proof component
Background only
```

---

### `fine_extraction_plan.md`

Records the fine-grained proof-module extraction tasks.

It should include:

```text
Task ID
Target Claim
Source Paper
Entry Result / Component
Proof Module Boundary
Extraction Depth
Extraction Focus
Reason for Fine Extraction
Expected Output
Priority
Transfer Risk
```

---

## Rules

1. Do not jump directly from a project brief to a proof draft.
2. Do not begin by matching literature. First organize theory targets and claims.
3. Do not treat vague user ideas as rigorous theorem statements.
4. If a claim is inferred by the model rather than explicitly proposed by the user, mark it as an inferred candidate claim.
5. Do not send all claims to literature fine extraction by default.
6. Class A claims should usually be proved directly later and should not require fine extraction.
7. Class B claims should first be associated with a proof template and verification conditions.
8. Class C claims require literature support or fine-grained extraction.
9. Class D claims should not proceed as completed proof claims; route them to proof repair, theorem refinement, deeper extraction, or human-reviewed work units.
10. Do not confuse paper-level relevance with component-level reusability.
11. Do not ignore local proof components simply because the paper’s overall framework is not relevant.
12. Do not treat a selected theorem as the automatic boundary of fine extraction. Use it as an entry point and define the proof module needed to transfer the key proof logic.
13. Default fine extraction to Level 3: Paper-Draft Proof Module when the module is needed for downstream proof drafting.
14. Do not extract all appendix lemmas by default. Include only the minimal connected dependency set needed for the module.
15. Every selection must include a reason.
16. If existing `paper_map.md` and `theorem_map.md` files are insufficient to decide relevance or module boundaries, mark that additional coarse extraction or source-paper checking is needed.
17. Do not claim that a target theorem is provable unless its key claims have been triaged and the required literature assets or proof modules have been identified.

---

## Length Guidance

For a typical project:

* `theory_target_map.md` should cover the main theoretical directions without excessive expansion.
* `claim_triage.md` should include all core claims and important supporting claims.
* `selected_theorems.md` should include only entry results and candidate proof modules that may plausibly support proof work.
* `fine_extraction_plan.md` should be an executable task list for proof-module extraction.

Avoid generating excessive low-value fine-extraction tasks.

After fine extraction is complete, use `workflows/draft_proof_from_modules.md` to adapt extracted proof modules into a target-project proof plan or proof draft.

---

## One-Sentence Summary

Given a project-level research context and existing coarse paper assets, this workflow first organizes candidate theoretical targets, then triages the proof difficulty of each claim, and finally selects entry results and minimal proof modules that require literature support and fine-grained extraction.
