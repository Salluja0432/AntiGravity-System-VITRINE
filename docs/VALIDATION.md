# Validation evidence

The adopted v0.1.0 release contains a reproducible Python validator at `contracts/v0.1.0/validate_contracts.py` and a historical validation record at [validation-report.json](../contracts/v0.1.0/validation-report.json).

## Fresh validation from the public snapshot

A GitHub Actions run executed the validator directly from this public repository branch on **2026-11-29**.

- **Result:** successful
- **Commit:** `80f7466f02367d1b1b6301808a8853d564a6af21`
- **Environment:** GitHub-hosted Ubuntu runner, Python 3.12.16
- **Dependency:** pinned `jsonschema[format]==4.26.0`
- **Schema meta-validation:** 7/7 passed
- **Synthetic examples:** 7/7 passed both schema and semantic checks
- **Structural negative cases:** 11/11 rejected
- **Semantic negative cases:** 7/7 rejected
- **All negative cases:** 18/18 rejected

See the [successful GitHub Actions run](https://github.com/Salluja0432/AntiGravity-System-VITRINE/actions/runs/46268111997). The run also uploaded a machine-readable JSON output artifact, retained by GitHub for 30 days: [download validation output](https://github.com/Salluja0432/AntiGravity-System-VITRINE/actions/runs/46268111997/artifacts/15312624300).

The workflow runs for pushes and pull requests that change the contract package, this validation document, or the workflow itself. It can also be started manually from GitHub Actions.

## Historical validation record

The original formal validation was recorded on 2026-11-22 using Python `jsonschema 4.26.0`.

| Check | Historical result |
|---|---:|
| JSON Schema Draft 2020-12 schema meta-checks | 7/7 passed |
| Synthetic example records | 7/7 passed |
| Structural negative cases | 11/11 rejected |
| Semantic negative cases | 7/7 rejected |
| Total negative cases | 18/18 rejected |
| Source-file blob integrity at validation time | 15/15 matched |

The historical report records validation of the canonical release package before this standalone export. The 2026-11-29 GitHub Actions run above is the separate, fresh execution from the public snapshot.

## Reproduce locally

From the repository root:

```bash
python -m pip install -r contracts/v0.1.0/requirements.txt
python contracts/v0.1.0/validate_contracts.py
```

## What this validation does not prove

- These are contract-validation results, not proof of production deployment or ecosystem adoption.
- The validator does not resolve every evidence reference against a live canonical registry or verify complete cross-record referential integrity.
- It cannot determine whether a cited artifact genuinely proves a claim; human review is still required.
- External artifact URIs are not downloaded or hashed by the offline validator.
- A passing schema check does not establish that an AI host enforces its documented permissions.
- The Actions run validates the schemas, examples, selected semantic rules, and negative cases only; it does not test the integrated multi-client workflow, a hosted service, or production behavior.
