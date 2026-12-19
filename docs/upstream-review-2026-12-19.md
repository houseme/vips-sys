# libvips upstream and binding review

## Stable pin

Both repositories were pulled on `main`. This update pins **8.19.0** at
`137905684a6826c2a52430a5e513f87f52c524a6` instead of RC4. GitHub lists 8.19.0 as
the latest stable release, published November 30, 2026.
[Release](https://github.com/libvips/libvips/releases/tag/v8.19.0)

The release comparison has two commits. The RAW loader now defaults to 16-bit
output and the other commit sets the release date. The public headers have no
changes, and generating the bindings against the stable installation reproduced
the checked-in 1,181 declarations exactly. There are no new public C entry
points or constants in this comparison. The existing `bitdepth` argument still
accepts 8 and 16.
[Release comparison](https://github.com/libvips/libvips/compare/v8.19.0-rc4...v8.19.0)
[RAW default change](https://github.com/libvips/libvips/pull/5357)

Version 0.5.1 prepares this update in Git. The native CLI and libraries report
8.19.0 for both RC4 and the final tag. The dependency revision and pinned CI
identify the exact source build.

## Merged PRs and next native update

At review time, master was `80c58d14847cea727f2cd63389224f331a22a48a`, 25 commits
ahead of the stable tag. Its header changes add an internal CICP predicate.
Public headers introduce no additional callable API. The JXL `profile` change
uses an existing saver entry point. The stable tag is used for this update.
[Master comparison](https://github.com/libvips/libvips/compare/v8.19.0...80c58d14847cea727f2cd63389224f331a22a48a)

Priority for the next stable update is to validate the CICP transfer LUT,
unspecified-CICP ICC fallback, corrected point-of-interest coordinate scaling,
APNG page handling, and min/max early exit with identical fixtures and native
build options. The transfer LUT and early exit can improve specific workloads.
This sync keeps those changes on the tracked development side until a release
contains them.
[Transfer LUT](https://github.com/libvips/libvips/pull/5371)
[ICC fallback](https://github.com/libvips/libvips/pull/5397)
[PNG pages](https://github.com/libvips/libvips/pull/5382)
[Extrema](https://github.com/libvips/libvips/pull/5399)

The GitHub merged-PR search from November 28 returned 32 entries.
Membership comes from the pinned comparison commits and the RC4 history.

| PR | Change | Availability |
| --- | --- | --- |
| [#5399](https://github.com/libvips/libvips/pull/5399) | min/max: improve early exit handling | After 8.19.0 on master |
| [#5397](https://github.com/libvips/libvips/pull/5397) | thumbnail: prefer ICC for unspecified CICP | After 8.19.0 on master |
| [#5396](https://github.com/libvips/libvips/pull/5396) | sink: ensure stop signal is propagated | After 8.19.0 on master |
| [#5395](https://github.com/libvips/libvips/pull/5395) | fuzz: disable operation cache and ensure errors are cleared | After 8.19.0 on master |
| [#5394](https://github.com/libvips/libvips/pull/5394) | cast: fix cast down from high uint values | After 8.19.0 on master |
| [#5393](https://github.com/libvips/libvips/pull/5393) | OSS-Fuzz: update after libvips/seed-corpora#3 | After 8.19.0 on master |
| [#5390](https://github.com/libvips/libvips/pull/5390) | draw: replace in-memory check with `g_assert()` | After 8.19.0 on master |
| [#5389](https://github.com/libvips/libvips/pull/5389) | jxlsave: support @profile arg | After 8.19.0 on master |
| [#5388](https://github.com/libvips/libvips/pull/5388) | draw_mask: add wio call | After 8.19.0 on master |
| [#5385](https://github.com/libvips/libvips/pull/5385) | CICP2scRGB: ignore UNSPECIFIED tags | After 8.19.0 on master |
| [#5382](https://github.com/libvips/libvips/pull/5382) | pngload: fix page handling | After 8.19.0 on master |
| [#5379](https://github.com/libvips/libvips/pull/5379) | dzsave: set extraFormats for non-default suffix | After 8.19.0 on master |
| [#5374](https://github.com/libvips/libvips/pull/5374) | OSS-Fuzz: add workaround for google/oss-fuzz#16760 | After 8.19.0 on master |
| [#5373](https://github.com/libvips/libvips/pull/5373) | Silence a clang warning | After 8.19.0 on master |
| [#5371](https://github.com/libvips/libvips/pull/5371) | scRGB2CICP: use a LUT for the transfers | After 8.19.0 on master |
| [#5370](https://github.com/libvips/libvips/pull/5370) | Docs: revise introduction to draw operations | After 8.19.0 on master |
| [#5369](https://github.com/libvips/libvips/pull/5369) | meson: make generated marshal code reproducible | After 8.19.0 on master |
| [#5368](https://github.com/libvips/libvips/pull/5368) | Ensure 128-bit vectors for RVV/SVE with Highway < 1.1.0 | After 8.19.0 on master |
| [#5364](https://github.com/libvips/libvips/pull/5364) | svgload: unpremultiply high bitdepth output before linearizing | After 8.19.0 on master |
| [#5363](https://github.com/libvips/libvips/pull/5363) | composite: blend separable PDF modes on unpremultiplied colours | After 8.19.0 on master |
| [#5362](https://github.com/libvips/libvips/pull/5362) | composite: guard clip_color against greys in non-separable modes | After 8.19.0 on master |
| [#5361](https://github.com/libvips/libvips/pull/5361) | getpoint: unpack to decoded size | After 8.19.0 on master |
| [#5360](https://github.com/libvips/libvips/pull/5360) | expand dev checklist | After 8.19.0 on master |
| [#5359](https://github.com/libvips/libvips/pull/5359) | Update contributing guidelines for the next release cycle | After 8.19.0 on master |
| [#5358](https://github.com/libvips/libvips/pull/5358) | Prefer use of `API/current` links in news posts | Docs or release notes |
| [#5357](https://github.com/libvips/libvips/pull/5357) | dcrawload: default to 16 bit | In 8.19.0 |
| [#5356](https://github.com/libvips/libvips/pull/5356) | Update docs for 8.19 | Docs or release notes |
| [#5354](https://github.com/libvips/libvips/pull/5354) | uhdrload: read the base image sequentially and with fail_on | Already in RC4 |
| [#5352](https://github.com/libvips/libvips/pull/5352) | dcrawload: don't fail when a preview can't be unpacked | Already in RC4 |
| [#5351](https://github.com/libvips/libvips/pull/5351) | uhdrsave: apply keep to a gainmap image | Already in RC4 |
| [#5350](https://github.com/libvips/libvips/pull/5350) | UHDR2scRGB: apply RGB gainmaps in the base or gainmap gamut | Already in RC4 |
| [#5287](https://github.com/libvips/libvips/pull/5287) | libvips 8.19 release notes | Docs or release notes |

## Verification

Native 8.19.0 was built with deprecated APIs enabled, keeping the legacy
symbols in the reference build. Bindgen, linked tests, Clippy, stub tests,
the vendored static archive, rustdoc, formatting and workflow lint passed
locally. The wrapper has separate native tests for RAW depth and QOI.
