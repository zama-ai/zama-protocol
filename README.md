# zama-protocol

Public home for Zama FHEVM artifacts whose source lives in the private `zama-ai/fhevm` monorepo.

- [`sdk-attestations/`](./sdk-attestations/) — Sigstore build-provenance bundles for every `@fhevm/*` npm package release, so consumers can verify the tarball on npm was built by Zama CI.
- [`contracts/`](./contracts/) — frozen source of the currently-deployed FHEVM contracts, pinned by GitHub releases on this repo.

## Verifying released artifacts

Every SDK package published to npm from Zama CI carries a Sigstore bundle on the matching `zama-ai/zama-protocol` release. See [`sdk-attestations/README.md`](./sdk-attestations/README.md) for the one-command `gh attestation verify` consumer flow.

## Security

See [`SECURITY.md`](./SECURITY.md) to report a vulnerability.
