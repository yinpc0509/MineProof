# Proof Module Card

## 1. Source

- Project:
- Target claim:
- Source paper:
- Entry result / component:
- Source location:
- Date:
- Prepared by:

---

## 2. Module Purpose

Briefly state why this module is being extracted.

- Target project use:
- Proof role:
- Reason the module is not directly provable from standard tools:
- Extraction depth: Level 3: Paper-Draft Proof Module
- Intended downstream use: proof planning / paper-level proof drafting / gap audit

---

## 3. Reconstruction Depth

Default depth is `Level 3: Paper-Draft Proof Module`.

The module should preserve enough detail to support a paper-level proof draft. It should not merely summarize the proof route, but it also should not reconstruct every routine appendix line unless those details are needed for the final proof.

### Depth Assignment

| Module Part | Depth | Reason |
|---|---|---|
| Entry result proof | Level 3 / Level 4 | |
| Bottleneck lemma / proposition | Level 3 / Level 4 | |
| Event or rate assembly | Level 3 / Level 4 | |
| Routine algebra / standard inequality | Level 2 / Skip | |
| Local notation-only appendix detail | Level 2 / Skip | |

### Paper-Draft Completeness Target

State what a later proof draft should be able to reproduce from this module.

-

---

## 4. Entry Result

### Informal Statement

Briefly state the entry theorem, proposition, lemma, corollary, or proof component.

### Formal Objects

- Inputs / data:
- Target object:
- Estimator / algorithm / policy / construction:
- Conclusion / rate / bound:

### Required Assumptions

List the assumptions that are visible from the source.

-

---

## 5. Proof Module Boundary

Define the minimal connected proof subsystem needed to explain and transfer the key proof logic.

### Included Results / Steps

| Item | Type | Location | Role in Module | Needed for Transfer? |
|---|---|---|---|---|
| | Theorem / Proposition / Lemma / Sublemma / Proof step / Construction | | | Yes / No / Unclear |

### Excluded Local Details

List appendix lemmas, algebraic details, constants, or local technical facts that are intentionally not extracted.

| Excluded Item | Location | Reason for Exclusion | Risk if Excluded |
|---|---|---|---|
| | | Routine / Too local / Constant tracking / Background / Not needed for transfer | Low / Medium / High |

### Boundary Uncertainty

State whether the proposed boundary may need expansion after reading the proof more carefully.

-

---

## 6. Proof Skeleton

Summarize the proof logic as a sequence of reusable steps. For Level 3 extraction, each step should be detailed enough that a later model can write a credible paper-level proof paragraph from it.

1.
2.
3.
4.

---

## 7. Paper-Draft Proof Details

Record the key proof details that must not be reduced to a high-level outline.

### Bottleneck Steps

| Step | Claim Proved | Key Argument | Source Location | Draft-Level Detail Needed |
|---|---|---|---|---|
| | | | | |

### Key Inequalities / Bounds

| Inequality / Bound | Where Used | Assumptions Needed | Rate / Constant Role | Transfer Notes |
|---|---|---|---|---|
| | | | | |

### Event / Probability / Rate Assembly

- Events introduced:
- Probability bounds:
- Union bounds or conditioning:
- Final rate assembly:
- Where constants or orders matter:

### Nonstandard Proof Moves

List any proof move that should be preserved in detail because it is not safely reconstructible from generic knowledge.

-

---

## 8. Dependency Graph

Represent the dependency structure among the included results or steps.

```text
Entry Result
  -> Supporting Result / Step 1
  -> Supporting Result / Step 2
      -> Sublemma / Construction
  -> Rate / probability / conclusion assembly
```

---

## 9. Transferable Proof Components

| Component | Type | What It Does | Transfer Conditions | Failure Modes |
|---|---|---|---|---|
| | Decomposition / Concentration / Coupling / Perturbation / Reformulation / Lower bound / Rate assembly / Other | | | |

---

## 10. Assumption and Compatibility Notes

### Source Assumptions

-

### Target-Project Compatibility

-

### Assumptions That Must Be Added or Verified

-

---

## 11. Transfer Risks

| Risk | Severity | Why It Matters | Follow-Up |
|---|---|---|---|
| | Low / Medium / High | | |

---

## 12. Draftability Checklist

Use this section to judge whether the module can support a paper-level proof draft.

- Entry result statement is precise enough:
- Assumptions are precise enough:
- Main proof chain is complete:
- Bottleneck lemmas are stated:
- Bottleneck lemma proof details are sufficient:
- Event / rate assembly is reproducible:
- Routine omitted details are clearly marked:
- Transfer risks are explicit:
- Remaining gaps are marked:

---

## 13. Reuse Summary

- Reusable core logic:
- What can be copied structurally:
- What must be re-proved:
- What remains uncertain:
