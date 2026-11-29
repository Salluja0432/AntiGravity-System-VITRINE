# Public snapshot provenance

- **Snapshot date:** 2026-11-29
- **Canonical project repository:** `Salluja0432/AntiGravity-System` (private; `main` is the canonical working repository)
- **Intermediate public packaging source:** [Salluja0432/Salluja0432](https://github.com/Salluja0432/Salluja0432), branch `public/ag-s-preview`, directory `projects/ag-s/`
- **Destination:** [Salluja0432/AntiGravity-System-VITRINE](https://github.com/Salluja0432/AntiGravity-System-VITRINE), repository root

## Two levels of provenance

The canonical AG-S project repository is `Salluja0432/AntiGravity-System`. It contains the project's authoritative governance, architecture, decisions, and operational records. This VITRINE repository is a curated public-facing edition; it is not a replacement for, or a complete mirror of, that private working repository.

The `public_snapshot_source` field in `contracts/v0.1.0/VERSION.json` records the earlier public packaging source used during preparation. It identifies an intermediate curated snapshot, not the canonical AG-S project repository. The contract version metadata is retained as part of the adopted v0.1.0 record.

## Content integrity and selection

On 2026-11-29, Git blob SHAs were independently compared between `Salluja0432/AntiGravity-System` `main` and this publication branch for 18 contract assets: seven schemas, seven synthetic examples, the example artifact fixture, the validator, its pinned requirements, and the historical validation report. All 18 matched byte-for-byte. The standalone changelog and version metadata were adapted for this public repository's packaging and path context.

The five visual-atlas SVG files were copied from the project owner's Dropbox folder in their original form, without intentional edits. Public-facing documentation was adapted for the standalone repository structure.

The public snapshot intentionally does not include private source code, private Git history, raw local test logs, machine-specific setup, credentials, host configuration transcripts, private project profiles, private chat-derived notes, or non-public project data.

The snapshot preserves the project's early-stage maturity and known limitations. It does not imply that all private working materials, adapters, or planned components are included.
