# Relay Proof v0: what a verifier can certify

`VerifiedProof` certifies one statement:

> Under the named evidence scheme and supplied trust and context inputs,
> the evidence binds provider P's observer to the stated local event and
> outcome, in the stated scope, for the stated quantity and unit. It passes
> the checks for exactly the reported sender authentication, claim assurance,
> and path visibility.

An independent verifier can reproduce those checks offline. It cannot tell
from a provider's own account alone whether the physical event happened.
**Proof validity is not reward eligibility.** Even a real handoff can carry
self-generated traffic.

This design takes the [least observation semantics](transport-evidence.md)
as the common claim. The [NKN lineage](nkn-design-lineage.md) and
[IVNP observation boundaries](adapters/ivnp.md) constrain two different ways
to support it. Neither reference implements the design below. It defines
no production interface, evidence construction, or blockchain.

## What belongs in `RelayClaim`

A claim names one provider and one kind of measured event. The observer is
the party reporting the event at that boundary, not necessarily the traffic
sender. The scheme must say how the verifier binds that observer to P. A
provider name copied from the submission is not attribution.

| Part | Required meaning |
|---|---|
| Version and evidence scheme | The outer version, evidence family, and exact scheme and revision that define the checks and canonical values. A family name alone selects no verifier. |
| Provider and observer | The provider reference and the observing role or credential reference bound to that provider under the scheme's trust rules. These need not identify a network peer. |
| Event and outcome | The observation boundary, what happened there, and the result. Acceptance, successful handoff, endpoint reception, and completed chained participation are different events. |
| Measurement | A positive integer quantity, a scheme-defined unit, and the scope counted. The minimum is one evidenced occurrence in its own unit. The scope distinguishes a single observation, a covered aggregate, and a checked sample. |
| Three dimensions | Sender authentication, claim assurance, and path visibility, separately. Each states only what the scheme can check, including an explicit absence of a guarantee. |
| Context | Exactly the bindings the claim relies on, or explicit absence. These can include an epoch, session commitment, anchor, or challenge. None is a universal requirement. |
| Evidence commitment | The scheme's binding to the supporting evidence for this claim. The verifier must check the correspondence, not accept a purported commitment as evidence. |

The scheme must bind these parts together. Evidence for one provider,
scope, or unit cannot be relabeled for another. A count of handoffs is not
a count of unique messages. A sample supports the checked occurrences, not
an extrapolated total. A session commitment alone establishes no volume.
Local counterparts can matter to a scheme without becoming public fields.

## What the two families can say

### `ExplicitPathEvidence`

An NKN-style claim can count **one completed interior participation by P**
in the committed chain. The evidence must identify the particular element
and bind it to P. The verifier checks completeness and metadata, the
applicable path constraints, chained key succession and each element's
signature or hash rule, the per-hop VRF against the supplied block hash,
and the interior ID-to-key mapping supplied for that context.

The result retains the ordered participants and the path constraints
actually checked. It distinguishes the source-key check from interior
identity checks and hash equality from a signature. Light verification
checks metadata and path only. It cannot certify the full claim. Neither
path geometry nor the declared data size measures bytes received by the
final endpoint.

### `OpaqueContributionEvidence`

An IVNP-style claim could count **one local transit cell handoff by P** if
evidence attributable to P's forwarding router binds that cell's send to a
successful return. For queued work the observation is the worker's send
result, not enqueue. A drop, deferral, or successful handler return alone
does not count. This is local hop custody, with no authenticated application
sender asserted and no claim of peer receipt or onward delivery. The local
counter alone cannot establish either the event class or attribution.

The router need not know the endpoints, its global position, or the route.
Neither the claim nor verification may require publication of payload,
endpoint or peer identities, tunnel identifiers, precise timing, or a
cross-hop correlation identifier. A provider binding is not a demand for
a route trace. The design assumes no particular way to produce private
evidence from a local observation.

Endpoint reception remains a different claim. Datagram1 can authenticate
the sender at the receiver; Datagram2 also binds the target, with time
checking expiry of an optional offline authorization, not freshness.
Datagram3 has a claimed source, raw has none, and stream peer authentication
is undetermined from the connection interface. None identifies a transit
provider. Even authenticated reception cannot fill a missing handoff.

## When a challenge matters

