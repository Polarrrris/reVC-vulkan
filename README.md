# reVC-vulkan

reVC (GTA: Vice City, from [nosro1/re3](https://github.com/nosro1/re3) branch `miami-sdl2`) built with the
librw Vulkan backend from [librw-vulkan](https://github.com/Polarrrris/librw-vulkan), packaged as a
PortMaster port. Tested on the R36S (Mali-G31, dArkOS).

No game data is included. You need the files of the classic PC version (2003, not the Definitive Edition, 2021).

## Install

1. Download `gtavc.zip` from [Releases](../../releases) and unzip it into `roms/ports/`.
2. Copy all files from the original game into `roms/ports/gtavc/`.
3. Start "Grand Theft Auto Vice City" from Ports.

The package is the official PortMaster port
([PortMaster-MV-New `ports/gtavc`](https://github.com/PortsMaster-MV/PortMaster-MV-New/tree/main/ports/gtavc))
with these changes:

- `gtavc/reVC_vk` is the Vulkan build. The official `reVC` (OpenGL ES) and `reVC_gl` (desktop GL) stay.
- The launcher runs `reVC_vk` and paces it with vsync (60 fps) instead of the 30 fps limiter. If `reVC_vk`
  can't start (no Vulkan driver, or glibc older than 2.38), it falls back to `reVC`. Devices with desktop GL
  use `reVC_gl`, as before.
- `gtavc/licenses/` holds the licenses of the libraries built into `reVC_vk`.

The first launch builds the Vulkan pipeline and texture caches in `gtavc/vkcache`, so the first minutes
stutter more.

`port/` has the port's files in the PortMaster repository layout. The game binaries and `reVC-data` are only
in the release zip.

## Build from source

```sh
git clone -b miami-sdl2 https://github.com/nosro1/re3.git revc
cd revc
git checkout b9f0b234
git am /path/to/revc-vulkan.patch
git submodule sync && git submodule update --init vendor/librw
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_C_FLAGS="-fno-strict-aliasing -fwrapv" \
  -DCMAKE_CXX_FLAGS="-fno-strict-aliasing -fwrapv -fno-delete-null-pointer-checks" \
  -DLIBRW_PLATFORM=GL3 -DLIBRW_GL3_GFXLIB=SDL2 -DLIBRW_GL3_VULKAN=ON \
  -DLIBRW_TOOLS=OFF -DLIBRW_INSTALL=OFF -DREVC_INSTALL=OFF
cmake --build build -j
```

The flags `-fno-strict-aliasing -fwrapv -fno-delete-null-pointer-checks` are needed with newer
compilers, or the game scripts break. For aarch64, cross-compile with a toolchain file and a Debian 13
sysroot (SDL2, Vulkan, OpenAL, mpg123).

`revc-vulkan.patch` (three commits) points the `vendor/librw` submodule at librw-vulkan and enables the Neo pipelines,
post effects and screen droplets on the Vulkan backend. It also makes reVC exit with an error when the
renderer can't start, so the launcher can fall back.
