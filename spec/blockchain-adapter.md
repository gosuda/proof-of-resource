# Optional blockchain adapter for Relay Proof

A consumer can use an existing chain or sidechain to anchor challenges,
record proof inclusion, or settle claims. [Relay Proof v0](relay-proof-v0.md)
remains verifiable offline with supplied context. It defines no blockchain.
The host need not interpret a transport or run its evidence checks. BIP300
and BIP301 are architectural precedents for that separation, not dependencies.

## What the consumer accepts

Before adopting a scheme, the consumer must be able to reproduce its checks
or explicitly trust a verifier for that scheme and revision. In the latter
case, authenticate the verifier's decision and its binding to the exact
claim, `proof_id`, findings, trust inputs, and expected context. A transaction
containing an ID proves none of those facts. Independently verify or name
whom to trust for canonical chain history, inclusion, and finality.

Preserve the [three evidence dimensions](transport-evidence.md), measurement
scope, outcome, quantity, and unit. An [explicit path](nkn-design-lineage.md)
retains its checked path constraints. An [opaque handoff](adapters/ivnp.md)
is not endpoint delivery. Neither inclusion nor overlap checks may require
an opaque relay to know the route, endpoints, or its position, or to disclose
payload, peer or endpoint identities, tunnel identifiers, precise timing, or
cross-hop links. Decline a use that cannot meet these limits.

## Challenge and epoch

If an anchor is required, fix the source chain, epoch boundaries, anchor
selection rule, and finality criterion before accepting observations. Compare
the claimed binding with the independently established canonical anchor for
that epoch. A provisional anchor cannot support final consumption.

For unpredictable sampling, require that the covered observations were fixed
before the challenge became knowable, **not** merely before its block became
final. Check the challenge source, scope, and selected response against that
same commitment. Finality alone establishes neither unpredictability nor
fair selection. A scheme without a challenge can still verify; a consumer
requiring one must decline that use.

## What counts once

Define the consumption scope as the consumer and the entitlement being
charged. All submission paths drawing on that entitlement must share one
authoritative record, even across chains. Independent consumers do not get
global uniqueness. A new transaction, epoch, or anchor cannot by itself
renew an entitlement.

- **Replay:** use the v0 `proof_id` under its outer version and scheme
  revision. It identifies the canonical claim with its evidence commitment,
  not the submission. Reverification is harmless. A repeated ID in the same
  scope cannot reserve or consume a second share.
- **Overlap:** different IDs can cover the same work, including a sample
  inside an aggregate or a claim bound to a replacement anchor. Require a
  basis for comparing covered occurrences independent of the anchor and ID.
  Reject overlapping or indeterminate coverage rather than add it twice.
  Retain both ID and coverage records while the work could be claimed again.

## Submission, inclusion, and settlement

For each epoch, specify the authoritative clock or heights, separate
submission and canonical inclusion windows (opening inclusive, closing
exclusive), and the finality rule and deadline for each required chain.
Timely submission does not imply timely inclusion. Inclusion must bind the
accepted ID to its consumption scope.

1. **Pending.** For an eligible submission in its window, check and reserve
   the ID and coverage together against pending and consumed records.
   Inclusion remains reversible. Release the reservation on rejection,
   missed inclusion, or failure to reach finality by the deadline.
2. **Reorganized.** Undo only displaced provisional effects. Recheck windows,
   inclusion, and context on the canonical history before readmission. If the
   asserted anchor changed, require a newly bound and verified claim. Never
   transfer the old verdict to the new ID or reset settled coverage.
3. **Consumed.** Once all required anchors and inclusion are final and policy
   authorizes the use, atomically convert the reservation to a consumed
   record and book the authorized effect once. Retry settlement against that
   record, never as fresh credit. If assumed finality fails, suspend affected
   settlement and reconcile prior effects before resuming; do not erase a
   paid claim because its inclusion disappeared.

[Eligibility policy](threat-model.md) decides independent demand requirements,
selection, reward accounting, penalties, and any consensus weight. A valid
proof neither authorizes a submitter to direct payment nor identifies an
entitled payee. Check that authority separately before booking a payout.
Record payment as settled only when its own settlement rule is satisfied.
A missed window, replay refusal, or unpaid balance does not invalidate the
proof under its original context.
