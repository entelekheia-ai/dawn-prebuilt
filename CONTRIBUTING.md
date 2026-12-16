# Building a release

Releases are built only by hand, by whoever bumps a Dawn pin in a package that consumes this repository.

Actions → **build** → Run workflow, with:

- `dawn_tag` — the google/dawn release tag, e.g. `v20261002.154047`;
- `dawn_commit` — the full Dawn commit of that release;
- `sha256` — the SHA-256 of `dawn-apple-<commit>.xcframework.tar.gz`, as the consumer's pin records it;
- `n` — the release number for this commit; the release is tagged `dawn-<short commit>.<n>`.

The run fails and publishes nothing when the archive's SHA-256 differs from the input, or when the release tag
already exists. On success it publishes the release and commits its entry to `manifest.json`.

With `catalyst` set, the run also builds a Mac Catalyst slice (arm64 and x86_64) from Dawn's source at the commit, as
google/dawn's own `ci.yml` builds its Apple slices — the same `ios-cmake` toolchain pin and flags, with
`PLATFORM=MAC_CATALYST_UNIVERSAL` — after applying `patches/metal-platforms.patch` (from Shopify/react-native-skia,
MIT), which guards Dawn's iOS-only Metal feature-set checks on Catalyst. The four slices are joined with
`xcodebuild -create-xcframework`; Google's three are the libraries of its archive, unchanged. Expect 40 minutes or more.
