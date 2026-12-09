# sdk-attestations/

Sigstore build-provenance bundles for `@fhevm/*` SDK package releases.

## Primary distribution: GitHub Releases

The publish workflows in `zama-ai/fhevm` upload the bundle for each release as a release asset on this repo. The release **tag** matches the tarball basename, so both the release URL and the asset name are predictable from the npm package name + version.

| Package          | Publish workflow                                     | Tarball / release tag       |
| ---------------- | ---------------------------------------------------- | --------------------------- |
| `@fhevm/sdk`     | `.github/workflows/js-sdk-publish.yml`               | `fhevm-sdk-X.Y.Z[-A]`       |
| `@fhevm/solidity`| `.github/workflows/library-solidity-publish.yml`     | `fhevm-solidity-X.Y.Z[-A]`  |

More SDK publish workflows will adopt the same pattern.

### Consumer verification

Substitute the package you want to verify. The `--signer-workflow` flag must match the publish workflow listed in the table above.

```bash
# @fhevm/sdk
PKG=@fhevm/sdk VER=X.Y.Z                                     # replace with real package and version
WORKFLOW=zama-ai/fhevm/.github/workflows/js-sdk-publish.yml

# @fhevm/solidity
# PKG=@fhevm/solidity VER=X.Y.Z
# WORKFLOW=zama-ai/fhevm/.github/workflows/library-solidity-publish.yml

TGZ=$(npm pack "$PKG@$VER" | tail -n1)                       # pull the .tgz from npm
gh release download "${TGZ%.tgz}" \
  -R zama-ai/zama-protocol \
  -p "${TGZ%.tgz}.sigstore.json"                             # fetch the matching bundle
gh attestation verify "$TGZ" \
  -R zama-ai/fhevm \
  --signer-workflow "$WORKFLOW" \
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
