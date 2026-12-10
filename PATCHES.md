# Viper's avif-parse fork: patch ledger

This repository is a fork of [avif-parse](https://github.com/kornelski/avif-parse)
kept by the Viper project. Its `viper/*` branches carry a small set of
patches on top of exact avif-parse release commits; `main` and every other
branch are not Viper's and follow their own history. Viper builds
`avif-parse` from one exact commit of a `viper/*` branch, through a Cargo
`[patch.crates-io]` entry.

This file is the canonical ledger of those patches. Viper's own record of
the fork (how the pin moves, the gate step that checks it, the cargo-deny
source and the licence obligations) is its ADR 0067, "AVIF decoding".

Base: 73f524130ff0664ab5ab3e0714acec25e6a07059
Branch: viper/avif-parse-2.1.0

## Rules

- **Branches.** One long-lived branch per avif-parse release,
  `viper/avif-parse-<version>`, created at the commit of the release's tag
  (`v2.1.0` is the commit the crates.io package names). A `viper/*` branch is
  never force-pushed, and never deleted while any Viper revision pins a
  commit on it.
- **Markers.** Every changed hunk carries `VIPER-PATCH(<id>)` in a comment,
  with `<id>` matching `[a-z0-9-]+` and naming a row of the ledger below.
  Every file that differs from the base, apart from this one, carries a
  marker. Viper's gate step `avif-parse-fork` fails when the marker ids in
  the pinned commit differ from the ledger ids, or when a changed file
  carries no marker.
- **Fixes reported upstream.** Each patch is a fix of Viper's own for a
  defect reported upstream, one commit whose message starts with its
  marker, and its ledger row names the report. A patch is dropped when a
  crates.io release has its fix (or upstream's own fix of the same defect):
  the next branch, `viper/avif-parse-<version>`, starts from that release's
  tag with only the patches still needed, and the fork goes with the last
  of them.
- **Licences.** avif-parse is MPL-2.0 (`LICENSE`). The patched file,
  `src/lib.rs`, keeps its notice and stays available under MPL-2.0 here;
  the licence file is unchanged.

## Ledger

| Id | Upstream | Files | Viper proof |
|---|---|---|---|
| check-parser-state-error | Viper's own; reported as https://github.com/kornelski/avif-parse/issues/5 | `src/lib.rs` | `viper-avif` `avif_parse_fork::a_box_ending_early_is_an_error_in_a_build_with_debug_assertions` |
| reserve-held-bytes | Viper's own; reported as https://github.com/kornelski/avif-parse/issues/6 | `src/lib.rs` | `viper-avif` `avif_parse_fork::a_box_declaring_more_than_the_file_holds_reserves_only_what_it_holds` |

## check-parser-state-error

`check_parser_state` asserted with `debug_assert_eq!` before returning its
error, so a build with debug assertions panicked on a truncated file or a
child box past its parent, where a release build returned `InvalidData`.
The input is bad data, not a broken invariant: every build now returns the
error.

## reserve-held-bytes

`read_into_try_vec` reserved a box's whole declared size before reading
it, and `read_ftyp`, `read_iinf` and `read_iloc` reserved a declared count
of entries up front, so a 17-byte file whose `ftyp` box said 4 GiB
reserved 4 GiB. A box's content is now read 64 KiB at a time, each chunk
reserved as it is read, and a declared count preallocates at most 64
entries, the rest growing (fallibly) as entries are read. What is reserved
follows the bytes the file holds.
