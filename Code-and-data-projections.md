[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [How to test the game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game) · [How to write safe Rust](https://github.com/boltz/bw1-decomp/wiki/Porting-to-safe-Rust)

**TL;DR — Give an AI assistant a map of one game action. Show which code runs, what information it uses and what changes. Use that map to plan tests before moving the code to Rust.**

A villager takes food to a store. Where did the amount come from? Which piece of code adds it to the store? Could loading a save add it twice?

A **projection** is a map of the code or a test run that helps answer one of these questions. Link each claim to the lines of code or the test results that support it.

## Follow one delivery through the code

Start with a **function**, a named piece of code that does a job. For a food delivery, find the function that changes the amount in the store. Then make three views of its work.

### 1. Which functions run?

When one function asks another to do a job, programmers say it *calls* that function. A **call graph** draws an arrow from the caller to the function it asks for help. Follow the arrows back to the villager’s decision and forward to the change in the store.

Show each function’s full name, what information it takes in and what it gives back. Include code from outside libraries, collections of functions the game can use. When an event such as a delivery triggers a function, follow that **callback** too. If the game can pick different functions as it runs, list the possible choices. Mark any we haven’t identified.

### 2. Who looks after the villager?

The game keeps a record for each villager and town. We call each record an **object**. Its **owner** is the part of the program responsible for keeping it alive and freeing its memory. Its **lifetime** runs from the moment the game creates it until the game destroys it.

Track how a villager joins a town, where the game keeps lists of villagers and what happens when one leaves or dies. The game may stop giving a villager work before it removes the record. Check whether another part of the game can still find it during that gap or tries to use it after it’s gone.

A **pointer** stores the address of something in memory. A town might use a pointer to find a villager while another part of the game owns the record. Look for the code that creates and removes the record before choosing an owner in Rust.

### 3. What changes along the way?

Trace the amount of food from the villager’s load to the store. Mark where the code reads a value and where it changes one. Include changes to shared data, files and the order of events.

A function might report success and still add the food twice. That change to the store is a **side effect**, something the function does beyond giving back an answer. The test needs to check both.

## A real example from the code

Can a request for a random number change the game even if the answer is zero? The game uses a number called a **seed** to work out which random number comes next. If two games start with the same seed and make the same requests, we expect the same sequence.

Follow the call from [`GRand::GameRand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Rand.cpp#L8-L11) to [`GData::Rand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.cpp#L45-L55). The request includes a maximum value that can’t be negative, plus the file name and line number where the request began.

- If logging is on, the game writes a record of the request, including the seed and turn. A **log** is a running list of events we can check later.
- If the maximum is zero, the function returns zero at that point. The log may already have changed, but the game has skipped the step that updates the seed.
- For a positive maximum, the function calls [`LHRand`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Lionhead/LHLib/ver5.0/LHRand.h#L4-L7). It passes the seed **by reference**, which gives the function access to the stored seed itself. Run the C++ version to check exactly how that value changes.

### Try two runs from the same starting point

| Run | First request | Second request |
| --- | --- | --- |
| A | Maximum of 0 | Maximum of 10 |
| B | Maximum of 10 | No further request |

Compare the answers to the two requests with a maximum of 10. They should match. Check the final seeds as well. If logging is on, expect an extra entry in run A. The game also keeps a separate seed for local requests. Check that neither run changes it.

In Rust, give the function that picks the number sole access to the game seed while it works. Supply the details it needs for the log. Check how C++ handles very large limits before choosing how Rust will store those numbers.

## Give a person and an AI the same evidence

[GitHub Next Projections](https://githubnext.com/projects/projections/) can run a small program called an **extractor**. It picks out facts from the source or test results and saves a [snapshot](https://github.com/githubnext/projections/blob/v0.3.2/docs/contracts/extractions.md), a record of what it found for that version. Save the facts as **JSON**, a text format that pairs names with values. An AI can read the file, and a reviewer can see the same facts as a diagram or a list of changes.

The project’s current maps show where a function is defined, how closely the rebuilt code matches the original and whether the game uses it. They can’t tell us who owns a villager while the game runs. That’s why we’re proposing these extra maps for the move to Rust.

Start with one function. Include its exact source version, the game release, nearby code and tests. Add more code only when it could change a test or our choice of owner. Keep the results for each game release separate and label any versions we haven’t tested.

Ask the AI to distinguish what it read in the code, what a test confirmed, what it inferred and what remains unknown.

1. Ask for a normal case and a **boundary case**, such as a maximum of zero where a rule changes. Have the AI suggest a plausible mistake that each test should catch.
2. Check the expected answers in C++ first. If several functions rely on each other, test them together. Flag any code the test skipped or replaced with a stand-in. If a test runs the delivery code but never checks the food supply, record that gap.
3. Ask for one small Rust change. Review who can change the data, when objects disappear, how numbers convert and what happens on errors. If the design calls for `unsafe`, rethink it. That keyword allows operations whose memory safety Rust can’t verify on its own.
4. Run the same tests in both languages. Save the first difference and the input that caused it. Check the functions that use the changed code and refresh any maps affected by the change.

## What to map as the port grows

- **Villager decisions.** A villager’s current task is its *state*. The [state table](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/VillagerStates.h#L15-L30) tells the game which code handles starting, updating, ending and saving that task. Follow a task change across files. If several kinds of objects share a basic action, show which version each kind runs.
- **Saved games.** Record the order of values in the file, the space each takes and which game versions use it. Show how the game detects damaged data and when it connects records by number. If two villagers share a town, check that both point to the same town after loading.
- **Replays.** A replay runs the same player actions again. Match up the turns, the part of each turn, the objects and the values that changed. If an extra random draw came before a changed decision, start there.
- **Progress.** Link each behavior to the old C++, any cleaned-up C++, the Rust code and the tests. One old function may become several new ones, or several may become one. Keep separate records of which tests exist, which pass, which Rust code the game uses and which problems remain.

Give each test a name that stays the same across runs. Record what the player did, the game settings, the starting seeds and the version of the extractor. Keep the original observations for review. Use the same label for two memory addresses only when there is evidence they refer to the same object. Preserve the order of events and the time of each deletion.

A missing test result stays unknown. One broken save still needs attention even if the rest of the tests pass.
