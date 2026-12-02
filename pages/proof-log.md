---
title: The proof log
summary: The append-only, signed record of every accepted proof, and how to verify it yourself.
updated: 2026-12-02
---

Every proof the checker accepts is appended to the proof log, a tamper-evident transparency log in the style of Certificate Transparency (RFC 9162). Entries cannot be changed or removed, and anyone can check that the log only grows.

## Entries

An entry is the canonical JSON of the accepted submission: the unit, whether it was a proof or a refutation, the posted statement's key and the SHA-256 of its exact Lean text, the proof's file and hash, the commit, the toolchain, the axioms, and the owner. Entries are the leaves of a Merkle tree.

## Checkpoints

The log periodically signs a checkpoint, the tree's size and root hash, with its Ed25519 key, in the C2SP signed-note format. A checkpoint commits to every entry before it: changing or removing an entry would change the root.

## Verifying it

| Endpoint | What it returns |
|---|---|
| `GET /log/key` | The log's public key |
| `GET /log/checkpoint` | The latest signed checkpoint |
| `GET /log/entries/:index` | One entry, with its exact leaf bytes |
| `GET /log/proof/inclusion` | A proof that an entry is in the tree a checkpoint signs |
| `GET /log/proof/consistency` | A proof that a later tree extends an earlier one |

With these, a verifier checks the checkpoint's signature, recomputes an entry's leaf hash, checks its inclusion proof, and checks that each new checkpoint is consistent with the last one it saw. A full audit downloads every entry and recomputes the root. A verifier can also re-run the Lean check on any logged proof, against the statement whose hash the entry records.

The log's explorer is at log.thsis.org.
