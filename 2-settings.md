click each heading to expand

<details>
<summary><b><u>
  pegasus
</u></b></summary>

- [pegasus notes wiki page](https://github.com/plaidman/retroid2plus/wiki/2.1-pegasus-notes)
---
</details>


<details>
<summary><b><u>
  retroarch
</u></b></summary>

- drivers:
    - video: `gl`
    - menu: `glui`
- video:
    - integer scaling: `off`
    - bilinear filter: `off`
- input:
    - aux sensor input: `on`
    - haptic feedback: `on`
    - menu controls:
        - swap OK and cancel: `off`
    - hotkeys:
        - confirm quit: `on`
        - hotkey enable: `select`
        - fast forward (hold): `right stick right`
        - slow motion (toggle): `right stick down`
        - rewind: `right stick left`
        - menu (toggle): `X`
        - quit: `R1`
        - load state: `L1`
        - save state: `L2`
- on-screen display:
    - [install these files somewhere](https://github.com/plaidman/retroid2plus/tree/main/retroarch/overlays)
    - on-screen overlay:
        - overlay preset: navigate to one of those .cfg files
        - opacity: `0.33`
    - on-screen notifications:
        - auto scale widgets: `off`
        - widget scale override: `0.50x`
- user interface:
    - advanced settings: `on`
    - appearance:
        - color: `gruvbox dark`
        - menu scale factor: `.80x`
- directory:
    - bios
    - file browser
- core specific options:
    - latency:
        - runahead: `1 frame`
    - frame throttle
        - rewind: `12 frames`
- shaders:
    - https://docs.google.com/document/d/12DmacLCtLKdMoQyNDwBm0tOSOb5-vey6BWHL-oG8DrI/edit
    - shader: interpolation > bandlimit-pixel
    - params: smoothness: tweak per system
    - [here](https://forums.libretro.com/t/new-crt-shader-from-guest-crt-guest-advanced-updates/25444/1) is a good CRT shader
        - it isn't included in RA because it's still under development
        - sadly RP2+ screen resolution is too low to take advantage but I'm linking it here so I can use it on other things
---
</details>


<details>
<summary><b><u>
  ppsspp
</u></b></summary>

- backend: opengl (better performance than vulkan)
- mode:
    - buffered rendering for accurate graphics
    - non-buffered for speed
- simulate block transfer:
    - on for accurate graphics
    - off for speed
- frame skipping: `1`
- frame skipping type: `percent`
- auto frameskip: `on`
- system: confirmation button: `circle`
---
</details>


<details>
<summary><b><u>
  yaba sanshiro 2
</u></b></summary>

- bios: `built in`
- cartridge: `32 mb dram`
- extend internal memory: `on`
- cpu core: `new dynamic`
- video core: `opengl`
- frame skip: `off`
- speed limit: `normal`
- filter: `none`
- poly generation: `triangle`
- rendering res: `original`
- aspect ratio: `original`
- compute shader: `on` (`off` if missing graphics)
- sound engine: `current`
- sound time synch: `real time`
- scsp synchronization: `4`
---
</details>

<details>
<summary><b><u>
  m64plus fz
</u></b></summary>

- copy `GLideN64-Very-Accurate` emulation profile
    - menu -> profiles -> emulation
    - tap `GLideN64-Very-Accurate` and choose `copy`
    - give it a recognizable name (e.g. `GVA-retroid`)
- update your custom emulation profile:
    - tap on your profile, choose `edit`
    - use faster shaders: on
    - native res factor: 1x
- set your custom emulation profile as default
    - menu -> profiles -> select profiles
    - tap `emulation profile`
    - choose your profile
- use fxaa shader to remove jaggies
    - menu -> settings -> shaders
    - tap `add`
    - tap `shader pass 1` and choose `FXAA`
- [additional settings for specific games](https://www.reddit.com/r/EmulationOnAndroid/comments/pp3uxi/some_tips_for_optimizing_mupen64_fz_for_nintendo/)
---
</details>

<details>
<summary><b><u>
  flycast standalone
</u></b></summary>

- make a folder structure `flycast/data/` in internal storage
- put bios files in `data`
- general settings (must use controller navigation)
    - cable type: `vga` for most things
        - some games may need a different type (hydro thunder)
    - home directory: `/sdcard/flycast`
    - content locations:
        - `/sdcard/flycast` (added automatically)
        - your dreamcast roms directory
- controller settings
    - disable all controller types except `retro station controller`
    - when mapping, be careful because unsetting the `a` button can make it so you can't set any other buttons. follow these steps:
        - set `a` to `x` on the gamepad
        - set `b` to `a` on the gamepad
        - set `a` to `b` on the gamepad
        - set `x` to `y` on the gamepad
        - set `y` to `x` on the gamepad
- NOTES:
    - flycast standalone doesn't seem to work well with a frontend like pegasus. it's better to launch the emulator and then choose a game
    - flycast standalone is the only one with microphone support, so it's required to play games like Seaman.
  
---
</details>
