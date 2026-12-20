# VLC 3.0.24 for Ubuntu (x86_64) — Intel GPU acceleration (VA-API) + HDR tone mapping

Unofficial prebuilt package of **VLC media player 3.0.24** (the latest 3.x release),
compiled from the official VideoLAN source tarball with **Intel GPU hardware-accelerated
decoding (VA-API / VDPAU)** and **HDR → SDR tone mapping** enabled.

Two target releases are provided from the same source tree:

| Ubuntu / Mint | Package | Release |
|---|---|---|
| **Ubuntu 26.04 Resolute / Linux Mint 27** | `vlc_3.0.24-4_amd64.deb` | latest (this release) |
| Ubuntu 24.04 Noble / Linux Mint 22.x | `vlc_3.0.24-3_amd64.deb` | older release |

> **Disclaimer**: This is an unofficial build. It is not affiliated with, endorsed by,
> or connected to VideoLAN. "VLC" and the VLC cone logo are trademarks of VideoLAN.
> The source code is published by VideoLAN under the GNU GPL — see
> [License](#license) below.

## Release assets (v3.0.24-4)

| File | Purpose |
|---|---|
| `vlc_3.0.24-4_amd64.deb` | Built package for **Ubuntu 26.04 / Mint 27** (installs to `/usr/local`, dpkg-managed) |
| `vlc-3.0.24.tar.xz` | Official VideoLAN source tarball (GPL source for this binary, sha256 verified) |
| `SHA256SUMS` | Checksums for both files |

The previous release `v3.0.24-3` (same features, built for Ubuntu 24.04 / Mint 22.x)
remains available under Releases.

See [VERIFICATION.md](VERIFICATION.md) for the hardware-decoding and HDR test logs.

## Features

- VLC **3.0.24** (2026 release, latest of the 3.x series), `--prefix=/usr/local`
- `./configure --prefix=/usr/local --enable-libva --enable-vdpau --enable-libplacebo`
- **380 plugin modules**, full Qt GUI, 100+ languages
- Hardware decoding verified on Intel Arrow Lake-P iGPU with the Intel iHD VA-API driver
- Ships as a single dpkg package with a computed `Depends` list (ldd-derived runtime
  libraries + `libc6`)
- **HDR tone mapping (v3.0.24-3 and later)**: built with `--enable-libplacebo` against a
  locally built **libplacebo 5.264.1** (VLC 3.x requires `libplacebo < 6`; Ubuntu 24.04
  ships only 6.x and Ubuntu 26.04 ships only newer releases, which is why no distro build
  has this), plus one 4-line upstream build fix
  ([`patches/0001-glconv-libplacebo-cflags.patch`](patches/0001-glconv-libplacebo-cflags.patch)).
  The matching runtime library `libplacebo.so.264` is bundled in `/usr/local/lib` (LGPL,
  source pointer in [License](#license)). See [HDR tone mapping](#hdr-tone-mapping).
- **v3.0.24-4 — Ubuntu 26.04 Resolute / Mint 27 build**: rebuilt against resolute
  libraries (FFmpeg 8 / `libavcodec-extra62`, Qt 5.15, libva 2.24 + iHD 26.4.3 from the
  kobuk Intel graphics PPA); `Depends` recomputed from the resolute ELF requirements.
  Same versioned `Provides` (`libvlc5`, `libvlccore9`, `vlc-plugin-base`,
  `vlc-plugin-video-output`) and complete `Conflicts`/`Replaces` for Ubuntu's VLC package
  set.
- **v3.0.24-2 packaging fixes**: versioned `Provides` for
  `libvlc5` / `libvlccore9` / `vlc-plugin-base` / `vlc-plugin-video-output` — without them,
  installing *any* third-party package with `Depends: libvlc5` makes apt plan the removal of
  this package; plus `Installed-Size`, an explicit `libc6 (>= 2.38)`, and `Conflicts` extended
  to the whole Ubuntu plugin family (`jack`/`pipewire`/`bittorrent`/`fluidsynth`/`svg`)

## Hardware acceleration (verified)

Decoding H.264/HEVC/AV1 etc. on Intel Gen graphics via VA-API. Actual log excerpt
from playing a video with default settings:

```
avcodec decoder debug: available hardware decoder output format 44 (vaapi)
main generic debug: using hw decoder module "vaapi"
[AVHWDeviceContext] VAAPI driver: Intel iHD driver for Intel(R) Gen Graphics - 26.4.3 ().
avcodec decoder: Using Intel iHD driver for Intel(R) Gen Graphics - 26.4.3 () for hardware decoding
```

Requirements: an Intel VA-API driver (`intel-media-va-driver-non-free` for Gen8+,
recommended) and a render node (`/dev/dri/renderD128`). The package `Recommends`
both `intel-media-va-driver-non-free` and `vainfo`.

Check your system with:

```bash
vainfo            # should list your driver + supported profiles
vlc -vvv --intf dummy --vout dummy --avcodec-hw=vaapi some.mp4 --run-time 4 vlc://quit \
  | grep "for hardware decoding"
```

## HDR tone mapping

VLC 3.x can tone-map HDR (BT.2020/PQ, HDR10) down to an SDR display through libplacebo,
but the feature only exists in builds compiled against **libplacebo 5.x**: the configure
script demands `libplacebo >= 0.2.1 libplacebo < 6`, while Ubuntu only ships newer
libplacebo releases, so distribution builds (including Ubuntu's own VLC) ship without it.
This build therefore compiles libplacebo **v5.264.1** from source and links VLC
against it; the runtime `libplacebo.so.264` and its `LICENSE` ship inside the package
under `/usr/local/lib` + `/usr/local/share/doc/libplacebo/`.

Upstream also has a latent build bug that only manifests when libplacebo is enabled:
four GL-converter plugin targets (`glconv_vaapi_wl/x11/drm`, `glconv_vdpau`) omit
`$(OPENGL_COMMONCLFAGS)` (which carries `$(LIBPLACEBO_CFLAGS)`) from their per-target
`CFLAGS`, so they fail to compile on `converter.h`'s `#include <libplacebo/config.h>`.
No distro build enables libplacebo, so nobody ever hit it. The 4-line fix is shipped as
[`patches/0001-glconv-libplacebo-cflags.patch`](patches/0001-glconv-libplacebo-cflags.patch)
(applied to the generated `modules/Makefile.in`).

By default VLC does not tone-map. The `target-prim` and `target-trc` options (display
primaries and transfer function) default to *Unknown*, which makes the color pipeline an
identity transform: PQ frames reach the display unchanged, which is the washed-out HDR
look people complain about. Tell VLC what your display is:

```bash
# SDR display (typical): map BT.2020/PQ → BT.709/sRGB with the default Hable curve
vlc --target-prim=3 --target-trc=2 video.mkv
```

Or make it permanent: add `target-prim=3` and `target-trc=2` to `~/.config/vlc/vlcrc`
(or set them in *Tools → Preferences → Show settings: All → Video*). Related knobs:
`--tone-mapping` (Hable/Mobius/Reinhard/Gamma-Power/Linear/Hard-clip), `--tone-mapping-param`,
`--dither-algo`, `--dither-depth`. On a real HDR display keep the Unknown defaults
(pass-through) instead.

Verified on Intel Arrow Lake-P (Linux Mint 27, Ubuntu 26.04 base, iHD 26.4.3) with a
real 4K HEVC Main 10 HDR10 file (`smpte2084` / `bt2020nc` / `bt2020`): VA-API hardware
decoding active and tone mapping to SDR with `--target-prim=3 --target-trc=2`. The earlier
v3.0.24-3 verification on Ubuntu 24.04 also includes a synthetic 720p HDR10 A/B test
(497,634 of 595,200 sampled pixels changed vs pass-through, mean luminance 0.150 → 0.537).

## Install

**Ubuntu 26.04 / Linux Mint 27:**

```bash
sha256sum -c SHA256SUMS
sudo apt install ./vlc_3.0.24-4_amd64.deb
```

**Ubuntu 24.04 / Linux Mint 22.x:** use `vlc_3.0.24-3_amd64.deb` from the v3.0.24-3 release.

**Replacing Ubuntu's packaged VLC?** Ubuntu's `vlc` package set conflicts with
this build; the package `Conflicts`/`Replaces` the whole set, so the single command above
removes the old player and installs this one. The versioned `Provides` (added in
v3.0.24-2) satisfy anything that `Depends: libvlc5` / `vlc-plugin-base` — including
Ubuntu's `phonon4qt5-backend-vlc` used by `okular` and other KDE apps, which therefore
stays installable without extra steps. Afterwards `vlc` resolves to
`/usr/local/bin/vlc`, and the desktop menu entry points to it as well.

Uninstall like any normal package:

```bash
sudo apt remove vlc
```

## Building from source

The build is fully containerized — no dev packages on the host, no root needed for
compiling. See [`build/`](build/) for the scripts used (paths parameterized for portability):

1. [`build/Dockerfile`](build/Dockerfile) — Ubuntu 24.04 + full VLC build dependencies
   (`apt-get build-dep vlc` + `libva-dev`/`vainfo`/`ffmpeg`), parameterized mirror
2. [`build/Dockerfile.resolute`](build/Dockerfile.resolute) — Ubuntu 26.04 + the same build
   dependencies (SJTU mirror + kobuk Intel graphics PPA for resolute)
3. [`build/build-libplacebo.sh`](build/build-libplacebo.sh) — builds libplacebo 5.264.1
   into `/build/deps` (needed because VLC 3.x rejects libplacebo >= 6)
4. [`build/build.sh`](build/build.sh) — `./configure --enable-libva --enable-vdpau && make -j$(nproc)`
   and a `DESTDIR` staging install (build provenance anonymized via
   `VLC_COMPILE_HOST`/`VLC_COMPILE_BY`)
5. [`build/make-deb.sh`](build/make-deb.sh) — packages the staging tree, computes `Depends` from the real
   shared-library requirements of every shipped ELF, adds `Conflicts`/`Replaces` for
   Ubuntu's `vlc*` packages (`VLC_VER` selects the package version, default `3.0.24-4`)
6. [`build/verify.sh`](build/verify.sh) — installs the staging tree in the container, plays a generated
   H.264 clip through `/dev/dri` and asserts the hardware-decoding log line

The HDR build is automatic: once [`build/build-libplacebo.sh`](build/build-libplacebo.sh)
has populated `/build/deps`, `build.sh` picks it up by itself (adds `PKG_CONFIG_PATH`,
applies the patch above when needed, passes `--enable-libplacebo`) and bundles
`libplacebo.so.264` plus its license into the staging tree.

**Ubuntu 26.04 (resolute) build** (the one used for v3.0.24-4):

```bash
docker build --network host -t vlc-builder-resolute -f build/Dockerfile.resolute build/
tar xf vlc-3.0.24.tar.xz          # source tree next to build/
tar xf libplacebo.tar.gz          # libplacebo-5.264.1/ next to build/
docker run --rm --network host -u "$(id -u):$(id -g)" -v "$PWD":/build -w /build \
  vlc-builder-resolute bash /build/build/build-libplacebo.sh
docker run --rm --network host -u "$(id -u):$(id -g)" -v "$PWD":/build -w /build \
  vlc-builder-resolute bash /build/build/build.sh
VLC_BUILD_DIR="$PWD" bash build/make-deb.sh   # -> vlc_3.0.24-4_amd64.deb
```

For Ubuntu 24.04 (noble) builds, use `build/Dockerfile` (or `Dockerfile.ustc-ipv6`) and
pass `VLC_VER=3.0.24-3` to `make-deb.sh`:

```bash
docker build -t vlc-builder build/
docker run --rm -v "$PWD":/build -w /build vlc-builder bash /build/build/build-libplacebo.sh
docker run --rm -v "$PWD":/build -w /build vlc-builder bash /build/build/build.sh
VLC_VER=3.0.24-3 VLC_BUILD_DIR="$PWD" bash build/make-deb.sh
```

Path conventions: `build.sh` / `verify.sh` run *inside* the container where the build
directory is mounted at `/build` (the source tree must be extracted as `/build/vlc-3.0.24`);
`make-deb.sh` runs on the host and uses `VLC_BUILD_DIR` (defaults to the repository/build
directory).

Notes from our own build environment (kept for reproducibility):

- `build/Dockerfile.ustc-ipv6` — the exact Dockerfile used for the v3.0.24-3 release: it
  pulls packages from the **USTC IPv6 mirror** (`https://ipv6.mirrors.ustc.edu.cn/ubuntu`)
  and the **kobuk Intel graphics PPA** (libva 2.24 + iHD driver 26.3.5, not mirrored
  by USTC). The base image lacks `ca-certificates`, so the host CA bundle is copied in
  for the HTTPS mirror.
- `build/Dockerfile.resolute` — the Dockerfile used for v3.0.24-4: Ubuntu 26.04 base,
  SJTU mirror over HTTP, and the same kobuk PPA switched to the `resolute` suite
  (libva 2.24.1 + iHD 26.4.3). `ca-certificates` is installed first over HTTP so the
  HTTPS PPA can be fetched afterwards.
- The source tarball was fetched from the USTC `videolan-ftp` mirror and checked
  against the official sha256 published by VideoLAN.

## License

VLC is distributed under the terms of the **GNU General Public License, version 2**
(some parts LGPLv2.1).

- Corresponding source: `vlc-3.0.24.tar.xz` attached to this release — the exact,
  unmodified upstream tarball (sha256: `e7cab503d1d7d5849b89d2cf0e1ee60d0ef6d012407791b644b9cfc0cc225fdf`,
  as published by VideoLAN at `https://download.videolan.org/pub/videolan/vlc/3.0.24/`).
- From v3.0.24-3 the build applies one 4-line patch to the generated
  `modules/Makefile.in` (see the [HDR tone mapping](#hdr-tone-mapping) section).
  The exact patch ships in this repository as
  [`patches/0001-glconv-libplacebo-cflags.patch`](patches/0001-glconv-libplacebo-cflags.patch);
  the tarball plus that patch is the full build input.
- The package also bundles **libplacebo 5.264.1** (LGPL-2.1-or-later) as
  `/usr/local/lib/libplacebo.so.264`, with its license text installed at
  `/usr/local/share/doc/libplacebo/LICENSE`. Source:
  <https://github.com/haasn/libplacebo>, tag `v5.264.1` (the fetched tarball we used has
  sha256 `1e8be260e104c0be061305e3c0f2099c79776528889d426c497da153e85f8b5c`).
- Build scripts in this repository are provided under GPLv2 as well.
