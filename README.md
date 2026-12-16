# dawn-prebuilt

**Dawn's Apple XCFramework, as a zip Swift Package Manager can fetch by URL.**
Google's own build, byte for byte, repackaged and published with its SwiftPM checksum.

<p align="center">
  <a href="#use-it">Use it</a> ·
  <a href="#what-a-release-holds">What a release holds</a> ·
  <a href="https://github.com/entelekheia-ai/dawn-prebuilt/releases">Releases</a> ·
  <a href="https://dawn.googlesource.com/dawn">Dawn</a>
</p>

```swift
.binaryTarget(
    name: "Dawn",
    url: "https://github.com/entelekheia-ai/dawn-prebuilt/releases/download/dawn-b1236a9.1/Dawn.xcframework.zip",
    checksum: "<the release's checksum, from its manifest.json>"
)
```

## Why

google/dawn publishes an Apple XCFramework with each release, as a `.tar.gz`. SwiftPM takes a remote binary
target only as a `.zip`, so a Swift package that links Dawn either asks every consumer to run a download script
first or cannot be added by URL at all. This repository removes that step. It builds nothing from source and
changes nothing in Google's framework: it checks the upstream archive's SHA-256, renames the framework
`Dawn.xcframework`, zips it, and publishes the zip with the checksum SwiftPM needs.

## Use it

Add the binary target above to your `Package.swift`, with the URL and checksum of the release you want; each
release's `manifest.json` carries both. The zip holds the library only. Dawn's C header, `webgpu.h`, comes from
google/dawn's `dawn-headers-<commit>.tar.gz` of the same Dawn release; vendor it beside the module map that imports it.

The slices are google/dawn's: `ios-arm64`, `ios-arm64_x86_64-simulator` and `macos-arm64_x86_64`. A release built
with `catalyst` adds `ios-arm64_x86_64-maccatalyst`, built here from Dawn's source at the same commit; `dawn-b1236a9.2`
is the first.

## What a release holds

A release is tagged `dawn-<short commit>.<n>` and carries three files:

- `Dawn.xcframework.zip` — google/dawn's XCFramework, unchanged, at the zip's root.
- `manifest.json` — the google/dawn tag, commit and archive it came from, that archive's SHA-256, the slices, and
  the zip's SwiftPM checksum. The repository's own `manifest.json` lists every release.
- `LICENSE` — Dawn's licence.

To trace a zip to Google's bytes without trusting this repository, download the upstream archive its manifest
names, check the SHA-256, and compare the two XCFrameworks.

A release is never rebuilt. The checksum is of the zip's bytes, and a second zip of the same framework differs in
its timestamps, so it would break every package pinned to the first.

## Acknowledgements

- [Dawn](https://dawn.googlesource.com/dawn), by the Dawn and Tint authors (BSD-3-Clause): every byte of Google's
  slices is theirs, and the Mac Catalyst slice follows the recipe of google/dawn's own CI — the `mobile-apple` job of
  [`.github/workflows/ci.yml`](https://github.com/google/dawn/blob/b1236a9bb4a47f1262bc3acb253bb1c2181e90dd/.github/workflows/ci.yml)
  and its pinned [`ios-cmake`](https://github.com/leetal/ios-cmake) toolchain.
- [react-native-skia](https://github.com/Shopify/react-native-skia), by Shopify (MIT): `patches/metal-platforms.patch`,
  which lets Dawn's Metal backend build for Mac Catalyst, is theirs, taken unchanged from
  [`packages/skia/scripts/dawn-patches/metal-platforms.patch`](https://github.com/Shopify/react-native-skia/blob/7b38b7d5bd50abc4eb5cf941291acd0612a29db4/packages/skia/scripts/dawn-patches/metal-platforms.patch)
  at commit `7b38b7d`, with its own header kept; its licence is [`patches/LICENSE-react-native-skia`](patches/LICENSE-react-native-skia).

## License

Dawn is BSD-3-Clause; its [`LICENSE`](LICENSE) is here and in every release. Building a release:
[`CONTRIBUTING.md`](CONTRIBUTING.md).
