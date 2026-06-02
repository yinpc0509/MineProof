# Workflow: Draft Proof from Proof Modules

## Purpose

This workflow converts extracted proof modules into an incremental target-project proof construction process.

The goal is not to mechanically paste source-paper proofs into the target project, nor to finish every theoretical result in one pass. The goal is to perform target-side proof adaptation, decompose the proof into human-reviewable work units, advance one unit at a time, update proof state, and gradually build toward a paper-level proof draft.

Default rule:

```text
Plan first.
Adapt explicitly.
Work one proof unit at a time.
Use human review for research choices.
Draft only with gap labels.
```

---

## When to Use

Use this workflow after one or more proof modules have been extracted with `fine_extract_proof_module.md`.

Typical use cases include:

1. The user has a target theorem and wants a proof plan.
2. The user wants to adapt one or more proof modules to a new project setting.
3. The user wants a paper-level LaTeX proof draft with explicit gaps.
4. The target theorem has Class C claims that require literature-guided support.
5. Existing proof modules contain enough Level 3 detail to support drafting, but transfer conditions still need to be checked.
6. The user wants to iteratively prove, repair, or review one theorem, lemma, rate assembly, event construction, or proof paragraph at a time.

---

## Inputs

Inputs may include:

* `target_theorem.md`.
* `project_setting.md`.
* `proof_module_card.md`.
* `proof_component_map.md`.
* `proof_dependency_notes.md`.
* `theory_target_map.md`.
* `claim_triage.md`.
* Existing `proof_plan.md`, when continuing a proof.
* Existing `proof_work_units.md`, when continuing a proof.
* Existing `proof_state.md`, when continuing a proof.
* Existing `proof_gap_notes.md`, when continuing a proof.
* User-provided theorem statements, assumptions, proof ideas, or project notes.

If no formal `target_theorem.md` or `project_setting.md` exists, extract the target theorem and project setting from the user-provided context before planning.

---

## Outputs

Generate:

```text
proof_plan.md
proof_work_units.md
proof_state.md
proof_gap_notes.md
```

Generate `proof_draft.tex` only when enough units are established or when the user explicitly requests a conditional draft with visible gaps.

Use these templates:

```text
templates/proof_plan.md
templates/proof_work_units.md
templates/proof_state.md
templates/proof_gap_notes.md
templates/proof_draft.tex
```

Recommended organization:

```text
project_workspace/
  proof_plan.md
  proof_work_units.md
  proof_state.md
  proof_gap_notes.md
  proof_draft.tex
```

---

## Procedure

### Step 1: Formalize the Target Theorem

Write a precise target theorem before planning the proof.

Record:

* The theorem name.
* Mathematical objects.
* Assumptions.
* Conclusion, rate, bound, or structural statement.
* Probability or asymptotic regime.
* Role in the target paper.
* Missing definitions or ambiguous notation.

If the theorem statement is not precise enough, do not produce a full proof draft. Record the missing pieces in `proof_gap_notes.md`.

---

### Step 2: Build the Target Proof Architecture

Decompose the target theorem into a proof architecture.

Possible pieces include:

* Main theorem.
* Supporting lemmas.
* Technical lemmas.
* Decomposition steps.
* Event construction.
* Concentration or deviation control.
* Curvature, identifiability, stability, or perturbation steps.
* Algorithmic or optimization steps.
* Rate or probability assembly.

Each planned claim should record:

* Statement.
* Proof role.
* Expected proof route.
* Candidate proof module support.
* Proof risk.
* Gap status.

---

### Step 3: Match Proof Modules to Target Claims

Map extracted proof modules to the target proof architecture.

For each target step, record:

* Source proof module.
* Reusable proof logic.
* Directly reusable result, if any.
* Required adaptation.
* Missing conditions.
* Transfer risk.

Use these match types:

```text
Direct adaptation
Structural analogy
Local component reuse
Standard replacement
Not compatible
```

Do not treat source theorem conclusions as target theorem conclusions unless the mathematical setting and assumptions genuinely match.

---

### Step 4: Perform Adaptation Checks

For every proposed source-to-target transfer, check compatibility.

Inspect:

* Object mapping from source notation to target notation.
* Assumption mapping.
* Data structure: iid, dependent, adaptive, online, fixed design, partial feedback, or other.
* Distributional conditions.
* Dimensional or asymptotic regime.
* Algorithmic or optimization conditions.
* Event construction and probability bounds.
* Rate, bound, or constant dependencies.
* Whether the target conclusion is stronger than the source conclusion.

Classify the adaptation status:

```text
Established from module
Adapted with conditions
Requires new proof
Not transferable
Unclear / Requires verification
```

