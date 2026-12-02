# reVC-vulkan

reVC (GTA: Vice City, from [nosro1/re3](https://github.com/nosro1/re3) branch `miami-sdl2`) built with the
librw Vulkan backend from [librw-vulkan](https://github.com/Polarrrris/librw-vulkan), packaged as a
PortMaster port for handhelds with a Vulkan driver (tested on R36S, Mali-G31, dArkOS).

No game data is included. You need the files of the classic PC version (2003, not the Definitive Edition).

## Install

1. Download `gtavc.zip` from [Releases](../../releases) and unzip it into `roms/ports/`.
2. Copy all files from the original game into `roms/ports/gtavc/`.
3. Start "Grand Theft Auto Vice City" from Ports.

The package is the official PortMaster port
([PortMaster-MV-New `ports/gtavc`](https://github.com/PortsMaster-MV/PortMaster-MV-New/tree/main/ports/gtavc))
with these changes:

- `gtavc/reVC` is the Vulkan build (needs VK_KHR_display and glibc 2.38 or newer).
- `gtavc/reVC.ini` uses `VSync=1` and `FrameLimiter=0`: 60 fps locked to the panel. Set `FrameLimiter=1` for 30 fps.
- `port.json` and `gtavc.md` describe the Vulkan build.

The first launch builds the Vulkan pipeline and texture caches in `gtavc/vkcache`, so the first minutes
stutter more.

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

`revc-vulkan.patch` points the `vendor/librw` submodule at librw-vulkan and enables the Neo pipelines,
post effects and screen droplets on the Vulkan backend.
