[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [How to map the code](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections) · [How to write safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust)

**TL;DR — Test the finished C++ game before changing it. List every function, give each important rule a test and use the same tests in Rust.**

The *legacy game* is the C++ version we want to keep working while we move to Rust. We can run it to answer questions like “What keeps ticking when the player hits pause?”

## Does every function need its own test?

A **function** is a named piece of code that does a job. A **unit test** checks one small job on its own. Start with functions that make a choice, change a value or turn one kind of data into another.

Some functions just pass along an answer, such as the amount of food in a store. The test that checks a delivery may already cover that job. Write down which test covers it. If you’d have to build a pretend town, store and villager just to test one function, try them together in the game.

Use the [maps of the code and data](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections) to make a list. For each function, record which versions use it, which other functions ask it to do work, what it reads and what it changes. Name the test that runs it. Mark any version or path through the code that no test has tried yet. For example, testing a full store leaves the empty store case open.

## Start with the pause button

At the start of a turn, [`GGame::StartTurn`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Game.cpp#L2054-L2075) updates two counters. The game adds one to `RealGameTurn` every time it runs this code. It adds one to `GameTurn` only when the game isn’t paused.

Suppose the counters start at 8 and 5. On a paused turn, we expect **9 and 5**. On the first turn after we resume, we expect **10 and 6**. Check both steps because a correct final count can hide a mistake on the first turn.

We can put the starting numbers, steps and expected answers in a small file called a **test fixture**. Both programs can read this file. It uses **JSON**, a text format that pairs names with values. Here, `schema` tells us which version of the file format to read. The `profile` names the game version, with `BW1W120` standing for Black & White 1 on Windows, version 1.20.

These numbers illustrate the rule in the source code. We still need to check them in the finished C++ game.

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

1. **Check C++ first.** Set up the game so it can safely start a turn. Run one turn with pause on (`true`) and one with pause off (`false`). Record both counters each time. If you need several parts of the game running together, this is an **integration test**.
2. **Check Rust.** Give the [Rust counter example](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust) the same starting numbers and steps. Compare each pair with the answers we checked in C++.
3. **Try the limits.** Run several paused turns in a row, then several normal turns. The game stores each count using [32 bits](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.h#L15-L23), each a 0 or a 1. These counters are *unsigned*, so every bit goes toward a whole number from 0 to 4,294,967,295. Check that adding one at the top takes the count back to zero.
4. **Make sure the test can fail.** In a throwaway copy, make both counters tick during a pause. The test should flag **9 and 6** on the first step, when it expects **9 and 5**.

This checks two counters. Write separate tests for the other work that `StartTurn` does.

## What if the answer looks right but the game changes?

Ask [`GData::Rand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.cpp#L45-L66) for a random number with a maximum of zero. It should give back zero. Also check its **seed**, the number the game uses to work out its next random number. The seed should stay the same.

Try the same starting seed twice. In one run, ask for a maximum of zero and then a maximum of ten. In the other, go straight to ten. The two answers for ten should match. If the game records events in a log, look for the extra request in the first run. Check that [the separate seed for local use](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Rand.cpp#L20-L37) stays untouched.

## How do we keep the comparison fair?

- **Save a working copy.** Record the exact C++ code, the settings used to build it, the game version and the set of game files. Check that the program really runs the code we want to test. Keep this copy unchanged as our reference.
- **Run two small programs.** Have one run the C++ tests and the other run the Rust tests. Use files to pass the same inputs to both. Record results, events in order and a lasting name or number for each object, such as a villager. That way the programs can run separately.
- **Protect the answers.** Review the C++ results and record where they came from. Keep the Rust tests from replacing their own expected answers. Review and explain any change to the reference.
- **Try awkward cases.** Check empty and full lists, values just below and above a limit, repeated calls, deleted villagers and files with the same name. If a tool makes up test cases, save its starting seed. Cut a failing case down to the fewest steps that still show the problem.
- **Decide how to handle old bugs.** Record surprising behavior before deciding whether to keep it. Test damaged files separately. Rust should reject bad data safely, even if the C++ game crashes or reads memory it shouldn’t.

## Which parts of the game should we test first?

| When | What to try | What to check |
| --- | --- | --- |
| First | Random numbers, movement, physics and saved games | Does each turn use the same random numbers? Do objects move the same way and keep their links after loading? |
| First | Villager choices, town supplies and creature learning | Who gets the food? Does a reward or punishment change the creature’s beliefs and next choice the same way? |
| Next | Quests, spells, miracles and the scripts that tell the game when to run events | Do the order, costs and effects match? Does the same task resume after we save and reload? |
| Along the way | The camera, sound, controls and menus | Does a click select the right object? Do sounds play on time? If a change affects play, test it during a full turn too. |

## How do we find the first turn that went wrong?

A **replay** repeats a set of player actions. Start with a short one. Save the starting village, both random seeds, the game version and settings. Record each action in order, including pauses and their timing.

Run it twice in C++. If the results differ, find out why before using either run as the expected answer. Then try the same replay in Rust. Find the first turn that differs. Record which part of the turn it was, which object changed, which value was wrong and what happened just before it.

Once short runs agree, try 10,000 turns. Compare the **simulation**, the part of the game that updates the world each turn. Check choices, requests for random numbers and when objects appear or disappear. One extra random number can change the next decision even if both villages still have the same population.

- **Check decisions exactly.** A rounded number near a cutoff can change what a villager does. The [project’s test notes](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/docs/differential_testing.md#L95-L106) show why a value of exactly 4.0 matters. If rounding changes a choice, record the exact bits that store the number and the order of the calculations. Keep a separate list of any small differences we allow in the graphics.
- **Check multiplayer separately.** The [network checksum](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Network.cpp#L77-L112) is a number computers can compare to spot a disagreement. It includes counts of how often the game sets aside and frees memory. If the checksums differ, check those counts and compare what happened in the world. To play with the original game, also test whether the two versions understand each other’s messages and stay on the same turn.

To run replays like this with no screen and no player, see [automated playthrough testing](https://github.com/boltz/bw1-decomp/wiki/Automated-playthrough-testing).

## When is a piece ready to use?

- [ ] C++ and Rust pass the same tests for every game version we claim to support. The list shows any skipped cases.
- [ ] The tests catch a likely mistake, such as both counters ticking during a pause.
- [ ] The game uses the new code in a real task. If we save a delivery halfway through and reload, the villager finishes it and the store gets the food exactly once.
- [ ] We’ve recorded how we handled each problem we could repeat. We’ve kept a **regression test** for each fix so we’ll know if the bug comes back.
- [ ] The [Rust safety and speed checks](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust) pass.

Use made-up data for public tests. Keep original game files, players’ saves and private records of play on your own machine.
