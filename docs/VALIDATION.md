# Validation evidence

The adopted v0.1.0 release contains a reproducible Python validator and a recorded validation report at [validation-report.json](../contracts/v0.1.0/validation-report.json).

## Recorded results

| Check | Recorded result |
|---|---:|
| JSON Schema Draft 2020-12 schema meta-checks | 7/7 passed |
| Synthetic example records | 7/7 passed |
| Structural negative cases | 11/11 rejected |
| Semantic negative cases | 7/7 rejected |
| Total negative cases | 18/18 rejected |
| Source-file blob integrity at validation time | 15/15 matched |

The formal run was recorded on 2026-11-22 using Python `jsonschema 4.26.0`. The report is historical: that run predates this standalone repository export. It must not be represented as a fresh validation of the current checkout.

## Reproduce from this repository

```bash
python -m pip install -r contracts/v0.1.0/requirements.txt
python contracts/v0.1.0/validate_contracts.py
```

## Limitations

- These are recorded contract-validation results, not proof of production deployment or ecosystem adoption.
- The validator does not resolve every evidence reference against a live canonical registry.
- It cannot determine whether a cited artifact genuinely proves a claim; human review is still required.
- External artifact URIs are not downloaded or hashed by the offline validator.
- A passing schema check does not establish that an AI host enforces its documented permissions.
- The previous integrity check is evidence from the recorded 2026-11-22 run, not a current verification of the standalone export.

Rerun the validator from this repository before relying on the results as fresh verification.
