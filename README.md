# Control Assurance Case Study

This is a static, public-safe case-study export using only synthetic data.
The executable validator, evidence metadata records, and manifest remain in
the underlying private MVP.

An organisation says a security control is implemented. This demonstration
shows how supplied supporting material can be organised and how defined
record and file properties can be checked before a human reviewer decides
whether that assertion is supported.

The workflow distinguishes between:

- evidence records that are bound to a requirement and source files that
  exist;
- declared validity and declared-scope comparisons;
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

**Evidence record found in the governed set:** none. No review record for
the current period is bound to this control at all.

**Candidate finding:** current operation of the control cannot yet be
established from the available evidence.

**Human decision:** required.

This is not merely a conceptual description — it is one of five fully
worked synthetic controls in [CASE_STUDY.md](CASE_STUDY.md), each showing a
different illustrative evidence state.

## What's in this repository

| File | What it shows |
| --- | --- |
| [CASE_STUDY.md](CASE_STUDY.md) | The walkthrough: one synthetic organisation, five controls, five different evidence states |
| [SAMPLE_ASSURANCE_PACK.md](SAMPLE_ASSURANCE_PACK.md) | What a reviewer is actually handed — evidence facts, candidate assessment, and open questions, per control |
| [SAMPLE_CONTROL_SUMMARY.md](SAMPLE_CONTROL_SUMMARY.md) | A one-page summary table across all five controls |
| [SAMPLE_VALIDATION_RESULTS.json](SAMPLE_VALIDATION_RESULTS.json) | A curated machine-readable extract of the underlying validation facts |
| [ABOUT_THE_METHOD.md](ABOUT_THE_METHOD.md) | How the trust model works, in plain language |
| [LIMITATIONS.md](LIMITATIONS.md) | What this is not, stated plainly |
| [evidence/synthetic/](evidence/synthetic/) | Public-safe adapted copies of the fabricated source files used in the example |

Everything above is readable directly on GitHub. No installation, no code,
and no command line is needed to understand the demonstration.

## The capability this demonstrates

> This demonstrates a capability to support organisations with preparing
> and reviewing cybersecurity control evidence before audits,
> questionnaires and assurance reviews.

Supplied evidence can be organised and checked for structural absence,
declared currency, declared-scope mismatches, broken bindings, and records
with no source artefact before a human reviewer makes the assurance
decision. The resulting candidate pack records what was checked and what
still requires human judgement.

### Suited to work such as

- audit evidence preparation
- security questionnaire support
- control evidence review
- evidence currency checking (spotting evidence that has gone stale)
- control-to-evidence mapping
- candidate evidence-gap identification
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

This case study is a static public-safe export built from a private
technical MVP. The public evidence files and validation JSON are curated or
adapted presentation copies, not the canonical digest-bound inputs or
byte-identical engine output. This repository therefore does not contain
the validator, governed metadata, or manifest needed to rerun the checks.
All organisation names, evidence, and identifiers in this repository are
synthetic — see
[evidence/synthetic/README.md](evidence/synthetic/README.md) and
[LIMITATIONS.md](LIMITATIONS.md).
