# Workflow: Coarse Extract Paper

## Purpose

This workflow performs a first-pass, coarse-grained extraction of proof assets from a theoretical paper.

The goal is not to summarize the paper as a standard literature review, nor to reconstruct all proofs in detail. The goal is to convert the paper into a structured proof-asset index that can support later idea-driven screening, fine-grained extraction, and proof drafting.

This workflow produces two core outputs:

* `paper_map.md`, using `templates/paper_map.md`
* `theorem_map.md`, using `templates/theorem_map.md`

The `paper_map.md` file captures the paper-level mathematical setting, main results, proof architecture, potentially reusable proof assets, and candidate proof modules.

The `theorem_map.md` file captures the theorem-level structure of the paper, including main theorems, propositions, corollaries, important lemmas, their assumptions, proof roles, dependencies, reusability, candidate proof-module boundaries, and fine-extraction priority.

---

## When to Use

Use this workflow when the user provides one or more theoretical papers and wants to build a reusable proof-asset index.

Typical use cases include:

1. The user provides a single theoretical paper and asks for a structured proof-oriented extraction.
2. The user provides a folder of curated papers and wants to preprocess them for later research use.
3. The user wants to identify which theorems, propositions, or lemmas may be useful for future proof construction.
4. The user wants to build a coarse index before deciding which parts of the paper deserve fine-grained extraction.
5. The user has not yet specified a concrete research idea but wants to prepare reusable theoretical assets.

This workflow may also be used when the user provides a research idea, but its primary role remains paper-level and theorem-level indexing.

---

## Inputs

The input may include:

* A PDF file.
* A LaTeX source file.
* Extracted paper text.
* Notes derived from a paper.
* A folder containing multiple theoretical papers.
* An optional user-specified research focus or idea.

If a research focus is provided, use it only to help prioritize potentially relevant results. Do not ignore other reusable proof assets merely because they are not directly aligned with the current focus.

---

## Outputs

Generate the following files:

```text
paper_map.md
theorem_map.md
```

Use the corresponding templates:

```text
templates/paper_map.md
templates/theorem_map.md
```

If the user provides multiple papers, create one pair of files for each paper.

Recommended file organization:

```text
papers/
  paper_id/
    paper_map.md
    theorem_map.md
```

---

## Reading Priority

For long papers, do not start by reading every appendix proof line by line. Prioritize the following sections:

1. Title and abstract.
2. Introduction and contribution statements.
3. Problem formulation or model setup.
4. Assumptions.
5. Main theoretical results.
6. Proof overview, if available.
7. Theorem, proposition, corollary, and lemma statements in the main text.
8. Appendix theorem and lemma statements.
9. Selected proof sketches only when needed to understand dependencies or proof architecture.

The goal is to identify the proof structure, not to fully reconstruct all arguments.

---

## Procedure

Follow these steps.

### Step 1: Identify the Paper-Level Mathematical Setting

Extract the paper’s general mathematical setting.

Record:

* General problem class.
* Main mathematical objects.
* Observed data, inputs, decisions, estimators, policies, or algorithms.
* Unknown parameters, latent objects, functions, distributions, or structures.
* Objective, loss, criterion, equilibrium concept, or target quantity.
* Constraints, structural assumptions, or asymptotic regime.

Use general theoretical language rather than application-specific descriptions whenever possible.

---

### Step 2: Extract the Main Results

Identify the paper’s main theoretical results.

Classify each major result by type, such as:

* Consistency.
* Convergence rate.
* Regret bound.
* Oracle inequality.
* Asymptotic normality.
* Lower bound.
* Approximation guarantee.
* Computational complexity.
* Perturbation bound.
* Concentration inequality.
* Identification result.
* Equilibrium characterization.
* Structural theorem.
* Stability result.
* Duality or reformulation result.

For each main result, record its informal claim, conclusion, key assumptions, rate or bound if available, and role in the paper.

---

### Step 3: Summarize the Proof Architecture

Describe the high-level proof strategy of the paper.

Focus on proof structure rather than narrative exposition.

Identify whether the proof relies on components such as:

* Problem reformulation.
* Objective or error decomposition.
* Uniform convergence.
* Concentration or deviation bounds.
* Curvature, identifiability, or restricted eigenvalue arguments.
* Perturbation analysis.
* Coupling or comparison.
* Induction, recursion, or contraction.
* Primal-dual or duality arguments.
* Martingale or stopping-time arguments.
* Lower-bound construction.
* Algorithmic termination or complexity analysis.
* Rate assembly.

