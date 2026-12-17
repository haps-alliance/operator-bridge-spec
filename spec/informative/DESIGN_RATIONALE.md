# HATM PSI v1.0 — Design rationale

> **Read with the date in mind.** Most of this document is the reasoning behind the draft series as it stood at draft.17, moved here verbatim so the specification could be cut to requirements. Where a later change superseded a value, the final section, *Changes at release candidate 1*, governs: bands are 1,000 m (not 1,219.2 m), signatures are ECDSA P-256 (not Ed25519), there is one derived canary (not two forms), scalars are random per session (not derived per pair per cycle), buckets are absolute, and the interval is a per-pair annex value. Section numbers in the body are draft.17's; rc.1's differ (sessions §9, failure §10, audit §11, conformance §13). *The joining model*, the last section, was added to release candidate 1 before it was shared: sponsored introductions, the index as the per-operator annex, implicit pairs, the shadow week.

**Informative.** Nothing in this document is normative. The specification
(`HATM_PSI_SPEC_v1.0.md`, revision 1.0.0, whose text is that of 1.0-rc.2) and its authorization extension
govern; this document records why they say what they say. Section headings name the
section of the specification each part explains; where a heading names a section of
the draft.17 text that rc.1 restructured, the rc.1 location is given in parentheses.

---

## Front matter: two versions, and what changed from v0.4.6

**Document revision `1.0-draft.17`; wire version `1.0`.** The two are versioned
separately, deliberately — v0.4.x carried a document version (0.4.6) that diverged
from its wire constant (0.4.0), and the lesson is kept:

- The **wire version** is what implementations speak. It appears in every request
  (§7.1), in the endpoint path (§7), and in the hash domain-separation tag (§3.2).
  It changes **only** on a breaking change, and a change to it obsoletes every
  conformance claim.
- The **document revision** (`1.0-draft.N` while unadopted) tracks the editorial
  back-and-forth of this text. It never appears on the wire, and bumping it changes
  no implementation. On adoption the document becomes `1.0.0`; later editorial
  corrections advance `1.0.x` with the wire version untouched.

A reviewer citing this document should cite the document revision; an implementation
declares only the wire version.

Every row below is a breaking change; that is what a replacement is for. Rationale
lives in the section named.

| Area | v0.4.6 | v1.0 | § |
|---|---|---|---|
| Participants | Two named operators | N operators; N(N−1)/2 independent bilateral exchanges; roles from lexicographic pair ordering + cycle parity | §6.2 |
| Group | RFC 3526 Group 14 (2048-bit MODP), bespoke hash-to-element | **ristretto255**, hash-to-group per RFC 9380 — standard vectors, audited implementations, ~8× smaller elements | §2 |
| Key derivation | Per cycle | Per **pair** per cycle at draft.17 (random per session at rc.1) — prevents colluding peers linking one party's elements across pairs | §2.1 |
| Parameter binding | None — mismatched parameters fail silently | Parameter digest bound into the hash domain separation; a mismatch is a loud first-cycle canary failure | §3.2 |
| Declaration rule | Fixed pad after quantisation: `grid_disk(cell, 1)` ring, two overlapping bands | **Coverage obligation**: declare every element the craft's uncertainty volume touches; construction is each party's own choice; ring-1 demoted to an informative example | §4.1 |
| Altitude bands | 4,000 ft wide on a 2,000 ft **overlapping** stride | **Disjoint partition**, 1,219.2 m (4,000 ft) at draft.17 — 1,000 m at rc.1, with a normative floor on assumed altitude uncertainty replacing the overlap's built-in margin | §4, §4.1 |
| Altitude reference | Pressure altitude, 1013.25 hPa | **WGS84 ellipsoidal height** — GNSS-native (~±15 m); pressure-derived height prohibited as primary source, removing the ISA-conversion divergence | §4 |
| Declaration semantics | Where each craft is **now** | Where each craft **could be within the coming hour**: elements gain a cycle-relative time bucket (one bucket in v1.0). Current position + drift envelope is a fully conforming construction — **no forecasting required** — and raising the bucket count later is an annex change, not a wire revision | §3.1, §4.1 |
| Declaration cap | Negotiated constants (12,288 / 2,048) | A **formula** of fleet size and coverage policy; fleet growth does not reopen negotiation | §5 |
| Self-test | None — a broken exchange and an empty sky were indistinguishable | **Mutual canaries** every cycle (cell + position forms) at draft.17 — one derived canary at rc.1; a miss is its own outcome, `CANARY_FAILED` | §6.8, §11 |
| Authentication | Static bearer tokens (O(N²) secrets, no proof of authorship) | **Ed25519 message signatures** (RFC 9421) at draft.17 — ECDSA P-256 at rc.1, pinned JWKS discovery, non-repudiation; tokens and mTLS removed | §8 |
| Authorization | None | **State-signed assertions**, verified offline; jurisdiction filtering with a mutual-set digest check; in v1.0 issued by a stand-in Demonstration Authority — only the signer is not real | §9 |
| Error contract | One code could cover two causes; retryability inferred from HTTP status | Distinct causes get distinct codes; **retryability explicit per code**; normative evaluation order; `message` must not restate `code` | §7.5, §7.6 |
| Conformance | Positive-path vectors only; conformance asserted once, by email | Requirement ids throughout; vectors for **every error-table row**; build id + suite version on `/health`; a defined onboarding procedure | §0.1, §7.4, §14 |
| API paths | `/hatm/v0/` | `/hatm/v1/`; message shapes additionally published as OpenAPI (normative for structure) | §7 |
| Version transitions | Unspecified | **Per-pair negotiation**: versions advertised on `/health`, the active version recorded per pair in the annex, paths carry the version so successors coexist. Specified now because it cannot be retrofitted into a running multi-party system | §7.1.1 |

Unchanged, deliberately: the three-message commutative exchange itself, H3
resolution 3, five-minute cycles, synchronous transport, and the rule that a failed
exchange is recorded as unknown — never as an empty sky.

---

## §2 Cryptographic parameters

**Rationale (informative).** ristretto255 with RFC 9380 replaces a bespoke
hash-to-element procedure that every pair of implementations had to reproduce byte for
byte. The standardised construction brings official test vectors and audited
implementations in multiple languages. The performance gain is measured, not
estimated: a demonstration-phase benchmark on the reference 2-vCPU shape — verified
against RFC 9496 Appendix A vectors before any timing — measured **6.9× throughput**
over the v0.4.x group, uniform from 8,000 to 50,000 elements, and **7.4× smaller
single-encrypted elements on the wire**. In absolute terms: 12,288 elements in
0.73 s serial and 50,000 in 2.9 s, against a 5 s response-time target — which
removes the latency argument against larger declaration caps entirely. The figure is
conservative: it was taken with a portable field-arithmetic build, and a
platform-tuned build only widens it. Double-encrypted values are 16-byte digests in
both generations, so stored session sizes are unchanged (~245 KB measured at the
v0.4.x cap); this migration is a latency and wire improvement, not a storage one.

## §2.1 Scalars (rc.1: `crypto.SCALAR_PER_SESSION`)

The per-pair-per-cycle HKDF construction (`crypto.KEY_DERIVATION`) was
under-determined without three further pins, and each choice yielded a *different
valid scalar*:

- the HKDF-Expand output length is **64 bytes**;
- those 64 bytes are reduced by the RFC 9496 wide reduction
  (`ristretto255_scalar_reduce`), which interprets them **little-endian**;
- the scalar is the resulting **32-byte canonical little-endian encoding**.

Scalars are private and never appear on the wire, so two implementations that
disagree here do not fail against each other — they interoperate perfectly, each
using its own scalar, exactly as the construction intends. The divergence surfaced
only against the scalar-derivation vector, and an implementer who read
`crypto.KEY_DERIVATION_EXACT` without these three lines had no way to know which of
several correct readings that vector pinned. A 32-byte HKDF output reduced the same
way was the most likely wrong answer, because it is the obvious one.

---

## §3 Element encoding and parameter binding

