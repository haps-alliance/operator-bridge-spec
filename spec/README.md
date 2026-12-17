# HATM PSI v1.0 — the specification

**Version `1.0.0`, final.** The Operator Bridge's first stage is discovery (HATM PSI):
operators find, at an agreed interval, which of their craft could be near each other
within the coming hour, without any of them revealing where their craft are. This folder
holds the specification of that stage, its optional authorization extension, their
OpenAPI documents, the jurisdiction artifact and the participant-index example; the
conformance vectors are in [`../testkit/vectors/`](../testkit/vectors/).

## What is here

| File | What it is |
|---|---|
| [discovery/HATM_PSI_SPEC_v1.0.md](discovery/HATM_PSI_SPEC_v1.0.md) | The core specification, normative. Start with its §1, which walks the protocol once in the order you would build it. |
| [discovery/HATM_PSI_SPEC_v1.0.pdf](discovery/HATM_PSI_SPEC_v1.0.pdf) | The same document rendered for reading, generated from the markdown. |
| [discovery/HATM_PSI_AUTHZ_EXTENSION_v1.0.md](discovery/HATM_PSI_AUTHZ_EXTENSION_v1.0.md) ([PDF](discovery/HATM_PSI_AUTHZ_EXTENSION_v1.0.pdf)) | The optional per-pair authorization extension (`authz-v1`). Not required for conformance to the core. |
| [discovery/hatm_psi_v1_openapi.yaml](discovery/hatm_psi_v1_openapi.yaml) | Appendix D of the core. Normative for **message structure only**: the prose governs behaviour, and a disagreement between the two is a defect to report, not a choice. |
| [discovery/hatm_psi_v1_authz_openapi.yaml](discovery/hatm_psi_v1_authz_openapi.yaml) | The extension's OpenAPI document, referring to the core's for everything it does not change. |
| [../testkit/vectors/appendix-a.json](../testkit/vectors/appendix-a.json) | The core's Appendix A: 61 vectors in 10 sections, citing 50 of the core's 66 requirement IDs. |
| [../testkit/vectors/authz-vectors.json](../testkit/vectors/authz-vectors.json) | The extension's vectors: 30 vectors in 6 sections, citing 14 of its 23 requirement IDs. |
| [discovery/artifacts/](discovery/artifacts/) | The jurisdiction map, named by its own digest, which the extension's filter reads. See [discovery/artifacts/README.md](discovery/artifacts/README.md). |
| [participants/participants.example.json](participants/participants.example.json) | The shape of the participant index: per-operator annex rows and status, keys with their sponsored introductions, implicit pairs with exceptions. |
| [informative/DESIGN_RATIONALE.md](informative/DESIGN_RATIONALE.md) | Informative. The reasoning behind the choices in the core and the extension. |
| [informative/EXPLAINER_HOW_IT_WORKS.html](informative/EXPLAINER_HOW_IT_WORKS.html) ([PDF](informative/EXPLAINER_HOW_IT_WORKS.pdf)) | Informative. *Blind Discovery with PSI*, for readers who need to understand the exchange without implementing it: why discovery has to be blind, what is compared, how operators verify one another and how the network is built. |

## The one number to check first

```
wire_version=1.0
h3_resolution=3
band_width_m=1000
band_datum=wgs84_ellipsoidal
alt_uncertainty_floor_m=150
horizon_s=3600
bucket_width_s=3600
```

Rendering these seven lines (§3.2.1) gives

```
params_digest = 31bad0235353d93c
```

which fixes the hash domain-separation tag, so **every element either party hashes
depends on it.** Two parties computing different values match nothing, which is §3.2's
intended behaviour and is exactly what an implementation that got one annex row wrong
looks like. Appendix B.1 lists the seven inputs in the same order.

`/health` publishes it as `params_digest`, and `pending_params_change` beside it, so a
scheduled parameter change can be verified by both sides **before** the cycle it takes
effect: a parameter change has no overlap window, it is a coordinated switch at one agreed
cycle. `/health` is for diagnosis only; nothing may refuse an exchange on what it reads
there.

## What each operator and pair agree

The specification leaves these to the participants, who publish them in the participant
index:

| Value | Where it is defined |
|---|---|
| Each operator's index entry: contacts, client timeout, fleet numbers, rate limit, staleness values, JWKS URL | Appendix B.2 |
| Each operator's key thumbprint, which enters the index only inside two sponsors' signed introductions | `auth.INTRODUCTION` (§8.1) |
| `interval_s`, per pair: 300 s unless the index records an exception | §6.1 |
| For the extension: the authority roots | Extension §9. The interim root is the **Demonstration Authority**, a randomly generated, non-sovereign key that a real authority's root replaces by `authz.ROOT_SWAP` and `authz.ROOT_OVERLAP`, without a protocol change |

The Demonstration Authority's root is not the extension's *test authority* key published
with `authz-vectors.json`, which is deterministic so that assertion validation can be
tested offline. Only the first may ever appear in an authority registry.

## Versions

Three labels, deliberately separate:

- **The release, `1.0.0`** (tag `v1.0.0`): this text and everything published with it.
  Each document states it as its revision, at the top and in its history.
- **The wire version, `1.0`**: what implementations speak. It appears in every request,
  the endpoint path and the hash domain-separation tag. A release that changes no wire
  behaviour keeps it.
- **The vector suites' IDs**, `hatm-v1-vectors-1.0-rc.2` and
  `hatm-v1-authz-vectors-1.0-rc.1`: they name the vectors' bytes, which have not changed
  since those release candidates, so an implementation that passed them has nothing to
  re-run.

Cite the release in review; declare only the wire version in an implementation. A change
to any shared parameter is a new version with a new `params_digest`. The revision history
is the last section of each document.

The reference implementation, the mock and the vector generators are software, published under Apache 2.0 in
[`operator-bridge-reference`](https://github.com/haps-alliance/operator-bridge-reference).
