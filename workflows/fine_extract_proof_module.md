# Workflow: Fine Extract Proof Module

## Purpose

This workflow performs fine-grained extraction of a selected proof module from a theoretical paper.

The goal is to produce proof assets detailed enough to support paper-level proof drafting for a target project. The workflow does not merely summarize a theorem, and it does not reconstruct every appendix line by default. It extracts the minimal connected proof subsystem needed to understand, transfer, and draft the key proof logic.

Default reconstruction depth:

```text
Level 3: Paper-Draft Proof Module
```

This means the extracted module should support a credible paper-level proof draft, not just a proof outline. Bottleneck arguments, nonstandard proof moves, event/rate assembly, and key dependency chains should be extracted in detail. Routine algebra, standard inequalities, and local notation-only appendix details may remain at Level 2 or be omitted with reasons.

---

## When to Use

Use this workflow after `select_for_project.md` has produced a `fine_extraction_plan.md`.

Typical use cases include:

1. A target claim requires literature-guided proof support.
2. A selected theorem, proposition, lemma, or proof component has a nontrivial dependency chain.
3. The user needs proof assets detailed enough to write a paper-level proof draft.
4. A proof module contains event structures, rate assembly, nonstandard decompositions, coupling, perturbation, lower-bound construction, or other difficult proof logic.
5. A later proof draft should avoid vague phrases such as "by standard arguments" where the original proof contains nonstandard work.

---

## Inputs

Inputs may include:

* `fine_extraction_plan.md`.
* `selected_theorems.md`.
* The source paper, PDF text, LaTeX source, appendix, or proof notes.
* Existing `paper_map.md` and `theorem_map.md`.
* The target project claim or theorem context.

The entry point may be a theorem, proposition, lemma, corollary, proof section, construction, or local proof component.

---

## Outputs

Generate the following files:

```text
proof_module_card.md
proof_component_map.md
proof_dependency_notes.md
```

Use the corresponding templates:

```text
templates/proof_module_card.md
templates/proof_component_map.md
templates/proof_dependency_notes.md
```

Recommended organization:

```text
project_workspace/
  proof_modules/
    module_id/
      proof_module_card.md
      proof_component_map.md
      proof_dependency_notes.md
```

These outputs are the primary inputs for `workflows/draft_proof_from_modules.md`.

---

## Reconstruction Depth Levels

Use the following depth levels when deciding how much detail to extract.

### Level 1: Proof Planning

Only records the high-level proof route. This is insufficient for MineProof's default fine extraction.

### Level 2: Transferable Proof Module

Records proof skeleton, main dependencies, assumptions, and transfer conditions. Useful for planning, but often too thin for paper-level proof drafting.

### Level 3: Paper-Draft Proof Module

Default level. Records enough detail to support writing a publishable-style proof draft:

* Exact statements and assumptions for included results.
* Main proof chain.
* Bottleneck lemma statements and proof details.
* Nonstandard decompositions or constructions.
* Event and probability structure.
* Rate, inequality, or error assembly.
* Transfer conditions and failure modes.
* Explicit gaps and verification needs.

### Level 4: Full Reconstruction / Audit Pack

Attempts to reconstruct the complete proof closure, including routine algebra, constants, local lemmas, and line-level details. Use only when explicitly requested or when a Level 3 module cannot support the intended proof draft without it.

---

## Procedure

### Step 1: Confirm the Entry Result

Locate the selected entry result or component.

Record:

* Label and source location.
* Result type.
* Informal statement.
* Formal objects.
* Required assumptions.
* Conclusion, rate, or bound.
* Target claim supported by this result.

Do not assume the entry result is the extraction boundary.

---

### Step 2: Read the Proof for Dependency Structure

Inspect the proof of the entry result and identify direct and indirect dependencies.

Look for:

* Referenced theorems, propositions, lemmas, corollaries, and sublemmas.
* Decompositions, reductions, or reformulations.
* Event constructions.
* Concentration, perturbation, coupling, curvature, duality, or lower-bound steps.
* Rate, probability, or conclusion assembly.
* Appendix results that are actually needed for the proof logic.

Produce a preliminary dependency graph.

---

### Step 3: Set the Proof Module Boundary

