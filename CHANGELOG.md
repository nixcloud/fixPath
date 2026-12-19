# Changelog

## v0.1.3 (2026-12-19)

 - depends on `object` from crates.io instead of the nixcloud/object git
   fork: fixPath parses the 16 byte `.fixPath` header itself. With only
   crates.io dependencies it builds with `--frozen` vendoring tools, such as
   nova-pkgs' `rustPlatform.buildRustPackage`, which refuse git dependencies
 - removed the unused `once_cell` dependency

## v0.1.2 (2026-12-19)

 - PE files without delay imports (e.g. most DLLs) are supported: no more
   `no delay load import table found` error / `attempt to subtract with
   overflow` panic
 - DLL names are located through the section headers, so imports and delay
   imports may live in different sections (GNU ld: `.idata` and `.rdata`).
   Before, the file offset of a delay import name was computed relative to
   the import table's section, which was wrong (or panicked) for GNU ld output
 - `.fixPath` DLL names are read with an exact count (no stray
   `invalid utf-8 sequence` output)
 - a new name may use the full `fix_path_size` (it includes the terminating 0)
 - writing a shorter name zeroes the rest of the previous one
 - fixed swapped numbers in the import count mismatch messages

## v0.1.1 (2024-06-16)

 - set-import / get-imports as subcommands instead of -s / --set-import and -l / --list-imports
 - refactorings and better error checking

## v0.1.0 

 - initial release and POC