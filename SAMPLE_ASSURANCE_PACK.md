# Sample assurance pack — Synthco (synthetic), five controls

This is a public demonstration extract, restructured for readability from
the same underlying facts a full assurance pack would carry. It is not a
byte-identical export of any internal tool's output. See
[ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md) for how a real pack is produced
and checked, and [LIMITATIONS.md](LIMITATIONS.md) for what this is not.

The linked evidence files are public-safe adapted presentation copies, not
the canonical private files whose digests were checked. This public
repository does not contain the governed metadata, private manifest, or
executable validator needed to rerun those checks.

Evaluation basis (the date these facts were established as of): the fixed
synthetic snapshot date 2026-08-18. All "current" / "stale" / "expired"
facts below are relative to that date, not to today.

For every control below, **Human decision: `HUMAN_DECISION_REQUIRED`.**
Nothing in this demonstration resolves that field. It is resolved by an
authorised human, outside this material, or not at all.

---

## Control A — Multi-factor authentication for administrative access

Administrative access to production systems requires multi-factor
authentication in addition to a password or key. Applies to break-glass
accounts as well as day-to-day administrative accounts.

- **Expected evidence:** an identity-provider export showing MFA enforced
  for every administrative account, matching the control's stated scope
  (all production servers, network devices, and cloud consoles).
- **Evidence available:** one identity-provider policy export
  ([evidence/synthetic/mfa-policy-export.json](evidence/synthetic/mfa-policy-export.json)),
  showing MFA required and enrolled for the named administrative group.
- **Objective validation facts:** evidence present; reference valid;
  source artefact resolves; the record's declared validity window includes
  the evaluation basis; declared scope text matches the requirement
  exactly; private-manifest digests for the metadata and source artefact
  both match.
- **Gap / issue:** none identified by the deterministic checks.
- **Candidate assessment:** `CANDIDATE_NO_GAP_IDENTIFIED`. No adverse
  fact was derived. Open questions for a human reviewer remain — does the
  export actually cover break-glass accounts, which the control calls out
  separately, and is the named group the complete population of
  administrative access, or one group among several? No automated check
  interprets the export's contents to answer either.
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## Control B — Quarterly review of privileged account access

Access held by privileged accounts on production systems is reviewed
each quarter by the relevant system owner, and access no longer required
is revoked.

- **Expected evidence:** a current privileged-account list, a review
  date, a reviewer identity, and an approval or result, for the current
  quarter.
- **Evidence available:** none. No evidence item is bound to this
  requirement at all.
- **Objective validation facts:** `REQUIRED_EVIDENCE_MISSING` — a
  structural absence, not a broken or unresolved reference.
- **Gap / issue:** current review evidence is missing outright.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. There is no
  record to examine, and therefore nothing about this control's current
  operation that can be established either way. Open questions: was the
  review performed and simply not recorded, or not performed at all? If
  performed, which system owner ran it and what artefact would evidence
  it?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## Control C — Full-disk encryption on laptops and workstations

Company-issued laptops and workstations have full-disk encryption
enabled before they are provisioned to staff.

- **Expected evidence:** a current endpoint-management export showing
  full-disk encryption status across the laptop and workstation fleet.
- **Evidence available:** one endpoint-management export
  ([evidence/synthetic/disk-encryption-export.csv](evidence/synthetic/disk-encryption-export.csv)),
  whose record declares the expected scope, but whose validity window
  closed well before the evaluation basis.
- **Objective validation facts:** evidence present; reference valid;
  source artefact resolves; declared scope matches the requirement;
  metadata and artefact digests both match — but currency check returns
  `STALE`: its validity window closed before the evaluation basis.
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

## Control D — Centralised collection of security-relevant event logs

Security-relevant events from production systems are forwarded to a
central log collector and retained for a minimum period.

- **Expected evidence:** a log-collector export covering the control's
  full stated scope — all production servers, workstations, and network
  devices.
- **Requirement boundary:** the nominated requirement in this extract
  checks collection coverage. It does not establish the control's minimum
  retention period, which requires separate human review and evidence.
- **Evidence available:** one log-collector sample
  ([evidence/synthetic/log-collector-sample.log](evidence/synthetic/log-collector-sample.log)),
  whose record is current and whose private-manifest digests matched, but
  covering only the production database cluster.
- **Objective validation facts:** evidence present; reference valid;
  source artefact resolves; current; metadata and artefact digests both
  match — but scope check returns `SCOPE_MISMATCH`: the item's declared
  scope is narrower than the requirement's expected scope.
- **Gap / issue:** nothing bound to this requirement covers workstations
  or network devices, which the control explicitly names.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. The source artefact
  is present and its record is current; it answers a narrower question
  than the control asks. Open questions: does central log collection include
  workstations and network devices, with this sample merely narrower than
  the deployment, or is collection genuinely limited to the database
  cluster — and if so, what is the remediation timeline for the rest of the
  stated scope? What configuration or report establishes the minimum
  retention period stated by the control?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## Control E — Annual security awareness training for staff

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
- **Objective validation facts:** the record is well-formed, binds to its
  requirement correctly, and is inside its stated validity window — but
  its source check returns `UNSUPPORTED_ASSERTION`: no artefact reference
  exists at all.
- **Gap / issue:** none of the passing checks above is evidence that the
  training was completed. A well-formed, in-date record with no
  supporting artefact is still an unsupported claim.
- **Candidate assessment:** `CANDIDATE_GAP_IDENTIFIED`. Open questions:
  can the training platform produce a completion export covering the
  period, including contractors, and what proportion of staff and
  contractors would that export actually show?
- **Human decision:** `HUMAN_DECISION_REQUIRED`

---

## What this pack does not contain

There is no section anywhere in this pack, or in the private engine it is
derived from, that concludes a control is effective, that Synthco is
compliant, that a gap is acceptable, or that any exception should stand.
That is deliberate — see [ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md).
