# Hardware-acceleration verification (excerpt)

Environment: Ubuntu 24.04 (Linux Mint 22.3), Intel Arrow Lake-P integrated GPU,
Intel iHD VA-API driver 26.3.5, `/dev/dri/renderD128`.

## 1. VA-API stack

```
$ vainfo
libva info: VA-API version 1.24.0
libva info: Trying to open /usr/lib/x86_64-linux-gnu/dri/iHD_drv_video.so
libva info: Found init function __vaDriverInit_1_24
libva info: va_openDriver() returns 0
vainfo: VA-API version: 1.24 (libva 2.23.0)
vainfo: Driver version: Intel iHD driver for Intel(R) Gen Graphics - 26.3.5 ()
vainfo: Supported profile and entrypoints
      VAProfileH264Main               : VAEntrypointVLD
      VAProfileH264High               : VAEntrypointVLD
      VAProfileHEVCMain                : VAEntrypointVLD
      VAProfileHEVCMain10              : VAEntrypointVLD
```

## 2. VLC 3.0.24 with explicit `--avcodec-hw=vaapi` (headless, dummy vout)

```
avcodec decoder debug: available hardware decoder output format 44 (vaapi)
avcodec decoder debug: trying format vaapi
main generic debug: looking for hw decoder module matching "vaapi": 3 candidates
[AVHWDeviceContext] VAAPI driver: Intel iHD driver for Intel(R) Gen Graphics - 26.3.5 ().
main generic debug: using hw decoder module "vaapi_drm"
[h264] Format vaapi chosen by get_format().
[h264] Format vaapi requires hwaccel initialisation.
[h264] Reinit context to 1280x720, pix_fmt: vaapi
avcodec decoder: Using Intel iHD driver for Intel(R) Gen Graphics - 26.3.5 () for hardware decoding
```

## 3. VLC 3.0.24 with default settings (real GUI playback)

```
$ vlc --intf dummy --run-time 6 test.mp4 vlc://quit
[avcodec decoder] Using Intel iHD driver for Intel(R) Gen Graphics - 26.3.5 () for hardware decoding
```

Control run with `--avcodec-hw=none` produces zero occurrences of the line above,
confirming it comes from the hardware decoding path.
---

# Ubuntu 26.04 (Linux Mint 27) — v3.0.24-4 verification

Environment: Linux Mint 27 (Ubuntu 26.04 resolute base), kernel 7.0.0-48-generic,
Intel Arrow Lake-P integrated GPU (i915), Intel iHD VA-API driver 26.4.3,
libva 2.24.1, `/dev/dri/renderD128`.

## 1. VA-API stack

```
$ vainfo
vainfo: VA-API version: 1.24 (libva 2.23.0)
vainfo: Driver version: Intel iHD driver for Intel(R) Gen Graphics - 26.4.3 ()
      VAProfileHEVCMain               : VAEntrypointVLD
      VAProfileHEVCMain10             : VAEntrypointVLD
```

## 2. VLC 3.0.24-4 with explicit `--avcodec-hw=vaapi` (4K HDR10 HEVC Main 10)

Test file: `MIKU.mp4` — HEVC Main 10, 3840x2160, `yuv420p10le`, `bt2020nc` / `smpte2084`
/ `bt2020` (HDR10).

```
[VAAPI @ 0x75d4f8a66c40] VAAPI driver: Intel iHD driver for Intel(R) Gen Graphics - 26.4.3 ().
[000075d4f881b7a0] main generic debug: using hw decoder module "vaapi_drm"
[000075d500fb2100] avcodec decoder: Using Intel iHD driver for Intel(R) Gen Graphics - 26.4.3 () for hardware decoding
```

## 3. Build / packaging checks

```
$ vlc --version
VLC 版本 3.0.24 Vetinari (3.0.24-rc1-0-g6de05adcba)
编译者 builder 编译时间 build-host (Dec 20 2026 05:33:20)

$ readlink -f "$(which vlc)"
/usr/local/bin/vlc

$ ldd /usr/local/lib/vlc/plugins/video_output/libgl_plugin.so | grep placebo
	libplacebo.so.264 => /usr/local/lib/libplacebo.so.264

$ vlc --longhelp --advanced | grep -E 'target-prim|target-trc|tone-mapping'
      --target-prim {0 (Unknown primaries), 1 (ITU-R Rec. BT.601 ...), 2 (...), 3 (ITU-R Rec. BT.709 (HD), also sRGB), ...
      --target-trc {0 (Unknown gamma), 1 (ITU-R Rec. BT.1886 ...), 2 (IEC 61966-2-4 sRGB ...), ...
      --tone-mapping {3 (Hable (filmic mapping, recommended)), 1 (Mobius ...), 2 (Reinhard ...), ...
```

Real playback with `--target-prim=3 --target-trc=2` (SDR display) on the same 4K HDR10
file confirmed hardware decoding and tone mapping active at the same time; the file
plays normally in the GUI on Linux Mint 27.
