---
title: Claims
summary: How the ledger records a claim about an open problem, and what each verification status means.
updated: 2026-12-02
---

The ledger records every claim made about an open problem, by AI systems and by people: proofs, disproofs, bounds, partial results, answers, formalizations, and retractions. Each claim is written from its primary source, in our own words, without endorsing it.

## What a claim holds

| Field | What it records |
|---|---|
| claim | What was claimed |
| actor | Who made it: a person, a laboratory, or a project |
| artifacts | The paper, the Lean files, the repository |
| verification | What is known about each kind of check separately: Lean, experts, and refereeing |
| status | The strongest check the actor's own primary source reports |
| problems | The registry problems it addresses |

## Statuses

| Status | Meaning |
|---|---|
| claimed | The actor says so; nothing stronger is reported |
| formally checked | A Lean proof exists and was checked |
| expert reviewed | Experts in the field reviewed the argument |
| refereed | The result passed peer review in a journal |
| disputed | A credible objection stands |
| retracted | The actor withdrew it |
| superseded | A later claim replaced it |

A claim stays claimed until its primary source has been read, however widely it was reported. Press coverage can add context but never raises the status.

## Formalizations Thesis checked itself

When Thesis checks a named result in a formalization project with Lean's kernel, the check becomes a claim of kind formalization, credited to the project, with status formally checked. See [projects](projects).
