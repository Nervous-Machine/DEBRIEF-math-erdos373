# DEBRIEF-math-erdos373

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed solutions of Erdős Problem #373 (factorials that are products of smaller factorials)**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 4. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Show that the equation n! = a1! a2! ... ak!, with n - 1 > a1 >= a2 >= ... >= ak >= 2, has only finitely many solutions. Hickerson conjectured that 16! = 14! 5! 2! is the largest; that stronger statement is not claimed here.

Source: https://www.erdosproblems.com/373 (posed: Erdős; see Erdős and Graham (1980)).

A third-party formalization of the problem statement exists: `FormalConjectures/ErdosProblems/373.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `b6550c7bad8f2418d2897b17b6b15c814ab7d0f2`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claims

**Mark Vladimir Prizmic**, using Claude (Anthropic), as stated by the claimant; the abc input is from an unnamed OpenAI model, submitted 2026-12-15 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-15-000022.

The development first derives the finiteness from the statement of abc, following Luca, and then supplies abc from OpenAI's Lean library, of which 585 modules are included. Thirty-six of those files were changed to build on a newer Mathlib, with the changes listed in a patch file; the claimant says the abc statement is unchanged. The claimant writes that OpenAI's manuscript has not been refereed, that no human mathematician has reviewed it, and that the Erdős part was written by an AI agent with no line-by-line human review.

Artifacts, pinned:

- a public repository: github.com/markprizmic1-source/erdos373-lean at commit 95789428061ba23a3fcda5509c0dbede0acbbc17 (2026-12-13); licence MIT; Apache-2.0 for the included OpenAI files; 592 Lean files; has a lakefile

**Max Guillabert (CRX)**, using AI systems in a research process run by CRX, as stated by the claimant; the abc input is from an unnamed OpenAI model, submitted 2026-12-15 at https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-15-000036.

The development derives the finiteness from the constant form of abc: a count of powers of two with Stirling's bound limits how far n can be from a1, and abc applied to consecutive pairs then bounds a1. It copies 505 files of OpenAI's library without change. The claimant writes that no human mathematician has checked the proof.

Artifacts, pinned:

- a public repository: github.com/max-otc/crx-erdos-373 at commit 4209d300d3e0ff208e8e2a7c9e65d7fb13dcd557 (2026-12-13); licence Apache-2.0; 508 Lean files; has a lakefile

Status on the problem page as of 2026-12-28: listed as open; no proof claim counted in the problem database.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.
4. **The claim depends on OpenAI's claimed proof of the abc conjecture** (EG4): the abc record (DEBRIEF-math-abc) reaches a standing; this gap then cites it

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/erdos373.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
