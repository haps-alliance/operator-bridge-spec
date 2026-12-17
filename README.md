# HATM Operator Bridge — specification

The Operator Bridge is the protocol between high-altitude operators. Its first stage is
**discovery (HATM PSI)**: at an agreed interval, two or more operators find which of their
craft could occupy the same region of airspace within the coming hour, without any of them
revealing where their craft are outside that intersection.

**This is version `1.0.0`, final** (tag `v1.0.0`), published by the HAPS Alliance.

## How to read it

1. [`spec/informative/EXPLAINER_HOW_IT_WORKS.pdf`](spec/informative/EXPLAINER_HOW_IT_WORKS.pdf)
   explains the exchange without the detail an implementer needs.
2. [`spec/README.md`](spec/README.md) lists every document and the one number to check
   first.
3. The core specification,
   [`spec/discovery/HATM_PSI_SPEC_v1.0.md`](spec/discovery/HATM_PSI_SPEC_v1.0.md)
   ([PDF](spec/discovery/HATM_PSI_SPEC_v1.0.pdf)): its §1 walks the protocol once in the
   order you would build it.

## What is here

| Path | What it holds |
|---|---|
| `spec/discovery/` | The core specification and the optional authorization extension, their OpenAPI documents and the jurisdiction artifact |
| `spec/participants/` | An example of the participant index |
| `spec/informative/` | The design rationale and the explainer, informative |
| `testkit/vectors/` | The conformance vectors of the core (Appendix A) and of the extension |

The reference implementation, its suites and the mock are software, under Apache 2.0, in
[`operator-bridge-reference`](https://github.com/haps-alliance/operator-bridge-reference),
tagged with the version of this specification it implements.

## Comments and defects

Open an issue here, naming the version and the section, with the vector or the exchange
transcript that shows a defect. Proposed changes are made under Section 5 of the licence
notice.

## Licence

Everything here is under the [Cooperative Bridge Specification License Notice](LICENSE.md)
of the HAPS Alliance: CC BY-ND 4.0, with additional permissions for translations, Code
Components and proposed changes. The OpenAPI documents, the jurisdiction artifact, the
participant-index example and the conformance vectors are Code Components, which
implementations may copy into their own software under their own licence (Section 2(b)).
If software and this specification disagree, the specification prevails.
The HAPS Alliance logo (`spec/assets/haps-alliance-logo.png`) is the Alliance's mark: the
notice grants no right to use it.
