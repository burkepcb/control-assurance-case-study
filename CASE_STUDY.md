# Case study: five controls, five evidence states

## The organisation

"Synthco" is a wholly fictional company invented for this demonstration.
It has no relationship to any real organisation of a similar name. Every
control, evidence record, name, and identifier in this case study is
fabricated — see [evidence/synthetic/README.md](evidence/synthetic/README.md).

Synthco has stated a set of security controls it says are in place. The
question this case study answers is not "does Synthco comply" — it is
narrower and more useful than that:

> For each control Synthco says is implemented, what evidence actually
> supports that, and is it enough for a human reviewer to rely on?

## The method, in one pass

For each control, the same four questions are asked:

1. **What evidence would we expect to see?** (a defined requirement, not
   a vague sense of what "should" exist)
2. **What evidence actually exists?**
3. **What do the deterministic checks establish about it?** — is it
   present, current, in scope, and does its metadata match the
   underlying artefact?
4. **What is left for a human to decide?**

The answer to (4) is never filled in by automation. It is always handed
to a reviewer as an open question.

## Five controls, five outcomes

These five controls were chosen because they show five materially
different evidence states a reviewer runs into in practice. The full
detail for each — including the exact validation facts and candidate
summary — is in [SAMPLE_ASSURANCE_PACK.md](SAMPLE_ASSURANCE_PACK.md); the
one-page view is in
[SAMPLE_CONTROL_SUMMARY.md](SAMPLE_CONTROL_SUMMARY.md).

### A. Well-supported: MFA for administrative access

Synthco says multi-factor authentication is required for administrative
access to production systems.

An identity-provider policy export was collected covering exactly the
population the control names, inside its validity window, and its
recorded scope matches what the control requires. The deterministic
checks find nothing adverse: the evidence is present, current, correctly
scoped, and traceable back to its source artefact.

**What this demonstrates:** the ordinary path — a control with clean,
source-backed evidence behind it. Even here, the candidate assessment
still raises open questions for a reviewer (does the export actually
cover break-glass accounts? is this the complete population of
administrative access?) — supporting evidence narrows what a human has to
check, it does not remove the need to check it.

### B. Missing evidence: privileged-access review

Synthco says privileged accounts on production systems are reviewed each
quarter.

No evidence at all is bound to this requirement — not a broken link, not
an out-of-date file, an outright absence. There is nothing to examine.

**What this demonstrates:** a gap modelled honestly as absence, rather
than papered over. The candidate finding does not guess whether the
review happened and simply wasn't recorded, or didn't happen at all — it
states what is actually known (nothing) and raises the question a human
needs to chase down.

### C. Stale evidence: disk encryption

Synthco says full-disk encryption is enabled on company-issued laptops
and workstations.

An endpoint-management export does exist, and its scope matches the
control. But its validity window closed over a year before the review
date — the position it reports is too old to rely on, and nothing more
recent has been collected.

**What this demonstrates:** evidence that exists and once supported the
control, but has aged out of the currency period the control requires.
This is different from evidence being absent, and different from
evidence being wrong — it is evidence that has gone stale, which is one
of the most common gaps in a real evidence set.

### D. Scope mismatch: centralised security logging

Synthco says security-relevant events from production servers,
workstations, and network devices are collected centrally.

A log-collector export does exist, is current, and its metadata checks
out — but it only covers the production database cluster. Workstations
and network devices, which the control explicitly names, are not covered
by anything bound to this requirement.

**What this demonstrates:** evidence that is real and current, but
answers a narrower question than the one the control actually asks. This
is a distinct failure mode from missing or stale evidence, and it is easy
to miss on a quick read — the evidence looks complete until its stated
scope is checked against the control's stated scope.

### E. Unsupported assertion: security awareness training

Synthco says all staff and contractors complete annual security
awareness training.

The only thing on record is a verbal, self-reported statement from the
control owner: "we do this." No training-system export, no attendance
record, no artefact of any kind sits behind the claim.

**What this demonstrates:** the difference between an assertion and
evidence. The record is well-formed and inside its validity window — none
of which is evidence that the training actually happened. This is the
case most often missed by an informal review, because the record
*exists* and reads convincingly; only checking specifically for a
supporting artefact catches it.

## What ties all five together

None of the five outcomes above is a conclusion. Each is a fact, or a
small set of facts, handed to a human reviewer along with the open
questions those facts raise. The workflow never states that a control is
effective, that Synthco is compliant, or that a gap is acceptable — see
[ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md) for why that boundary is
enforced mechanically rather than left as a writing convention, and
[LIMITATIONS.md](LIMITATIONS.md) for what this demonstration deliberately
does not claim.
