[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [Code and data projections](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections) · [Porting to safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust)

**TL;DR — Write tests against the completed C++ game before modernizing or translating it.** Inventory every function. Give every important behavior a test at the level where a mistake would be visible. Reuse the same inputs and expected results in C++ and Rust.

## Which functions need their own unit tests?

Start with small functions that make decisions, change state, convert data or handle boundary conditions. A pass-through getter can be covered by its caller. Record the test that covers it. If a function depends on several live systems, an integration test may be more informative than a unit test full of substitutes.

The inventory should identify the function, game version, callers, state touched, tests, uncovered branches and known limitations. Use the [projections](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections) to build the first list. Give each function an explicit disposition such as directly tested, exercised by a named scenario, version-specific, or still untested.

| Level | BW1 example | Check |
| --- | --- | --- |
| Unit | Draw a random number with a maximum of zero | The return is zero and the game seed stays unchanged. |
| Integration | A villager delivers food | Check the target, the villager’s load, the store’s balance and the order of events. |
| Simulation | Replay a village from the same starting state | Compare decisions, object creation and deletion, random draws and state at each turn. |
| Regression | Reload a save during a quest | The same task resumes, object references still agree and the next actions match. |

Turn every reproducible discrepancy into a small permanent test, whichever level exposed it.

## First worked example — a paused turn

The opening of [`GGame::StartTurn`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Game.cpp#L2054-L2075) advances `RealGameTurn` every time. It advances `GameTurn` only while unpaused. Both fields are [32-bit unsigned counters](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.h#L15-L23).

Here is a proposed language-independent fixture for that part of the function. These values illustrate the source rule. They have not been captured from a completed build.

```json
{
  "schema": 1,
  "case": "turn-counters.pause-resume",
  "profile": "BW1W120",
  "initial": { "real_game_turn": 8, "game_turn": 5 },
  "steps": [
    { "paused": true,  "expected": { "real_game_turn": 9,  "game_turn": 5 } },
    { "paused": false, "expected": { "real_game_turn": 10, "game_turn": 6 } }
  ]
}
```

1. Run the original C++ routine with a valid surrounding game state. Observe both counters after each call. If the whole game is needed, record this as an integration test.
2. Run the same fixture through the [Rust counter update](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust). Compare after **each** step, so a later correction cannot hide a temporary divergence.
3. Add tests for repeated pauses, normal turns and wraparound at `4,294,967,295`. In a disposable test copy, deliberately advance both counters while paused. The suite must catch it on the first step.
4. Keep a separate test for the remaining effects of `StartTurn`. Checking two fields establishes only that part of its behavior.

Another useful case is [`GData::Rand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.cpp#L45-L66). At a zero bound the function can still log the request. Check the returned zero, unchanged seed and next nonzero draw. With logging enabled, check the event separately. Keep [local randomness](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Rand.cpp#L20-L37) independent from the game stream.

## How to keep the tests useful through two languages

- **Freeze the reference.** Record the exact completed C++ revision, build settings, game profile and data-set identifier. Verify that the reference actually runs the intended source. Preserve an unmodified copy.
- **Use two runners.** A C++ program reads fixtures and emits observations. A Rust test runner reads the same fixtures. Exchange values, stable IDs and ordered events through files. This avoids a direct cross-language memory interface.
- **Keep expected answers independent.** Review the C++ observations and record them with their provenance. A Rust change must not silently regenerate its own expected results. Require a reason and review for changes to the reference.
- **Cover difficult inputs.** Use empty and full collections, thresholds and neighboring values, repeated calls, deleted IDs, duplicate asset names and version differences. Log the seed for generated cases and shrink any failure to a small reproducible example.
- **Separate compatibility from fixes.** Characterize legacy quirks first. Decide explicitly which to preserve and which to correct. For malformed files, define safe rejection and test it in isolation. There is no requirement to reproduce crashes, memory corruption or invalid reads.

## Which systems come first?

| Priority | Systems | Key evidence |
| --- | --- | --- |
| First | Random numbers, math, physics, loading and saving | Seed progression, threshold decisions, coordinate changes, object identity and round trips |
| First | Villager AI, town needs and economics, creature intelligence and learning | Chosen action, target, reward or punishment, belief changes and next decision |
| Next | Spells, scripts, quests and miracles | Event order, task state, costs, effects and saved progress |
| Alongside gameplay | Rendering, input, audio and UI | Picking and hit areas, camera views, cue order and timing. Promote anything that changes gameplay into the simulation checks. |

## Replays and the first difference

Start with a short deterministic scenario. Record the starting save or constructed state, both random seeds, pause and timing inputs, ordered player actions, version and relevant settings. Run the C++ reference twice first. Resolve unexplained differences before treating a trace as the expected result.

Compare the same scenario in Rust. Report the earliest differing turn, phase, object, field and preceding event. Extend stable cases into longer runs, such as 10,000 turns. A single extra random draw matters even if the village population still agrees.

[The game’s network checksum](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Network.cpp#L77-L112) includes allocation and deletion counts. Keep that diagnostic separate from a comparison of gameplay state. Original multiplayer interoperability requires its own protocol and synchronization tests.

Compare exact values for discrete state and decisions. Record float bits and operation order when a difference changes a branch. The [existing differential-testing notes](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/docs/differential_testing.md#L95-L106) give examples involving a threshold of exactly 4.0 and rounding. Document any allowed visual tolerance separately.

## Before accepting a converted module

- [ ] Tests pass on the frozen C++ reference and the Rust implementation for every claimed profile.
- [ ] The tests reject a plausible wrong result. Missing cases and skipped profiles remain visible.
- [ ] Real callers pass an integration test. Stateful behavior survives a save, reload and continuation where applicable.
- [ ] New discrepancies have a regression case and a recorded resolution.
- [ ] The [Rust safety and performance checks](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust) pass.

Use synthetic fixtures in the public repository. Keep player data, original game files and private traces local.
