+++
title = "Findings when making a Rust bridge for Blender"
description = "Notes from wiring Rust into a 30-year-old C/C++ codebase."
date = "2026-12-02"

[taxonomies]
tags = ["rust", "blender"]
+++

> I'll be updating this post as I collect my thoughts, so expect things to change.

I've been slowly doing contributions to Blender. My average response to C++ codebases so far is that I am baffled people are spending time chasing things like SEGFAULTS, crashes due to UAF, et cetera. In personal projects, it drives me crazy when I run into these things.

I do not hold any belief that Rust is the de-facto solution to memory issues, but with Blender's mature codebase and the way C++ is maturing, the thought of a Rust port did shoot through my mind a few times.

I was going through the asset code (anyone who's worked on a game engine knows this is the hot spot for memory issues) and saw `asset_system` deep-copying full catalog maps on every undo push and holding onto raw `AssetCatalog *` pointers across reloads. That was kind of the tilting point where I wanted to *at least* try this.

I'll be frank when I say that another motivator for this prototype was to try out [cxx](https://github.com/dtolnay/cxx) against a real codebase. I had seen it, I had seen Tweede Golf use it, and I wanted in.

I also just really miss writing Rust, so again, in NO way is this exclusive to Rust. The example below will explain more.

## The basic idea

// TODO explain harness and how it makes porting file-by-file nice.

## STL Import

I'll be upfront that my first prototype of the STL importer was slower than Blender's. My draft was reading the binary path's whole file into memory instead of streaming chunks, and the ASCII path didn't have a [`fast_float`](https://projects.blender.org/blender/blender/src/branch/main/extern/fast_float)-style prefix parser. Both these changes beat C++ (~290 ms vs ~299 ms, with 10 MiB less RSS). Is it technologically revolutionary? No! But it sure was fun to do :)

Speed isn't the goal here, but staying on parity matters if there is a slight change this becomes more serious. All I cared about here was memory safety

{{ note(header="You, probably", body="Oh, but you can achieve this in C++ too.") }}

True, and that's a valid thought! At the end of the day, this was just for funsies. But if you're open to the thought of another language, here's what you get for free:

- Rust's `#[global_allocator]` through Blender's `guardedalloc` means `--debug-memory` leak checks and peak-memory counters cover Rust alloc's automatically
- Things like UTF-8 pointer math in `blenlib`, raw catalog pointers in `asset_system`, and some more fun byte-specific parsers can all now be proven to be "safe"
- Slice bounds and ownership are enforced by the compiler at the FFI boundary instead of relying on code review to catch them. I see a lot of PR's that just exist for the sake of fixing these, and I feel like time can be spent on better things.

### For example: Cineon

I hadn't heard of this decoder before, but the spec was clean enough to try and port part fo it. `bf_imbuf_cineon` ended up being the cleanest win. It ran 3x faster, and used 11x less peak memory when encoding 2K images.

// TODO explain WHY

## The second ego stroke

I managed to give the `asset_system` delta undo history a 25x memory reduction. This isn't even limited to Rust, it's just something that seemed obvious once I looked at it.

C++ `asset_system` stored full snapshots, deep-copying the active and deleted catalog maps on every `undo_push()`. That felt like a waste, so the Rust version keeps one baseline plus per-step UUID-keyed diffs of what actually changed.

There was a real edge case to handle too: `undo()` can call `create_missing_catalogs()` and diverge from the baseline, so `redo()` has to capture the live state and compose `invert(live_delta) + step` instead of blindly replaying a diff.

I let Gemini generate a 2,000-catalog benchmark (60 parent renames, 10 affected catalogs per edit) to compare, so take this with a grain of salt. I've tested it myself and it seems quite good.

| Metric | C++ snapshots | Rust delta history | Result |
| :--- | ---: | ---: | :--- |
| Retained memory | 15,360.5 KiB | 613.7 KiB | 25.0x less |
| Peak memory delta | 15,488.5 KiB | 614.6 KiB | 25.2x lower |
| Stored catalog records | ~122,460 | 600 | exact 60 × 10 |
| Edit (`undo_push` + rename) | 2,261 µs/op | 2,073 µs/op | ~1.09x (noisy) |
| Undo | 1,895 µs/op | 1,455 µs/op | ~1.30x |
| Redo | 2,243 µs/op | 1,329 µs/op | ~1.69x |

## cxx limitations (WIP)

- You can't put `[u8; 16]` directly in a `Vec` across the bridge, so UUIDs need a NewType. I personally love this, but this might not cover everyone's usecase.
- Keeping `rust/cxx.h` from leaking into public Blender headers meant hiding the bridge behind a pimpl. This feels a bit flakey IMO
- Windows multi-config CMake builds ran into `/MD` vs `/MDd` CRT mismatches between the C++ side and the Rust staticlib. I work on Linux, so haven't tested this yet.


## Source

I'll push the branch soonTM
