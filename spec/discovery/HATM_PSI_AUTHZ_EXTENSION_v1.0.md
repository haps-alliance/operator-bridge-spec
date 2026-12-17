# HATM PSI v1.0 — Authorization Extension (`authz-v1`)

**Status: OPTIONAL PROFILE, FINAL, version `1.0.0`.** This document extends `HATM_PSI_SPEC_v1.0.md` (the core, revision `1.0.0`) with authorization by a national authority. It is **not part of the core’s conformance claim**: a pair activates it by agreement, and a party that has not activated it ignores everything here. The core governs wherever the two disagree.

**Document revision: `1.0.0`.** **Wire version: `1.0`** (the profile adds fields and codes to the core's messages; it does not change the wire version).

**Companion documents.** `hatm_psi_v1_authz_openapi.yaml` (message structure, referencing the core's OpenAPI document), `testkit/vectors/authz-vectors.json` (this profile's vectors), `DESIGN_RATIONALE.md` (informative; the reasoning behind this profile is in its §9 part).

---

## 1. Status and scope

A state controls participation without operating anything: it signs an assertion naming the operator and the jurisdictions it may declare in, and it revokes by declining to sign again. There is no authorization server, no runtime dependency and no third party observing the exchange. Each party of a pair presents its assertion, both compute the pair's mutual jurisdiction set `M`, both filter their declarations to cells declarable under `M`, and both bind `M` and the shared cell-to-jurisdiction artifact into a digest that must agree before any element is processed.

**What the current phase is.** The authority in this phase is a stand-in, the Demonstration Authority (§10). Its key is held loosely by the working group and anyone who can reach it can mint an assertion naming any jurisdiction, so **this profile demonstrates the mechanism and enforces nothing** until a real authority holds a real root. Every mechanism here still runs for real: validation, the filter, the digest, expiry, and revocation by non-reissue. What is not demonstrated is that the filter constrains an operator who does not wish to be constrained. Claims about this profile should say so.

Requirement identifiers keep the core's convention (§0.1 of the core) in the `hatm.v1.authz.*` namespace.

---

## 2. Activation

`[hatm.v1.authz.ACTIVATION]` The profile is active for a pair only when **both** parties record `authz-v1` in the `profiles` row of their Appendix B pair entry (core `api.EXTENSIONS`). A party for which it is active MUST send and require every field and behaviour in this document for that pair; a party for which it is not active MUST ignore the fields if a peer sends them and MUST NOT require them. Activation and deactivation take effect at a cycle agreed for the pair, and the two parties MUST NOT apply the change at different cycles: one side requiring an assertion the other does not send is a permanent `AUTHORIZATION_MISSING` on every cycle it initiates.

Core `flow.PREPARE`'s "apply any active extension's filter" is §6's filter, and core `canary.FAIL_CLOSED`'s "after any extension's filter" is §6.4 below.

---

## 3. Wire

### 3.1 Fields

Round 1 (`/psi/initiate` request) and round 2 (its response) each carry two additional top-level fields:

| Field | Value |
|---|---|
| `authorization` | The sender's current assertion, a compact JWS (§4) |
| `scope_digest` | `hex( SHA-256(encoded_M ‖ "|" ‖ mapping_version)[0..8] )` (§5) |

Round 3 (`/psi/complete`) carries neither. Authorization is established when the session is created; the core caps a session at 600 s, far inside any assertion's validity, so re-presenting the assertion would add bytes and no check. A receiver applying evaluation stage 3 to round 3 would refuse every conforming third message.

### 3.2 Error codes and evaluation order

The profile adds four codes to the core's §7.6 table:

| HTTP | Code | Cause | Retryable |
|---|---|---|---|
| 403 | `AUTHORIZATION_MISSING` | No assertion presented | no |
| 403 | `AUTHORIZATION_INVALID` | Assertion signature or claims fail validation | no |
| 403 | `AUTHORIZATION_EXPIRED` | Assertion validity window has not begun or has passed | **yes** |
| 409 | `SCOPE_MISMATCH` | The two parties' `scope_digest` values disagree | no |

`[hatm.v1.authz.PRESENT]` On `/psi/initiate`, the three 403 codes are evaluated at core `api.EVAL_ORDER` **stage 3**, which the core reserves for this profile — after transport authentication and parsing, before version, rate, freshness, cycle and session. Within stage 3 the order is: presence (`AUTHORIZATION_MISSING`) → JWS structure, header profile and root signature → `iss`/`sub` binding (§4.2) → `scope` → temporal `nbf`/`exp` (`AUTHORIZATION_EXPIRED`). Temporal conditions are last so that the retryable code wins whenever an assertion is merely stale and the peer may already hold a newer one; an assertion refused because `nbf` is in the future is `AUTHORIZATION_EXPIRED`, never `AUTHORIZATION_INVALID`. `SCOPE_MISMATCH` is evaluated at stage 8, **after** every session condition (a scope claim about a session that does not exist is meaningless), and before any element is processed. `nbf` and `exp` are evaluated with the same ±60 s allowance the core grants `timestamp` and `created`.

The evaluation order is a property of the composed receiver: an implementation that validates the assertion inside its session logic answers `TIMESTAMP_INVALID` (400, non-retryable) for an expired assertion on a stale timestamp, where the order says `AUTHORIZATION_EXPIRED` (403, retryable), and tells a peer holding a fresh assertion to abandon a cycle it could have completed.

---

## 4. Assertions

### 4.1 Trust roots

The extension annex (§9) records one or more **authority roots** — P-256 public keys — per issuing authority. `[hatm.v1.authz.ROOT_SWAP]` The validation path is identical whichever key sits at the root; replacing the Demonstration Authority with a real authority is a key replacement in the annex, not a protocol change. `[hatm.v1.authz.ROOT_OVERLAP]` A receiver MUST accept an assertion signed by any root recorded as current **or in overlap**; a root is replaced by publishing the new root alongside the old, both verifying for an overlap of at least `assertion_max_validity`, and retiring the old only after every peer has confirmed the new. Without the overlap, a root rotation is a full validity window of `AUTHORIZATION_INVALID` across every pair at once.

**Two senses of "authority".** An operator's core Appendix B `authority` row is the RFC 9421 `host[:port]` of `@authority`. An *issuing authority* is the signer of assertions, identified by `iss` and keyed by its roots. This document always means the second.

### 4.2 The assertion profile

A compact JWS (RFC 7515) signed by an authority root, with claims:

| Claim | Meaning |
|---|---|
| `iss` | Authority identifier (extension annex registry) |
| `sub` | Operator identifier |
| `jur` | Jurisdictions authorized: ISO 3166-1 alpha-2 codes and/or `INTL` |
| `scope` | `"hatm-psi-exchange"` |
| `nbf`, `exp` | Validity window, POSIX seconds; `exp − nbf` MUST NOT exceed `assertion_max_validity` (annex), which itself MUST NOT exceed 30 days |

`[hatm.v1.authz.ASSERTION_PROFILE]` One fixed serialisation, not negotiable:

| Element | Value |
|---|---|
| Serialization | Compact JWS |
| `typ` | `JWT` |
| `alg` | `ES256` (RFC 7518 §3.4): ECDSA over P-256 with SHA-256 — the same primitive as the core's `ecdsa-p256-sha256`, under its JOSE name |
| Signature | The JWS `R ‖ S` encoding, 64 bytes; `s` MUST be in the lower half of the group order, as core `auth.LOW_S` requires, and a high-`s` signature is refused `AUTHORIZATION_INVALID` |
| `kid` | REQUIRED. **`kid` — not `iss` — selects the annex root**; an unmatched `kid` is `AUTHORIZATION_INVALID`, and the assertion is verified against that root only, never against whichever recorded root happens to verify |
| `crit` | MUST NOT be present |
| `jur` | JSON **array of strings**, each per `authz.CODE_ALPHABET`; never a space- or comma-delimited string |
| `scope` | the exact string `hatm-psi-exchange`, matched exactly, not as list membership |

`jur`'s type is the load-bearing row: `"jur": "DE FR"` yields `{DE, FR}` on one implementation and one unusable code on another.

`[hatm.v1.authz.SUBJECT_BINDING]` A receiver MUST refuse `AUTHORIZATION_INVALID` an assertion whose `sub` does not equal **both** the message's `sender` **and** the operator bound to the `keyid` that signed the message (core §8.1), and one whose `iss` does not name the authority whose root signed it. Without this, an operator whose own authorization has lapsed can present a peer's still-valid assertion, received in any earlier round 2, under its own correctly pinned key: every check passes, `M` is computed from the wrong operator's `jur`, and the profile is bypassed with no error and no audit anomaly. The core's `api.SENDER_BOUND` refuses a body whose `sender` is not the signing key's operator at stage 2, before this profile runs; the second leg here is defence in depth for an implementation that composes the two differently.

`[hatm.v1.authz.SHORT_VALIDITY]` Revocation is short validity plus non-reissue: there are no revocation lists, and an authority withdraws an operator by declining to issue its next assertion, which excludes the operator within at most `assertion_max_validity` with no infrastructure action by anyone. The demonstration-phase value is 7 days; a real authority is expected to tighten it. A revocation can be demonstrated on demand, without shortening the general window, by issuing one operator a deliberately brief assertion.

### 4.3 Publication, retention and refresh

`[hatm.v1.authz.PUBLISH]` Each operator MUST publish its current assertion at a stable URL recorded in the extension annex (`assertion_url`), refreshed before expiry — the refresh interval and the validity window are different numbers, and minting daily against a 7-day window leaves six days of slack. Publishing it as an `authorization` field on `GET /health` is RECOMMENDED: the response need not be signed and the endpoint needs no trust, because the assertion is a JWS that authenticates itself against the annex roots.

`[hatm.v1.authz.PEER_RETAIN]` A party MUST retain the most recent assertion it holds for each counterparty that passed validation — **including one presented in a request the party subsequently refused, for any reason** — until superseded by one with a later `nbf` or expired, and MUST use it to compute `M`. A party MUST NOT compute `M` from an expired assertion. An exchange MUST NOT depend on the reachability of any publication point. The round-1 message carries the digest of `M`, which needs both parties' assertions, and the peer's arrives only in round 2; because roles alternate, every party depends on having kept it every other cycle. Discarding it with a refused request turns a one-cycle stale-assertion failure into a permanent one.

`[hatm.v1.authz.OFFLINE_FETCH]` Assertions MUST be obtained and refreshed out of band — at startup or on a schedule — and MUST NOT be fetched synchronously while handling an exchange request. The authority's availability may gate *renewal*, never an *exchange*.

---

## 5. The mutual jurisdiction set and `scope_digest`

For a pair, `M` is computed independently by both parties from the two exchanged assertions as

```
M = ( jur(A) ∩ jur(B) ) ∪ { INTL }
```

The union is applied after the intersection; `INTL` need not appear in either `jur`.

`[hatm.v1.authz.SET_ENCODING]` `M` is encoded for digesting as its codes **uppercased, sorted lexicographically by Unicode code point, and joined with a single comma**, no spaces, no trailing separator: `DE,FR,INTL,US`. Sorting by code point puts `INTL` between `IN` and `IQ`.

`[hatm.v1.authz.DIGEST]` Both parties MUST include `hex( SHA-256(encoded_M ‖ "|" ‖ mapping_version)[0..8] )` in rounds 1 and 2, where `‖` is byte concatenation of the UTF-8 encodings and `mapping_version` is the value **computed** under `authz.MAPPING_PIN`. Each party MUST compute the digest from its own `M` and its own `mapping_version` and MUST NOT echo a value received from the peer. A responder whose computed digest differs from round 1's MUST refuse `SCOPE_MISMATCH` before any element is processed. An initiator whose computed digest differs from round 2's MUST NOT send `/psi/complete`, MUST record the exchange `FAILED` with cause `SCOPE_MISMATCH`, and MUST alert. Asymmetric filtering is a silent-empty-intersection fault; this digest makes it loud in both directions.

`[hatm.v1.authz.FILTER_BINDING]` The `scope_digest` a party transmits MUST be computed over **exactly the `M` used to filter the elements transmitted in the same message**. A prepared declaration (core `flow.PREPARE`) MUST record the `M` and the `mapping_version` it was filtered against; if the `M` the party can compute at send time differs, it MUST re-filter and re-digest before transmitting, or refuse `DECLARATION_UNAVAILABLE` (503, retryable). It MUST NOT transmit a prepared declaration under a freshly computed digest. This is the one silent failure in this profile: reusing the expensive prepared array and recomputing the cheap digest ships elements filtered under an old `M` beneath a digest attesting the new one, both parties compute the new digest, and `SCOPE_MISMATCH` never fires.

---

## 6. The jurisdiction filter and its artifact

### 6.1 The artifact

The extension annex references a **versioned cell-to-jurisdiction mapping**: every H3 resolution-3 cell maps to the set of jurisdictions it intersects; cells wholly over the high seas map to `{INTL}`.

`[hatm.v1.authz.MAPPING_FORMAT]` The artifact is a single published file holding both the mapping and the border-rule override table, in this format:

```
hatm-jurisdiction-artifact/1
resolution=3
records=<N>
overrides=<M>
--
<h3_index>,<CODE>[;<CODE>…]
…
--
<CODE>,strict
…
```

UTF-8, LF line endings, exactly one trailing newline. The first line is the magic string exactly as shown. The header is `key=value` lines in the order given, each with exactly one `=`; `resolution` MUST be `3`. Two `--` lines separate the three sections, and the override section is present **even when empty**. A mapping record is the 15-character lowercase H3 index, one comma, then a `;`-separated image whose codes are sorted ascending; records are sorted ascending as hex strings, do not repeat a cell, and number exactly `records`. An override record is `<CODE>,strict` — `strict` is the only rule defined; overrides are sorted ascending, number exactly `overrides`, and `INTL` MUST NOT carry one. The mapping MUST be **total** over the resolution-3 index space (41,162 cells) with every image non-empty; a party MUST verify the record count, totality and non-emptiness on load and MUST refuse to start otherwise, reporting `status: not_ready`. There is no default for an absent cell: a lookup miss MUST NOT be resolved by declaring and MUST NOT be resolved by pruning; the party MUST abort the cycle, record `UNKNOWN` and alert. A corrected mapping is a new artifact at a new URI; the bytes served at a published URI MUST NOT change.

`[hatm.v1.authz.CANONICAL_ARTIFACTS]` The artifact's digest is taken over the **literal published bytes of the file**, never over a re-serialisation of its parsed contents.

`[hatm.v1.authz.MAPPING_PIN]` A party MUST compute `hex( SHA-256(bytes)[0..8] )` over the literal bytes of the artifact it has loaded, MUST refuse to prepare any declaration unless that value equals the `jurisdiction_mapping_version` recorded in the extension annex, and MUST use the **computed** value — never the annex string — as `mapping_version` in §5's digest. The artifact is bound into the exchange through `scope_digest` and nowhere else; it is not a core parameter and does not enter `params_digest`. A stale copy on one side is therefore refused `SCOPE_MISMATCH` in round 1, before any element is processed.

`[hatm.v1.authz.CODE_ALPHABET]` Every jurisdiction code — in `jur`, in the mapping's images, in the override table and in `M` — MUST be an ISO 3166-1 alpha-2 code or the literal `INTL`, **uppercase**, with no duplicates; comparisons are byte-exact and no case folding is performed anywhere. A receiver MUST refuse `AUTHORIZATION_INVALID` an assertion carrying any other value, and MUST refuse to load an artifact carrying one. `[hatm.v1.authz.CODE_SET]` A two-letter code counts as **assigned** exactly when it appears somewhere in the artifact's mapping; ISO assignment changes over time, the artifact is the one list both parties provably share, and a code outside it can authorise nothing.

### 6.2 The filter

`[hatm.v1.authz.FILTER]` A party MUST NOT declare an element whose cell is not declarable under `authz.BORDER_RULE`. The filter operates on **elements, never on craft**: a craft whose occupancy volume spans declarable and non-declarable cells MUST be declared in the declarable cells and MUST NOT be dropped. Each withheld element MUST be logged `OUT_OF_SCOPE_JURISDICTION` and retained with the cycle's audit record (§7).

`[hatm.v1.authz.BORDER_RULE]` Let `J(C)` be cell `C`'s image under the mapping and `S` the set of jurisdictions recording the strict reading in the override table.

> **`C` is declarable if and only if `J(C) ∩ M ≠ ∅` and `J(C) ∩ S ⊆ M`.**

No other reading is permitted. An override is evaluated whether or not the overriding jurisdiction is itself in `M`. *Worked example:* `J(C) = {DE, FR, INTL}`, `S = {FR}`, `M = {DE, INTL}`: `J(C) ∩ M = {DE, INTL} ≠ ∅`, but `J(C) ∩ S = {FR} ⊄ M`, so `C` is **not** declarable. The default (no overrides) is permissive because requiring *all* creates a coverage hole exactly at borders; the knob exists so the choice belongs to states, and one strict override reintroduces that hole over every cell touching that state's territory.

### 6.3 The core's detection guarantee under this profile

An overlap confined to cells outside the pair's `M` is not detected. That is the coverage cost of the sovereignty hook — a state's choice, not a defect — and it is the one exception to the core's §4.1 guarantee that this profile introduces.

### 6.4 The canary

`[hatm.v1.authz.CANARY_AFTER_FILTER]` The core's canary is appended **after** this filter (core `canary.FAIL_CLOSED`) and is never subject to it. A party whose every element is withheld still declares the canary, so the exchange proves itself even when the filter prunes everything, and a jurisdiction configuration cannot produce a permanent `CANARY_FAILED` on a pair whose exchange is correct.

---

## 7. Audit and health additions

`[hatm.v1.authz.AUDIT]` In addition to the core's §11 record, each party retains per `(pair_id, cycle)`: the mutual set `M` actually used to filter the declaration, the counterparty's assertion as presented, the `jurisdiction_mapping_version` in force, the `scope_digest` exchanged, and the elements withheld by the filter with their reason codes. These inherit the core's retention floor. The privacy delta is nil: withheld elements are the same coarsened own-position data the core already retains in full, and the peer's assertion is a third party's signed credential whose `jur` the pair already sees.

`/health` MAY carry `authorization` (§4.3). Disclosed by design, beyond the core's §12: each operator's `jur` to its counterparties, and to anyone who can reach its `assertion_url` — a credential, never a position.

---

## 8. PKI profile

The core's §8.1 lets a JWKS entry carry an `x5c` certificate chain and requires a self-signed certificate at minimum. This profile adds what turns that chain into a trust decision.

`[hatm.v1.authz.TRUST_ANCHORS]` A pair MAY record a `trust_anchors` row in its extension annex entry: one or more root certificates, or the SHA-256 fingerprints of their DER encodings. When the row is present, a verifier MUST validate each peer signing key's `x5c` chain per RFC 5280 to a listed anchor before pinning the key, MUST check the leaf certificate's revocation status through its CRL distribution point at least every 24 hours and refuse a revoked key `KEY_UNKNOWN`, and MUST **still** require the key to match the thumbprint pinned in the core annex during the demonstration phase — the chain adds a check; it does not replace the pin. A peer presenting a TLS server certificate issued under such a root needs the counterparty to add that root to its TLS trust store, since aviation PKI roots are not in public trust stores; the same row covers both uses. Authority roots (§4.1) MAY likewise be published as certificates chaining to a listed anchor.

**Compatibility with the FAA Non-Person Entity PKI (informative).** The choices in the core's §8 and in this profile were made so that certificates issued under the *X.509 Certificate Policy for the FAA Non-Person Entity (NPE) Certification Authority*, version 1.5 (https://idms-repository.faa.gov/cp/FAA-NPE-CP.pdf; repository at https://idms-repository.faa.gov/), can be used without a wire change, should an operator obtain them. That policy's device-certificate profiles carry RSA or ECDSA P-256 subject keys and its air-traffic datalink profiles carry P-256 only (its §6.1.5–6.1.6, §7.1.3 and §10), which is why message and assertion signing use ECDSA P-256 rather than an Edwards-curve algorithm. The natural correspondence:

| This protocol | NPE certificate profile (policy §10) |
|---|---|
| An operator's message-signing key (core §8) | Device Signature Certificate with the message-signing extended key usage (`1.3.6.1.4.1.11243.20.1.1`) |
| An issuing authority's assertion-signing key (§4.1) | Device Signature Certificate with the assertion-signing extended key usage (`1.3.6.1.4.1.11243.20.1.6`) |
| The TLS endpoint (core §7) | Device Identity Certificate (`serverAuth`) |

The policy's medium-assurance software-key level suffices for an operator service, its hardware level applies if a hardware security module is used, and its certificates are valid for at most three years, which the core's rotation procedure already accommodates. Its relying-party obligation is the 24-hour revocation check above. Subscribers need a sponsor holding an FAA credential and the policy authority's agreement; nothing here depends on issuance, and the self-signed certificate the core recommends is the default.

---

## 9. Extension annex

### 9.1 Shared

| Row | Requirement | Value |
|---|---|---|
| Jurisdiction artifact | §6.1 `authz.MAPPING_FORMAT` | `jurisdiction-e88af834c70f9d2f.txt`: 41,162 records, total, 239 distinct codes, zero overrides; derived from Natural Earth 1:10m Admin 0 (public domain), cells assigned by intersection. Distributed with the package; the digest is in the filename |
| `jurisdiction_mapping_version` | §6.1 `authz.MAPPING_PIN` | `e88af834c70f9d2f` — transcribed from the artifact, never authored |
| Authority registry | §4 | **Demonstration Authority, interim.** `iss` = `hatm-demonstration-authority`; `kid` = `hatm-demo-root-2`; root P-256 public key (JWK) `{"crv":"P-256","kty":"EC","x":"kmtrdtvEuqZq2qLM3rAzNJ1fsUkIoInq0BqVg0x4E7U","y":"zFS7mQE1LH6iu7tDQ_W4owkew5HaW3xt8F7kNU5xnn4"}`; RFC 7638 thumbprint `OllEZjC2MDdEn8bAnERELAFWd91eTji6arg06rCiR_4`. No root in overlap. Randomly generated, non-sovereign; the earlier Edwards-curve root `hatm-demo-root-1` is retired and issues nothing |
| `assertion_max_validity` | §4.2 `authz.SHORT_VALIDITY` | `7 days` for the demonstration; MUST NOT exceed 30 |

The Demonstration Authority root signs live assertions and its private half is held. The **test authority key** published with `authz-vectors.json` is a separate, deterministic key so that validation is testable offline; it authorises nothing and MUST never appear in this registry.

### 9.2 Per operator

| Row | Requirement | Notes |
|---|---|---|
| `assertion_url` | §4.3 `authz.PUBLISH` | Where this operator publishes its current assertion |
| Assertion refresh interval | §4.3 `authz.PUBLISH` | Well inside `assertion_max_validity` |
| `jur` | §4.2 | The jurisdictions this operator expects to be authorised for; recorded for review, the assertion governs |

### 9.3 Per pair

| Row | Requirement | Notes |
|---|---|---|
| `profiles: authz-v1` | §2 `authz.ACTIVATION` | Both parties, and the cycle at which it takes effect |
| `trust_anchors` | §8 `authz.TRUST_ANCHORS` | Optional; root certificates or their fingerprints |

---

## 10. What v1.0 demonstrates, and what it does not (informative)

Real and exercised every cycle a pair runs this profile: assertion validation, the digest check, expiry, and exclusion logging. The filter executes every cycle, but `INTL` is in every `M` and most stratospheric operation is over `INTL` airspace, so a cycle in which nothing is pruned does not distinguish a correct filter from one that prunes nothing; the filter's correctness is established by the vectors, not by traffic. Demonstrated at least once: revocation by non-reissue, observed as `AUTHORIZATION_EXPIRED` ending a pair's exchanges. Not real: the authority. The institutional questions — which states sign, under what law, over which airspace — are out of scope; this profile shows only that when those institutions exist, this is the socket they plug into.

**What implementing this costs.** The authority is a keypair, a signing script and a static file. An operator's share is one signature verification per exchange, a set intersection and digest, and one table lookup per cell while building the declaration. The artifact is produced once and consumed by everyone.

---

## Appendix A — Vectors

`vectors/authz-vectors.json`, generated by the reference implementation with the profile active (`python -m psi_discovery.authz_vectors --artifact <jurisdiction artifact> --out …`). It covers: the assertion profile with the published test authority key — valid, expired, not yet valid inside and outside the ±60 s window, wrong subject, `jur` as a string, wrong scope, expired combined with wrong scope, high-`s`; the set encoding and the digest, with a mismatch case; the artifact pin, the border rule with three override cases, the element-scoped filter, a published artifact fragment with its expected digest, and four negative loader cases; the four error codes, and the evaluation-order cases only stage 3 can reach; a full worked exchange with the profile active; the canary surviving a filter that withholds everything; a round-2 digest disagreement the initiator must abort on; and the `/health` publication.

## Appendix B — OpenAPI

[`hatm_psi_v1_authz_openapi.yaml`](hatm_psi_v1_authz_openapi.yaml), normative for message structure, referencing the core's document for everything it does not change.

## Appendix E — Requirement index

Every requirement identifier in this document, in order of definition; regenerated from the text on every revision.

| Requirement | Defined in |
|---|---|
| `hatm.v1.authz.ACTIVATION` | 2. Activation |
| `hatm.v1.authz.PRESENT` | 3.2 Error codes and evaluation order |
| `hatm.v1.authz.ROOT_SWAP` | 4.1 Trust roots |
| `hatm.v1.authz.ROOT_OVERLAP` | 4.1 Trust roots |
| `hatm.v1.authz.ASSERTION_PROFILE` | 4.2 The assertion profile |
| `hatm.v1.authz.SUBJECT_BINDING` | 4.2 The assertion profile |
| `hatm.v1.authz.SHORT_VALIDITY` | 4.2 The assertion profile |
| `hatm.v1.authz.PUBLISH` | 4.3 Publication, retention and refresh |
| `hatm.v1.authz.PEER_RETAIN` | 4.3 Publication, retention and refresh |
| `hatm.v1.authz.OFFLINE_FETCH` | 4.3 Publication, retention and refresh |
| `hatm.v1.authz.SET_ENCODING` | 5. The mutual jurisdiction set and `scope_digest` |
| `hatm.v1.authz.DIGEST` | 5. The mutual jurisdiction set and `scope_digest` |
| `hatm.v1.authz.FILTER_BINDING` | 5. The mutual jurisdiction set and `scope_digest` |
| `hatm.v1.authz.MAPPING_FORMAT` | 6.1 The artifact |
| `hatm.v1.authz.CANONICAL_ARTIFACTS` | 6.1 The artifact |
| `hatm.v1.authz.MAPPING_PIN` | 6.1 The artifact |
| `hatm.v1.authz.CODE_ALPHABET` | 6.1 The artifact |
| `hatm.v1.authz.CODE_SET` | 6.1 The artifact |
| `hatm.v1.authz.FILTER` | 6.2 The filter |
| `hatm.v1.authz.BORDER_RULE` | 6.2 The filter |
| `hatm.v1.authz.CANARY_AFTER_FILTER` | 6.4 The canary |
| `hatm.v1.authz.AUDIT` | 7. Audit and health additions |
| `hatm.v1.authz.TRUST_ANCHORS` | 8. PKI profile |

---

## Document revision history

| Revision | Date | Changes |
|---|---|---|
| `1.0-rc.1` | 2026-09-09 | First edition as a separate document: §9 of the core's draft series, moved out of the core and made an optional per-pair profile. Assertions signed with `ES256` (P-256) in place of an Edwards-curve algorithm; low-`s` required; the Demonstration Authority root regenerated as a P-256 key (`hatm-demo-root-2`). The artifact is bound through `scope_digest` only and no longer enters the core's `params_digest`. New: `authz.ACTIVATION`, `authz.CANARY_AFTER_FILTER`, `authz.AUDIT`, `authz.CANONICAL_ARTIFACTS` (from the core), and the PKI profile `authz.TRUST_ANCHORS` with the informative mapping to the FAA NPE certificate policy |
| `1.0.0` | 2026-12-16 | Final, with the core’s `1.0.0`. The text of `1.0-rc.1` with editorial corrections only: the status and revision lines and the documents’ names. The vectors are unchanged, and their suite identifier stays `hatm-v1-authz-vectors-1.0-rc.1`. |
