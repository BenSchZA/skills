# Mutation audit

A mutation audit tests the strength of the evidence. An adversary changes the implementation so that the claim becomes false while the evidence (proof, check, test, or conformance run) still passes. Each such change is a **surviving mutant**, a candidate gap to classify in the claim ledger.

Mutation testing also reveals unstated requirements. Each surviving mutant forces a decision: permit that behaviour in the specification, or add a clause that forbids it.

## Protocol

1. Pick one load-bearing claim from the ledger and the evidence that supports it.
2. Brief an adversary. Use a separate agent with no stake in the claim. Give it the claim in plain words, the implementation files, and the command that runs the evidence. Do not give it the proof or your reasons for believing the claim holds. Ask it to return each mutant as a diff and one sentence on how the mutant breaks the claim.
3. Ask for mutants of these kinds, in this order:
   - Trivial or do-nothing behaviour: return a constant, skip the action, or reject every input so safety holds with no useful progress.
   - Behaviour the claim forbids but the evidence never exercises: a branch, a state, an ordering, or an input class no case reaches.
   - Off-by-one and boundary changes: `<` to `≤`, inclusive to exclusive, first to last, stable to unstable order.
   - Dropped or extra effects: a write, an event, a notification, or a cleanup that never happens, or an unintended change to unrelated state.
   - Swapped order: two effects in the other order, or ties broken the other way.
   - Arithmetic changes: rounding mode, overflow, `Float` versus exact arithmetic, a changed constant.
   - Changes to code that the evidence trusts: a generator, a parser, an `extern` function, or the expected file itself.
4. Run the evidence on each mutant. The evidence kills every mutant it rejects; any mutant that passes survives.
5. Classify each survivor:

   | Classification | Action |
   | --- | --- |
   | Equivalent | The mutant does not change observable behaviour. Record why and drop it. |
   | Allowed | The specification permits the changed behaviour. Record the decision as a specification clarification. |
   | Gap | The claim is stronger than the evidence. Strengthen the evidence (add a case, a theorem, or a stronger statement) or weaken the claim's wording to its real rung. |

6. Feed the report back to the agent or author who owns the evidence. Repeat until no gap survives or you record the remaining gaps in the claim's wording.

## Cost control

- Restrict mutations to the code under the claim.
- Prefer one mutant per kind over many variants of one kind.
- For a conformance suite, mutate the reference implementation and confirm that at least one case changes its expected output. A mutant that changes no expected file exposes behaviour the suite does not pin.
- For a proved theorem about an implementation, mutate the implementation and check whether the theorem still holds. If the proof still compiles, or passes after minor tactic edits, the theorem statement is too weak to forbid that bug.
- Work in a scratch worktree, revert every mutant, and never commit a mutant.
