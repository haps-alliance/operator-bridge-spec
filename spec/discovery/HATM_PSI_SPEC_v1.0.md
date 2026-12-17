# HATM Private Set Intersection — Specification v1.0

**Status: FINAL, version `1.0.0`.** This is the text of release candidate `1.0-rc.2` with editorial corrections only: no requirement is added or changed, and the wire, the shared parameters (§3.2.1, `params_digest` `31bad0235353d93c`) and the vectors are those of `1.0-rc.2`. A correction that changes nothing on the wire is a patch version (`1.0.1` and on); a change to any shared parameter is a new version with a new `params_digest`, made only by agreement among the implementing operators.

**Document revision: `1.0.0`.** **Wire version: `1.0`.** The wire version is what implementations speak: it appears in every request (§7.1), in the endpoint path (§7) and in the hash domain-separation tag (§3.2), and it changes only on a breaking change. The document revision tracks this text and never appears on the wire; a revision ending in `-dev` is a working label that no release carries.

**Companion documents.** `HATM_PSI_AUTHZ_EXTENSION_v1.0.md` is the optional authorization profile (§7.1.2); it is not required for v1.0 conformance. `DESIGN_RATIONALE.md` is informative and holds the reasoning behind every choice made here. `hatm_psi_v1_openapi.yaml` is Appendix D. `testkit/vectors/appendix-a.json` is Appendix A. `participants.json` in the operators' implementation repository is the participant index (§13.3, Appendix B); the reference validates its format (`psi_discovery.directory`).

## Glossary

| Term | Meaning |
|---|---|
| **operator id** | A participant's identifier, `^[a-z0-9](?:[a-z0-9-]{1,30}[a-z0-9])$`, recorded in the Appendix B registry (§6.2). |
| **pair id** | Two operator ids sorted by Unicode code point and joined with `~`, e.g. `alpha~bravo` (§6.2). |
| **interval, cycle** | The pair's exchange period, `interval_s` (Appendix B). `cycle = floor(unix_time / interval_s)` numbers intervals; it schedules and deduplicates and enters no hash (§6.1). |
| **session** | One three-message exchange, identified by a `session_id` the initiator chooses (§7.1). |
| **element** | A string naming one cell of airspace for one hour of time, `d:<cell>:<band>:<bucket>`, hashed to a group element before it leaves the party (§3.1). |
| **declaration** | The set of elements a party sends in an interval: every element any of its craft could occupy in the coming horizon, plus the canary (§4.1, §6.8). |
| **cell** | An H3 resolution-3 cell, about 120 km across, written as its 15-character lowercase hexadecimal index (§4). |
| **band** | A 1,000 m slab of WGS84 ellipsoidal height, `band_index = floor(height_m / 1000)` (§4). |
| **bucket** | One hour of POSIX time, `bucket = floor(t / bucket_width_s)` (§3.1). |
| **canary** | The one element both parties of a pair always declare, `k:<pair_id>:<cycle>`, whose presence in the intersection proves the exchange worked (§6.8). |
| **params_digest** | The 16-hex-character digest of the seven shared parameters; it is bound into every hash, so parties that disagree on it match nothing (§3.2). |

---

## 0. Purpose and scope

Two or more stratospheric operators discover, at an agreed interval, whether their craft could occupy the same region of airspace within the coming hour, without any party revealing positions outside the intersection. The exchange is bilateral and synchronous: three signed HTTPS messages per pair per interval, with no central service, no shared database and no runtime dependency on any third party. An optional per-pair profile adds authorization by a national authority; it is specified in the companion extension document and is not part of the v1.0 conformance claim.

**In scope:** horizon declarations satisfiable from current position alone (§4.1); the synchronous three-message exchange; a continuous self-test (§6.8); conformance vectors and an onboarding procedure (§13).

**Out of scope (Appendix C):** asynchronous transport; any cryptographic construction other than the one in §2; the institutional questions of who authorizes whom.

### 0.1 Requirement identifiers

`[hatm.v1.meta.REQ_IDS]` Every normative requirement in this document carries a stable identifier, rendered `[hatm.v1.<area>.<NAME>]` at the point it is stated and cited as `<area>.<NAME>` elsewhere. Appendix A vectors cite the identifiers they exercise and the suite publishes the union of those citations, so a requirement without a vector is a known vector-coverage gap that can be queried rather than discovered. A citation does not establish every deployment property of the requirement (§13.1). Conformance language (MUST / SHOULD / MAY) follows RFC 2119 and RFC 8174.

---

## 1. How to implement this (informative)

This section has no requirements of its own. It walks the protocol once in order, citing the requirement that governs each step, so that a reader can build an implementation from here and use the rest of the document as the reference for each step.

### 1.1 What you need before the first exchange

1. An **operator id** (`flow.OPERATOR_ID`), unique in the deployment.
2. An **ECDSA P-256 signing key**, its public half published as a JWKS at your `jwks_url` (§8.1). Its RFC 7638 thumbprint is both your `keyid` on the wire (`auth.KEYID`) and the value your peers pin from Appendix B (`auth.PINNING`).
3. Your **Appendix B rows**: `authority` (the exact `host[:port]` peers sign as `@authority`), `base_url`, your cap (§5), timeouts, and an operations contact.
4. The **seven shared parameters** of §3.2.1 and the `params_digest` they render to. Compute it yourself from the rendering rule; compare it to Appendix B. If it differs, stop: nothing you hash will match anything.
5. A **clock within ±30 s of UTC** (`flow.CLOCK_DISCIPLINE`). Compare against a peer's `/health` `server_time` before going live.
6. Each pair's `interval_s` (Appendix B; 300 s unless agreed otherwise).

### 1.2 Every interval, for each pair

1. **Compute the cycle**: `cycle = floor(unix_time / interval_s)` (§6.1).
2. **Decide your role** from the pair id and the cycle's parity (`flow.INITIATOR`). The party sorting first initiates on even cycles.
3. **Open the audit record** for `(pair_id, cycle)` as `UNKNOWN` (`fail.UNKNOWN_FLOOR`), before doing anything else.
4. **Build the declaration.** For each in-scope craft (§4.2–§4.4), take every cell, band and bucket it could occupy during the window `[cycle × interval_s, cycle × interval_s + horizon_s)` (`spatial.COVERAGE`) and render each as `d:<cell>:<band>:<bucket>` (§3.1). Deduplicate (`flow.DECLARATION_IS_A_SET`). Check that the count **plus one for the canary** does not exceed your cap (`size.CAP_PUBLISHED`); if it does, abort the cycle and alert, never trim (`size.NO_TRUNCATION`). Append the canary `k:<pair_id>:<cycle>` (`canary.CELL`, `canary.FAIL_CLOSED`). Shuffle (`flow.SHUFFLE`) and remember the order.
5. **Hash and blind.** Hash each string to a ristretto255 point under the domain-separation tag `HATM-PSI-v1.0:<params_digest>` (§2, §3.2). Draw a fresh random scalar for this session (`crypto.SCALAR_PER_SESSION`) and multiply every point by it.

### 1.3 If you are the initiator

1. Wait until `cycle_start + 60 s + offset` (`flow.CALL_OFFSET`), then `POST /psi/initiate` with the blinded array, signed (§8).
2. On `200`: the response carries your array double-blinded **in the order you sent it** and the responder's blinded array. Multiply each of theirs by your scalar, take the first 16 bytes of the SHA-256 of each result, and compare that set to the double-blinded values of your own array: position `i` of your array matched if its returned value is in the set (`flow.ORDER_PRESERVED`). Count the distinct matches (`flow.CROSS_CHECK`).
3. `POST /psi/complete` with the responder's array double-blinded **in the order received** and your count.
4. On `200`: compare the responder's count with yours. If they differ, discard everything and record `FAILED_INCONSISTENT`. Otherwise verify the canary is among your matches (`canary.VERIFY`), strip it (`canary.NOT_A_MATCH`), record `OK` with the matched elements, and destroy the scalar.
5. On a retryable error (§7.6), retry with a **fresh** `session_id` and a fresh scalar (`flow.RETRY`); on a non-retryable one, or a response whose signature does not verify or whose arrays fail `flow.VALIDATE` or `flow.ARRAY_LENGTH`, record `FAILED` with the cause and alert (§10).

### 1.4 If you are the responder

1. Verify the signature first (`auth.VERIFY`), then evaluate the stages of `api.EVAL_ORDER` in order and answer the first failing code.
2. Build your own declaration for the **request's** cycle (`api.REQUEST_CYCLE_GOVERNS`), blind it with a fresh scalar, and double-blind the initiator's array in the order received. Answer `200` with both; the `(pair, cycle)` is now claimed (`flow.ONE_SESSION`).
3. On `/psi/complete`: check the returned array's length (`flow.ARRAY_LENGTH`), compute your matches by position, compare counts, answer `200` with your own count even when they disagree (`flow.CROSS_CHECK`), verify and strip the canary, record, destroy the scalar. Answer a repeat of the same request with the same result (`flow.IDEMPOTENT_COMPLETE`).

### 1.5 Recording and alerting

The record you opened at the interval boundary is overwritten with the outcome (§10). Every outcome row in §10 that says "alert" must reach a person (`fail.NOTIFY`). `DEGRADED` and `CANARY_FAILED` are completed exchanges that look healthy to a liveness monitor; they are why the alert destination is an annex row and not a log level.

### 1.6 Conformance, in order

Run the Appendix A vectors and publish the suite identifier on `/health` as `vector_suite_passed` (§13). Exchange with the reference mock (§13.2). Go live with a pair only when its canary has matched on the first live cycle.

### 1.7 Worked example

Every value below is produced by the reference implementation and appears in Appendix A (`walkthrough/example`), so an implementation can be checked one step at a time.

