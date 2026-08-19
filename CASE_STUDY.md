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
   bound to the requirement, does its source path resolve, is its declared
   validity window current, does its declared scope text match the expected
   scope, and do the recorded metadata and source-file digests match the
   private manifest?
4. **What is left for a human to decide?**

The answer to (4) is never filled in by automation. It is always handed
to a reviewer as an open question.

## Five controls, five outcomes

These five controls were chosen to show five materially different,
illustrative evidence states. The full detail for each — including the
exact validation facts and candidate summary — is in
[SAMPLE_ASSURANCE_PACK.md](SAMPLE_ASSURANCE_PACK.md); the
one-page view is in
[SAMPLE_CONTROL_SUMMARY.md](SAMPLE_CONTROL_SUMMARY.md).

### A. Current record, no adverse deterministic fact: MFA for administrative access

Synthco says multi-factor authentication is required for administrative
access to production systems.

An identity-provider policy export and its evidence record were collected.
The record is inside its declared validity window and its declared scope
text matches what the requirement expects. Its binding, source path, and
recorded digests also check out. These mechanical checks find nothing
adverse; they do not establish that the export contains the complete
administrative-account population.

**What this demonstrates:** the ordinary machine-check path — a
source-backed record with no adverse deterministic fact. Even here, the
candidate assessment still raises open questions for a reviewer (does the
export actually cover break-glass accounts? is this the complete
population of administrative access?) — the registered material and checks
narrow what a human has to examine; they do not remove that need.

### B. Missing evidence: privileged-access review

Synthco says privileged accounts on production systems are reviewed each
quarter.

No evidence record is bound to this requirement — not a broken link or an
out-of-date file, but a structural absence in the governed set. There is no
governed record to examine.

**What this demonstrates:** a gap modelled as absence. The candidate
finding does not guess whether the review happened and simply was not
recorded, or did not happen at all — it reports that no evidence record is
bound and raises the question a human needs to chase down.

### C. Stale evidence: disk encryption

Synthco says full-disk encryption is enabled on company-issued laptops
and workstations.

An endpoint-management export does exist, and its record declares the scope
the requirement expects. But its declared validity window closed over a
year before the review date, so the defined currency check classifies it as
`STALE`; nothing more recent is bound to the requirement.

**What this demonstrates:** a source file and record that still exist but
have aged out of the defined currency period. This is different from
evidence being absent, and different from evidence being shown to be wrong.
Even a fresh status export would not by itself establish that encryption
was enabled before each device was provisioned; that remains a human review
question.

### D. Scope mismatch: centralised security logging

Synthco says security-relevant events from production servers,
workstations, and network devices are collected centrally.

A log-collector export does exist, its declared validity window is current,
and its binding and digests check out — but its record and contents cover
only the production database cluster. Workstations and network devices,
which the control explicitly names, are not covered by anything bound to
this requirement.

**What this demonstrates:** the present source file and current record
answer a narrower question than the one the control actually asks. This is
a distinct failure mode from missing or stale evidence: the presence of a
source file does not establish full scope, so its stated scope must be
compared with the control's stated scope. The nominated requirement in
this example addresses collection coverage, not the control's minimum
retention period; retention remains a separate human review question.

### E. Unsupported assertion: security awareness training

Synthco says all staff and contractors complete annual security
awareness training.

The only thing on record is a verbal, self-reported statement from the
control owner: "we do this." No training-system export, no attendance
record, no artefact of any kind sits behind the claim.

**What this demonstrates:** the difference between an assertion and
source-backed evidence. The record is well-formed and inside its declared
validity window — none of which is evidence that the training actually
happened. Checking specifically for a source artefact exposes the gap even
though the record exists and reads convincingly.

## What ties all five together

None of the five outcomes above is an assurance conclusion. Each is a
reported validation fact about the governed records or files, or a
candidate restatement, handed to a human reviewer with the open questions
it raises. The workflow never states that a control is effective, that
Synthco is compliant, or that a gap is acceptable — see
[ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md) for why that boundary is
enforced mechanically rather than left as a writing convention, and
[LIMITATIONS.md](LIMITATIONS.md) for what this demonstration deliberately
does not claim.