Define the smallest connected proof subsystem needed to support paper-level drafting.

Include a dependency when:

* The entry proof cannot be written credibly without it.
* It is a bottleneck argument.
* It contains nonstandard logic.
* It determines the final rate, probability, or structural conclusion.
* It carries assumptions that must be checked in the target project.
* It supports multiple steps or target claims.

Exclude a dependency when:

* It is routine algebra.
* It is a standard inequality or standard theorem application.
* It only tracks constants that do not matter for the target proof.
* It is local to the source paper's notation and not needed for transfer.
* It can be safely re-proved later from standard tools.

For every important exclusion, record the reason and the risk.

---

### Step 4: Assign Depth Within the Module

Assign extraction depth to each part of the module.

Default:

```text
Entry proof: Level 3
Bottleneck propositions / lemmas: Level 3
Event / rate assembly: Level 3
Routine standard facts: Level 2 or Skip
Local appendix details: Level 2 or Skip
```

Use Level 4 only when the proof cannot be drafted safely without near-complete reconstruction of a component.

---

### Step 5: Extract Paper-Draft Proof Details

Extract details needed for a later paper-level proof draft.

For each bottleneck step, record:

* What is being proved.
* Which assumptions are used.
* Which previous results or events are invoked.
* The key inequality, construction, comparison, or logical move.
* How the step contributes to the final theorem.
* What must change when transferred to the target project.

Do not replace a nonstandard proof step with a vague summary. If the original proof uses a delicate argument, extract the mechanism.

---

### Step 6: Extract Reusable Proof Components

Populate `proof_component_map.md`.

Component types may include:

* Decomposition.
* Concentration or deviation bound.
* Event construction.
* Uniform convergence.
* Curvature or identifiability argument.
* Perturbation or stability bound.
* Coupling or comparison.
* Recursion, induction, or contraction.
* Duality or reformulation.
* Algorithmic complexity argument.
* Lower-bound construction.
* Rate or probability assembly.

For each component, record its original role, reusable logic, required assumptions, transfer conditions, failure modes, and extraction depth.

---

### Step 7: Record Dependency Notes

Populate `proof_dependency_notes.md`.

Classify dependencies as:

```text
Structural
Technical
Local
Standard
Uncertain
```

* `Structural`: must be preserved or re-proved for a paper-level proof.
* `Technical`: useful but may be replaced with a different technical path.
* `Local`: tied to the source paper's notation or constants.
* `Standard`: can likely be handled by standard tools.
* `Uncertain`: requires source checking or human review.

---

### Step 8: Analyze Transfer to the Target Project

For the module as a whole, record:

* Which proof logic transfers directly.
* Which assumptions match the target project.
* Which assumptions must be added or verified.
* Which proof components require modification.
* Which steps must be re-proved.
* Where the transfer may fail.

If the module cannot support the target claim without new arguments, state this explicitly.

---

### Step 9: Mark Gaps and Draftability

Before finishing, check whether the module can support paper-level proof drafting.

The output should make clear:

* What can be written as a proof paragraph.
* What can be cited as a standard step.
* What must be re-proved.
* What remains uncertain.
* What source sections still need inspection.

Never hide a gap by writing a polished but unsupported proof claim.

---

## Rules

1. Default to Level 3: Paper-Draft Proof Module.
2. Do not stop at theorem statements or proof outlines for bottleneck logic.
3. Do not extract the entire appendix by default.
4. Treat the entry result as an entry point, not as the module boundary.
5. Preserve exact assumptions, quantifiers, rates, events, and dependency relations when visible.
6. Extract nonstandard proof moves in enough detail for later proof drafting.
7. Mark routine or standard details as omitted only when they are safely replaceable.
8. If a skipped dependency may affect the final rate or proof validity, include it or mark the risk.
9. Explicitly distinguish source-paper proof logic from target-project transfer logic.
10. Mark all unresolved gaps, missing assumptions, and unverified transfer steps.

---

## One-Sentence Summary

Given a selected entry result or proof component, extract a Level 3 paper-draft proof module: the minimal connected proof subsystem with enough statement, assumption, dependency, bottleneck-proof, event/rate-assembly, and transfer detail to support writing a credible paper-level proof draft.
