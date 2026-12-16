# dawn-prebuilt

[Dawn](https://dawn.googlesource.com/dawn)'s Apple XCFramework, repackaged as the `.zip` a Swift Package Manager
binary target can fetch by URL. google/dawn publishes it as a `.tar.gz`, which SwiftPM refuses.

This repository holds no Dawn source and is not a fork. It holds one workflow, `manifest.json`, this README and
Dawn's `LICENSE` (BSD-3-Clause), which every release also carries.

## What a release is

A release is tagged `dawn-<short commit>.<n>` and carries three assets:

- `Dawn.xcframework.zip` — google/dawn's XCFramework, unchanged, renamed `Dawn.xcframework`, at the zip's root.
- `manifest.json` — the google/dawn tag, commit and archive name it came from, that archive's SHA-256, the slices,
  and the zip's SwiftPM checksum.
- `LICENSE` — Dawn's licence.

The repository's own `manifest.json` lists every release. To trace a zip back to Google's bytes without trusting
this repository, download the upstream archive the entry names, check its SHA-256, and compare its XCFramework with
the zip's.

A release is never rebuilt: the checksum is of the zip's bytes, and a second zip of the same XCFramework differs in
timestamps. A new build of the same commit takes the next `<n>`.

## Using it

```swift
.binaryTarget(
    name: "Dawn",
    url: "https://github.com/entelekheia-ai/dawn-prebuilt/releases/download/dawn-b1236a9.1/Dawn.xcframework.zip",
    checksum: "<the release's checksum>"
)
```

The XCFramework carries the library only; Dawn's `webgpu.h` comes from google/dawn's `dawn-headers-<commit>.tar.gz`
of the same release.

## Building a release

Actions → **build** → Run workflow, with the google/dawn release tag, the full commit, the SHA-256 of
`dawn-apple-<commit>.xcframework.tar.gz` as the consumer's pin records it, and `n`. The run fails and publishes
nothing when the archive's SHA-256 differs. The `catalyst` input is refused until a Mac Catalyst slice is built here.
