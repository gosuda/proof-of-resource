# NKN design lineage: explicit-path relay evidence

## Scope and pin

This note traces one reference system only: NKN at revision
`6ff0fd160d2da341c5c329bea3e971f1c36c1ac5`, using ten files: `README.md`, `pb/sigchain.proto`, `por/sigchain.go`, `por/porserver.go`, `por/porpackage.go`, `por/minercache.go`, `lnode/relay.go`, `chain/blockvalidator.go`, `consensus/proposing.go`, and `chain/mining.go`.
Every source claim below links to that revision.
This note proposes no production interface, schema, or implementation.
It treats NKN as prior art for explicit-path evidence, not as the shape
to generalize. The governing separation, from issue #4 in
proof-of-resource, is: proof validity is not reward eligibility.

A signature in this system shows that an element was produced under a
stated key or hash rule in context. It does not by itself show independent
demand, eligibility for payment, or finality on a chain.

## Wire shape

`SigChain` carries `nonce`, `data_size`, `block_hash`, `src_id`,
`src_pubkey`, `dest_id`, `dest_pubkey`, and repeated `elems`
([pb/sigchain.proto L22-30](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/pb/sigchain.proto#L22-L30)).
Each element carries `id`, `next_pubkey`, `mining`, `signature`, `sig_algo`,
`vrf`, and `proof` ([pb/sigchain.proto L13-20](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/pb/sigchain.proto#L13-L20)).
`sig_algo` is `SIGNATURE` or `HASH` ([pb/sigchain.proto L7-10](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/pb/sigchain.proto#L7-L10)).

## Flow

### 1. Client seed

`CreateSigChainForClient` builds the chain with `pb.NewSigChain` from
nonce, data size, block hash, source and destination identifiers and keys,
the first signature, and the signature algorithm
([por/porserver.go L241-255](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L241-L255)). `SendRelayMessage` calls `CreateSigChainForClient` with nonce, payload length, block hash and src/dest ids and pubkeys ([lnode/relay.go L344-L362](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L344-L362)).
It stores the result in `srcSigChainCache` keyed by that signature
([por/porserver.go L259](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L259)).
`PopSrcSigChainFromCache` later returns and deletes that cached source
segment ([por/porserver.go L668-684](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L668-L684)).

### 2. Relay hop, local commitment only

`UpdateRelayMessage` computes a VRF over `relayMessage.BlockHash`
([por/porserver.go L200-201](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L200-L201)).
It selects HASH or SIGNATURE per height
([por/porserver.go L211-216](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L211-L216)),
hashes the new element over `relayMessage.LastHash`
([por/porserver.go L219-220](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L219-L220)),
and caches element info by that hash with next pubkey, previous node ID,
previous hash, block hash, mining flag, and algorithm
([por/porserver.go L225-233](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L225-L233)).
It then advances `LastHash` and `SigChainLen`
([por/porserver.go L235-236](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L235-L236)). relay.go calls `UpdateRelayMessage(relayMessage, nextPubkey, prevNodeID, mining)` ([lnode/relay.go L334-L344](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L334-L344)).
At this point the hop holds a cached commitment. No element signature is
created here: the element is built with a nil signature
([por/porserver.go L219](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L219)).

### 3. Completion by deferred backtracking

`AddDestSigChainElem` retains the best destination element per block hash
([por/porserver.go L511-541](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L511-L541)).
`FlushSigChain` marks the block hash finalized in `finalizedBlockCache`
and notifies `BacktrackSigChain`
([por/porserver.go L687-702](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L687-L702)).
`BacktrackSigChain` refuses an element already backtracked or whose block
is not finalized ([por/porserver.go L610-640](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L610-L640)).
One call handles one cached hop: it signs or sets `signature=hash` per `sigAlgo`
([por/porserver.go L641-L648](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L641-L648)),
prepends that element, and returns `prevHash`/`prevNodeID`
([por/porserver.go L651-L654](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L651-L654)).
In relay.go, `backtrackSigChain` makes one `BacktrackSigChain` call and, when `prevNodeID == nil`, pops the source segment with `PopSrcSigChainFromCache(prevHash)` ([lnode/relay.go L216-L226](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L216-L226)); otherwise it forwards `NewBacktrackSigChainMessage(sigChainElems, prevHash)` toward `prevNodeID` ([lnode/relay.go L239-L249](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L239-L249)). `backtrackDestSigChain` is the destination entry point ([lnode/relay.go L308-L318](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L308-L318)). One call handles one hop, and full reconstruction is repeated per-hop forwarding of backtrack messages, not this por function alone. `broadcastSigChain` marshals the completed chain, makes a transaction with `MakeSigChainTransaction`, verifies it, and calls `AddSigChainFromTx` ([lnode/relay.go L255-L265](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L255-L265), [lnode/relay.go L266-L276](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L266-L276), [lnode/relay.go L278-L288](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L278-L288)). `MakeSigChainTransaction` creates and signs the sigchain transaction ([lnode/relay.go L385-L395](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L385-L395), [lnode/relay.go L390-L400](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/lnode/relay.go#L390-L400)).

### 4. Candidate package

`NewPorPackage` unmarshals the transaction sigchain
([por/porpackage.go L57-69](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L57-L69)),
requires a mining element ([por/porpackage.go L81-82](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L81-L82)),
rejects an empty block hash ([por/porpackage.go L87-94](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L87-L94)),
runs light verification ([por/porpackage.go L99](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L99)),
computes a penalized `sigHash` ([por/porpackage.go L105](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L105)),
and sets `VoteForHeight` ([por/porpackage.go L112](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L112)).

## Checks: path, identity, and signature are separate

| Check | What it establishes in source | What it does not establish |
|---|---|---|
| `VerifySigChainLight`: meta plus path, no signature, no ID | By its own comment, light verification skips signature (CPU) and ID (IO) checks ([por/sigchain.go L18-20](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L18-L20)) | That any key signed anything, or that IDs bind to keys |
| `VerifySigChainMeta` | At least 3 elements, completeness, distinct ends, no mining at ends, VRF/proof only on interior hops, algorithm gate per height ([por/sigchain.go L34-88](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L34-L88)) | Path geometry or key binding |
| `VerifySigChainPath` | Rejects when `2*dist > prevDistance` (and when consecutive IDs are equal), i.e. the distance must at least halve at each hop ([por/sigchain.go L152-163](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L152-L163)), and, when that config is on, each checked next hop in the loop `i=1; i<sc.Length()-3` must lie in the finger table range; the source comment excludes the final node-to-node hop because it could be a successor ([por/sigchain.go L152-188](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L152-L188)) | Identity or signature validity |
| `VerifySigChainSignatures` | Chains `prevNextPubkey` from `SrcPubkey`, verifies each signature or hash equality, and verifies VRF against `BlockHash` ([por/sigchain.go L93-143](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L93-L143)) | That an element ID equals the ID the store assigns to its predecessor key |
| `VerifyID` | Binds each interior element ID to the ID the store returns for the predecessor element's `NextPubkey`, skipping first element and, for a complete chain, the last ([por/porserver.go L392-410](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L392-L410)) | Signature correctness or path geometry |

Acceptance into the candidate cache adds the full checks on top of the
package checks: `AddSigChainFromTx` runs `VerifyID` and
`VerifySigChainSignatures`, then caches by transaction hash, signature
hash, and short hash ([por/porserver.go L413-445](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L413-L445)).
It keeps a heap capped at 8 candidates per vote height
([por/porserver.go L42](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L42),
[por/porserver.go L453-470](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L453-L470)).

Testable consequence: a chain can pass `VerifySigChainLight` and fail
`VerifyID`, or pass all three and still be refused by the cache window,
the heap cap, or mining selection. Validity, admission, and selection are
three different outcomes in this code.

## Selection, proposal, and inclusion: policy state after validity

- Propagation window. `SigChainPropagationHeightOffset = 3`
  ([por/porpackage.go L19](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L19)).
  `shouldAddSigChainToCache` admits a candidate only when its vote height
  lies between `currentHeight + 3` and `currentHeight + SigChainMiningHeightOffset`,
  and only if its penalized hash beats the current heap tail
  ([por/porserver.go L371-389](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L371-L389)).
- Mining selection. `GetMiningSigChainTxnHash` returns the first heap
  candidate still present in `sigChainTxnCache`, skipping chains whose
  objection count reaches `MaxNextHopChoice` for one skipped hop
  ([por/porserver.go L263-320](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L263-L320)).
- Winner selection. `GetNextMiningSigChainTxnHash(height)` returns `GENESIS_SIGNER` first when `height < NumGenesisBlocks`; otherwise it calls `por.GetPorServer().GetMiningSigChainTxnHash(height + 1)`; an empty result maps to `BLOCK_SIGNER` and a non-empty result to `TXN_SIGNER` with that hash ([chain/blockvalidator.go L317-L337](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/chain/blockvalidator.go#L317-L337)). Selection of a winner is not yet inclusion in a block.
- Proposal. `proposeBlock` gets `winnerHash, winnerType` from `chain.GetNextMiningSigChainTxnHash(height)` and passes them to `consensus.mining.BuildBlock(ctx, height, consensus.localNode.GetChordID(), winnerHash, winnerType)` ([consensus/proposing.go L99-L108](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/consensus/proposing.go#L99-L108)). Passing a winner to `BuildBlock` is proposal construction in these lines, not acceptance or finality.
- Inclusion in the builder list. In `chain/mining.go`, when `winnerType == pb.WinnerType_TXN_SIGNER` and the transaction is not already in the store, the code fetches `por.GetPorServer().GetSigChainTxn(winnerHash)`, appends it to `txnList` and `txnHashList`, and counts its size and count ([chain/mining.go L71-L82](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/chain/mining.go#L71-L82)). Inclusion in that builder list is still not finality.
- Penalty. `SignatureHashWithPenalty` shifts the hash left by counts from
  recent-miner and skip-miner sets when those configs are on
  ([por/sigchain.go L191-236](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L191-L236)).
  The sets are built by walking block headers through the store and are
  cached in `por/minercache.go`
  ([por/minercache.go L27-113](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/minercache.go#L27-L113)).

None of these steps is a signature check. A chain that passes every
signature and ID check can still miss the window, lose the heap race,
carry a penalty, or be skipped under objections. Conversely, the window
and penalty code never upgrades an invalid chain to valid.

## Testable separation

Each row is falsifiable against the cited functions:

1. Light is not full. A chain passing meta and path alone must still be
   able to fail `VerifySigChainSignatures` or `VerifyID`.
   Source: [por/sigchain.go L18-20](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L18-L20),
   [por/porserver.go L426-431](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L426-L431)).
2. Identity is not signature. `VerifyID` reads predecessor keys from the
   chain and IDs from the store; it never verifies a signature.
   Source: [por/porserver.go L392-410](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L392-L410).
3. Validity is not admission. `NewPorPackage` constructs and lightly
   verifies a package; `shouldAddSigChainToCache` can still refuse it on
   height or hash rank. Source:
   [por/porpackage.go L57-112](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L57-L112),
   [por/porserver.go L371-389](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L371-L389).
4. Admission is not selection, and selection is not inclusion. `GetMiningSigChainTxnHash` returning a hash, with objection-invalidated entries skipped there, is selection ([por/porserver.go L263-320](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L263-L320)); inclusion additionally requires winner selection ([chain/blockvalidator.go L317-L337](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/chain/blockvalidator.go#L317-L337)), proposal passing the winner to `BuildBlock` ([consensus/proposing.go L99-L108](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/consensus/proposing.go#L99-L108)), and the mining.go append to the builder list ([chain/mining.go L71-L81](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/chain/mining.go#L71-L81)). Proposal and builder-list inclusion are not finality.
5. Penalty is not invalidity. `SignatureHashWithPenalty` returns a shifted
   hash for ordering; it returns `sc.SignatureHash(height, leftShiftBit)` and
   can propagate errors from parsing, store lookups, and
   GetRecentMiner/GetSkipMiner. Source:
   [por/sigchain.go L191-238](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L191-L238).

## Classification

### Reusable concept (transport-independent idea)

- Hop-local commitment before later reveal: hash the element during
  transit, sign or hash it only at backtracking
  ([por/porserver.go L219-236](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L219-L236),
  [por/porserver.go L641-654](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L641-L654)).
- Split checks by cost and kind: structural and path checks separate from
  signature checks, and both separate from store-backed identity lookup
  ([por/sigchain.go L18-20](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L18-L20)).
- Anchor-dependent sampling material: a VRF and proof per interior hop
  bound to `block_hash` ([por/sigchain.go L120-143](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L120-L143)).
  The README states that a small fixed portion of packets is randomly
  selected as proof ([README.md L42-45](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/README.md#L42-L45)).
  The pinned code cited here does not establish sampling probability or selection mechanics; the README sentence is a design-source assertion only.
- Evidence production separate from later selection, proposal, and inclusion: caches hold the
  chain while a window, heap, and penalty policy decide candidacy
  ([por/porserver.go L46-61](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L46-L61)).

### NKN-specific evidence form

- Explicit ordered path with source and destination IDs and keys in the
  wire format ([pb/sigchain.proto L22-30](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/pb/sigchain.proto#L22-L30)).
- Chord finger-table path validity for the checked hops only; the loop excludes the final node-to-node hop ([por/sigchain.go L152-188](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L152-L188)).
- `mining` flags on elements, required somewhere in the chain and
  forbidden at both ends ([por/sigchain.go L58-88](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L58-L88),
  [por/porpackage.go L81-82](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porpackage.go#L81-L82)).
- Height-gated HASH versus SIGNATURE algorithm choice
  ([por/porserver.go L211-216](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L211-L216)).

### Policy state (not validity)

- Cache admission window and heap rank ([por/porserver.go L371-389](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L371-L389)).
- Objection counting and skipping at selection time
  ([por/porserver.go L263-320](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L263-L320)).
- Recent-miner and skip-miner penalties that shift `sigHash` for ordering
  ([por/sigchain.go L191-236](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/sigchain.go#L191-L236)).

## State owners in source

`PorServer` owns the caches: transaction, signature-hash and short-hash
caches, element cache, source-segment cache, VRF cache, finalized-block
cache, mining package heap, destination element cache, and objection
cache ([por/porserver.go L46-61](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L46-L61)),
initialized in `NewPorServer`
([por/porserver.go L140-155](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L140-L155)).
Two package-level seams supply external state: `store`
(height, header, sigchain, and ID lookups)
([por/porserver.go L63-71](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L63-L71))
and `localNode` (objection verification by the local node)
([por/porserver.go L73-78](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/porserver.go#L73-L78)).
Miner penalty history lives in the recent-miner and skip-miner caches in
`por/minercache.go` ([por/minercache.go L9-25](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/por/minercache.go#L9-L25)).

## Limits of the cited sources

These sources do not establish packet sampling probability or mechanics: the README asserts only that a small fixed portion of packets is randomly selected as proof ([README.md L42-45](https://github.com/nknorg/nkn/blob/6ff0fd160d2da341c5c329bea3e971f1c36c1ac5/README.md#L42-L45)). Session amortization is described in NKN design documentation as a session formed to avoid signing every packet ([NKN Proof of Relay design](https://docs.nkn.org/docs/proof-of-relay)); the pinned code ranges cited here do not establish that design description, and it is attributed to that design source only. Also not shown here: generated `pb` constructors and hash functions, cryptographic and VRF implementations, the store backing behind `store`, block acceptance or finality beyond the builder-list inclusion cited above, or reward payout. No claim about demand, eligibility, payout, or chain finality can be derived from a signature in these files, and none is made here.
