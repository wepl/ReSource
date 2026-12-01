# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ReSource is an interactive disassembler for AmigaOS (68k). This repo contains a fork of ReSource 6.06 whose entire source is a single 68000 assembly file, `ReSource.asm` (~55k lines), that was itself produced by disassembling the original binary *with ReSource*. Only the main executable is built here; the rest of the ReSource package (docs, libraries, etc.) is not in the repo. User-visible changes per release are recorded in `Changes`; the known-bugs/ToDo list lives at the end of `ReadMe.Devel`.

## Build

GNU make; the output is an AmigaOS hunk executable `ReSource` (gitignored, as is `.date`).

- `make` — build with vasm (`vasmm68k_mot`, Linux/macOS default), no symbols, full optimization
- `make DEBUG=1` — build with symbol hunks and `-DDEBUG=1`
- `make AS=basm` — build with BASM (Barfly) via the `vamos` Amiga emulator; preferred for debugging because it emits symbols for local labels
- `make ReSource.list` — also produce an assembler listing
- `make unused` — list unused labels (greps the listing for `UNUSED`; only meaningful with BASM output)
- `make clean`

On a real Amiga, set the env var `AMIGA=1`; defaults then switch to BASM + DEBUG=1 and `wdate` is used.

There are no tests. vasm runs with `-wfail`, so any warning fails the build. The build writes the current date to `.date`, which is `INCBIN`'d into the `$VER:` string. The version number is in the `VERSION` macro at the top of `ReSource.asm`.

## Source structure and conventions

- `ReSource.asm` is Latin-1 encoded, not UTF-8, and uses tabs. Edit it byte-exactly (e.g. Python with `encoding='latin-1', newline=''`) so the encoding is preserved.

- Top of `ReSource.asm`: hand-added definitions (version macro, `BOPT` stub, window-size tunables, OS constants/LVOs missing from the generated part). The line `* here starts the normal ReSource output` marks where ReSource-generated content begins (generated `equ` list, then `SECTION`s).
- Auto-generated label names encode the original binary offset and type: `lbC######` (code), `lbW`/`lbL`/`lbB` (data), `*.MSG` (strings), `ReSourcers######` (sections). Meaningful names have been applied to many of them over time.
- Global data is accessed base-relative through a data segment register: `(label-ds,a6)` (sometimes `a5`). `ds` is the start of the work data area. Keep this addressing style when adding data.
- Assembler differences are guarded with `IFD BARFLY` (defined by BASM), e.g. switching CPU mode around `btst dn,#imm` because of a BASM bug. Code must assemble with both vasm and BASM.

## Making changes: .asm vs .rs (from ReadMe.Devel)

- New code/data can be added directly in `ReSource.asm` on `master`.
- Renaming existing labels or changing how the original code is interpreted (code/data types, symbols, etc.) should be done in a `ReSource.rs` project file inside ReSource itself. Then regenerate the `.asm` on the `resourced` branch, which holds pure ReSource output, and cherry-pick that commit onto `master`. ReadMe.Devel lists the exact ReSource Options1/Options2 settings required for regeneration. Commit the `.asm` and `.rs` separately.
- This workflow needs ReSource running on an Amiga or emulator, so in practice Claude Code will edit `ReSource.asm` directly. Don't reformat or mass-rename generated code: that would make the next `resourced` cherry-pick conflict.
