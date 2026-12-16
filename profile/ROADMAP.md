# VRP roadmap

Snapshot · 16 December 2026

This page tracks work across the VRP repositories. The [public draft](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/spec/v0.1.md) defines the current protocol. The linked proposals record decisions and changes in status.

## Available today

- [Publish signed offers](https://vacationrentalprotocol.com/implement) using the implementation guide and signing example.
- [Verify an offer in a browser](https://vacationrentalprotocol.com/verify) or [use the Node.js library](https://github.com/vacationrentalprotocol/vrp-verify).
- [Test an independent implementation](https://github.com/vacationrentalprotocol/vrp-spec/tree/main/examples/conformance) against shared examples with expected results.

## Drafts

- [VRP 1.0 candidate, schemas and evidence · vrp-spec #187](https://github.com/vacationrentalprotocol/vrp-spec/pull/187)
- [StayIntent discovery and HTTP binding · vrp-spec #191](https://github.com/vacationrentalprotocol/vrp-spec/pull/191)
- [Support for the candidate version and signature names · vrp-verify #27](https://github.com/vacationrentalprotocol/vrp-verify/pull/27)

## Open proposals and governance updates

- [Independent approval, review period and shared custody · vrp-spec #182](https://github.com/vacationrentalprotocol/vrp-spec/pull/182)
- [Experimental discovery through links between nodes · vrp-spec #190](https://github.com/vacationrentalprotocol/vrp-spec/pull/190)
- [Proposed update to ADR 0020 status and addendum documenting the review after merge · vrp-spec #218](https://github.com/vacationrentalprotocol/vrp-spec/pull/218)

## Ideas for contributors

These ideas are open for discussion. No release dates or maintainers have been assigned here.

- **Python verifier.** Start with the shared offer examples. Check valid, expired and modified offers at a fixed time. Compare the results with the expected outcomes before adding network access.
- **TypeScript signing library.** Start from the signing example and schema. Let the caller supply the signing key. Demonstrate that an independent verifier accepts the signed offer and rejects a changed total.

[Discuss an idea](https://github.com/vacationrentalprotocol/vrp-spec/issues) · [Read the contribution guide](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/CONTRIBUTING.md) · [List an existing implementation](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/IMPLEMENTATIONS.md#get-listed)
