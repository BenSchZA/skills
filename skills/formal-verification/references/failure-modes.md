# Failure modes of formal artefacts

Use this catalogue as the search list for the gap column of the claim ledger. Each entry describes the fault, gives a concrete example where helpful, and states the check that exposes it.

## Statement faults

### Vacuous statement

The hypotheses can never hold together, or the quantified set is empty in every case that matters. The theorem is true and says nothing.

- Example: a theorem about "every bridge in the level" holds with zero evidence if level generation produces no bridges.
- Check: prove an inhabitant of the hypotheses, or show a run where the guarded case occurs. Count how many cases a `∀` over a list visits.

### Self-referential statement

The specification computes its expected value from the thing under test.

- Example: a theorem states that dancers stay "in bounds", where the bounds come from the dancers' own positions.
- Check: trace every term in the conclusion back to its source. If the expected bound or reference value comes from the implementation's own output, the theorem constrains nothing.

### Weak statement

The statement holds for the intended implementation and for many wrong ones, or omits frame conditions on untouched state.

- Example: a specification matches only on the return type, accepts the empty string as an "authorised second nurse", or checks the updated field without proving that other fields stayed unchanged.
- Check: write the simplest wrong implementation that satisfies the statement, and test a negative example against the conclusion. If a plausible wrong implementation passes, strengthen the statement.

### Safety without progress

The specification forbids bad states without requiring useful behaviour, so a trivial or do-nothing implementation satisfies it.

- Example: a traffic-light controller that keeps every light red satisfies "no two conflicting directions are green", and a headline theorem can pass while basic functionality crashes.
- Check: pair every safety claim with a progress or liveness property, and test whether a constant or no-op implementation satisfies the specification.

### Copied specification

The specification restates the implementation's code instead of referring to an independent definition or property.

- Check: verify that the specification is shorter, more abstract, or uses a different structure from the code. Line-for-line resemblance means the theorem proves only that the code equals itself.

### Wrong concept

The statement uses a near miss for the intended predicate.

- Example: a substring test for `"valid"` also matches `"INVALID"`.
- Check: unfold each predicate in the statement and read its definition.

### Accidental triviality through a definition

A definition bakes in the property you intend to prove. The theorem then holds as a tautology.

- Example: a semantics-preservation proof uses a definition that embeds termination as a premise.
- Check: unfold each definition the statement uses and check whether it contains the conclusion.

## Model faults

### Semantic gap

The model and the system differ in a way the claim depends on.

- Example: Lean's `Int` is unbounded and C's `int` has fixed width; Lean evaluates `(-7 : Int) / 2` to `-4`, while C evaluates `-7 / 2` to `-3`.
- Check: list the primitive types and operations of the model and of the system, and compare overflow, rounding, division, ordering, and termination. Run the model and the system on the same inputs with differential testing.

### Unfaithful translation

An engineer or agent translates code into the prover, and the theorems hold only for the translation. Because a translator aims for a passing proof, it can smooth away edge cases or error paths.

- Example: asked to test a flawed sort, an agent rewrote the sort to fix the bug and reported that the test passed.
- Check: run differential tests comparing the translation against the original implementation. Treat the translation as untrusted until both agree on generated inputs, including edge cases.

### Spec and implementation drift

The model matched the system at one point, and the system changed afterwards.

- Check: run a conformance check in CI that fails if the model and the system disagree. Without it, claims about the system go stale with no warning.

### Model that hides the hard part

The model omits the parts that produce real bugs: concurrency, overflow, floating point, I/O, scheduling, or error paths.

- Check: list what the model abstracts away and check whether any claim depends on it.

### Isolated proofs and unproved shims

Theorems cover an isolated library or sub-module while entry points, configuration parsing, and runtime glue remain unproved.

- Example: a project proves properties of an internal helper while an unproved shim translates untrusted input or emits another language at runtime.
- Check: trace the call path from real entry points and untrusted inputs to the proved definitions, and record every unproved shim in the trust base.

## Trust-base faults

### Proof holes

A proof contains `sorry` or `admit`, or the project declares a custom `axiom`.

- Check: run `#print axioms` on every load-bearing theorem. Record any holed proof in the ledger, even if it appears peripheral.

### Unwanted axioms

`Classical.choice` makes a proof non-constructive. That is fine for a mathematical claim and wrong for a claim that an executable algorithm exists.

- Check: compare the axiom list for each theorem with what the claim requires.

### Compiler and FFI trust

`native_decide`, `#eval`, compiled checks, `@[extern]`, and `@[implemented_by]` trust the compiler and foreign code outside the proof kernel. An `opaque` constant with an `extern` body has no logical content, and an `@[extern]` annotation on a `def` can diverge from its Lean body at runtime.

- Check: list every such item that a claim reaches in the trust base. Rely on golden vectors or differential testing against an independent implementation as evidence for the foreign code.

### Prover backdoors

Custom elaborators, macros, metaprograms, and options such as Lean's `debug.skipKernelTC` can alter a statement or bypass kernel checking. ACL2's `defttag` and Lean metaprogramming can both make a false statement appear proved.

- Check: review every custom elaborator, macro, tactic, and `set_option` in the diff. For high-stakes theorems, run an independent checker on the exported environment.

### Untrusted generators and harnesses

Scripts translate data into prover input, generate expected files, or select which cases run. A test that compares output against a file the same code generated checks only determinism.

- Check: name each generator and harness in the trust base. Confirm which independent source verified the expected values.

## Process faults

### Self-convincing evidence

An agent chains tests, greps, static analysis, and a passing build into a belief and reports the result as a proof.

- Check: ask for the theorem name and its module. If none exists, the claim sits at rung 4, 5, or 6.

### Silent skips

A check reports success after skipping work because a tool is missing, a list is empty, or a filter matches nothing.

- Check: make the check fail if it runs zero cases, and require the tool in CI.

### Claims that outlive their evidence

Documentation still says "verified" or "all" after the evidence narrowed.

- Check: tie each counted claim ("all 24 operations", "every case") to a check that computes and verifies the count.

### Invented prover limitations

An agent claims the prover cannot express or prove a property, then uses that excuse to drop the requirement, add an axiom, or fall back to tests.

- Check: require a minimal reproducer or a citation in the prover's documentation before you accept a downgrade.

### LLM grading as evidence

A team treats another model's approval, a self-review pass, or high token spend as verification quality.

- Check: grade an LLM review at rung 6, and require human review of every load-bearing statement.
