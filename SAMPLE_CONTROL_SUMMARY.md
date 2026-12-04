# Sample control summary — Synthco (synthetic)

A one-page view across the five controls worked through in
[CASE_STUDY.md](CASE_STUDY.md) and detailed in
[SAMPLE_ASSURANCE_PACK.md](SAMPLE_ASSURANCE_PACK.md).

| ID | Control | Evidence state | Key issue | Human review |
| --- | --- | --- | --- | --- |
| `CTRL-001` | MFA for administrative access | Current record; source present | No adverse deterministic fact; actual population coverage remains open | Required |
| `CTRL-002` | Full-disk encryption on laptops/workstations | Stale | Evidence outside the currency period | Required |
| `CTRL-003` | Quarterly privileged-access review | Missing | No current review record is bound | Required |
| `CTRL-004` | Centralised security-event logging | Scope mismatch | Record declares only part of the required environment | Required |
| `CTRL-006` | Annual security awareness training | Unsupported assertion | Claim has no supporting source artefact | Required |

Evidence states were produced by the private prototype as of the fixed
evaluation date 18 August 2026; see
[SAMPLE_VALIDATION_RESULTS.json](SAMPLE_VALIDATION_RESULTS.json).

Note deliberately absent from this table: `PASS`, `COMPLIANT`,
`EFFECTIVE`, or any similar conclusion. "Evidence state" describes what
was found, not whether the control works — that determination is the
human reviewer's, not this table's. See
[ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md) and
[LIMITATIONS.md](LIMITATIONS.md).
