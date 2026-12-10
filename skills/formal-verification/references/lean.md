# Lean 4 checklist

Run these checks on a Lean 4 project before you grade a claim. Record each item a claim reaches in the trust-base column of the claim ledger.

## Holes and axioms

- Search the sources for `sorry`, `admit`, `axiom`, `unsafe`, `native_decide`, `implemented_by`, `extern`, `partial`, and `debug.skipKernelTC`.
- For each load-bearing theorem, run `#print axioms <theorem>` in a separate scratch file that imports the compiled module. `#print axioms` is transitive across every dependency of the theorem. Expect only `propext`, `Classical.choice`, and `Quot.sound`.
- Treat any other axiom as a trust-base escape: `sorryAx` means a proof hole; `Lean.ofReduceBool`, `Lean.trustCompiler`, or a generated `._native.native_decide.ax_*` axiom means `native_decide`, so the result trusts compiled code.
- Constructive claims (an executable algorithm exists) must not depend on `Classical.choice`.

## Compiled code and foreign functions

- `@[extern "f"] opaque g` declares `g` with no logical definition. The kernel cannot reason about `g`; only compiled code can run it. Every claim about values `g` returns rests on the foreign code and its tests.
- With `@[extern "f"]` on a `def`, proofs reason about the Lean body while compiled code calls `f`. The two can disagree. List every such definition.
- With `@[implemented_by f] def g`, compiled code runs `f` while proofs reason about `g`. The two can disagree. List every such pair.
- `#eval`, `#guard`, `native_decide`, and `lake exe` checks run compiled code. They sit on rung 3, 4, or 5 depending on whether they cover the full finite domain, sample generated inputs, or check fixed examples.
- `partial def` is opaque to the kernel. You cannot prove properties of its output beyond its return type, and a non-terminating `partial def` makes a compiled check hang instead of failing.
- `#print axioms` does not report `@[extern]`, `@[implemented_by]`, or `partial def`, so find them by searching the source.

## Floating point

- Compiled code implements Lean's `Float` as IEEE binary64. The kernel does not evaluate `Float` operations, so `decide` cannot close a goal about a `Float` value, and no theorem about `Float` arithmetic holds without axioms about it.
- Claims about bit-exact `Float` agreement between implementations rest on comparing compiled runs on inputs, which is rung 4 or 5.

## Metaprogramming

- Review every custom `macro`, `syntax`, `elab`, `macro_rules`, tactic definition, and `set_option` in the diff. Each can change what a statement means or how a goal closes. Check for `set_option debug.skipKernelTC true`, which bypasses kernel typechecking.
- For high-stakes theorems, check the exported environment with an independent checker such as `lean4checker` or `comparator`.

## Statement hygiene

- Run `set_option pp.explicit true in #check <theorem>` (or `set_option pp.all true`) to inspect the elaborated statement with implicit arguments, coercions, and typeclass instances exposed. Inspect that elaborated output before grading the statement.
- Watch coercions between `Nat`, `Int`, and `Float`, truncated subtraction on `Nat` (`3 - 5 = 0`), and total division by zero (`n / 0 = 0` on `Nat` and `Int`).
- A `Bool`-valued check proved `= true` is only as strong as the function that computes it. Read the function.

## Executable models

An executable model, such as a reference machine, is a specification written as a program. Without theorems about it, its claims sit on rungs 3 to 6:

- "The model defines the behaviour" states a definition. It holds by fiat for the model and says nothing about another implementation until a conformance run compares them.
- "The model satisfies invariant P" needs either a theorem (rung 1) or a check over the inputs that the claim covers. Name the inputs.
- "Implementation X matches the model" is differential evidence on the recorded cases. It covers the behaviour those cases reach and nothing else.
