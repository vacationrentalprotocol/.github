<h1 align="center"><img src="./vrp-header.svg" alt="Vacation Rental Protocol" width="100%"></h1>
<p align="center"><strong>An open protocol for verifying stay offers signed by a host’s domain.</strong></p>
<p align="center"><a href="https://vacationrentalprotocol.com/implement">Implementation guide</a> · <a href="https://github.com/vacationrentalprotocol/vrp-spec/blob/main/spec/v0.1.md">Specification</a> · <a href="https://vacationrentalprotocol.com/verify">Verify an offer</a> · <a href="https://github.com/vacationrentalprotocol/vrp-spec/blob/main/CONTRIBUTING.md">Contribute</a></p>

Can an assistant quote this price for these dates and this many guests? VRP lets a booking system or agent check who signed the offer, whether the details have changed and whether the offer is still valid.

**The host's domain remains the source of truth.**

The host publishes a public key on their domain. The signature covers the dates, guest count, total price, terms and direct booking link. Anyone can verify an offer without an account or a central registry.

## Try a signed offer

[Open the web verifier](https://vacationrentalprotocol.com/verify) or run seven checks locally with Git, Node.js and npm.

```sh
git clone --depth 1 https://github.com/vacationrentalprotocol/vrp-spec.git
cd vrp-spec
npm run verify-vectors
```

The test confirms a valid signature and rejects a changed offer or an unknown key. It also checks that an expired offer cannot be quoted.

## Build with VRP

- **Publish offers.** [Set up a node](https://vacationrentalprotocol.com/implement) on the host’s domain and sign an offer.
- **Verify offers.** [Use the Node.js verifier](https://github.com/vacationrentalprotocol/vrp-verify#usage) in your application.
- **Test your implementation.** Compare results with the [signed test cases](https://github.com/vacationrentalprotocol/vrp-spec/tree/main/examples/conformance).

```sh
npm install @vacationrentalprotocol/vrp-verify
```

## Project structure

| Project | Contents |
| --- | --- |
| [vrp-spec](https://github.com/vacationrentalprotocol/vrp-spec) | Public draft v0.1, [JSON schemas](https://github.com/vacationrentalprotocol/vrp-spec/tree/main/schemas), examples and tests |
| [vrp-verify](https://github.com/vacationrentalprotocol/vrp-verify) | JavaScript library for checking signatures and whether an offer can be quoted |

## Implementations

The [implementation directory](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/IMPLEMENTATIONS.md) includes an independent signing node, an [independent verifier](https://github.com/Swarnabha753/vrp-independent-verifier), BizPlug’s verification tool and HemmaBo’s commercial reference implementation. Implementations do not control access to the standard.

[Add your implementation](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/IMPLEMENTATIONS.md#get-listed).

## Standards and collaboration

- **IETF** · [VRP offer verification](https://datatracker.ietf.org/doc/draft-abbas-vrp-offer-verification/) was submitted to the IETF as an individual Internet-Draft (work in progress) by Rouiada Abbas.
- **IANA** · [Provisional registration](https://www.iana.org/assignments/well-known-uris/) of `vacation-rental.json`.
- **W3C** · Rouiada Abbas participates in the [Agent Conformance and Benchmarking Community Group](https://www.w3.org/groups/cg/agent-conformance/participants/).
- **A-Comm Evidence Protocol** · [Editorial decisions](https://github.com/A-Comm-Tech/a-comm-evidence-protocol/blob/main/COMMENT-ROUND.md) cover lodging and verification proposals.

## Governance and community

Rouiada Abbas created VRP. [Three maintainers](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/MAINTAINERS.md) review changes under the [published governance rules](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/GOVERNANCE.md).

[Ask a question](https://github.com/vacationrentalprotocol/vrp-spec/issues) · [Roadmap](https://github.com/vacationrentalprotocol/.github/blob/main/profile/ROADMAP.md) · [Review proposals](https://github.com/vacationrentalprotocol/vrp-spec/pulls) · [Report a security issue privately](https://github.com/vacationrentalprotocol/vrp-spec/blob/main/SECURITY.md)

Specification and documentation · CC0-1.0  
Reference verification code and test vectors · Apache-2.0


[Sponsor VRP development](https://github.com/sponsors/HemmaBo-se). Sponsorship goes to Rouiada Abbas, author and lead maintainer. It is voluntary and gives no say over the specification.
