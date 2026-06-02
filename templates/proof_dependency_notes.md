# Proof Dependency Notes

## 1. Source

- Project:
- Target claim:
- Source proof module:
- Source paper:
- Entry result / component:
- Date:
- Prepared by:

---

## 2. Purpose

This file records the dependency structure inside a proof module and distinguishes structural dependencies from replaceable or local details.

Default depth: `Level 3: Paper-Draft Proof Module`.

---

## 3. Dependency Graph

Represent the dependency structure.

```text
Entry Result
  -> Proposition / Lemma / Step
      -> Sublemma / Event / Construction
  -> Rate / probability / conclusion assembly
```

---

## 4. Dependency Table

| Dependency ID | Parent Result / Step | Child Result / Step | Dependency Type | Needed for Paper Draft? | Replaceable? | Notes |
|---|---|---|---|---|---|---|
| D1 | | | Structural / Technical / Local / Standard / Uncertain | Yes / No / Unclear | Yes / No / Unclear | |

---

## 5. Structural Dependencies

These dependencies must be preserved or re-proved for a credible paper-level proof.

| Dependency | Why Structural | Detail Required |
|---|---|---|
| | | |

---

## 6. Replaceable Dependencies

These dependencies may be replaced by standard tools or target-project-specific arguments.

| Dependency | Possible Replacement | Conditions to Verify | Risk |
|---|---|---|---|
| | | | Low / Medium / High |

---

## 7. Local Dependencies to Omit

These dependencies are local to the source paper and should not be copied unless they become necessary.

| Dependency | Reason to Omit | Risk if Omitted |
|---|---|---|
| | | Low / Medium / High |

---

## 8. Missing or Uncertain Dependencies

List dependencies that require source checking or human review.

| Dependency | Uncertainty | Follow-Up |
|---|---|---|
| | | |

