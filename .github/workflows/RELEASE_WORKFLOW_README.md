This workflow (release_linux.yml) was added by cloning.sh - it does not exist
upstream. It builds a Muffintime Linux release from a pushed `vX.Y.Z` tag
using the same public Docker builder image referenced in docs/builds/LINUX.md,
then attaches a SHA256SUMS.txt hashsum file to the GitHub Release so
downloads can be verified with e.g. `sha256sum -c SHA256SUMS.txt`.

To cut a release: `git tag v1.0.0 && git push origin v1.0.0`.

Android/iOS/macOS/Windows release builds are NOT automated here - upstream
builds those on private infrastructure with signing keys and store
credentials this script has no access to.