```
shared parameters (§3.2.1)           params_digest = 31bad0235353d93c
domain separation tag                HATM-PSI-v1.0:31bad0235353d93c

pair                                 alpha~bravo,  interval_s = 300
cycle                                5785633   (window [1735689900, 1735693500) = 2025-01-01T00:05:00Z to 01:05:00Z)
buckets covered                      482136, 482137
initiator this cycle                 bravo (odd cycle: the party sorting second)

one craft: cell 832a10fffffffff, height 20,500 m  →  band 20; one element per bucket
elements                             d:832a10fffffffff:20:482136
                                     d:832a10fffffffff:20:482137
hash-to-group of the first (hex)     3e42f86fde36a8785fde7152b4bb38851ffd509e88a33af2109460b292c86b03

canary                               k:alpha~bravo:5785633
hash-to-group (hex)                  926b099f37849bd576dea032ae33cf3993ea3465d577528fd8e1ad650e1d271d

signature base for bravo's round-1 request to alpha (body {"wire_version":"1.0"}),
keyid = bravo's thumbprint:
"@method": POST
"@authority": alpha.example:443
"@path": /hatm/v1/psi/initiate
"content-digest": sha-256=:kzJ9Foeav1lgRaA18aeW+m0SPm81Y0eGx7acpKp1gVM=:
"@signature-params": ("@method" "@authority" "@path" "content-digest");created=1735689900;keyid="i-RMP30_sYyCovV51wCq5OQAr5ssWamGEgnQFgzLhSo";alg="ecdsa-p256-sha256"
```

The blinded value of an element depends on the session's random scalar; Appendix A's `exchange/full-worked-exchange` states the scalars it used and the permutation its deterministic shuffle produced, so the whole exchange can be recomputed.

---

## 2. Cryptographic parameters

| Parameter | Value |
|---|---|
| Group | **ristretto255** (RFC 9496) — prime-order, cofactor-free |
| Hash-to-group | RFC 9380 `ristretto255_XMD:SHA-512_R255MAP_RO_` |
| Domain separation tag | `HATM-PSI-v1.0:` ‖ `params_digest` (§3.2) |
| Operation | `E_k(x) = k · H(x)` (scalar multiplication) |
| Scalar | Fresh per session from a CSPRNG, reduced mod the group order `L`; its canonical form is the 32-byte little-endian encoding RFC 9496 defines |
| Wire format, single-encrypted | Base64url (unpadded) of the 32-byte canonical ristretto255 encoding |
| Wire format, double-encrypted | Base64url (unpadded) of the first 16 bytes of SHA-256 of the 32-byte encoding |

`[hatm.v1.crypto.GROUP]` Implementations MUST use ristretto255 with the RFC 9380 suite above: `expand_message_xmd` with SHA-512 producing **64 bytes**, mapped with the ristretto255 one-way map, under a domain separation tag that is **exactly** the §3.2 tag and nothing else (the suite identifier is not prepended). The group is not an Appendix B parameter and MUST NOT be substituted per pair; a different group is a new wire version (§7.1.1). Raw X25519 scalar multiplication MUST NOT be used (its cofactor leaks the scalar modulo 8), and no other ciphersuite may be offered or accepted. A group in which one logical point has several encodings would let two parties hold the same element and compare unequal, which is a wrong empty intersection that looks healthy.

`[hatm.v1.crypto.SCALAR_PER_SESSION]` A party MUST generate a fresh scalar for each session from a cryptographically secure random source — `crypto_core_ristretto255_scalar_random`, or 64 uniformly random bytes reduced mod `L` by the RFC 9496 wide reduction — MUST use that one scalar for both of its rounds of that session, MUST NOT reuse it in any other session, and MUST destroy it when the session closes (§9). Because a scalar is used with one peer only, no two peers ever see one party's elements under the same blinding and cannot link them; because it never persists, no key exists afterwards that could unblind a recorded declaration.

The construction hides everything outside the intersection under the decisional Diffie–Hellman assumption in ristretto255; a party learns the peer's declared-set *size* and its matched elements, and nothing else. The canary is a known plaintext and does not weaken this.

---

## 3. Element encoding

### 3.1 Element strings

```
element_string = "d:" || h3_index_hex || ":" || band_decimal || ":" || bucket_decimal
canary_string  = "k:" || pair_id      || ":" || cycle_decimal
```

`[hatm.v1.encoding.ELEMENT]` `h3_index_hex` is the H3 resolution-3 index of the cell (§4) as **exactly 15 lowercase hexadecimal characters with no leading-zero padding**; `band_decimal` is the band index (§4) and `bucket_decimal` the bucket (below), both as decimal integers with no leading zeros and no sign; `pair_id` and `cycle_decimal` are defined in §6.2 and §6.1. The two namespaces `d` and `k` MUST NOT overlap: a craft is declared only under `d`, and the canary exists only under `k`. The group element is `H(string)` under the §2 hash-to-group with the §3.2 tag, over the UTF-8 bytes of the string. A 16-character zero-padded index, an uppercase digit or a leading zero hashes to a different element, so a party differing on any of these shares no cell with anyone.

`[hatm.v1.encoding.TIME_BUCKET]` `bucket = floor(t / bucket_width_s)`, where `t` is POSIX seconds (UTC, no leap-second adjustment) and `bucket_width_s` is the Appendix B value (default 3600). Buckets are absolute and self-describing; the element carries no cycle and no interval. Which buckets a declaration must cover is given by `spatial.COVERAGE`.

### 3.2 Domain separation and parameter binding

`[hatm.v1.encoding.PARAMS_DIGEST]` The domain separation tag is `HATM-PSI-v1.0:` followed by `params_digest`, which is computed over the **explicitly enumerated, ordered field list** in §3.2.1 and never over "the parameter block" as a document. Each field is rendered as `key=value` with the encoding its row gives, the lines are joined with a single `\n` (no trailing newline), the result is encoded as UTF-8, and

```
params_digest = hex( SHA-256(lines)[0..8] )
```

where `[0..8]` denotes the first 8 bytes, so the digest is 16 lowercase hexadecimal characters. Two parties operating with different shared parameters hash the same airspace into disjoint element spaces and match nothing, including the canary, so a parameter mismatch is a loud first-cycle failure rather than a plausible-looking empty intersection.

#### 3.2.1 The digest input, exactly

| Order | `key` | Value encoding |
|---|---|---|
| 1 | `wire_version` | the string, `1.0` |
| 2 | `h3_resolution` | decimal integer, no leading zeros: `3` |
| 3 | `band_width_m` | decimal integer, no leading zeros: `1000` |
| 4 | `band_datum` | the string `wgs84_ellipsoidal` |
| 5 | `alt_uncertainty_floor_m` | decimal integer: `150` |
| 6 | `horizon_s` | decimal integer: `3600` |
| 7 | `bucket_width_s` | decimal integer: `3600` |

With the values in this table the input is the seven lines

```
wire_version=1.0
h3_resolution=3
band_width_m=1000
band_datum=wgs84_ellipsoidal
alt_uncertainty_floor_m=150
horizon_s=3600
bucket_width_s=3600
```

and **`params_digest` = `31bad0235353d93c`**, giving the tag `HATM-PSI-v1.0:31bad0235353d93c`. The list is closed: adding a field is a wire change. `horizon_s` MUST be a positive multiple of `bucket_width_s`.

`[hatm.v1.encoding.NOT_REPRESENTABLE]` A party whose configured value cannot be rendered **exactly** by its row's encoding MUST refuse to start and MUST NOT round to fit. A `bucket_width_s` of `3600.5` rendered as `3600` makes two parties agree on `params_digest` while bucketing time differently, with every alarm green.

`[hatm.v1.meta.PARAM_CHANGE]` A change to any shared parameter takes effect at a cycle agreed in Appendix B, and parties MUST NOT apply it at different cycles. A party with a scheduled change MUST publish it on `/health` as `pending_params_change` (§7.4), an object carrying the target `params_digest` and the `effective_cycle`, so that both sides can confirm they computed the same target for the same cycle before it arrives. A parameter change has no overlap window; a mis-timed switch fails the canary at the effective cycle. This mechanism governs the parameters that are digest inputs (§3.2.1) and only those: a divergence in one of them puts the two parties in disjoint element spaces, so the canary misses and the mismatch is loud at the first cycle. `altitude_floor_m` is deliberately **not** a digest input and is **not** changeable by this mechanism — two parties differing on the floor would exchange successfully and simply disagree about which craft were in scope, with nothing on the wire to show it. It is FIXED for wire `1.0` (Appendix B); moving it is a wire-version change.

---

## 4. Spatial parameters

| Parameter | Value |
|---|---|
| Horizontal grid | H3, resolution 3 (about 120 km across) |
| Altitude bands | Disjoint partition, **1,000 m** wide: `band_index = floor(height_m / 1000)` |
| Altitude reference | **WGS84 ellipsoidal height** (geometric), anchored at ellipsoid zero |
| Minimum altitude uncertainty | `alt_uncertainty_floor_m` (Appendix B; default ±150 m) — §4.1 |
| Altitude floor | `altitude_floor_m` (Appendix B, shared; 12,000 m ellipsoidal height): craft at or above it are in scope (§4.1) |
| Horizon | `horizon_s` (default 3600 s) ahead of the interval start — §4.1 |

`[hatm.v1.spatial.HEIGHT_DATUM]` Band indices MUST be computed from WGS84 **ellipsoidal** height obtained from a geometric source (GNSS or equivalent). Height derived from pressure altitude through an atmospheric model MUST NOT be the primary source, and height above mean sea level MUST be converted to ellipsoidal height before banding; each party records in Appendix B whether its receiver reports ellipsoidal or mean-sea-level height and the conversion it applies. A pressure model's error is systematic across a fleet, and geoid separation reaches about ±100 m and varies by location; either would band identically positioned craft differently on the two sides with no signal on the wire. A negative band index is not expressible in §3.1's grammar; a height that yields one is below the floor or in the wrong datum, and is refused rather than encoded.

### 4.1 The coverage obligation

`[hatm.v1.spatial.COVERAGE]` A craft is **in scope** when it is airborne and its WGS84 ellipsoidal height is at or above the shared `altitude_floor_m`, whatever its flight phase; a party MUST declare every in-scope craft and MAY also declare craft below the floor. The declaration a party sends in interval `i` MUST contain, for each in-scope craft, every `(cell, band, bucket)` element whose region the craft could occupy at any time during the window

```
[ i × interval_s ,  i × interval_s + horizon_s )
```

