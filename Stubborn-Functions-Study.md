# Stubborn Functions Study

We reviewed **468 functions across 138 translation units** in BW1W120, the Windows 1.20 build, at revision `0384211f8daeacabf26089a99a0b151ab9553787`. This is a snapshot from December 2026. Some code has changed since.

The most useful finding was that a tiny diff can hide a wrong call, a missing branch or a bad argument. A much larger diff can come from the compiler giving two registers opposite jobs.

## How we selected the functions

We’d been calling this the “420 stubborn functions” study. Here’s the reproducible count. With objdiff comparing relocation values, 607 functions scored from 95% to just under 100%. Removing 139 Microsoft C runtime functions left 468.

The normal progress report listed 537 in that range before filtering out the runtime. It ignored relocation differences, so another 70 appeared to be at 100%. Five of those were runtime functions. That leaves **403 below 100% on the report, plus 65 it counted as complete**.

A relocation tells the linker which function or data an instruction refers to. Ignoring it can hide a call to a different function. Checking it can also flag two names for the same destination. We checked the destinations against the original executable and DLLs.

Only six of the 468 were the last unmatched function in their unit on this snapshot. Solving these individually helps, but most units still have other work.

## Findings across all 468 functions

Each function appears once in this breakdown of the historical build.

- **377** matched after linking or agreed under the conditions we checked. Evidence ranges from instruction and control-flow analysis to paired executions and exact bytes.
- **26** had a different operation, argument, call target, branch, constant or calling convention.
- **38** had a floating-point difference that reached a store, return, outgoing argument or branch. One required a quiet NaN.
- **24** referenced symbols with no matching definition in the tested build.
- **1** had a static storage placement conflict in `LHMemoryLeak`.
- **1** changed private scratch data in `DrawBox`. The original line-drawing routine immediately returned.
- **1** retained a different pointer in `DoLogin`. We found no reader that used the difference.

**The audit recorded findings for all 468 functions.** We found private reconstructions that reproduce the original bytes for all 25 linkage and placement cases. Those 25 are already counted above. The findings include unresolved source and numerical differences. The exact-byte results for the 25 cases apply to the tested bindings.

Claude and Codex compared the original instructions with compiled objects, checked branch destinations and stack use, resolved references and replayed selected paths. Both independently classified 124 functions in the inline and larger-diff groups. The other 344 were reviewed on the supplied evidence. We didn’t independently rerun every test twice.

## Source differences

Each comparison lists the original game behavior first and the historical reconstruction second.

- `LH3DPolygonIsland::LevelGroup::PlaceTowns` multiplies the sine term by **4.0 vs 2.0**. Changing that constant produced 100% in a focused compile.
- `MakeMyCreatureReactToMusic` scales mood by **10 vs 5**.
- `PhysOb::GetMaxCompression`, `PhysOb::CheckVFaces` and `LH3DCreature::AttemptAttack` call `GetNearestImpactPoint` vs `GetImpactPoint`. An instruction-order label hid a different collision query.
- `CreatureSubActionAgenda::Load` returns with `ret 8` vs `ret 4`. The original caller pushes two arguments. This changes how much stack space the callee removes.
- `LandscapeVortexOut::DoPostObjectCreateThings` runs the disciple logic inside the town check. With a flock but no town, only the reconstruction runs that logic. Restoring the nesting produced 100% in a focused compile.
- `GPacket::ProcessPacket` lets case 97 fall through to 96. The reconstruction exits after creating the spell. The multiplier also differs, **15 vs 7.5**.
- `DialogBoxOptions::Init` passes an empty wide string vs a single space to three buttons. Two game key handlers also select different help records.

These are examples from the 26 operation differences. Some affect only a transient value or a return value the callers ignore. Counting them all as gameplay bugs would overstate the evidence.

## Floating-point results and corrected findings

Old x86 floating-point instructions can round differently depending on the order of operations. We traced the values to see where the difference went.

Of 30 cases initially showing only an intermediate difference, **26 reached an output with finite inputs, one changed sky colour only with a quiet NaN, one changed private scratch data and two agreed after closer inspection**. Together with 11 earlier output findings, that makes 38 numerical output differences.

In one replay an intersection test returned 1 vs 0. In another, only the original called `DrawLit`. Sometimes we could prove that an argument differed but couldn’t show what the next function did with it.

The follow-up corrected two earlier readings.

- In the footpath case, the original clears a stack slot before the calculation. Our first counterexample needed a nonzero value there. Tangency and both sides of the arc agreed at all three precision settings.
- In `PlayLogoScreens`, a different intermediate fade speed was overwritten before use. With 17 ms frames, every drawn alpha value agreed over 208 frames of normal playback, 81 with one skip and 31 with two skips.

The follow-up used synthetic inputs, modeled some services and checked x87 precision settings of 24, 53 and 64 bits. We haven’t established the precision at every real call, whether the NaN occurs during play or how often players would encounter these differences.

## Linkage and storage

We tested private C++ reconstructions with the original compiler and linked the relevant code at the game’s addresses. **25/25 reproduced the original function bytes under the tested bindings.** Some tests supply original routines or assign addresses explicitly. A whole game build still needs the right definitions, ownership and placement.

- `GameWindowProc` needs the COMCTL32 import `_TrackMouseEvent`. The historical C++ declaration requested a different linker name. We checked the import slot and both calls.
- `LHScreen::Lock` and `LHFlip` call an original routine in the SELFMOD section. It writes its argument into four instruction operands. The tests used that routine directly.
- `LHMemoryLeak` needed the right static storage order. A precompiled header plus a one-byte static suggested by the Mac symbols reproduced all six offsets, 80 code bytes and 220 data bytes. All 512 startup and 512 callback comparisons passed. The historical Windows build settings and identity of that unused byte remain uncertain.
- `SpookyVoices` taught us why checking adjacent storage matters. An early proposed guard address overlapped a live countdown. A class static, an out-of-line constructor and an implicit destructor reproduced both cleanup bits. The singleton’s owner remains provisional, and the unit still has a four-byte split issue.

A matching call target establishes that particular binding. Original ownership and consumer linkage need separate evidence.

## The final exact match

`LH3DCreature::PlayASoundEffect` started at **97.86%**. Calling the existing `GetBank()` restored both flag checks and reached **98.81%**. The compiler still exchanged ESI and EDI. Its allocation trace ranked the foot matrix at 150 and the creature at 148.

Keeping one matrix buffer and separating the right foot from the selected foot changed that ranking. The compiler reused the same register without an extra copy. Both source changes were needed.

**987/987 bytes, 47/47 relocations and 180 paired glow/audio scenarios passed.** Stock objdiff shows 99.98615%. Naming the verified `UpdateHandGlows` target let the extractor recover the missing call relocation automatically. The same object then scored 100%. The other 231 named function scores stayed unchanged.

Other exact private results included keeping alpha as a float before scaling in `ModifyAtomCore` (801 bytes), assigning the draw address before pixel pitch in `Lock` (193), using `Width(), Height(), Depth()` in `RunInMSWindow` (229), and advancing via `prev->Next` in `LHSurface::Remove` (56).

The study recorded private fixes for LHScreen, LHSurface, LHWin, PSysModifiers and Creature3D. Unit matching status stayed unchanged. The private fixes still need release and consumer verification across the applicable versions.


[Browse the 468-function historical inventory](https://github.com/boltz/bw1-decomp/wiki/Stubborn-Functions-Inventory). Its categories describe the first observed differences. The audit findings above reflect the later whole-function review.
