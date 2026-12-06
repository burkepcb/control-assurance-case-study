# About the method

This page explains, in plain language, how the trust model behind this
demonstration separates reproducible record and file checks from
human-authored premises and assurance judgement. The checks do not remove
the need to inspect underlying evidence when its meaning, provenance,
completeness, actual scope, or sufficiency matters.

## Evidence is not the same as an assertion

"We do this" is a claim. A training-system export, an identity-provider
policy, a log sample, a signed change ticket — these are evidence: an
artefact that exists independently of the person making the claim, and
that a reviewer can go and look at.

The case study treats these as two different kinds of thing on purpose.
The security awareness training example (CTRL-006) had a well-formed
record with a current expiry date and the expected declared scope. The
source check flagged the absence of a supporting artefact.

## Evidence identity

Every source-backed evidence item in the underlying method is bound to two
things at once: the record that describes it (what it claims, what it is
evidence of, when it was collected) and the underlying artefact itself (the
actual export, log, or report). Both are fingerprinted independently, so a
change to either — the description or the file itself — is detectable. An
unsupported assertion has only a metadata record and no artefact digest;
that absence is reported rather than treated as a match.

## Deterministic validation

The private prototype applies a defined set of comparisons:

- **required-evidence presence:** whether any evidence record is bound to
  the requirement; presence does not establish sufficiency;
- **reference validity:** whether the record names a requirement that lists
  the record back;
- **source presence:** whether the declared source path resolves to a
  governed file, or is null and therefore an unsupported assertion;
- **declared currency:** whether the record's `valid_until` date is on or
  after the fixed evaluation basis (2026-08-18);
- **declared scope:** whether the record's declared scope text is
  identical to the requirement's expected scope text after whitespace
  normalisation; this compares text only and does not establish that the
  artefact actually covers that real-world scope;
- **integrity:** whether the metadata bytes and, where a source exists, the
  source-file bytes match the digests in the private manifest (for an
  unsupported assertion such as the training example, `HASH_MATCH` covers
  the metadata record only); and
- **exception dates:** whether a recorded exception is current or expired
  relative to the same evaluation basis.

Given the same governed inputs and evaluation basis, the underlying private
implementation reproduces the same results. This public repository is a
static, adapted case-study export: it does not include the executable
validator, governed metadata, or private manifest, so the checks cannot be
rerun from the public files alone.

## Candidate analysis is not authority

A first-pass analysis — including one an AI assistant prepares — can
propose a summary, flag gaps, and raise questions. The private prototype treats
that analysis as **untrusted**. Its gate rejects invalid bindings and
citations, contradictory structured fact restatements, and unsupported
candidate statuses. It also rejects unsupported fact labels in candidate
prose. Only candidates that pass these checks reach the reviewer. The
reviewer assesses what the prose claims about the evidence. Reproducing
the rejection checks requires the private prototype.

## The human decision

An authorised human makes and records decisions about control effectiveness,
compliance, risk acceptance, exception acceptance, and assurance approval.
The automated workflow leaves each of those decisions open.

The five examples end at `HUMAN_DECISION_REQUIRED`. The public pack
shows the inputs to that decision.
