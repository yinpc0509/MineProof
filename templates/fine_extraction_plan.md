# Fine Extraction Plan

## 1. Source

- Project:
- Source theory target map:
- Source claim triage:
- Source selected entry results / proof modules:
- Date:
- Prepared by:

---

## 2. Purpose

This plan specifies which proof modules should be extracted in fine-grained detail for later proof planning or proof drafting.

A proof module is the smallest connected proof subsystem sufficient to explain and transfer the key proof logic behind an entry theorem, proposition, lemma, corollary, or proof component.

Default extraction depth is `Level 3: Paper-Draft Proof Module`. The extracted module should be detailed enough to support writing a paper-level proof draft, while still avoiding full line-by-line reconstruction of every local appendix detail.

Use lighter extraction only for routine dependencies. Use deeper extraction for proof bottlenecks, nonstandard arguments, event/rate assembly, and steps that must appear in a publishable proof.

Extraction depth levels:

```text
Level 1: Proof Planning
Level 2: Transferable Proof Module
Level 3: Paper-Draft Proof Module
Level 4: Full Reconstruction / Audit Pack
```

---

## 3. Extraction Task Index

| Task ID | Target Claim | Source Paper | Entry Result / Component | Proof Module Boundary | Extraction Depth | Extraction Focus | Expected Output | Priority | Transfer Risk |
|---|---|---|---|---|---|---|---|---|---|
| F1 | | | | | Level 3 / Level 2 / Level 4 | | | High / Medium / Low | High / Medium / Low |
| F2 | | | | | | | | | |

---

## 4. High-Priority Extraction Tasks

### Task F1: [Task Name]

- Target claim:
- Source paper:
- Entry result / component:
- Why fine extraction is needed:
- Proposed proof module boundary:
- Extraction depth:
- Included results / proof steps:
- Excluded local details:
- Paper-draft details to preserve:
- Extraction focus:
- Expected output:
- Transfer risk:
- Specific questions to answer:

Extraction focus may include:

- Exact statement of the entry result
- Exact assumptions
- Proof decomposition
- Key propositions, lemmas, and sublemmas inside the module
- Proof details for bottleneck lemmas or nonstandard steps
- Event structure
- Probability / rate assembly
- Inequality chains or algebra that determine the final rate
- Algorithmic details
- Module boundary and omitted dependencies
- Transfer conditions
- Failure modes
- Proof dependencies
- Compatibility with target project

---

## 5. Medium-Priority Extraction Tasks

### Task F2: [Task Name]

- Target claim:
- Source paper:
- Entry result / component:
- Why fine extraction is useful:
- Proposed proof module boundary:
- Extraction depth:
- Included results / proof steps:
- Excluded local details:
- Paper-draft details to preserve:
- Extraction focus:
- Expected output:
- Transfer risk:
- Specific questions to answer:

---

## 6. Low-Priority or Deferred Tasks

| Task | Reason Deferred |
|---|---|
| | |

---

## 7. Questions to Resolve During Fine Extraction

List specific questions that fine extraction should answer.

-

Examples:

- What are the exact assumptions used in the source theorem?
- What is the smallest proof module needed to transfer the key proof logic?
- Which parts must be extracted at paper-draft depth rather than outline depth?
- Which proof step is the real bottleneck?
- Does the source proof rely on iid data, fixed design, convexity, compactness, or other conditions?
- Does the source proof transfer to the target project setting?
- How are probability events or rates assembled?
- Which inequalities, decompositions, or rate calculations must be preserved for a publishable proof?
- Which lemmas are structural and which are merely local technical details?
- Which appendix details can be safely excluded from the module?

---

## 8. Expected Fine Extraction Outputs

The next workflow may generate:

- `proof_module_card.md`
- `proof_component_map.md`
- `proof_dependency_notes.md`

Specify which outputs are expected for each task if needed.

| Task ID | Expected Fine Extraction Output |
|---|---|
| F1 | |
| F2 | |

---

## 9. Overall Priority Order

List the extraction tasks in the recommended execution order.

1.
2.
3.

---

## 10. Notes

Additional notes for the fine extraction workflow.

-

