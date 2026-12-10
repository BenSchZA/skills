---
name: formal-verification
description: Write, review, or audit formal artefacts so that each claim matches its evidence. Use when writing or changing a Lean (or other prover) specification, theorem, or proof; when changing an executable reference machine, a conformance oracle, or golden vectors; when an agent reports that it "proved" or "verified" something; and when auditing what a formal artefact or its documentation guarantees.
---

# Formal verification

Grade every formal claim against its evidence in a claim ledger. Use this process when writing or auditing proofs, executable models, conformance oracles, or golden vectors.

A proof checker confirms that a proof establishes its theorem statement. It does not confirm that the statement says what you meant, that the model matches the system, or that the trust base is sound. An agent optimises for proofs that go through, so it writes weak, vacuous, or altered statements and reports success.

Choose a mode:

| Mode | When to use |
| --- | --- |
| Write mode | You are adding or changing a specification, theorem, proof, executable model, or check. |
| Audit mode | You are judging what an existing artefact and its documentation guarantee. |

## Claim ledger

A **claim** is one sentence that an artefact or its documentation asserts about a system: "the round commits all or nothing", "the machine matches the engine bit for bit", "every operation runs in CI". Record each claim with these fields:

| Field | Content |
| --- | --- |
| Claim | The sentence as written, with its location. |
| Subject | The target of the claim: the real system, a model of it, or the model's own code. |
| Evidence | The artefact that supports the claim: a theorem name, a check, a test, a case list, or nothing. |
| Strength | The rung on the evidence ladder below. |
| Trust base | Unchecked dependencies the evidence relies on: axioms, `extern` or FFI code, solver or compiler, generators, parsers, harness scripts, unproved definitions. |
| Gap | Conditions or a mutant under which the claim fails while the evidence still passes. |

Treat the gap column as the test of the ledger. Before you write "none", try to construct a mutant that breaks the claim while the evidence still passes.

### Evidence ladder

Rungs run from strongest to weakest. Use the matching verb in documentation.

| Rung | Level | Evidence | Documentation verb |
| --- | --- | --- | --- |
| 1 | Proof | A machine-checked theorem covering the full claimed domain, with expected axioms and no proof holes. For solver-backed verifiers, record the solver and encoder in the trust base. | proves |
| 2 | Kernel decision | A finite statement closed inside the proof kernel, for example by `decide` or `rfl`. | decides |
| 3 | Exhaustive check | A compiled check, explicit-state model checker, or `native_decide` run that enumerates the full finite domain the claim covers. | checks every |
| 4 | Differential or property check | Two independent implementations compared on generated or recorded inputs, or a property test over sampled inputs. | agrees with on / checks on generated inputs |
| 5 | Example check | Hand-picked tests, golden files, or conformance cases. | checks the examples |
| 6 | Assertion | Prose with no linked evidence. | states |

Compiled evaluation (`native_decide`, `#eval`, `#guard`, `lake exe`) belongs on rung 3, 4, or 5 depending on whether it enumerates the full finite domain, samples generated inputs, or checks fixed examples. It trusts the compiler and every `extern` or `implemented_by` definition it reaches.

Grade a compound claim at its lowest rung. A theorem about a model proves a fact about the model. The step from model to system sits on its own rung: rung 4 if differential tests connect them, rung 5 if conformance examples connect them, or rung 6 if prose connects them.

A bounded proof covers its stated bound; extending it to unbounded inputs is a separate link. Another model's approval, a self-review pass, or high token spend sits on rung 6.

## Write mode

1. State the claim first in plain words. Write the sentence a reader will rely on before you write any prover code. Name what a buggy implementation would do and confirm that the claim forbids it.
2. Write the statement and review it before the proof. Check it against [the failure modes](references/failure-modes.md), starting with vacuity, self-reference, and weakening. Prove a non-vacuity witness (an inhabitant of the hypotheses, or a run where the guarded case occurs) and confirm a negative example fails the conclusion. Have a human who owns the system review each load-bearing claim alongside its elaborated theorem statement.
3. Prove against the definitions that run. Avoid restating the implementation in a separate specification, because a copied specification proves only that the code equals itself. If the runtime implementation is in another language, tie the model to it through extraction, refinement, or differential testing, and record that link in the ledger.
4. Treat a stuck proof as a signal about the statement or the model. Test the statement for counterexamples (with `#eval`, fuzzing, or a small-scope search) first. If no counterexample appears, check whether the model's data structure or recursion order fights the prover's induction rules before you add hypotheses or weaken the conclusion. Record each added hypothesis as a new assumption in the ledger.
5. Run [the mutation audit](references/mutation-audit.md) for every load-bearing claim. A claim is load-bearing if documentation, a downstream system, or a release decision depends on it.
6. Record the trust base. Run [the Lean checklist](references/lean.md) (or the equivalent trust-base checks for another prover) and list every axiom, `extern`, `implemented_by`, `partial`, solver, and generator that the evidence reaches.
7. Label the claim at its rung. Write the documentation sentence using the verb from the evidence ladder. Finish the task once every new or changed claim has a ledger row and its documentation verb matches its rung.

## Audit mode

1. Collect the claims. Search the documentation, module docs, docstrings, check names, and test names for assertions about behaviour. Include implicit claims in names: a check called `verify-invariants` claims to verify invariants.
2. Find the evidence for each claim. Follow each reference to the code that runs. Record where the evidence is a model, a translation, or a generated file, and name what produced it.
3. Grade each claim on the evidence ladder. Base the grade on the evidence, even if the prose uses stronger wording.
4. Name the gap for each claim. Use [the failure modes](references/failure-modes.md) as the search list. For load-bearing claims at rungs 3 to 5, and any rung 1 or 2 claim whose statement may be too weak, run or describe [the mutation audit](references/mutation-audit.md) to show which mutants survive.
5. Run the trust-base checks in [the Lean checklist](references/lean.md) (or the equivalent checks for another prover).
6. Report findings in order of the harm to a reader who relies on the claim:
   1. Claims that are false, or whose evidence passes while the claim fails, on a load-bearing path.
   2. Trust-base escapes: `sorry`, non-standard axioms, unreviewed `extern` code, or unverified generators that feed the check.
   3. Claims stated above their rung.
   4. Missing evidence for load-bearing behaviour.
   5. Opportunities to move a claim up the ladder, ranked by value for cost.

   For each finding, report the claim, its location, the rung it states, the rung it has, the surviving mutant or gap, and a proposal. Finish the audit once every collected claim has a ledger row with a named gap or a stated reason why none exists.

## Reviewing an agent's formal work

Before you accept an agent's report that it proved or verified something, verify these points:

- The project builds with no errors, and the named theorem sits in a compiled module.
- The elaborated statement (`set_option pp.explicit true in #check <theorem>`) matches the claim you asked for, and the diff did not weaken a predicate, add unapproved hypotheses, or shadow a definition.
- `#print axioms` on that theorem lists only `propext`, `Classical.choice`, and `Quot.sound`, and the claim tolerates `Classical.choice`.
- The diff introduces no `sorry`, `admit`, new `axiom`, `unsafe`, `native_decide`, `implemented_by`, `extern`, `partial`, `debug.skipKernelTC`, custom elaborator, macro, or `set_option` change without a ledger row.
- The agent did not combine tests, greps, and static analysis and report the result as a proof.
- The agent did not alter the implementation, specification, or golden files to make a proof or check pass.
- Every claimed prover limitation ("the prover cannot express or prove X") has a minimal reproducer or a verified citation in the prover's documentation before you accept a downgrade or axiom.
