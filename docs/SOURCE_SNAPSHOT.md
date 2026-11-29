# Public snapshot provenance

- **Snapshot date:** 2026-11-29
- **Canonical project source:** private working materials maintained separately from this public edition
- **Destination:** this public repository, repository root

## Two levels of provenance

The complete AG-S working environment contains authoritative governance, architecture, decisions, and operational records that are intentionally kept private. This repository is a curated public-facing edition; it is not a replacement for, or a complete mirror of, those private working materials.

The `public_snapshot_source` field in `contracts/v0.1.0/VERSION.json` records the selected packaging source used during preparation. It identifies a curated snapshot, not the complete canonical AG-S working environment. The contract version metadata is retained as part of the adopted v0.1.0 record.

## Content integrity and selection

On 2026-11-29, Git blob SHAs were independently compared between the private canonical working copy and this publication branch for 18 contract assets: seven schemas, seven synthetic examples, the example artifact fixture, the validator, its pinned requirements, and the historical validation report. All 18 matched byte-for-byte. The standalone changelog and version metadata were adapted for this public repository's packaging and path context.

The five visual-atlas SVG files originated as project-owned source assets. During preparation of this public edition, their labels and sample identifiers were generalized to remove private project and operational references while retaining their conceptual architecture. Public-facing documentation was adapted for the standalone repository structure.

The public snapshot intentionally does not include private source code, private Git history, raw local test logs, machine-specific setup, credentials, host configuration transcripts, private project profiles, private chat-derived notes, or non-public project data.

The snapshot preserves the project's early-stage maturity and known limitations. It does not imply that all private working materials, adapters, or planned components are included.
