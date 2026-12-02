---
title: Formalization projects
summary: The Lean projects Thesis follows, how their growth is tracked, and how Thesis checks their results itself.
updated: 2026-12-02
---

Thesis follows the Lean formalization projects that matter to open problems: libraries such as Mathlib, statement collections such as formal-conjectures, single results such as Fermat's Last Theorem and the Carleson theorem, benchmarks, and archives of AI-written proofs.

## What is tracked

For each project, Thesis records snapshots of its repository (one per release tag, or one per month), each with the number and size of its Lean files, its Lean toolchain, and the Mathlib revision it pins. A tag cut on a side branch is marked so it is not read as the project shrinking. Thesis also records what the project merged in the past month and the named results it has reached, with the first snapshot that contains each.

Counts are read from the repository's text, not from a build. A named result marked free of sorry has been read, not yet checked.

## Checked by Thesis

A named result is checked by building its module from source at the tracked commit and replaying every declaration of the module in Lean's kernel, collecting the theorem's axioms. The result is accepted when the replay succeeds and the axioms are within propext, Classical.choice, and Quot.sound. An accepted check is shown on the project's page and recorded as a formalization claim in the ledger.
