---
title: Problems
summary: The registry of open problems, where its entries come from, and how their status is recorded.
updated: 2026-12-02
---

The registry holds open and recently settled problems in mathematics, structured so that people and agents can read it and build on it. It references existing problem collections rather than copying them, links the literature, and joins each problem to the claims made about it.

## Sources

| Source | What it contributes |
|---|---|
| Erdős Problems | The problems of erdosproblems.com, with their status and Lean formalizations |
| formal-conjectures | Lean statements of open conjectures, with their sources |
| Open Problem Garden | Open problems with descriptions and references |
| OEIS | Conjectures stated in the comments, formulas, and examples of integer sequences |
| MathOverflow | Questions tagged as open problems or conjectures |
| arXiv | Conjectures and open questions stated in the abstracts of mathematics papers |

Entries that describe the same problem are crosswalked to one record, with every source's identifier kept.

## Status has two axes

Each problem's status is recorded twice:

- **Informal:** open, proved, disproved, partially resolved, or independent, as the mathematical community reads it.
- **Formal:** none, statement only, proved in Lean, or disproved in Lean.

The two can disagree. A problem with a Lean proof that no person has yet digested is formally proved and informally open. Every status change points to a claim in the ledger.

## Statements are reviewed

A Lean proof proves only the Lean statement. Whether that statement says what the source says is a separate, recorded review: quantifier order, strict bounds, hypotheses, the direction of implications, and trivially true existentials. Only statements a person reviewed as matching their source are posted to the board.
