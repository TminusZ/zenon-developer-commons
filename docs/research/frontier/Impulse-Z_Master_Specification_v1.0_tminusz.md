# Impulse-Z — Master Specification v1.0

**Document:** ZDC-SPEC-IMPULSEZ-001  
**Author:** TminusZ (community proposal; AI-assisted drafting and verification)  
**Date:** 2026-12-03 (accepted v0.2 baseline; freeze following ZDC-IZ-HR-002) | **Status:** FROZEN ENGINEERING BASELINE — NOT APPROVED FOR IMPLEMENTATION, DEPLOYMENT OR ACTIVATION  
**Repository:** Zenon Developer Commons / Frontier / DAG Engineering / Impulse-Z  
**Targets:** [go-zenon-v1](https://github.com/0x3639/go-zenon-v1), [zenon-rs](https://github.com/0x3639/zenon-rs)  
**Prior proposal:** [DeeZ's Zenon Consensus Upgrade / Momentum-Mahi](https://0x3639.com/zenon-consensus-upgrade/) ([v4 pinned proposal](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd)).

## 1. Executive overview, architectural thesis and explicit non-claims

Impulse-Z separates transport, ordering, execution, historical custody and independent verification. This document specifies a gated engineering target, not a declaration that its composition is correct. Q1 is the first build; Q2 is the designated candidate for qualification, not a selected production protocol. The target is sovereign residential verification, not maximum aggregate TPS. Consensus orders; native execution computes; external executors remain independent; settlement anchors. Account chains remain independently authorized; a Momentum remains the canonical public ledger boundary. No relay, archive or indexer obtains consensus or execution authority.

| Phase | Normative profile | Activation boundary |
|---|---|---|
| Q1 | P0 unchanged native Momentum, aggregate node shaping, D1 transport plus D0 bypass, H1/H0 archives | Transport-only parity; no consensus, admission-validity, fee, finality or wire-hash changes to P0 |
| Q2 | Corrected pure partially synchronous Mysticeti-C, compact dense codec, bounded single-shot recovery, deterministic MomentumVM, R5 default archive experiment and R6 challenger | Q1 evidence accepted; native source rule and weighted/composition proofs; physical, domain, migration and owner gates; separate authorized spork |

Q0 (optimized native D0, H0) remains the truth oracle. The Volume III Q2 register originally prioritized R6 as a challenger and Q9/R5 as operational fallback. This document intentionally chooses R5 as the default archival *qualification baseline* per its charter; no historical paper is amended and R6 remains a mandatory challenger. No storage service becomes a consensus-critical availability oracle merely by receiving that designation.

**MUST NOT:** introduce a BLS threshold coin, DKG, continuous randomized hybrid leader schedule, irreversible account-chain FastPath, privileged Sentinel admission, Bitcoin custody design, compulsory external execution, or implied asynchronous liveness under persistent targeted leader delay. The Lifefin-inspired recovery architecture is a single-shot, coin-free partially synchronous subset agreement (PS-SA) for the existing ordering path, not a competing continuous ledger. FIN is excluded from the normative Q2 profile. PS-SA is a proposed PBFT-style adaptation, not a proved substitution for Lifefin ACS. Q2 remains blocked until the native transition, external validity, agreement, post-GST termination and resource composition proofs pass (§5). A 4 Hz internal *target* is neither a 250 ms consensus guarantee nor a public Momentum cadence. No benchmark, deployed security or mainnet readiness claim is made.

### 1.1 Normative language and evidence ledger

MUST/MUST NOT are requirements for this proposal. SHOULD is an explicit preference with a documented exception. A rule labelled **PROOF GATE** is a required interface/invariant for an unqualified mechanism, not a proved algorithm. **SOURCE** denotes an inspected source or inherited pinned source audit (distinguish below); **MODEL** denotes arithmetic under specified assumptions; **RUN** denotes executed local arithmetic/fixture only; **NOT RUN** denotes no empirical qualification. An unavailable proof, source or fixture is OPEN, not a PASS or empirical FAIL. A deployment manifest MUST contain all concrete limits and exact code, proof and schema versions; placeholders cannot activate a network. Release approval is outside the authority of this document.

### 1.2 Module boundaries and ownership

| Module | Authority / inputs | Outputs | Forbidden |
|---|---|---|---|
| P0 / Q2 ordering | Active authenticated Pillar committee, exact source admissibility | Native decided prefix | Local delivery-time ordering, worker-authorized commits |
| D1 | Authenticated byte objects and bounded transport tickets | Bytes, delivery telemetry | Vote, finalize, assign_input, authorize_release |
| MomentumVM | Canonical order + parent validation state | Effects, receipts, rejected items, executed roots | Early balance promises, speculative external settlement |
| R5/R6 | Executed immutable object manifest, independent custody assignment | Custody, repair, read evidence | Substituting custody ACKs for native possession |
| H1/H0 | Content-addressed data; independently authenticated trust base | Verified native history | Trusted locator, hidden checkpoint assumptions |
| Zeno/ZVM | Versioned public canonical context and finalized assignments/envelopes | Independently derived domain outputs | Forced L1 execution, altered source identities |

## 2. System model, weights and cryptography

### 2.1 Fault and timing model

Authenticated channels; signatures unforgeable for the active cryptographic horizon; arbitrary pre-GST delay/reordering/duplication and Byzantine equivocation; after unknown GST correct-to-correct messages within an eventually sufficient bound under explicitly provisioned fair service. Safety must hold regardless of GST within the declared corruption model. Liveness is conditional on eventual delivery, available honest quorum, bounded eligible load and a qualified recovery primitive. Adaptive/mobile corruption across epochs is not inferred from a static per-epoch theorem; WP3 must state corruption timing, key erasure, retained historical key compromises and handoff assumptions. Treat administrative/provider faults separately from stake and coding-slot faults. A full-Pillar count is not proof of independent ownership. Record shared ASN, location, keys, operator, financial and software domains. No independent-failure multiplication without evidence.

Freeze active weights from the authenticated parent state and epoch transition, never from local telemetry. Define `W=sum(w_i)`, positive integers, `Q=floor(2W/3)+1`, `Fmax=floor((W-1)/3)`. Admit a quorum iff distinct eligible identities supporting the *same subject and context* reach Q. Quorum intersection weight >=2Q-W>Fmax. This proves only honest intersection, not the source voting/locking lemma. Count each author once within each predicate, never union support for competing digests. Retain signed equivocations as separate hashes; apply the source's exact ordered-reference support rule. Distinct storage indices and honest recoverable rank require separate proofs. All arithmetic checked in unsigned 128-bit or arbitrary precision; reject zero weight, overflow and duplicate keys. Thresholds compare integers (`3*s > 2*W`, `3*b < W`) without float. W <= 2^64-1; exact products wider than u64.

| Regime | N | top decile | Exact two-tier diagnostic weight (high, low, total) | Q | Minimum quorum identities | Minimum honest identities in a quorum under strict <1/3 fault weight |
|---|---:|---:|---|---:|---:|---:|
| A | 100 | 40% | 6,1,150 | 101 | 51 | 9 |
| C | 200 | 25% | 3,1,240 | 161 | 121 | 42 |
| B | 400 | 25% | 3,1,480 | 321 | 241 | 82 |

RUN: exact two-tier enumeration, Appendix A. These are fixtures, not live distributions; test actual stake snapshots and uneven distributions too. Source-native equal-weight controls MUST use n=3f+1 (e.g. 4,7,100,199/202,400); 200 is a weighted physical regime, not an n=3f+1 fixture. No weighted activation by changing a loop count to weight. Prove every source threshold, support, round-advance, leader, negative evidence, ACS/RBC and reconfiguration lemma in the chosen model or keep it inactive.

### 2.2 Deterministic leader schedule (proposed weighted adapter)

Replace floating-point stake sampling in upstream Mysticeti `committee.rs`/corresponding Go/Rust adapter. `CommitteeManifest = (network,epoch,activation_anchor,sorted[identity,verify_key,weight],schedule_version,crypto_suite)`; sorting lexicographic unsigned canonical identity bytes; index u16, no mutable map iteration. Hash the canonical manifest. Select a deterministic stake-proportional leader: SHA-256 of ASCII `IZ/leader/v1` (literal 12 bytes, no NUL or length prefix; exception to §2.4 H helper) || manifest hash:32B || epoch:u64be || round:u64be || leader_slot:u16be || counter:u32be, starting counter=0; read unsigned big-endian 256-bit x, reject x >= floor(2^256/W)*W, select x mod W in prefix sums (first cumulative sum > result). Increment u32 counter; exhaustion is deterministic configuration failure, never alternate local selection. This is a public predictable schedule, not secret randomness; genesis/epoch seed must be fixed by certified parent context, not manipulable local entropy. Weighted scheduling alone does not guarantee bounded honest leader opportunities: WP3 MUST prove the required fairness property or qualify a deterministic weighted rotation with explicit version change. Source-native equal-weight leader schedule remains unchanged in controls. Pin number of leaders, pipelining, timeout and slot mapping in config; no switching by local mode. A deterministic hash schedule does not introduce a consensus coin.

### 2.3 Cryptographic horizons

Horizon C: Ed25519 signatures, 32-byte hashes, pinned native account authorization, source-native authenticated messages and domain-separated signed commitments. Use existing audited libraries; verify canonical public keys/signatures, reject invalid encodings, bind message type, network, version, committee hash, epoch and subject. Do not alter legacy hash preimages. Horizon Q: ML-DSA-44/65 or SLH-DSA selected via registered algorithm IDs, length-prefixed keys/signatures and explicit parameters; no transparent substitution inside C codec. Q includes history, activation, custody, proof soundness and transport authentication; classical KZG/pairings and Ed25519 cannot alone qualify Q. Establish independently authenticated checkpoint / weak-subjectivity or external anchor policy and migration before CRQC; cannot retroactively secure compromised historical keys. Q load is separately lowered under same hardware gates. No threshold BLS, DKG or presumed PQ aggregation. FIPS 204 signature lengths 2,420/3,309 B alone imply 77.44/105.888 Mbps raw per full copy at 4,000 blocks/s; Appendix A. SLH-DSA parameters and signature bytes must be pinned (no generic size claim).

### 2.4 Shared encoding, versioning, fault handling

New protocol namespace `iz/1`; legacy encodings frozen. All new integers unsigned fixed-width big-endian unless noted. `H(tag,fields)` = SHA-256 of u16 byte length of ASCII tag || tag || canonical field bytes, with explicit counts/lengths for variable fields. Digests 32 B, identity indexes u16, epoch/round/ordinal/length u64, u32 counts, u8 enum. Canonical parser rejects unknown mandatory flags, duplicate keys, out-of-range index, invalid length, trailing bytes and noncanonical serialization; checked arithmetic prior to allocation. Message envelope `network:u32, major:u16, type:u16, epoch:u64, request_id:32B, body_len:u32, body, auth_scheme:u16, auth_len:u16, auth`; signature over domain-separated envelope without auth, except transport-only session authentication explicitly bound to request (not transferable evidence). Profile and manifest hash in every authoritative body. Large objects segmented; config sets max frame, object, chunk and concurrency. Authenticated peers cannot bypass caps. `INVALID` permanent objective rejection, `MISSING` retriable dependency, `BUSY` local pre-admission refusal, `UNSUPPORTED` negotiation failure, `CONFLICT` authenticated incompatible evidence (freeze implicated authority domain and retain evidence). A local resource refusal MUST NOT become a canonical rejection. Idempotence by semantic object or request ID + body digest; same ID different body rejected. All consensus signatures/locks and authorization of deletion durably journaled before transmission/effect. Log invalid evidence under bounded caps; no unbounded tombstones.

## 3. Q1 — P0 hardening, independent Sentinel transport and archives

### 3.1 Exact patch surfaces

Inherited static source audit [R1 RFC-03 §2; reconciliation appendix] pinned `go-zenon-v1` archive comment `124b4ced598e39431c4238c963b331a33f3d1d06`, archive SHA-256 `ae684cc62d04339297a41a445469b4b51f2df6a121143aec023dd9593be6ec4e`. `internal/protocol/budget.go` allowed 16 MiB/s (134.217728 Mbps) per-peer reply bytes and a 64 MiB burst; `manager.go` charges lookup before construction but reply bytes after construction. These facts are inherited from the inspected archive, not a fresh source re-audit. WP0 MUST reopen exact Go and Rust paths and trace all endpoints, including push, RPC, snapshots, proofs and reconnects. No fabricated code diff.

Replace reply-byte allowances as primary protection with one node-wide shaper under a kernel/interface ceiling 25 Mbps egress and 100 Mbps ingress (all physical interfaces combined), control <=15 Mbps each direction within those totals. Keep per-peer lookup, quarantine and fairness caps as subordinate limits. `budget.go` MUST expose a concurrency-safe root credit allocator; `manager.go` MUST reserve worst-case serialized reply length, framing allowance and working memory before any response allocation or expensive materialization. Count size via bounded metadata/iterator or reserve maximum chunk, never full-response allocation to discover size. Object sizes untrusted until verified; unknown size streams capped chunks. All writes, framing/retransmission and bytes of aborted sends charged at interface, never double-refund unused reservations. Enforce aggregate limits across reconnects/processes via shared root or OS qdisc; a per-connection token bucket cannot satisfy this.

Proposed initial laboratory class settings (not measured) apply to a **payload-consuming, zero routine relay Pillar in Normal mode**, not to a full-copy outgoing relay profile. Root TX 25, RX 100 Mbps; a shared parent control bucket <=15 Mbps per direction spans every control-labelled Class 0/1/2 packet, not per-peer or per-class allowances. Class 0 control-recovery floor 2, ceiling 6 Mbps; Class 0 payload-repair floor 2, ceiling 5; Class 1 control floor 3, ceiling 9; Class 1 D0 payload and Class 2 ordinary payload share remaining root service under explicit nonzero bypass fairness within available payload capacity. Floors are simultaneous guaranteed service for eligible backlogged work, not additional capacity; configured floors total 7 Mbps, leaving only 18 Mbps guaranteed residual for ordinary payload before any higher usage. Control children 6+9=15; payload-repair ceiling 5 is **not control**. Every packet is classified by actual function: payload (including D0/repair) or control (including request/proof/header/map). Mixed-purpose frame charge conservative control or split into separately metered frames. Reserve root and applicable control/child credits atomically before sending; no alternate socket bypass. RX limits rely on actual upstream policing, not local ability to stop remote traffic. Zero relay means no routine onward full-stream copy; origination, D0, repair, control, archive traffic remain charged. If a full outgoing mixed stream is required (19.7616 Mbps), the simultaneous-floor profile is infeasible (19.7616 >18), regardless of lending. A 1-copy role is a separate reduced-rate test profile; do not relax floors or cap. Degraded mode uses §3.3's admitted-rate limit. Ingress scheduling cannot prevent adversarial Internet saturation; apply upstream policing/shaped testbed and report availability assumption. Set maximum root burst at 100 ms capacity (312,500 B TX, 1,250,000 B RX); use paced packet transmission. Gate WP1 uses sliding 1 s and 60 s windows with exact 25/15 Mbps TX caps (including framing, all interfaces; packet scheduling must reserve against the sliding window, not rely on a token bucket with extra burst). RX corresponding 100/15 caps in controlled ingress. Token buckets alone permit cap+burst; the 100 ms burst is a subordinate queue/credit limit, not an exception to the hard windows. Enforce CPU/memory reservations with separate bounded queues and weighted deficit scheduling; unused floors lend only revocably. Initial parameters must be re-frozen if native traffic cannot fit. No control starvation by payload or single authenticated identity.

`RequestBudget` state: `New -> Authenticated -> Reserved -> Streaming -> Settled` or `Rejected/Cancelled -> Settled`. Atomically reserve `(work_units,mem_bytes,wire_upper_bound,queue_slot)` against root/class/peer/object limits. Release unused memory only after worker stops; account actual bytes sent exactly once; never refund bytes already on wire; refund unspent reservations once by request ID. On timeout/cancel close producer, settle actual bytes and free memory; crash clears transport session, reconciles root counters conservatively, does not touch canonical credit. Per-peer request IDs and active caps survive reconnect within bounded epoch/session window. Require limits for preauth socket count, handshake/verify work, frame/chunk length and lookup misses; dedup by `(type,epoch,object,range)`; isolate Class 0 consensus evidence from payload reconstruction. If queue full, return BUSY within tiny response budget or close. No peer quota leaks by cancellation race. WP1 test max-size concurrent requests, reconnect cycling, multi-transport bypass, post-allocation peak, misclassified traffic and starvation; compare P0 hashes/receipts/Plasma unchanged.

### 3.2 D1 sidecar contract

D1 is a separate least-privilege process with its own bounded queues/disk/keys; it receives no Pillar signing key, execution database writer or consensus RPC. Authenticated local IPC uses §2.4 framing; access roles authorize transport only. Request bodies (all variable lengths explicit; `id`,`digest` 32 B):

| Operation | Fields | Result / semantics |
|---|---|---|
| reserve | owner_index:u16, session_nonce:u64, ticket_id, digest, byte_cap:u64, service_class:u8, expiry_local_ms:u64 | `OK(ticket,remaining)` or BUSY; local transport capacity only, monotonic expiry, no canonical availability promise |
| release | ticket_id, owner_nonce:u64, reason:u8 | idempotent terminal cancellation of **local** unused quota; cannot release certified or canonical storage |
| submit | ticket_id, object_type:u16, digest, total_len:u64, offset:u64, chunk_len:u32, chunk, route_hint:u16 | chunk receipt or MISSING/BUSY; verify digest upon completion, authenticate native bytes at consuming Pillar |
| retrieve | digest, object_type:u16, offset:u64, length:u32, request_nonce:u64 | bounded bytes, digest/range proof where applicable, or MISSING/BUSY; no truth claim |
| telemetry | cursor:u64, window_ms:u32 | class/direction bytes, drops, retries, queue occupancy, utilization, route skew; unsigned local reports or authenticated provenance, not consensus inputs |

Ticket ID binds owner, session, digest, byte limit and nonce. `Allocated -> Receiving -> Verified -> Forwarding -> Complete` or `Cancelled/Expired`; only verified chunks/object commitments forwarded, cap partial object staging and concurrent chunks, reject conflicting overlaps, coalesce requests, account disk/temp bytes. Recovery after restart reconstructs local tickets or cancels them; already canonical obligations are tracked by native retention journal, not D1 ticket lifetime. Source native validation determines whether to admit/acknowledge/reference a block. No receipt is an availability certificate for a changed native rule. Release forbids deletion of any sole copy still subject to an authorized native/archival obligation; local redundant transport cache can be evicted subject to independently proven alternative. D1 can be bypassed, upgraded or removed without fork. Explicitly forbidden entrypoints: `vote`, `finalize`, `assign_input`, `authorize_release`, `execute_external`.

Cordial useful-push: maintain bounded peer inventory `(digest,range,expiry)` and outstanding requests; on verified object, forward to peers advertising need or with authenticated source-native dependency, suppress duplicate sends within inventory budget, reserve credits per route first. Hints untrusted; missing hints cannot prevent D0, pull or native broadcast. Do not infer possession from gossip advertisement. Recover from false inventory by bounded alternate pull and source validation. Limit fanout, retries and invalid proof work per identity and object; rotate routes deterministically from request ID among independently reachable peers, not as a consensus decision. Log actual reused versus distinct transfers. Source Starfish useful-push is an inspiration, not an inherited broadcast proof.

### 3.3 D0 and degraded service

D0 direct user-to-Pillar authenticated native submission always available, independently rate-limited against spam. Reserve 5–10% of eligible proposer payload quota (initial 10%, 5% sensitivity) for D0; unused quota borrowed after bounded service interval with immediate restoration next interval. Measure eligible honest bypass inclusion, not merely RPC acceptance. P0 unchanged validity: quota is local proposer policy, not a new consensus filter. For Q2 freeze fairness/admission rule and prove no exclusive worker; never invent proof of inclusion. Users retry distinct operator/provider routes, obtain native finality receipts independently, not rely on D1 ACK.

`Normal -> Degraded` locally on failed transport service (proposed three consecutive 10 s service windows below 90% admitted delivery, or no reachable route); `Degraded -> Normal` after three healthy windows, backlog below low watermark, verified routes and outstanding recovery reserved. `Normal/Degraded -> Recovery` on ordered payload unavailable or protected retention near cap; stop new normal intake; `Recovery -> Degraded/Normal` only after outstanding canonical dependencies serviced and bounded headroom restored. These transport flags are LOCAL and MUST NOT change native consensus validity, commit rule or epoch. Q2 canonical admission/credit state remains separate (§5). P0 cannot promise all future orders pause; Q1 MUST preserve existing consensus rights and fail scoped service qualification if native obligations exceed safe capacity.

Degraded tree: construct deterministic route plan for object digest and epoch over ordered reachable eligible Pillars, root = native origin, max child degree d=4 or 8. For test fixture permute roster by H("IZ/route",digest||identity), put origin first, heap parent floor((i-1)/d); bind plan digest and fanout in authenticated routing header `(object_digest,plan_digest,origin_index,hop:u16,attempt:u16)`. Actual peer health not canonical. Each node independently validates payload, forwards to at most d children per attempt under Class 2 cap. On miss, child requests from alternative root/parent/authorized peers with bounded retries, dedup and Class 0 eligibility for already accepted dependencies; never permanently assign honest subgroup behind malicious parent. No unbounded full broadcast fallback: throttle new work, reserve repairs, fail closed on unavailable required data. Fault tests include adversary on all primary tree parents, correlated loss and balanced/unbalanced origins. Tree gives a conditional per-node egress bound only when retries and overhead budgeted; it is not reliable broadcast by itself. At 25 native pay/s, one framed stream 0.1587 Mbps; d=4/8 costs 0.6348/1.2696 Mbps on an interior node before retries; full mixed stream d=4/8 would exceed 25 Mbps. With 17 Mbps reserved (15 control + 2 other), 8 Mbps remains; payload-only maxima ~315/158 native pay/s at d=4/8, not a promise. Initial degraded qualification at 25 pay/s native, 100 stretch, both measured under loss. If required delivery cannot fit, reduce admission or fail; never skip prior ordered bytes. Relay-only outages do not trigger consensus spork.

### 3.4 H1/H0 in Q1

H1 mirror stores immutable canonical records, not a new authoritative state. `ManifestV1 = (network,epoch,first_height,last_height,prev_manifest_hash,record_count,byte_len,record_root,dependency_root,schema_id,canonical_end_hash)`; records length-prefixed with source native bytes, witnesses, consensus/authority evidence, assignments/contexts and required replay dependencies. Content IDs domain-separated from records; chunk `(manifest_digest,index,offset,len,hash,proof)`; exact manifest and range binding. State `Building -> Sealed -> Mirrored -> IndependentlyVerified`; failed/partial mirrors remain untrusted, no sole-copy deletion. 10–60 s segments tested; public finality determines sealed range, not local wall-clock arrival. Canonical boundaries by authenticated timestamps/heights and deterministic rule; legacy reorg-capable suffix provisional and reorg replaces only unsealed data. P0 finality semantics unchanged. H0 obtains manifest and bytes from multiple untrusted locators, verifies historical authority/anchor and complete native replay; cache/index cannot authorize canonicality. Verify range continuity, completeness, no overlap/gap, correct previous hash, replay root/effects and domain outputs. On missing/corrupt chunks retry distinct locators within bounded memory, report unavailable and never substitute data. No H1 mirror proof changes pruning rights; preserve native required history. Historical key compromise and bootstrap trust explicit §6; no “trustless from genesis” claim by checksum alone.

## 4. Q2 — corrected Compact Mysticeti and wire semantics

### 4.1 Source-native order before optimization

Pin Mysticeti-C paper arXiv:2310.14821v6; upstream repository source snapshot `faf62c20bf0ea03d4a6b85e458487c52c6c43bad` inherited Volume II (not a certified corrected implementation); LiDO-DAG IEEE S&P 2026 Algorithm 4 and artifact [S2]. Equal-weight n=3f+1 controls execute exact source guards and reference-order vote traversal. Implement source-native signed full vertex first, with uncompressed ordered references; then compare compact codec semantic equivalence; then corrected round-jump; then weighted adaptation and PS-SA recovery composition in separate ablations. The selected final profile includes all gates; no theorem inheritance from a syntactically similar engine. Commit/source mapping MUST be executable (WP0/3/4). Source control remains native even if over budget.

`VertexState: Received -> Authenticated -> PendingParents -> Valid -> Admissible -> Ordered -> Executed -> Durable`, or objectively Invalid. Pending may return to fetch after restart. Authentication verifies signature against exact semantic commitment; no vote/reference while required source parents or native possession predicates incomplete. Distinct versions `(epoch,round,author,digest)` stored within bounded admission; no first-seen choice overriding source vote traversal. For each normal vertex round r, parents from r-1 satisfy source distinct-author threshold (2f+1 control, Q weighted only after proof); validate self/weak edges, acyclicity and source-specific rules. Do not substitute archived shards for required full data. Transition vertex after PS-SA is special source type; not compressed as ordinary previous-round bitmap. Initial/root vertices explicit. Normal header signature verified before expensive dependency retrieval where possible; root binds parent mapping, then full semantic checks. Validity does not depend on arrival time, local clock, memory, relay choice or observed extra equivocation beyond source-defined evidence.

### 4.2 Header layout and canonical mapping

Proposed C-horizon 160-byte HeaderBase: `network:u32, epoch:u64, round:u64, authority_index:u16, semantic_version:u16, timestamp:u64, payload_root:32B, committee_hash:32B, signature:64B`. Fixed prefix 96 B. Timestamp source semantics remain a source gate; local time cannot permanently invalidate a vertex. Normal `COMPACT` body: `ParentBitmap[ceil(N/8)]`, `OrderedParentRoot:32B`, `WeakLinkSidecar` (source-ordered 32B digests); outer fields `encoding:u8, bitmap_len:u16, weak_count:u16, payload_len:u32, order_mode:u8, map_count:u16`. Counts, transport framing and optional map evidence are excluded from the original 160+bitmap+root+32w model. Counts are bounded before allocation; no nonzero padding. Bitmap represents distinct authorities, not multiplicities or preference. Bits use MSB-first (`index i -> byte i//8, bit 7-i%8`).

`OrderedParentRoot=H("IZ/parents/v2",count:u16 || source_ordered ParentEntry[])`, `ParentEntry=(authority_index:u16,parent_digest:32B)`. Strong parent round r-1 implied. Unlike v0.1, **never sort by authority to define semantics**. `WeakRoot=H("IZ/weak/v2",count:u16||source_ordered weak digests)`; `ReferenceOrderRoot` binds the complete source traversal list if strong/weak interleaving matters (see below). `VertexID=H("IZ/vertex/v2",96-byte prefix || OrderedParentRoot || WeakRoot || ReferenceOrderRoot)`; signature authenticates that identity. This is a proposed new semantic version, not the source vertex preimage. Distinct valid transport representations have the same ID. The source adapter MUST decode the original sequence including repeated author versions (only if source permits), and apply the exact native conceptual vote. Identical duplicate references are invalid if the source forbids them; no additional weight from duplicate authors. Source-native controls remain unchanged. No evidence of equivalence until WP0/3/4.

Two compact modes:

* `order_mode=0` (regular): one strong version per author, exact source list happens to be increasing index, and weak order follows the pinned source composition convention. No ordering change to attain compression. ReferenceOrderRoot derived from reconstructed source sequence without extra broadcast bytes. `map_count=popcount(bitmap)`.
* `order_mode=1` (ordered exception): broadcast only bounded header and weak sidecar plus `ReferenceOrderRoot:32B`, with exact `map_count` and optional small `order_hint` (u16 length + sequence of u16 authority indices if within signed profile size; hints are untrusted). No mandatory full mapping broadcast. Secondary equivocation digests are carried as **strong** references in authenticated unicast ordered map, not relabelled weak. `MAP_REPLY` contains `vertexID:32B, OrderedParentRoot:32B, strong_count:u16, ParentEntry[], weak_count:u16, weak_digest[], ref_count:u16, ref_order[]`, where ref_order entry `(kind:u8,position:u16)` points to the appropriate strong or weak list. Require every list entry used exactly once, kind in {0,1}, count consistent, and source-permitted ordering. `ReferenceOrderRoot=H("IZ/reforder/v2",ref_count:u16||ref_order[])`. If pinned source represents refs in a different way, map exact native traversal, not an invented concatenation. Mode 0 derives the same commitment scheme. If source permits an additional parent version, count it as an entry, not a new bitmap bit; bitmap equals union of authors. Explicit mapping max entries M and max weak Wk set by source conformance, measured resource profile and proof; cannot reject necessary source-valid evidence merely to achieve savings. If the bounded profile cannot preserve source semantics, Q2 fails.

Decode: authenticate context and signature against commitments (for regular mode derive ReferenceOrderRoot from counts and canonical index convention); bound frame, counts and threshold by distinct-author bitmap. Tentatively reconstruct regular map only if unique local candidate per bit, verify all commitments, source order and required history. Any ambiguous version, missing data, root mismatch or ordered exception without authenticated map -> `PendingParents`; request `GET_MAP=(vertexID,root,ref_order_root,nonce)` and missing vertex by exact digest. Never guess equivocation branches or treat incomplete data as invalid. Verify reply commitments, bitmap union, ordering, exact vertices, source causal/availability predicates before `Admissible`. A nonmatching or oversized response is rejected as a response, not proof that the vertex is invalid. Persist commitments and maps while obligations remain; restart recovers exact sequence. Weak link order remains source-native. Initial/transition vertices use separately bounded typed history manifests with explicit references on demand. The regular model remains a lower-complexity case, not a guarantee of typical traffic.

### 4.3 Miss recovery and bounded explicit mapping

No broadcast `EXPLICIT` mode is permitted in Q2. Source-native full-vertex controls may use their own wire format in isolated tests. An authenticated peer's miss count cannot change another Pillar's broadcast representation. `Compact -> MapNeeded -> MapVerified -> HistoryNeeded -> Admissible` is per object. A request-rate state `Normal -> MissPressure -> Probe` is local per peer: three consecutive 256-map windows >=10% unresolved or protected queue >75% enter MissPressure; at most 1,024 subsequent requests with prioritized, deduplicated exact-map pulls, then 256-request probe; exit below 2% and queue <25%, otherwise repeat. Counters saturate; no forced eager push to peers. Mode changes do not alter source validity, votes, identity or canonical order.

All explicit map/digest data is unicast requested `MAP_REPLY` or chunked history response inside Class 0 recovery, metered against 2 Mbps service floor / 6 Mbps ceiling for control, 15 Mbps shared control parent and 25 Mbps root. No unlimited retries, fanout, or exception broadcast. Reserve response length before allocation. Initial diagnostic caps 256 pending map requests/peer, 4,096 globally, one fetch/digest/peer; ordinary one-version N400 entries 13,600 B plus fields; ordered exception may be larger, use manifest max bytes, bounded chunks and exact counts. Keep a fair protected queue for honest dependencies; coalesce across peers, request alternate holder after timeout, maintain durable obligations rather than drop ordered data. If full maps saturate service, stop new optional payload admission, and apply only source-proved pacing/recovery to vertex creation (never suppress a mandatory backfill or invent a skip). If safety/liveness cannot coexist with caps, profile fails and activation stays blocked. Retry budget controls rate, never declares canonical absence. Recovery/source-required retention remains separate from ordinary requests.

EC04 strengthened: n=100/199/400 equal-weight and weighted A/C/B separately, <=20% Byzantine *identities* only where faulty weight <1/3, 15% delayed parent arrivals, competing author versions and cross-view ordering; run targeted withholding at honest ingress. Assert exact full source-sequence parity, vote/decision parity, no forced broadcast full maps, no cap violation (sliding 1s/60s control/root), recovery after GST when admitted work fits protected service; no physical test executed. One delayed parent per map is a plausible miss trigger, not proof of an exploitable deployed DoS. Additional map/sidecar bytes and CPU measured, not hidden in the compact arithmetic.

### 4.4 LiDO-DAG–corrected decision/round engine

Source control implements exact `DirectDecide`, `IndirectDecide`, `Vote/Support` traversal and slot schedule. For standard Mysticeti shape, direct commit of leader r requires quorum of r+2 certificate holders, each with source-valid quorum of r+1 support; direct skip requires authenticated negative slot evidence, not absence of a locally known candidate; indirect evaluation searches the first eligible later non-skipped anchor with round >r+2 (including an undecided anchor that blocks indirect resolution). Never apply a same-round r+2 maturity proof to indirect skip. Source predicates, including equivocation handling, must be mapped line-by-line to pinned version; this summary is not a substitute for source executable rules. `UNDECIDED` retriable, `COMMIT(id)`/`SKIP(evidence)` terminal only under proved rules. Conflicting terminal result for same ledger slot freezes output and retains evidence; alternate valid witnesses for same semantic decision allowed. Drain consecutive decided ledger prefix only; native progress can run ahead; no speculative output past gaps.

LiDO-DAG Algorithm 4 changes round jumping. The indexed paper text of Algorithm 4 and §4 was retrieved in this pass; the full PDF and Rocq artifact were not accessible/executed. In source-native equal-weight control, the trigger is observation of 2f+1 vertices at a round r strictly beyond `curr_round`; enable/reset the timer to 2Δ. After the global catchup time (GCT, the paper’s known time at which all honest processes follow the corrected behavior), first update commit decisions from the current DAG. Scan intermediate rounds j in increasing order from `curr_round` through r−1: create a vertex only where j≥3 and the decision for j−2 is UNDECIDED (subject to exact source vertex-creation guards); then create the vertex at r and set `curr_round=r+1`. Before GCT the source permits implementation-defined intermediate behavior; Impulse-Z mandates the corrected guard from activation and requires a proof that the authenticated activation/catch-up mechanism satisfies the source GCT premise. Do not describe the source as unconditionally filling every gap. The source’s strong liveness is conditional on GST, GCT and its timing model, not a global wall-clock bound for this composition.

`AdvancePlan=(epoch,from_round,target_round,source_justification,decision_snapshot_id,backfill_cursor)` durable; each required intermediate creation uses exact source-required parents and signed vertex once; persist signing record `(epoch,round,author,vertexID)` before send, recover same bytes on crash. If prerequisites unavailable, fetch and re-evaluate without inventing parents or skipping required backfill. Persist/restore the source-defined evaluation point and completed steps, not an independently invented decision schedule. Process source-required decide/disseminate steps before advancement; record no local timer as proof. **PROOF GATE:** source theorem assumptions, Algorithm 3/4 integration and Rocq artifact build must be pinned and mechanically mapped; weighted and bounded-memory backfill under malicious schedules remains open. Exact backfill versus Lifefin transition jump is an unresolved composition seam: source-approved recovery transition is the only permitted exception once proved. No runtime local switch to weaker pre-GCT behavior to evade caps. Do not implement an approximation as a production engine.

Order materialization: canonical ledger unit `(namespace,epoch,ordinal,prev_semantic_digest,native_slot,decision,ordered_vertex_ids,payload_commitments,context)`; evidence separately encoded, not hashed into semantic id if nonunique. Deterministic traversal per source, include causal predecessors once and apply source ordering tie-breaks; compare exact full sequence across codecs and languages. `native_progress`, `derive_next`, `drain_prefix`, `ack_persisted` contract from ER01 v1.0. Recovery checkpoint includes uncommitted DAG frontier, pending dependencies, equivocations, sign/lock state, source-native progress and journal; ordinal ack means durable executed unit with matching semantic digest, never hash witness bytes into idempotency key. Keep read pins and transitive retention obligations until authenticated replacement, no min(round,ordinal). Source-authorized epoch terminal descriptor binds last eligible prefix/cutoff and next manifest; post-cutoff positions are metadata EPOCH_CLOSED, not SKIP; transfer pending rights/locks and history. Conflicting evidence outside canonical history cannot alter public roots. No irreversible account FastPath.

## 5. Bounded-resource recovery — three horizons, canonical credits and PS-SA

### 5.1 Independent progress and allocation

Horizon 1 = control-round state and bounded proof recovery; H2 = ordered payload/admission; H3 = durably executed native state and checkpoint closure. Persist `(epoch,control_cursor,ordered_ordinal,executed_ordinal,durable_ordinal,checkpoint_id)` with distinct units and monotonicity; executed <= ordered and durable <= executed. Control can progress while new payload admission is zero, subject to its own source-safe bounded state. No cap based on executed round that prevents recovery messages. A stalled consumer cannot force consensus to reinterpret earlier results. Bound each horizon's bytes, queue items, CPU and disk independently; admission checks include already committed obligations and worst-case next object. Source-safe control compaction uses authenticated checkpoints, active signing/lock state and all unresolved decision/transition/PoST/recovery dependencies; never discard just because a local round advanced. Pin old proofs or authenticated replacements and active readers until recoverable. Use journal-first, fsync, atomic manifest publication, then deletion; recovery scans last complete generation, verifies references and replays committed operations only. Test forced crash after each persistence step.

Proposed configuration schema `ResourceManifest=(config_hash,RSS_limit,control_bytes,pending_bytes,execution_bytes,archive_stage_bytes,W_avail,W_op[],W_cohort[],W_assembler[],max_object,max_queue,protected_cpu[],protected_io[],protected_bw[],high_water[],low_water[],max_epoch_reservations)`; all unsigned bounded quantities and explicit units. Numeric sizing requires physical profiling; not all values can be safely selected from a paper. Require summed worst-case allocations plus emergency margin <= measured usable memory and <=6,500,000,000 aggregate process RSS; zero swap. Count actual page cache, socket/driver/kernel allocations and system memory separately, no double counting mmap/PSS; reserve emergency/proof/GC overhead before ordinary admission. Separate SSD peak cap and write-rate/endurance. At high water stop *new* ordinary admissions, continue protected eligible recovery; no canonical state change from local OOM or throttling. Size protected dependency buffers for maximum allowed unresolved causal frontier and one complete PS-SA workspace, including proof decoding, response and crash recovery, not just average bytes. If source proof cannot meet bound, Q2 fails. Class 0 cannot itself be unlimited: cheap pre-auth caps, active identity eligibility, per-peer/object credits, dedup, separate proof and payload floors, fairness for missing dependencies, reserved CPU/disk/network service. Prevent authenticated floods via per-principal token bounds and rotating eligible service; reserve for honest recovery after valid evidence and pre-admit before allocation. Liveness conditional on actual protected service, not local queue label.

### 5.2 Canonical five-state credit machine (Q2 only)

D1 local tickets remain transport-only. Canonical reservations are authorized through native ordering/admission by active authority, never by a sidecar. Reservation and availability are not execution validity. Credit record wire body `CreditReserve=(epoch:u64,reservationID:32,assembler_index:u16,nonce:u64,commitmentC:32,maxCertifyOrder:u64,byte_cap:u64,assignment_root:32,operator_cohort_root:32)`; bind domain/profile hash. Assignment manifest specifies exact per-operator/cohort allocation and code/possession scheme. `CreditCertificate=(epoch,reservationID,C,maxCertifyOrder,assignment_root,actual_bytes:u64,evidence_type:u16,evidence_len:u32,evidence)`; certificate subject binds all ticket fields or ticket hash, actual byte charge <= reserved. Under Impulse-Z D1 receipts do not become native vote proof; certification requires the *selected native* validity/availability predicate and canonical inclusion. Define credit events in canonical ordered control/payload log with authenticated monotonically increasing order, including an explicit ordered control tick in each authorized Transition, and normal empty control tick only when source-authorized. No circular expiry waiting on application execution. This log/ordinal binding and admission authorization is a PROOF GATE. `maxCertifyOrder` uses that exact log, not local clock or raw round. Atomic compare-and-transition rules:

| Current | Canonical event/guard | Next | Capacity / irreversible evidence |
|---|---|---|---|
| none | valid fresh reservation, nonce unused, global/operator/cohort/assembler headroom | Reserved | charge full upper bound to all applicable pools atomically |
| Reserved | valid certificate included at order <= maxCertifyOrder | Certified | keep charged, freeze canonical object identity and retention |
| Reserved | authenticated complete canonical prefix extends beyond maxCertifyOrder without valid certificate | Expired | keep charged until authenticated reclamation; permanently prohibit resurrection |
| Certified | ordered native execution completes (including deterministic rejection receipts where allowed), canonical seal binds object/outcome | Executed | keep charged; no assumption rejected data irrelevant to history |
| Executed | all §6.4 release predicates true | Released | atomically credit capacity once; preserve anti-replay closure |
| Expired | authenticated expiry closure proven; no other object obligations/active pins | Released | return capacity once; preserve anti-replay closure |
| Released | any delayed cert/replay | Released | reject; no charge or second return |

Ordering at exact deadline is eligible; after deadline invalid even if signed earlier. Define `creditOrdinal` as consecutive individual events in the authenticated canonical control/payload log, not DAG round, view, elapsed time, local receipt, or execution cursor. A native ordered batch or recovery Transition expands to source-defined canonical ordered items (including certificate events); append its single `TRANSITION_TICK(epoch,view,transition_semantic_id)` after those items, exactly once; it advances ordinal by one even for empty transition. Normal authorized empty tick analogous. Before applying event at ordinal o, expire all Reserved records with deadline < o in ascending reservationID order (expiry processing itself does not consume ordinals); then apply valid event at o. For deadline=o, certification at that event is allowed. At next event o+1 expiry wins if not certified. Duplicate/replay transition cannot allocate new ordinals: durable semantic ID and prior cursor checked atomically. No tick or expiration on local READY/timeout, ACS view-change or excluded proposal. Certified objects never expire. If no canonical events occur, expiry intentionally does not progress; bound unreleased credits by W and preserve protected control capacity, rather than use wall time for release. G12 covers exact-deadline certification, omitted proposal, duplicate transition, crash before/after tick and resumed late certificate. Native transition expansion must be proved complete, including previously decided but unprojected prefix; an incomplete prefix cannot authorize expiry. Expiry proven from complete authenticated prefix/state nonmembership, not missing local message. Account `B_reserved+B_certified+B_executed+B_expired_unreleased <= W_avail` and all operator/cohort/assembler caps; include in-flight allocation, metadata, duplicate staging, repair and handoff separately in hard physical cap. No release at `Expired` without proof. Reservation ID nonreplayable via epoch+authorized assembler nonce, monotone per-assembler high-water plus bounded exceptions for outstanding IDs; cap total reservations/epoch, keep authenticated terminal state through epoch transfer; old epochs rejected after certified cutoff only with preservation of unresolved obligations. Do not delete pending evidence on nonce advance. Fair rotating bounded reservation service. **No automatic assembler cooldown, fee penalty, slashing or future eligibility reduction based solely on expiry** in v0.2 (normal or recovery); a valid certificate can be excluded by scheduling even outside recovery. All recovery-spanning reservations are therefore exempt, without a locally inferred overlap interval. Objective equivocation or proved malicious behavior may use a separately approved rule, not inferred from absence. Canonical caps and admission fairness remain enforced; test deliberate reservation exhaustion without relying on punishment. Canonical congestion pricing/Plasma changes only separately approved; use existing Euclidean floor semantics and canonical observed inputs, not local drop counters. Do not introduce confiscatory state expiry without RFC-03/RFC-05 qualification.

### 5.3 Coin-free single-shot recovery (PS-SA): proposed normative candidate

Lifefin [S3] remains the source-native comparator (PoST, Narwhal RBC, FIN ACS and transition rules); its one-RTT sync target is conditional, not a WAN guarantee. **FIN is not a normative primitive, dependency or message type in Impulse-Z Q2.** Replace its ACS slot with one-shot externally valid subset agreement under eventual synchrony (PS-SA), using ordinary Ed25519 signatures, deterministic round-robin view leader and PBFT-style prepared/commit certificates and view change [S11]. No common coin, DKG, threshold PRF or recurring alternative ledger. This is a new proposed adapter; the original Lifefin theorem does not prove it. Source-native Lifefin/FIN controls are isolated from production. Safety regardless of GST, termination only after GST with fair protected service and a sufficiently long common honest-leader view.

Outer FSM per `(epoch,fallback_view)` (recovery instance); inner `v` is distinct, starts zero. Never use inner view number as a ledger slot or credit ordinal.

| State | Trigger / durable action | Exit |
|---|---|---|
| Optimistic | source ordinary progress; source-valid recovery trigger and pre-reserved workspace | Preparing; sign one READY for exact instance |
| Preparing | process source evidence; do not abandon already signed obligations | source-authorized pre-activation return or Q READY activation |
| Activated | verify activation certificate, atomically stop optimistic creation as source requires; retain existing signatures, causal history, late decision evidence | construct source-fresh PoST |
| PoST | acquire source-valid countersigned PoST with required retained history; at most one own submitted PoST per instance | PS-SA with available proposals, may fetch more while in PS-SA |
| PS-SA | inner view machine below | one valid committed subset certificate persisted |
| Install | source-authorized transition derives canonical prefix/next round and transition parents; verify compatibility with ALL prior canonical decisions, not just local prefix | atomic install of decisions, signing state, transition semantic ID, credit events and tick |
| Resume | source transition durable; increment outer instance | Optimistic, retire only after retention proof |
| Frozen | objective conflicting evidence, unsupported configuration, exhausted safe bounds, or missing authenticated dependencies | no output invention; protected recovery, approved remediation or fail qualification |

Wire bodies use §2.4 envelope, common `instance=(epoch:u64,committee_hash:32B,outer_view:u64,profile_hash:32B,activation_subject:32B)` (semantic activation identity excludes witness bytes). `READY=(epoch,committee_hash,outer_view,profile_hash)`; `Activation=(READY_subject,signer_bitmap,signatures_in_index_order)`; `PoST=(instance,author_index:u16,last_vertexID:32B,last_round:u64,source_proof_root:32B,history_commitment:32B)`; `PoSTCert=(PoST_digest,signer_bitmap,signatures,source_evidence_len:u32,source_evidence)`. Source PoST freshness/availability and RBC broadcast semantics remain mandatory proof gates; quorum of transport receipts alone does not satisfy them. `Set=(count:u16, sorted(author_index:u16,PoST_digest:32B)[])`; one certified proposal per author, exact source validity and full causally complete history. Equal-weight source control requires >= n-f distinct authors; weighted candidate requires >=Q total distinct author weight plus whatever identity/support bound native source proof requires (not assumed equivalent). Leader selects any externally valid subset from acquired proposals, sorted by author; agreement is on that particular set, not independent local selection. `setID=H("IZ/pssa/set/v1",instance||Set)` excludes proof witnesses. Full proposals and evidence pulled by digest under protected service, not blindly broadcast in every inner message.

Inner protocol bodies (all share instance; every signature binds message kind, v and subject; lists bounded and canonical):

| Message | Body after instance | Acceptance / authority |
|---|---|---|
| PROPOSE | v:u64, leader_index:u16, setID:32B, set_manifest_digest:32B, new_view_digest:32B (zero only at v=0) | deterministic leader index `(v mod N)` over authenticated ordered committee; exact NEW_VIEW proof for v>0; set externally valid |
| PREPARE | v:u64, setID:32B | distinct signer, one digest per view; durable before send |
| PreparedQC | v:u64,setID,signer_bitmap,signatures_in_index_order,proposal_digest:32B | Q prepares for same valid proposal/view (including leader if it prepares) |
| COMMIT | v:u64,setID | only after verified PreparedQC and durable prepared lock |
| CommitQC | v:u64,setID,signer_bitmap,signatures_in_index_order | Q matching commits; also verify proposal and PreparedQC before deciding |
| VIEW_CHANGE | target_v:u64, highest_prepared_view:u64, has_prepared:u8, prepared_qc_digest:32B, prepared_setID:32B | signed monotone target, highest locally prepared before leaving earlier view; absent means zero fields; referenced evidence required |
| NEW_VIEW | v:u64, vc_count:u16, ordered(signer_index:u16,view_change_digest:32B)[], selected_setID:32B | Q valid changes for target v; verify all referenced certificates, select highest prepared view in included proof, or any valid proposal if none; bind proposed value; conflicting highest-view prepared certificates freeze |
| RESULT | deciding_v:u64,setID,commit_qc_digest:32B,prepared_qc_digest:32B,proposal_digest:32B | independently verifiable terminal agreement, with evidence pulled by digest |
| Transition | instance,source_next_round:u64,setID,decided_prefix_digest:32B,source_native_evidence_digest:32B | proof envelope (including source_native_evidence_digest) excluded from semantic identity; source-derived exact transition; not authority to rewrite earlier output |

All quorum proofs use distinct active signers and Q, canonical bitmap/signatures; verify full authenticated subject and required witnesses. `Set` is semantic value; manifest/witness bytes may differ only when they verify same value. Canonical message layouts use explicit length and type tags; no unsigned QC or unbounded embedded view-change recursion. `PreparedQC` verification needs valid signed PROPOSE/NEW_VIEW evidence retained or an authenticated equivalent proof; do not assume a digest alone authenticates past validity. View-change wire/body cap, transfer chunking and source-aware proof compaction are OPEN: the qualification must account for retained prepared proof dependencies, including nested view changes and delayed commit proof retrieval, rather than assume fixed QC size.

Inner FSM:

1. `AwaitView(v)` accepts only authenticated leader and view proof (initial v=0 authorized by activation). Verify selected highest prepared value in NEW_VIEW or valid fresh subset if none. A local lock is not overridden by arbitrary leader choice; a valid higher-view NEW_VIEW is the sole authority to prepare a different value. Exact lock/unlock conditions must satisfy PBFT-style cross-view safety proof. In absence of qualified rule, do not sign. Persist `view,accepted_proposal,prepare_signed` before PREPARE. No PREPARE for two values at one view.
2. `Preparing(v)` receives Q matching prepares, verifies PreparedQC, durably records highest prepared certificate and COMMIT signature before emitting it. `Prepared(v)` waits for Q matching commits. A COMMIT is never produced on unprepared value. A complete valid CommitQC is terminal even if received after view change; verify full dependencies. Never decide on timer, Q READY, PoST set alone or highest prepared QC alone.
3. Timeout only initiates view change. Persist monotone view advance, stop old-view PREPARE/COMMIT signing, send VIEW_CHANGE including highest prepared before departure. On valid changes from weight >Fmax for target >= current+1, catch up by sending own change for that target (no jump based on one peer or unsigned timer); verify target evidence and retain prior prepared state. On Q changes, leader builds NEW_VIEW; all replicas independently verify selection, including all higher prepared certificates in that exact proof. A lagging replica can enter a higher view on valid NEW_VIEW certificate, never regress signing view. Late historical messages can complete proof retrieval but do not authorize new signatures in retired views. Commit result can be learned in any view; no second decision.
4. Timeout increases deterministically (e.g. doubling from manifest base, checked u64), independent local timers only for scheduling. Need a proved pacemaker with eventual overlapping view and honest leader, and bounded view evidence/CPU/disk under pre-GST attack. Round-robin gives an honest leader among at most N consecutive leader identities, not by itself a synchronizer. Timeout growth/exhaustion and resource-cap fail-closed rules must not be marketed as unconditional liveness; if an authorized cap prevents the eventually sufficient timeout under the declared service envelope, fail G1/G6. No finite pre-GST deadline promise.
5. `Decided -> Install -> Resume` only via source-authorized fallback transition. Persist instance, current/highest view, accepted and signed votes, highest prepared proof, outstanding PoST/history pins, result and installation cursor. Crash resumes monotone signing state; retransmit exact signed subjects; no second credit tick or conflicting transition. No GC by local view advance; use object obligations §5.1/6.4, authenticated replacements and retired-instance closure.

Safety proof sketch (not discharge): two Q prepare sets for conflicting values in one view intersect in honest weight, impossible if signing guards hold. A Q commit set contains honest prepared signers whose locks must be represented in any later Q view-change intersection; the highest-prepared rule and induction must exclude conflicting later prepares, including skipped views and lagging replicas. The existence of one local prepared QC does not by itself imply commitment or require every later view to include it. Formalize full weighted transition system, lock/unlock, validity of view-change claims and historical evidence, view synchronization, late decisions and crash recovery. Do not add a blanket local-lock rule that blocks a valid higher-view certificate and kills liveness. Native source composition is a separate proof: agreement on a subset alone does not establish that all previously committed native decisions survive. Show READY/PoST/source transition freshness, late optimistic decisions, LiDO backfill and ordered-prefix agreement under one scheduler; do not replace this with local prefix comparison. Source-specific Narwhal RBC/1-RTT sync remain qualification requirements where needed, not assumed consequences of PS-SA.

### 5.4 Qualification and termination boundary

PS-SA external validity requires Q available eligible certified PoST proposals (n-f in equal-weight control), including proof of honest proposal availability with bounded history under a recovery activation. After GST, under eventual common honest-leader view, adequate timeout and protected service, leader acquires valid subset (or highest prepared value), broadcasts proposal, obtains prepare and commit quorums, and all honest nodes learn result. This conditional trace has zero randomized messages. **This is a required behavior, not an executed native consensus trace or proof.** No bound on total views from invocation; conditional per-honest-view latency includes set/history retrieval, proof validation, view synchronization and prepare/commit messages, not just network hops. Require explicit post-GST service bound in manifest, positive reserved capacity and executable adversarial schedules showing finite termination under that bound. G1/G6: delayed activation, missing proposals, Byzantine leader, prepared value across view change, late old commit, conflicting view change, restart and stalled H2; verify identical subset and preserved native prefix, no coin/DKG messages, bounded memory/control egress and source-correct resumed commits. Test weighted separately after equal-weight. Proof/implementation unavailable => IZ-B05 OPEN, Q2 blocked. No asynchronous liveness claim or production hybrid escalation waiver.

## 6. Out-of-band archival custody, R5 baseline / R6 challenger

### 6.1 Canonical objects and placement

Seal immutable 10–60 s segments of durably executed canonical history (not optimistic vertices). Segment duration is a deterministic public boundary configuration using authenticated public Momentum time/height; retain complete record sequences including empty ranges and dependency links. `ArchiveManifest=(H1_manifest_hash,checkpointK,validationRootSet_hash,dependencyRoot,objectID,raw_len:u64,codec_version:u16,field_id:u16,n:u16,k:u16,assignmentRoot,codewordRoot,custody_epoch:u64,retention_min_order:u64)`; bind code parameters, padding, stripe size, proof schema, source segment/range and every logical storage index. `Shard=(objectID,custody_epoch,index:u32,stripe:u32,offset:u64,len:u32,data,proof)`; verify assignment, codeword binding and source-specific validity before ACK. `CustodyReceipt=(objectID,assignmentRoot,codewordRoot,index,holder_identity,retention_min_order,epoch,proof_type,proof)` signed by actual holder; duplicate indices never increase rank. `CustodyCertificate=(manifest_digest,completion_evidence)` valid only under source-native completion theorem and exact assignment/fault model. No threshold of stake by itself proves shard count. For every admissible Byzantine/unreachable set derive guaranteed distinct valid reachable rank >= k (or source-required 2D reconstruction property); separately prove binding, totality/retrieval and malformed encoding semantics. Store same-object metadata and verified fragments durably before attest. Source-native count theorem needs independently controlled logical slots and fault bounds; weighted slot allocation, mobile faults and correlated providers require separate proofs; no silent use of Pillar threshold for archive. R5 source unit is shard/sliver, not operator. Operator ownership and overlap audit mandatory.

### 6.2 R5 RedStuff baseline

Use source-native primary/secondary sliver encoding and authenticated intersection repair, not one arbitrary Reed–Solomon fragment per weighted Pillar. Source Walrus v4 [S5] includes a separate chain coordinating custody/epoch lifecycle; Impulse-Z MUST provide equivalent canonical storage assignment, authorization, expiry/hand-off and write certification via explicit native versioned archival control records or approved equivalent, without moving native consensus authority outside L1. This control plane is not yet implemented or proved. R5 leading stock 4.5×, initial dispersal 7×, read 1.5×, single-slot repair 7.5/n times raw stock (O(stock/n), not a universal constant), inherited from Volume III comparison with Locher–Pignolet. Actual Walrus bytes, metadata, sliver proofs, coding/decode CPU and small-segment overhead are unknown; do not confuse billing units with on-disk bytes. Pin actual source artifact, field/code parameters, proof system, assignment and repair guards before prototype. Validate recovered bytes against manifest and canonical native oracle. Use normal archive paths for replay; unavailable archives cannot retroactively revoke executed native blocks, but no release/qualified service while required bytes unavailable.

### 6.3 R6 2D AVID challenger and common custody state machine

Locher–Pignolet low-complexity 2D AVID [S6] source-static known topology, n−t reconstruction rows / source-defined termination and at most t=floor((n−1)/3) corrupt participants. Leading 3× stock, 6× dispersal, 1.5× read, 4.5/n repair; proof terms extra. Source retrieval can deterministically reject malformed codewords (bottom, ⊥). Impulse-Z MUST interpret ⊥ as archive write failure, never substitute empty canonical payload or delete source data. Authenticate codeword consistency per source, reconstruct/re-encode if required, verify exact codeword commitment and objectID. R6 cannot replace R5 operational baseline before formal dynamic epoch-handoff proof (including mobile/adaptive faults, failure mid-migration, joint assignment and old/new overlap). R5 also requires an integration-specific handoff proof. Source ACK number alone insufficient for either.

`ArchiveState: Building -> Dispersing -> CustodyConfirmed -> Verified -> Migrating/Repairing -> VerifiedNew -> Retired`. Invalid codeword/digest or incomplete dispersion remains Failed/Retry with original bytes and charged capacity retained. Repair request `(objectID,old_epoch,new_epoch,target_index,helper_set_root,repair_plan_hash)` authenticated against assignment; helpers serve source-required sliver/intersection proofs; target verifies rank and full proof, atomically persists before ACK. Failed helper replaced by bounded source-compliant alternate; no unauthenticated repair counts. Reserve old+new stock, in-flight and temporary decoding/repair bytes before starting; rate-shape within correct role budget, preserve live service. Insufficient reserve halts new writes/admission, not old release. `Handoff=(objectID,old_manifest,new_manifest,old_epoch,new_epoch,new_completion_evidence,canonical_activation,dependency_root)`; old active until new durable completion, source-equivalent recoverability and canonical activation proved. Crash resumes idempotent plan; if old/new assignment diverges, freeze retirement, reconstruct from remaining valid holders within fault model. Test old/new distinct quorum overlap, extra outages and simultaneous churn; report guarantees lost outside premises. 30/90/365-day stocks are sensitivity, never a retention TTL.

### 6.4 Four-part conjunctive release and RecoveryEquivalence

For executed batch/credit C, `ReleaseProof=(reservationID,C,K,manifestRoot,codedObjectID,schemaID,dependencyRoot,retention_evidence,execution_seal,custody_certificate,equivalence_evidence,challenge_migration_state)` with all bindings canonical. Release iff ALL:

1. Authenticated finalized logical retention horizon exceeds certification horizon + configured minimum; no wall-clock deletion.
2. Authenticated execution seal binds C, complete executed outcome and finalized checkpoint K, including native validation roots and domain-relevant contexts.
3. Replacement object independently recoverable under declared fault/trust model and **same-object** semantic `RecoveryEquivalence(K,manifestRoot,codedObjectID,schemaID,dependencyRoot,validationRootSet,canonical_ranges)` proved. Exact bytes/coding commitment in custody certificate equal those in equivalence, not merely same claimed state root.
4. Zero unresolved authenticated retrieval challenge, active reader/safety retention obligation or epoch handoff lock. Challenge admission bounded, objective and fair; malicious challenge cannot create unlimited pins; expiry/release rule needs canonical evidence.

R-EQ-A: active eligible execution-authority quorum independently constructs or fully verifies exact canonical **incremental immutable segment / delta-checkpoint** bytes against executed K and authenticated parent checkpoint, signs identical domain-separated statement, weights Q under authenticated exact committee and compatible fault model, not arbitrary archive holder count. Baseline scope is 10–60 s executed canonical deltas/records, not repeated full-state snapshot construction on every release. Manifest `DeltaManifest=(baseCheckpointID,prevDeltaID,startOrdinal,endOrdinal,parentRoot,postRoot,recordRoot,dependencyRoot,canonicalByteDigest,codedObjectID,schemaID)`; all ids/roots 32B, ordinals u64, explicit namespace and ordered chunk count/lengths under §2.4. Verify complete range, no gap/duplicate, exact deterministic byte serialization, full native/domain effects and linkage to coded object, plus scheme-native encoding consistency, not merely postRoot. Per-chunk streaming verify; persist cursor/rolling commitment and pins before attestation; on restart resume from authenticated chunk boundary or reverify, no partial signature. Archive operator may perform encoding, but independent authority verification must establish exact same-object and codeword binding through source-approved check; if this requires full re-encoding, charge it and prove boundedness or fail. A delta cannot replace a full snapshot unless authenticated base and every required delta/dependency remain recoverable and verified. Full checkpoint/bootstrap verification remains separately gated, not discharged by delta attestations; no release of sole base or missing history. R-EQ-A workload and duty cycle §8.4a; if resource gate fails, defer release, reduce admitted rate or qualify R-EQ-B, never delegate verification to trusted archive. R-EQ-B: public sound proof of canonical decoding, namespace completeness, exact roots/dependencies/chunk hashes and linkage to same object; pin program, parameters, proof system, public input bytes and trust/soundness budget. Proof of correct snapshot does not prove canonical history or availability. Neither R-EQ-A nor B is qualified; no permission to prune before gate passes. Keep pending Sends, acknowledgment windows, delegation/election, Plasma, sporks, proof/withdrawal liabilities, history authority and replay rights; full native/Zeno/ZVM historical bytes or an approved preservation alternative required. Never use snapshot equivalence to claim full replay without bytes. Canonical release atomically records proof and capacity accounting, then physical deletion only after object-level retention/read pins cleared. Missing/corrupt replacement, wrong K, valid coded garbage or false equivalence => refuse release. No resurrection of expired credits. H0 trust base: authenticate genesis or explicitly approved checkpoint/weak-subjectivity/external anchor and authority chain; test eclipsed forged-history rejection; separate F0 full replay from F1/F2 checkpoint bootstrap; public proof alone cannot resolve long-range canonicality. All R5/R6 release conditions apply to independent historical service as relevant; never grant D1 authority to release.

## 7. Execution, cutover and Zeno/ZVM seam

### 7.1 Deterministic MomentumVM

RFC-04 reference: order then execute, parent-pinned global state and per-account preceding-block overlay; existing Go audit reports a Send newly confirmed in a Momentum cannot be consumed by a Receive in that same Momentum under inspected rules. Preserve unless explicit versioned maintainer-approved migration. No implicit same-wave Receive or inline embedded-contract execution changes. `ExecutionUnit=(namespace,epoch,ordinal,prev_unit_digest,ordered_item_ids,canonical_context,version)`; `Result=(unit_digest,parent_validation_root,accepted_sequence,rejected_sequence_with_reason,receipts_root,patch_root,validationRootSet,assignment_root,public_context)`; canonical effect order exact, not merely final root. Candidate A single writer baseline: read parent snapshot, validate canonical order and account predecessor/acknowledgment/pending claims, apply native VM in deterministic order, emit exact accepted/rejected reason and source metadata; evaluate embedded contracts according to current activated rules, no arbitrary change of fees, state visibility or reward semantics. Invalid blocks have source-defined disposition; never drop ordered dependency silently. Durable transaction writes state, receipts, assignment events, root and cursor atomically; journal prepare and commit, recovery replays same unit or returns authenticated prior ack; `(namespace,ordinal,canonical_semantic_digest)` idempotency key excludes proof witness bytes. Conflicting digest freezes; no double effects after lost acknowledgment. Publish executed state only after durable commit plus required source finality/seal. No FastPath finality or trusted local speculation.

Candidate B account-local parallel: partition stateless verification and account-local work over bounded workers on same parent snapshot; build explicit dependency/access graph (account predecessor, Send/Receive, shared embedded state, fees/Plasma, epoch/reward, domain assignment, proof/withdrawal state). Unknown or conflicting access, dynamic contracts or serial epoch work fall back to A. Worker result includes read-set version and write patch, not authority; canonical single writer validates reads/conflicts and applies exact A sequence; reexecute deterministically on stale read. No nondeterministic lock acquisition determines order. Amdahl bound speedup <=1/(s+(1-s)/4) for serial fraction s on four cores, before overhead; measure actual serial fraction, CPU, contention, memory, DB and queue. At 4,000 blocks/s and 1,000-block units, mean serial stage <=187.5 ms for rho<=0.75 (185 ms conservative target); not a benchmark. B only selected if exact differential oracle passes and measured benefit under complete mixed and contract hot-spot workloads. Validate history, post-spork and crash/restart under pressure across Go/Rust. No root-only comparison hides differing Settlement order.

### 7.2 Monotonic version allocation and activation

Inherited audit: Go `consensus/engine/switcher.go` dispatches legacy/upgraded engine and seal/finality hooks; startup zero spork ID => legacy, no active BFT engine demonstrated. Reopen actual pinned code and Rust equivalent; register Impulse-Z only behind authorized consensus spork and source-compatible engine interface. `ActivationManifest=(network,old_engine_id,new_engine_id,activation_height,activation_parent_hash,old_finality_rule,new_finality_rule,committee_hash,config_hash,codec_version,crypto_suite,momentum_version,domain_schema_versions,proof_manifest_hash)` authenticated under approved native transition. `MomentumVersion` strictly monotonic registry; freeze historical version 1/2 and any actual already registered version; DigitalSloth v3 `StateRoot` protobuf tag 14 is reserved for identical existing semantics only after byte conformance. Do NOT independently claim v3, reuse Momentum-Mahi v4 or overwrite tag 15+; choose next unused monotonic version after WP0 registry audit, with maintainer signoff. Preserve nested legacy HashProto encoding, exact preimages and proof envelopes. Version registry binds hash rules, schema, authority, finality and consumers; unknown activated versions fail closed, no fallback to P0. Pin exact field tags, byte preimages and Go/Rust golden vectors prior to activation (allocation OPEN; proposal cannot reserve production tags unilaterally).

Activation FSM `Legacy -> Shadow -> Prepared -> Activated -> Stable` or pre-activation `Aborted`. Shadow replays without signing or affecting finality; compare outputs and public domain contexts. Prepared only after owner-approved activation descriptor and all gates pass; persist exact cutoff and migration state/obligations. At boundary verify legacy canonical parent according to its actual finality/confirmation policy, terminal old schedule and authenticated next authority; no claim old P0 is BFT irreversible. Atomic install checkpoint, migration journal and version; post-activation never downgrade consensus because peer reconnects or transport degrades. Mixed versions negotiate capabilities; unsupported new version cannot vote; old clients cannot certify new state or accept replayed old messages. Reorg policy pre-cutover remains native; post-cutover reject conflicting finalized history under qualified proof, no arbitrary rollback across certified boundary; recovery via approved forward upgrade/rollback plan with explicit security analysis. Switcher finality watermark only advances after source-authenticated canonical decision and durable execution; never use spork flag alone as proof. Test restart between prepare/install, wrong version, conflicting parent, mixed network and pending claims/withdrawals.

### 7.3 Internal rounds and deterministic PublicCut (proposed versioned rule)

Internal 4 Hz is an ordering opportunity target, not public emission or spendability. **Candidate A exposes native irreversible executed effects only at durably finalized public Momentum cuts, not internal ordered units.** Earlier ordered status is provisional/non-spendable; no FastPath. Preserve legacy parent-pinned acknowledgements and no same-Momentum Send consumption unless separately authorized version migration. An aligned two-boundary Send+Receive payment adds up to nearly two seconds of quantization wait in the ideal 1 Hz model *before* network, execution, seal, retry, and dependency latency; at lower cadence or stalls no such upper bound. ~1s Send/~2s Receive stretch targets remain measured acceptance targets, not established guarantees. If unattainable, fail/report target or request a separately reviewed native micro-execution version; no hidden relaxation. Candidate B must preserve identical A semantics.

Proposed `TimeSample=(epoch:u64,committee_hash:32B,parent_public_hash:32B,next_height:u64,signer_index:u16,unix_second:u64)` signed by active ordering authority; correct signer samples its authenticated/configured UTC clock using floor(seconds), refuses signing sample <= parent timestamp, journals a monotone per-parent sample counter/last second (multiple fresh samples may be issued, each binds its exact time; no conflicting authorization of a cut by a sample alone). Define manifest max correct-clock error epsilon and time-service failure posture. If local time unhealthy, withhold samples and keep bounded control/recovery; never fabricate a timestamp. `TimeSet=(count:u16,sorted unique signer-index signed samples[])`; Q weight, exact parent and height, signature/epoch context, each time > parent time, bounded sample fields. No verifier's local wall clock in canonical validity. Compute **lower weighted median** of the actual selected set: sort `(unix_second,signer_index)` ascending, first value where 2*cumulative_weight >= total_set_weight (checked u128). This is within honest sampled range because honest weight in any Q set exceeds faulty weight; this does not prove samples are recent at commitment. No clamping a lagging median to parent+1; if no eligible evidence, no cut. Time samples are semantic time inputs (chosen list of signer,second), not interchangeable proof witnesses; signature envelope excluded from identity but selected sample values are bound. `time_set_semantic_root=H("IZ/timeset/v1",epoch:u64||committee_hash||parent_public_hash||next_height:u64||count:u16||sorted(signer_index:u16,unix_second:u64)[])`. The signed envelope must authenticate the exact same entries. Reuse for another parent/height forbidden.

`CutMarker=(epoch,previous_public_hash:32B,next_height:u64,time_set_semantic_root:32B,canonical_time_second:u64)` is a typed item in the source-authenticated canonical ordered stream. Proposal may attach TimeSet proof by digest. Select the **first valid marker for exact current parent/next height in canonical order**, not the first arrival. Verify sample set and median equality, parent/height, epoch and source-native time/activation/epoch rules. Invalid/stale markers receive deterministic rejection and do not close a cut. Missing proof is a recoverable dependency, not invalid; block projection at it, fetch via protected service. Marker closes all eligible ordered items since previous accepted marker through immediately preceding item; no later item included. If no eligible payload, accepted marker emits a versioned empty Momentum (only if legacy/approved version allows exact empty effect/epoch semantics; otherwise require nonempty eligible range before marker acceptance). No skipping ordered items, no local queue/clock-based closure. `PublicCut=(previous_public_hash,next_height,ordered_unit_range,canonical_time_second,time_set_semantic_root,context_hash,execution_root,assignment_root)`; derive and seal after serial execution of exact range, atomic cursor/hash publication. If next parent hash not yet known, do not authorize next cut marker against guessed parent. Bound pending ordered backlog and use protected execution service; this can reduce realized cadence. Proof of canonical time and ordering integration is OPEN, not source-native Mysticeti functionality.

Strictly increasing integer seconds allow <=1 canonical public Momentum per timestamp second. Live publication paced at <=1 Hz physical rate under normal service; catch-up replay may read historical records faster, never reinterpret historical timestamps. A valid ordered marker may lag actual wall time after delay; no synthetic catch-up timestamp, no local rejection based on receive time. Median and parent check alone do not prove UTC freshness: qualify clock error, stale sample/window guard, allowed future skew and native reward/Plasma/epoch effects against actual protocol; no unproved local-clock validity rule. Adversarial future timestamps cannot exceed honest sampled range under declared fault/clock premises, but delayed honest samples can be stale. If the existing native time semantics need stronger freshness than can be established by this rule, reject the profile or obtain separately versioned maintainer-approved rule. ZC-04/ZC-08 Go/Rust differential fixtures: same ordered markers with different witness delivery, skew, duplicate signers, exact median ties, stale parent, missing set, empty range, restart, pre-activation reorg, timestamp equal parent -> reject, >parent -> eligible; compare exact cuts, roots, assignments and Engine API payload attributes. No physical client conformance executed.

### 7.4 Project Zeno

Pin actual Zeno `follower.go`, `DecodeAssignedInput`, Settlement ABI and assignment/executor reference. `DomainAssignment=(domain_id,assignment_ordinal,source_momentum_height,source_momentum_hash,source_timestamp,source_block_hash,source_payload_digest,version,canonical_input_bytes)` (adapter envelope, not a replacement of actual ABI). Preserve exact eligibility and assignment ordering, source hashes and source Momentum context, deposit/withdrawal conservation and replay checks. Zeno follower advances only across authenticated complete eligible finalized input sequence, not worker notification. Recover missing bytes and evidence from independent archive, retry without ordinal skip, dedup by actual domain identity/ordinal. No change to executor settlement proof statement, authorized fee recipient, collateral/release or withdrawal policy without separate domain maintainer review. Zeno private/frozen code and conformance vectors must be acquired; existing paper audit not proof of integration.

### 7.5 Zenoglyphs VM (ZVM)

Conventional Ethereum Paris Engine API rejects payload attributes timestamp <= parent timestamp (`-38003` invalid payload attributes); verify exact client behavior. At 4 Hz aligned internal cadence, 40 units over 10 seconds but only ten distinct integer seconds; cannot map one-to-one to strictly increasing wall-time EVM blocks. At public <=1 Hz and agreed strict timestamp, map public finalized Momentums via versioned ZVM derivation preserving parent, envelope order, deposits, deploy chunks/calls/upgrades/storage purchase, replay and receipts. Batch multiple inputs in a public Momentum deterministically; no assumption of private ZVM ABI. `ZVMContext=(public_momentum_hash,height,timestamp,version,envelope_root,previous_derived_block_hash)` adapter metadata; source actual derivation defines exact encoding. Test Engine API equal timestamps, empty cuts, time skew, reorg before finality, replay after pruning, and activation across clients; compare execution payloads, receipt/state roots and complete sequence. No local timestamp stretching or new trust. Public cadence rule necessary, not sufficient for compatibility. ZVM frozen spec and maintainer vectors OPEN.

## 8. Analytical resource and economic budgets

### 8.1 Locked reference and measurement policy

Physical active-cooled Raspberry Pi 5, four Cortex-A76 cores, 8 GB RAM, NVMe; peak aggregate process RSS <=6.5 decimal GB (=6.053597 GiB), zero swap, active storage <=1 decimal TB including WAL, indexes, temporary compaction, proof and snapshot staging; host writes <=150 decimal TB/year at 100% declared sustained load, not SSD vendor NAND estimate. Shaped aggregate 100 Mbps ingress / 25 Mbps egress, 100–250 ms measured RTT; control <=15 Mbps per direction inside total; power <=12 W DC /15 W AC 24h mean, <=16 W DC peak at one-second sampling. Report board+cooler+NVMe DC and wall AC, thermal throttling, OS/kernel/clock, DB/GC/compaction, SSD SMART host writes including deferred drain, all process RSS and system memory, actual on-wire bytes and 1s/60s windows. Regime C >=3 physical full voting Pi 5 nodes, rotate weight/leader/fault positions, other peers WAN-emulated (record actual RTT/loss/jitter and placements); A weighted and B sensitivity. No cloud substitute for physical measurement. 24h stabilized workload plus crash/compaction drain; report queue growth, P50/P95/P99 complete Send/Receive latency including failed requests, admission and recovery; no survivor-only statistics. Compare all role costs. Hard envelope not relaxed to fit a candidate.

### 8.2 Native and mixed stream

MODEL decimal units, 345 B/account block, 2 blocks per successful Send+Receive, h=1.15 illustrative framing. Native raw L=690p B/s; one framed copy B=8hL/1e6 Mbps. Mixed stretch adds 500*1,024 Zeno +500*512 ZVM B/s to 2,000 pay/s native: L=2,148,000 B/s, 19.7616 Mbps. External records not counted as native payments or assumed full VM operations. Separate admitted, ordered, executed, settled and spendable metrics.

| Native p/s | framed Mbps/copy | raw TB/day | max host-write B/block at 150 TB/365d |
|---:|---:|---:|---:|
|250|1.587|0.014904|9,512.94|
|1,000|6.348|0.059616|2,378.23|
|2,000|12.696|0.119232|1,189.12|

At 4,000 blocks/s raw native writes alone 43.51968 TB/year, before state, WAL and compaction. Mixed workload adds writes and indexing, not a free allowance; actual host bytes from SMART. One outgoing mixed copy plus 2 Mbps planning reserve leaves 3.2384 Mbps for remaining control. Full 15 Mbps control plus one mixed copy fails 25 Mbps. Payload-consuming non-relaying Pillars permitted only if independent validation and fallback preserved and provisioned roles paid. A different route moves bytes, doesn't eliminate mandatory delivery.

### 8.3 Compact header screen (not an actual wire or topology bound)

For N authorities each emitting four vertices/s, direct one-copy to every other author, Hsize=160+ceil(N/8)+32+32w, framed control per direction = 8h*4*(N−1)*Hsize/1e6. Equal-weight explicit parent-only term = 8h*4*(N−1)*32*(floor(2N/3)+1)/1e6 (N200 count sensitivity, not n=3f+1). Excludes framing fields beyond h, payload, signatures outside header, proofs, recovery, extra parents and retries; weighted q identity count can differ. Not a lower bound for arbitrary overlay or delivery schedule.

| N | compact w=0 | w=2 | w=8 | explicit parent digest field alone | bitmap+root alone |
|---:|---:|---:|---:|---:|---:|
|100|0.746856|0.980021|1.679515|7.811021|0.163944|
|200|1.589134|2.057819|3.463874|31.401882|0.417422|
|400|3.553334|4.493059|7.312234|125.453261|1.204022|

All Mbps. Even N400 w=0 plus one outgoing mixed copy and 2 Mbps reserve =25.314934 >25; compact codec alone does not pass. Explicit fallback storm N200/N400 direct model fails 15 Mbps before other costs. Need provisioned fanout, reduced optional payload/vertex cadence within proved semantics, or reject configuration. Signature verifications at N400 incoming vertex count 1,596/s before account validation; logical dense parent references and disk/index cost not eliminated by encoding. Source proof/compression must preserve equivocation order. Degraded tree payload-only sensitivity §3.3. No numeric TPS claim before Pi measurement.

### 8.4 Sentinel provisioning and archive ledger

Mixed N400 all-remote final-hop delivery D=N*B=7,904.64 Mbps (each full verifier gets one distinct copy), not duplicated if native delivery reused. S=100 installed relay endpoints, A=S−ceil(0.1S)=90 active, assumed max/mean skew sigma=1.25, reserve R=2 Mbps, headroom utilization 0.8. 100 independently controlled endpoints NOT implied. Inter-worker sensitivity full origin shares forwarded once to other 99 relays: aggregate I=B*(S−1), conserved under endpoint loss; add only if disjoint from final-hop transfers. Archive uses n=100 logical equal storage slots separate from relay endpoints; 30d raw stock H=L*86400*30=5.567616 TB; ten separately repairable destroyed slots in 24h sensitivity, not simultaneous fault allowance. R5 d=7,a=7.5/n; R6 d=6,a=4.5/n. Q=D+dB+8hzaH/(T*1e6); link = R+sigma*(Q+I)/(A*0.8), omit I where reused. If separate custody pool charge its actual senders, not D1 twice.

| Case | even/no loss | loss/skew | 80% headroom | + disjoint inter-worker, loss/skew/headroom |
|---|---:|---:|---:|---:|
| Final hops only |81.046400|111.786667|139.233333|173.198583|
| +R5 |86.876072|119.883433|149.354292|183.319542|
| +R6 |84.899912|117.138767|145.923458|179.888708|

Mbps. **Sentinels are provisioned VPS/colo tier, ~150–200 Mbps planning reference**, not residential Pillars. 150 Mbps fails this disjoint inter-worker/headroom scenario; 200 is tight, omits actual retries/control/proofs/archive reads/origin ingest and may fail physically. No guarantee of achieved skew or independence. With conserved Q, no I, at 200 Mbps and same headroom minimal S satisfying S−ceil(0.1S)>=ceil(sigma*Q/((200−R)*0.8)) is 70/75/74 (final/R5/R6). Capacity minimum not security minimum. Pre-register S50/100/200/344/400, links 25/100/200/1000, 0/10/20% endpoint loss and correlated outages; measure peaks and provider concentration. D0 fallback must fit residential link separately. Actual final hop cost dominates; account reuse, repair, storage, regional egress and all role power/hardware.

| Profile | stock 30d TB | 90d | 365d | single target repair 30d/24h Mbps | 90d/24h |
|---|---:|---:|---:|---:|---:|
| R5 |25.054272|75.162816|304.826976|44.463600|133.390800|
| R6 |16.702848|50.108544|203.217984|26.678160|80.034480|

Leading ideal rates only. Measure helper skew, metadata, proof decode, writes, live overlap, interrupted migration and actual repair deadline. Storage expansion and wire coefficients differ; 10–60 s segmentation may change fixed overhead materially. Do not infer R6 dynamic safety from favorable costs.

### 8.4a R-EQ-A incremental verification resource envelope (proposed, NOT RUN)

At raw mixed L=2,148,000 B/s, immutable 10–60 s segments contain 21.48–128.88 decimal MB before metadata and encoding; native 2,000 pay/s alone 13.8–82.8 MB. Full 10M-account snapshot size is not assumed (actual encoded state and DB overhead measured). R-EQ-A streams records and canonical chunk hashes against already executed state/parent checkpoint; no full multi-GB allocation, no repeated full-state encoding. Initial diagnostic *maximum incremental overhead* targets per physical Pillar: 0.25 average CPU core (one second CPU per four wall seconds), 256 decimal MB incremental peak RSS including decode/hash buffers, <=0.5 decimal MB/s incremental host writes averaged across verification, retries, crash/restart, compaction and handoff; one active delta verifier, 1 MiB bounded chunk target (actual proof/codec buffers charged). These are proposed caps, not claims of available residual. Reserve from measured residual CPU/RSS/write/power/service budget first; reduce them or suspend release if residual insufficient. CPU work at full mixed raw rate would have <=0.25/L CPU-s/B (~116 ns/B), before independent scheme checks; measure rather than presume. Write cap 0.5 MB/s =15.768 TB/year; whole-host 150 TB/year =4.756469 MB/s (365d), leaving <=134.232 TB/year or ~4.256469 MB/s for **all** other host writes if fully using verification cap. Native 4,000 blocks/s ×345 B raw =43.51968 TB/year; mixed raw =67.739328 TB/year (raw data is not actual host writes). Full 6.5 decimal GB RSS and power caps always govern, plus active storage and zero swap; no additional memory entitlement. Count bytes read/hash/encode, CPU time, PSS/RSS, disk staging, actual host writes and delayed compaction, control/repair and live backlog. R-EQ-A passes only if complete same-object verification, positive stable service at the admitted delta rate (including overlap, restart and worst declared repair), all incremental and total limits, and live throughput/tail latency gates. S07/S14 and G8/CR7 physical Pi tests under 2,000 completed pay/s and mixed stress separately; run full snapshot/bootstrap independently, budget temporary space and concurrent catch-up before approval. If not enough verification capacity, release blocked and reservations eventually backpressure; no assumption incremental deltas eliminate total history retention. R-EQ-B must independently meet proof/availability/cost gates.

### 8.5 Attrition and cold replay

30d constant mixed offered stress final-hop transfer =2,561.10336 decimal TB framed. At hypothetical c_TB=0.5/2/10 currency units per TB, variable cost =1,280.55168/5,122.20672/25,611.03360 per month before inter-worker, other service. Add distinct archive initial writes and ten repairs per *month* (not 10/day): R5 49.621378 TB, R6 41.297792 TB. Define E_pool monthly service revenue valued consistently, D_agg measured billable TB (include all distinct charged directions/legs), C_base positive fixed monthly cost, S independent homogeneous paid operators. Conditional model `profit=(E_pool-c_TB*D_agg)/S-C_base`; necessary positive surplus **E_pool > c_TB*D_agg**; equality still loses fixed costs; if positive, conditional break-even S*=(E_pool−c_TB*D_agg)/C_base, not dynamic stability. Need S* >= max(required independent/capacity operators) and actual per-operator cost feasibility. When surplus <=0, shrinking S cannot solve variable deficit; if negative, per-operator variable shortfall worsens. Actual prices, rewards, fixed costs, collateral/risk, staff, provider caps and correlated exits unverified; no new emissions/fees or slashing authorized. Separate traffic, storage, repair, proof, Pillar, domain costs and payer. Stress volatile prices/attrition and independent paths under correlated provider failure. Model cannot justify a trusted single relay.

Cold replay backlog raw L*D days, effective service mu=min(network raw delivery, actual verify/decode/write service under concurrent arrivals); catch-up days=D*L/(mu−L) iff mu>L. Target U days requires mu>=L*(1+D/U). Framed ingress floors: 30/7 days 104.454171 Mbps (fails 100 Mbps even infinite CPU under model), 30/30 39.5232, 90/30 79.0464. At 3 MB/s replay CPU cap and shaped 100/25 Mbps ingress sensitivity, 30d backlog drains in 75.633803/113.173488 d respectively; 25 is a separate restricted-link sensitivity, not reference ingress. No random access, proof contention or stock outage included. Separate locked RFC-00/RFC-05 <30 min authenticated checkpoint sovereign bootstrap (10M-account/100M-block fixture, F1/F2) from F0/H0 full replay; preserve explicit trust base, proof and canonicality, readiness and live catch-up. 30d/30d full replay research target, 7d stress, approve deadlines before tests. Never equate static checkpoint readiness with live replay convergence.

## 9. Qualification, challenges and adoption discipline

### 9.1 Gate namespaces and execution record

The tables below carry forward the locked research gates (source [R1–R4]) rather than renumber them. Section numbers, figure and finding references inside inherited gate cells refer to their original source RFC/paper, not to this document. `G1–G19` here means RFC-03, not the eight gates of Momentum-Mahi ER01. Every row is **NOT RUN / OPEN** in Impulse-Z; Appendix A passes arithmetic only. Where a gate exercises a proposed change not activated in Q1 (e.g. state expiry, canonical credits or Lifefin), Q1 MUST demonstrate no semantic change and mark the prospective experiment OPEN for Q2; do not implement a new consensus feature merely to claim Q1 compliance. If Q2 omits a feature, demonstrate the inherited invariant by a reviewed equivalent or seek an explicit governing amendment; do not silently waive a gate. G1 recovery uses the qualified ACS assumptions in §5, not an asynchronous liveness claim. In G3/G17 test persistent state admission and existing rights; no unauthorized deposits/expiry introduced.

Every execution receipt MUST identify gate, scope/profile, horizon, regime, workload, code and proof hashes, topology, parameters, seed, adversary, raw trace hash, hardware identity (non-secret), expected predicates and observed metrics. Outcomes `PASS`, `FAIL` or `OPEN`; a failure includes minimal reproduction and exact invariant violated. PASS only under stated scope; no arithmetic-only pass may count for physical or formal gate. Independent reproduction and maintainer review mandatory before freeze. `WP0` freezes exact thresholds, seeds, fault schedules, minimum degraded service, time-to-recover and cold join deadline, resource caps and approved economic limits before experiments; changes require a new version and re-run affected gates. Pin Go/Rust build, actual code and artifacts, not mutable branches. Mandatory gates are conjunctive, no weighted score can trade safety for speed.

### 9.2 WP0–WP7 (Volume II)

| Work package | Required work and artifact | Decision |
|---|---|---|
| WP0 Evidence freeze | Immutable commits and tree IDs, source theorem versions and exact serialization, dependency/build manifests, canonical L1/Zeno replay fixture, maintainer-supplied ZVM derivation vectors | Reject unverifiable comparability claims; freeze workload and trust models |
| WP1 Baseline | Current Go reference and any Rust candidate on same historic and live native inputs; pin Zeno devnet; compare accepted effects, state/receipt/assignment hashes and resource counters | Determine whether execution/storage is bottleneck before altering consensus |
| WP2 Wire discriminators | Actual serialization golden vectors; explicit/compact dense reconstruction tests; source-compliant sparse leader and request traces; lane/cut per-role counters; certified control costs | Exclude over-budget concrete formats/roles; retain viable tuning range |
| WP3 Weighted authority | Exhaustive small-schedule checker and source proof review, actual weighted fixtures, DKG and epoch/custody test vectors | Eliminate unsupported fault-model substitutions; refine candidates |
| WP4 Timing and finality | Equal-weight then weighted source-mode adversarial schedule; proof/receipt latency, prefix/queue recovery; F0/F1/F2/F3 matched tests | Decide whether async or native fast path buys required service |
| WP5 Data and domain conformance | Actual delivery/custody/pruning comparison, Zeno executor and ZVM Engine API golden/reorg/cadence/withdrawal traces, cold replay and proof serving | Exclude designs that break application rights or rely on unsustainable services |
| WP6 Integrated physical qualification | At least three instrumented voting Pi 5 peers in required Regime C mixed testbed; 24h compaction-drain run; A weighted and B sensitivity; all role traffic/cost and proof obligations | Advance only independently reproduced passing profiles; log scoped failures and unknowns |
| WP7 Decision and review | Exact configuration manifest, hard gate outcome matrix, matched Pareto table, migration/spork plan, maintainer review | Propose architecture only if justified; otherwise record remaining tests |

WP3 DKG vectors in inherited work package concern comparative source controls only; Impulse-Z forbids DKG. WP0–WP1 precede Q1 qualification; WP2–WP5 and protected recovery proof precede Q2 physical integration; WP6–WP7 require actual all-role data. Q1 requires exact P0 historical/live parity, class cap compliance, D0 nonexclusive inclusion, bounded fallback and H0 retrieval, a reproducibly measured improvement over Q0 in predeclared resource/service metrics without regression in required service; WP7 owner approval for deployment. Q2 requires Q1 passed, source-native controls, exact Go/Rust semantic parity, all applicable gates, weighted and integration proofs and explicit spork approval. No approval implied by acceptance of this document.

### 9.3 ZC-01–10 domain compatibility (Volume II)

| Gate | Scope | Pass/fail rule |
|---|---|---|
| ZC-01 | Historical reproducibility | Replay pinned pre-upgrade L1 and domain fixtures with reference implementations. Same historical hashes, assignments, input contexts, commitments and derived roots; any unexplained divergence blocks integration. |
| ZC-02 | Canonical native state and application order | Differential trace of complete valid/rejected account blocks, canonical content vs execution order, Settlement assignment order and ZVM versioned envelope order. Compare actual sequence, not only set/root. |
| ZC-03 | Domain input completeness | Include native and relayed envelopes, deposit, deploy chunks, calls, upgrades, storage purchase, replay protection, rejects and duplicate attempts. A consumer must never skip an eligible finalized input because one worker is missing. |
| ZC-04 | Context and cadence | Preserve or explicitly version height, hash, timestamps, epochs, confirmation policy, acknowledgment windows and time-dependent caps. Test rapid/empty Momentums, multiple inputs in one Momentum and boundaries, including sub-second L1 intervals with repeated Unix-second timestamps and explicit versioned time mapping. |
| ZC-05 | Availability and replay | Recover canonical input bytes, relevant assignment and source-Momentum evidence, proof data and ZVM envelope history from authenticated sources after pruning, faults and operator turnover. Define recoverable horizon and archive/checkpoint trust precisely. |
| ZC-06 | Finality and rollback | Distinguish proposed, ordered, executed and durable L1 effects; verify consumer checkpoints, pending roots and reorg handling. Faster certificate notification cannot authorize irreversible L2 settlement or withdrawal ahead of its own rules. |
| ZC-07 | Escrow and proof compatibility | Preserve activated Settlement ABI, per-domain and asset conservation, input/commitment binding, withdrawal replay prevention and proof verification semantics. Include proof bytes and verification CPU; future proof schemes are distinct versions, not assumed compatible. |
| ZC-08 | ZVM Engine API and client parity | Compare independent derivations across the activation and a forced pre-final reorg, including block parent, timestamp, transaction order, receipts and state root; test Engine API build/validation with equal parent timestamps, second-boundary batching, reorgs and any versioned timestamp mapping. Do not claim ZVM source compatibility until the private/frozen specification and vectors are accessible. |
| ZC-09 | Role independence and inclusion | No forced L1 VM execution, trusted sequencer, exclusive relay or operator-dependent canonical history. Test direct eligible input inclusion with executor/relayer offline; preserve fee/Plasma admission and explicitly authorized fee recipient rules. |
| ZC-10 | Safe evolution | Spork/activation, old/new client and SDK negotiation, header proof verification, historical compatibility, replay/downgrade protection, rollback policy and migration of outstanding deposits/withdrawals. Maintainer review and conformance, not inferred ABI compatibility from similar names. |

### 9.4 SSEL-01–10 candidate-selection gates (Volume III)

| Gate | Scope | Failure condition |
|---|---|---|
| SSEL-01 | Immutable reproducible source, exact serialization and reference oracle | Missing required proof/source/vector: not eligible for qualification; any unexplained differential divergence excludes the configuration |
| SSEL-02 | T boundary: malicious/absent workers, duplicate/reorder/conflict, independent submission/retrieval, no changed eligibility | Exclusive relay, forged identity/possession accepted, altered canonical validity/order or lost already admitted obligation under declared premises |
| SSEL-03 | Weighted B/A and custody: exact source guards, independently proved fault/assignment/reconstruction and epoch rules | Counterexample to safety, insufficient valid retrievable rank/possession, unsupported weighted substitution or unapproved composition |
| SSEL-04 | Live queue and bounded credit under stalls, repair, 10% turnover and provider loss | Any canonical credit leak/double return, unauthorized release, required-byte loss, cap breach or sustained backlog growth at claimed service load after stabilization |
| SSEL-05 | Real physical gates across all roles, per-node peak and simultaneous workload | Any inherited hard cap failure under its test semantics; unsupported mandatory provisioned role or resource double-counting |
| SSEL-06 | Dynamic custody recovery: interrupted epoch, destructive loss, mobile-fault and malicious helper tests; compare 30/90/365 stock sensitivities | Failed recoverability within declared premises, incorrect repair accepted, old release before valid target/activation, or cannot meet approved repair service window |
| SSEL-07 | C/P/D/E oracle: native, assigned Zeno, ZVM with source evidence, actual receipts, reorg and exact time/activation | Any unexplained omitted/added/reordered input, unauthorized trust or cadence change, incorrect effect/root or incomplete dependency accepted |
| SSEL-08 | Cold full replay and optional selective retrieval under live load and finite caps | Effective service <= live rate, failed approved cold target, omitted dependency or unanchored completeness, exclusive indexer, unapproved snapshot trust |
| SSEL-09 | Economic and independence audit including correlated operator/provider failure, attrition, capacity and all payer costs | Infeasible cost under approved service budget, unsafe concentration, no viable independent fallback or hidden mandatory cost; missing evidence remains NOT RUN |
| SSEL-10 | Integration/migration and rollback, approved interfaces, owner review; scope of RFC-01 escalation | Unapproved new consensus, custody release, hybrid, timestamp or economic changes; no production authorization implied by prototype recommendation |

### 9.5 G1–G19 resource and recovery gates (RFC-03)

| Gate | Experiment | Primary pass/fail criterion |
|---|---|---|
| **G1** | **60-Min Lifefin + Spam Endurance** | Simultaneous pre-GST DAG flooding, invalid-batch spam, and bypass load on physical Pi 5; RSS $\le \text{RSS}_{\text{op}} \le 6.054\text{ GiB}$ (6.5 decimal GB), 0 swap, honest commits recover via ACS |
| **G2** | **Credit-Window Saturation & Stall Recovery** | Stall execution while saturating admission; certification halts at $W_{\text{avail}}$; reserved $R_{\text{recov}}$ reconstructs stalled batch |
| **G3** | **24-Hour Persistent State-Bloat Griefing** | 20% QSR adversary maximizes new persistent keys and dust; active-state growth stays within §7 capacity invariant |
| **G4** | **Incomplete Dispersal & Reservation Exhaustion (B1)** | Byzantine assemblers flood uncertified reservations; $B_{\text{reserved}} + B_{\text{certified}} \le W_{\text{avail}}$, per-operator caps hold, abandoned tickets expire and release safely |
| **G5** | **Authenticated Recovery-Priority Flooding (B3)** | 20% Byzantine Pillars/Sentinels saturate `Class 0`; deduplication, per-peer caps, split sub-budgets, and 25 Mbps egress hold |
| **G6** | **Control Progress Under Suspended Payload (B2)** | Exhaust Horizon 2 via execution stall; Horizon 1 still completes epoch handoffs and ACS recovery without deadlock |
| **G7** | **Dynamic Plasma Oscillation Stress (M2)** | Alternating 100% spam and 0% idle sawtooth bursts with delayed feedback; damped convergence without honest lockout |
| **G8** | **24-Hour NVMe Endurance & Lifecycle Profiling (M4, M12, R4)** | Staged 500–4,000 blocks/s runs on physical Pi 5 including crash replay, snapshot install, and deferred compaction drain evaluated against the governing 150 decimal TB/year ceiling (9,513 down to 1,189 B/block) and $\le 12\text{ W}$ DC mean |
| **G9** | **Cross-Client Resource-Pressure Parity (B6)** | Go and Rust clients run under constrained RAM and distinct local cache/compaction policies; 100% identical canonical ordering and `StateRoot` |
| **G10** | **Normal <-> Degraded <-> Recovery Transitions** | Sentinel quorum offline -> bounded direct-Pillar `Degraded` mode inside 25 Mbps without skipping prior ordered batches -> clean recovery |
| **G11** | **State Expiry & Resurrection Under Archival Outage (B5)** | Expire inactive state while primary archival nodes are offline; verify witness resurrection availability, forged-proof rejection, and zero confiscation |
| **G12** | **Reservation Expiry vs. Delayed Certification Race (B7, R2)** | Deliver valid availability certificate right at/after canonical `maxCertifyOrder`; verify mutual exclusion, zero resurrection, anti-replay closure, and safe reclamation |
| **G13** | **24-Hour Control Operation with Payload Suspended (B8)** | Run Horizon 1 for 24 h with Horizon 2 paused; verify control-checkpoint compaction bounds RAM/disk while preserving all unresolved safety dependencies |
| **G14** | **Whole-System Memory Pressure Under Compaction & Recovery (B9, R3)** | Measure worst-case `MemAvailable`, kernel slabs, page cache, `mmap` PSS, and process RSS simultaneously under heavy compaction and recovery against 6.054 GiB ceiling; zero OOM-kill, zero swap |
| **G15** | **Go/Rust Canonical Parity Under Asymmetric Memory Pressure (B10)** | Subject one client to heavy memory pressure (`Pre-Order` drops and delayed execution) while the other runs unconstrained; verify 100% identical canonical state transitions |
| **G16** | **Adversarial Invalid-Batch Attribution Against Honest Lanes (M8, R5)** | Adversary submits cross-lane conflicting blocks and malformed transactions; verify availability signers are not slashed for unsigned execution validity and honest lanes are not erroneously throttled |
| **G17** | **Long-Term QSR Issuance vs. Persistent-State Capacity (M6)** | Simulate multi-year 5,000 QSR/day issuance, price swings, and grandfathered accounts against refundable deposit state ceilings |
| **G18** | **Plasma Stability Under Censored and Rejected Demand (M10)** | Inject heavy local mempool drops and selective censorship; verify diagnostic visibility while confirming local rejections cannot manipulate canonical Plasma prices |
| **G19** | **Recovery Authentication & Pre-Admission CPU Exhaustion (M9)** | Flood raw sockets with malformed and invalid-signature `Class 0` frames; verify pre-admission bounds protect authenticated recovery and consensus liveness |

For Impulse-Z, inherited references to Lifefin/ACS in G1/G6 denote the PS-SA candidate plus native transition qualification in §5; original Lifefin is separately tested source-native, not a normative FIN dependency. WP3 DKG fixtures are relevant only to source-native comparator profiles; Q2 must emit zero DKG or common-coin messages. All original gate IDs and criteria remain intact; stricter Q2-specific conditions above are conjunctive.

### 9.6 CR1–CR8 archival qualification (Volume III)

| Gate | Scope | Failure condition |
|---|---|---|
| CR1 | Assignment and codeword binding | Duplicate/forged shard index, invalid encoding accepted as canonical, wrong digest/range, or admissible fault coalition leaves insufficient rank |
| CR2 | Retention and bounded admission | Reservation oversubscription, uncharged in-flight or overlap, stale expiry release, storage beyond declared cap, or deletion of still-certified required data |
| CR3 | Repair correctness | Valid replacement cannot be obtained under source premises, wrong repair accepted, repair cannot meet declared capacity/service window, or insufficient independently available helpers |
| CR4 | Pruning | Mixed pruned/unpruned states, withheld Done, crash/restart or replay causes unsafe discard under claimed fault model; healthy-space target falsely relied on in degraded mode |
| CR5 | Epoch handoff | Old release precedes adequate durable new custody; canonical activation inconsistent; stale or equivocated evidence, mobile fault or interrupted reconfiguration breaks recoverability under declared model |
| CR6 | Independent verification | Any cold reader cannot recover and independently authenticate the complete required canonical native/Zeno/ZVM records, or proof alone is substituted for bytes needed by validation |
| CR7 | Physical and economic budget | Applicable inherited Pi/uplink/RSS/write/power limits fail; independent archive not viable under audited operator costs, degraded service or concentration; queue not stable at declared load |
| CR8 | Consensus composition | Altered eligibility/possession, order, liveness or consumer semantics; any ZC-01–10 failure or unapproved hybrid/authority change |

### 9.7 Pre-registered challengers and escalation

| Profile | Source-native first | Discriminator and stop rule |
|---|---|---|
| Q0 | Existing optimized P0/D0/H0 | Mandatory truth baseline; no inferred Go/Rust equivalence |
| Q1 | P0 + independent D1 | Transport only; fail if changes source eligibility/order or native finality |
| Q2 | Corrected Mysticeti-C, then compact, weighted, PS-SA recovery | Required proof sequence; no continuous hybrid or FastPath |
| Q3 | Starfish E4 then Starfish-Speed E5 | Encoded dissemination, weighted ACK and pending prefix proof; full-payload strong votes where required, no fragment-only substitution; compare role bytes, tail latency and recovery against Q2 |
| Q4 | Bluestreak native sparse | Weighted referenceability, leader concentration, claim/vote retrieval, burst and censorship; do not sparsify Q2 by deleting links |
| Q5 | Autobahn native lanes/cuts | Lane ownership, PoA and cut-prefix availability/fairness, domain context parity; independent lane/cut costs |
| Q6 | Original Narwhal–Tusk and original Mahi-Mahi separately | Certified and asynchronous controls with original assumptions; no claim Impulse-Z has their liveness or coin |
| Q9/R6 | R5 vs R6 archival only | Compare identical immutable segment fixtures, repair, actual dynamic handoff, full history rights and costs |

The selection rule of locked RFC-01 §9.1 [R1] is binding: compare Narwhal–Tusk, Bluestreak and Autobahn under source-native baselines and reasonable tuning; existing protocols or separately proved adaptations advance only after constitutional INV-01–08 obligations, weighted A and physical C required gates pass, with B400 reported regardless. B-only failure is not hybrid escalation evidence; any smaller cap or provisioned tier needs explicit reviewed scoped decision. **Custom hybrid escalation only if each of Narwhal–Tusk, Bluestreak and Autobahn has a demonstrated constitutional INV-01–05 incompatibility or independently reproduced failure of required weighted A or physical C under reasonable tuning.** Record evidence and remediation attempts. Missing proofs and one inefficient encoding are insufficient. A new hybrid requires separate composition proof, identical gates and governance; no inherited safety. Impulse-Z's specified Lifefin-inspired PS-SA composition is itself gated, not a waiver for further hybridization. If another protocol passes with superior matched resilience/cost/latency, compare honestly and recommend it instead; the charter selects an engineering candidate, not a winner.

### 9.8 Concrete pre-activation blocker register

| ID | Required evidence | Blocking scope |
|---|---|---|
| IZ-B01 | Exact Go/Rust pinned source and version registry; response pre-allocation call paths and Q0 parity | Q1/Q2 |
| IZ-B02 | D1 delivery and D0 inclusion, root shaper + protected service under adversarial load; independent H0 trust/bytes | Q1/Q2 |
| IZ-B03 | Source-native Mysticeti and LiDO Algorithm 4 exact executable mapping, formal artifact and equivalence proof | Q2 |
| IZ-B04 | Ordered-map encoding and weight conversion preserve source traversal and decision/round fairness; golden vectors | Q2 |
| IZ-B05 | Coin-free PS-SA external validity, view-change safety, bounded proofs/pacemaker, conditional termination and verifiable result; LiDO–native transition composition | Q2 |
| IZ-B06 | Exact bounded credit event ordering, control compaction, protected recovery allocation and source safe GC | Q2 |
| IZ-B07 | R5 native canonical custody lifecycle, rank/consistency, dynamic handoff, same-object R-EQ-A/B and historical rights; R6 separate proof | Q2 archival release |
| IZ-B08 | MomentumVM serial oracle, deterministic public cuts/time source, native time/acknowledgment/Plasma parity, Zeno/ZVM maintainer vectors and version allocation | Q2 |
| IZ-B09 | All physical/economic gates, including bounded unicast map-recovery storms, provider loss, write endurance, cold replay and full mixed role accounting | Phase-specific |
| IZ-B10 | Source-authorized activation, safe old/new authority transition, historical trust anchor, independent review and spork approval | Q2 |

All blockers OPEN. No exact activation heights, production version numbers, codeword implementation or cryptographic setup are invented. The state machines and wire proposals are normative *contracts*; explicitly source-bound primitive algorithms are not replaced by approximate pseudocode. This frozen engineering baseline must not be used as a runnable consensus implementation. Laboratory implementation and qualification are the next work packages, not production authorization.

### 9.9 Independent hostile review charter

Reviewers (including Neon) MUST challenge this document against the exact pinned sources and inherited gate tables. Verify arithmetic by executing Appendix A, then attempt to falsify each contract: concurrent budget reservation/cancellation and reconnect; malicious D1/route split; compact map with equivocating parents and weak order; direct/indirect disagreement and intermediate-round recovery; coin-free PS-SA view-change/late decision, backfill/transition and credit tick; protected service under full caps; certificate at expiry boundary; history pin/restart; malformed codeword, weighted quorum versus rank and interrupted handoff; same-object equivalence; parent-pinned execution, proof-witness independence, public cut time and domain completeness. Distinguish demonstrated defect, conditional counterexample, missing proof and unexecuted test. Stable IDs IZ-HR-01 onward; specify severity, exact section, assumptions, trace, required fix and acceptance test. Do not turn a named primitive or two AI reviewers' agreement into proof. Conclude ACCEPT/ACCEPT WITH MINOR REVISIONS/REVISE/REJECT as specification baseline only. No gate closes through prose acceptance. Round 2 MUST also challenge every IZ-HR disposition below, PS-SA evidence-chain bounds and lock/pacemaker completeness, ordered-exception representation and map pressure, transition tick, PublicCut time-set validity, and incremental R-EQ-A scope.

### 9.10 Reference and provenance register

**Inherited local research basis** (files supplied in this project, reopened in this pass; source audit evidence is inherited where stated):

- [R1] `Zenon_Architectural_Renaissance_v1.0(2).md`: RFC-00–05, especially RFC-01 §9.1, RFC-02 §§7/9, RFC-03 §§2–11, RFC-04 execution and RFC-05 release/verification; implementation reconciliation appendix.
- [R2] DAG Engineering Volume I: `01_The_Evolution_of_the_DAG_v1.0_tminusz(1).md` through `06_Architectural_Convergence_v1.0_tminusz(1).md`; original Momentum-Mahi conditional counterexamples, weighted and timing/availability evidence. Not production proofs.
- [R3] `Architectural_Discrimination_v1.0_tminusz(1).md` (Volume II): source pinned serialization, ZC and WP registers, physical screens and weighted fixtures.
- [R4] `The_Architecture_of_Dissemination_Volume_III_v1.0_tminusz.md`: candidate register, R5/R6 leading coefficients, H0/H1, SSEL and CR gates; assembly status as supplied, not claim of independently accepted production design.
- [R5] `Momentum_Mahi_v4_Hostile_Review_v1.0_tminusz.md` and `01_Momentum_Mahi_Consensus_Reconciliation_v1.0_tminusz.md`: conditional safety, recovery, authority-domain and semantic identity lessons. ER01 acceptance is prose baseline only. G1–G8 there remain OPEN.

**Primary external sources and pins** (source links, not assertion of build verification):

- [S1] Babel et al., [Mysticeti v6](https://arxiv.org/abs/2310.14821v6), NDSS 2025; [source committee](https://github.com/MystenLabs/mysticeti/blob/faf62c20bf0ea03d4a6b85e458487c52c6c43bad/mysticeti-core/src/committee.rs), inherited blob `4a4089807da0c0bd56d19a2a18555e693d5318a2`. Source-native controls mandatory; exact source version and reference-order rule recheck WP0.
- [S2] Qiu et al., [Mechanized Safety and Liveness Proofs for Mysticeti under LiDO-DAG, IEEE S&P 2026](https://www.computer.org/csdl/proceedings-article/sp/2026/606500a149/2bojvcxTanK), [paper](https://flint.cs.yale.edu/flint/publications/sp26.pdf), [artifact](https://zenodo.org/records/17345693). Fresh indexed Algorithm 4 and §4 text checked (including GCT, the undecided j−2 guard and 2Δ timer); full PDF inaccessible in this pass; Rocq artifact not run.
- [S3] Zhang et al., [Liveness Attacks on DAG-based BFT and A Generic Solution v4](https://arxiv.org/html/2511.15936v4), §§5/7/8 and C/D. Fresh HTML source inspected; no native implementation or proof execution.
- [S4] Duan et al., [FIN, CCS 2023 / ePrint 2023/154](https://eprint.iacr.org/2023/154), common coin/election assumption and threshold PRF implementation sensitivity; fresh source excerpts checked; excluded from normative Q2; source-native comparator only.
- [S5] Danezis et al., [Walrus v4](https://arxiv.org/abs/2505.05370v4), [source](https://github.com/MystenLabs/walrus); leading coefficients inherited from Volume III; exact source and code version OPEN.
- [S6] Locher & Pignolet, [Low-space/communication AVID](https://arxiv.org/abs/2608.24636v2), §3 and table 1 as audited in Volume III. Dynamic handoff not inherited.
- [S7] [Starfish ePrint 2025/567](https://eprint.iacr.org/2025/567), [IIP-2](https://iotaledger.github.io/IIPs/iips/IIP-0002/iip-0002.html), [IIP-12 Starfish-Speed](https://iotaledger.github.io/IIPs/iips/IIP-0012/iip-0012.html), [research harness](https://github.com/iotaledger/starfish), [Bluestreak ePrint 2026/898](https://eprint.iacr.org/2026/898), [Autobahn v4](https://arxiv.org/html/2401.10369v4), [Mahi-Mahi v2](https://arxiv.org/abs/2410.08670v2); exact challenger pins and source-native profiles inherited from [R2–R4], freeze full source before comparing. No new performance claim.
- [S8] [Zenon Consensus Upgrade v4](https://github.com/0x3639/zenon-consensus-upgrade/commit/e59730ae0a59ae3c62cc815de264ca5cb67e3ddd); [DeeZ's proposal site](https://0x3639.com/zenon-consensus-upgrade/). Existing review evidence only.
- [S9] [Ethereum Paris Engine API](https://github.com/ethereum/execution-apis/blob/32fae20be73cdecc8881559682f533ec371e17d3/src/engine/paris.md); inherited pinned source strict-parent timestamp rule. Actual ZVM source OPEN.
- [S10] NIST [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). Parameter-specific Q horizon only.

- [S11] Castro & Liskov, [Practical Byzantine Fault Tolerance](https://www.usenix.org/conference/osdi-99/practical-byzantine-fault-tolerance), OSDI 1999; also [2002 PBFT and Proactive Recovery](https://doi.org/10.1145/571637.571640). View-change prepared-certificate approach rechecked using indexed source excerpts; no full proof or implementation execution. PS-SA is a proposed single-instance signed subset adaptation, not the published protocol or inherited theorem.

### 9.11 Scope and status

v0.1 reopened local research documents and inspected selected external primary text or excerpts; v0.2 reopened the full v0.1 specification and harness, applied ZDC-IZ-HR-001, and checked indexed PBFT view-change source material; no fresh Go/Rust client source archive, Zeno/ZVM implementation, full LiDO artifact, RedStuff/2D AVID implementation or FIN artifact built; no cryptographic proof, model checker, network simulation or physical benchmark run. Original Appendix A harness is retained and rerun; supplemental v0.2 fixtures are in Appendix B. No native consensus simulation, model checker or physical benchmark was run. The proposed header, protocol messages, local quotas, class budgets and threshold/schedule choices are design decisions for hostile review, not established upstream encodings. No repository writes or activation. Source pinning, canonical order/credit and time mapping and compatible bounded recovery are explicit unresolved engineering seams; the document freezes desired interfaces only after review, not proof results.

### 9.12 ZDC-IZ-HR-001 disposition — v0.1 → v0.2

| Finding | Independent assessment and change | Status / falsification |
|---|---|---|
| IZ-HR-01 Critical | Accept incompatible normative dependency; v0.1 already blocked activation, so not proof of deployed failure. FIN removed; §5.3–5.4 proposes coin-free one-shot PS-SA with explicit prepared/commit and view-change rules. | Design correction; safety, pacemaker, proof-space and native composition OPEN (IZ-B05, G1/G6). |
| IZ-HR-02 Critical | Accept sequence loss and resource exposure as conditional. Ordered-exception map preserves exact strong/weak order; no explicit broadcast; all full map replies metered. No claim withholding necessarily forces a given rate. | Contract corrected; source conformance and adversarial EC04 OPEN (B04/B09). |
| IZ-HR-03 Critical | Accept undefined ordinal/timing coupling. Canonical transition tick after eligible ordered events, expiry before next ordinal, no resurrection; remove automatic expiry-only penalties globally, stronger than recovery exception. | Contract corrected; source completeness, canonical log and adversarial G12 OPEN (B06). |
| IZ-HR-04 Major | Accept missing deterministic time and latency tradeoff. Ordered marker with quorum sample-set lower weighted median, no clamp; public-boundary native finality explicit. | Proposed rule; freshness/empty-cut/legacy semantics, ZC-04/08 and timing OPEN (B08). |
| IZ-HR-05 Major | Accept residual budget conflict; 6+5+9 includes payload repair, not all control. Zero routine relay profile, hierarchical cap + sliding-window policing, reduced-rate degraded profile. | Arithmetic confirmed; WP1 physical test OPEN (B02/B09). |
| IZ-HR-06 Major | Accept omitted cost; incremental R-EQ-A scope with retained base/history, same-object verification and explicit provisional incremental budgets. | Scope corrected; CR7/S07/S14 live verification, full snapshot and actual residual OPEN (B07/B09). |
| IZ-HR-07 Minor | Accept ambiguity; literal ASCII domain and fixed-width BE fields, rejection sampling preserved; golden vector added. | Local vector executed; Go/Rust byte conformance OPEN (B04). |

Independent qualification of review: Neon requests a completed deterministic ACS trace; Appendix B exercises only small local predicates and a happy-path symbolic trace, not native consensus or liveness. No gate is declared passed. Its suggested median clamp could introduce clock drift; its exception-only cooldown leaves ordinary exclusion unfair; its blanket explicit mode replacement must retain every source-ordered strong version. The revised design makes these decisions explicitly. v0.1 arithmetic and output retained unchanged as historical conditional screens; updated wire overhead is separately accounted, not claimed included. All 55 inherited gates retained, with additional acceptance tests above. At the time of v0.2 drafting, no claim was made that these changes proved the resulting protocol or that external reviewers had accepted v0.2. The subsequent review disposition is recorded in §9.13.

### 9.13 ZDC-IZ-HR-002 — accepted specification and freeze record

**Review provenance:** User-supplied Neon independent hostile review and closure audit of v0.2, review ID `ZDC-IZ-HR-002`. Reviewer verdict: ACCEPT (specification baseline, ready for v1.0 freeze). This is AI-assisted engineering review, not maintainer approval, an independently verified formal theorem, or third-party security certification.

| Finding | Round 1 severity | Round 2 disposition | Remaining qualification |
|---|---|---|---|
| IZ-HR-01 | Critical | CLOSED (specification): FIN removed from normative Q2; PS-SA substituted as a proposed, coin-free design | IZ-B05 and native composition remain OPEN |
| IZ-HR-02 | Critical | CLOSED (specification): exact ordered reference representation and bounded unicast repair | Codec/source parity and EC04 remain OPEN |
| IZ-HR-03 | Critical | CLOSED (specification): canonical credit ordinal and transition tick, no expiry-only cooldown | G12, native recovery/credit composition remain OPEN |
| IZ-HR-04 | Major | CLOSED (specification): ordered time sets and public-cut finality boundary | ZC-04/ZC-08, clock/freshness and latency qualification remain OPEN |
| IZ-HR-05 | Major | CLOSED (specification): shared control cap and zero routine relay reference profile | WP1 measured shaping, protected service and reduced-rate fallback remain OPEN |
| IZ-HR-06 | Major | CLOSED (specification): incremental R-EQ-A scope and proposed budgets | CR7, S07/S14 and actual physical overhead remain OPEN |
| IZ-HR-07 | Minor | CLOSED (specification): fixed-width leader preimage and golden vector | Independent cross-client byte conformance remains OPEN |
| IZ-HR-08 | Observation | LOGGED for WP3: recovery view-leader clustering in unequal-weight committees | OPEN; no schedule change in freeze |
| IZ-HR-09 | Observation | LOGGED for WP0/WP2: literal leader hash domain differs from generic H helper | OPEN for Go/Rust conformance; no schema change in freeze |

**Independent qualification of HR-08.** The two-tier diagnostic regimes in §2.1 permit at most 49, 79 and 159 low-weight Byzantine identities respectively under the strict fault-weight bound (A, C, B). With the frozen cyclic identity leader schedule, a contiguous arrangement can therefore produce that many consecutive faulty-leader views; after at most that many such identities a correct leader appears, provided views actually advance. This is an opportunity bound, not a termination theorem or latency bound. A deterministic hashed permutation may change observed clustering but does not in itself improve a worst-case adversarial bound: a public schedule and adversarial roster/corruption selection must be considered. A stake-weighted replacement also requires proof and versioned review. Keep the frozen schedule until WP3 establishes pacemaker, fair-service, leader opportunity and bounded evidence properties under the same fault model. No random coin or DKG is authorized by this note.

**HR-09 conformance obligation.** Keep the raw 12-byte ASCII domain `IZ/leader/v1` separate from the length-prefixed generic `H` helper. Cross-client positive golden vectors and negative vectors using the generic prefix, wrong widths, endianness and trailing bytes are required. Appendix B remains the unchanged reference fixture.

**Freeze integrity:** v1.0 changes only publication metadata, scope wording and this review record; it does not silently amend algorithms, parameters, wire schemas or gate definitions. Appendices A/B and all 55 inherited gate rows are retained from accepted v0.2. Both standalone Python harnesses were rerun at freeze; stdout matched the archived expected outputs byte-for-byte. All six entries in the v0.2 manifest and the prior ZIP integrity verified locally. These checks do not constitute formal proof or hardware qualification. See separate freeze receipt and WP0 starter for current evidence acquisition.

**Open-gate declaration:** IZ-B01–IZ-B10, WP0–WP7, ZC-01–10, SSEL-01–10, G1–G19 and CR1–CR8 remain OPEN. Specification acceptance establishes a stable target for engineering experiments only. No Go/Rust integration patch, mainnet change, spork approval, formal-proof execution or physical benchmark is implied. New substantive defects require a versioned erratum/revision and targeted hostile review; no silent mutation of v1.0.

## 10. Appendix A — executable arithmetic and minimal fixtures

Run `python3 Impulse_Z_checks_v0.1.py` (standard library only; unchanged from v0.1). The script below is identical to the companion file. It prints exact rational-derived model values and verifies strict quorum bounds, two-tier honest witness counts and basic arithmetic; it does not simulate consensus or prove cryptographic/recovery safety. The embedded output follows. A difference in output is a reproducibility failure; agreement on arithmetic does not qualify any protocol gate.

```python
#!/usr/bin/env python3
"""ZDC-SPEC-IMPULSEZ-001: arithmetic only; no consensus/physical tests."""
from fractions import Fraction as F
from math import ceil, floor, comb
from hashlib import sha256
from itertools import combinations
H=F(115,100); DAY=86400; YEAR=365*DAY; L=2148000; N=400

def mbps(b): return F(b)*8*H/10**6
def out(label,v): print(f'{label}: {float(v):.6f}')
def fixture(n,top):
    h=n//10; l=n-h; a=top/h; b=(1-top)/l
    # exact integer weight units
    from math import lcm
    d=lcm(a.denominator,b.denominator); return h,l,int(a*d),int(b*d),d

def weighted(n,top):
    h,l,a,b,W=fixture(n,top); q=2*W//3+1; fault=(W-1)//3
    # maximum admissible faulty weight for each remaining high/low count
    table=[[0]*(l+1) for _ in range(h+1)]
    for i in range(h+1):
        for j in range(l+1):
            v=i*a+j*b
            table[i][j]=max(v if v<=fault else 0,table[i-1][j] if i else 0,table[i][j-1] if j else 0)
    min_q=min(i+j for i in range(h+1) for j in range(l+1) if i*a+j*b>=q)
    min_h=min(i+j for i in range(h+1) for j in range(l+1) if i*a+j*b+table[h-i][l-j]>=q)
    assert 2*q-W>fault and W-fault>=q
    print(f'N={n} high={a} low={b} W={W} Q={q} Fmax={fault} min_q_ids={min_q} min_honest_ids={min_h}')
    return min_h
assert [weighted(n,p) for n,p in [(100,F(2,5)),(200,F(1,4)),(400,F(1,4))]]==[9,42,82]
for f in range(1,101):
    n=3*f+1; q=2*f+1; assert 2*q-n>f
for p in (250,1000,2000):
    rate=690*p; out(f'{p} pay/s native Mbps',mbps(rate)); out('raw TB/day',F(rate*DAY,10**12)); out('host write B/block ceiling',F(150*10**12,YEAR*2*p))
B=mbps(L); assert B==F('19.7616'); out('mixed Mbps',B)
out('mixed residual after 2 Mbps reserve',25-2-B)
for n in (100,200,400):
    q=2*n//3+1
    for w in (0,2,8):
        size=160+ceil(n/8)+32+32*w
        out(f'N{n} compact w{w} Mbps/direction',mbps((n-1)*4*size))
    out(f'N{n} explicit parent digest only Mbps',mbps((n-1)*4*q*32))
    out(f'N{n} compact bitmap+root only Mbps',mbps((n-1)*4*(ceil(n/8)+32)))
    for fan in (4,8):
        out(f'N{n} fan{fan} native 25 pay/s',fan*mbps(25*690)); out(f'fan{fan} max native pay/s with 17 Mbps reserved',F(8,1)/(fan*mbps(690)))
for sig in (2420,3309): out(f'PQ {sig}B signature alone raw Mbps at 4000 blocks/s',F(sig*4000*8,10**6))
# Archive + disjoint relay traffic (same 100-slot source-native leading coefficients).
D=N*B; S=100; A=S-ceil(S*F(1,10)); skew=F(5,4); reserve=2; U=F(4,5)
H30=L*DAY*30
inter=B*(S-1)
for name,exp,d,a in [('none',0,0,0),('R5',F(9,2),7,F(75,1000)),('R6',3,6,F(45,1000))]:
    Q=D+d*B+mbps(F(10)*a*H30/DAY)
    out(name+' final-hop+archive Mbps, no loss',reserve+Q/S)
    out(name+' loss/skew',reserve+skew*Q/A)
    out(name+' loss/skew/headroom',reserve+skew*Q/A/U)
    out(name+' with interworker loss/skew/headroom',reserve+skew*(Q+inter)/A/U)
    if exp:
        for days in (30,90,365): out(f'{name} {days}d storage TB',F(exp*L*DAY*days,10**12))
        out(name+' 30d single target 24h repair Mbps',mbps(a*H30/DAY))
        out(name+' 90d single target 24h repair Mbps',mbps(a*H30*3/DAY))
        out(name+' 10 replacements plus initial transfer TB/30d',F(H30*(d+10*a)*H,10**12))
    # minimal installed endpoints for conserved Q, with 10% loss, skew, headroom, 200 Mbps
    need=ceil(skew*Q/((200-reserve)*U)); s=need
    while s-ceil(s*F(1,10))<need: s+=1
    assert s-ceil(s*F(1,10))>=need
    out(name+' minimum endpoints at 200 Mbps (without interworker)',s)
Dagg=F(D*10**6*30*DAY,8*10**12); out('30d final-hop TB framed',Dagg)
for c in (F(1,2),2,10): out(f'variable cost c={c}',c*Dagg)
for days,u in ((30,7),(30,30),(90,30)):
    out(f'cold replay {days}/{u} ingress Mbps',mbps(L*(1+F(days,u))))
for link in (100,25):
    mu=min(F(link*10**6,8)/H,3000000); assert mu>L
    out(f'30d backlog days link {link}, CPU 3MB/s',F(30*L,mu-L))
out('6.5 decimal GB in GiB',F(6500000000,2**30)); out('16 MiB/s Mbps',F(16*2**20*8,10**6))
out('4000 blocks/s 345 B raw writes TB/year',F(4000*345*YEAR,10**12))
out('serial 1000-block stage budget ms',F(3,4)*1000/4000*1000)
# Example idempotency and credit expiry boundary: arithmetic/logical fixture only.
for deadline in range(1,10):
    for order in range(1,15): assert (order<=deadline) != (order>deadline)
print('PASS: arithmetic assertions only; no protocol, cryptographic, or physical qualification')
```

### A.1 Executed output

```text
N=100 high=6 low=1 W=150 Q=101 Fmax=49 min_q_ids=51 min_honest_ids=9
N=200 high=3 low=1 W=240 Q=161 Fmax=79 min_q_ids=121 min_honest_ids=42
N=400 high=3 low=1 W=480 Q=321 Fmax=159 min_q_ids=241 min_honest_ids=82
250 pay/s native Mbps: 1.587000
raw TB/day: 0.014904
host write B/block ceiling: 9512.937595
1000 pay/s native Mbps: 6.348000
raw TB/day: 0.059616
host write B/block ceiling: 2378.234399
2000 pay/s native Mbps: 12.696000
raw TB/day: 0.119232
host write B/block ceiling: 1189.117199
mixed Mbps: 19.761600
mixed residual after 2 Mbps reserve: 3.238400
N100 compact w0 Mbps/direction: 0.746856
N100 compact w2 Mbps/direction: 0.980021
N100 compact w8 Mbps/direction: 1.679515
N100 explicit parent digest only Mbps: 7.811021
N100 compact bitmap+root only Mbps: 0.163944
N100 fan4 native 25 pay/s: 0.634800
fan4 max native pay/s with 17 Mbps reserved: 315.059861
N100 fan8 native 25 pay/s: 1.269600
fan8 max native pay/s with 17 Mbps reserved: 157.529931
N200 compact w0 Mbps/direction: 1.589134
N200 compact w2 Mbps/direction: 2.057819
N200 compact w8 Mbps/direction: 3.463874
N200 explicit parent digest only Mbps: 31.401882
N200 compact bitmap+root only Mbps: 0.417422
N200 fan4 native 25 pay/s: 0.634800
fan4 max native pay/s with 17 Mbps reserved: 315.059861
N200 fan8 native 25 pay/s: 1.269600
fan8 max native pay/s with 17 Mbps reserved: 157.529931
N400 compact w0 Mbps/direction: 3.553334
N400 compact w2 Mbps/direction: 4.493059
N400 compact w8 Mbps/direction: 7.312234
N400 explicit parent digest only Mbps: 125.453261
N400 compact bitmap+root only Mbps: 1.204022
N400 fan4 native 25 pay/s: 0.634800
fan4 max native pay/s with 17 Mbps reserved: 315.059861
N400 fan8 native 25 pay/s: 1.269600
fan8 max native pay/s with 17 Mbps reserved: 157.529931
PQ 2420B signature alone raw Mbps at 4000 blocks/s: 77.440000
PQ 3309B signature alone raw Mbps at 4000 blocks/s: 105.888000
none final-hop+archive Mbps, no loss: 81.046400
none loss/skew: 111.786667
none loss/skew/headroom: 139.233333
none with interworker loss/skew/headroom: 173.198583
none minimum endpoints at 200 Mbps (without interworker): 70.000000
R5 final-hop+archive Mbps, no loss: 86.876072
R5 loss/skew: 119.883433
R5 loss/skew/headroom: 149.354292
R5 with interworker loss/skew/headroom: 183.319542
R5 30d storage TB: 25.054272
R5 90d storage TB: 75.162816
R5 365d storage TB: 304.826976
R5 30d single target 24h repair Mbps: 44.463600
R5 90d single target 24h repair Mbps: 133.390800
R5 10 replacements plus initial transfer TB/30d: 49.621378
R5 minimum endpoints at 200 Mbps (without interworker): 75.000000
R6 final-hop+archive Mbps, no loss: 84.899912
R6 loss/skew: 117.138767
R6 loss/skew/headroom: 145.923458
R6 with interworker loss/skew/headroom: 179.888708
R6 30d storage TB: 16.702848
R6 90d storage TB: 50.108544
R6 365d storage TB: 203.217984
R6 30d single target 24h repair Mbps: 26.678160
R6 90d single target 24h repair Mbps: 80.034480
R6 10 replacements plus initial transfer TB/30d: 41.297792
R6 minimum endpoints at 200 Mbps (without interworker): 74.000000
30d final-hop TB framed: 2561.103360
variable cost c=1/2: 1280.551680
variable cost c=2: 5122.206720
variable cost c=10: 25611.033600
cold replay 30/7 ingress Mbps: 104.454171
cold replay 30/30 ingress Mbps: 39.523200
cold replay 90/30 ingress Mbps: 79.046400
30d backlog days link 100, CPU 3MB/s: 75.633803
30d backlog days link 25, CPU 3MB/s: 113.173488
6.5 decimal GB in GiB: 6.053597
16 MiB/s Mbps: 134.217728
4000 blocks/s 345 B raw writes TB/year: 43.519680
serial 1000-block stage budget ms: 187.500000
PASS: arithmetic assertions only; no protocol, cryptographic, or physical qualification
```


## Appendix B — v0.2 supplemental executed fixtures

`python3 Impulse_Z_revision_checks_v0.2.py` (standard library). The original Appendix A and output are unchanged. These are local arithmetic and isolated predicates, not a source-native agreement trace, a verified pacemaker, a network shaper, clock service, real client, or physical benchmark. The leader golden vector is a fixed manifest-hash fixture (not a real committee manifest).

```python
#!/usr/bin/env python3
"""Local deterministic fixtures only: NOT a native consensus, codec, network or DB implementation."""
from hashlib import sha256
from struct import pack
from fractions import Fraction as F
from itertools import permutations, combinations
from math import floor

H=lambda tag,body: sha256(pack('>H',len(tag))+tag.encode('ascii')+body).digest()
manifest=bytes(range(32))
pre=b'IZ/leader/v1'+manifest+pack('>QQHI',1,2,3,0)
x=sha256(pre).digest()
assert len(pre)==66
assert x.hex()=="a598377f16a09754645ce86baa4578e8129f53f47fd6dff997e1fb4232e48a03"
# fixed expected digest cross-checked below; fixture schedule uses weights 6,1,1,1.
weights=[6,1,1,1]; W=sum(weights); limit=(2**256//W)*W
assert int.from_bytes(x,'big')<limit
r=int.from_bytes(x,'big')%W
leader=next(i for i in range(len(weights)) if sum(weights[:i+1])>r)
assert (r,leader)==(3,0)
print('leader preimage',pre.hex()); print('leader digest',x.hex()); print('leader draw/index',r,leader)

# Reference-order commitment: bitmap equality is insufficient.
a,b,c=[bytes([i])*32 for i in (1,2,3)]
entries=[(0,a),(0,b),(1,c)]
def parents(es): return H('IZ/parents/v2',pack('>H',len(es))+b''.join(pack('>H',i)+d for i,d in es))
def bitmap(es): return sum(1<<(7-i) for i in set(i for i,d in es))
assert bitmap(entries)==bitmap([entries[1],entries[0],entries[2]])==192
assert parents(entries)!=parents([entries[1],entries[0],entries[2]])
roots={parents(es) for es in permutations(entries)}; assert len(roots)==6
print('ordered-map permutations',len(roots),'distinct roots; bitmap unchanged')

# One-shot subset agreement happy path / view-change selection only.
# Not a simulation; treats votes/evidence as valid by assumption.
q=3; ids=set(range(4)); proposals=(0,1,2)
assert len(proposals)==q and len(set(proposals))==q
quorums=list(map(set,combinations(ids,q)))
assert all(len(a&b)>1 for a in quorums for b in quorums)
def select(vcs,fresh):
    assert len({i for i,v,d in vcs})>=q
    prepared=[(v,d) for i,v,d in vcs if v is not None]
    if not prepared:return fresh
    highest=max(v for v,d in prepared)
    vals={d for v,d in prepared if v==highest}
    if len(vals)!=1:raise ValueError('conflicting highest prepared evidence')
    return vals.pop()
assert select([(0,None,None),(1,0,'A'),(2,1,'B')],'C')=='B'
assert select([(0,None,None),(1,None,None),(2,None,None)],'C')=='C'
try:select([(0,1,'A'),(1,1,'B'),(2,None,None)],'C');raise AssertionError
except ValueError:pass
print('PS-SA symbolic: valid set, 3 prepares, 3 commits; highest prepared selection; no coin messages; NOT a consensus trace')

# Canonical individual event ordinal and one tick; model expiry before each event.
def trace(events,deadline):
    state='Reserved'; ordinal=0; seen=set(); penalties=0
    for kind,identity in events:
        if identity in seen:continue
        seen.add(identity); ordinal+=1
        if state=='Reserved' and deadline<ordinal:state='Expired'
        if kind=='cert' and state=='Reserved' and ordinal<=deadline:state='Certified'
    return state,ordinal,penalties
assert trace([('tick','t'),('cert','c')],2)==('Certified',2,0)
assert trace([('tick','t'),('cert','c')],1)==('Expired',2,0)
assert trace([('tick','t'),('tick','t'),('cert','c')],2)==('Certified',2,0)
assert trace([('cert','c'),('tick','t')],1)==('Certified',2,0)
assert trace([],1)==('Reserved',0,0)
print('credit fixtures 5: exact boundary, late, duplicate tick, certified retention, no local-time expiry; no expiry-only penalty')

# Weighted lower median, ordering, duplicate and parent guards.
def cut_time(samples,weights,parent):
    assert len({i for i,t in samples})==len(samples)
    assert all(t>parent for i,t in samples)
    total=sum(weights[i] for i,t in samples)
    assert 3*total>2*sum(weights)
    acc=0
    for i,t in sorted(samples,key=lambda z:(z[1],z[0])):
        acc+=weights[i]
        if 2*acc>=total:return t
samples=[(0,101),(1,102),(2,103),(3,999999)]
for ss in permutations(samples):assert cut_time(ss,[1]*4,100)==102
for invalid in [[(0,100),(1,102),(2,103)],[(0,101),(0,102),(2,103)]]:
    try:cut_time(invalid,[1]*4,100);raise RuntimeError('bad time set accepted')
    except AssertionError:pass
assert cut_time([(0,101),(1,102),(2,103)],[2,2,1,1],100)==102
print('PublicCut fixtures: 24 permutations, duplicate/stale rejection, weighted median; NOT a clock or execution test')

# Budget arithmetic; these are ceilings, not measured service.
root=F(25); ctl=F(15); floors=2+2+3; mix=F('19.7616')
assert 6+9==ctl and root-floors==18 and mix>root-floors
print('root residual at simultaneous floors Mbps',root-floors)
print('full-copy shortfall Mbps',float(mix-(root-floors)))
L=2148000; yr=365*86400
assert L*10==21480000 and L*60==128880000
print('mixed segment MB 10s/60s',L*10/1e6,L*60/1e6)
print('R-EQ-A CPU ns/raw B',round(.25/L*1e9,6))
print('R-EQ-A incremental write TB/year',500000*yr/1e12)
print('total and residual MB/s',round(150e12/yr/1e6,9),round(150e12/yr/1e6-.5,9))
print('mixed raw TB/year',L*yr/1e12)
print('PASS: local arithmetic and synthetic predicates only; all implementation/proof/physical gates OPEN')
```

### B.1 Executed output

```text
leader preimage 495a2f6c65616465722f7631000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f00000000000000010000000000000002000300000000
leader digest a598377f16a09754645ce86baa4578e8129f53f47fd6dff997e1fb4232e48a03
leader draw/index 3 0
ordered-map permutations 6 distinct roots; bitmap unchanged
PS-SA symbolic: valid set, 3 prepares, 3 commits; highest prepared selection; no coin messages; NOT a consensus trace
credit fixtures 5: exact boundary, late, duplicate tick, certified retention, no local-time expiry; no expiry-only penalty
PublicCut fixtures: 24 permutations, duplicate/stale rejection, weighted median; NOT a clock or execution test
root residual at simultaneous floors Mbps 18
full-copy shortfall Mbps 1.7616
mixed segment MB 10s/60s 21.48 128.88
R-EQ-A CPU ns/raw B 116.387337
R-EQ-A incremental write TB/year 15.768
total and residual MB/s 4.756468798 4.256468798
mixed raw TB/year 67.739328
PASS: local arithmetic and synthetic predicates only; all implementation/proof/physical gates OPEN
```