A context anchor and an unpredictable challenge are different assertions.
For an anchored claim, compare the evidence binding with the independently
supplied anchor. For a claim of unpredictable sampling, require evidence
that the provider fixed the covered observations before the challenge
became knowable. Check the challenge against its expected source and scope,
then check that the response covers the selected observations in that same
commitment. A challenge chosen after seeing the response cannot establish
that ordering.

A block-hash binding alone does not establish sampling fairness. Neither a
session label nor a verifier's clock supplies a missing commitment point.
Without the necessary inputs, report insufficient evidence for the stronger
assertion. A scheme that asserts no sampling guarantee need not introduce a
challenge.

## What `proof_id` identifies

`proof_id` identifies the **claim with its evidence commitment**, not a
submission, verification run, or unique physical event. For v0 the hash
input is exactly the following ordered tuple, with no other fields:

1. The literal ASCII domain `proof-of-resource/relay-proof` and outer version `0`.
2. Evidence family, scheme identifier, and scheme revision.
3. Provider reference and observer reference.
4. Event boundary, event kind, and outcome.
5. Quantity, unit, and measurement scope.
6. Sender authentication, claim assurance, and path visibility, in that order.
7. Context bindings, including the challenge binding if asserted.
8. Evidence commitment.

Each named value is a separate byte string. Prefix each with its byte
length as an unsigned 64-bit big-endian integer and concatenate in the
listed order. Encode version and quantity as unsigned ASCII decimal with
no leading zeros except `0` itself. Use the exact ASCII family name above.
Scheme identifier and revision are nonempty, case-sensitive ASCII names;
no aliases or implicit revisions. For context use the single byte `00`
(hex) for absence, or `01` followed by the scheme's nonempty canonical
context bytes for presence. This tag is inside the length prefix.

The named scheme revision must fix one canonical byte representation for
each remaining value, including all nested fields, their order, presence,
and units. It must also fix the evidence commitment rules and one hash
function for `proof_id`. The ID is that function's full digest of the
framed tuple, interpreted under that version and scheme revision. These are
requirements on a scheme, not a claim that either reference supplies such
a profile. No caller-selected defaults, alternate encodings, unknown or
duplicate fields, or trailing bytes are allowed. A change to the framing
requires a new outer version; a change to scheme rules requires a new
revision. Never reinterpret an unknown version as v0.

Evidence bytes enter the ID only through their commitment. Do not append
witnesses, transport envelopes, verifier inputs or reports, submission
times, transaction identifiers, policy decisions, or consumption records.
An anchor asserted in the claim is included; the external record used to
check it is not. Rewrapping the same claim leaves the ID unchanged.
Different commitments can describe overlapping work, so different IDs do
not establish distinct contributions.

## How an independent consumer decides

Supply the claim and evidence, the exact scheme rules, the provider trust
root or key, and any required mapping, path parameters, and expected
context. Check canonical form, recompute the commitment and ID, and verify
the bindings and each dimension against those inputs. A matching ID alone
certifies nothing.

| Finding | Result |
|---|---|
| The claim explicitly asserts no guarantee on a dimension the scheme permits to be absent. | Preserve that absence. Opaque visibility, for example, is not an incomplete explicit path. |
| A required observation, rule, trust input, or check is unavailable, including an unsupported revision or an unknown identity mapping. | **Insufficient evidence** for the affected assertion. Do not issue `VerifiedProof` or silently downgrade the claim. |
| A known encoding is malformed or noncanonical, or a checked binding contradicts the claim, expected context, or presented ID. | **Invalid**. A demonstrated contradiction remains invalid even if another check lacks inputs. |
| All required checks pass at the stated levels. | Issue `VerifiedProof` for that canonical claim and ID, retaining the three dimensions, scheme-specific findings, and the trust and context assumptions used. |

A consumer can use the verified measurement and assurance without parsing
the transport. It must either reproduce the checks or explicitly trust the
verifier; the name `VerifiedProof` is not a transferable guarantee.

Apply consumption policy **after** verification. The same proof can verify
twice. A consumer that permits one use must check and record the ID in its
own consumption scope and address overlapping claims separately. Refusing
a repeat, missing an admission window, or losing selection does not make a
proof invalid. Independent demand, eligibility, inclusion, finality, and
payment require decisions or evidence outside this certificate.
