[Home](https://github.com/boltz/bw1-decomp/wiki/Home) · [Code and data projections](https://github.com/boltz/bw1-decomp/wiki/Code-and-data-projections) · [Unit testing the legacy game](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game)

**TL;DR — Translate the finished C++ a subsystem at a time.** Keep the familiar algorithms and game rules. Redesign how objects own and borrow data. Forbid `unsafe` in every Rust crate we write, including tools and tests.

## Should we modernize C++ or use C# first?

| Route | Recommendation |
| --- | --- |
| C++ directly to safe Rust | Default for small algorithms, readers and self-contained systems. Establish [shared tests](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game) first. |
| Selective modern C++ cleanup, then Rust | Useful for tangled ownership or hidden dependencies. Make one change in a separate working copy, test it against the original, then translate it. Keep this step only if it simplifies the Rust design or enables a needed playable hybrid. |
| Full modern C++ rewrite first | Worth considering if maintaining a modern C++ edition is a goal in its own right. Otherwise it creates a second large port to maintain and verify. |
| C# first | Skip this step. [.NET garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals) can manage a connected object graph while leaving the Rust ownership decisions unresolved. |

Keep the original C++ project independently buildable. Make the port a separate Cargo workspace. Start with one library for game rules and a test runner. Split out file formats, simulation and platform services as their interfaces become clear.

## A small translation with a test

The first lines of [`GGame::StartTurn`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Game.cpp#L2054-L2061) update two [unsigned 32-bit counters](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/Data.h#L15-L23). Put that operation on the data it changes. The caller supplies the pause state.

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

[Explicit wrapping](https://doc.rust-lang.org/std/primitive.u32.html#method.wrapping_add) preserves unsigned overflow in both build modes. This example covers just the counters. The rest of `StartTurn` still needs its own coverage. The [shared fixture](https://github.com/boltz/bw1-decomp/wiki/Testing-the-legacy-game) shows how to carry this test across languages.

## Translate ownership before pointer syntax

| Legacy pattern | Useful C++ preparation | Safe Rust design |
| --- | --- | --- |
| Manual allocation and deletion | Establish the owner. Use values or a unique owner and automatic cleanup where appropriate. | Values, `Box<T>` for an individually owned allocation, `Vec<T>` for a sequence and `Drop` for resource cleanup |
| Pointer plus length | Make bounds explicit with a view such as `std::span` in a modern build. | `&[T]` or `&mut [T]`, checked indexing and iterators |
| Long-lived cross-references | Separate identity from location and storage. | Typed IDs that detect stale references, with `Option` for absence |
| Shared globals | Pass the smallest required state explicitly. | `&T` for reads and `&mut T` for changes |
| Inheritance and virtual calls | Identify which data and behaviors actually vary. | Structs and composition, enums for closed choices, traits or function tables for shared interfaces |
| Serialized classes and status fields | Document widths, ordering, sentinels and error cases. | Explicit field decoders, validated integers and `Result` for fallible operations |

### Towns, villagers and object lifetime

Let the world own the towns and villagers. A villager holds a `TownId`. A town stores an ordered list of `VillagerId` values. A [generational store](https://docs.rs/slotmap/latest/slotmap/) can reject a stale ID after a slot is reused. Keep game order separately from storage order. [Hash-map iteration](https://doc.rust-lang.org/std/collections/struct.HashMap.html#method.iter) has arbitrary order.

[GameThing deletion](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/GameThing.cpp#L82-L152) distinguishes an unavailable object from one that has been destroyed. Preserve when an object stops taking actions and when other objects stop finding it. If a villager changes a town, read the needed fields, release the short borrow and apply the change at the original point in the turn. Deferring all writes until the end of a turn can change the next villager’s decision.

The [villager state table](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/VillagerStates.h#L15-L30) already separates entry, exit, updates, animation, loading and saving. Keep the state IDs and callback order. Ordinary Rust functions can take the villager and the relevant world services explicitly.

### Keep saved games compatible

Decode each field in the original order and width. Preserve the meaning of [`bool32_t`](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/include/re_common.h#L8-L13) and flags. Validate values before constructing [Rust enums](https://doc.rust-lang.org/reference/type-layout.html#reprc-field-less-enums). Map [save-file indices](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/GameOSFile.cpp#L1434-L1540) to runtime IDs. [Register a new object before loading its children and resolve links afterwards](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/GameOSFile.cpp#L1394-L1432). Never write a native pointer, a Rust struct dump or an internal storage key into a legacy save.

## Enforce the safety policy

At the workspace root, put this in `Cargo.toml`.

```toml
[workspace.lints.rust]
unsafe_code = "forbid"
```

In **every member package**, inherit the policy.

```toml
[lints]
workspace = true
```

[Cargo documents this opt-in](https://doc.rust-lang.org/cargo/reference/workspaces.html#the-lints-table). Check in CI that every first-party package inherits the rule and that no build flags cap it. If a change seems to require unsafe Rust, revisit ownership, borrowing or the library interface first.

The policy covers our code. [The standard library](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html) and external graphics, audio and operating-system libraries can contain unsafe internals. Review dependencies and native components separately. Do not hide custom unsafe code in an adapter or dependency to pass the rule.

## Where tools help

- [C2Rust](https://github.com/immunant/c2rust) targets C99 and emits unsafe Rust. [bindgen](https://rust-lang.github.io/rust-bindgen/cpp.html) generates declarations for supported interfaces. Neither decides who owns a game object.
- Prefer separate C++ and Rust programs exchanging test data. [CXX](https://github.com/dtolnay/cxx) requires C++11 or later, and [VC6](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/README.md#L20-L28) predates [modern MSVC compatibility guarantees](https://learn.microsoft.com/en-us/cpp/porting/binary-compat-2015-2017?view=msvc-170). A [64-bit program cannot load 32-bit DLLs](https://learn.microsoft.com/en-us/windows/win32/winprog64/process-interoperability). Identify alternatives early for [script tasks and saved state](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/src/Black/ScriptDLL.cpp#L28-L77), [audio](https://github.com/openblack/bw1-decomp/blob/96deffbb0ee6120933d713ff6da16a00067ad802/docs/getting_started.md#L126-L130) and video.
- Consider a live bridge only for a concrete need and only if it meets the safety policy. Keep resource ownership and release [on the same side](https://learn.microsoft.com/en-us/cpp/c-runtime-library/potential-errors-passing-crt-objects-across-dll-boundaries?view=msvc-170). Keep the simulation usable without a window.
- The [fish shell migration](https://fishshell.com/blog/rustport/) documents the cost of temporary bindings. Jagged Alliance 2 Stracciatella separates its [Rust file system](https://github.com/ja2-stracciatella/ja2-stracciatella/blob/master/rust/stracciatella/src/vfs/mod.rs) from the [native interface](https://github.com/ja2-stracciatella/ja2-stracciatella/blob/master/rust/stracciatella_c_api/src/c/vfs.rs).

## Before retiring a C++ implementation from the port

Run `cargo test --workspace` and `cargo test --workspace --release`, run Clippy, and [fuzz readers](https://rust-fuzz.github.io/book/cargo-fuzz/tutorial.html) with malformed input. Check the real caller path, deterministic replays and save compatibility. Measure time per simulation turn, frame times and peak memory on the same scenario and machine. Keep performance tuning separate from behavior changes. Retain the original C++ reference for future comparisons.
