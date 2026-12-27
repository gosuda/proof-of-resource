# Relay Proof threat model

**Proof validity is not reward eligibility.** A consumer can accept a
measurement without accepting it for payment or counting it as unused work.

Under [Relay Proof v0](relay-proof-v0.md), `VerifiedProof` certifies that
the evidence binds provider P's observer to the local event, outcome,
quantity, unit, and scope in `RelayClaim`, under the named scheme and supplied
trust and context inputs. It does not independently establish that a physical
event occurred when the only account comes from P. A consumer must reproduce
the checks or explicitly trust the verifier.

## What each evidence family supports

Keep [sender authentication, claim assurance, and path visibility](transport-evidence.md)
separate. A stronger result on one dimension does not strengthen the others.

- **`ExplicitPathEvidence`** can support one completed interior participation
  by P in an [NKN-style chain](nkn-design-lineage.md). Retain the ordered
  participants and only the path constraints actually checked. Path checks
  alone do not establish provider attribution or bytes received at the
  destination.
- **`OpaqueContributionEvidence`** could support one local transit cell
  handoff by P at the [IVNP forwarding boundary](adapters/ivnp.md), if
  the evidence binds P's forwarding router to a successful local send. This
  establishes neither peer receipt nor onward delivery. It asserts no
  authenticated application sender. Even authenticated endpoint reception
  cannot establish an intermediate router's contribution.

An explicitly absent guarantee is acceptable where the scheme permits it.
A missing required observation or trust input means **insufficient evidence**.
A demonstrated contradiction means **invalid**, even if another input is
missing. Neither result permits `VerifiedProof` or a silent downgrade.

## What consumers must decide separately

| Risk | Limit of the evidence | Consumer rule |
|---|---|---|
| Self-generated traffic | A valid contribution says nothing about who wanted the traffic or whether it was useful. | If rewards require independent demand, withhold credit unless separate evidence supports it. |
| Source/provider/destination collusion | Agreement among the three roles does not establish independent testimony. | Do not count agreement as independent corroboration. If policy requires an independent observer, require a separate basis for trusting that independence. |
| Sybil providers | Distinct provider references do not establish distinct operators. | Do not award weight for operator diversity on the strength of provider counts alone. |
| Replay / double consumption | The same proof can verify again. `proof_id` identifies the claim with its evidence commitment, not a unique physical event. Different IDs can cover overlapping work. | For single use, enforce one consumption per ID within the consumer's scope. Address overlap separately before adding measurements. |
| Challenge grinding | An anchor alone establishes neither unpredictability nor fair selection. | Rely on unpredictable sampling only if the scheme establishes that the covered observations were fixed before the challenge became knowable. Require a separate basis for trusting selection fairness. |
| Measurement inflation | A checked sample supports only its covered occurrences. A handoff count measures neither distinct requests nor delivered payload bytes. | Credit only the verified outcome, quantity, unit, and scope. Do not extrapolate a total or equate units across families. |
| Path disclosure / correlation attacks | Explicit evidence reveals ordered participants. Opaque visibility alone does not guarantee that observations cannot be linked. | Accept explicit evidence only where that disclosure is permitted. Decline a use that would require an opaque relay to reveal the route or link observations across hops. |

For opaque evidence, neither verification nor eligibility may require a
relay to know either endpoint, its global position, or the complete path.
Do not require publication of payload, endpoint or peer identities, tunnel
identifiers, precise timing, or cross-hop correlation identifiers. If a
policy needs more assurance than this privacy boundary allows, decline the
use rather than weaken the boundary.

A refusal under consumer policy leaves a valid proof valid. Consumption,
inclusion, finality, and payment remain separate decisions outside the
certificate.
