# About the method

This page explains, in plain language, how the trust model behind this
demonstration works — and specifically, why a human reviewer can rely on
the facts in an assurance pack without having to re-check the underlying
evidence themselves every time.

## Evidence is not the same as an assertion

"We do this" is a claim. A training-system export, an identity-provider
policy, a log sample, a signed change ticket — these are evidence: an
artefact that exists independently of the person making the claim, and
that a reviewer can go and look at.

The case study treats these as two different kinds of thing on purpose.
Control E (security awareness training) shows why: the claim was
well-formed, current, and correctly scoped — and still had nothing behind
it. Only checking specifically for a supporting artefact catches that.
Nothing about how convincingly a claim reads is a substitute for an
artefact existing.

## Evidence identity

Every piece of evidence in the underlying method is bound to two things
at once: the record that describes it (what it claims, what it's
evidence of, when it was collected) and the underlying artefact itself
(the actual export, log, or report). Both are fingerprinted independently,
so a change to either — the description or the file itself — is
detectable. A claim can't quietly point at a different, more convenient
file than the one it originally described.

## Deterministic validation

A defined set of objective facts about each piece of evidence is checked
mechanically, the same way every time:

- **is it there at all** (missing evidence is a fact, not silently
  ignored);
- **is it current** (inside its stated validity window, or stale);
- **is it correctly scoped** (does it actually cover what the control
  says it covers, not something narrower);
- **is it backed by a real artefact** (an assertion with nothing behind
  it is flagged as unsupported);
- **are any exceptions on record current or expired**.

These checks are mechanical and reproducible: run against the same
evidence, they produce the same facts every time, and the facts are
checkable by anyone who has the underlying material — not taken on trust
from whoever ran the check.

## Candidate analysis is not authority

A first-pass analysis — including one an AI assistant prepares — can
propose a summary, flag gaps, and raise questions. That analysis is
treated as **untrusted** until it is checked against the deterministic
facts above. A candidate assessment that restates a gap as resolved, or
cites evidence that doesn't actually exist, doesn't get to stand. Only an
analysis that is consistent with the underlying facts is carried forward
into the pack a reviewer sees — and "consistent with the facts" is a
weaker, more honest claim than "correct."

## The human decision

Nowhere in this method — not in the deterministic checks, not in the
candidate analysis, not in the assurance pack — does automation conclude
that a control is effective, that an organisation is compliant, that a
risk is accepted, or that an exception should stand. Those five
conclusions are reserved permanently for an authorised human, made
outside the automated part of the process, and recorded separately.

Every control in this case study, without exception, ends the same way:
**human decision required.** That is not a placeholder waiting to be
filled in by a future version — it is the boundary the whole method
exists to hold.
