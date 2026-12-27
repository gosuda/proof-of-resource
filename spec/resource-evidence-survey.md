# Resource evidence survey

This survey compares designs and workflows cited in [issue #1][survey].
It does not measure live deployments, network size or rewards. The sole
dated network status reported here is [Helium's removal notice][helium].
This survey proposes no cryptographic method, interface, code,
marketplace policy or reward scheme. [Issue #4][relay] defers production
interfaces and code; its 22 September 2026 clarification encourages
disposable research probes that do not define the public architecture.

## Dimensions

- Capacity means the provider controls a stated amount of a resource.
- Availability means the resource stayed usable over an interval.
- Work means the resource was expended or consumed.
- Service means another participant actually received the resource or its output.
- Quality means latency, throughput, correctness, or coverage met a stated bar.
- Exclusivity means the same committed unit was not allocated twice.

These are separate claims. Evidence for one does not transfer to another.

## Comparison

| System (source design) | Capacity | Availability | Work | Service | Quality | Exclusivity | Who can check, offline |
|---|---|---|---|---|---|---|---|
| [Bitcoin proof of work][bitcoin] | No committed provider resource | No | Header hash meets expected difficulty | No recipient | Difficulty target only | No resource allocation shown | Anyone with the header and expected target can check the hash |
| [Filecoin PoRep][filecoin] | Sealed storage pledged via PoRep | Sealing alone does not show continuity | Sealing | No client retrieval shown | No | [Issue #1][survey] describes a unique committed replica, not fleet-wide physical uniqueness | The excerpts do not specify offline verification inputs |
| [Filecoin WindowPoSt][filecoin] | Audits storage commitments | Periodic audits in windows within each 24-hour period | Audit submission, not new sealing | No client retrieval shown | No service quality shown | No allocation guarantee established here | The glossary describes audits, faults and slashing, not an offline verification procedure |
| [Arweave Proof of Access][arweave] (historical) | Access to a recall block | At block production only | Access to historical data | No client service shown | No | Access does not imply exclusive storage | [Issue #1][survey] describes a consensus condition, not a standalone offline check |
| [NKN Proof of Relay][nkn] | No durable capacity unit | Packet or session scope only | Signed relay participation claim | [Receiver signature][chain], not independent delivery observation | No throughput or latency bar shown | No allocation guarantee shown | Signatures identify signers; [designated-path validation][path] additionally needs recent network history |
| [Helium Proof of Coverage][helium] (historical) | Inferred radio coverage | Beacon and witness instants only | Reported transmission and witnessing | No traffic delivery shown | Coverage inference only | No | [Witness observations][survey], not an independent offline check of radio coverage |
| [Livepeer whitepaper][whitepaper] (historical proposal) | No committed capacity unit | No | Transcoder commits per-segment receipts by Merkle root | A receipt is not independent evidence of delivery | External verification for challenged segments | No allocation guarantee shown | Signatures and inclusion can be checked given the signed receipt, keys, proof and root; correctness needs the input and verifier |
| [Livepeer Streamflow][streamflow] (design) | No | No | Claimed transcoding | Broadcaster observes received segments | Broadcaster checks and challenges suspected failures | No | Broadcaster acceptance is observer-dependent, not a public proof |
| [Akash provider verification][akash] | Registration and reported status, not measured capacity | Endpoint reachability at probe time | No | No deployment or delivery shown by the checklist | Status responses only | No | An observer checks registration and probes live HTTPS and gRPC endpoints |
| [Golem interaction][golem] | Offer describes resources | Agreed duration, not measured uptime | Provider runs commands and reports usage | Requestor can observe a result | Depends on what the requestor checks | No exclusive allocation shown | Observation of a result, usage reports and payments are distinct; none supplies a public offline proof of execution |

Each row describes the linked source, not a running network. “No” means
that the cited evidence does not establish the property.

## Per-system notes and confidence

### Bitcoin PoW

The [Bitcoin developer guide][bitcoin] describes a difficulty requirement
for new blocks and a calculation using header timestamps every 2,016 blocks.
A verifier with a header and the expected target can check its hash without
a witness. This is evidence of hash work, not a measurement of the exact
effort spent. It identifies neither the worker nor a service recipient.
Confidence: high for the documented difficulty check.

### Filecoin PoRep and PoSt

The [Filecoin glossary][filecoin] ties PoRep to sealing datasets and pledging
storage. WindowPoSt audits provider commitments in a series of windows
within each 24-hour period. The glossary describes a missed sector submission
as a fault that leads to slashing. It describes WinningPoSt separately in
connection with rewards, not as the periodic audit.

[Issue #1][survey] distinguishes initial capacity from continued storage and
summarises WindowPoSt sampling. Neither account establishes client retrieval,
physical exclusivity, detection of duplicate allocations, or what a third
party needs to verify a proof offline. Confidence: high for the documented
audit and fault rules; medium for sampling, described only in outline.

### Arweave Proof of Access (historical)

The [yellow paper][arweave] describes the previous-block and recall-block
links and rewards relative to the proportion of the blockweave stored.
In the original design as summarised by [issue #1][survey], eligibility
at block production depends on access to an unpredictably selected historical
block. That couples access to consensus. Access at one instant is not
continued availability, quality or exclusivity. Confidence: high for the
historical design; no inference about present operation.

### NKN Proof of Relay

[Issue #1][survey] describes each participant signing the preceding chain
and next hop. The [NKN relay design][nkn] samples proofs using the chain
hash and amortises signing by agreeing session metadata, including the
owner, relay path and destination. The [signature-chain description][chain]
calls for a receiver signature on the final element.

The [path validation page][path] distinguishes signatures by the claimed
relayers from correctness of the designated path. It checks whether each
hop selects the neighbour closest to the destination among nodes seen in
a configurable number of recent blocks. Signatures alone do not establish
unchanged delivery, independent demand or a bandwidth rate. Confidence:
high for the stated mechanism and its documented limit.

### Helium Proof of Coverage (historical)

The [Helium oracle-data notice][helium] reports removal of Proof of Coverage
from the Helium networks as of 6 July 2026. It marks beacon, witness and
entropy reports as deprecated and retains them for historical reference.
[Issue #1][survey] describes the historical inference from RF beacons and
independent witnesses. This is evidence of potential coverage, not delivered
traffic, throughput or a service receipt. Confidence: high for what the
dated notice says; medium for the historical inference, which the issue
only summarises.

### Livepeer: proposal versus Streamflow

In the [whitepaper proposal][whitepaper], a transcoder claims a segment
range on chain with a Merkle root over its receipts. For selected segments
the contract can check receipt signatures and receives inclusion proofs.
The proposal requires challenged inputs to remain available for verification
and lists a six-hour verification period. It sends challenged segments to
Truebit. [Issue #1][survey] describes the sampling order: commit first,
sample later. A signed receipt, its inclusion in a claim and a correct
transcode are three different assertions. Checking the first two does not
settle the third or establish correctness of unexamined segments.

In the [Streamflow design][streamflow], broadcasters check the segments they
receive and challenge those they believe failed verification. The design
relies on uncertainty about which segments will be challenged and possible
stake loss. A broadcaster's acceptance is an observation, not a public proof.
Confidence: medium for this comparison of proposals. The excerpts do not
establish present network behaviour.

### Akash and Golem (markets, not resource proofs)

The [Akash checklist][akash] asks the operator to check on-chain provider
registration and probe HTTPS and gRPC status endpoints. A successful probe
shows reachability at that time, not capacity or a running deployment.
[Issue #1][survey] mentions deployment and lease accounting separately; the
checklist is not evidence that any particular lease exists.

The [Golem requestor overview](https://docs.golem.network/docs/golem/overview/requestor)
introduces the requestor agent. The [interaction guide][golem] describes
matching offers to demand, agreeing terms and running commands in a provider
activity. A requestor can have agreements with multiple providers in parallel.
Debit notes report usage and cost; an invoice is a bill, and a confirmed GLM
transfer records payment. A requestor who receives a result has evidence of
service for that job, not a public offline proof of execution. Confidence:
high for the documented workflows; neither establishes exclusive allocation.

## Four kinds of evidence, kept apart

| Kind | What it shows | Examples from the sources | What it does not show |
|---|---|---|---|
| Public offline verification | A third party can check a specific statement from the evidence and known public inputs without contacting an observer | [Bitcoin][bitcoin] header against target; [NKN][path] signatures on a path claim; [Livepeer][whitepaper] signed receipt and inclusion against a known root for a selected segment | Provider identity for hash work, actual packet forwarding or correct transcoding merely from a receipt |
| Operational evidence | A probe or participant observes an event | [Akash][akash] status response, [Golem][golem] requestor receiving a result, [Streamflow][streamflow] broadcaster accepting a segment, historical [Helium][helium] witness report | A third party must rely on the observer for the event; the observation does not establish ongoing availability |
| Market settlement | A recorded transfer or penalty shows an economic consequence | [Golem][golem] payment confirmation or [Filecoin][filecoin] slashing; a usage report, bill or fault alone is not settlement | The underlying resource claim, delivery or independent demand |
| Useful demand | An independent party wanted the output | None of the cited evidence alone establishes independence; a separate check would have to distinguish a real customer from a claimant-controlled recipient | Self-generated traffic, storage deals or transcoding jobs can mimic demand |

## Narrow common claim

Only the public offline checks above share this claim:

> Given a particular item of evidence and the relevant public inputs, a
> third party can check the stated relation without relying on the claimant's
> word or on a live observer.

For [Bitcoin][bitcoin] the relation is between a header hash and a target,
not a provider and a resource. For [NKN][path] it is between signatures and
a path claim, not observed forwarding. For the [Livepeer proposal][whitepaper]
it is between a sampled receipt, its signers and a committed root, not the
correctness of the output. These are checks on parts of the evidence, not
claims that each full protocol runs offline.

[Filecoin][filecoin] illustrates the analogous distinction between a storage
commitment and an audit. The excerpts do not establish a public offline
check for either, so neither is counted here. [Akash probes][akash],
[Golem results][golem], [Streamflow acceptance][streamflow] and historical
[coverage reports][helium] depend on observers. Settlement records are also
outside the claim, even if a third party can check the payment itself.
None of these checks alone establishes independent demand, exclusivity,
delivery to an independent recipient or quality beyond the sample.

## Boundaries and sampling assumptions

- To generalise from a sample, the provider must not be able to tailor the
  population to a known selection. [Issue #1][survey] describes committing
  before sampling in the Livepeer proposal. [NKN][nkn] describes selection
  by chain hash. A predictable selection may show only that the selected
  instances pass. No sample establishes every unsampled event.
- [NKN path validation][path] checks a routing rule. It is not an independent
  observation of delivery. Treating [historical coverage witnesses][survey]
  or [broadcasters][streamflow] as independent requires evidence that the
  claimant does not control them. Collusion can turn a report into
  self-attestation.
- A [WindowPoSt audit][filecoin] concerns a window, [historical recall
  access][survey] concerns block production, and an [Akash probe][akash]
  concerns the instant of the response. None establishes later availability.
- Offline checks still require the relevant public inputs. In the
  [Livepeer proposal][whitepaper], checking a challenged transcode also
  requires input data. The minimum retention period does not guarantee
  access after the verification deadline.

## Resource-specific falsifying tests

These are hypothetical counterexamples, not reports of network behaviour.
Distinguish rejection of an evidence item from a counterexample to a broader
interpretation: a signed claim can be genuine even if the event did not occur.

- For storage, issue a valid challenge for a committed sector and receive
  no valid response by the deadline, or retrieve bytes that do not match
  the commitment. The first fails the audit; the second contradicts correct
  retrieval for that request. A passing audit followed by failed retrieval
  refutes a guarantee of later access, not the earlier audit.
- For relay, present a signed chain with a hop that violates the designated
  route or a signer outside the eligible recent set. Both fail the
  [path rule][path]. A destination that demonstrably never received the
  claimed session contradicts delivery, not necessarily the signatures.
  Traffic between claimant-controlled endpoints counters a claim of
  independent demand, not forwarding.
- For compute, recompute a deterministic sampled job with the same inputs
  and obtain a different correct result. That contradicts the reported
  result. Replaying another job's receipt or producing output without the
  claimed input instead contradicts attribution to this job.
- For coverage, a beacon witnessed only by colluding or claimant-controlled
  radios contradicts witness independence. A verified absence of device
  traffic in an interval contradicts a claim of delivery then, but not
  potential coverage.
- For market capacity, a registered provider whose endpoints answer but
  who cannot run a leased deployment counters a claim that the probes
  establish usable capacity. A Golem activity that never returns a result
  by an agreed deadline contradicts timely delivery. Payment alone settles
  neither question.
- For hash work, a header whose hash does not meet the stated difficulty
  fails the [target check][bitcoin]. Presenting the same header twice does
  not show two distinct blocks or a useful external service.

## Source confidence and limitations

- Confidence concerns what the linked sources describe, not measurements
  of live networks. The [Arweave paper][arweave] and the [whitepaper][whitepaper]
  and [Streamflow][streamflow] wiki texts describe designs, not deployment
  history. The [Helium notice][helium] is the sole dated network status
  reported here.
- The excerpts are partial. Where only an issue summary describes a detail,
  the notes identify it rather than inferring additional guarantees.
- No source in the attached set proves useful demand, fleet-wide physical
  exclusivity of storage, or end-to-end quality for unsampled work. Those
  absences are findings, not gaps to be filled by inference.

## Open questions

- For relay evidence, can a verifier confirm forwarding without learning the
  full path, and which witness set makes collusion detectable rather than
  merely expensive?
- How large must a sample be, per resource, before the probabilistic claim is
  worth its verification cost?
- Which quality measurements belong in the proof itself, and which are better
  left as separate attestations a consumer may require?
- What does double-allocation mean operationally for bandwidth, where one
  link legitimately serves many sessions, versus storage, where an agreement might
  require exclusive use of a sector?
- Can evidence of independent demand ever be more than economic inference
  from an unrelated payer, and should a resource proof attempt it at all?

[survey]: https://github.com/gosuda/proof-of-resource/issues/1
[relay]: https://github.com/gosuda/proof-of-resource/issues/4
[bitcoin]: https://developer.bitcoin.org/devguide/block_chain.html#proof-of-work
[filecoin]: https://docs.filecoin.io/reference/general/glossary
[arweave]: https://www.arweave.org/yellow-paper.pdf
[nkn]: https://docs.nkn.org/docs/proof-of-relay
[chain]: https://docs.nkn.org/docs/signature-chain
[path]: https://docs.nkn.org/docs/relay-path-validation
[helium]: https://docs.helium.com/network-data/oracle-data/
[whitepaper]: https://github.com/livepeer/wiki/blob/05f35e0d6c7cffb9035d406224e5749c4f464759/WHITEPAPER.md
[streamflow]: https://github.com/livepeer/wiki/blob/05f35e0d6c7cffb9035d406224e5749c4f464759/STREAMFLOW.md
[akash]: https://akash.network/docs/providers/operations/provider-verification/
[golem]: https://docs.golem.network/docs/creators/common/requestor-provider-interaction
