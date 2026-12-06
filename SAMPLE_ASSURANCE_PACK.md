# Sample assurance pack — Synthco (synthetic), five controls

This sample pack presents reported hash, reference, currency and scope
checks and candidate findings from a private prototype. The linked files
are adapted synthetic examples. Rerunning the checks requires the private
validator, governed metadata and manifest.

The scope check compares a record's declared scope text with the
requirement's expected scope text. The reviewer checks actual coverage
and decides whether the evidence is sufficient and whether each control
is effective. See [the method](ABOUT_THE_METHOD.md) and
[limitations](LIMITATIONS.md) for details.

The fixed evaluation date is 18 August 2026 (2026-08-18). Current,
stale and expired refer to that date.

For every control below, **Human decision: `HUMAN_DECISION_REQUIRED`.**
Nothing in this demonstration resolves that field. It is resolved by an
authorised human, outside this material, or not at all.

---

## CTRL-001 Multi-factor authentication for administrative access

Administrative access to production systems requires multi-factor
authentication in addition to a password or key. Applies to break-glass
accounts as well as day-to-day administrative accounts.

- **Expected evidence:** an identity-provider export showing MFA enforced
  for every administrative account, matching the control's stated scope
  (all production servers, network devices, and cloud consoles).
- **Evidence available:** one identity-provider policy export
  ([evidence/synthetic/mfa-policy-export.json](evidence/synthetic/mfa-policy-export.json)),
  whose policy requires MFA for the Production Administrators and Break Glass
  groups. The export includes one enrolled break-glass account.
- **Objective validation facts (private prototype run):** evidence present;
  reference valid; source artefact resolves; the declared expiry date is
  on or after the evaluation date; declared scope text matches the
  requirement's expected scope after whitespace normalisation. The metadata
  and source artefact digests both match the private manifest.
- **Gap / issue:** none identified by the deterministic checks.
- **Candidate assessment:** `CANDIDATE_NO_GAP_IDENTIFIED`. No adverse
  fact was derived. The reviewer needs to determine whether the export
  covers all relevant administrative accounts, including all break-glass
  accounts.
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## CTRL-002 Full-disk encryption on laptops and workstations

Company-issued laptops and workstations have full-disk encryption
enabled before they are provisioned to staff.

- **Expected evidence:** a current endpoint-management export showing
  full-disk encryption status across the laptop and workstation fleet.
- **Evidence available:** one endpoint-management export
  ([evidence/synthetic/disk-encryption-export.csv](evidence/synthetic/disk-encryption-export.csv)),
  whose record declares the expected scope and an expiry date well
  before the evaluation date.
- **Objective validation facts (private prototype run):** evidence present;
  reference valid; source artefact resolves; declared scope text matches
  the requirement's expected scope text; metadata and artefact digests both
  match. The currency check returns `STALE` because the declared expiry
  date falls before the evaluation date.
- **Gap / issue:** the encryption position on record is over a year old;
  nothing more recent is bound to this requirement.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. Every defined check
  on the item except currency returns a non-adverse result. Open questions:
  has a fleet encryption export been collected since the old one expired;
  has the device population changed enough that a re-collection would cover
  devices the old export never did; and does any evidence establish that
  encryption was enabled before provisioning rather than only at the time
  of collection?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## CTRL-003 Quarterly review of privileged account access

Access held by privileged accounts on production systems is reviewed
each quarter by the relevant system owner, and access no longer required
is revoked.

- **Expected evidence:** a current privileged-account list, a review
  date, a reviewer identity, and an approval or result, for the current
  quarter.
- **Evidence available:** none. No evidence item is bound to this
  requirement at all.
- **Objective validation facts (private prototype run):**
  `REQUIRED_EVIDENCE_MISSING` — a structural absence, not a broken or
  unresolved reference.
- **Gap / issue:** current review evidence is missing outright.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. There is no
  record to examine, and therefore nothing about this control's current
  operation that can be established either way. Open questions: was the
  review performed and simply not recorded, or not performed at all? If
  performed, which system owner ran it and what artefact would evidence
  it?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## CTRL-004 Centralised collection of security-relevant event logs

Security-relevant events from production systems are forwarded to a
central log collector and retained for a minimum period.

- **Expected evidence:** a log-collector export covering the control's
  full stated scope — all production servers, workstations, and network
  devices.
- **Requirement boundary:** the scope check compares declared collection
  scope. The reviewer needs separate evidence that logs are kept for the
  control's minimum retention period.
- **Evidence available:** one log-collector sample
  ([evidence/synthetic/log-collector-sample.log](evidence/synthetic/log-collector-sample.log)),
  with a current record that declares coverage of only the production
  database cluster. The private-manifest digests matched.
- **Objective validation facts (private prototype run):** evidence present;
  reference valid; source artefact resolves; current; metadata and
  artefact digests both match — but scope check returns `SCOPE_MISMATCH`:
  the item's declared scope text (the production database cluster) differs
  from the requirement's expected scope text.
- **Gap / issue:** the record's declared scope omits workstations and
  network devices, which the control explicitly names.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. What evidence shows
  which production servers, workstations and network devices actually send
  logs to the collector? What evidence shows how long those logs are kept?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## CTRL-006 Annual security awareness training for staff

All staff and contractors with access to company systems complete
security awareness training at least once every twelve months.

- **Expected evidence:** a training-system export or attendance record
  showing completion across staff and contractors for the period.
- **Evidence available:** a record exists, but it is a verbal,
  self-reported statement from the control owner — no training-system
  export or attendance record backs it. There is no source artefact for
  this one (see
  [evidence/synthetic/README.md](evidence/synthetic/README.md) for why
  that absence is itself part of the demonstration).
- **Objective validation facts (private prototype run):** the record is
  well formed, linked to its requirement and current based on the declared
  expiry date. `HASH_MATCH` covers the metadata record only, because
  there is no source file to hash. The source check returns
  `UNSUPPORTED_ASSERTION` because there is no source reference.
- **Gap / issue:** none of the passing checks above is evidence that the
  training was completed. A well-formed, in-date record with no
  supporting artefact is still an unsupported claim.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. Open questions:
  can the training platform produce a completion export covering the
  period, including contractors, and what proportion of staff and
  contractors would that export actually show?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## Reviewer decisions

An authorised reviewer decides whether a control is effective, whether
Synthco complies, and whether to accept any risks or exceptions. The
[method](ABOUT_THE_METHOD.md) describes that decision point.
