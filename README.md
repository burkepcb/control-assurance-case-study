# Control Assurance Case Study

Before an audit, security questionnaire or assurance review, someone has
to check what evidence supports each control, what is missing or out of
date, and what still needs a decision.

I designed and checked an AI-assisted workflow that maps evidence to
requirements and produces a candidate pack for review. The
[sample assurance pack](SAMPLE_ASSURANCE_PACK.md) shows how the workflow
handles five synthetic controls. The examples cover a current record
with no gap found by the defined checks, a missing record, a stale
record, a declared scope mismatch and a claim with no supporting source.

This is a static case study. The pack and JSON present reported results
from a private prototype, alongside adapted synthetic source files. The
validator, evidence metadata and manifest stay private, so the checks
cannot be rerun from this repository.

## Start with CTRL-003

The control calls for a quarterly review of privileged access. The
expected evidence includes a current list of privileged accounts, the
review date, the reviewer's identity and a record of the outcome.

The prototype reported `REQUIRED_EVIDENCE_MISSING`. The sample pack
shows that no evidence record for the current quarter was linked to the
requirement. The reviewer can follow up to establish whether the review
was performed and where its result was recorded. The candidate state is
`CANDIDATE_GAP_IDENTIFIED`.

Find CTRL-003 in the [sample assurance pack](SAMPLE_ASSURANCE_PACK.md#ctrl-003-quarterly-review-of-privileged-account-access)
and the [case study](CASE_STUDY.md#ctrl-003-missing-evidence-for-privileged-access-review).
The [control summary](SAMPLE_CONTROL_SUMMARY.md) covers all five controls
and the [sample JSON](SAMPLE_VALIDATION_RESULTS.json) records their
reported findings.

## What the reviewer decides

The pack shows the expected evidence, the available records and sources,
the check results, and the open questions. The checks compare the
record's declared scope text with the requirement and its declared
expiry date with the fixed evaluation date of 18 August 2026.

The reviewer decides whether the material covers the actual scope,
whether it is sufficient and whether the control is effective. Each
sample ends at `HUMAN_DECISION_REQUIRED`. The
[method](ABOUT_THE_METHOD.md) explains how the checks work and the
[limitations](LIMITATIONS.md) describe the scope of the example.

## A small paid pilot

I can help design and test a workflow for one recurring control evidence
review task. We would agree on a small set of authorised material and
acceptance criteria with your reviewer. I would return a repeatable
workflow, a candidate evidence pack and a short record of what your
reviewer accepts, corrects or leaves open.

Where there's a comparable baseline, we would compare total hands-on
time, including review and corrections. We'd record elapsed time and
tool costs where available, keeping setup separate from repeat runs.
The results would help you decide whether to continue, change the
workflow or stop.

## Related work

The [Governed AI Delivery Exemplar](https://github.com/burkepcb/governed-ai-delivery-exemplar)
is a small runnable workflow for software delivery. It shows how defined
checks and a human decision point can support that work.

[Copyright](COPYRIGHT.md)
