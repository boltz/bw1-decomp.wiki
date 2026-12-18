[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [Unit testing the legacy game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game) · [Porting to safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust)

**TL;DR — Give the AI a small, source-linked map for the behavior it is about to test or port.** Begin with callers and callees, ownership and lifetimes, and reads and writes. Use that map to identify the tests needed before translation.

A projection is a focused view of a codebase or a test run. [GitHub Next Projections](https://githubnext.com/projects/projections/) supports custom extractors that produce [structured snapshots](https://github.com/githubnext/projections/blob/v0.3.2/docs/contracts/extractions.md). Generate machine-readable JSON for AI tools and a diagram or diff for human review from the same underlying records.

The existing BW1 views answer questions about symbols, file ownership, matching and linkage. The views below are proposals for the port. Knowing which source file defines a symbol does not establish who owns a live object, how long it lives or which gameplay decisions depend on it.

## Build these three views first

| View | What to extract | What the AI should do with it |
| --- | --- | --- |
| Function dependencies | Full signatures, callers, direct calls, possible virtual targets, callbacks, version conditions and outside libraries | Choose a small testable routine, find its callers and flag unresolved calls. Group mutually dependent functions when an isolated test would require too many substitutes. |
| Ownership and lifetimes | Construction, storage, references, list membership, deletion requests, actual destruction and stale-reference checks | Propose an owner and a Rust representation. Ask which references can outlive the object. Record evidence for each answer. |
| Data flow and side effects | Inputs and outputs, fields and globals read or written, file and log operations, random draws, ordered events and conditions | Identify setup, observables and boundary cases. Compare all relevant state changes, including changes that leave the return value untouched. |

Start with one function and its neighbors. Expand only when a missing dependency could change a test or an ownership decision. Model each game profile separately. Label unsupported builds, unresolved calls and missing observations explicitly.

## Worked example — random numbers

Take [`GData::Rand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.cpp#L45-L55), called by [`GRand::GameRand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Rand.cpp#L8-L11). A useful record for an assistant would contain the following facts and questions.

| Item | Source-based interpretation |
| --- | --- |
| Inputs | An unsigned maximum, source file and line for diagnostics |
| Conditional reads | The logging flag, and when logging is enabled, the seed, turn and diagnostic context |
| Boundary | A zero maximum returns zero before calling `LHRand`. Logging can already have taken place. |
| Possible mutation | For a nonzero maximum, [`LHRand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Lionhead/LHLib/ver5.0/LHRand.h#L4-L7) receives the game seed by reference. Establish the exact transition from the reference. |
| Separate state | The local random stream has its own seed. Check that a game draw leaves the local stream alone. |
| Rust proposal | Give the operation exclusive access to the game stream and pass diagnostic context explicitly. Verify the upper-bound conversion before choosing the internal integer types. |

This yields a test the AI might miss by looking only at the result. Run two copies from the same seeds. In one, draw with a maximum of zero and then draw with a positive maximum. In the other, make just the positive draw. Compare the positive result, final seeds and logging events. The extra zero request may appear in the log without advancing the stream.

## Add the next views when they answer a question

- **Inheritance and dispatch.** Map virtual overrides, state tables and callbacks. For [villager states](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/VillagerStates.h#L15-L30), follow one transition through its exit, entry, update and save/load handlers. A convenient C++ file boundary may split a single behavior.
- **Serialization.** Record field order, widths, version guards, reference indices, checksums and deferred fixups. Check that loading a shared object twice yields two references to one object.
- **Test coverage.** Connect public behavior to the functions, branches and profiles each case actually exercises. Identify functions reached only through a substitute and cases with no checked outcome.
- **Migration status.** Map each behavior to its original C++ location, any modernized C++ version, Rust implementation, passing cases, remaining callers and unresolved issues. Allow one C++ function to map to several Rust functions or vice versa.
- **Replay differences.** Compare ordered observations by scenario, turn, phase, object and field. If one extra random draw precedes a changed villager action, start the investigation at that draw.

## Instructions for an AI-assisted port

1. Pin the source revision, profile, module and full function identity. Include the relevant declarations, source links, callers, known version differences and test IDs. Keep the scope and omissions visible.
2. Separate **observed** behavior from **inferred** ownership and **unknown** relationships. A pointer can represent ownership, a temporary borrow or a lookup. A call graph alone cannot decide which.
3. Generate a normal case, a boundary case and a plausible incorrect implementation the tests must reject. Confirm expected values against the original C++ before generating the Rust replacement.
4. Draft the smallest safe Rust change that preserves the behavior. Review updates, object lifetimes, numeric conversions and error paths. If the design seems to require `unsafe`, revisit the ownership model.
5. Compare the same tests in both languages. Save the first differing input and observation. Recheck callers and regenerate affected projections after source changes.

## Keep the evidence useful

Use stable behavior IDs and include source revision, profile, extractor version, scenario and seed in each run. Preserve raw observations for debugging. Translate pointers to stable test IDs only where object identity is established. Preserve event order, aliases and deletion timing.

Track four questions independently. Which behaviors have tests? Which pass in Rust? Which are actually used by the running port? Which still have unresolved safety, compatibility or performance issues? A missing comparison stays unknown. A good overall percentage cannot clear a failing creature, save or simulation test.
