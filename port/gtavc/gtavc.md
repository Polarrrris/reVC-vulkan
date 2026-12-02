## Notes

Thanks to halpz and the [re3](https://github.com/halpz/re3) project, and [Nosro1](https://github.com/nosro1/re3) for porting it.

## Installation

Copy all files from the original game into `ports/gtavc/`.

The game requires assets from the classic version released in 2002 (not the Definitive Edition, 2021).
Versions from Steam (no longer available to buy) and Rockstar Store are confirmed to work fine.

If needed, readjust analog sticks sensitivity/deadzone by changing
[Left,Right]StickSens[X,Y] or [Left,Right]StickDeadzone values in reVC.ini.

## Vulkan build

`reVC` in this package is built from nosro1/re3 `miami-sdl2` with the librw Vulkan backend from
[librw-vulkan](https://github.com/Polarrrris/librw-vulkan). It needs a Vulkan driver with
VK_KHR_display (tested on R36S, Mali-G31, dArkOS) and glibc 2.38 or newer.

The first launch builds the Vulkan pipeline and texture caches in `gtavc/vkcache`, so the
first minutes stutter more. The bundled `reVC.ini` runs at 60 fps with vsync
(`VSync=1`, `FrameLimiter=0`); set `FrameLimiter=1` for 30 fps.
