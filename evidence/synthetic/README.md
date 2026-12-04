# Synthetic evidence

The evidence files in this folder support the five-control walkthrough in
[../../CASE_STUDY.md](../../CASE_STUDY.md) and
[../../SAMPLE_ASSURANCE_PACK.md](../../SAMPLE_ASSURANCE_PACK.md).

They are curated synthetic illustrations of the source files used in the
private prototype run, not the canonical private files referenced by the
underlying manifest. The private digest results therefore cannot be rerun
against these copies.

- **All data here is fabricated.** "Synthco," its accounts, its devices,
  its hostnames, and every value in these files were invented for this
  demonstration.
- **This evidence exists only to demonstrate control-evidence review.**
  It is not derived from, adapted from, or descriptive of any real
  organisation, employer, customer, or student.
- **None of it relates to a real organisation.** Hostnames use the
  reserved `.example` domain (`synthco.example`, `synthco-idp.example`)
  or invented internal identifiers (`prod-db-01`, `SYN-LT-0001`); no real
  system identifiers, credentials, tokens, or keys appear anywhere.
- **No compliance-standard text has been copied in.** The controls this
  evidence supports are original, plain-language descriptions, not
  reproductions of any proprietary framework (ISO, NIST, PCI, Essential
  Eight, or similar).

## Files

| File | Supports | Scenario in the case study |
| --- | --- | --- |
| `mfa-policy-export.json` | `CTRL-001` MFA for administrative access | current record; source present |
| `disk-encryption-export.csv` | `CTRL-002` Full-disk encryption on laptops/workstations | stale record |
| `log-collector-sample.log` | `CTRL-004` Centralised security-event logging | declared-scope mismatch |

Two of the five controls in the case study deliberately have **no** file
here:

- **Quarterly privileged-access review** has no evidence file because
  none exists — that absence is the point of that example.
- **Annual security awareness training** has no evidence file because the
  only thing on record is an unsupported verbal claim, with no artefact
  behind it — that absence is also the point.

Both are covered in full in
[../../SAMPLE_ASSURANCE_PACK.md](../../SAMPLE_ASSURANCE_PACK.md).