that is, every bucket `b` with `floor(i × interval_s / bucket_width_s) ≤ b ≤ floor((i × interval_s + horizon_s − 1) / bucket_width_s)` (integer arithmetic; the window is half-open, so a bucket ending exactly at the window's start is not covered), and within each such bucket every cell and band the craft's occupancy volume touches. The volume MUST account for position-fix error, altitude error, drift since the last fix (§4.3) and possible motion across the window. How the covering is constructed is each party's own choice and is not interoperability-relevant: a party MAY grow its current position by a drift envelope and MAY narrow that with a trajectory forecast, and nothing on the wire reveals which. The window is anchored at the interval start, not at the send moment, so a declaration prepared before the boundary (`flow.PREPARE`) stays exact. With the default parameters the window intersects at most two buckets.

`[hatm.v1.spatial.ALT_FLOOR_UNCERTAINTY]` The assumed altitude error MUST NOT be smaller than `alt_uncertainty_floor_m` unless the party records a measured altimetry accuracy in Appendix B, in which case that value is the floor. With disjoint bands, declaring only the band containing the raw altitude recreates a blind spot at every band edge; the floor is what closes it.

**Detection guarantee (informative).** Both parties of a pair compute the same window for a shared interval, so every bucket that intersects it is covered by both. If their occupancy volumes overlap in space during that window, any point of the overlap lies in exactly one cell, one band and one bucket, both volumes touch that element, and both parties declared it. There is no boundary blind spot, horizontal, vertical or temporal, and no straddle case between intervals.

**Informative construction.** Take the craft's current position; grow it horizontally by `max_speed × (horizon_s + staleness)` and vertically by achievable vertical motion plus `alt_uncertainty_floor_m`; declare every cell and band that volume touches, in every bucket the window intersects. For a quasi-stationary platform that is typically 1–7 cells × 1–2 bands × 2 buckets.

### 4.2 Out-of-scope craft

`[hatm.v1.spatial.LOG_EXCLUSIONS]` A craft excluded from a declaration — below the altitude floor, simulated, or position expired — MUST be logged with its exclusion reason, and the log MUST be retained with that cycle's audit record (§11) rather than left to a local log's rotation. After an incident the question is almost always about the craft that was not declared.

### 4.3 Stale positions

`[hatm.v1.spatial.STALENESS]` When a craft's latest position is older than `staleness_warn` (Appendix B; default 180 s) the party MUST NOT drop the craft: it MUST grow the occupancy volume for the additional drift time and keep declaring the larger covering, and SHOULD alert its operator. Beyond `staleness_max` (default 1800 s) the party MUST stop declaring the craft, MUST mark its exchanges `DEGRADED` (§10) and MUST notify its operator. A silently missing craft is a missed conflict.

### 4.4 Simulated craft

`[hatm.v1.spatial.NO_SIMULATED]` Simulated or test craft MUST NOT be declared unless explicitly agreed between the pair in advance, enabled by configuration, and logged on every cycle. The canary of §6.8 is the agreed, always-on exception and never reaches a match report. A counterparty investigating a phantom has been harmed, not tested.

---

## 5. Declaration size

`[hatm.v1.size.CAP_PUBLISHED]` Each party publishes one integer, `cap`, in its Appendix B.2 entry: the most elements, canary included, it will send in one declaration for the fleet it plans to operate. **The declaration as sent, canary included, MUST NOT exceed `cap`**: a party checks `count + 1 ≤ cap` before appending the canary, and a receiver MUST refuse an array longer than the sender's published cap `DECLARATION_TOO_LARGE`. The cap is the party's own number, sized to its fleet's need with a margin of its choosing, and the party MUST state how it was sized in its coverage-policy row, so that the sponsors who admit it (§13.3) and the maintainer who merges a change can judge it; the guidance below is the yardstick they hold up, not a formula a validator enforces. A raise reaches a peer only at that peer's next index refresh (§8.1: at least every 24 hours), so a party MUST NOT send more than its previously published cap until 24 hours after publishing the new one; a reduction applies at once. The cap is a privacy commitment as much as a resource bound: it limits the sky a party can probe in one cycle, which is why it is sized to the fleet and not to the worst case of every craft at once.

**Sizing guidance (informative).** A fleet's need is close to `N × C × B × K + S`: `N` the craft the party plans to have in scope at once; `C` the cells one craft's occupancy volume touches over the window — the cell count of its forecast volume, or without a forecast `(A + P·r + π·r²) / A` with `r = v × (horizon_s + staleness_max)`, `v` the worst likely fleet-average ground speed and `A`, `P` the mean cell area and perimeter at the operating latitudes (about 13,800 km² and 437 km at resolution 3 between 20° and 45°; the expression matches H3 to within 1 % in simulation, a single craft can exceed it by about a third when it sits on a cell corner, and a fleet's total concentrates near `N × C`); `B` the bands one craft spans at float; `K` the buckets a window intersects (two at the §3.2.1 defaults); `S` the surplus of the one craft that may be climbing or descending, its cells times its extra bands times `K`. A margin of about a quarter on top, plus one for the canary, is customary. For example, four station-keeping craft declaring from forecast volumes come to 128 (`C` 4, `B` 2, `K` 2, `S` 64), so a cap of about 160; lighter-than-air craft drifting at an average of 15 m/s with no forecast come to about 21 elements per craft (`C` 5.1, `B` 2, `K` 2). These figures illustrate the arithmetic and describe no operator’s fleet. The reference implements the guidance in `psi_discovery.sizing`.

`[hatm.v1.size.NO_TRUNCATION]` A declaration exceeding the cap MUST NOT be truncated to fit. The party MUST abort the cycle, record it `UNKNOWN` with the cause, and alert; as responder it answers `DECLARATION_UNAVAILABLE` (503), as initiator it does not send. A truncated declaration is an undetectable coverage hole on both sides.

`[hatm.v1.size.INGEST_ATTESTED]` A party MUST NOT prepare a declaration unless its craft inventory has reported for that cycle; where it has not, it answers `DECLARATION_UNAVAILABLE` (503, retryable) and records the cycle rather than declaring what it can. A declaration consisting of the canary and nothing else MUST be recorded as such on the audit record, and a run of them SHOULD alert unless the party expects an empty sky. A collapsed fleet pipeline declares exactly the canary, which is wire-identical to an empty sky, passes every check and closes `OK`; only the sender can tell the two apart.

---

## 6. Protocol flow

### 6.1 Intervals and cycles

`cycle = floor(unix_time / interval_s)`, where `interval_s` is the pair's Appendix B exchange interval, 300 s unless agreed otherwise and never less than 300 s (so that the send offset of §6.3 fits inside it). The cycle is a scheduling and deduplication index: it decides roles (§6.2), bounds sessions (`flow.ONE_SESSION`, `api.CYCLE_WINDOW`), keys the audit record (§10) and names the canary (§6.8). It appears in no hash of a declared element and in no key.

`[hatm.v1.flow.CLOCK_DISCIPLINE]` Each party MUST run a disciplined time source (NTP or equivalent) and MUST keep its clock within **±30 s** of UTC; the time source is recorded in Appendix B. The figure is half the ±60 s that §7.1 and §8 refuse outside, so a party at the edge of discipline still has a full margin; the two numbers move together. Skew presents as `CYCLE_INVALID` or `TIMESTAMP_INVALID`, neither of which names the clock, and `/health` `server_time` is where to look first.

### 6.2 Pairs, roles and sessions

With N participants the protocol is N(N−1)/2 independent bilateral exchanges per interval; nothing in one exchange depends on another.

`[hatm.v1.flow.OPERATOR_ID]` An operator identifier matches `^[a-z0-9](?:[a-z0-9-]{1,30}[a-z0-9])$` — lowercase ASCII letters, digits and hyphens, 3 to 32 characters, not beginning or ending with a hyphen. A party MUST refuse an identifier outside this grammar rather than normalising it, MUST verify before going live that no two of its peers share an identifier, and MUST NOT reassign one. The identifier is a hash input in the canary and in the send offset, so two parties disagreeing about case or an underscore derive different values from the same registry row. `pair_id` is the two identifiers sorted by Unicode code point and joined with `~`, e.g. `alpha~bravo`.

`[hatm.v1.flow.INITIATOR]` For the pair (X, Y) with X first in that order, X initiates on even cycles and Y on odd cycles. The assignment is derivable from the clock and the annex alone and MUST NOT depend on any runtime quantity. A `/psi/initiate` received for a cycle in which the *receiver* is the designated initiator MUST be refused `ROLE_CONFLICT`.

`[hatm.v1.flow.ONE_SESSION]` At most one session per pair per cycle. A `(pair, cycle)` is claimed only when `/psi/initiate` has returned `200`; an attempt that failed for any reason created no session, and the initiator MAY try again in the same cycle with a fresh `session_id` (§6.7). A second initiation for a claimed `(pair, cycle)` MUST be refused `SESSION_DUPLICATE_CYCLE`, and a reused `session_id` `SESSION_DUPLICATE_ID`. Claiming on receipt instead of on success would let a responder take the claim and then answer a retryable code that can no longer be retried.

### 6.3 Preparation and the send offset

`[hatm.v1.flow.CALL_OFFSET]` The initiator MUST NOT send round 1 before

```
send_at = cycle_start + 60 s
        + ( int.from_bytes( SHA-256("hatm-offset-v1:" || pair_id || ":" || cycle_decimal)[0..4], "big" )  mod 120 ) s
```

where `cycle_start = cycle × interval_s`, and the string is hashed as UTF-8. The 60 s floor keeps a slightly fast clock from sending a cycle the receiver has not yet entered (`api.CYCLE_WINDOW` admits the current or preceding cycle, never the next); the spread keeps every pair in a deployment from firing at one instant. The offset is sender-side only: the receiver accepts anything inside the window. The cycle boundary itself MUST NOT be staggered.

`[hatm.v1.flow.PREPARE]` Before the boundary, each party SHOULD build, cap-check, apply any active extension's filter to, shuffle and encrypt its declaration for each pair, so that the heavy work is off the response path. A party MUST be able to serve a request for the current or immediately preceding cycle; a declaration it has not yet prepared MUST be built on demand or answered `DECLARATION_UNAVAILABLE` (503, retryable) — never `CYCLE_INVALID`, which asserts the requester is at fault and is not retryable.

### 6.4 Ordering rules

`[hatm.v1.flow.DECLARATION_IS_A_SET]` A declaration MUST contain each element string at most once, and `intersections_found` counts distinct matched element values, never matched array positions. A received single-encrypted array containing the same value twice MUST be refused `ELEMENT_INVALID` (§7.6 stage 9). Two craft sharing a cell is ordinary under 120 km cells; without this rule the two parties may disagree whether a repeated element is one match or two and record `FAILED_INCONSISTENT` on exactly the cycles where a real overlap exists.

`[hatm.v1.flow.SHUFFLE]` A party MUST shuffle its own declaration with a cryptographically secure permutation before first transmission and retain the permutation for the session. H3 indices are hierarchical, so natural order correlates array position with location.

`[hatm.v1.flow.ORDER_PRESERVED]` A party MUST return the counterparty's array in exactly the order received. Matches are attributed by index, and an implementation that re-orders (through an unordered map, for instance) misattributes every match while the counts still agree.

### 6.5 Element validation

`[hatm.v1.flow.VALIDATE]` Each received single-encrypted element MUST be a canonical ristretto255 encoding, refused `ELEMENT_INVALID` otherwise. A string that is not unpadded base64url of the expected length, or whose trailing bits are not zero (two spellings of one value), is `MALFORMED_REQUEST` at stage 2, a distinct code. The group identity (the all-zero encoding) MUST be refused `ELEMENT_INVALID` by an explicit check: at least one widely deployed library's validation routine accepts it, and an identity element encrypts to itself under every scalar and so matches universally.

### 6.6 Completion and cross-check

`[hatm.v1.flow.CROSS_CHECK]` The `/psi/complete` request carries the initiator's locally computed intersection count and the response carries the responder's. If the counts disagree, both parties MUST discard both results, record `FAILED_INCONSISTENT` and alert. The responder MUST answer a mismatch with `200` and its own `intersections_found`, not with an error, because a refusal is indistinguishable at the initiator from a rejection for an unrelated reason. The verdict is terminal for the session: a later `/psi/complete` for the same session MUST be refused `SESSION_STATE_INVALID` even if its count now agrees, or the retry §6.7 mandates rewrites the record to `OK` and deletes the only evidence the check produced. The likeliest defect between two independent implementations is an ordering bug, and this comparison is what catches it.

`[hatm.v1.flow.ARRAY_LENGTH]` A returned array whose length differs from the array the receiver sent MUST be refused `MALFORMED_REQUEST` before any comparison. Index attribution is already meaningless at that point, and comparing anyway produces a count that looks like a result.

### 6.7 Retry and idempotency

`[hatm.v1.flow.RETRY]` `/psi/initiate` MUST NOT be retried with the same `session_id`. On a network error, a timeout or a rejection §7.6 marks retryable, the initiator MAY retry it with a fresh `session_id` **and a fresh scalar** — a retry is a new session — at most three times, 1 s, 2 s and 4 s after the previous attempt, while the cycle remains current under `api.CYCLE_WINDOW`. `/psi/complete` MUST be retried on a network error or a retryable rejection, at most three times with the same intervals, and MAY be retried until the session expires (§9); an exchange whose round 3 has received neither a `200` nor a non-retryable refusal when the session expires is `INCOMPLETE` (§10). A rejection marked non-retryable MUST NOT be retried in either form, and retryability is never inferred from the HTTP status.

`[hatm.v1.flow.IDEMPOTENT_COMPLETE]` A repeated `/psi/complete` for an already-completed session MUST return the original result, not an error and not a recomputation. The request fingerprint is `session_id` together with `responder_elements_double_encrypted`, compared byte for byte in the order received; it **excludes** the signature envelope, `created` and `timestamp`, because a legal retry minutes later must carry fresh ones. A repeat whose array differs MUST be refused `SESSION_STATE_INVALID`.

### 6.8 The canary

Every rule above catches a failure. None catches a **silent success with a wrong empty result** — two parties whose parameters or encodings diverge produce a structurally valid exchange, zero matches, agreeing counts and two clean audit records. The canary is the check for that class: correctness of matching can only be proven by matching something whose answer is known in advance.

`[hatm.v1.canary.CELL]` Both parties of a pair MUST derive and declare the canary string `k:<pair_id>:<cycle>` (§3.1), where `cycle` is the request's cycle (`api.REQUEST_CYCLE_GOVERNS`), hashed under the same domain-separation tag as every other element. It exercises the tag, the hash-to-group, blinding, commutativity, order preservation, serialisation and transport, every exchange.

`[hatm.v1.canary.FAIL_CLOSED]` An implementation MUST make the absence of its own canary from its own declaration structurally impossible: the canary is appended after the cap check and after any extension's filter, before shuffling, and no configuration may remove it. The failure this prevents is a canary that quietly stops being declared, after which the check passes vacuously forever.

`[hatm.v1.canary.VERIFY]` Both parties MUST verify that the canary appears in the intersection they compute. If it is absent, the exchange outcome is `CANARY_FAILED` (§10): every "no overlap" in that exchange is untrustworthy and the party MUST alert. Alerts fire on failure only; an alert on success would be muted within a week.

`[hatm.v1.canary.NOT_A_MATCH]` The canary MUST be excluded from reported and recorded matches and from match alerting, and MUST be verified (`canary.VERIFY`) before it is removed: an implementation that strips first has removed the one thing verification looks for, and one that never verifies has made the alarm dead code.

`[hatm.v1.canary.HEALTH]` Each party MUST publish `last_canary_ok` and `last_canary_at` per pair on `/health` (§7.4), a self-reported, continuously current conformance verdict the counterparty can read.

What the canary cannot see: a collapsed fleet ingest (`size.INGEST_ATTESTED` is the sender-side answer), and a divergence in how a *position* becomes a cell and band, which Appendix A's spatial vectors cover instead (§13.1).

---

## 7. API specification

All endpoints are under `/hatm/v1/`. `[hatm.v1.api.TLS]` Transport is TLS 1.2 or higher; plain HTTP MUST be refused, outbound as well as inbound. Message shapes are additionally published as an OpenAPI 3.1 document (Appendix D), normative for structure; this prose is normative for behaviour, and a disagreement between the two is a defect to report, not a licence to choose.

### 7.1 Common request fields

| Field | Meaning |
|---|---|
| `wire_version` | `major.minor`, matching `^[0-9]+\.[0-9]+$`; a string outside that grammar is `MALFORMED_REQUEST`, a well-formed version the receiver does not speak is `UNSUPPORTED_VERSION` |
| `session_id` | UUIDv4 in its canonical lowercase hyphenated form, chosen by the initiator; anything else is `MALFORMED_REQUEST` |
| `cycle` | The cycle the request belongs to (§6.1) |
| `sender` | Operator identifier (Appendix B registry) |
| `timestamp` | RFC 3339 date-time, second precision, emitted with the `Z` suffix; a receiver accepts any RFC 3339 offset and refuses a value that does not parse `MALFORMED_REQUEST` (stage 2), and one that parses but is outside ±60 s of its clock `TIMESTAMP_INVALID` (stage 6) |

Bodies are JSON objects sent and answered as `application/json`. A method or path outside this document is answered `MALFORMED_REQUEST` (400).

`[hatm.v1.api.SENDER_BOUND]` On both routes, the receiver MUST verify that `sender` names the operator bound (§8.1) to the `keyid` that signed the message, and MUST refuse `MALFORMED_REQUEST` (stage 2) otherwise. Without this, any operator holding a pinned key can claim another pair's `(pair, cycle)` under `flow.ONE_SESSION` and lock the real initiator out with a non-retryable code, and learns the responder's declared-set size for a pair it is not in.

### 7.1.1 Version negotiation — per pair, never fleet-wide

`[hatm.v1.api.VERSION]` A party MUST advertise every wire version it supports on `/health` as `supported_wire_versions` and MUST accept requests in any version it advertises. The version a pair speaks is recorded in Appendix B and changed by agreement between that pair alone; a pair MUST NOT require any other pair to change version, and an implementation SHOULD support two adjacent wire versions during a transition. Endpoint paths carry the version so that `/hatm/v1/` and a successor coexist on one deployment.

### 7.1.2 Extension profiles

`[hatm.v1.api.EXTENSIONS]` A pair records its active extension profiles in its Appendix B pair row (`profiles`); a profile is active for a pair only when **both** parties record it. A receiver MUST ignore unknown top-level body fields, so that a profile's fields can be present without effect for a peer that has not activated it. The first profile is `authz-v1`, authorization by a national authority, specified in `HATM_PSI_AUTHZ_EXTENSION_v1.0.md`; it inserts conditions at evaluation stage 3 (§7.6), which the core profile leaves empty for it.

### 7.2 `POST /psi/initiate`

Request: the common fields and `elements[]` (single-encrypted, shuffled). Response: the initiator's array double-encrypted **in order** (`initiator_elements_double_encrypted[]`), the responder's own single-encrypted, shuffled `elements[]`, `session_id`, `responder` and `wire_version`.

`[hatm.v1.api.CYCLE_WINDOW]` `cycle` MUST equal the receiver's current cycle for the pair or the immediately preceding one; otherwise `CYCLE_INVALID`. A receiver that has no declaration prepared answers `DECLARATION_UNAVAILABLE` (§6.3). The window is defined for `/psi/initiate` only and MUST NOT be applied to `/psi/complete`, whose `cycle` is the session's and whose bound is session expiry (§9); §6.7 requires retrying round 3 until the session expires, which is up to three minutes past the close of the window.

### 7.3 `POST /psi/complete`

Request: the common fields, `responder_elements_double_encrypted[]` **in order**, and `intersections_found` (the initiator's count, canary included). Response: `intersections_found` from the responder's side, `session_id`, `wire_version`.

`[hatm.v1.api.COMPLETE_SENDER]` The receiver MUST verify that the operator bound to the verified signing key (§8.1) is a party to the session named by `session_id`, and MUST refuse `SESSION_STATE_INVALID` otherwise. This is round 3's only identity check; without it any operator holding a pinned key can complete another pair's session and decide its recorded outcome.

`[hatm.v1.api.REQUEST_CYCLE_GOVERNS]` On `/psi/initiate`, wherever a computation depends on "the cycle" — role parity, the canary and the coverage window — the value used is the `cycle` carried by the request, never the receiver's own clock. On `/psi/complete`, `cycle` MUST equal the session's cycle and is refused `SESSION_STATE_INVALID` otherwise; nothing is re-derived from it. §7.2 admits the preceding cycle, so at a boundary the two legitimately differ, and mixing them produces a spurious `ROLE_CONFLICT` or an intermittent `CANARY_FAILED` on a healthy pair.

### 7.4 `GET /health`

Unauthenticated, cheap, no side effects, and deliberately unsigned: it is the surface a party reaches for when signing or parameters are what is broken.

```json
{
  "status": "ready | not_ready",
  "wire_version": "1.0",
  "supported_wire_versions": ["1.0"],
  "server_time": "…",
  "declaration_ready": true,
  "params_digest": "…",
  "pending_params_change": null,
  "build_id": "…",
  "vector_suite_passed": "hatm-v1-vectors-1.0-rc.2",
  "peers": { "<pair_id>": { "last_canary_ok": true, "last_canary_at": "…" } }
}
```

`[hatm.v1.api.HEALTH]` A party MUST publish its current `params_digest`, its `pending_params_change` (an object with `params_digest` and `effective_cycle`, or `null` when nothing is scheduled — one object, so that half a scheduled change cannot be expressed), `server_time`, `declaration_ready`, and the per-pair canary verdicts of `canary.HEALTH`. `build_id` and `vector_suite_passed` pin a conformance claim to the running build. A receiver MUST NOT refuse an exchange on the basis of any value read from a peer's `/health`: these fields are for diagnosis, and the mismatch they would guard against is already caught loudly by the canary.

### 7.5 Error envelope

```json
{ "error": { "code": "…", "message": "…", "detail": { }, "retryable": false } }
```

`[hatm.v1.api.ERROR_ENVELOPE]` `code` is the only field an implementation may act on. `message` MUST NOT be parsed and MUST NOT be a restatement of `code`; it exists to tell a human which cycle, field or condition. `retryable` restates the normative column of §7.6 for convenience; the table governs.

### 7.6 Error codes

`[hatm.v1.api.ERROR_TABLE]` Distinct causes get distinct codes, and retryability is explicit per code, never derived from the HTTP status.

| HTTP | Code | Cause | Retryable |
|---|---|---|---|
| 400 | `MALFORMED_REQUEST` | Invalid JSON, missing field, bad base64url, array length disagrees | no |
| 400 | `ELEMENT_INVALID` | Well-formed base64url, invalid group encoding or the identity | no |
| 400 | `CYCLE_INVALID` | Cycle is not current or immediately preceding | no |
| 400 | `TIMESTAMP_INVALID` | Timestamp outside the freshness window | no |
| 400 | `DECLARATION_EMPTY` | Zero elements — always an error, since the canary is always declared | no |
| 400 | `DECLARATION_TOO_LARGE` | Above the sender's published cap | no |
| 401 | `SIGNATURE_INVALID` | Message signature fails verification (§8) | no |
| 401 | `KEY_UNKNOWN` | `keyid` not among the peer's pinned keys | no |
| 404 | `SESSION_UNKNOWN` | No such session | no |
| 409 | `ROLE_CONFLICT` | Receiver is the designated initiator this cycle | no |
| 409 | `SESSION_DUPLICATE_ID` | `session_id` already used | no |
| 409 | `SESSION_DUPLICATE_CYCLE` | This pair and cycle already has a session | no |
| 409 | `SESSION_STATE_INVALID` | Request out of sequence for the session, or its `cycle` or `sender` does not fit it | no |
| 410 | `SESSION_EXPIRED` | Session existed and has expired | no |
| 426 | `UNSUPPORTED_VERSION` | `wire_version` not supported | no |
| 429 | `RATE_LIMITED` | Annex rate limit exceeded (`Retry-After`, in seconds until the next request is admitted, mandatory) | **yes** |
| 500 | `INTERNAL_ERROR` | Receiver fault, unspecified | **yes** |
| 503 | `DECLARATION_UNAVAILABLE` | Receiver cannot serve a declaration *yet* | **yes** |

`[hatm.v1.api.EVAL_ORDER]` Conditions are evaluated in this order and no other, by the **composed** receiver — an implementation that splits the stages across a transport layer and a protocol layer MUST still produce this order end to end:

| # | Stage | Codes |
|---|---|---|
| 1 | transport auth | `SIGNATURE_INVALID`, `KEY_UNKNOWN` (401) |
| 2 | parse | `MALFORMED_REQUEST` (400): the body is not a JSON object; a required field is missing or of the wrong type or grammar; an array element is not canonical base64url; `sender` is not the signing key's operator |
| 3 | *reserved for the authorization extension* | no conditions in the core profile |
| 4 | version | `UNSUPPORTED_VERSION` (426) |
| 5 | rate | `RATE_LIMITED` (429) |
| 6 | freshness | `TIMESTAMP_INVALID` (400) |
| 7 | cycle | `CYCLE_INVALID` (400) |
| 8 | role and session | `ROLE_CONFLICT` → `SESSION_DUPLICATE_ID` → `SESSION_DUPLICATE_CYCLE` → `SESSION_UNKNOWN` → `SESSION_EXPIRED` → `SESSION_STATE_INVALID` |
| 9 | content | `DECLARATION_EMPTY` → `DECLARATION_TOO_LARGE` → `ELEMENT_INVALID` |
| 10 | capacity | `DECLARATION_UNAVAILABLE` (503) |

The arrows give the order within a stage. `INTERNAL_ERROR` has no stage and never competes with a staged condition. Transport auth precedes parsing because the signature covers the body's `content-digest` and not its contents; a signature whose `created` is outside ±60 s is `SIGNATURE_INVALID` (a property of the signature, stage 1), not `TIMESTAMP_INVALID` (a body field, stage 6). The 400 codes are not one stage: parsing is stage 2 and content is stage 9. Two implementations evaluating in different orders answer different codes for the same bad request and fail each other's vectors.

### 7.7 Rate limits

`[hatm.v1.api.RATE_LIMIT]` Per pair: at most one session per cycle (§6.2) and at most `rate_limit_rpm` requests per minute (Appendix B; default 4). A `429` MUST carry `Retry-After`. The default does not scale with participant count; a deployment SHOULD re-derive it from peer count and the retry schedule of §6.7.

---

## 8. Authentication — message signing

Every request and response on `/psi/initiate` and `/psi/complete` is signed; `GET /health` is not (§7.4).

`[hatm.v1.auth.SIGNING]` Messages MUST be signed per **RFC 9421 (HTTP Message Signatures)** using the single profile below, which is not negotiable.

| Element | Value — fixed |
|---|---|
| Algorithm | `ecdsa-p256-sha256` (RFC 9421 §3.3.4): ECDSA over NIST P-256 with SHA-256. No other `alg` is accepted |
| Signature bytes | The **64-byte `r ‖ s`** encoding — each integer as 32 bytes, big-endian, zero-padded — never DER. Carried in the `Signature` header as an RFC 8941 byte sequence: **standard base64 with padding**, between colons (`hatm=:…:`). Note the two alphabets in one message: base64 here and in `content-digest`, unpadded base64url in every element field |
| Covered components — **requests**, in this order | `@method`, `@authority`, `@path`, `content-digest` |
| Covered components — **responses**, in this order | `@status`, `@method;req`, `@authority;req`, `@path;req`, `content-digest` |
| `content-digest` | RFC 9530, `sha-256` only, over the exact request or response body |
| Signature label | `hatm` |
| Signature parameters | `created`, `keyid`, `alg="ecdsa-p256-sha256"` — no `expires`, no `nonce`, no `tag` |
| `Signature-Input` serialisation | Exactly as Appendix A shows it: `hatm=("@method" "@authority" "@path" "content-digest");created=…;keyid="…";alg="…"` — one space between component identifiers, no whitespace after `;`. A verifier accepts the signature parameters in any order (`auth.VERIFY`) and MAY refuse any other whitespace |

`created` and `keyid` are signature parameters, not covered components: they appear in the `@signature-params` line, which is always the final line of the signature base and therefore already covered. Responses cover the request's method, authority and path through `;req`, and their own `@status`.

`[hatm.v1.auth.LOW_S]` The `s` component MUST be in the lower half of the group order: `s ≤ (n − 1) / 2`, where `n = 0xFFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC632551`. A signer whose library produced `s` above that value MUST replace it with `n − s` before transmitting; a verifier MUST refuse a signature with high `s` as `SIGNATURE_INVALID`. This removes signature malleability. Most libraries produce a high `s` about half the time unless told otherwise, so an omission fails against the reference mock on the first message.

`[hatm.v1.auth.NONCE]` Each signature's nonce MUST be unique and unbiased. Deterministic nonces per RFC 6979 (with SHA-256 as its hash) are RECOMMENDED (they also make Appendix A's positive signing vector byte-comparable); otherwise the nonce MUST come from a cryptographically secure random source as FIPS 186-5 requires. A counterparty cannot verify this requirement from the wire; it is listed among the known conformance gaps of §13.1 rather than left to be discovered.

`[hatm.v1.auth.KEYID]` `keyid` is the **RFC 7638 JWK thumbprint** of the signing key: SHA-256 over the UTF-8 bytes of `{"crv":"P-256","kty":"EC","x":"<x>","y":"<y>"}` — exactly those four members, in that (lexicographic) order, with no whitespace, `x` and `y` being the unpadded base64url of each coordinate as exactly 32 bytes, big-endian, left-padded with zero bytes — rendered as unpadded base64url (43 characters). The Appendix B pin is the same value, so a `keyid` is self-certifying against the annex.

`[hatm.v1.auth.AUTHORITY_FROM_ANNEX]` `@authority` MUST be taken from the Appendix B `authority` row of the operator the request is **addressed to** — the same value for signer and verifier, and for a response the same value as the request it answers — never reconstructed from the `Host` header or request line. `@path` likewise: it is the path of that operator's Appendix B `base_url` followed by `psi/initiate` or `psi/complete` (with `base_url` `https://host/hatm/v1/` it is `/hatm/v1/psi/initiate`), the same value for signer and verifier, never taken from the received request line. Both parties may run behind load balancers that rewrite host and scheme, and a reconstructed authority presents as a blanket `SIGNATURE_INVALID` with nothing in the message to explain it.

`[hatm.v1.auth.VERIFY]` Receivers MUST verify the signature against the sender's pinned keys before processing anything else, refuse failures `SIGNATURE_INVALID`, and refuse an unknown `keyid` `KEY_UNKNOWN` before checking freshness. `created` MUST be within ±60 s of the receiver's clock. A verifier MUST reconstruct the `@signature-params` line from the received `Signature-Input` value verbatim, and MUST NOT re-render it in its own preferred parameter order; RFC 9421 leaves parameter order to the signer, and a verifier that re-renders refuses a conforming peer.

### 8.1 Key discovery and pinning

`[hatm.v1.auth.PINNING]` Each operator publishes its public keys as a JWKS (RFC 7517) at the `jwks_url` recorded in Appendix B, and records the RFC 7638 thumbprint of each current key in Appendix B as well. Each JWKS entry is `{"kty":"EC","crv":"P-256","x":…,"y":…,"kid":<thumbprint>,"use":"sig","alg":"ES256"}`; it MAY carry `x5c` (an X.509 certificate chain for the key, RFC 7517 §4.7) and `x5t#S256`. If `x5c` is present, the leaf certificate's subject public key MUST equal the JWK, and a `dNSName` subject alternative name or the subject common name SHOULD equal the operator's Appendix B `authority` host; a self-signed certificate is acceptable and RECOMMENDED, so that a later switch to a CA-issued certificate is a JWKS update. A fetched key MUST match a pinned thumbprint before first use, and a thumbprint MUST come from the bilaterally agreed annex or from a sponsored introduction (`auth.INTRODUCTION`) — never from the participant index without one, and never from the JWKS itself, which could supply a key and the pin that endorses it together. The URL's Web PKI authenticates the domain; the pin is what survives DNS hijack and domain expiry.

`[hatm.v1.auth.INTRODUCTION]` A party MAY also accept a thumbprint from the participant index (§13.3) when the operator's index entry carries a **sponsored introduction** for it. An introduction is a signature over the statement below by a *sponsor*: a live operator whose key the accepting party already pins. The statement is UTF-8, lines joined by a single `\n`, no trailing newline:

```
hatm-psi-v1.0 introduction
operator_id=<introduced operator id>
thumbprint=<RFC 7638 thumbprint of the introduced key>
```

The signature is ECDSA P-256 with SHA-256 over the statement bytes, encoded as in §8 (raw 64-byte `r||s`, low-s mandatory, base64url without padding; RFC 6979 RECOMMENDED), and is published in the index entry as `{"sponsor": <operator id>, "keyid": <thumbprint of the sponsor key used>, "sig": <signature>}`. A party MUST accept an introduced thumbprint only when **at least two** introductions are valid, where valid means: the sponsor is not the introduced operator; each sponsor is counted once; the sponsor's status in the index is `live`; the party currently pins the sponsor key named by `keyid`; and the signature verifies over the statement for exactly this operator id and thumbprint. The introduced key MUST additionally appear in the operator's JWKS before first use, as for any pin. One exception: an operator whose key a party already pins MAY introduce its own next key with a single introduction signed by a currently pinned key of its own (rotation by continuity, §8.2). A pin obtained by introduction is recorded with its sponsors and remains valid only while the introduction is present in the index: a party MUST refresh the index at least every 24 hours, MUST drop a pin whose introduction has disappeared, and MUST NOT consult the index while handling an exchange. Nothing about the index's own integrity is trusted — a tampered entry fails the signature check; what is trusted is that two live operators, accountable under the participation agreement, verified the key out of band. The reference implements the rule in `psi_discovery.introduction`, and Appendix A pins the statement bytes and both outcomes.

### 8.2 Rotation

`[hatm.v1.auth.ROTATION]` To rotate a key, publish the new key alongside the old in the JWKS; both verify during an overlap of at least 7 days. The new thumbprint reaches counterparties either out of band (the annex row is updated and each counterparty confirms) or by continuity: the operator publishes, in its index entry, an introduction of the new key signed by the current key (`auth.INTRODUCTION`), and every peer pins it on its next index refresh. Signing switches to the new key only once every live peer has had time to pick it up — no earlier than 7 days after publication by the continuity route, or after each counterparty's confirmation by the out-of-band route — and the old key is retired only after that. A CA-issued certificate replacing a self-signed one follows the same procedure, as does the TLS server certificate of §7.

### 8.3 What signing provides

Authenticity and integrity per message, and a signed transcript that is evidence of what the counterparty sent. The response profile does not cover the request's `content-digest`, so a transcript proves which endpoint a response answered, not which body; this profile provides transcript integrity between the two parties, not non-repudiation against a third. A response whose signature does not verify is treated as no response: the exchange is recorded `FAILED` with that cause (§10). TLS remains mandatory (§7): signing authenticates; it does not encrypt.

---

## 9. Session state and timing

| Item | Value |
|---|---|
| Session validity | 600 s from creation — the responder's clock when it answers `200`, the initiator's when it receives it (`SESSION_EXPIRED` after) |
| Record retention | Annex value; MUST be ≥ 183 days, one value per pair (`audit.RETENTION_FLOOR`) |
| Response-time target | p95 ≤ 5 s for `/psi/initiate` round 2 |
| Client timeout | Mandatory annex row — the number that actually fails an exchange |

`[hatm.v1.session.STATE]` The responder persists between rounds 2 and 3: the cycle, its own shuffled elements and permutation, **its session scalar**, and the initiator's double-encrypted array; the initiator holds its own scalar and permutation between rounds 1 and 3, and an initiator whose instances do not share memory MUST persist them likewise. Session expiry is decided by comparing the stored expiry to the clock, never inferred from storage cleanup, whose timing is not part of this contract; that is also what keeps `SESSION_EXPIRED` (410) distinct from `SESSION_UNKNOWN` (404). Session validity and record retention are distinct fields with distinct purposes and MUST NOT share a value. The scalar MUST be destroyed when the session closes (`crypto.SCALAR_PER_SESSION`), whatever the outcome.

`[hatm.v1.session.CLIENT_TIMEOUT]` Each party MUST record a client timeout in the annex. The 5 s figure above is a target for the responder's round 2; the client timeout is what fails an exchange, and a pair whose two timeouts differ materially will see one party record `UNKNOWN` while the other records `OK` for the same cycle.

---

## 10. Failure semantics

`[hatm.v1.fail.UNKNOWN_FLOOR]` **A failed, timed-out or incomplete exchange is recorded as `UNKNOWN` — never as "no overlap".** The audit record is keyed by `(pair_id, cycle)`, not by `session_id`, and MUST be opened as `UNKNOWN` at the cycle boundary for every scheduled cycle of a live pair — before anything is attempted, and whether or not a session is ever created — then overwritten with the outcome. A party that cannot declare (over the cap, inventory not reported, an extension's precondition unmet) closes the record `UNKNOWN` with a local cause and alerts. A crashed process, and a cycle nobody attempted, then both leave the honest answer behind. An empty intersection is a claim about the sky; absence of information is a different claim, and conflating them is the most dangerous defect an implementation of this protocol can have.

| Outcome | Meaning | On it, a party MUST |
|---|---|---|
| `OK` | Completed; counts agree; canary matched | — |
| `DEGRADED` | Completed, but a craft went undeclared (§4.3) | alert |
| `CANARY_FAILED` | Completed, counts agree, **the canary is missing** | keep the computed matches on the record, treat them and every "no overlap" as untrustworthy; alert |
| `FAILED` | Peer refused non-retryably, or its message could not be accepted: signature not verifying, an array failing `flow.VALIDATE` or `flow.ARRAY_LENGTH` | alert |
| `FAILED_INCONSISTENT` | §6.6 counts disagree | discard both results; alert |
| `INCOMPLETE` | Round 3 sent, but neither a `200` nor a non-retryable refusal received by session expiry (§6.7) | alert |
| `UNKNOWN` | No usable response; nothing can be concluded | alert |

`[hatm.v1.fail.NOTIFY]` Every outcome whose row says "alert" MUST reach a human-reachable destination recorded in the annex, not only a log line. `CANARY_FAILED` and `DEGRADED` are completed exchanges that exit successfully and refresh every liveness signal a monitor watches, so without a named destination they are visible to nobody.

`[hatm.v1.fail.SUSPENDED]` `SUSPENDED` — no successful exchange with a peer for `suspended_after_s` (annex) — is a status of the pair, not an outcome of any exchange, and never appears in an audit record. On `SUSPENDED` a party reverts to the fallback coordination recorded in Appendix B and notifies. Its clock starts when the pair goes live (§13.3).

---

## 11. Audit record

Per `(pair_id, cycle)`, each party retains: identifiers (session where one exists, cycle, pair, role), timing, outcome, error code and the peer's error text if any, declaration sizes, its **own full declaration** (its own data, coarsened; retained because the post-incident question is "did we declare that cell?", which a matches-only record cannot answer), matched elements (canary excluded), both intersection counts, the canary verdict, the exclusion log of `spatial.LOG_EXCLUSIONS`, and the local cause where the outcome is `UNKNOWN`. The counterparty's encrypted array is not retained beyond the session: the holder has no key for it, and the signed messages are the evidence.

`[hatm.v1.audit.RETENTION_FLOOR]` Retention MUST be at least 183 days, and the pair MUST record one value in the annex rather than two. Each party's records name the cells the other's craft occupied, so retention is mutual business, and an asymmetric pair is one where the post-incident question is answerable from one side only.

---

## 12. Privacy properties (informative)

Protected: positions outside the intersection (decisional Diffie–Hellman in ristretto255, §2); linkage of one party's elements across its pairs and across sessions (a fresh scalar per session, §2); past declarations against a later key compromise (no scalar persists). Disclosed by design: declared-set sizes; matched cells to the matched pair; the pair graph, since `/health` keys `peers` by pair id and is unauthenticated. Not provided: hiding whether two operators exchange; resistance to a party inflating its declaration to probe, which is bounded by the cap and the rate limit rather than eliminated.

---

## 13. Conformance and onboarding

### 13.1 Vector suite

`[hatm.v1.test.VECTORS]` Appendix A is generated by the reference implementation and MUST cover: the §3.2.1 digest input as the exact rendered lines and the `params_digest` they produce; the element strings and the RFC 9380 hash-to-group of each under this tag; the band index at both sides of a band edge and at exactly half a band (where `round` and `floor` disagree), and the refusal of a negative height; the cell of a position for an ordinary cell, a pentagon's neighbour, a point near an icosahedron face boundary, a point at the antimeridian and a point at high latitude; the buckets a window covers; commutativity under two stated scalars and identity-element rejection; the canary string and its group element; a full worked exchange with stated scalars and both parties' audit records; ordering preservation; a count mismatch; idempotent retry with a refreshed envelope and with an altered array; a returned array of the wrong length; **every row of the §7.6 error table**, plus cases where two conditions hold at once and the evaluation order decides; the §8 profile — one positive case giving the exact signature base and a signature under RFC 6979 for a published key, the thumbprint of that key, one negative case per covered component omitted, a high-`s` signature that MUST be refused, and a DER-encoded signature that MUST be refused; and the `/health` fields. Each vector cites the requirement identifiers it verifies. An implementation SHOULD run the suite at startup and publish its identifier as `vector_suite_passed`; the introduction statement bytes, one accepted introduction and four refused ones with their reasons.

Known conformance gaps, by construction: `auth.NONCE` is not observable on the wire; `flow.CLOCK_DISCIPLINE`, `flow.PREPARE`, `spatial.ALT_FLOOR_UNCERTAINTY`, `spatial.STALENESS`, `spatial.NO_SIMULATED`, `spatial.LOG_EXCLUSIONS`, `fail.NOTIFY`, `fail.SUSPENDED`, `audit.RETENTION_FLOOR`, `session.CLIENT_TIMEOUT`, `auth.ROTATION`, `flow.SHADOW`, `api.TLS` and `test.INJECTION` are deployment obligations that no generated vector can pin, and `meta.REQ_IDS` is this rule itself. The scalar vectors prove reduction and byte-level exchange behavior, not `crypto.SCALAR_PER_SESSION`'s CSPRNG use, non-reuse or destruction; those need implementation-and-deployment evidence. The coverage vectors prove bucket selection and a lower bound, not an implementation's complete occupancy-volume construction for position error, altitude error, staleness drift and motion; that needs implementation-and-deployment evidence. The suite's published `covered_requirements` lists the requirement identifiers its vectors exercise, not every deployment property of those requirements.

### 13.2 Testing interface

`[hatm.v1.test.INJECTION]` A reference mock any party can run locally is published with the vectors, and an implementation SHOULD offer an injection entry point accepting a synthetic fleet for a stated cycle, so that a cross-implementation exchange can run on known inputs with a known expected intersection — against a test deployment, never production.

### 13.3 Onboarding a new operator

Joining costs the rest of the network nothing by hand: two sponsors do the verification, and every other operator's software picks the newcomer up from the participant index.

1. **Apply.** Publish your Appendix B.2 rows in your entry of the participant index (`participants.json` in the protocol repository), status `candidate`. Your key's thumbprint appears in the index only inside the introductions your sponsors will add. Compute `params_digest` independently and compare it with the index.
2. **Qualify.** Pass the Appendix A vector suite; publish `vector_suite_passed` on `/health`; run against the reference mock at the test address the custodian publishes.
3. **Sponsors.** Two live operators verify your key thumbprint with you out of band, run a supervised synthetic exchange with you (§13.2), and each publishes its introduction of your key in your entry (`auth.INTRODUCTION`). Their sign-off sets your status to `live`.
4. **Everyone else does nothing by hand.** On its next index refresh, each other live operator's software pins your key from the introductions, derives the pair and its rows from the index and the defaults (Appendix B), and starts exchanging — in shadow mode first.

`[hatm.v1.flow.SHADOW]` A party SHOULD run a newly pinned pair in **shadow mode** for its first 7 days: the exchange runs in full on every cycle, the audit record is kept and the canary is checked, but matches are not acted on. The pair leaves shadow mode when every cycle of those 7 days recorded `OK`; a `FAILED` or `CANARY_FAILED` cycle restarts the count. A party MAY publish the pair's mode on `/health` as an extension field (§7.1.2). Shadow mode is a local policy: nothing on the wire distinguishes it, and the counterparty need not know. An operator with no craft in scope declares the canary alone (`size.INGEST_ATTESTED`) and the week counts all the same: nothing about joining requires a craft in the air, and a first launch changes only the size of the declaration.

---

## Appendix A — Test vectors

Published as `vectors/appendix-a.json`, generated by the reference implementation (§13.1). The suite identifier is `hatm-v1-vectors-1.0-rc.2`, `params_digest` is `31bad0235353d93c`, and the file publishes `covered_requirements`.

## Appendix B — Parameter annex (template)

**Shared** rows are byte-identical for every participant and change only at an agreed effective cycle (`meta.PARAM_CHANGE`). **Per-operator** rows each party declares for itself, in its entry of the participant index (§13.3). **Per-pair** rows take the defaults below unless the pair records an exception in the index; every two `live` operators form a pair without anyone recording it. Key thumbprints are not annex rows: they are pinned bilaterally out of band, or accepted from the index only inside a sponsored introduction (§8.1). `FIXED` means settled by this specification; `TBD` means someone must choose it.

### B.1 Shared — identical for every participant

The first seven rows are §3.2.1's digest field list in order; their rendering is normative there.

| # | Row | Requirement | Value |
|---|---|---|---|
| 1 | `wire_version` | §3.2.1, §7.1 | `1.0` — FIXED |
| 2 | `h3_resolution` | §4 | `3` — FIXED |
| 3 | `band_width_m` | §4 | `1000` — FIXED |
| 4 | `band_datum` | §4 `spatial.HEIGHT_DATUM` | `wgs84_ellipsoidal` — FIXED |
| 5 | `alt_uncertainty_floor_m` | §4.1 `spatial.ALT_FLOOR_UNCERTAINTY` | `150` — FIXED (a party may claim lower only with a measured value, B.2) |
| 6 | `horizon_s` | §3.1, §4.1 | `3600` — FIXED |
| 7 | `bucket_width_s` | §3.1 `encoding.TIME_BUCKET` | `3600` — FIXED |

**Rendering these seven lines gives `params_digest` = `31bad0235353d93c`** and the tag `HATM-PSI-v1.0:31bad0235353d93c`.

| Row | Requirement | Value |
|---|---|---|
| `altitude_floor_m` | §4, §4.1 `spatial.COVERAGE` | `12000` — FIXED for wire `1.0`; craft at or above it are in scope for every party. Not a `params_digest` input, so `meta.PARAM_CHANGE` does not apply to it and a divergence would be invisible to the canary (§3.2) |
| Reference mock address | §13.2 `test.INJECTION`, §13.3 | Published by the custodian; the address Gate 1 of the joining procedure runs against |
| `suspended_after_s` | §10 `fail.SUSPENDED` | **TBD** — an operating decision |
| Pending parameter change | §3.2 `meta.PARAM_CHANGE`, §7.4 `api.HEALTH` | Empty unless a change is scheduled; then the target `params_digest` **and** its effective cycle, both published on `/health` |

### B.2 Per operator — each party declares its own, in the participant index

| Row | Requirement | Notes |
|---|---|---|
| `operator_id` | §6.2 `flow.OPERATOR_ID` | Unique across the deployment, never reassigned |
| `authority` | §8 `auth.AUTHORITY_FROM_ANNEX` | The exact `host[:port]` signed as `@authority`. One string, distinct from `base_url` |
| `base_url` | §7, §8 `auth.AUTHORITY_FROM_ANNEX` | Endpoint root, ending in `/hatm/v1/`; its path is the `@path` prefix |
| `jwks_url` | §8.1 `auth.PINNING` | Locator only — see the pin below |
| Key thumbprints | §8 `auth.KEYID`, §8.1 `auth.PINNING`, `auth.INTRODUCTION` | RFC 7638 thumbprint per current key, and per overlapping key during rotation. The authenticator: pinned bilaterally out of band, or accepted from the index only inside a sponsored introduction signed by two live operators |
| `cap` | §5 `size.CAP_PUBLISHED` | **Mandatory** — one integer, canary included, sized by the party to the fleet it plans to operate; how it was sized goes in the coverage-policy row |
| Coverage policy | §4.1 `spatial.COVERAGE`, §5 | Which construction, and the arithmetic behind the cap; recorded for cap review, not interoperability-relevant |
| `max_craft` | §5 | Optional — the craft the cap was sized for, one input to the guidance |
| Measured altimetry accuracy | §4.1 | Optional; only if claiming below the shared floor |
| Altitude source | §4 `spatial.HEIGHT_DATUM` | Ellipsoidal, or mean sea level with the conversion applied |
| `max_speed` | §4.1 | m/s; only if the drift-envelope construction is used |
| `rate_limit_rpm` | §7.7 `api.RATE_LIMIT` | Default `4`; re-derive from peer count as participants grow |
| `staleness_warn` / `staleness_max` | §4.3 `spatial.STALENESS` | Seconds; defaults 180 / 1800 |
| Time source | §6.1 `flow.CLOCK_DISCIPLINE` | NTP or equivalent, ±30 s |
| Client timeout | §9 `session.CLIENT_TIMEOUT` | **Mandatory** — the number that actually fails an exchange |
| Operations contact | §10 `fail.NOTIFY` | **Mandatory** |
| Test / injection endpoint | §13.2 `test.INJECTION` | Optional (SHOULD); never production |

### B.3 Per pair — defaults unless the index records an exception

| Row | Requirement | Default | Notes |
|---|---|---|---|
| Active wire version | §7.1.1 `api.VERSION` | `1.0` | Changed by agreement between that pair alone |
| `interval_s` | §6.1 | `300` | Exchange interval in seconds; never below `300` |
| `profiles` | §7.1.2 `api.EXTENSIONS` | empty | Active extension profiles, e.g. `authz-v1`; active only when both parties record it |
| Retention | §11 `audit.RETENTION_FLOOR` | `183` days | Never below 183; one value for the pair |
| `suspended` | §13.3 | `false` | While recorded, the pair does not exchange; either party may record it |
| Fallback coordination on `SUSPENDED` | §10 `fail.SUSPENDED` | notify both operations contacts and wait | Any other arrangement is recorded for the pair |

## Appendix C — Deferred to a later revision

1. **Recalibration of the horizon and bucket width** against operational experience: both are annex parameters (§3.2.1), changed at an effective cycle, never a wire revision.
2. **Asynchronous transport.** Adopt only on observed triggers: p95 above 15 s or half the client timeout; a declaration above about 40,000 elements; recurrence of timeout-class failures. If adopted, a lost callback MUST be recorded `UNKNOWN` on deadline.
3. **Authorization by a real national authority** beyond the extension's stand-in, and the PKI profile's trust anchors becoming an authority's own.
4. **RSA blind signatures (RFC 9474)** as an alternative construction whose signer cost scales with the querier's set, if a very large fleet joins.
5. **Structured, per-code `detail` schemas.**
6. **`content-digest;req` in the response signature profile**, which would bind a response to the request body and is a wire change.

## Appendix D — OpenAPI document

[`hatm_psi_v1_openapi.yaml`](hatm_psi_v1_openapi.yaml) is normative for message structure (§7); this prose is normative for behaviour. The error-code enum there and the §7.6 table are maintained together and checked by the reference suite. The authorization extension's fields and codes are in [`hatm_psi_v1_authz_openapi.yaml`](hatm_psi_v1_authz_openapi.yaml), which references this document.

## Appendix E — Requirement index

Every requirement identifier in this document, in order of definition. This index is regenerated from the document text on every revision; the vector suite reports coverage against this list.

| Requirement | Defined in |
|---|---|
| `hatm.v1.meta.REQ_IDS` | 0.1 Requirement identifiers |
| `hatm.v1.crypto.GROUP` | 2. Cryptographic parameters |
| `hatm.v1.crypto.SCALAR_PER_SESSION` | 2. Cryptographic parameters |
| `hatm.v1.encoding.ELEMENT` | 3.1 Element strings |
| `hatm.v1.encoding.TIME_BUCKET` | 3.1 Element strings |
| `hatm.v1.encoding.PARAMS_DIGEST` | 3.2 Domain separation and parameter binding |
| `hatm.v1.encoding.NOT_REPRESENTABLE` | 3.2 Domain separation and parameter binding |
| `hatm.v1.meta.PARAM_CHANGE` | 3.2 Domain separation and parameter binding |
| `hatm.v1.spatial.HEIGHT_DATUM` | 4. Spatial parameters |
| `hatm.v1.spatial.COVERAGE` | 4.1 The coverage obligation |
| `hatm.v1.spatial.ALT_FLOOR_UNCERTAINTY` | 4.1 The coverage obligation |
| `hatm.v1.spatial.LOG_EXCLUSIONS` | 4.2 Out-of-scope craft |
| `hatm.v1.spatial.STALENESS` | 4.3 Stale positions |
| `hatm.v1.spatial.NO_SIMULATED` | 4.4 Simulated craft |
| `hatm.v1.size.CAP_PUBLISHED` | 5. Declaration size |
| `hatm.v1.size.NO_TRUNCATION` | 5. Declaration size |
| `hatm.v1.size.INGEST_ATTESTED` | 5. Declaration size |
| `hatm.v1.flow.CLOCK_DISCIPLINE` | 6.1 Intervals and cycles |
| `hatm.v1.flow.OPERATOR_ID` | 6.2 Pairs, roles and sessions |
| `hatm.v1.flow.INITIATOR` | 6.2 Pairs, roles and sessions |
| `hatm.v1.flow.ONE_SESSION` | 6.2 Pairs, roles and sessions |
| `hatm.v1.flow.CALL_OFFSET` | 6.3 Preparation and the send offset |
| `hatm.v1.flow.PREPARE` | 6.3 Preparation and the send offset |
| `hatm.v1.flow.DECLARATION_IS_A_SET` | 6.4 Ordering rules |
| `hatm.v1.flow.SHUFFLE` | 6.4 Ordering rules |
| `hatm.v1.flow.ORDER_PRESERVED` | 6.4 Ordering rules |
| `hatm.v1.flow.VALIDATE` | 6.5 Element validation |
| `hatm.v1.flow.CROSS_CHECK` | 6.6 Completion and cross-check |
| `hatm.v1.flow.ARRAY_LENGTH` | 6.6 Completion and cross-check |
| `hatm.v1.flow.RETRY` | 6.7 Retry and idempotency |
| `hatm.v1.flow.IDEMPOTENT_COMPLETE` | 6.7 Retry and idempotency |
| `hatm.v1.canary.CELL` | 6.8 The canary |
| `hatm.v1.canary.FAIL_CLOSED` | 6.8 The canary |
| `hatm.v1.canary.VERIFY` | 6.8 The canary |
| `hatm.v1.canary.NOT_A_MATCH` | 6.8 The canary |
| `hatm.v1.canary.HEALTH` | 6.8 The canary |
| `hatm.v1.api.TLS` | 7. API specification |
| `hatm.v1.api.SENDER_BOUND` | 7.1 Common request fields |
| `hatm.v1.api.VERSION` | 7.1.1 Version negotiation — per pair, never fleet-wide |
| `hatm.v1.api.EXTENSIONS` | 7.1.2 Extension profiles |
| `hatm.v1.api.CYCLE_WINDOW` | 7.2 `POST /psi/initiate` |
| `hatm.v1.api.COMPLETE_SENDER` | 7.3 `POST /psi/complete` |
| `hatm.v1.api.REQUEST_CYCLE_GOVERNS` | 7.3 `POST /psi/complete` |
| `hatm.v1.api.HEALTH` | 7.4 `GET /health` |
| `hatm.v1.api.ERROR_ENVELOPE` | 7.5 Error envelope |
| `hatm.v1.api.ERROR_TABLE` | 7.6 Error codes |
| `hatm.v1.api.EVAL_ORDER` | 7.6 Error codes |
| `hatm.v1.api.RATE_LIMIT` | 7.7 Rate limits |
| `hatm.v1.auth.SIGNING` | 8. Authentication — message signing |
| `hatm.v1.auth.LOW_S` | 8. Authentication — message signing |
| `hatm.v1.auth.NONCE` | 8. Authentication — message signing |
| `hatm.v1.auth.KEYID` | 8. Authentication — message signing |
| `hatm.v1.auth.AUTHORITY_FROM_ANNEX` | 8. Authentication — message signing |
| `hatm.v1.auth.VERIFY` | 8. Authentication — message signing |
| `hatm.v1.auth.PINNING` | 8.1 Key discovery and pinning |
| `hatm.v1.auth.INTRODUCTION` | 8.1 Key discovery and pinning |
| `hatm.v1.auth.ROTATION` | 8.2 Rotation |
| `hatm.v1.session.STATE` | 9. Session state and timing |
| `hatm.v1.session.CLIENT_TIMEOUT` | 9. Session state and timing |
| `hatm.v1.fail.UNKNOWN_FLOOR` | 10. Failure semantics |
| `hatm.v1.fail.NOTIFY` | 10. Failure semantics |
| `hatm.v1.fail.SUSPENDED` | 10. Failure semantics |
| `hatm.v1.audit.RETENTION_FLOOR` | 11. Audit record |
| `hatm.v1.test.VECTORS` | 13.1 Vector suite |
| `hatm.v1.test.INJECTION` | 13.2 Testing interface |
| `hatm.v1.flow.SHADOW` | 13.3 Onboarding a new operator |

---

## Document revision history

Document revisions only; none of these change wire version `1.0`.

| Revision | Date | Changes |
|---|---|---|
| `1.0-draft` series | 2026-08-25 to 2026-09-01 | Developed through seventeen internal drafts and an adversarial review of the specification, the reference implementation, the vectors and the artifacts; `DESIGN_RATIONALE.md` carries the reasoning and the row-by-row history of that series |
| `1.0-rc.1` | 2026-09-09 | Release candidate. Authorization by a national authority moved to an optional per-pair extension with its own document, OpenAPI and vectors; the core's detection guarantee is unconditional and evaluation stage 3 is reserved. One derived canary `k:<pair_id>:<cycle>` replaces the position canary, the candidate set and the rotation rule; spatial checks move to the vectors. Absolute time buckets on POSIX seconds, the coverage window anchored at the interval start, `bucket_width_s` in the digest. Random per-session scalars replace derivation from a master secret; forward secrecy. The exchange interval is a per-pair annex value, `interval_s`. SI units: 1,000 m bands, 12,000 m floor, integer rendering of `band_width_m`. Message signing moves to ECDSA P-256 / SHA-256 with fixed-length `r ‖ s`, mandatory low-`s`, RFC 6979 recommended, `keyid` as the RFC 7638 thumbprint, and JWKS entries that may carry `x5c`. Walkthrough (§1) and glossary added; rationale moved to `DESIGN_RATIONALE.md`; requirement identifiers consolidated from 121 to 64; `params_digest` = `31bad0235353d93c`. A fresh-implementer review of the package then closed the gaps it found: `api.SENDER_BOUND`; the cap counted with the canary; the wire answer when a party cannot declare; `@path` from the annex; round 3's `cycle`; a shared altitude floor and phase-agnostic scope; duplicates on receipt; exact `Signature-Input`, base64 and scalar encodings; retries bounded; `INCOMPLETE` and `FAILED` defined at the initiator. Joining without manual work by the rest of the network, added before this revision was shared: sponsored introductions accepted as a source of a pin (`auth.INTRODUCTION`), rotation by key continuity (`auth.ROTATION`), every per-operator annex row published in the participant index and pairs implicit among live operators with defaults (Appendix B), onboarding around two sponsors and a shadow week (§13.3, `flow.SHADOW`); the declaration cap a published number, sized by each party to its fleet and judged by its sponsors, the per-craft formula demoted to guidance (`size.CAP_PUBLISHED` replaces `size.CAP_FORMULA`; `headroom` leaves Appendix B; `hatm_psi_v1.sizing`); no change to the wire, the shared parameters or `params_digest`. |
| `1.0-rc.2` | 2026-09-11 | Corrections from a second operator's review of `1.0-rc.1`, which found the release suitable to build. The `DECLARATION_TOO_LARGE` vector now uses distinct sender and receiver caps: both sides previously took the default, so a receiver checking its own cap instead of the sender's published cap passed the vector for the wrong reason. The suite identifier moves to `hatm-v1-vectors-1.0-rc.2` with that content — a corrected suite published under the old identifier would leave `vector_suite_passed` naming two different things. OpenAPI: `SessionId` restricted to the canonical lowercase UUIDv4 form §7 already required, and the per-peer `/health` object requires `last_canary_ok` and `last_canary_at`, which the reference always emitted. §13.1 states which properties a vector citation does not establish — scalar CSPRNG use, non-reuse and destruction, and the complete occupancy-volume construction — and that `covered_requirements` lists identifiers exercised, not every deployment property of them. `altitude_floor_m` confirmed FIXED for wire `1.0` and outside `meta.PARAM_CHANGE`, because it is not a digest input and a divergence in it would be invisible to the canary. **No change to the wire, the shared parameters or `params_digest`, which remains `31bad0235353d93c`.** |
| `1.0.0` | 2026-12-16 | Final. The text of `1.0-rc.2` with editorial corrections only: the status and revision lines; the documents named without `_DRAFT`; the reference implementation’s package named `psi_discovery`; the sizing guidance’s examples given illustrative figures. The wire version, `params_digest` and the vectors are unchanged, and the suite identifier stays `hatm-v1-vectors-1.0-rc.2`, so an implementation that passed the suite at `1.0-rc.2` passes it at `1.0.0` without running it again. |
