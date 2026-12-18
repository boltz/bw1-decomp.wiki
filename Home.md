# Black & White 1 after decompilation

**TL;DR — Keep the completed C++ game as the reference. Map how it works, capture its behavior in tests, then port one subsystem at a time to safe Rust.** Every Rust crate we write should forbid unsafe code.

This is a proposal for the [boltz fork](https://github.com/boltz/bw1-decomp). Work on the port would start after the matching decompilation is complete.

## Where to start

1. **[Code and data projections](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections)** — Give contributors and AI tools a map of callers, shared state, object lifetimes and test gaps.
2. **[Unit testing the legacy C++ game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game)** — Capture expected behavior before changing the source. Reuse the same cases for C++ and Rust.
3. **[Converting C++ to safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust)** — Decide where modern C++ helps, redesign ownership and enforce the safety policy.

## First milestones

- Freeze the finished C++ source, build instructions and supported game versions. Keep the original project independently buildable.
- Pick a small routine. Map its dependencies, write boundary tests and make sure the tests reject a deliberately wrong answer.
- Build a read-only pack inspector. Compare file order, name lookup and payloads using synthetic packs.
- Follow one villager collecting food through the whole game loop. Check its decisions, the food transfer and what happens after a save and reload.
- Expand to one playable village with a quest, a miracle and creature feedback. Compare repeated playthroughs before expanding to the campaign.

A useful first result is a small piece of Rust that passes the same tests as the original C++. Count a subsystem as ported only when its real callers use it and its behavior, safety and performance checks pass.

## Scope

Start with Windows 1.20 as the reference for the first scenario. Keep version-specific behavior explicit for 1.00, 1.10, 1.30 and Creature Isle. Keep player-owned game files and private saves out of public fixtures. Track multiplayer compatibility separately from single-player progress.

These notes use [the C++ source at 96deffb](https://github.com/openblack/bw1-decomp/tree/96deffbb0ee6120933d713ff6da16a00067ad802) for examples. Recheck them against the finished source when the port begins.