*Why a namespace rather than a reserved band index.* Reserving band `-1` for the
canary rests on a scope claim wearing arithmetic's clothes: `floor(height_m /
1219.2)` returns `-1` for any WGS84 ellipsoidal height in `[-1219.2, 0)`, and
ellipsoidal height is negative across much of the ocean — the Indian Ocean geoid low
reaches about −106 m. It is unreachable only because this profile declares
at-altitude craft, which is a property of today's participants rather than of the
encoding. A namespace makes the separation structural, keeps `band_index_decimal` a
natural number, and leaves room for further probe kinds without consuming band
space.

Numbers are rendered by the fixed rendering rules of §3.2.1 and never by a
language's default float formatting.

*Why not a general JSON canonicalisation scheme:* the input here is a dozen known
fields, and a general scheme (RFC 8785) would import ECMAScript number-formatting
rules to solve a problem this table does not have, in exchange for a dependency both
parties must match exactly.

**Consequence (informative, load-bearing):** two parties operating with mismatched
parameters hash into disjoint element spaces. Every comparison fails — including the
canary, which turns a configuration mismatch into a **loud first-cycle failure**
instead of a silent, plausible-looking empty intersection.

A mismatch in `jurisdiction_mapping_version` is caught *earlier* than that, and by a
different mechanism: it also enters §9.3's `scope_digest`, so round 1 is refused
`SCOPE_MISMATCH` (409) under `api.EVAL_ORDER` before any element is processed and no
canary verdict is ever reached. The canary is the catcher for the *other* fields in
this list.

A parameter change has **no overlap window**, unlike key rotation (§8.2): a party
mid-transition hashes into a disjoint element space, so there is nothing for two
parameter sets to overlap on. This is why `meta.PARAM_CHANGE` requires one agreed
effective cycle rather than a staged migration.

---

## §4 Spatial parameters and the coverage obligation

**Change from v0.4.x (informative).** v0.4.x used overlapping bands — 4,000 ft wide
on a 2,000 ft stride — so that a point declaration carried ±2,000 ft of built-in
margin. That overlap was a fixed pad applied after quantisation, the vertical
counterpart of the horizontal ring, and the coverage obligation (§4.1) subsumes it:
a declaration is now a covering of an uncertainty interval, and a partition is all
the guarantee requires. Keeping the overlap as well would roughly double the
vertical element count for no additional guarantee. The stride therefore no longer
exists as a parameter; band width and the 0 ft anchor remain shared parameters in
the §3.2 digest.

**Change from v0.4.x (informative).** v0.4.x banded on pressure altitude
(1013.25 hPa), inheriting aviation's flight-level convention. v1.0 reverses this,
for the platforms this protocol actually serves: every participant carries GNSS,
which measures ellipsoidal height directly to ~±15 m, whereas a pressure sensor at
stratospheric levels converts small sensor errors into large altitude errors
(~250 ft per hPa near 100 hPa) — and the v0.4.x profile required one party to
convert geometric measurements through an ISA model, precisely the systematic
hazard the rule existed to prevent. Ellipsoidal height rather than mean sea level,
deliberately: it is pure geometry, with no geoid model to disagree over. The
caveat, stated plainly: this protocol separates **participating operators from each
other**; it does not interface with pressure-based ATC flight-level separation,
which is out of its scope in both datums.

**This is an obligation, not an algorithm.** How a party constructs the covering is
its own choice and is not interoperability-relevant: the intersection guarantee below
holds as long as each side covers its own volume. A party may improve its covering
unilaterally at any time.

**Detection guarantee (informative).** If parties A and B each satisfy the
obligation, then whenever their occupancy volumes overlap in space *during the same
bucket's interval*, the declared sets share at least one element: any point of the
overlap lies in exactly one cell, one band and one bucket of the partitions, both
volumes touch that `(cell, band, bucket)`, so both parties declared it — **provided
that element's cell is declarable under §9.4 for that pair.** There is no boundary
blind spot — horizontal, vertical or temporal: coverage is computed from the volume,
not patched onto a quantised cell.

The jurisdiction filter is a deliberate exception to this guarantee: an overlap
confined to cells outside the pair's mutual jurisdiction set is not detected. That is
the coverage cost of the sovereignty hook — a state's choice, not a defect — and it
is recorded here because this paragraph is the document's load-bearing claim.

**Informative construction — the drift envelope.** Take the craft's current
position; grow it by `max_speed × horizon` horizontally and by achievable vertical
motion plus `alt_uncertainty_floor` vertically; declare every cell and band that
disk touches, in bucket 0. For a quasi-stationary platform that is typically 1–3
cells × 1–2 bands; for a craft drifting at ~30 m/s the hour sweeps ~110 km and the
covering grows to roughly 3–7 cells × 2–3 bands. No forecast, no wind model — a
speed bound and one multiplication. A party with a trajectory forecast declares the
narrower covering of the forecast ellipse instead, and nobody else can tell.

---

## §5 Declaration size

These two rules are one wound. The canaries are what make a wrong-empty intersection
loud (§6.8); they are also what make a **collapsed declaration pipeline silent**. A
party whose fleet query breaks upstream — wrong environment, a swallowed
authentication failure, an empty result treated as a result — declares exactly its
two canaries. On the wire that is byte-identical to a legitimately empty sky: it
satisfies `size.EMPTY_INVALID` by construction, every canary matches, the counts
agree, and both parties record `OK` with an empty intersection, for every pair, every
cycle, above all three alarms. `spatial.LOG_EXCLUSIONS` does not help, because it
emits one line per *excluded* craft and zero craft produce none.

No receiver can distinguish the two cases, so neither rule can be a receive-side
check. `size.INGEST_ATTESTED` is the sender asserting the pipeline ran;
`size.CANARIES_ONLY` records the symptom, so that a week of them is a query rather
than something an operator has to happen to notice.

---

## §6.1–6.3 Cycles, roles, the send offset

`server_time` on `/health` (§7.4) makes skew observable without running an exchange.
Skew presents as `CYCLE_INVALID` or `TIMESTAMP_INVALID` — neither of which names the
clock — so checking it there is the cheapest way to keep a time-source fault from
being attributed to the protocol.

The grammar is normative in §6.2 (`flow.OPERATOR_ID`) rather than only in
Appendix D's schema because the identifier is a *hash input* in four places:
`pair_id`, §2.1's HKDF `info`, `canary.ROTATION`'s selection and
`flow.CALL_OFFSET`'s. Two parties disagreeing about whether to lowercase, trim or
accept an underscore derive different scalars and different canary indices from the
same registry row, and every one of those failures presents as an unexplained empty
intersection.

Without this rule the protocol's own retryable codes are unreachable.
`api.EVAL_ORDER` places role/session (409) ahead of capacity (503), so a responder
that claimed on receipt would take the claim and *then* answer
`DECLARATION_UNAVAILABLE` — after which a retry with the same `session_id` is refused
`SESSION_DUPLICATE_ID` and one with a fresh id `SESSION_DUPLICATE_CYCLE`, both
non-retryable. The 503 that §6.3 introduced precisely so a cold declaration cache is
not blamed on the requester would be unrecoverable in practice, and the same trap
closes over `RATE_LIMITED`.

A collision does not fail silently in a conforming implementation: `flow.ONE_SESSION`
is keyed by `pair_id`, so two peers colliding on one identifier collide on one
`(pair, cycle)` and the second is refused `SESSION_DUPLICATE_CYCLE` every cycle —
loud, permanent, and naming nothing about identifiers. An implementation that keys
that lock by **endpoint** instead loses the protection and violates
`crypto.KEY_PER_PAIR` silently, transmitting byte-identical ciphertexts to two peers
who can then link them.

The prefix domain-separates the send offset from §6.8's `canary.ROTATION`, which
derives from the same pair and cycle; see that clause for what the shared
construction leaked.

The 60 s floor exists for clock skew. §7.2's `api.CYCLE_WINDOW` accepts the
receiver's current or immediately *preceding* cycle — never its next one — so a
request sent at the boundary by a party whose clock is even slightly fast arrives
labelled with a cycle the receiver has not yet entered, and is refused
`CYCLE_INVALID`: non-retryable, recorded `FAILED`, alerting, and repeating on every
cycle where that party initiates. The offset costs nothing — the exchange has 300 s —
and moves the request a full minute away from the one instant where clock skew is
fatal. It also gives both sides a cycle boundary's worth of fresh telemetry before
they declare.

The **spread** exists for load. A fixed offset alone would make every initiator in a
deployment fire at the same instant every 300 s, and the cost is quadratic in
participants: there are `N(N-1)/2` pairs, the dominant work is double-encrypting the
peer's array — the declaration cap, not the ~14 elements of a party's own
declaration — and a party is responder for up to `N-1` of them simultaneously. It
compounds with pair ordering: the party sorting first in many pairs initiates in
**all** of them on one parity and none on the other, so the burst is clustered as
well as synchronised.

Three properties are deliberate. The derivation is **deterministic**, so the schedule
is testable and has a stated worst case, where jitter would give neither. It is
**sender-side only** — no wire field, nothing negotiated, and the receiver still
accepts anything inside `api.CYCLE_WINDOW`. And it binds **`cycle` as well as
`pair_id`**, so two pairs that collide this cycle do not collide next; a fixed
per-pair offset would leave one unlucky pair contending forever.

**The cycle boundary itself MUST NOT be staggered.** The shared cycle number is
load-bearing for per-cycle scalar derivation (§2.1) and for `api.CYCLE_WINDOW`; only
the send moment moves within it.

---

## §6.4–6.7 Ordering, validation, cross-check, retry

Duplicates are not exotic. Two craft whose drift envelopes share one
(cell, band, bucket) is ordinary for a clustered fleet under 119 km cells, and
without this rule the two parties of a pair may reasonably disagree about whether
that repeated element is one match or two. They then record `FAILED_INCONSISTENT`
on **precisely the cycles where a real overlap exists** — recurring for as long as
the geometry holds, while §6.6's own text sends the operator to look for an
ordering bug that is not there. A rule about a set is cheaper than a rule about
counting, so this is stated as the former.

**`flow.CROSS_CHECK_ANSWER`.** A refusal is indistinguishable at the initiator from a
rejection for an unrelated reason, so the initiator records `FAILED` where the truth
is `FAILED_INCONSISTENT` — and those two outcomes differ in whether anyone goes
looking for the ordering bug the check just found. The responder is also the only
party that can perform the comparison at all until it answers; withholding the count
withholds the evidence.

**`flow.CROSS_CHECK_TERMINAL`.** §6.7 tells a peer to retry `/psi/complete`, and
§12's record is written by overwrite, so without `flow.CROSS_CHECK_TERMINAL` a retry
carrying an agreeing count silently rewrites the record to `OK` and deletes the only
output the cross-check produces.

**`flow.ARRAY_LENGTH`.** Matches are attributed by index (`flow.ORDER_PRESERVED`),
so a length disagreement means index attribution is already meaningless; comparing
anyway produces a count that looks like a result.

**`flow.FINGERPRINT`.** The exclusion is not a detail. `flow.RETRY` requires
retrying until the session expires — up to ten minutes (§10) — while §7.1 refuses
any `timestamp` outside ±60 s and `auth.VERIFY` refuses any `created` outside the
same window. A retry at t+90 s must therefore carry a fresh timestamp and a fresh
signature. Fingerprinting the whole body would make every legal retry look like a
different request: one implementation retries byte-identically and is refused
`TIMESTAMP_INVALID`, another refreshes the envelope and is refused
`SESSION_STATE_INVALID` by a peer that fingerprinted it all. Both codes are
non-retryable, so the initiator stops and the cycle records `INCOMPLETE` — a failure
that only ever fires when something has already gone wrong.

---

## §6.8 Canaries — the draft.17 design and why it was reduced

At release candidate 1, the canary collapses to a single derived element per pair
per interval, `k:<pair_id>:<cycle>`, declared by both parties. The position canary,
its candidate set and the rotation rule are gone: the position form ran
deterministic code against a height read from a static file rather than from
telemetry, so it could only ever repeat what the fixed test vectors already checked,
and had no way to catch a party applying the wrong altitude datum or unit to a real
position. That layer is now the vector suite's job instead. What follows is the
draft.17 design and the reasoning behind each part of it.

Every safeguard above catches a *failure*. None catches a **silent success returning
a wrong empty result** — a party whose parameters, jurisdiction artifact or spatial
pipeline diverges from its peer's produces a structurally valid exchange, zero
matches, agreeing counts, and two clean audit records. The canary is the check for
that class, and the only possible one: correctness of matching can only be proven by
matching something whose answer is known in advance.

*A note on the wrong-key case, which this clause used to name.* A responder using a
**consistently** wrong cycle's scalar does **not** produce a wrong empty result: the
element strings carry no cycle, so `k_wrong` commutes exactly as `k_right` does and
the intersection is fully correct. Only *mixed* scalars within one session — round 2
encrypted under one, round 3's double-encryption under another — break commutativity,
and that is a single-party bug rather than a disagreement between two. The class the
canary genuinely guards is disagreement about the **element space**: the domain
separation tag, the jurisdiction filter, and the cell and band a position maps to.

Two canary forms, both declared by both parties of a pair, every cycle. Their
locations are not fixed constants but are **selected each cycle** from an agreed
candidate set — see `canary.ROTATION` below.

*Why the `k` namespace, reversing draft.15.* Through draft.15 this element was an
ordinary `d`, on the reasoning that a canary traversing the identical path a real
craft takes is a better test of that path. The reasoning is sound; the conclusion
collided with `canary.FAIL_CLOSED`. Both parties of a pair declare this element
**every cycle by construction**, so a real craft occupying the canary's cell and band
emits a byte-identical element and nothing in the protocol can tell the two apart.
Both branches are unacceptable: strip it, as `canary.NOT_A_MATCH` requires, and a
genuine co-occupancy disappears from the report and from the §12 record — and because
both parties *always* declare it, that overlap is not merely missed but
**undetectable in principle**, a second silent exception to §4.1's detection
guarantee where the specification admits exactly one. Report it, and the canary
manufactures a conflict on every healthy cycle.

What the move costs is the `d` prefix in one hash input. The claim it gives up — "the
identical path a real craft takes" — was never quite true: the canary is synthesised
from a candidate record rather than drawn from the fleet, so the path it shares with
a real craft begins at latitude, longitude and height. Both of those steps are
computed before the namespace prefix is applied and are unchanged.

**`canary.FORMS_DISTINCT`.** Both canary forms now live in `k` over the same cell,
so they coincide exactly when the candidate's height falls in band `0` — the band
the cell canary uses to mean "no altitude claim". A collision would halve the canary
set silently, `canary.VERIFY` would pass on the survivor, and the spatial check
would be gone with nothing naming its absence.

**`canary.POSITION_TARGET`.** Verifying only the centre element is not a
simplification; it is the only well-defined choice. §4.1's coverage obligation
applies to a craft, and `spatial.PROXY_OK` makes the covering each party's own
construction — one party growing a drift envelope at `max_speed` and another
applying a trajectory forecast produce different, equally conforming element sets
for the same stationary point. Requiring the whole set to intersect would fail two
correct implementations against each other, on the very gate §14.3 step 5 uses to
decide whether a pair may go live. The centre element is the one §4.1's own
detection-guarantee argument proves is in *every* valid covering, so it is the only
part of the canary both parties can be held to.

**`canary.ROTATION`.** The literal prefix is domain separation and it is not
decorative. §6.3's `flow.CALL_OFFSET` derives a send time from the same `pair_id`
and `cycle`, and an undifferentiated construction gives both values the same four
hash bytes, differing only in the modulus. With `N = 16` against that clause's 120,
`gcd(120, 16) = 8`, so the send slot fixes three of the four index bits and knowing
one value narrows the other from sixteen candidates to two. Nothing secret leaks —
§2.2 records that known plaintexts do not weaken the construction, and the candidate
set is published — but two normative derivations sharing an input is a property a
reviewer has to be argued out of rather than one the construction has. Each
derivation carries its own prefix so the question does not arise.

A canary that never moves proves one cell, one band and one H3 face for the life of
the deployment. A regression at a face boundary, a pentagon cell or a band edge is
then invisible forever — the check passes every cycle while covering a vanishing
fraction of the space it is supposed to police. Rotation converts the canary from a
point test into a slow sweep at no wire cost, because the selection is derived rather
than declared: a transmitted canary location would be a field the peer controls, and
a field the peer controls is one it can get wrong. Known plaintexts do not weaken the
construction (§2.2), and a peer cannot special-case the canary in any case — it
cannot tell which entry of the array is the canary, since it sees only `E_A(H(x))`.

**`canary.SWEEP`.** This requirement names band edges among the regressions a fixed
canary can never see, and a set that rotates through sixteen *locations* at one
*height* does not fix that — it sweeps in two dimensions of three. The concrete
failure it leaves open: an implementation that rounds instead of truncating in
`band_index` agrees with a correct peer on any height in the lower half of a band,
so a candidate set whose in-band fractions all fall below 0.5 passes every canary on
every cycle while the two parties produce disjoint band coverings for a quarter of
all heights — missed co-occupancies, systematically, forever, with all three alarms
green. The upper-half requirement exists to make exactly that disagreement
reachable; the near-edge requirement covers off-by-one at the boundary itself.

**`canary.SET_FORMAT` / `canary.SET_INDEX` / `canary.SET_PIN`.** Without
`canary.SET_FORMAT` and `canary.SET_INDEX` a third implementer cannot parse the
published file or reproduce the rotation from the specification, and a divergent
guess at either leaves every digest agreeing while the two parties probe different
cells.

**`canary.FILTER_EXEMPT`.** Both halves are needed. Without the exemption, a
jurisdiction configuration prunes a canary and the pair reports `CANARY_FAILED`
forever with correct crypto and correct spatial layers — §14.3 step 5 then keeps a
healthy pair permanently not-live for a reason no amount of debugging the exchange
will surface. Without the `{INTL}` constraint, the exemption is doing real work and
the canary stops resembling the declaration path it exists to police.

If the cell canary passes and the position canary fails, the fault is in the spatial
layer; if the cell canary fails and the position canary passes, in element
construction, the cap check or the §9.4 filter; if both fail, in the cryptographic or
transport layer. That localisation is the point of having two.

---

## §7 API, evaluation order, health

**Why this is here before it is needed.** v1.0 is the only version in existence, so
none of this has any effect today. It is specified now because it cannot be added
later: introducing negotiation into a running multi-party system requires exactly
the simultaneous coordination that negotiation exists to avoid. With three or more
participants there are three or more independent pairs, and a fleet-wide flag day
across organisations in different jurisdictions is not a plan — it is an outage with
a schedule. Endpoint paths carry the wire version (§7), so `/hatm/v1/` and a
successor coexist on one deployment, and a pair migrates while every other pair
continues undisturbed.

**`api.COMPLETE_NO_ASSERTION`.** Authorization for the exchange is established when
the session is created, and §10 caps a session at ten minutes — far inside any
assertion's validity window — so re-presenting the assertion would add bytes and no
check. Stated because the stage table is otherwise unconditional, and an implementer
who applies it literally to this route refuses every conforming round-3 message
`AUTHORIZATION_MISSING`.

**`api.COMPLETE_SENDER`.** With stage 3 absent this is round 3's only identity
check, and without it any operator holding a pinned key can complete another pair's
session — deciding that pair's recorded outcome, with `flow.IDEMPOTENT_COMPLETE`
making the first answer the lasting one.

**`api.COMPLETE_NOT_CYCLE_WINDOWED`.** §6.7 requires retrying `/psi/complete` until
the session expires — ten minutes from creation, which is up to three minutes past
the close of the cycle window — so a receiver that applies the window refuses a
legal late retry `CYCLE_INVALID` (non-retryable) and records the cycle `INCOMPLETE`,
while the peer did exactly what the specification told it to.

**`api.REQUEST_CYCLE_GOVERNS`.** §7.2 admits the immediately preceding cycle, so at
a boundary the two differ legitimately, and a receiver mixing the two produces
spurious `ROLE_CONFLICT` or an intermittent `CANARY_FAILED` on a healthy pair once
every cycle boundary that a request happens to straddle.

`params_digest` is a hash of ten fields, so on its own it answers *whether* two
parties disagree and never *about what*. These two are the digest inputs that can
diverge without anyone having edited a parameter — they are content digests of
published files, and a stale copy of either is the likeliest cause of a mismatch by
some margin. Publishing them separately turns "our digests differ" into "you are on
the previous jurisdiction artifact", which is the difference between an
investigation and an answer. Neither discloses anything: both are digests of files
every participant already holds.

It is **one object rather than two fields** so that "I know what we are changing to
but not when" cannot be expressed. Half a scheduled change is not checkable by a
peer, and a field that can be filled in halfway eventually is.

*Why this is worth wire surface.* A parameter change has no overlap window (§3.2.1):
a party mid-transition hashes into a disjoint element space, so `meta.PARAM_CHANGE`
is a coordinated switch at an agreed cycle rather than a staged migration. Today the
only thing that verifies both sides actually made that switch is the canary — which
fires *at* the effective cycle, reports `CANARY_FAILED` with no cause attached, and
by then the pair has already lost a cycle. Publishing the pending change makes the
flag day checkable in advance: each side polls the other, confirms it computed the
same target digest for the same cycle, and a divergence surfaces while it is still
cheap. Afterwards, a party that failed to switch is diagnosable in one unauthenticated
`GET` rather than by reasoning backwards from a silent miss.

**`meta.PENDING_NOT_ENFORCED`.** These fields are for diagnosis. Making the exchange
conditional on a `/health` poll adds a dependency and a failure mode to the path
that must keep working when everything else is broken, and the `params_digest`
mismatch it would guard against is already caught, loudly, by the canary. Advertise;
do not enforce.

Two implementations that evaluate in different orders return different codes for the
same bad request and fail each other's conformance vectors. Note that the 400 codes
are **not** one stage: parsing is stage 2 and content validation is stage 9, with six
stages between them.

**Parsing precedes authorization and version.** The assertion, `scope_digest` and
`wire_version` are *body* fields, so a body that does not parse cannot be
authorization-checked or version-checked first. Transport auth is the only stage that
genuinely precedes parsing, because the signature covers the body's `content-digest`
rather than its contents.

A signature whose `created` falls outside the ±60 s window of `auth.VERIFY` is
refused **`SIGNATURE_INVALID`**, not `TIMESTAMP_INVALID`: `created` is a property of
the signature and is checked in the 401 step, while `timestamp` is a body field
checked after parsing. `flow.FINGERPRINT` excludes both, for the same reason.

Within the 403 bucket the sub-order is: presence (`AUTHORIZATION_MISSING`) → JWS
structure, header profile and root signature → `iss`/`sub` binding
(`authz.SUBJECT_BINDING`) → `scope` → temporal `nbf`/`exp`. **Temporal conditions are
evaluated last**, so that the retryable code wins whenever an assertion is merely
stale and the peer may already hold a newer one.

**`INTERNAL_ERROR` has no stage.** It may arise at any point and therefore never
competes with a staged condition: where a staged condition also holds, the staged
code wins. The eval-order table orders 21 of the 22 codes in §7.6 by design, not by
omission.

**Sub-order within stages 8 and 9.** Two conditions in one stage are reachable in
both, so leaving the tie open leaves two conforming implementations answering
differently:

- Stage 8 is evaluated role → session identity → session state → scope, which as a
  total order over its codes is:
  `ROLE_CONFLICT` → `SESSION_DUPLICATE_ID` → `SESSION_DUPLICATE_CYCLE` →
  `SESSION_UNKNOWN` → `SESSION_EXPIRED` → `SESSION_STATE_INVALID` → `SCOPE_MISMATCH`.
  A replay of a `/psi/initiate` that already returned 200 makes
  `SESSION_DUPLICATE_ID` and `SESSION_DUPLICATE_CYCLE` simultaneously true; the
  identity of the message wins. A `/psi/complete` naming an unknown session may also
  carry a disagreeing `scope_digest`; the session is resolved first, because
  `SCOPE_MISMATCH` asserts something about a session that does not exist.
- Stage 9 is evaluated `DECLARATION_EMPTY` → `DECLARATION_TOO_LARGE` →
  `ELEMENT_INVALID`: the two size conditions are properties of the array and are
  decided before its contents are examined, so an over-cap array containing an
  invalid element is refused `DECLARATION_TOO_LARGE`. Deciding size first is also the
  cheaper order — it avoids validating up to a cap's worth of elements in a request
  already known to be refused.

Both sub-orders are written above as arrow-separated code lists so that an
implementation can be checked against the sentence mechanically rather than by
reading it. The reference does exactly that.

**`api.EVAL_ORDER_COMPOSED`.** The evaluation order is a property of the
**composed** receiver, not of any one layer of it. An implementation that splits
these stages across a transport layer and a protocol layer — the natural split, with
signature, parsing, version and freshness above, and authorization, session and
content below — evaluates 1, 2, 4, 6, 7 and *then* 3, which is this table's order
only by coincidence of the cases tested. Conformance MUST therefore be demonstrated
against the composition. The case that exposes it: an expired assertion on a stale
timestamp is `AUTHORIZATION_EXPIRED` (403, **retryable**) and not `TIMESTAMP_INVALID`
(400, non-retryable), and inverting the retryability tells a peer that holds a fresh
assertion to abandon a cycle it could have completed.

During the v0.4.x demonstration phase, every observed interoperability failure
occurred in error handling, where no vectors existed; the positive path, which had
vectors, never diverged. That is why `api.ERROR_VECTORS` requires at least one
vector per row of the error table.

The rate limit is **per pair**, so it does not scale with participant count on its
own — but the aggregate a party must serve does, and `flow.RETRY`'s 1 s / 2 s / 4 s
backoff can put several requests from one pair inside a single minute during
recovery, which is exactly when refusing them is least useful. A deployment SHOULD
re-derive this value from peer count and the retry schedule rather than carrying the
default unchanged past a handful of participants, in the same way the declaration cap
became a per-party row rather than a negotiated constant (`size.CAP_PUBLISHED`). Recorded as an annex value so that
raising it is a row, not a code change.

---

## §8 Message signing

Static bearer tokens are removed in v1.0. Every request and response **on the
exchange endpoints** — `/psi/initiate` and `/psi/complete` — is signed. `GET /health`
(§7.4) is deliberately outside this: it is the surface a party reaches for precisely
when signing or parameters are what is broken, and requiring a signature to diagnose
signing is a closed loop. Its response need not be signed (§9.2).

RFC 9421 leaves signature-parameter order to the signer, and the covered-components
rows of §8's signing profile say "in this order" while the parameter row does not. A
verifier that re-renders `created;keyid;alg` from its own template therefore refuses
a correctly signed request whose library emitted another legal order —
`SIGNATURE_INVALID`, blanket and undiagnosable, against a fully conforming peer
using an off-the-shelf RFC 9421 implementation. Taking the received serialisation is
also what RFC 9421 already requires; it is stated here because the alternative is
the natural thing to write when the signer and the verifier are the same codebase,
and the reference implementation did exactly that until it was tested against
another parameter order.

Within stage 1, `created` freshness is checked **after** the `keyid` is resolved to a
pinned key: an unknown key is `KEY_UNKNOWN` regardless of how fresh its signature
claims to be.

`created` and `keyid` are **signature parameters, not covered components.** RFC 9421
defines no component identifiers by those names; they appear in the
`@signature-params` line, which is itself always the final line of the signature base
and therefore already covered. An earlier revision listed them in both rows, which is
not constructible — an implementer following the component row emits a base no
conforming verifier reproduces, and the symptom is a blanket `SIGNATURE_INVALID` with
nothing in the message to explain it.

The response row exists because §8 requires responses to be signed and a response
signature cannot repeat the request's components bare: RFC 9421 requires the `;req`
flag to refer to the *related request*, and `@status` is the response's own derived
component. Rounds 2 and 3 are responses on the mandatory verification path, so this
is not an edge case.

The addressee, not "the peer": *peer* inverts with the reader. On a round-1 request
the signer's peer is the responder and the verifier's peer is the initiator, so a
rule phrased that way has the two parties build different signature bases from the
same annex — reintroducing, by a different route, exactly the failure this
requirement exists to remove. For responses the addressee is fixed by `;req`: the
response signature covers the request's `@authority`, which is the responder's.
`@target-uri` is deliberately not used for the same reason. Both parties in the
demonstration phase run behind managed load balancers that terminate TLS and may
rewrite host and scheme, so a URI reconstructed by the receiver need not match the
one the sender signed; that mismatch presents as a blanket `SIGNATURE_INVALID` with
nothing in the message to explain it. Binding the authority to the annex removes the
failure mode rather than documenting it.

Omitting any covered component makes a valid signature replayable across endpoints,
peers or time; `@authority` and `@path` together are what bind a signature to one
peer and one operation.

The response row covers the request's method, authority and path but **not** its
`content-digest`, so a signed transcript proves which *endpoint* a response answered
and not which *body*. That is a deliberate limit rather than an oversight, and §8.3
records it: this profile provides transcript integrity between the two parties, not
non-repudiation against a third, and a party willing to alter its own records is not
constrained by which request body a response was bound to. Adding
`content-digest;req` to the response row would be a wire change and is deferred to
Appendix C.

**A reference implementation of this profile is published alongside the test
vectors** (§14.2). It is roughly a hundred and fifty lines against the fixed profile
of §8, so no party need adopt or version-match an RFC 9421 library.

**What signing provides.** Authenticity and integrity per message, and
**non-repudiation**: a stored transcript of signed messages is evidence of what the
counterparty sent, not merely each party's own assertion. This also makes an
abandoned exchange *accountable* — no two-party protocol can make both sides learn
the result simultaneously, but a party that received round 2 and never sent round 3
leaves a signed, provable gap.

TLS remains mandatory (§7): signing authenticates; it does not encrypt.

---

## §9 Authorization (now the authorization extension)

**Custody, and what the demonstration phase deliberately does not protect
(informative).** The Demonstration Authority root is intended to be held by the
industry working group this protocol is developed in, which is the right custodian
for the reason §9.5 gives below: every operator is a competitor of the others, and
whoever holds the root can end any participant's involvement by declining to
re-sign. A neutral body removes that.

During the demonstration the key is **not closely held**, and that is a decision
rather than an oversight — but it has a consequence worth stating plainly rather
than discovering. Anyone who can reach the key can mint an assertion naming any
`jur`, so **§9 demonstrates the mechanism and enforces nothing** in this phase.
The mechanism is still fully exercised: validation, the filter, the digest, expiry
and revocation-by-non-reissue all run for real, and `authz.ROOT_SWAP` makes the
move to a protected or sovereign root a key replacement rather than a protocol
change. What is *not* demonstrated is that the filter constrains an operator who
does not wish to be constrained. Claims about this profile should say so.

The blast radius is bounded by `authz.SUBJECT_BINDING` even so: a minted assertion
is useless without also controlling the §8 signing key of the operator it names, so
a loosely held authority root does not let one participant impersonate another. It
lets a participant widen *its own* declared jurisdictions.

Without an overlap, a root rotation is `assertion_max_validity` worth of
`AUTHORIZATION_INVALID` — 403, non-retryable, so `flow.RETRY` means peers do not even
retry — across every pair at once, and long enough to trip `SUSPENDED`.

**Choosing that value trades revocation latency against operational fragility.** It
is the *only* revocation mechanism, so a long window is a slow withdrawal; but it is
also the window within which a failed issuance pipeline locks an operator out, and a
value shorter than a long weekend turns a stalled scheduled job into an outage
nobody is awake for. **The demonstration-phase value is 7 days**, which keeps the
pipeline forgiving while remaining far inside anything an operational deployment
would tolerate; a real authority is expected to tighten it.

The two concerns are separable: a revocation can be demonstrated on demand, without
shortening the general window, by issuing one operator a deliberately brief
assertion.

Together these close a circularity in the round-1 message. §7.2 requires the initiate
request to carry the sender's assertion, the §9.3 digest and the filtered elements
*together*, while §9.3 derives `M` from **both** parties' assertions — and the peer's
arrives only in the round-2 response. The responder is fine: it holds the initiator's
assertion before it must produce anything. The initiator is not, and because
`flow.INITIATOR` alternates roles by cycle parity, **every party is the initiator
every other cycle** — so this is a permanent dependency on retention, not a
first-cycle concession. `authz.PUBLISH` gives a cold pair a source; `authz.PEER_RETAIN`
keeps the exchange itself independent of that source's reachability.

The retain-on-refusal clause is the part that is easy to get wrong. `api.EVAL_ORDER`
places authorization (403) ahead of the 409 that carries `SCOPE_MISMATCH`, so a
refusing party has *already validated* the peer's assertion at the moment it refuses.
Discarding it with the rejected request turns a one-cycle stale-assertion failure into
a permanent one: roles alternate, the refusing party is the next initiator, and the
§7.5 error envelope carries no field through which the stale party could learn the new
`jur`. With the clause, a `jur` change costs at most two cycles and heals without a
human.

Without `authz.OFFLINE_FETCH`, an implementation would quietly reintroduce, one HTTP
call at a time, exactly the runtime availability coupling this design exists to
avoid: the authority's availability may gate *renewal*, never an *exchange*.

The mutual jurisdiction set `M` is stated as a formula because "always including
`INTL`" admits a third reading — that `INTL` must be *present in* each party's `jur`
for the intersection to be valid — and the two readings differ whenever one party's
assertion omits it. The union is applied after the intersection; the result is the
same whichever party evaluates it.

This is the one silent failure in §9. `flow.PREPARE` filters before the cycle
boundary; this section derives `M` from assertions exchanged *during* it. The
natural, performance-motivated implementation — reuse the expensive prepared array,
recompute the cheap digest at request-handling time — therefore ships elements
filtered under `M_old` beneath a digest attesting `M_new`. Both parties compute
`M_new`, so the digests agree and `SCOPE_MISMATCH` never fires; the canaries are
exempt from the filter and match; the counts agree; both records close `OK` with a
short or empty intersection. It runs in both directions: with a widened `jur` a
craft's cell is silently withheld, and with a narrowed one, cells the authority has
just de-authorized keep being declared while the digest attests compliance.

Filtering against a stale `M` already violates `spatial.COVERAGE` (widening) or
`authz.FILTER` (narrowing). The defect `authz.FILTER_BINDING` closes is not a
missing obligation but an unobservable one — a MUST that no check could see.

A byte digest proves both parties hold the *same* artifact; it never proves the
artifact is complete. Two implementations resolving a lookup miss in opposite
directions filter asymmetrically under identical digests — one declaring a cell the
other prunes, with nothing on the wire disagreeing. The immutability clause is a
separate defence: a digest makes a stale copy detectable only if a party notices it
is stale, whereas immutable URIs stop it silently re-fetching changed bytes it
believes it already holds.

`authz.MAPPING_PIN` is `auth.PINNING`'s construction applied to the other shared
artifact: the URI is a locator, the digest is the authenticator, and the annex today
carries a locator with no authenticator. Because field 8 feeds `params_digest`,
`encoding.PARAMS_ON_HEALTH` then publishes a continuous attestation of the loaded
bytes with **no new health field**.

`authz.SET_ENCODING`'s uppercase step (§9.3) becomes a no-op under this rule, which
is the intended state. Without it, non-uppercase codes are reachable and §9.4's
comparison is unruled: two parties, one comparing case-insensitively and one exactly,
filter asymmetrically while producing byte-identical digests.

Rationale for the default: requiring *all* creates a coverage hole exactly at
borders, and the safety cost of an undetected border conflict outweighs a ~120-km
coarse presence disclosure into an adjacent state. The knob exists so the choice
belongs to states, not to operators.

**Consequence, stated because the choice belongs to states:** one strict override
reintroduces, over every cell touching that state's territory, exactly the border
hole the default rule exists to avoid.

Two faithful readings of a looser wording disagree on precisely the border cells the
knob exists for — under identical `M`, identical mapping bytes, identical digests,
green canaries and agreeing counts. Because `INTL` is in every `M` and every
high-seas cell maps to `{INTL}`, the strict knob is the **only** mechanism in §9 that
ever excludes a multi-code cell; its semantics are the whole of the border behaviour,
not an edge case.

**What v1.0 demonstrates, and what it does not (informative).** Real and exercised
every cycle: assertion validation, the digest check, expiry, and exclusion logging.
The filter *executes* every cycle, but `INTL` is in every `M` and most stratospheric
operation is over `INTL` airspace, so a cycle in which nothing is pruned does not
distinguish a correct filter from one that prunes nothing — and the canaries are
exempt from it by `canary.FILTER_EXEMPT`. **The filter's correctness is established
by the §14.1 vectors, not by the canaries**, and the demonstration claim should be
made in those terms. A no-op filter stub remains observationally identical to a
correct one for as long as every party's `jur` is generous. Demonstrated at least
once: revocation by non-reissue, observed as `AUTHORIZATION_EXPIRED` ending a pair's
exchanges. Not real: the authority. The institutional questions — which states sign,
under what law, over which airspace — are explicitly out of scope; v1.0 shows only
that when those institutions exist, this is the socket they plug into.

**What implementing this costs (informative).** Deliberately little, and it is worth
being concrete so this section is not mistaken for a PKI programme:

- **The authority is a keypair, a signing script and a static file** — no server, no
  database, nothing whose availability matters at exchange time. Issuance is running
  the script; publication is uploading a file; a bounded validity window makes
  re-issuance one scheduled job; revocation is ceasing to publish.
- **An operator's share** is one signature verification per exchange (the same
  Ed25519 primitive §8 already requires), a set intersection and digest (§9.3), and
  one table lookup per cell while building the declaration (§9.4).
- **The jurisdiction mapping is produced once and consumed by everyone.** It is a
  canonical shared artifact by requirement, so a joining party downloads it; no
  party ever derives its own.
- **How much the filter bites is set by the assertions, not the code.** Authorized
  jurisdiction lists may be generous at first — most stratospheric operation is over
  `INTL` airspace in any case — and the mechanism is fully exercised regardless.
  Tightening is a re-issued assertion, not a software change.

---

## §10–§12 Sessions, failure semantics, audit

The 5 s p95 target of §10 is itself a *target* for the responder's round 2, measured
and reviewed; the client timeout is the number that actually **fails an exchange**,
and it is the one an implementer needs and the specification cannot choose. A pair whose
two timeouts differ materially will see one party record `UNKNOWN` while the other
records `OK` for the same cycle.

**`fail.CYCLE_RECORD`.** The key must be `(pair_id, cycle)` because `session_id`
does not exist yet at the boundary: it is a UUID the *initiator* chooses and does
not transmit until `flow.CALL_OFFSET` allows, up to 180 s later — so on a cycle
where a party is the responder there is no session identifier to open a record
under. §12's records remain one per exchange; the `session_id` is recorded on the
record once it is known.

**`fail.NOTIFY`.** Six of the seven rows say alert, and `CANARY_FAILED` and
`DEGRADED` are both *completed* exchanges that exit successfully and refresh every
liveness signal a monitor watches — so without a named destination they are visible
to nobody at all.

The privacy delta is nil: withheld elements are the same coarsened own-position data
this section already retains in full, and the peer's assertion is a third party's
signed credential whose `jur` list §13 already discloses to the pair. Without these,
six weeks after a near miss the record answers "did we declare that cell?" with "no"
and cannot answer why — `M` is nowhere, the peer's assertion expired weeks earlier,
and the exclusion log has rolled.

The counterparty's encrypted array is NOT retained beyond the session: the
holder has no key for it, and this profile's signatures make the *messages* evidence
without retaining bulk ciphertext.

**`audit.RETENTION_FLOOR`.** Each party's records name the cells the other's craft
occupied, so retention is legitimately mutual business; and an asymmetric pair is a
pair where the post-incident question can be answered from one side's records and
not the other's, which is the same as not being answerable. Stated as a MUST in both
§10's table and §12, where an earlier revision had the two at different strengths.

---

## §13 Privacy properties

Protected: positions outside the intersection (DDH, §2.2); linkage of one party's
elements across its pairs (§2.1 per-pair scalars); linkage across cycles (per-cycle
scalars). Disclosed by design: declared-set sizes; match cells to the matched pair;
authorization jurisdiction sets to the pair (an operator's `jur` list is visible to
its counterparties); an operator's current assertion, and therefore that same `jur`
list, to anyone who can reach its published `assertion_url` (`authz.PUBLISH`) — a
**credential**, never a position: which jurisdictions an operator may declare in,
never where it flies. §7.4's `/health` is likewise unauthenticated and its `peers`
object is keyed by `pair_id`, so the pair graph is already publicly readable; traffic
analysis is out of scope below, so this is consistent with the section as written and
is recorded here so that it is a decision rather than a later discovery. Not provided:
hiding *whether* two operators exchange (traffic analysis is out of scope);
resistance to a party inflating its declaration to probe — bounded by the cap, the
rate limit, and the authorization requirement, not eliminated.

---

## §14 Conformance and the participant index

**§14.3 onboarding.** Step 3 is what makes step 6's acceptance test achievable.
Without it a new pair's first cycle in the initiator direction has no peer assertion
and therefore no computable `M` (`authz.PEER_RETAIN`), so the gate would fail by
construction on a pair whose crypto and spatial layers are both correct.

**§14.4 The participant index (informative).** A deployment MAY publish a
participant index — a single document listing every onboarded operator — so that
step 1 is a fetch rather than an O(N²) bilateral exchange of facts that are globally
true. Shared rows in particular (authority roots' *locations*, the canonical
jurisdiction artifact, canary candidates, the §3.2.1 field values) appear in no
bilateral step today.

`[hatm.v1.onboard.INDEX_SCOPE]` A published index MAY carry per-operator and shared
Appendix B rows — identity, `authority`, `base_url`, `jwks_url`, `assertion_url`,
published cap — and shared artifacts referenced by an **immutable content-addressed
revision** (a commit SHA or signed tag, never a branch). It **MUST NOT** be the
source of key thumbprints (§8.1), authority roots (§9.1), or a pair's active wire
version (`api.VERSION_PER_PAIR`), and a party MUST refuse a thumbprint or a root that
arrives only from the index. It **MUST NOT** be consulted while handling an exchange
request, and a held snapshot MUST continue in use when the index is unreachable.

The exclusions are the whole of the design. §8.1 deliberately separates locator from
authenticator — the URL's Web PKI authenticates the domain, the pin is what survives
DNS hijack and domain expiry — and that independence holds between a Web-PKI
endpoint and a *bilaterally agreed annex*, not between two documents. An index that
carried both a `jwks_url` and its thumbprint would let one compromised maintainer
token change both in a single commit, and the pin would endorse the compromise. The
argument is stronger still for authority roots, which are bare Ed25519 keys with
nothing above them to check a supplied root against.

Note also what the index should *not* try to carry: assertions expire every
`assertion_max_validity` or sooner, so a third party republishing them on every
operator's issuance schedule is a staleness hazard and an operational dependency
where none exists. The clean split is that the index holds slow-moving locators —
including `assertion_url` — while each operator's own endpoint serves the fast-moving
credential (`authz.PUBLISH`).

---

## Appendix B and C prose

Appendix B is published as signed JSON with a human-readable rendering, in three
tiers, and the tier is not cosmetic: a row in the wrong one is a real defect. Shared
rows are byte-identical for every participant and a change to one is a fleet-wide
event at an agreed effective cycle (`meta.PARAM_CHANGE`). Per-operator rows each
party declares for itself. Per-pair holds exactly one row.

**B.4 What is blocked, and on what.**

Four of the five originally blocked rows are now resolved, in the order they
unblocked each other: the jurisdiction artifact, then its digest (row 8), then the
canary candidate set — whose members must map to `{INTL}` *under* that artifact, so
it could not be chosen first — then its digest (row 9). With rows 8 and 9 carrying
values, `params_digest` is determined and elements can be hashed authoritatively.

**Nothing on this list is blocked.** The authority registry now carries an interim
Demonstration Authority root, randomly generated and recorded in Appendix B's
shared-rows table. It is
explicitly not the custodian's key: when the working group holds one, replacing it
is `authz.ROOT_SWAP` with an overlap of at least `assertion_max_validity`
(`authz.ROOT_OVERLAP`), which is a key replacement rather than a protocol change —
and that mechanism existing is why generating an interim root now costs nothing
later.

Two things remain outstanding and neither blocks an implementation: the artifacts
have no published URI yet (§B.5), and `suspended_after_s` with its paired fallback
arrangement is still an operating decision.

**Note the two distinct keys, which are easy to conflate.** The Demonstration
Authority root signs live assertions and its private half is held, not published.
§14.1's *test authority key* is a separate, deterministic key published *with* the
vectors so §9 validation is conformance-testable offline; it authorises nothing and
must never appear in this registry.

Two follow-ons that are not blocking but are not done:

- **Publication.** Both artifacts exist and are digest-addressed; neither has a
  published URI. `authz.MAPPING_PIN` is what makes that safe to defer — a party
  verifies the bytes it loaded rather than trusting where they came from — but
  §14.3 step 1 cannot complete until there is somewhere to fetch them.
- **The border-rule table is empty.** Zero overrides means the permissive default
  everywhere, which is the right posture for a demonstration and means
  `authz.BORDER_RULE`'s strict branch is exercised only by the §14.1 vectors and
  never in production. Recorded so that is a known state rather than an assumption.

**The window in which the wire changes are free is now closing.** Rows 8 and 9 hold
values; the moment a party hashes with them, changing row 8's meaning or the canary
rows requires `meta.PARAM_CHANGE` with one effective cycle agreed across every
participant — and Appendix C item 6 records that this switch is necessarily
simultaneous, with no overlap window.

**B.5 Distribution.**

The shared artifacts are distributed as a package in the working group's own
document store, and are expected to move to a public repository alongside the
specification and the reference implementation once there is a public one.

**A mutable host is acceptable, and `authz.MAPPING_PIN` is the whole reason.**
§9.4 requires that the bytes served at a URI never change, which no shared folder
can enforce. What can be enforced is that a party verifies the digest of the bytes
it loaded against the annex row and refuses to prepare a declaration otherwise — so
a replaced file is a loud startup failure rather than a silent divergence, and the
requirement's *purpose* survives a host that cannot meet its letter.

Two conventions carry the rest, and both should survive the move to a repository:

- **The digest is in the filename.** A correction is visibly a new file rather than
  a quiet overwrite, which is what §9.4 means by a new artifact at a new URI.
- **The annex row is the authenticator, the location is only a locator** — the same
  split §8.1 makes for keys, and the reason §14.4 forbids a participant index from
  carrying thumbprints or authority roots.

**Appendix C — Deferred to a later revision.**

1. **Multi-bucket horizons and forecast-based coverings.** The element already
   carries a time bucket (§3.1) and the horizon is already declared (v1.0: one
   1-hour bucket), so nothing here is a protocol revision. Raising `n_buckets` is an
   annex parameter change at an agreed effective cycle (§3.2); adopting trajectory
   forecasts to narrow each bucket's covering is each party's private implementation
   choice, requiring no agreement at all (§4.1). What a future revision owes is only
   recalibration — horizon length and bucket count against operational experience.
2. **Asynchronous transport.** Adopt only on observed triggers: p95 above 15 s or
   half the client timeout; a declaration above ~40,000 elements; combined
   in-request work above 15 s; or recurrence of timeout-class failures. If adopted:
   a lost callback MUST be recorded `UNKNOWN` on deadline, and session state MUST be
   persisted before initiation.
3. **Sovereign authority integration** beyond the §9 hook (real state roots,
   multi-authority hierarchies, per-state policy).
4. **RSA blind signatures (RFC 9474)** as an alternative construction whose signer
   cost scales with the querier's set — worth evaluating if a very large fleet joins.
5. **Structured, per-code `detail` schemas.**
6. **Parameter changes are fleet-wide where version changes are per pair.**
   `meta.PARAM_CHANGE` puts every party on one agreed effective cycle,
   `api.VERSION_PER_PAIR` insists a pair changes alone, and
   `encoding.PARAMS_ON_HEALTH` publishes **one** `params_digest` per party — so a
   party cannot hold two parameter sets and the switch is necessarily simultaneous
   across all participants. Once §3.2.1 field 8 is the jurisdiction artifact's
   digest, every correction to the map or the override table takes that path.
   Candidate resolutions: publish an `effective_cycle` alongside the artifact so all
   parties read one switch cycle by construction; or make `params_digest` per-peer on
   `/health`. Both are larger than this revision should carry.

---

## How the draft evolved (revision history to draft.17)

Document revisions only; none of these change wire version `1.0`.

| Revision | Date | Changes |
|---|---|---|
| `1.0-draft.1` | 2026-08-25 | Initial draft: clean-sheet successor to v0.4.6 |
| `1.0-draft.2` | 2026-08-25 | Altitude bands changed from overlapping (4,000 ft on a 2,000 ft stride) to a disjoint 4,000 ft partition; normative `alt_uncertainty_floor` added (§4.1) replacing the overlap's built-in margin; stride removed from the §3.2 parameter digest; "Key changes from v0.4.6" table added; this versioning scheme documented |
| `1.0-draft.3` | 2026-08-25 | Requirement ids audited: three untagged requirements tagged (`api.TLS`, `api.RATE_LIMIT`, `test.VECTORS`); Appendix E requirement index added, regenerated from the text; Appendix D's OpenAPI document written (`hatm_psi_v1_openapi.yaml`) — 22 error codes cross-checked against §7.6 |
| `1.0-draft.4` | 2026-08-25 | Elements gain a cycle-relative time bucket (`h3:band:bucket`); declarations now mean occupancy within a 1-hour horizon, one bucket in v1.0, with the drift-envelope proxy blessed as the expected construction (`spatial.PROXY_OK`) — no forecasting required, and raising `n_buckets` becomes an annex change (`meta.PARAM_CHANGE`), not a wire revision. Altitude reference changed from pressure (1013.25 hPa) to **WGS84 ellipsoidal height** (`spatial.GEOMETRIC_ALTITUDE` replaces `spatial.PRESSURE_ALTITUDE`); bands restated in metres; `alt_uncertainty_floor` default ±150 m. Canaries declared in every bucket. Wire schemas (Appendix D) unchanged by any of this |
| `1.0-draft.5` | 2026-08-25 | §2 rationale updated with measured benchmark figures: 6.9× throughput and 7.4× smaller wire elements vs the v0.4.x group, verified against RFC 9496 vectors first; 12,288 elements 0.73 s serial, 50,000 in 2.9 s on the reference shape; session storage unchanged (~245 KB). New `flow.REJECT_IDENTITY` (§6.5): the identity element must be refused explicitly, since a common library validation routine accepts it. New `authz.OFFLINE_FETCH` (§9.2): assertions are fetched out of band, never in the exchange path. §9.5 gains an implementation-cost note (authority = keypair + script + static file); §14.1 vectors gain the test authority key and identity-rejection cases |
| `1.0-draft.6` | 2026-08-25 | Counterparty review. §3.2.1 defines the `params_digest` input exactly — a closed, ordered field list with fixed number rendering, replacing the undefined word "canonical"; shared artifacts are digested over published bytes, never re-serialised (`encoding.CANONICAL_PARAMS`, `encoding.CANONICAL_ARTIFACTS`). §8 pins one non-negotiable RFC 9421 profile and takes `@authority` from the annex rather than request headers, since both parties run behind load balancers that rewrite them (`auth.AUTHORITY_FROM_ANNEX`); a reference implementation of the profile ships with the vectors. New §7.1.1: per-pair version negotiation, specified now because it cannot be retrofitted (`api.VERSION_ADVERTISE`, `api.VERSION_PER_PAIR`). Assertion validity becomes an annex parameter capped at 30 days, demonstration value 7 (§9.2). The jurisdiction-set encoding is pinned (`authz.SET_ENCODING`), removing the last undefined use of "canonical". New `spatial.ELLIPSOIDAL_NOT_MSL`: GNSS receivers commonly report MSL, and geoid separation reaches ~9% of a band |
| `1.0-draft.7` | 2026-08-25 | §2 `crypto.GROUP` no longer permits substituting "another prime-order group agreed in Appendix B": the escape hatch pointed at an annex row that does not exist, contradicted `crypto.NO_LEGACY`, and would have let two parties hash into disjoint element spaces while their `params_digest` still matched — a loud failure, but one reported as a canary miss with no cause attached. ristretto255 is now unconditional. New `crypto.GROUP_NOT_A_PARAMETER` records why the group is not in Appendix B (ristretto255 fixes the curve by naming it), why a group change is a §7.1.1 wire version rather than a parameter change, and why §3.2.1 omits it deliberately. Revision-history rows reordered — draft.5 had been filed below draft.6 |
| `1.0-draft.8` | 2026-08-31 | Two independent audits of the rollout plan and of the authorization path. **Two wire changes, both free only while Appendix B is unpopulated.** (a) The element string gains a namespace prefix — `kind:h3:band:bucket`, `d` for a declared element and `k` for a canary probe — replacing the reserved band `-1`, whose safety was a scope claim rather than an arithmetic one: `floor(h/1219.2)` is `-1` for any ellipsoidal height in `[-1219.2, 0)` and the Indian Ocean geoid low reaches about -106 m. (b) §3.2.1 field 8 becomes the SHA-256 of the canonical jurisdiction artifact's published bytes, so the map is bound by content and not by a label — four of five audit lenses independently found that two parties on one version string with different bytes filter asymmetrically, and that neither canary can see it. Canaries: locations now **rotate** per pair per cycle from a published candidate set (`canary.ROTATION`), since a fixed canary proves one cell and one H3 face forever; the position canary's verified target is pinned to the **centre element alone** (`canary.POSITION_TARGET`), because `spatial.PROXY_OK` makes the surrounding covering each party's own and requiring the whole set would fail two conforming implementations against each other; canaries are **exempt from the §9.4 filter** with every candidate mapping to `{INTL}` (`canary.FILTER_EXEMPT`), resolving a contradiction between `canary.FAIL_CLOSED`'s insertion point and §6.3's filter step. Jurisdiction path: the artifact gains a format, totality and immutability rule (`authz.MAPPING_FORMAT`), a load-time pin on `auth.PINNING`'s model (`authz.MAPPING_PIN`), one uppercase alphabet everywhere (`authz.CODE_ALPHABET`), and `authz.BORDER_RULE` becomes a total function with a worked example. `authz.FILTER` is now explicitly **element-scoped, never craft-scoped**, and §4.1's detection guarantee is qualified rather than left false. `authz.FILTER_BINDING` is the keystone: the transmitted `scope_digest` must cover exactly the `M` the transmitted elements were filtered against — the one silent failure in §9, where reusing a prepared declaration under a freshly computed digest ships `M_old` elements beneath an `M_new` attestation with every check agreeing. Assertions gain a pinned JWS profile (`authz.ASSERTION_PROFILE`), presenter binding (`authz.SUBJECT_BINDING`, closing a path where a lapsed operator presents a peer's assertion and §9 is bypassed with no error), publication and retention (`authz.PUBLISH`, `authz.PEER_RETAIN`) closing the round-1 circularity in which the initiator must send a digest derived from an assertion that only arrives in round 2, and a root overlap (`authz.ROOT_OVERLAP`). Audit records now open at the cycle boundary (`fail.CYCLE_RECORD`) and retain the filter's inputs (`audit.FILTER_EVIDENCE`). New §14.4 scopes a participant index and forbids it carrying thumbprints, authority roots or a pair's wire version (`onboard.INDEX_SCOPE`). Also from the earlier pass: `flow.FINGERPRINT`, `flow.CLOCK_DISCIPLINE`, `flow.CALL_OFFSET`, `flow.ID_UNIQUE`, `auth.ROTATION`, `n_canaries` defined, and §14.1 gains vectors for the signature base, the digest input, the filter, a covering **lower bound**, and the rotation rule. `flow.CALL_OFFSET` gains a **per-pair per-cycle spread** on top of its 60 s floor: a fixed offset alone synchronises every initiator in the deployment onto one instant every 300 s, and the cost is quadratic — `N(N-1)/2` pairs, the dominant work being the peer-array double-encryption, clustered further by pair ordering putting one party first in many pairs. Deterministic, sender-side only, and binding `cycle` so colliding pairs do not collide permanently; the cycle boundary itself is explicitly not staggered. `api.RATE_LIMIT` gains a note that its per-pair default does not scale with participant count and should be re-derived from peer count and the retry schedule |
| `1.0-draft.9` | 2026-08-31 | Implementability pass — six defects that would stall a first implementer, found by inventorying every annex row and reference module against the text. All editorial; **no wire change, `params_digest` untouched.** §8's profile table listed `created` and `keyid` as *covered components*; RFC 9421 defines no such component identifiers — they are signature parameters in `@signature-params`, which the table's next row said correctly, so the signature base was not constructible as written. §8 also required responses to be signed while giving one component list with no `;req` and no `@status`, leaving rounds 2 and 3 unspecified on the mandatory verification path; both rows are now given explicitly. `auth.AUTHORITY_FROM_ANNEX` said "the peer's endpoint", which inverts with the reader — signer and verifier built different bases from the same annex — and now names the **addressee**. `api.EVAL_ORDER` gains an order *within* the 400 bucket, moves parsing ahead of authorization and version (the assertion and `wire_version` are body fields, so unparseable JSON cannot be authorization-checked first), and assigns the `created` window to `SIGNATURE_INVALID` rather than leaving it codeless. New `flow.CLAIM_ON_SUCCESS`: a `(pair, cycle)` is claimed only on a 200, restoring a v0.4.6 rule whose loss made the protocol's own retryable codes unreachable — `EVAL_ORDER` puts session (409) ahead of capacity (503), so a responder claiming on receipt would take the claim and then answer `DECLARATION_UNAVAILABLE`, after which every retry is refused non-retryably; the same trap closed over `RATE_LIMITED`. `flow.RETRY` gains an initiate procedure, having previously defined one only for `/psi/complete`. `fail.CYCLE_RECORD` is keyed `(pair_id, cycle)`: `session_id` is chosen by the initiator and not transmitted until `flow.CALL_OFFSET` allows, so a responder-parity cycle had no key at open time. Appendix B gains the **authority registry** row (`iss`, roots, `kid`) that `authz.SUBJECT_BINDING` requires and no row provided, and §9.2 now separates the two senses of "authority" — the RFC 9421 `host[:port]` and the assertion issuer |
| `1.0-draft.10` | 2026-08-31 | Appendix B becomes a **three-tier table** — shared, per operator, per pair — replacing a prose paragraph in which the tier of a row was left to the reader. The tier is not cosmetic: an inventory of the whole document against the annex found rows placed wrongly and rows the body requires that the paragraph never listed. B.1 reproduces §3.2.1's ten digest fields in order and marks which are settled by this specification (seven) and which are transcribed from artifacts that do not exist (two). B.3 records that the **active wire version is the only per-pair row** — rate limits, timeouts, staleness, retention and the cap are per operator, while the canary values, the authority registry, the jurisdiction artifact and the digest fields are shared. New B.4 states the blocking order: the jurisdiction artifact, then its digest, then the canary candidate set (whose members must map to `{INTL}` *under* that artifact, so it cannot be chosen first), then its digest, then the authority registry. It also records that the reference implementation and its vectors are **not** blocked by any of it — §14.1's mapping-artifact fragment is a test parameter block, and the hash-bearing vectors are re-cut against production values as a go-live gate — and repeats that draft.8's two wire changes stay free only until this annex is populated |
| `1.0-draft.11` | 2026-08-31 | Two corrections, both found by building a change note for the counterparty rather than by reading the document again. **Domain separation between §6.8's canary rotation and §6.3's send offset.** Both derived from `pair_id` and `cycle` with no prefix, so both took the same four hash bytes and differed only in the modulus: with `N = 16` against 120 and `gcd(120, 16) = 8`, the send slot fixed three of the four index bits and knowing one value narrowed the other from sixteen candidates to two. Nothing secret leaks -- §2.2 records that known plaintexts do not weaken the construction -- but two normative derivations sharing an input is a property a reviewer must be argued out of rather than one the construction has. Each now carries its own literal prefix, and the rule identifier becomes `sha256-domsep-v1` so the name describes the construction. **Second, an accuracy correction to draft.8's own history row**, which billed two wire changes: digest fields 9 and 10 also changed, from `canary_cell` plus a three-line canary position to `canary_set_digest` and `canary_rotation_rule`, taking the rendered digest input from twelve lines to ten. That is a third change of the same weight, arriving as a consequence of rotation rather than as an edit to the field table, and an implementation written to the twelve-line rendering produces a wrong `params_digest` and a disjoint element space -- visible only as an unexplained canary miss |
| `1.0-draft.12` | 2026-08-31 | `api.EVAL_ORDER` stated **two different orders**. draft.9 corrected the sequence but appended the correction rather than replacing the clause's opening sentence, leaving the superseded order — authorization and version ahead of parsing, one undifferentiated 400 stage — as the first thing an implementer reads, with the corrected order two paragraphs below under "The full order is therefore". Both were normative and they disagree. The clause is now a single ten-stage table, stated once, and it records the non-obvious part explicitly: the 400 codes are not one stage, since parsing is stage 2 and content validation is stage 9 with six stages between them. Found while implementing the clause — the first defect the reference implementation caught in the specification rather than in itself |
| `1.0-draft.13` | 2026-08-31 | Appendix B rows 8 and 9 carry values. The canonical jurisdiction artifact was produced -- 41,162 records, total over the resolution-3 index space, 239 distinct codes, zero border-rule overrides, from Natural Earth 1:10m Admin 0 (public domain) with cells assigned by *intersection* rather than centre-containment -- and a 16-candidate canary set, every member verified to map to exactly `{INTL}` under it. Their digests are `e88af834c70f9d2f` and `0acef14a66ecaa3f`, transcribed rather than authored per `authz.MAPPING_PIN`, and the ten rendered lines now give **`params_digest` = `0beea3e1e948f767`** and the domain separation tag `HATM-PSI-v1.0:0beea3e1e948f767`. Four of B.4's five blocked rows are resolved; **the authority registry is the only one left**, and it is a custody decision rather than an engineering one. Two follow-ons recorded as known rather than assumed: neither artifact has a published URI yet, which `authz.MAPPING_PIN` makes safe to defer but §14.3 step 1 needs; and the empty override table means `authz.BORDER_RULE`'s strict branch is exercised only by the §14.1 vectors and never in production. **The window in which draft.8's wire changes are free is now closing** -- it ends the moment a party hashes with these values |
| `1.0-draft.14` | 2026-08-31 | The two open annex decisions are recorded. §9.1 names the industry working group as the intended custodian of the Demonstration Authority root, and prices the demonstration-phase custody honestly: the key is **not closely held**, so anyone who can reach it can mint an assertion naming any `jur` and **§9 demonstrates the mechanism while enforcing nothing** in this phase. Validation, the filter, the digest, expiry and revocation-by-non-reissue all still run for real, and `authz.ROOT_SWAP` makes a protected or sovereign root a key replacement rather than a protocol change -- what is not demonstrated is that the filter constrains an operator who does not wish to be constrained, and claims about this profile should say so. `authz.SUBJECT_BINDING` bounds the blast radius: a minted assertion is useless without the §8 signing key of the operator it names, so a loose root lets a participant widen its *own* jurisdictions and not impersonate another. New **§B.5 Distribution**: the artifacts ship as a package in the working group's document store, moving to a public repository later. A mutable host is acceptable because `authz.MAPPING_PIN` makes a replaced file a loud startup failure rather than a silent divergence -- the requirement's purpose survives a host that cannot meet its letter -- provided the digest stays in the filename and the annex row, not the location, remains the authenticator |
| `1.0-draft.15` | 2026-08-31 | The authority registry carries an interim Demonstration Authority root: `iss` `hatm-demonstration-authority`, `kid` `hatm-demo-root-1`, and its raw Ed25519 public key with SHA-256 thumbprint. Randomly generated rather than derived from a seed -- a key from a published seed is not a key -- and explicitly interim, since replacement by the eventual custodian is `authz.ROOT_SWAP` plus `authz.ROOT_OVERLAP` rather than a protocol change. **Appendix B.4 now has nothing blocked**; what remains is a published URI for the artifacts (§B.5) and `suspended_after_s` with its fallback, both operating decisions. B.4 also records the distinction between this root, whose private half is held, and §14.1's *test authority key*, which is deterministic and published with the vectors so that §9 is conformance-testable offline -- the two are easy to conflate and only one of them may ever appear in this registry |
| `1.0-draft.16` | 2026-09-01 | Adversarial review of the specification, the reference, the OpenAPI document, the vectors and both artifacts: 120 raw findings, 101 confirmed and none refuted. **One wire change and one artifact re-cut, both still free because nothing is distributed.** (a) The **position canary moves to the `k` namespace**, reversing draft.8's decision that it stay in `d` "so that it traverses the identical path a real craft takes". The reasoning was sound and collided with `canary.FAIL_CLOSED`: both parties declare that element every cycle by construction, so a real craft in the canary's cell and band is byte-identical to it, and `canary.NOT_A_MATCH` then requires both parties to strip the match -- making a genuine co-occupancy there not merely missed but *undetectable in principle*, a second silent exception to §4.1's detection guarantee where this document admits one. What the move costs is one hash prefix; the cell and band are computed before it is applied, so the layer the canary polices is unchanged. New `canary.FORMS_DISTINCT` closes the collision the move creates between the two canary forms. (b) The **candidate set is re-cut**: all sixteen sat at exactly 20,000 m, band 16, 493 m from the nearest edge, so the band edges §6.8 names among the regressions a fixed canary cannot see stayed invisible after rotation was added -- a `round()`-for-`floor()` substitution passed every canary forever while producing disjoint coverings for a quarter of all heights. New `canary.SWEEP` requires vertical spread; the new set disagrees on eight of sixteen. `params_digest` becomes `daad7425e5fe3811`. **Silent-failure rules the reference proved were needed.** `flow.DECLARATION_IS_A_SET` -- duplicates desynchronise the count cross-check on precisely the cycles where a real overlap exists. `flow.CROSS_CHECK_ANSWER` and `flow.CROSS_CHECK_TERMINAL` -- §6.6 never said what the responder *answers* on a mismatch, and left the session open, so the retry §6.7 mandates rewrote the record to `OK` and deleted the evidence. `flow.ARRAY_LENGTH`. `encoding.NOT_REPRESENTABLE` -- rendering a misconfigured `band_width_m` to one decimal made two parties agree on `params_digest` while banding differently, which is the one failure the digest exists to prevent. **Under-determination that made byte-exact implementation impossible.** `crypto.KEY_DERIVATION_EXACT` (HKDF output length, reduction endianness, scalar encoding -- three readings, all correct, one vector), §3.1's H3 index length, `canary.SET_FORMAT` / `SET_INDEX` / `SET_PIN` and a full grammar for the jurisdiction artifact including its header, separators and override records: neither published file's format appeared in this document, so a third implementer could parse neither. `flow.OPERATOR_ID`, which is a hash input in four places. `authz.CODE_SET` -- "assigned" ISO 3166-1 had no shared source of truth, and now means the artifact's own code set. `auth.PARAMS_FROM_WIRE` -- a verifier must rebuild `@signature-params` from the received serialisation, since RFC 9421 leaves parameter order to the signer and re-rendering refuses a conforming peer. **§7.3 had no authorization at all.** The round-3 request carries no assertion, so `api.EVAL_ORDER` stage 3 was unevaluable there, and nothing checked that its sender was a party to the session it named -- any operator with a pinned key could complete another pair's session, with `flow.IDEMPOTENT_COMPLETE` making that first answer final. `api.COMPLETE_NO_ASSERTION`, `api.COMPLETE_SENDER`. Also `api.COMPLETE_NOT_CYCLE_WINDOWED` (§6.7 promises retries past the cycle window) and `api.REQUEST_CYCLE_GOVERNS`. **`api.EVAL_ORDER` gains sub-orders for stages 8 and 9, records that `INTERNAL_ERROR` has no stage, and gains `api.EVAL_ORDER_COMPOSED`** -- the order is a property of the composed receiver, and the natural transport/protocol split evaluates it wrongly while each half looks right. §6.8's opening rationale is corrected: a *consistently* wrong cycle scalar commutes to a fully correct intersection, and only mixed scalars within a session break it. Also `fail.NOTIFY`, `fail.SUSPENDED`, `session.CLIENT_TIMEOUT`, `overview.MATCH_MEANING` -- four normative statements that had no identifier against `meta.REQ_IDS`. §9.3's `M` is a formula rather than a description; §12 is keyed `(pair_id, cycle)` rather than "per session"; `fail.UNKNOWN_FLOOR` is worded to the cycle boundary; retention is one value for the pair at one strength in both places; B.4 precedes B.5. **Appendix E is now generated** by the spec-index tool, which the suite runs in check mode -- the index claimed to be regenerated from the document and was maintained by hand, and a claimed mechanical check that no machine performs stops anyone looking. `size.INGEST_ATTESTED` and `size.CANARIES_ONLY` close the last silent case the review found and the last unreachable row of the error table at once: the canaries that make a wrong-empty intersection loud are also what make a **collapsed declaration pipeline** silent, since a party whose fleet query breaks declares exactly its two canaries and that is wire-identical to an empty sky. No receiver can tell them apart, so the sender attests that its inventory reported and records a canaries-only declaration as such. `DECLARATION_UNAVAILABLE` -- §7.6 stage 10 -- had no path that raised it until this. 93 requirements to 118 |
| `1.0-draft.17` | 2026-09-01 | Make a parameter transition checkable before it happens, rather than after it has failed. `meta.PARAM_CHANGE` has **no overlap window** -- a party mid-transition hashes into a disjoint element space, so there is nothing for two parameter sets to overlap on and the switch is a coordinated flag day at one agreed cycle. Until now the only thing verifying that both sides actually made that switch was the canary, which fires *at* the effective cycle, reports `CANARY_FAILED` with no cause attached, and by then the pair has already lost a cycle to a failure whose diagnosis is "one of ten shared fields differs somewhere". `meta.PENDING_CHANGE_PUBLISHED` puts the scheduled change on `/health` as a single `pending_params_change` object carrying the target `params_digest` and its `effective_cycle` -- one object rather than two nullable fields, so that "I know what we are changing to but not when" cannot be expressed, since half a scheduled change is not something a peer can check and a field that can be filled in halfway eventually is. Each side can then confirm before the cycle arrives that the other computed the same target for the same moment, and a divergence surfaces while it is still cheap. `encoding.DIGEST_INPUTS_ON_HEALTH` publishes digest fields 8 and 9 -- `jurisdiction_mapping_version` and `canary_set_digest` -- beside `params_digest`. The composite is a hash of ten fields, so on its own it answers *whether* two parties disagree and never *about what*; these two are the inputs that can diverge without anyone having edited a parameter, a stale copy of a published file being the likeliest cause by some margin. Publishing them turns "our digests differ" into "you are on the previous jurisdiction artifact". Neither discloses anything: both are digests of files every participant already holds. `meta.PENDING_NOT_ENFORCED` states the limit deliberately. A receiver MUST NOT refuse an exchange on anything read from a peer's `/health`: making the exchange conditional on a poll adds a dependency and a failure mode to the endpoint that has to keep working when everything else is broken, and the mismatch it would guard against is already caught loudly by the canary. Advertise; do not enforce. None of this is a wire change -- `/health` is not part of the exchange, `/psi/*` is untouched and `params_digest` is unchanged at `daad7425e5fe3811`. Appendix B's pending-change row now carries the target digest as well as the cycle, and Appendix D's `Health` schema requires all four fields. 118 requirements to 121, 64 vectors to 68 |

---

## Changes at release candidate 1

- **Authorization leaves the core.** State authorization (draft.17 §9) is no longer
  part of the base protocol. It becomes an optional per-pair extension with its own
  document, its own OpenAPI file and its own test vectors. A pair that never adopts
  it runs the full exchange without it. Because the core no longer depends on §9,
  its detection guarantee (§4.1) is now unconditional rather than qualified by a
  jurisdiction-filter exception. Evaluation-order stage 3 — the 403 authorization
  bucket — is reserved rather than deleted, so the ten-stage numbering is identical
  whether or not a pair reads the extension document.

- **The canary shrinks to one element.** It is now a single derived value per pair
  per interval, `k:<pair_id>:<cycle>`, hashed under the same domain-separation tag
  as a declared element. The reasoning is in the §6.8 section above: the position
  form exercised deterministic code against a height read from a file, not from
  telemetry, so it repeated what the fixed vectors already checked and could not
  catch a party using the wrong altitude datum or unit on a real position. Spatial
  correctness — the cell a position near a pentagon or a face boundary resolves to,
  behaviour at the antimeridian and at high latitude, a band index at both sides of
  a band edge and at exactly half a band — moves to the vector suite instead. The
  candidate-set artifact, its rotation rule and its two digest fields are gone.

- **Time buckets become absolute.** A bucket is `floor(t / bucket_width_s)` on POSIX
  seconds: self-describing, and carrying no cycle number. The coverage window for
  interval `i` is `[i × interval_s, i × interval_s + horizon_s)`, anchored at the
  start of the interval, so a declaration prepared ahead of time stays exact rather
  than aging within the window. Both parties compute the identical window for a
  shared interval, so there is no boundary straddle to reason about and the
  detection-guarantee argument is simpler for it. `bucket_width_s` joins the
  parameter digest; `n_buckets` — a v1.0 field that only ever held the value `1` —
  is removed.

- **Scalars are per session, not per pair per cycle.** Each party draws a scalar
  fresh from a CSPRNG when a session opens and destroys it when the session closes,
  which is forward secrecy the HKDF derivation never had: no key exists afterward
  that could unblind a past declaration. The HKDF-from-master-secret construction
  and its three under-determined pins (§2.1 above) are gone entirely.
  `crypto.KEY_PER_PAIR` — that two peers cannot link a party's ciphertexts by
  comparing them — now holds by construction, since a fresh random scalar cannot
  repeat across sessions, rather than by a derivation rule that had to be gotten
  exactly right.

- **The exchange interval is a per-pair annex value, not a wire constant.**
  `interval_s` defaults to 300 s and MUST NOT be set below 300 s, which is what
  keeps the send-offset floor and its per-pair spread inside the interval. `cycle`
  survives, but only as a scheduling and deduplication index: it drives role
  parity, the one-session-per-cycle rule, the cycle window, which audit record a
  cycle's outcome is filed under, and the canary's derivation. It no longer appears
  inside any hashed element string and no longer enters any key. The wire field
  keeps the name `cycle` so existing tooling that reads it does not need to change.

- **Units are SI throughout.** A band is 1,000 m of WGS84 ellipsoidal height,
  `band_index = floor(height_m / 1000)`; the altitude floor is 12,000 m;
  `band_width_m` renders as a decimal integer. The old width, 1,219.2 m, was 4,000 ft
  carried over from pressure-altitude flight levels — an aviation convention this
  protocol no longer has a reason to keep, now that the datum is GNSS ellipsoidal
  height and flight levels are out of scope. An integer band width also makes
  banding exact in integer arithmetic; `encoding.NOT_REPRESENTABLE` now polices
  integer rendering (a non-integer value is refused, never rounded) instead of a
  one-decimal rule.

- **Message and assertion signatures move to ECDSA P-256.** RFC 9421's
  `ecdsa-p256-sha256` for messages, JWS `ES256` for assertions, in place of Ed25519.
  Signatures are fixed-length 64-byte `r || s`; low-`s` is mandatory and vectored;
  RFC 6979 deterministic nonces are recommended but declared an unverifiable
  requirement, since a verifier cannot check how a signer generated its nonce.
  `keyid` becomes the RFC 7638 JWK thumbprint. A JWKS entry may carry an `x5c`
  certificate chain for out-of-band trust evaluation; no certificate travels on the
  wire; the authorization extension gains a PKI profile with a per-pair trust-anchor
  row. The reason is external to this protocol: the device-certificate profiles of
  the FAA's Non-Person Entity PKI carry only RSA or ECDSA P-256 subject keys, and
  cloud key-management and HSM products support P-256 far more widely than
  Ed25519 — so an operator can later present a CA-issued key with no wire change on
  either side. See *X.509 Certificate Policy for the FAA Non-Person Entity (NPE)
  Certification Authority*, version 1.5,
  https://idms-repository.faa.gov/cp/FAA-NPE-CP.pdf (§6.1.5–6.1.6, §7.1.3, §10) —
  cited by title, version and URL only, per its FOR OFFICIAL USE ONLY marking.

- **Two reviewer proposals were considered and not adopted.** Replacing H3 with a
  dependency-free latitude/longitude grid was rejected: cubes in Earth-centred
  coordinates do not tile a thin spherical shell, and H3 resolution-3 cells already
  vary in area by about 2.4×, so a bespoke grid would not remove the non-uniformity
  it was proposed to fix. Declaring nominal and off-nominal positions as separate
  sets was parked rather than rejected outright: a category folded into the element
  string blocks matches across categories, and the only workable form available
  today is to declare their union, which is what the coverage obligation already
  does.

- **Editorial.** rc.1 adds a short walkthrough as its own §1, a glossary, and
  consolidates requirement identifiers from 121 to about 63 by folding "MUST NOT do
  the obvious wrong thing" clauses into the parent requirement they guard, as a
  note rather than a separately numbered id. This document is itself part of that
  consolidation: it is where the argument for each requirement now lives, so the
  requirement text in the specification can be short enough to implement from
  directly.

## The joining model, added to release candidate 1 before it was shared

On 2026-09-09, before release candidate 1 had been shared with anyone, its joining model
was replaced by the one below. The wire, the shared parameters and `params_digest` are
untouched.

**Why the index became more than a locator.** The first cut kept every key thumbprint out of the
participant index, on the argument that an index carrying both an address and the pin
that endorses it lets one compromised maintainer replace both in one commit. That
argument still holds, and the release candidate does not put unendorsed thumbprints in the index. What it
adds is a way for the *endorsement itself* to travel: a **sponsored introduction**, a
signature by an existing operator over `operator_id` and thumbprint, verifiable by every
reader with a key it already pins (`auth.INTRODUCTION`). The index carries thumbprints
only inside such introductions, and a reader accepts one only with two valid signatures
from live operators. A tampered entry fails the check; the repository's integrity is not
what is trusted.

**Why two sponsors and not a central authority.** The ecosystem the joint plan borrows
from (ASTM F3548 as InterUSS implements it) vouches for every participant through one
authorization server whose public key everyone holds. That is the cleanest onboarding
possible, and it would put a central service on the critical path of the first
exchange, against the protocol's first tenet. Two sponsors give the same property —
someone vouched, verify with a key you already trust — with no new service, and the
verification is identical whether the signatures come from two operators or, later,
from a single Alliance root: the introducer set is configuration, not protocol. Two
rather than one so that no single operator can introduce a key on behalf of everyone;
the founders can always supply two.

**Why rotation became continuity.** With introductions in place, an operator's current
key is the natural sponsor of its next one: a single self-signed introduction, published
in the index, reaches every peer on its next refresh, and the seven-day overlap gives
them time to pick it up before signing switches. The out-of-band route stays for pairs
that want it.

**Why pairs became implicit.** With per-operator rows in the index and defaults for
every per-pair row, a pair has nothing left to negotiate, so recording each one was
paperwork that a newcomer's sponsors would have had to do for every existing operator.
Every two live operators now form a pair; the index records only exceptions and
suspensions. The defaults are the values the annex already named: 300 s, 183 days, the core
profile, wire `1.0`.

**Why the shadow week is a local rule.** Gate 3 needed both operators of a pair to act.
As a SHOULD in the core (`flow.SHADOW`) it is what each party's software does with a
newly pinned peer on its own, and nothing on the wire distinguishes it. The canary, the
count cross-check and the `UNKNOWN` floor are what make an unwatched week safe: a broken
pair is loud within minutes, and a `FAILED` or `CANARY_FAILED` cycle restarts the count.

**What this costs.** Two sponsors can introduce a key on behalf of everyone. An impostor
introduced that way takes part in blinded exchanges and learns, at most, which coarse
cells others occupy where it declares itself, bounded by the cap its sponsors vouched
for in its index entry. The introductions are signed and accountable under the
participation agreement, and removing them revokes the key everywhere within a day.
For a discovery-only demonstrator among operators who have signed the same agreement,
that is the trade the operators chose over a manual pin at every operator for every
newcomer.

## The cap became a published number, before release candidate 1 was shared

Release candidate 1 first carried the declaration cap as a formula:
`ceil(max_craft × per_craft_budget × headroom) + 1`, with `per_craft_budget` the most
one craft could produce at `staleness_max` under the party's coverage policy. The
formula was honest and it was the wrong shape. Multiplying every craft by the single
worst case — stale and climbing at once — gave an operator with a few station-keeping
craft a cap several times what it declares at float, and a large drifting fleet a cap so
wide that the cap no longer meant anything as the privacy commitment §13 says it is: the
sky a party can probe in one cycle. A validator could check the arithmetic and could
not check whether the number made sense.

So the cap is now one published integer per party (`size.CAP_PUBLISHED`), sized by the
party to the fleet it plans to operate, with the arithmetic stated in its coverage-policy
row, and judged by the two sponsors who admit it and the maintainer who merges any
change. What stays mechanical is what makes the number mean something: a sender never
exceeds its own cap and aborts rather than trims (`size.NO_TRUNCATION`), a receiver
refuses anything longer (`DECLARATION_TOO_LARGE`), and a raise waits a day for the
peers' index refresh. What became guidance is the sizing, now in §5 and in
`psi_discovery.sizing`: a fleet's need is close to `N × C × B × K + S`, where the cells one
craft touches over the window, `C`, is the cell count of its forecast volume or, without
one, `(A + P·r + π·r²) / A` for a reach `r` — the area of a cell grown by the reachable
disk, over the area of the cell — which matches H3 to within 1 % in simulation. The
formula is what a sponsor holds up against the number; it is not what a validator
enforces, because among a handful of operators who sign the same agreement the judgement
is cheap and a rigid rule would be wrong more often than the people reading it.
