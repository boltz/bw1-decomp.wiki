[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [How to map the code](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections) · [How to test the game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game)

**TL;DR — Move one part of the finished C++ game at a time to Rust. Keep the rules that make the game play the same way. Set Rust to reject `unsafe` in all the code we write, including tools and tests.**

Two villagers live in the same town. Both need to find the town’s food store. If one villager dies, the town still needs its store. Before we translate the code, we need to know who looks after each record and when the game can remove it.

Rust calls this **ownership**. The owner of a record is responsible for freeing its memory. Another part of the game can **borrow** the record, which means using it for a while without taking over that job.

The `unsafe` keyword allows certain operations whose safety Rust can’t check on its own. We’ll use ownership and borrowing to handle the town and its villagers without those operations.

## Should we change the C++ first?

Start by [testing the C++ game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game). Keep a copy we can still build and run on its own. A **port** moves the game to another language, in this case Rust. We can choose a route for each part.

- **Go straight to Rust** when we can explain what goes in, what comes out and what changes. A turn counter or a tool that reads a game file makes a good first project.
- **Clean up a small part of C++ first** if it’s hard to tell who can change or delete a record. For example, pass a town directly to the code that needs it. That makes it easier to see who can change the town. Try this in a separate copy. Keep the change if it makes the Rust version easier to write or helps us run both languages together. Compare it with the original first.
- **Rewrite all the C++ in modern C++** only if we want to keep a modern C++ edition. We’d have two large rewrites to test and maintain.
- **Skip C# as an intermediate step.** C# usually runs on .NET, which uses [garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) to reclaim memory when a program can no longer reach a record. That still leaves us with the question of who should own the town in Rust.

Use **Cargo**, the tool that builds and tests Rust programs. Start the port in a separate **workspace**, a group of related projects that Cargo manages together. Put the game rules in a library so several programs can use the same code. Start with one small program that runs the tests. We can split off code for files, the game world and Windows as we learn what each needs from the others.

## Try one small change first

A function is a named piece of code that does a job. In C++, one job of [`GGame::StartTurn`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Game.cpp#L2054-L2061) is to update two counters. `RealGameTurn` counts every turn, even during a pause. `GameTurn` counts only turns when the game isn’t paused. We can test this rule with just two numbers and the pause button.

In the Rust example, `struct GameData` groups the counters into one record. Their names follow Rust’s style, with an underscore between words. Each counter is a `u32`, a [whole number from 0 to 4,294,967,295](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.h#L15-L23). Inside `impl GameData`, the line that starts with `fn` gives the record a function called `advance_turn`. Its job is to update the counts.

Here, `&mut self` lets the function borrow the record and change it. As it builds the program, Rust checks for conflicting uses of that record during the borrow. The pause setting is a `bool`, a yes or no value. When it’s `true`, we’re paused. The line `if !paused` reads “if the game isn’t paused.”

```rust
#![forbid(unsafe_code)]

struct GameData {
    real_game_turn: u32,
    game_turn: u32,
}

impl GameData {
    fn advance_turn(&mut self, paused: bool) {
        self.real_game_turn = self.real_game_turn.wrapping_add(1);
        if !paused {
            self.game_turn = self.game_turn.wrapping_add(1);
        }
    }
}

#[test]
fn pause_then_resume() {
    let mut data = GameData { real_game_turn: 8, game_turn: 5 };
    data.advance_turn(true);
    assert_eq!((data.real_game_turn, data.game_turn), (9, 5));
    data.advance_turn(false);
    assert_eq!((data.real_game_turn, data.game_turn), (10, 6));
}

#[test]
fn unsigned_counters_wrap() {
    let mut data = GameData { real_game_turn: u32::MAX, game_turn: u32::MAX };
    data.advance_turn(true);
    assert_eq!((data.real_game_turn, data.game_turn), (0, u32::MAX));
    data.advance_turn(false);
    assert_eq!((data.real_game_turn, data.game_turn), (1, 0));
}
```

Each `#[test]` marks a check that Cargo can run. In the first test, `let mut` creates a record we can change, starting at 8 and 5. Each `assert_eq!` checks that the two actual numbers equal the pair we expect. Pausing gives us **9 and 5**. Resuming gives us **10 and 6**. The [same example in a test file](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game) shows how both languages can use those numbers.

The second test starts both counters at their largest value, `u32::MAX`. Adding one should take a counter back to zero. Rust’s [`wrapping_add`](https://doc.rust-lang.org/std/primitive.u32.html#method.wrapping_add) does this on purpose, both while we develop the game and when we build it for players. We still need tests for the rest of the turn.

## Who owns the town?

In C++, a **pointer** holds a memory address. A villager may use one to find a town. Having the address tells us where to look. We still need to find out which part of the game creates the town and which part removes it.

The game treats each town or villager as an **object**, a record with actions it can perform. In Rust, one option is to let the world own these objects. Give each town an ID, a label that singles it out. Each villager can keep a `TownId`. Each town can keep a list of `VillagerId` values. Separate types let Rust catch a town ID used by mistake where a villager ID belongs.

Suppose we remove villager 12 and reuse that space for a new villager. If we only kept the number 12, an old task could go to the wrong person. A [store such as `slotmap`](https://docs.rs/slotmap/latest/slotmap/) adds a version number to the ID. When the space gets reused, the version changes. Looking up the old ID can now return “missing.” Rust uses `Option` when the answer can be either a value or nothing.

### Keep the order of events

- List villagers in the order they should act. A [hash map](https://doc.rust-lang.org/std/collections/struct.HashMap.html#method.iter) lets us find a record using a key such as an ID. Going through the entire map can give us the records in any order.
- If the first villager delivers food, update the store at the same point in the turn as C++. The second villager may check the food supply right away. Read the first villager’s load, end that borrow and then change the store.
- [The C++ code for removing an object](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/GameThing.cpp#L82-L152) can mark it as unavailable before it frees the memory. Check when a villager stops acting and when other villagers stop finding it. Keep both steps.
- A villager’s current task is its **state**. The [state table](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/VillagerStates.h#L15-L30) lists which functions the game calls when a task starts, changes, ends, plays an animation, loads or saves. Keep the task numbers and the order of these calls.

### How much access does a job need?

Give each function only what it needs. If `T` stands for a type of data such as a town, a function can read a town through `&T`. To change it, ask for an exclusive borrow with `&mut T`, as we did for the counters.

Keep a value right in its owner when that’s easy. If the owner needs to keep one record in a separate piece of memory, `Box<T>` looks after it. For a list that grows, such as the people in a town, use `Vec<T>`. Rust frees that memory when it’s no longer needed. If cleanup takes an extra step, such as stopping a sound, put that step in `Drop`. Rust runs it when it removes the value.

A C++ function might get the address of the first villager in a list and a separate count. Modern C++ can pass them together with `std::span`. In Rust, a **slice** is a borrowed view of all or part of a list. Pass `&[T]` to read it or `&mut [T]` to change entries. Loop over the entries or check that a position exists before using it.

When objects share features, give each record the pieces it needs. For a fixed set of choices, like the tasks we support, use an **enum**. It lets Rust check that we handle every choice. Suppose both towns and villagers need a “save” action. A **trait** can require that action while letting each type supply its own code. A table of functions also works when the game already picks actions by number.

## Will an old saved game still load?

Read each value in the same order and with the same number of bytes the file uses. A byte is eight bits, each a 0 or a 1. For example, [`bool32_t`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/include/re_common.h#L8-L13) uses 32 bits for a yes or no value. Check how C++ reads it. Some numbers pack several settings into individual bits. Others have a special meaning like “no town.”

Check those numbers before turning them into [Rust enum choices](https://doc.rust-lang.org/reference/type-layout.html#reprc-field-less-enums). When a file might contain bad data, return a `Result`. That gives the rest of the game either the data it asked for or an error it can handle.

The [saved game uses numbers to link records](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/GameOSFile.cpp#L1434-L1540). Match each number to the ID the running game uses. [Record a new object before reading the objects inside it](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/GameOSFile.cpp#L1394-L1432), then finish connecting them once they exist. If two villagers shared a town, make sure they still share one town after loading. When saving, write the numbers the old format expects. Memory addresses, Rust’s internal IDs and raw copies of Rust records don’t belong in the file.

## How do we keep our Rust code safe?

Rust checks how we use memory. For example, it can reject code that tries to keep a borrowed town record after its owner has removed it. We can make the build fail if someone uses [unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html) in our game, tests or tools.

The first line in the turn example, `#![forbid(unsafe_code)]`, sets this rule for one **crate**, a unit of Rust code built together. Cargo groups one or more crates into a **package**. Each package has a settings file called `Cargo.toml`.

Put the rule in the workspace’s main `Cargo.toml`. Cargo calls rules like this **lints**, checks that can warn us or stop the build. Here, `forbid` stops the build.

```toml
[workspace.lints.rust]
unsafe_code = "forbid"
```

[Each package must opt in](https://doc.rust-lang.org/cargo/reference/workspaces.html#the-lints-table). Add this to **every package’s** `Cargo.toml` so it uses the shared rules.

```toml
[lints]
workspace = true
```

Have the automatic checks that run on every change verify that each package uses the rule. Also check that the settings used to build the code can’t weaken it. If a task seems to need `unsafe`, take another look at who owns the data and how much access the task needs.

This rule covers the code we write. Rust’s own library and outside code for graphics, sound or Windows may use `unsafe` inside. Review the libraries we rely on and what they call. Keep our own code under the same rule wherever we put it.

## Can tools do the translation?

[C2Rust](https://github.com/immunant/c2rust) translates a version of C called C99 and produces Rust that uses `unsafe`. [bindgen](https://rust-lang.github.io/rust-bindgen/cpp.html) can describe some C and C++ functions so Rust knows how to call them. We still have to decide who owns a town and when a villager can change it.

For tests, start with separate programs that read the same files. Only connect C++ and Rust inside one running game if we need that to play during the move and can keep our safety rule.

- [CXX](https://github.com/dtolnay/cxx), a tool for calling between the languages, needs the 2011 version of C++ or newer. The game uses [Visual C++ 6](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/README.md#L20-L28), an older tool for turning C++ into a working program. It falls outside [Microsoft’s promise about which versions can work together](https://learn.microsoft.com/en-us/cpp/porting/binary-compat-2015-2017?view=msvc-170).
- A **DLL** is a library Windows loads while a program runs. A [64-bit program can’t load a 32-bit DLL](https://learn.microsoft.com/en-us/windows/win32/winprog64/process-interoperability). Those numbers describe how the programs handle memory addresses. Check early how we’ll handle [scripts and saved tasks](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/ScriptDLL.cpp#L28-L77), [sound](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/docs/getting_started.md#L126-L130) and video if we move to 64 bits.
- If one side sets aside memory, let [that same side release it](https://learn.microsoft.com/en-us/cpp/c-runtime-library/potential-errors-passing-crt-objects-across-dll-boundaries?view=msvc-170). Keep the rules that run the world working without a window so we can test them on their own.

The [fish project](https://fishshell.com/blog/rustport/) explains how much work it took to connect two languages during a move to Rust. For a game example, compare the [Rust file reader](https://github.com/ja2-stracciatella/ja2-stracciatella/blob/master/rust/stracciatella/src/vfs/mod.rs) in Jagged Alliance 2 Stracciatella with the [separate code that connects it to the game](https://github.com/ja2-stracciatella/ja2-stracciatella/blob/master/rust/stracciatella_c_api/src/c/vfs.rs).

## When can we switch a part of the game to Rust?

1. Run `cargo test --workspace` for all the packages. Run `cargo test --workspace --release` to repeat the tests with the speed settings used for players.
2. Run Clippy, a tool that checks Rust code for common mistakes. [Fuzz the file readers](https://rust-fuzz.github.io/book/cargo-fuzz/tutorial.html) by feeding them many odd or damaged files. Check that they report errors safely.
3. Check that the game uses the new code. Repeat the same player actions from the same save. Compare each turn with C++, then save, reload and keep playing.
4. On the same computer, run the same scene in both versions. Measure time per turn, time to draw each frame of the scene and the most memory used at once. Work on speed separately so it’s easier to spot changes in how the game plays.

Keep the original C++ game available. We’ll need it again when a later test turns up a difference.
