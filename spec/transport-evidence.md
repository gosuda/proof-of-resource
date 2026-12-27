# Transport evidence: least observation semantics for relay claims

## Scope and pin

This is the second document in the sequence defined by issue #4 in
proof-of-resource (`2efb4375050f3b9aff23584d1b1ce515005733de`). It follows
[nkn-design-lineage.md](nkn-design-lineage.md), which traces NKN at revision
`6ff0fd160d2da341c5c329bea3e971f1c36c1ac5` from ten pinned files. The opaque
counterpart is IVNP at pinned commit
`808b2f03ecfe38586abf723e26fd98210fc069bb`. IVNP claims below link to that
commit and name the five files read:
[`interfaces/destination/destination_interface.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go),
[`client/internal/sam/datagram.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go),
[`dataplane/internal/datagram/datagram.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go),
[`dataplane/internal/datagram/modern.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go), and
[`dataplane/internal/tunnel/runtime.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go). No IVNP live traffic, stream
internals, LeaseSet or garlic details were in scope, and none are claimed
here.

This document defines semantics only. It proposes no cryptographic scheme,
wire schema, production interface, or economic policy. It also does not
generalize NKN's SigChain. The governing separation from the lineage note
stands: proof validity is not reward eligibility.

## The question

What can an independent verifier honestly claim about a provider's relay
contribution, independent of transport and of any one blockchain?

The least semantics that survive both reference systems are statements about
a local observation at a forwarding or delivery boundary, plus three
dimensions reported separately: sender authentication, claim assurance, and
path visibility. Everything else (path order, endpoint identity, sampling,
consumption) is evidence-family or policy specific.

## Three independent dimensions

A claim that collapses any two of these overstates its evidence.

### Sender authentication

What, if anything, binds the claimed sender to the payload?

- IVNP Datagram2 ([protocol 19](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L138)) at pinned commit
  `808b2f03ecfe38586abf723e26fd98210fc069bb`, scoped to SAM receiving code:
  SAM calls `packet.V2.VerifyTargetAt(s.endpoint.Hash(), uint32(now))` with
  `now` from `s.now()` and additionally requires
  `packet.V2.From.Hash() == delivery.From` before returning the payload
  ([`client/internal/sam/datagram.go` L222-L231](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go#L222-L231)). `VerifyTargetAt`
  ([`dataplane/internal/datagram/modern.go` L246-L269](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L246-L269)) rejects an expired
  offline authorization when present and verifies the signature over
  target-prefixed `signedRest`. This is an endpoint-local check in that
  code path, not a network-wide guarantee, and no cryptographic analysis
  is made.
- IVNP Datagram1 ([protocol 17](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go#L104-L105)): `V1.Verify()`
  ([`dataplane/internal/datagram/datagram.go` L222-L228](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go#L222-L228)) calls `From.Verify`
  on `foundation.Sum(d.Payload)` for DSA-SHA1 and on the payload directly
  otherwise. The [`MarshalV1To` comment](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go#L104-L105) describes the DSA-SHA1 input as
  SHA-256 of the payload. SAM requires verification success and
  `packet.V1.From.Hash() == delivery.From`
  ([`client/internal/sam/datagram.go` L216-L221](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go#L216-L221)). No target or time argument
  appears in that SAM branch.
- IVNP Datagram3 ([protocol 20](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L440-L446)): sender-supplied only. `MarshalV3To`
  ([`dataplane/internal/datagram/modern.go` L404-L431](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L404-L431)) copies a
  caller-supplied `from` hash with flags/options/payload and no signature;
  `ParseV3Into` ([`dataplane/internal/datagram/modern.go` L447-L483](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L447-L483)) copies
  the first 32 bytes into `From`. SAM's Datagram3 branch
  ([`client/internal/sam/datagram.go` L232-L240](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go#L232-L240)) returns that `From` with
  the payload and performs no verification call in that branch. The
  absence is in the branch code itself, and the SAM comment is not cited
  as enforcement.
- IVNP raw datagrams (protocol 18): `MarshalRawTo`
  ([`dataplane/internal/datagram/datagram.go` L175-L186](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go#L175-L186)) copies the payload
  exactly as supplied; `ParseRaw`
  ([`dataplane/internal/datagram/modern.go` L486-L492](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L486-L492)) returns the source
  bytes. Neither function carries a source field or performs a
  verification. Replay or source handling elsewhere is not shown by these
  functions and is not claimed.
- IVNP stream: the destination interface returns `net.Conn`/`net.Listener`
  values (`DialI2P`/`ListenI2P`,
  [`interfaces/destination/destination_interface.go` L295-L308](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go#L295-L308)) and declares no
  per-connection authenticated-peer field in `DestinationEndpoint`. A
  `net.Conn` value by itself does not prove peer authentication. No claim
  about stream peer authentication is made from this interface.

Separation note: delivered sender claims above are checks SAM performs at
the receiving endpoint on `delivery.From` against the parsed datagram
`From`; they are separate from an intermediate router's handoff observation
in tunnel runtime, which records tunnel identifiers and a forward peer and
does not, in the transit code cited below, authenticate a sender or name
endpoints.

- In NKN, sender-side assurance is also layered: the client seeds the chain
  with the first signature (`por/porserver.go:241-255` in the lineage note),
  and full signature verification chains keys from `SrcPubkey`
  (`por/sigchain.go:93-143`), while `VerifyID` separately binds interior IDs
  to predecessor keys through the store (`por/porserver.go:392-410`). Light
  verification deliberately skips both (`por/sigchain.go:18-20`).

Rule: authentication is reported at the level actually checked for the
variant in hand. A claimed or absent sender is reported as claimed or absent.
Delivery of a payload never upgrades it.

### Claim assurance

What observation, by whom, supports the statement that this provider did
this relay work?

Assurance increases only with a stronger observation, and the types do not
substitute for one another:

1. Endpoint reception: a payload arrived at a local endpoint. IVNP
   `Delivery` carries payload, network, ports, protocol, and `From`/`To`
   metadata only ([`interfaces/destination/destination_interface.go`
   L164-L173](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go#L164-L173)).
   Field presence in Delivery is not itself an authentication claim; level depends on variant checks above.
   `PeerRouteSnapshot` is prepared-route state returned by local
   endpoint, not a forwarding receipt and not evidence that intermediates
   forwarded anything ([`interfaces/destination/destination_interface.go`
   L344-L361](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go#L344-L361)).
2. Local hop custody: this router accepted a cell on one tunnel and,
   after applicable transforms, handed it onward with an outcome. In IVNP
   tunnel runtime, `Forward{Peer,TunnelID}`
   ([`dataplane/internal/tunnel/runtime.go` L91-L95](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L91-L95))
   is identifier fields only. `installInbound`
   ([`dataplane/internal/tunnel/runtime.go` L986-L996](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L986-L996))
   enforces exactly-one Forward/Endpoint for non-ZeroHop and neither for
   ZeroHop, scoped to circuits installed through this runtime. Transforms
   are applied at
   [`dataplane/internal/tunnel/runtime.go` L1409-L1416](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L1409-L1416)
   and
   [`dataplane/internal/tunnel/runtime.go` L1666-L1672](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L1666-L1672)
   before forwarding; `transitWorker` increments the local
   `IncTunnelParticipatingForwarded` only in the `sendErr==nil` branch
   ([`dataplane/internal/tunnel/runtime.go` L865-L876](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L865-L876)),
   which is a local metric after that send call returns no error, not
   enforcement or proof of peer receipt beyond it.
3. Chained multi-hop participation: in NKN, each interior hop commits to a
   hash over `LastHash` during transit and is signed or hashed only at
   deferred backtracking (`por/porserver.go:200-236`, `610-654` in the
   lineage note), and full verification checks the chain of keys, VRF
   against `BlockHash`, and per-element signatures or hash equality
   (`por/sigchain.go:93-143`). That supports a claim about an ordered set of
   participants that endpoint reception and one-hop custody cannot support.

Rule: assurance is bound to the observing party and the boundary where the
observation was made. A statement about provider P forwarding requires an
observation attributable to P at P's forwarding boundary.

### Path visibility

Who can see which endpoints and which hops, in what order?

- NKN evidence is explicit: the wire format carries source and destination
  IDs and keys plus repeated elements in order (`pb/sigchain.proto:13-31`).
  Let `n = sc.Length()`. `VerifySigChainPath` starts with element 1's
  Chord distance to the last relay, element `n-2`. For `2 <= i < n-1`,
  each distance to that relay must differ from the previous distance and
  be at most half as large. At `i = n-2`, the relay's distance to itself
  is zero, so the previous distance must be nonzero (`por/sigchain.go:152-164`).
  The optional finger-table check tests `i` to `i+1` for `1 <= i < n-3`,
  stopping before `n-3` to `n-2` because that relay could be a successor
  (`por/sigchain.go:166-188`). Neither loop measures delivery from `n-2`
  to the destination endpoint `n-1`.
- IVNP transit is opaque: `transitWorker` uses the inbound tunnel ID,
  forward tunnel ID, forward peer, payload length, and elapsed/drop
  outcome ([`dataplane/internal/tunnel/runtime.go` L773-L876](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L773-L876));
  transform operations are applied before send at
  [L1409-L1416](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L1409-L1416)
  and
  [L1666-L1672](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L1666-L1672).
  The cited transit code reads no source/destination hash for its
  forwarding decision and makes no claim about transform internals. The
  endpoint sees delivery metadata ([`interfaces/destination/destination_interface.go`
  L164-L173](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go#L164-L173)),
  but no intermediate router names hop order or custody.

Rule: visibility is a property of the evidence, not a requirement imposed on
all evidence. An opaque local custody observation is complete at its own
level without endpoints, predecessor, successor beyond the next hop, or
global position in a path.

## Least observation semantics

A transport-independent relay observation is the intersection that both
systems can produce honestly:

- an observer, the party that made the observation at its boundary;
- a local event, one of: accepted, handed to a next hop, received at an
  endpoint, or completed a chained hop, with its outcome;
- local counterparts as seen at that boundary only: for example inbound and
  forward tunnel identifiers and next peer in IVNP, or previous hash and
  next pubkey in NKN;
- a measurement attached to that event, stated in the transport's own unit;
- sender authentication, claim assurance, and path visibility each stated at
  the level actually evidenced, with absent levels left absent;
- a binding to context only where the source provides one: a block hash
  anchor and per-hop VRF in NKN (`por/sigchain.go:120-143`); in IVNP
  Datagram2, a target hash. The SAM endpoint uses verification time only
  to check the expiry of an optional offline authorization ([`client/internal/sam/datagram.go` L222-L231](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go#L222-L231);
  [`dataplane/internal/datagram/modern.go` L246-L269](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L246-L269)).

That is the whole common core. Ordered path, endpoint identities, sampling
fairness, and consumption are additions made by an evidence family or by
policy, never by normalization of a weaker observation.

## Counterexamples

Each row is falsifiable against the cited source. A verifier or adapter that
accepts the left-hand inference fails on the cited code.

1. Endpoint delivery does not prove forwarding. A Datagram2 payload can
   verify at the destination in the SAM Datagram2 branch
   ([`client/internal/sam/datagram.go` L222-L231](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go#L222-L231)),
   subject in that SAM branch to the VerifyTargetAt target/time check and From equality
   ([`dataplane/internal/datagram/modern.go` L246-L269](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L246-L269)),
   while `Delivery` names no intermediate router
   ([`interfaces/destination/destination_interface.go` L164-L173](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go#L164-L173))
   and `PeerRouteSnapshot` records only the endpoint's own prepared route
   ([`interfaces/destination/destination_interface.go` L344-L361](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go#L344-L361)).
   Inference rejected: "P relayed this" from endpoint reception alone, for
   any P.
2. An unauthenticated sender cannot be inferred. Datagram3 copies a caller
   supplied `From` hash with no signature: `MarshalV3To`
   ([`dataplane/internal/datagram/modern.go` L404-L431](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L404-L431))
   and `ParseV3Into`
   ([`dataplane/internal/datagram/modern.go` L447-L483](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L447-L483)).
   The SAM Datagram3 branch
   ([`client/internal/sam/datagram.go` L232-L240](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go#L232-L240))
   performs no verification call in that branch. Raw datagrams carry no
   source at all
   ([`dataplane/internal/datagram/datagram.go` L175-L186](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go#L175-L186);
   `ParseRaw`
   ([`dataplane/internal/datagram/modern.go` L486-L492](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go#L486-L492))).
   Inference rejected: any authenticated-sender statement built on either
   variant, however the payload arrived.
3. An opaque relay need not know endpoints. IVNP transform operations are
   applied at
   [`dataplane/internal/tunnel/runtime.go` L1409-L1416](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L1409-L1416)
   and
   [`dataplane/internal/tunnel/runtime.go` L1666-L1672](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L1666-L1672).
   Separately, `transitWorker` increments its local forwarded metric only
   in the `sendErr==nil` branch after that send call returns no error
   ([`dataplane/internal/tunnel/runtime.go` L865-L876](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L865-L876)).
   That local metric is not proof of peer receipt beyond that send call
   returning no error, and is not enforcement. The transit path uses
   tunnel identifiers, peer, length, timing, and outcome
   ([`dataplane/internal/tunnel/runtime.go` L773-L876](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go#L773-L876)).
   Inference rejected: "local custody evidence is
   incomplete because it omits source, destination, or full route." The
   omission is the privacy property, and the local statement is still
   checkable as a statement about that router's boundary.
4. A verified explicit path keeps stronger properties. An NKN chain that
   passes meta, path, signature, and ID checks supports ordered
   participants, chained key succession, ID-to-key binding, and VRF bound
   to `block_hash` (`por/sigchain.go:34-143`; `por/porserver.go:392-445`).
   For `n = sc.Length()` and `2 <= i < n-1`, the distance from `i` to
   relay `n-2` must differ from and be at most half the distance from
   `i-1` to that relay. At `i = n-2`, the relay is compared to itself:
   its distance is zero and the previous distance must be nonzero
   (`por/sigchain.go:152-164`). The optional finger-table loop checks
   `i` to `i+1` for `1 <= i < n-3`, excluding `n-3` to `n-2`
   (`por/sigchain.go:166-188`). Neither loop measures delivery from
   relay `n-2` to destination endpoint `n-1`.
   Inference
   rejected: "the common core must flatten this to one-hop custody." The
   core statement is unchanged; the explicit family simply evidences more
   dimensions. The converse also holds: a chain passing only light
   verification, which skips signatures and ID checks
   (`por/sigchain.go:18-20`), must not be reported as signed or ID-bound.
5. Validity does not imply consumption or reward. In NKN a fully valid
   chain can still miss the propagation window, lose the capped heap race,
   carry a recent-miner or skip-miner penalty, or be skipped under
   objections (`por/porserver.go:263-389`; `por/porserver.go:455-459`;
   `por/sigchain.go:191-236`), and
   none of that window or penalty code upgrades an invalid chain. Inference
   rejected in both directions: validity as eligibility, and policy refusal
   as invalidity.

## The verified statement

Verified means each dimension is established at its stated level, nothing
more. The largest honest statement this semantics supports is:

> Provider P's observer produced observation(s) satisfying the stated checks
> for a local relay event with the stated measurement, under the stated
> context binding, with sender authentication and path visibility exactly
> as evidenced.

That statement does not assert independent demand, useful traffic, unique
consumption, or reward eligibility. Self-generated traffic that a provider
relays to itself satisfies a custody observation as readily as third-party
traffic does, which is why demand and eligibility stay outside validity.

## Independent offline verifier

An offline verifier with no transport, network, or chain access decides per
dimension, and reports each dimension separately. A single boolean that
merges the three dimensions is a defect.

Inputs it must be given:

- the presented evidence and the canonical encoding rules of its evidence
  family, so the bytes checked are the bytes presented;
- the provider binding for the observing party: the verification key or
  trust root the evidence is checked against;
- the context binding the claim relies on, where it relies on one: the
  anchor value (for example NKN `block_hash`), the target and time for a
  Datagram2-style sender claim, or the epoch or height a policy check will
  later need;
- family parameters for any family-specific check it is asked to run: path
  geometry rules for explicit evidence, or identifier mapping state for an
  ID-binding claim. NKN `VerifyID` reads IDs from the store
  (`por/porserver.go:392-410`); without that mapping supplied as an input,
  the ID dimension is undecidable offline, not passed.

What it can decide: internal consistency of the presented evidence, the
cryptographic binding under the stated keys and rules, the per-dimension
levels above, and consistency with the supplied context binding.

What it cannot decide, at any input quality:

- that the underlying wire event happened as observed, if the provider
  fabricated both event and evidence under its own key: offline verification
  checks binding and consistency, not physical truth;
- endpoints, hop order, or custody beyond the stated visibility level;
- sender identity beyond the stated authentication level;
- independent demand, uniqueness of consumption, or reward eligibility.
  Replay and double-consumption state belong to the consuming system, not
  to offline validity.

### Insufficient evidence is a distinct outcome

The verifier returns insufficient evidence, per dimension, whenever a
required input is absent. It never defaults a missing dimension to a
passing or stronger value. Invalid (presented evidence contradicts its own
binding) and insufficient (a required input is missing) are different
outcomes, and neither is a pass.

Insufficient evidence is mandatory when:

- the claim is relay forwarding by P but the observation is endpoint
  reception only, with no observation attributable to P at P's boundary;
- sender authentication is claimed but the variant is unauthenticated or
  claimed-only (IVNP Datagram3 or raw), or the target or time binding a
  stronger variant requires was not checked;
- an explicit path, ordered participants, or ID-to-key binding is claimed
  but only light checks were run, or the store mapping behind ID binding
  was not supplied;
- sampling unpredictability or fairness is claimed but no challenge anchor
  predating the evidence was supplied: NKN hops commit by hash during
  transit and reveal at backtracking (`por/porserver.go:219-236`,
  `641-654`), and evidence with no such commitment point cannot support
  the claim;
- the provider binding, canonical encoding, measurement, or context anchor
  the statement relies on is missing.

If a supplied input contradicts the stated context of the evidence, the
outcome is invalid, not insufficient.

## Consumption stays separate

Consumption (admission windows, selection, penalties, objections, replay
state, settlement) is policy applied to a verified statement by a consumer,
in NKN by the caches, heap, and miner history traced in the lineage note,
and in general by whatever system ingests the proof. It can refuse, rank,
or price a valid statement. It cannot create sender authentication, path
visibility, or custody that the observation did not evidence, and its
refusal does not retroactively invalidate the observation.

## Limits of these sources

The NKN side inherits the limits of the ten files pinned in the lineage note:
sampling selection mechanics beyond the README assertion, generated wire
constructors, cryptographic and VRF implementations, and the store behind
`store` are not shown there (see the lineage note). The IVNP side rests on the five linked files in Scope at pinned commit
`808b2f03ecfe38586abf723e26fd98210fc069bb`:
[`interfaces/destination/destination_interface.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/interfaces/destination/destination_interface.go),
[`client/internal/sam/datagram.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/client/internal/sam/datagram.go),
[`dataplane/internal/datagram/datagram.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/datagram.go),
[`dataplane/internal/datagram/modern.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/datagram/modern.go),
and
[`dataplane/internal/tunnel/runtime.go`](https://github.com/gosuda/IVNP/blob/808b2f03ecfe38586abf723e26fd98210fc069bb/dataplane/internal/tunnel/runtime.go).
Stream internals beyond the destination interface, transform internals,
LeaseSet/garlic details, other callers, and live traffic were not examined.
The SAM sender checks are endpoint-local code paths and the forwarding
counter is a local metric; neither derives demand, eligibility, or
finality from a signature or a forwarding counter. Neither side, alone or
combined, derives demand, eligibility, or finality here, and none is
derived here.
