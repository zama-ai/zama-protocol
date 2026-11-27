# sdk-attestations/

Sigstore build-provenance bundles for `@fhevm/*` SDK package releases.

## Primary distribution: GitHub Releases

The publish workflows in `zama-ai/fhevm` (today: `js-sdk-publish.yml` — more SDK publish workflows will adopt the same pattern) upload the bundle for each release as a release asset on this repo. The release **tag** matches the tarball basename, so both the release URL and the asset name are predictable from the npm package name + version.

### Consumer verification

```bash
PKG=@fhevm/sdk VER=X.Y.Z                                     # replace with real package and version
TGZ=$(npm pack "$PKG@$VER" | tail -n1)                       # pull the .tgz from npm
gh release download "${TGZ%.tgz}" \
  -R zama-ai/zama-protocol \
  -p "${TGZ%.tgz}.sigstore.json"                             # fetch the matching bundle
gh attestation verify "$TGZ" \
  -R zama-ai/fhevm \
  --signer-workflow zama-ai/fhevm/.github/workflows/js-sdk-publish.yml \
  --source-ref "refs/tags/v$VER" \
  --bundle "${TGZ%.tgz}.sigstore.json"
```

Exit 0 means GitHub witnessed that this exact `.tgz` on npm was built by that workflow in `zama-ai/fhevm` at that git ref.

## Secondary record: this folder

Reserved for a Git-tracked mirror of historical bundles alongside the Releases API. No committed bundles yet.

## Layout convention (if committed)

```
sdk-attestations/<package-name>/<version>/<package-name>-<version>.sigstore.json
```
