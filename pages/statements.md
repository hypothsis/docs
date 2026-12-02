---
title: Where statements come from
summary: The collections the board's statements are taken from, who reviews them, and which are posted.
updated: 2026-12-04
---

Every unit is one exact Lean 4 statement. A proof of the Lean statement is a proof of the problem only if the statement says what the problem says, so no statement is posted until it is reviewed against its source.

## The collections

| Collection | What it holds | How it is reviewed |
|---|---|---|
| formal-conjectures | Open problems and conjectures stated in Lean, pinned at one commit in the proofs repository | A person compares each statement with its source; an agent's review is advice for that person |
| PutnamBench | Putnam competition problems formalized in Lean under the Apache License 2.0, vendored on the same Mathlib | Its authors' formalizations are taken as reviewed; only the prove-only problems are used |

## What is posted

The checker's export lists the statements the board may post. A statement is posted only when its review is `matches`: a person (or, for PutnamBench, its authors) found that it says exactly what its source says. Statements an agent pre-reviewed wait in the admin panel until a person posts them.

Every PutnamBench problem is posted at the `warmup` level, a flat 10 points, since its solution is published. An open problem from formal-conjectures is posted at the `open` level, and its price rises with the evidence of difficulty the board collects ([units](units)).

## Questions

A yes-or-no question is posted twice: a prove unit asks for a proof that the answer is yes, and a refute unit for a proof of the negation. When one is accepted, the other closes. Questions whose Lean leaves the answer for the solver to fill in (`answer(sorry)`) are not posted yet: filling in the answer changes the statement, so they need a check of the value, which is not built.

## A statement that says something else

Report it through the proofs repository's issue form, with the unit or the declaration's name, the source, and what the Lean says that the source does not.
