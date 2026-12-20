# Black & White 1 after decompilation

**TL;DR — Keep a working copy of the finished C++ game. Test how it plays. Then move one part at a time to Rust and run the same tests.**

Imagine a villager carrying food to the store. You save the game halfway there. When you load it in the Rust version, will the same villager finish the trip? Will the store get the right amount of food, exactly once?

Questions like these tell us what to test before we change any code.

## What are we planning?

**Decompilation** means working backward from a released game to recover source code, the instructions a programmer can read and edit. The goal here is to turn those instructions back into a program that matches the original file exactly.

After that, we can start a **port**, a version of the game written in another programming language. We’d move from C++ to Rust while keeping the way the game plays. Whenever we’re unsure how something should work, we can run the finished C++ game to check.

This is a proposal for the [boltz fork](https://github.com/boltz/bw1-decomp), a separate copy of the project on GitHub. We’d forbid `unsafe` in all our Rust code, including tools and tests. That way, we keep Rust’s checks against memory errors, such as using a villager’s record after the game has freed that memory.

## How to use these guides

1. **[Map the code and data](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections).** Follow a single action through the game. A map like this is called a projection. It shows a reader or an AI assistant which code makes a decision and what changes as a result.
2. **[Test the C++ game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game).** Start with a unit test, a check of one small piece of code. Then test how the pieces work together. Use the same starting conditions and expected results in both languages.
3. **[Move the game to safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust).** Decide which part of the game looks after each town and villager. Learn when to clean up C++ first and how to make Rust reject unsafe code.
4. **[Let the machine play it](https://github.com/boltz/bw1-decomp/wiki/Automated-playthrough-testing).** Run the original game and the rebuilt game side by side with no screen and no player. Feed both the same recorded inputs and compare the world after every turn.

## What should we try first?

- **Save the starting point.** Keep the exact C++ code, the steps for turning it into a working game and a list of game versions. Make sure we can still run it without Rust.
- **Test the pause button.** Check which turn counter keeps ticking during a pause. Try a deliberately wrong answer in a test copy to make sure the test catches it.
- **Read a game file.** A pack holds several files or pieces of game data together. Build a tool that reads a pack without changing it. Use a pack we make ourselves to check the order and contents of its files. See which file the game finds when two share a name.
- **Follow the food delivery.** Check the villager’s choice, the route, the amount delivered and what happens after saving and loading.
- **Try one village.** Add a quest, a miracle and a chance to reward or scold a creature. Play the same sequence several times before moving on to the full campaign.

Before calling a piece of the port complete, check that the game actually uses it. It should pass the same tests as C++ and meet our safety and speed goals.

## Which versions should we compare?

Begin with Windows 1.20. Keep separate results for Windows 1.00, 1.10, 1.30 and Creature Isle. If they play differently, the Rust version should follow the rules of the version being tested. Check multiplayer separately, since several computers must agree on what happens each turn.

Use made-up examples for public tests. Keep original game files and players’ private saves off the wiki.

The examples link to [a saved copy of the C++ source](https://github.com/openblack/bw1-decomp/tree/96deffbb0ee6120933d713ff6da16a00067ad802). Check the examples against the finished code before starting the port.

## Decompilation research

The [Stubborn Functions Study](https://github.com/boltz/bw1-decomp/wiki/Stubborn-Functions-Study) reviews 468 near-matching Windows 1.20 functions and records which differences affected behavior, linkage or exact matching.

The [shared header findings](https://github.com/boltz/bw1-decomp/wiki/Shared-header-findings) table records, one row per finding, what was tested on the hard shared headers and the precompiled header, including the tests that failed.

## Notice

This is an unofficial fan research project. It is not affiliated with, endorsed by, or sponsored by Lionhead Studios, Microsoft, Electronic Arts or Feral Interactive. *Black & White* and related names are trademarks of their respective owners.

These pages contain original analysis and notes only. No game executables, assets or other original files are distributed here, and a legally obtained copy of the game is required to use anything described.

The notes are provided as is, with no warranty. Rights holders who have a concern can [open an issue](https://github.com/boltz/bw1-decomp/issues) on this repository and it will be addressed promptly.
