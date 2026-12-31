# Gflix library source

The source of the open-source libraries that Gflix, for iPhone, iPad, Mac and
Apple TV, ships as frameworks of their own, exactly as each Gflix build uses
them. The GNU Lesser General Public License, under which AetherEngine, FFmpeg,
libzvbi and GNU FriBidi are distributed, asks for this source to be available
from a designated place; this repository is that place for Gflix. Each release
here stays available for at least three years after the last Gflix build that
shipped it.

The source files themselves are attached to each release, with their SHA-256
checksums in `SHA256SUMS`.

## Release `aetherengine-7.87.0-ffmpegbuild-4.4.0`

Gflix builds that use AetherEngine 7.87.0. AetherEngine ships as
`AetherEngineDynamic.framework`, made by the `AetherEngineDynamic-gflix`
package. Every archive is the upstream source at the tag or commit named,
unchanged, except where it says otherwise.

| Archive | What it is | Licence | Upstream |
| --- | --- | --- | --- |
| `AetherEngine-7.87.0.tar.xz` | AetherEngine and AetherEngineSMB, tag `7.87.0` (commit `5e6a6ca964baa62ad8131952d6800f842d9d5b8d`), with the line-art scaler's kernels from Anime4K compiled in, a loudness filter derived as libebur128 derives it, film grain ported from dav1d, and an EWA Lanczos scaler written from libplacebo's published method (credited in its source; no libplacebo code). Of its six optional traits, Gflix turns on `TrueHDObjectAudio`, which links LibTrueHD, and `DTSXObjectAudio`; the other four are off | LGPL-3.0 with an App Store exception; Anime4K's kernels and libebur128's filter MIT; dav1d's film grain BSD-2-Clause | https://github.com/superuser404notfound/AetherEngine |
| `AetherEngineDynamic-gflix.tar.xz` | Gflix's package that builds AetherEngine and AetherEngineSMB into `AetherEngineDynamic.framework` and re-exports both, now with those two traits | as AetherEngine | (Gflix) |
| `LibTrueHD-3.3.0-source.tar.xz` | LibTrueHD tag `3.3.0` (commit `311cbeca7fb72cf53abc94721adcdf58ccca3c75`) without its prebuilt library: the C interface and the `build.sh` that builds `TrueHD.xcframework`, linked into `AetherEngineDynamic.framework` | MIT; the crates it compiles in are in its `NOTICE` | https://github.com/superuser404notfound/LibTrueHD |
| `truehdd-33bae165.tar.xz` | The `truehd` crate LibTrueHD compiles in, at the commit its `Cargo.toml` names (`33bae1657ceb25b5fe0347f42c544c3414e2760e`) | Apache-2.0 | https://github.com/superuser404notfound/truehdd |
| `FFmpegBuild-4.4.0-source.tar.xz` | FFmpegBuild tag `4.4.0` (commit `a3f67010553d`) without its prebuilt frameworks: the `build.sh` (SHA-256 `926ce81c…805b`, as the frameworks' `BUILD-INFO.txt` records) and `patches/` that compiled every library | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `ffmpeg-n9.1.tar.xz` | FFmpeg, tag `n9.1` (commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5`) | LGPL-2.1-or-later (configured without `--enable-gpl` or `--enable-version3`) | https://github.com/FFmpeg/FFmpeg |
| `dav1d-1.5.5.tar.xz` | dav1d, tag `1.5.5` (commit `6c7bee685677fd997a431302be4fea8ea4017606`) | BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| `zimg-release-3.0.6.tar.xz` | zimg, tag `release-3.0.6` (commit `f819b14e8f39d1282400b0d9543e8ef73c1b2bbd`), with its test submodule | WTFPL | https://github.com/sekrit-twc/zimg |
| `zvbi-0.2.46.tar.xz` | libzvbi, tag `v0.2.46` (commit `34bb6f660c5c1bacd4a66cc7b22311e4ca3c1ab5`), with the fix for CVE-2026-110654 | LGPL-2.0-or-later, `ure.c` MIT | https://github.com/zapping-vbi/zvbi |

The FFmpeg, dav1d, zimg and libzvbi archives are the same files as in the
release `aetherengine-7.83.1-ffmpegbuild-4.1.4` below, with the same checksums.

### The changes to FFmpeg and libzvbi

FFmpegBuild 4.4.0's `build.sh` fetches FFmpeg `n9.1` and applies these
changes to it, in this order, each a function in `build.sh` and, where it
names one, the patch of that name in `patches/`:
`patch_ffmpeg_yadif_videotoolbox`, `patch_ffmpeg_pgssub`,
`patch_ffmpeg_no_gles`, `patch_ffmpeg_matroska_tts`,
`patch_ffmpeg_mpegts_mpeg1_probe`, `patch_ffmpeg_eac3_dec3`,
`patch_ffmpeg_movenc_fragment_end`, `patch_ffmpeg_dca_x_heights`,
`patch_ffmpeg_av1_delayed_rap`, `patch_ffmpeg_matroska_skip_attachments`,
`patch_ffmpeg_matroska_byte_seek_done`, `patch_ffmpeg_mpegts_dovi_descriptor`,
`patch_ffmpeg_mov_lazy_frag_index`, `patch_ffmpeg_bwdif_videotoolbox`,
`patch_ffmpeg_bwdif_videotoolbox_speed`,
`patch_ffmpeg_bwdif_videotoolbox_luma_pairs`,
`patch_ffmpeg_bwdecomb_videotoolbox`, `patch_ffmpeg_vc1_frame_threads`,
`patch_ffmpeg_ivtc_videotoolbox`, `patch_ffmpeg_ivtc_videotoolbox_speed`,
`patch_ffmpeg_ivtc_videotoolbox_speed2`, `patch_ffmpeg_mlp_parser_resync`,
`patch_ffmpeg_mpegts_section_streams`,
`patch_ffmpeg_bwdif_videotoolbox_strict_still`,
`patch_ffmpeg_vc1_aarch64_overflow`, `patch_ffmpeg_vc1_loop_filter`,
`patch_ffmpeg_ac3dsp_aarch64_lgpl` and `patch_ffmpeg_crc_aarch64_lgpl`; then
`patch_zvbi`, as in every release below. The last two of FFmpeg's are the
licence headers the release below describes. The configure line (`build_one`)
is also recorded, slice by slice, in FFmpegBuild's `BUILD-INFO.txt`. dav1d and
zimg are built unchanged.

Building a replacement is as for the release
`aetherengine-7.44.0-ffmpegbuild-3.9.0` below, with 4.4.0's `build.sh` in place
of 3.9.0's; then rebuild `AetherEngineDynamic.framework` against the result as
`RELINKING-AetherEngine.md` describes. To rebuild LibTrueHD too, run its
`build.sh`, which needs Xcode and Rust.

## Release `aetherengine-7.83.1-ffmpegbuild-4.1.4`

Gflix builds from 17 December 2026 that use AetherEngine 7.83.1. AetherEngine ships as
`AetherEngineDynamic.framework`, made by the `AetherEngineDynamic-gflix`
package. Every archive is the upstream source at the tag named, unchanged,
except where it says otherwise.

| Archive | What it is | Licence | Upstream |
| --- | --- | --- | --- |
| `AetherEngine-7.83.1.tar.xz` | AetherEngine and AetherEngineSMB, tag `7.83.1` (commit `83ca75107dd41c6925bcefb479accccac3ded7d7`), with the line-art scaler's kernels from Anime4K compiled in, a loudness filter derived as libebur128 derives it, and an EWA Lanczos scaler written from libplacebo's published method (credited in its source; no libplacebo code); its five optional traits, among them TrueHD, which would bring in LibTrueHD, are all off in Gflix | LGPL-3.0 with an App Store exception; Anime4K's kernels and libebur128's filter MIT | https://github.com/superuser404notfound/AetherEngine |
| `AetherEngineDynamic-gflix.tar.xz` | Gflix's package that builds AetherEngine and AetherEngineSMB into `AetherEngineDynamic.framework` and re-exports both (unchanged) | as AetherEngine | (Gflix) |
| `FFmpegBuild-4.1.4-source.tar.xz` | FFmpegBuild tag `4.1.4` (commit `1a76a7b839aa`) without its prebuilt frameworks: the `build.sh` (SHA-256 `13323fe2…88c9`, as the frameworks' `BUILD-INFO.txt` records) and `patches/` that compiled every library | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `ffmpeg-n9.1.tar.xz` | FFmpeg, tag `n9.1` (commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5`) | LGPL-2.1-or-later (configured without `--enable-gpl` or `--enable-version3`) | https://github.com/FFmpeg/FFmpeg |
| `dav1d-1.5.5.tar.xz` | dav1d, tag `1.5.5` (commit `6c7bee685677fd997a431302be4fea8ea4017606`) | BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| `zimg-release-3.0.6.tar.xz` | zimg, tag `release-3.0.6` (commit `f819b14e8f39d1282400b0d9543e8ef73c1b2bbd`), with its test submodule | WTFPL | https://github.com/sekrit-twc/zimg |
| `zvbi-0.2.46.tar.xz` | libzvbi, tag `v0.2.46` (commit `34bb6f660c5c1bacd4a66cc7b22311e4ca3c1ab5`), with the fix for CVE-2026-110654 | LGPL-2.0-or-later, `ure.c` MIT | https://github.com/zapping-vbi/zvbi |

FFmpeg is now n9.1 and dav1d 1.5.5; `zimg-release-3.0.6.tar.xz`,
`zvbi-0.2.46.tar.xz` and `AetherEngineDynamic-gflix.tar.xz` are the same
files as in the releases below, with the same checksums.

### The changes to FFmpeg and libzvbi

FFmpegBuild 4.1.4's `build.sh` fetches FFmpeg `n9.1` and applies these
changes to it, in this order, each a function in `build.sh` and, where it
names one, the patch of that name in `patches/`:
`patch_ffmpeg_yadif_videotoolbox`, `patch_ffmpeg_pgssub`,
`patch_ffmpeg_visionos`, `patch_ffmpeg_matroska_tts`,
`patch_ffmpeg_mpegts_mpeg1_probe`, `patch_ffmpeg_eac3_dec3`,
`patch_ffmpeg_movenc_fragment_end`, `patch_ffmpeg_dca_x_heights`,
`patch_ffmpeg_av1_delayed_rap`, `patch_ffmpeg_matroska_skip_attachments`,
`patch_ffmpeg_matroska_byte_seek_done`, `patch_ffmpeg_mpegts_dovi_descriptor`,
`patch_ffmpeg_mov_lazy_frag_index`, `patch_ffmpeg_bwdif_videotoolbox`,
`patch_ffmpeg_bwdif_videotoolbox_speed`, `patch_ffmpeg_bwdecomb_videotoolbox`,
`patch_ffmpeg_vc1_frame_threads`, `patch_ffmpeg_ivtc_videotoolbox`,
`patch_ffmpeg_ivtc_videotoolbox_speed`, `patch_ffmpeg_ac3dsp_aarch64_lgpl`
and `patch_ffmpeg_crc_aarch64_lgpl`; then `patch_zvbi`, as in every release
below. Its FFmpeg configure line (`build_one`) is also recorded, slice by
slice, in FFmpegBuild's `BUILD-INFO.txt`. dav1d and zimg are built unchanged.

The last two are licence headers only. FFmpeg n9.1, like n8.1.3 before it,
compiles three aarch64 files whose headers said GPL-2.0-or-later into an LGPL
build: `libavutil/aarch64/crc.S`, `libavcodec/aarch64/ac3dsp_init_aarch64.c`
and `libavcodec/aarch64/ac3dsp_neon.S`. Their authors relicensed all three to
LGPL-2.1-or-later in December 2026, saying the GPL header had been a mistake:
FFmpeg commits `2f2d6f21eb194ff127344c3b0d038f5069182cfa` (crc.S, also on
release/9.1 as `f808c539ae`) and `6fa44faf5d61db3d4bedbf951adcd70cb7f5d0a4`
(the two ac3dsp files). FFmpegBuild applies exactly those commits
(`patches/crc-aarch64-lgpl-header.patch`,
`patches/ac3dsp-aarch64-lgpl-header.patch`), so the FFmpeg in this release is
LGPL-2.1-or-later throughout. The same three files are in `ffmpeg-n8.1.3.tar.xz`
in the releases below with their old headers; the relicensing covers them as
well.

Building a replacement is as for the release
`aetherengine-7.44.0-ffmpegbuild-3.9.0` below, with 4.1.4's `build.sh` in place
of 3.9.0's; then rebuild `AetherEngineDynamic.framework` against the result as
`RELINKING-AetherEngine.md` describes.

## Release `aetherengine-7.70.0-ffmpegbuild-3.15.0`

Gflix builds from 19 November to 17 December 2026. AetherEngine ships as
`AetherEngineDynamic.framework`, made by the `AetherEngineDynamic-gflix`
package. Every archive is the upstream source at the tag named, unchanged,
except where it says otherwise.

| Archive | What it is | Licence | Upstream |
| --- | --- | --- | --- |
| `AetherEngine-7.70.0.tar.xz` | AetherEngine and AetherEngineSMB, tag `7.70.0` (commit `3cfe848106482150209281c176ed72df5ac2674c`), with the line-art scaler's kernels from Anime4K compiled in and a loudness filter derived as libebur128 derives it; its five optional traits, among them TrueHD, which would bring in LibTrueHD, are all off in Gflix | LGPL-3.0 with an App Store exception; Anime4K's kernels and libebur128's filter MIT | https://github.com/superuser404notfound/AetherEngine |
| `AetherEngineDynamic-gflix.tar.xz` | Gflix's package that builds AetherEngine and AetherEngineSMB into `AetherEngineDynamic.framework` and re-exports both (unchanged) | as AetherEngine | (Gflix) |
| `FFmpegBuild-3.15.0-source.tar.xz` | FFmpegBuild tag `3.15.0` (commit `d445e6daa180`) without its prebuilt frameworks: the `build.sh` (SHA-256 `aa1a43fd…b893`, as the frameworks' `BUILD-INFO.txt` records) and `patches/` that compiled every library | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `ffmpeg-n8.1.3.tar.xz` | FFmpeg, tag `n8.1.3` (commit `1041abdc962f4cc4f394aa8de9dc5236c0c3b9e7`) | LGPL-2.1-or-later (configured without `--enable-gpl` or `--enable-version3`) | https://github.com/FFmpeg/FFmpeg |
| `dav1d-1.5.4.tar.xz` | dav1d, tag `1.5.4` (commit `54706fc6bc0cdecab7e9593974a4039cc038fca7`) | BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| `zimg-release-3.0.6.tar.xz` | zimg, tag `release-3.0.6` (commit `f819b14e8f39d1282400b0d9543e8ef73c1b2bbd`), with its test submodule | WTFPL | https://github.com/sekrit-twc/zimg |
| `zvbi-0.2.46.tar.xz` | libzvbi, tag `v0.2.46` (commit `34bb6f660c5c1bacd4a66cc7b22311e4ca3c1ab5`), with the fix for CVE-2026-110654 | LGPL-2.0-or-later, `ure.c` MIT | https://github.com/zapping-vbi/zvbi |

Only AetherEngine has moved since the release
`aetherengine-7.66.0-ffmpegbuild-3.15.0` below: the other six archives are
the same files, with the same checksums. AetherEngine 7.70.0 still asks for
FFmpegBuild 3.15.0, so the changes to FFmpeg and libzvbi, and how to build a
replacement, are as for that release.

## Release `aetherengine-7.66.0-ffmpegbuild-3.15.0`

Gflix builds from 13 to 19 November 2026. AetherEngine ships as
`AetherEngineDynamic.framework`, made by the `AetherEngineDynamic-gflix`
package. Every archive is the upstream source at the tag named, unchanged,
except where it says otherwise.

| Archive | What it is | Licence | Upstream |
| --- | --- | --- | --- |
| `AetherEngine-7.66.0.tar.xz` | AetherEngine and AetherEngineSMB, tag `7.66.0` (commit `8e74bbb5cfde75287305c535c243c1ef9d96549c`), with the line-art scaler's kernels from Anime4K compiled in and a loudness filter derived as libebur128 derives it; its five optional traits, among them TrueHD, which would bring in LibTrueHD, are all off in Gflix | LGPL-3.0 with an App Store exception; Anime4K's kernels and libebur128's filter MIT | https://github.com/superuser404notfound/AetherEngine |
| `AetherEngineDynamic-gflix.tar.xz` | Gflix's package that builds AetherEngine and AetherEngineSMB into `AetherEngineDynamic.framework` and re-exports both (unchanged) | as AetherEngine | (Gflix) |
| `FFmpegBuild-3.15.0-source.tar.xz` | FFmpegBuild tag `3.15.0` (commit `d445e6daa180`) without its prebuilt frameworks: the `build.sh` (SHA-256 `aa1a43fd…b893`, as the frameworks' `BUILD-INFO.txt` records) and `patches/` that compiled every library | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `ffmpeg-n8.1.3.tar.xz` | FFmpeg, tag `n8.1.3` (commit `1041abdc962f4cc4f394aa8de9dc5236c0c3b9e7`) | LGPL-2.1-or-later (configured without `--enable-gpl` or `--enable-version3`) | https://github.com/FFmpeg/FFmpeg |
| `dav1d-1.5.4.tar.xz` | dav1d, tag `1.5.4` (commit `54706fc6bc0cdecab7e9593974a4039cc038fca7`) | BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| `zimg-release-3.0.6.tar.xz` | zimg, tag `release-3.0.6` (commit `f819b14e8f39d1282400b0d9543e8ef73c1b2bbd`), with its test submodule | WTFPL | https://github.com/sekrit-twc/zimg |
| `zvbi-0.2.46.tar.xz` | libzvbi, tag `v0.2.46` (commit `34bb6f660c5c1bacd4a66cc7b22311e4ca3c1ab5`), with the fix for CVE-2026-110654 | LGPL-2.0-or-later, `ure.c` MIT | https://github.com/zapping-vbi/zvbi |

The changes to FFmpeg and libzvbi, and how to build a replacement, are as for
the release `aetherengine-7.44.0-ffmpegbuild-3.9.0` below, with 3.15.0's
`build.sh` in place of 3.9.0's. After `patch_ffmpeg_dca_x_heights` it applies
three more changes to FFmpeg, each from the patch of the same name in
`patches/`: `patch_ffmpeg_av1_delayed_rap` (`av1-delayed-rap.patch`),
`patch_ffmpeg_matroska_skip_attachments` (`matroska-skip-attachments.patch`)
and `patch_ffmpeg_matroska_byte_seek_done` (`matroska-byte-seek-done.patch`),
then `patch_zvbi`; it builds libzvbi 0.2.46 (tag `v0.2.46`). GNU FriBidi,
which GPlayer ships, has a release of its own beside GPlayer's FFmpeg:
https://github.com/G00380316/ffmpeg-patched, release `fribidi-1.0.16`.

## Release `aetherengine-7.51.0-ffmpegbuild-3.10.2`

Gflix builds from 28 October to 13 November 2026. AetherEngine ships as
`AetherEngineDynamic.framework`, made by the `AetherEngineDynamic-gflix`
package. Every archive is the upstream source at the tag named, unchanged,
except where it says otherwise.

| Archive | What it is | Licence | Upstream |
| --- | --- | --- | --- |
| `AetherEngine-7.51.0.tar.xz` | AetherEngine and AetherEngineSMB, tag `7.51.0` (commit `a877941bd3402d5f531edad0cbe4c9b33eefa856`); its optional TrueHD trait, which would bring in LibTrueHD, is off in Gflix | LGPL-3.0 with an App Store exception | https://github.com/superuser404notfound/AetherEngine |
| `AetherEngineDynamic-gflix.tar.xz` | Gflix's package that builds AetherEngine and AetherEngineSMB into `AetherEngineDynamic.framework` and re-exports both (unchanged) | as AetherEngine | (Gflix) |
| `FFmpegBuild-3.10.1-source.tar.xz` | FFmpegBuild tag `3.10.1` (commit `2c7977df9c3e`) without its prebuilt frameworks: the `build.sh` (SHA-256 `8256ef0a…1861`, as the frameworks' `BUILD-INFO.txt` records) and `patches/` that compiled every library | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `FFmpegBuild-3.10.2-source.tar.xz` | FFmpegBuild tag `3.10.2` (commit `b6b7b386c9d8`), which repackaged 3.10.1's build products, code byte for byte, adding the privacy manifests of AetherLibavformat, AetherLibavutil and AetherLibzvbi | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `ffmpeg-n8.1.3.tar.xz` | FFmpeg, tag `n8.1.3` (commit `1041abdc962f4cc4f394aa8de9dc5236c0c3b9e7`) | LGPL-2.1-or-later (configured without `--enable-gpl` or `--enable-version3`) | https://github.com/FFmpeg/FFmpeg |
| `dav1d-1.5.4.tar.xz` | dav1d, tag `1.5.4` (commit `54706fc6bc0cdecab7e9593974a4039cc038fca7`) | BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| `zimg-release-3.0.6.tar.xz` | zimg, tag `release-3.0.6` (commit `f819b14e8f39d1282400b0d9543e8ef73c1b2bbd`), with its test submodule | WTFPL | https://github.com/sekrit-twc/zimg |
| `zvbi-0.2.46.tar.xz` | libzvbi, tag `v0.2.46` (commit `34bb6f660c5c1bacd4a66cc7b22311e4ca3c1ab5`), with the fix for CVE-2026-110654 | LGPL-2.0-or-later, `ure.c` MIT | https://github.com/zapping-vbi/zvbi |

The changes to FFmpeg and libzvbi, and how to build a replacement, are as for
the release below, with 3.10.1's `build.sh` in place of 3.9.0's: it applies the
same patch functions in the same order, and builds libzvbi 0.2.46. GNU FriBidi,
which GPlayer ships, has a release of its own beside GPlayer's FFmpeg:
https://github.com/G00380316/ffmpeg-patched, release `fribidi-1.0.16`.

## Release `aetherengine-7.44.0-ffmpegbuild-3.9.0`

Gflix 4.4 and the builds after it until 28 October 2026. Every archive is the
upstream source at the tag named, unchanged, except where it says otherwise. From the build after 4.4,
AetherEngine ships as `AetherEngineDynamic.framework`, made by the
`AetherEngineDynamic-gflix` package.

| Archive | What it is | Licence | Upstream |
| --- | --- | --- | --- |
| `AetherEngine-7.44.0.tar.xz` | AetherEngine and AetherEngineSMB, tag `7.44.0` (commit `e5ea8dac56a6962d7f6793fc80b7c84caa61b7af`) | LGPL-3.0 with an App Store exception | https://github.com/superuser404notfound/AetherEngine |
| `AetherEngineDynamic-gflix.tar.xz` | Gflix's package that builds AetherEngine and AetherEngineSMB into `AetherEngineDynamic.framework` and re-exports both | as AetherEngine | (Gflix) |
| `FFmpegBuild-3.9.0-source.tar.xz` | FFmpegBuild tag `3.9.0` (commit `3b398c8f6340`) without its prebuilt frameworks: `build.sh`, which fetches, patches, configures and builds FFmpeg, dav1d, zimg and libzvbi into the `AetherLib*` frameworks, and `patches/` | LGPL-2.1 | https://github.com/superuser404notfound/FFmpegBuild |
| `ffmpeg-n8.1.3.tar.xz` | FFmpeg, tag `n8.1.3` (commit `1041abdc962f4cc4f394aa8de9dc5236c0c3b9e7`) | LGPL-2.1-or-later (configured without `--enable-gpl` or `--enable-version3`) | https://github.com/FFmpeg/FFmpeg |
| `dav1d-1.5.4.tar.xz` | dav1d, tag `1.5.4` (commit `54706fc6bc0cdecab7e9593974a4039cc038fca7`) | BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| `zimg-release-3.0.6.tar.xz` | zimg, tag `release-3.0.6` (commit `f819b14e8f39d1282400b0d9543e8ef73c1b2bbd`), with its test submodule | WTFPL | https://github.com/sekrit-twc/zimg |
| `zvbi-0.2.45.tar.xz` | libzvbi, tag `v0.2.45` (commit `d3a5ee9f2b047bf16cd1ee5ccf6ec05ee75409d0`) | LGPL-2.0-or-later, `ure.c` MIT | https://github.com/zapping-vbi/zvbi |
| `fribidi-1.0.16.tar.xz` | GNU FriBidi 1.0.16, the release archive as published (SHA-256 `1b1cde5b…a5a9ea05c`), used by GPlayer's subtitle renderer | LGPL-2.1-or-later | https://github.com/fribidi/fribidi |

### The changes to FFmpeg and libzvbi

FFmpegBuild changes FFmpeg and libzvbi before building them, and the changes
are code in its `build.sh`, applied in this order after the sources are fetched:
`patch_ffmpeg`, `patch_ffmpeg_pgssub`, `patch_ffmpeg_visionos`,
`patch_ffmpeg_matroska_tts`, `patch_ffmpeg_vc1_parser`, `patch_ffmpeg_dav1_tag`,
`patch_ffmpeg_mpegts_mpeg1_probe`, `patch_ffmpeg_eac3_dec3`,
`patch_ffmpeg_movenc_fragment_end`, `patch_ffmpeg_dca_x_heights` (which applies
`patches/dca-xll-x-heights.patch`), then `patch_zvbi`, which leaves libzvbi's
three GPL-2 files out of the library and stands LGPL stubs in for the two entry
points they provided. FFmpegBuild's `README.md` explains each change, and
`LICENSES/README.md` its licences. dav1d and zimg are built unchanged.

The FFmpeg configure line is in `build.sh` (`build_one`) and is also recorded
in each built library: `avcodec_configuration()` returns it.

### Building a replacement

`build.sh` in `FFmpegBuild-3.9.0-source.tar.xz` builds all nine frameworks for
every Apple platform: `./build.sh`. It fetches the four sources above itself, at
the same tags, as git clones in its `build/` folder (`ffmpeg-src`, `dav1d-src`,
`zimg-src`, `zvbi-src`); the archives here are those trees, kept here so they stay
available. To build from them instead, unpack each into its folder there and
make it a git repository at the tag `build.sh` names (`git init`, commit, then
`git tag n8.1.3`, `1.5.4`, `release-3.0.6` or `v0.2.45`): `build.sh` re-fetches a
folder whose tag it can't read.

The frameworks keep the install names Gflix loads them by
(`@rpath/AetherLibavcodec.framework/AetherLibavcodec` and the rest, and on a Mac
`@rpath/AetherLibavcodec.framework/Versions/A/AetherLibavcodec`), so one you
build can replace the one in `Gflix.app/Frameworks` (on a Mac,
`Gflix.app/Contents/Frameworks`).

AetherEngine is replaced by building `AetherEngineDynamic.framework` from
`AetherEngineDynamic-gflix.tar.xz` against your AetherEngine; Gflix's
instructions are in `RELINKING-AetherEngine.md` here.

GPlayer's own FFmpeg, and the scripts that build replacements for it and for
FriBidi, are at https://github.com/G00380316/ffmpeg-patched.

## Contact

Questions about this source, or a request for it on a physical medium: the
Gflix Discord server (https://discord.gg/RdCgFVNHF4), or the contact address on
https://gflixhub.app.
