[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [How to test the C++ game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game) · [How to write safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust)

**TL;DR — A byte-matching build needs no playthrough: the file hash is the test. Once the code changes, run the original game and the rebuilt game side by side with no screen and no player, feed both the same recorded inputs, and compare a fingerprint of the world every turn.**

Nobody wants to play the whole game by hand after every change. This page lists the ways to let the machine play it, and says which ones to build first.

## When do we need this at all?

When the build matches the original file byte for byte, the rebuilt game *is* the original game. A playthrough can't find anything the hash check hasn't already ruled out.

Testing by play matters in three cases:

- **Units that are equivalent but not identical.** They behave the same, we think, but the bytes differ.
- **Any change to the source.** A bug fix, a mod, a new feature.
- **A port.** A modern compiler, 64-bit, another operating system or another language.

In all three, the original Windows game is the **oracle**: the program whose answers we treat as correct.

## The plan

Build one test rig with four parts.

| Part | What it does | Why it matters |
| --- | --- | --- |
| **Headless run** | Runs the game with drawing and sound switched off, as fast as the processor allows | A full land takes minutes, not hours, and many copies can run at once |
| **Deterministic replay** | Feeds a recorded list of inputs, turn by turn, to both games | Both games get exactly the same play, with no person involved |
| **State hash** | Works out one number from the whole world at the end of each turn | Comparing two numbers per turn finds the first turn that went wrong |
| **Scenario scripts** | Uses the game's own challenge scripts to set up and drive situations | Each scenario is a small file that anyone can rerun |

**Headless** means running without a window. **Deterministic** means the same inputs always give the same results. A **hash** is a short fingerprint of a lot of data: if two hashes differ, the data differs.

A fifth part tells us how much we've covered:

- **Coverage.** Record which functions actually ran during the scenarios. "Every scenario" isn't a list anyone can finish, so the honest goal is "every function ran at least once, and the important ones ran at their limits". Functions that never ran show which scenario to write next.

## What already exists

The project already has a **function-level** tester. It runs the original machine code and our compiled code in an emulator on the same random inputs, and compares everything a caller could see. It's described in the project's [differential testing notes](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/docs/differential_testing.md).

It is fast and needs no game window, so it's the best tool for small functions that work things out: maths, gesture matching, random numbers. It tests one function alone, from made-up states. It can't tell us whether a whole turn, a quest or a saved game still works. The rig on this page fills that gap.

## What to check before building anything

Each of these is an open question. None has been checked yet.

1. **Is a turn deterministic?** Run the original game twice from the same save with the same inputs. If the two runs differ, find out why first. Likely causes are the clock, the order sounds finish in, and reads of memory that was never set. Multiplayer needs every computer to agree, and the game has a [network checksum](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Network.cpp#L77-L112) for that, which suggests a turn is meant to be repeatable.
2. **Can the checksum be the state hash?** It already exists and runs in the original game. It also counts how often memory is set aside and freed, so a port that manages memory differently would need its own hash of the world instead.
3. **Where do inputs enter the turn?** The replay has to record and inject at one place, after the mouse and keyboard have been turned into game actions.
4. **Can drawing and sound be skipped without changing the turn?** If the simulation waits on a sound or a frame, a headless run plays differently from a real one.
5. **How far can challenge scripts reach?** They can create things, move the camera and run the story. Check whether they can also cast miracles and act as the hand.

## Other tools, and when to use them

- **Swap functions to find the culprit.** Build a game that is half original code and half rebuilt code. If it goes wrong, halve again. This finds the function that causes a difference the state hash has spotted.
- **Long unattended runs.** Let computer players fight each other overnight, or feed the game random clicks, and collect crashes. This finds bugs nobody thought to write a scenario for.
- **Memory checkers.** On a modern compiler, turn on the checkers that catch reads past the end of a list or use of freed memory. Expect them to find bugs the original game has too.
- **Save and load round trips.** Load a save, play a fixed number of turns, save again, and compare the file with the original game's.

## Limits

- **A port changes the arithmetic.** The original game does its sums on the old x87 part of the processor. A modern compiler uses different instructions that round slightly differently, and one rounded number near a cutoff can change what a villager does. An exact hash then fails within a few turns for a reason that isn't a bug. The choices are to keep the old arithmetic, or to compare decisions exactly and positions within a small allowance.
- **A pass is evidence, not proof.** A replay only shows that the situations in it still work.
- **The original game's bugs are part of the answer.** If the original reads unset memory, two runs of it may disagree. Record that and decide whether the rebuilt game should copy it.

## Suggested order

1. Check that a turn is deterministic in the original game, with the simplest possible replay: no input at all for 1,000 turns, run twice.
2. Add the per-turn hash and print it from both games.
3. Add input recording and replay for one short play session.
4. Switch off drawing and sound, and confirm the hashes don't change.
5. Write the first scenario scripts, starting with the [food delivery and the pause button](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game).
6. Measure coverage and write scenarios for what never ran.

Use made-up saves and scripts for public tests. Keep original game files and players' saves on your own machine.
