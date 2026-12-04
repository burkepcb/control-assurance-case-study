# Case study: five controls, five evidence states

## The organisation

"Synthco" is a wholly fictional company invented for this demonstration.
It has no relationship to any real organisation of a similar name. Every
control, evidence record, name, and identifier in this case study is
fabricated — see [evidence/synthetic/README.md](evidence/synthetic/README.md).

Synthco has stated a set of security controls it says are in place. The
question this case study answers is not "does Synthco comply" — it is
narrower:

> For each control Synthco says is implemented, what evidence record is
> available, what defined properties can be checked mechanically, and what
> remains for a human reviewer to determine?

## The method, in one pass

For each control, the same four questions are asked:

1. **What evidence would we expect to see?** (a defined requirement, not
   a vague sense of what "should" exist)
2. **What evidence actually exists?**
3. **What do the deterministic checks establish about it?** — is a record
   bound to the requirement, does its source path resolve, has its declared
   expiry date passed, does its declared scope text match the expected
   scope text, and do the recorded metadata and source-file digests match
   the private manifest?
4. **What is left for a human to decide?**

In these five examples, the checks leave the fourth question open.
The reviewer decides whether the evidence is sufficient and whether the
control is effective.

The results below come from the private prototype, which evaluated the
evidence as of 18 August 2026. The public files are adapted synthetic
examples. Rerunning the checks requires the private validator, evidence
metadata and manifest.

## Five controls, five outcomes

These five controls were chosen to show five materially different,
illustrative evidence states. The full detail for each — including the
reported check results and candidate summary — is in
[SAMPLE_ASSURANCE_PACK.md](SAMPLE_ASSURANCE_PACK.md); the
one-page view is in
[SAMPLE_CONTROL_SUMMARY.md](SAMPLE_CONTROL_SUMMARY.md).

### CTRL-001: Current MFA record

Synthco says multi-factor authentication is required for administrative
access to production systems.

An identity-provider policy export and its evidence record were collected.
The record's declared expiry date is on or after the evaluation date,
and its declared scope text matches what the requirement expects. The
binding, source path and recorded digests also checked out. The export
names the Break Glass group and includes one enrolled break-glass account.

**What this demonstrates:** a source-backed record with no adverse fact
from the defined checks. The reviewer still needs to ask whether the export
covers all relevant administrative accounts, including all break-glass
accounts.

### CTRL-002: Stale disk encryption evidence

Synthco says full-disk encryption is enabled on company-issued laptops
and workstations.

An endpoint-management export does exist, and its record declares the scope
the requirement expects. Its declared expiry date was over a year before
the evaluation date, so the currency check classifies it as
`STALE`; nothing more recent is bound to the requirement.

**What this demonstrates:** a source file and record that still exist but
have aged out of the defined currency period. This is different from
evidence being absent, and different from evidence being shown to be wrong.
Even a fresh status export would not by itself establish that encryption
was enabled before each device was provisioned; that remains a human review
question.

### CTRL-003: Missing evidence for privileged-access review

Synthco says privileged accounts on production systems are reviewed each
quarter.

No evidence record is bound to this requirement — not a broken link or an
out-of-date file, but a structural absence in the governed set. There is no
governed record to examine.

**What this demonstrates:** a gap modelled as absence. The candidate
finding does not guess whether the review happened and simply was not
recorded, or did not happen at all — it reports that no evidence record is
bound and raises the question a human needs to chase down.

### CTRL-004: Centralised logging scope mismatch

Synthco says security-relevant events from production servers,
workstations, and network devices are collected centrally.

The log-collector export has a current record, and the binding and digests
matched. The record declares coverage of only the production database
cluster. The scope check reports `SCOPE_MISMATCH` because that declaration
differs from the requirement's expected scope.

**What this demonstrates:** a current record can declare a narrower scope
than the control requires. The reviewer still needs evidence of actual
collection coverage across the required systems and separate evidence
that logs are kept for the control's minimum retention period.

### CTRL-006: Unsupported security awareness training claim

Synthco says all staff and contractors complete annual security
awareness training.

The only thing on record is a verbal, self-reported statement from the
control owner: "we do this." No training-system export, no attendance
record, no artefact of any kind sits behind the claim.

**What this demonstrates:** the difference between an assertion and
source-backed evidence. The record was well formed and its declared
expiry date had yet to pass. `HASH_MATCH` covers the metadata record
only, because there is no source file to hash. The source check makes
clear that the reviewer still needs evidence of completion.

## What ties all five together

Each example gives the reviewer reported check results, a candidate
assessment and questions to follow up. The reviewer decides whether the
evidence is sufficient and the control works. See
[the method](ABOUT_THE_METHOD.md) and [limitations](LIMITATIONS.md)
for the scope of the checks.
