# Building a release

Releases are built only by hand, by whoever bumps a Dawn pin in a package that consumes this repository.

Actions → **build** → Run workflow, with:

- `dawn_tag` — the google/dawn release tag, e.g. `v20261002.154047`;
- `dawn_commit` — the full Dawn commit of that release;
- `sha256` — the SHA-256 of `dawn-apple-<commit>.xcframework.tar.gz`, as the consumer's pin records it;
- `n` — the release number for this commit; the release is tagged `dawn-<short commit>.<n>`.

The run fails and publishes nothing when the archive's SHA-256 differs from the input, or when the release tag
already exists. On success it publishes the release and commits its entry to `manifest.json`. The `catalyst` input
is refused until a Mac Catalyst slice is built here.
