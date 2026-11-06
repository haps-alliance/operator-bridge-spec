# HATM Operator Bridge — specification

This repository will hold the **final versions** of the HATM Operator Bridge specification,
the protocol between high-altitude operators, from the moment the HAPS Alliance approves
each one as final. With each version come its conformance vectors. The Operator Bridge's first stage is discovery
(HATM PSI): finding which operators' craft could be near each other without anyone
revealing where their craft are.

**It is empty until a first version is approved as final.** Until then:

- The specification is drafted, and its history kept, in the Working Group's workspace,
  [`operator-bridge-spec-workspace`](https://github.com/haps-alliance/operator-bridge-spec-workspace).
  The version operators run today, release candidate 2 of v1.0 (`v1.0-rc.2`), is there.
- How the operators run it — the participant index, the joining procedure, the testing
  instance — is in
  [`operator-bridge-implementation`](https://github.com/haps-alliance/operator-bridge-implementation).

## What will be here

- Each final version, tagged: the specification and its extensions, the OpenAPI documents,
  the jurisdiction artifact and the conformance vectors.
- Their maintenance: corrections that change no requirement.

The reference implementation and mock are software, released under Apache 2.0 in
[`operator-bridge-reference`](https://github.com/haps-alliance/operator-bridge-reference).

## Licence

Everything here is under the [Cooperative Bridge Specification License Notice](LICENSE.md)
of the HAPS Alliance: CC BY-ND 4.0, with additional permissions for translations, Code
Components and proposed changes. The OpenAPI documents, the jurisdiction artifact, the
participant-index example and the conformance vectors are Code Components, which
implementations may copy into their own software under their own licence (Section 2(b)).
Each version fills in its own number. If software and this specification disagree, the
specification prevails.
