# zama-protocol

Public home for Zama fhEVM artifacts whose source lives in the private `zama-ai/fhevm` monorepo.

- [`sdk-attestations/`](./sdk-attestations/) — Sigstore build-provenance bundles for every `@fhevm/*` npm package release, so consumers can verify the tarball on npm was built by Zama CI.
- [`contracts/`](./contracts/) — frozen source of the currently-deployed fhEVM contracts, pinned by GitHub releases on this repo.

See [`SECURITY.md`](./SECURITY.md) to report a vulnerability.
