# Formal verification skill

An agent skill for grading formal claims against their evidence in a claim ledger.

## Files

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Claim ledger schema, evidence ladder, write and audit workflows, and agent output checks. |
| [`references/failure-modes.md`](references/failure-modes.md) | Catalogue of statement, model, trust-base, and process faults. |
| [`references/lean.md`](references/lean.md) | Trust-base and statement-hygiene checklist for Lean 4 projects. |
| [`references/mutation-audit.md`](references/mutation-audit.md) | Adversarial mutation audit protocol for testing the strength of evidence. |

## Sources

This skill draws on three sources:

- [Max von Hippel on adversarial agent audits and mutation testing](https://x.com/maxvonhippel/status/2122747642396750199) (X): adversarial mutation testing for specification elicitation, weak return-type specs, copied implementation-to-spec code, and agents combining tests and static analysis into self-convincing claims.
- [Reflections from Vibecheck, the formal methods hackathon](https://www.lesswrong.com/posts/nckWncJFtxyWddEeq/reflections-from-vibecheck-the-formal-methods-hackathon) by Max von Hippel (LessWrong, 29 Nov 2026): hackathon failure modes including vacuous theorems, self-referential bounds, weak predicates, substring checks, Lean `Int` versus C `int` division semantics, and unfaithful code translations.
- [Lies, Damned Lies, and Proofs: Formal Methods are not Slopless](https://www.lesswrong.com/posts/rhAPh3YzhPoBNpgHg/lies-damned-lies-and-proofs-formal-methods-are-not-slopless) by Quinn Dougherty and Max von Hippel (LessWrong, 12 Jan 2026): weak or misleading formal artefacts, treating a stuck proof as a signal about the theorem statement, and trust-base checks such as axioms, `comparator`, ACL2 `defttag`, and Lean metaprogramming.