The output should make clear how the paper’s major results are connected through these proof components.

---

### Step 4: Identify Potentially Reusable Proof Assets

Identify proof assets that may be useful beyond the paper itself.

A proof asset may be:

* A proof decomposition.
* A technical lemma.
* A theorem template.
* A concentration argument.
* A coupling construction.
* A stability argument.
* A perturbation bound.
* A lower-bound construction.
* A dual reformulation.
* A curvature or identifiability argument.
* An algorithmic complexity argument.
* A probability-event construction.
* A rate-assembly technique.

For each potentially reusable asset, record:

* Asset name.
* Asset type.
* Original role in the paper.
* Potential future use.
* Required assumptions.
* Fine-extraction priority.

Do not extract every local technical lemma. Prioritize components that are structurally important, technically nontrivial, or likely to be reused.

When a theorem, proposition, lemma, or component appears especially useful, mark the likely proof module it belongs to. At coarse-extraction time this should be only a tentative boundary, not a full proof reconstruction.

If the module appears necessary for later paper-level proof drafting, recommend `Level 3: Paper-Draft Proof Module`. Use this only as a coarse recommendation; the final depth and module boundary are confirmed during fine extraction.

---

### Step 5: Build the Theorem Map

Create a theorem-level index of the paper.

Include:

* Main theorems.
* Important propositions.
* Important corollaries.
* Structurally important lemmas.
* Highly reusable technical lemmas.

For each result, record:

* Label or identifier.
* Location.
* Result type.
* Informal statement.
* Formal objects involved.
* Required assumptions.
* Main conclusion, rate, or bound.
* Proof dependencies.
* Role in the paper.
* Reusability.
* Candidate proof module, if visible.
* Recommended extraction depth, if visible.
* Fine-extraction priority.
* Notes for future fine extraction.

It is not necessary to include every minor appendix lemma unless it is structurally important or likely to be reused.

---

### Step 6: Assign Fine-Extraction Priority

Assign a fine-extraction priority to each major result or proof asset.

Use the following labels:

```text
High
Medium
Low
Skip
```

Use `High` when the result or component:

* Is central to the paper’s main theoretical contribution.
* Contains a nonstandard proof technique.
* Is likely to be reused in future theorem proving.
* Involves delicate assumptions, quantifiers, event structures, rates, or dependencies.
* Would be difficult for an LLM to reconstruct reliably from general knowledge.

Use `Medium` when the result or component:

* Is useful but relatively standard.
* May be reused locally.
* Supports a main theorem but is not itself the main bottleneck.
* Should be revisited only if it becomes relevant to a later idea.

Use `Low` when the result or component:

* Is mostly routine.
* Is paper-specific.
* Has limited transfer potential.
* Is only needed for local technical completeness.

Use `Skip` when the material is:

* Pure background.
* Experimental or empirical only.
* Routine algebra.
* Constant tracking.
* A local appendix detail with no apparent reuse value.

---

## General Rules

Follow these rules strictly.

1. Do not write a general literature review.
2. Do not produce a broad background summary unless it is needed to identify the mathematical setting.
3. Do not fully reconstruct proofs during coarse extraction.
4. Do not extract every local technical lemma.
5. Prioritize theorem structure, assumptions, proof dependencies, reusable proof assets, and candidate proof-module boundaries.
6. Distinguish paper-level framework relevance from component-level reusability.
7. Preserve important assumptions, quantifiers, rates, and dependencies when visible.
8. Mark uncertainty explicitly.
9. Do not silently generalize beyond the source paper.
10. If the paper is too long or parts are missing, state what was inspected and what remains uncertain.

---

## Length Guidance

For a typical paper:

* `paper_map.md` should be concise but informative.
* `theorem_map.md` should include all main results and only structurally important supporting results.

Avoid excessive detail during coarse extraction. The output should help decide what to read or extract next.

A useful coarse extraction should allow the user to answer:

1. What theoretical problem does this paper solve?
2. What are the main theorem-level entry points and candidate proof modules?
3. What proof architecture does the paper use?
4. Which components may be reusable?
5. Which results deserve fine-grained extraction?
