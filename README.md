# Control Assurance Case Study

An organisation says a security control is implemented.

This demonstration shows how the supporting evidence can be checked before
a human reviewer relies on that assertion.

The workflow distinguishes between:

- evidence that exists;
- evidence that is current and correctly scoped;
- missing, stale, mismatched or unsupported evidence;
- candidate findings;
- the final human assurance decision.

## The flow

```text
CONTROL
   |
   v
EXPECTED EVIDENCE
   |
   v
ACTUAL EVIDENCE
   |
   v
DETERMINISTIC CHECKS
   |
   v
CANDIDATE ASSESSMENT
   |
   v
HUMAN DECISION
```

Automation can gather facts and prepare a candidate finding. It stops
before the assurance decision. A human reviewer decides whether a control
is actually effective, whether a gap is acceptable, or whether an
exception should stand.

## A worked example

**Control:** privileged accounts are reviewed periodically.

**Expected evidence:** a current privileged-account list, a review date, a
reviewer identity, and an approval or result.

**Evidence found:** none. No review record for the current period is
bound to this control at all.

**Candidate finding:** current operation of the control cannot yet be
established from the available evidence.

**Human decision:** required.

This is not merely a conceptual description — it is one of five fully
worked synthetic controls in [CASE_STUDY.md](CASE_STUDY.md), each showing a
different evidence state a reviewer actually runs into.

## What's in this repository

| File | What it shows |
| --- | --- |
| [CASE_STUDY.md](CASE_STUDY.md) | The walkthrough: one synthetic organisation, five controls, five different evidence states |
| [SAMPLE_ASSURANCE_PACK.md](SAMPLE_ASSURANCE_PACK.md) | What a reviewer is actually handed — evidence facts, candidate assessment, and open questions, per control |
| [SAMPLE_CONTROL_SUMMARY.md](SAMPLE_CONTROL_SUMMARY.md) | A one-page summary table across all five controls |
| [SAMPLE_VALIDATION_RESULTS.json](SAMPLE_VALIDATION_RESULTS.json) | The machine-readable facts underneath the pack |
| [ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md) | How the trust model works, in plain language |
| [LIMITATIONS.md](LIMITATIONS.md) | What this is not, stated plainly |
| [evidence/synthetic/](evidence/synthetic/) | The fabricated evidence files behind the example |

Everything above is readable directly on GitHub. No installation, no code,
and no command line is needed to understand the demonstration.

## The capability this demonstrates

> I help organisations prepare and review cybersecurity control evidence
> before audits, questionnaires and assurance reviews.

Evidence can be organised and checked for missing, stale, incorrectly
scoped or unsupported material before a human reviewer makes the
assurance decision. That is a distinct, useful step that sits before an
audit or a security questionnaire response — and it is the step most
often done informally, under time pressure, with no consistent record of
what was actually checked.

### Suited to work such as

- audit evidence preparation
- security questionnaire support
- control evidence review
- evidence currency checking (spotting evidence that has gone stale)
- control-to-evidence mapping
- gap identification
- third-party / vendor security review preparation
- general GRC documentation support

### What this is not

This is not automated compliance. Nothing here certifies a control,
accepts a risk, approves an exception, or replaces an auditor. See
[LIMITATIONS.md](LIMITATIONS.md) for the full statement.

## How this relates to the other public repository

[`governed-ai-delivery-exemplar`](https://github.com/burkepcb/governed-ai-delivery-exemplar)
demonstrates a general method — bounded work, explicit authority,
verification, evidence, and a human decision point — applied to software
delivery.

This repository applies the same underlying discipline to a specific,
practical GRC problem: control evidence review. The two repositories
demonstrate the same posture in two different domains. Neither depends on
the other.

## Provenance

This case study is a public-safe export, built from a private technical
MVP. All organisation names, evidence, and identifiers in this repository
are synthetic — see
[evidence/synthetic/README.md](evidence/synthetic/README.md) and
[LIMITATIONS.md](LIMITATIONS.md).