---

### Step 5: Create the Global Proof Plan

Populate `proof_plan.md`.

The proof plan should include:

* Formal target theorem.
* Proof strategy.
* Lemma decomposition.
* Dependency order.
* Source proof modules used.
* Adaptation checks.
* New target-specific lemmas.
* Assumptions to add or verify.
* Gaps and risks.
* Drafting decision.

The plan should be strong enough that a later proof draft can follow it without reinventing the proof architecture.

---

### Step 6: Define Proof Work Units

Populate `proof_work_units.md`.

Break the target proof into work units that can be handled one at a time.

Possible work-unit types include:

* Main theorem proof plan.
* Supporting lemma proof.
* Technical lemma proof.
* Event construction.
* Rate or probability assembly.
* Assumption compatibility check.
* Transfer-gap repair.
* Theorem refinement.
* Proof paragraph drafting.
* Deeper proof-module extraction request.

Each unit should record:

* The proof step or claim it supports.
* Source proof-module support.
* Expected local artifact.
* Required assumptions.
* Known gaps.
* Completion criterion.
* Whether human review is needed.

---

### Step 7: Prioritize the Next Work Unit

Choose one next unit to work on.

Prioritize units that are:

* Bottlenecks for the main theorem.
* High proof risk.
* Needed before other units can proceed.
* Central to paper-level draft quality.
* Dependent on a human research decision.

Do not attempt to finish all units in one pass unless the user explicitly asks for a broad draft.

---

### Step 8: Work One Unit

For the selected unit, produce the appropriate local artifact:

* A lemma proof.
* A proof paragraph.
* An event construction.
* A rate assembly derivation.
* A transfer check.
* A repair plan.
* A revised theorem candidate.
* A request for deeper extraction.

Use proof modules where available, but adapt them to the target setting. Do not claim a unit is established unless the local proof is actually supported.

Assign one of these statuses:

```text
Established
Conditional
Gap
Needs human review
Needs deeper extraction
```

---

### Step 9: Update Proof State

Populate or update `proof_state.md`.

Record:

* Established units.
* Conditional units.
* Open gaps.
* Human decisions.
* Units ready for draft integration.
* The next recommended unit.

The proof state is the working memory of the target theorem. It should allow a new session to continue the proof construction without starting over.

---

### Step 10: Generate or Update Gap Notes

Populate or update `proof_gap_notes.md`.

Record:

* Missing definitions.
* Missing assumptions.
* Unsupported lemmas.
* Transfer gaps.
* Rate gaps.
* Event or probability gaps.
* Proof steps requiring human verification.
* Source modules needing deeper extraction.
* Possible weaker theorem statements.

Gap notes should be actionable, not generic risk commentary.

---

### Step 11: Draft or Update the Integrated Proof

Generate or update `proof_draft.tex` only when enough work units are established or when the user explicitly requests a conditional draft.

The proof draft should:

* Use paper-style LaTeX.
* State the theorem, assumptions, and supporting lemmas.
* Integrate established work units into coherent proof paragraphs.
* Mark conditional units with their required conditions.
* Mark unresolved units with `\textbf{Gap}` or `\textbf{Requires verification}`.
* Avoid vague phrases where proof modules contain nonstandard details.
* Avoid silently importing source theorem conclusions into the target setting.

The draft may be partial. A partial proof draft is acceptable when it accurately reflects proof state.

---

## Rules

1. Always create or update a proof plan before drafting.
2. Do not mechanically paste source proof modules into the target proof.
3. Do not hide transfer risk in polished prose.
4. Do not use source theorem conclusions unless the target setting satisfies the source assumptions.
5. Use `Established from module`, `Adapted with conditions`, and `Requires verification` statuses explicitly.
6. If a key target lemma lacks support, record it as a gap rather than pretending it is proved.
7. If a draft is generated with unresolved gaps, mark those gaps inside the LaTeX draft.
8. Prefer a gap-aware proof draft over an unsupported complete-looking proof.
9. Work one proof unit at a time unless the user explicitly asks for a broad integrated draft.
10. When a gap is found, continue by generating repair options rather than stopping the research process.
11. Ask for human review when the next step requires a research judgment, such as adding an assumption, weakening a theorem, choosing an alternative route, or accepting a conditional claim.
12. Keep `proof_state.md` updated so the proof can be resumed in a later session.

---

## One-Sentence Summary

Given a target theorem and extracted proof modules, first adapt source proof logic to the target setting, then build a proof plan, decompose the proof into human-reviewable work units, advance one unit at a time, update proof state, and integrate established units into a paper-level proof draft with explicit gap labels.
