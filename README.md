# HATM Operator Bridge — specification

This repository will hold the **final versions** of the HATM Operator Bridge specification,
the protocol between high-altitude operators, from the moment the HAPS Alliance approves
each one as final. With each version come its test kit (the conformance vectors and the
reference mock) and its reference software. The Operator Bridge's first stage is discovery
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
  the conformance vectors, and the reference implementation and mock.
- Their maintenance: corrections that change no requirement.

How this repository is governed, and the licences that apply to the specification and to
the software, are being settled within the HAPS Alliance.
