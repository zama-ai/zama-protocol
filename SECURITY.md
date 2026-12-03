# Security

## Reporting a vulnerability

If you find a security-related bug in any Zama FHEVM component, we ask you for responsible disclosure and for giving us time to react, analyze and ship a fix before any public disclosure.

### Bug bounty 

Vulnerabilities in the contracts covered by the Zama bug bounty (the FHEVM host contracts on Ethereum mainnet, the confidential token wrappers registered in the ConfidentialTokenWrappersRegistry, and the registry itself) should be reported through Immunefi to be eligible for a reward: https://immunefi.com/bug-bounty/zama/. For everything else, use the channel below.

**Primary channel:** email [security@zama.ai](mailto:security@zama.ai).

Please include:
- affected component (SDK, contracts, relayer, coprocessor, gateway, KMS),
- reproduction steps,
- assessed impact,
- a proof-of-concept if you have one.

Once "Private vulnerability reporting" is enabled on this repository, you may also [open a draft advisory](https://github.com/zama-ai/zama-protocol/security/advisories/new) through the GitHub security flow.

## Scope

This policy covers the Zama repositories and artifacts that make up the FHEVM protocol stack, including:

- `zama-ai/zama-protocol` — this repo (contracts source + SDK attestation bundles).
- `zama-ai/fhevm` — core monorepo (private; source of truth for SDK, contracts, coprocessor, relayer, gateway).
- SDK packages published under `@fhevm/*` on npm.
- Contract source tarballs attached as release assets to this repo.

## Verifying released artifacts

Every SDK package published to npm from Zama CI carries a Sigstore bundle on the matching `zama-ai/zama-protocol` release. See [`sdk-attestations/README.md`](./sdk-attestations/README.md) for the one-command `gh attestation verify` consumer flow.
