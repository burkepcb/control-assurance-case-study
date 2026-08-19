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
Control E (security awareness training) shows why: the claim's record was
well-formed, inside its declared validity window, and carried the expected
declared scope — and still had nothing behind it. Only checking specifically
for a supporting artefact catches that. Nothing about how convincingly a
claim reads is a substitute for an artefact existing.

## Evidence identity

Every source-backed evidence item in the underlying method is bound to two
things at once: the record that describes it (what it claims, what it is
evidence of, when it was collected) and the underlying artefact itself (the
actual export, log, or report). Both are fingerprinted independently, so a
change to either — the description or the file itself — is detectable. An
unsupported assertion has only a metadata record and no artefact digest;
that absence is reported rather than treated as a match.

## Deterministic validation

A defined set of comparisons is performed mechanically, the same way every
time:

- **required-evidence presence:** whether any evidence record is bound to
  the requirement; presence does not establish sufficiency;
- **reference validity:** whether the record names a requirement that lists
  the record back;
- **source presence:** whether the declared source path resolves to a
  governed file, or is null and therefore an unsupported assertion;
- **declared currency:** whether the record's `valid_until` date is on or
  after the fixed evaluation basis (2026-08-18);
- **declared scope:** whether the record's scope text is identical to the
  requirement's expected scope after whitespace normalisation; this does
  not establish that the artefact actually covers that real-world scope;
- **integrity:** whether the metadata bytes and, where a source exists, the
  source-file bytes match the digests in the private manifest; and
- **exception dates:** whether a recorded exception is current or expired
  relative to the same evaluation basis.

Given the same governed inputs and evaluation basis, the underlying private
implementation reproduces the same results. This public repository is a
static, adapted case-study export: it does not include the executable
validator, governed metadata, or private manifest, so the checks cannot be
rerun from the public files alone.

## Candidate analysis is not authority

A first-pass analysis — including one an AI assistant prepares — can
propose a summary, flag gaps, and raise questions. That analysis is
treated as **untrusted** until it is checked against the deterministic
facts above. A candidate assessment that restates a gap as resolved, or
cites evidence that doesn't actually exist, doesn't get to stand. Only an
analysis that passes the defined binding, citation, fact-restatement, and
candidate-status checks is carried forward into the pack a reviewer sees.
Passing those checks is weaker than being semantically "correct."

## The human decision

Nowhere in this method — not in the deterministic checks, not in the
candidate analysis, not in the assurance pack — does automation conclude
that a control is effective, that an organisation is compliant, that a
risk is accepted, that an exception should stand, or that assurance is
approved. Those conclusions are reserved permanently for an authorised
human, made outside the automated part of the process, and recorded
separately.

Every control in this case study, without exception, ends the same way:
**human decision required.** That is not a placeholder waiting to be
filled in by a future version — it is the boundary the whole method
exists to hold.
