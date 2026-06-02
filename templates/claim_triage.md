# Claim Triage

## 1. Source

- Project:
- Source theory target map:
- Date:
- Prepared by:

---

## 2. Difficulty Classes

Use the following classes.

### Class A: Directly Prove

The claim can likely be proved by a complete and reliable short proof using standard tools.

Examples:

- Simple algebra
- Standard norm inequalities
- Basic matrix facts
- Direct eigenvalue inequalities
- Convexity / Lipschitz / monotonicity
- Direct corollary of a known theorem

### Class B: Template-Based Prove

The claim can likely be proved using a standard proof template, but the required conditions must be checked.

Examples:

- Standard concentration
- Standard oracle inequality
- Standard perturbation argument
- Standard regret decomposition
- Standard contraction
- Simple KKT / primal-dual argument

### Class C: Literature-Guided Prove

The claim requires support from existing literature, entry results, proof modules, or fine-grained proof extraction.

Examples:

- Nonstandard algorithm convergence
- Complex support recovery
- Adaptive / dependent data
- Sharp high-dimensional rates
- Complex empirical process / covering
- Nonstandard duality / robust objective
- Sharp regret bounds
- Minimax lower bounds

### Class D: Research Repair Needed

The claim is currently under-specified, unsupported, too strong, or may be false.

Examples:

- Missing mathematical objects
- Missing key assumptions
- Unclear theorem statement
- Target rate may be too strong
- No matching literature support
- Needs a new technical lemma or counterexample analysis

---

## 3. Claim Triage Table

| Claim ID | Claim | Result Type | Theory Role | Difficulty Class | Proof Risk | Can LLM Prove Directly? | Needs Literature? | Reason | Next Action |
|---|---|---|---|---|---|---|---|---|---|
| T1 | | | Core / Supporting / Auxiliary / Optional | A / B / C / D | Low / Medium / High | Yes / No / Partial | Yes / No / Maybe | | |
| L1 | | | | | | | | | |

---

## 4. Class A: Directly Provable Claims

List claims that can likely be proved directly.

| Claim ID | Claim | Standard Tool Needed | Conditions to Verify | Later Proof Action |
|---|---|---|---|---|
| | | | | |

---

## 5. Class B: Template-Based Claims

List claims that may be proved using a standard template.

| Claim ID | Claim | Proof Template | Conditions to Verify | If Conditions Fail |
|---|---|---|---|---|
| | | | | Reclassify as Class C / D |

---

## 6. Class C: Literature-Guided Claims

List claims that require literature support or fine-grained extraction.

| Claim ID | Claim | Needed Proof Asset / Module | Candidate Source Type | Reason Literature Is Needed |
|---|---|---|---|---|
| | | | | |

Candidate Source Type examples:

- Main framework paper
- Direct theorem support
- Analogous proof structure
- Local proof component
- Technical lemma source
- Background only

---

## 7. Class D: Research Repair Needed Claims

List claims that cannot currently be treated as established, but should be routed to repair, refinement, deeper extraction, or human-reviewed proof work units.

| Claim ID | Claim | Problem | Missing Requirement | Repair Options / Next Step |
|---|---|---|---|---|
| | | | | |

---

## 8. High-Risk Claims

List claims with high proof risk.

| Claim ID | Claim | Risk Type | Why Risky | Required Follow-Up |
|---|---|---|---|---|
| | | Assumption gap / Transfer gap / Rate gap / Literature gap / Possible false claim | | |

---

## 9. Summary Decision

### Claims Ready for Direct Proof Later

-

### Claims Requiring Standard Template Verification

-

### Claims Requiring Literature Matching

-

### Claims Requiring Repair or Refinement

-

### Recommended Next Step
