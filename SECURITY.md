# Security

## Reporting a vulnerability

### Bug bounty (Immunefi)

Zama runs a bug bounty on Immunefi for some of its smart contracts, listed in the program's scope table: https://immunefi.com/bug-bounty/zama/information/

> **Smart contract vulnerabilities covered by the bounty can be considered for a reward only if they are reported through Immunefi.** A report sent through any other channel (email, GitHub Security Advisories, GitHub issues) is not eligible for a reward, even if the vulnerability is valid and in the Immunefi scope.

Reporting through Immunefi does not guarantee a reward: eligibility and amounts are determined under the Immunefi program's terms.

### Everything else

For any other vulnerability, follow the [Zama Vulnerability Disclosure Policy](https://www.zama.org/security). It describes how to report, what is in scope and what is expected of researchers.

## Verifying released artifacts

Every SDK package published to npm from Zama CI carries a Sigstore bundle on the matching `zama-ai/zama-protocol` release. See [`sdk-attestations/README.md`](./sdk-attestations/README.md) for the one-command `gh attestation verify` consumer flow.
