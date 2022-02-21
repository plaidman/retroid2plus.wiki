This software has been tested by me. In the case where the software must manually be updated from a website, the dates listed are the ones I have personally tested. There may be later versions available.

|system|software|source|features|
|------|--------|------|--------|
|frontend|pegasus|[website](https://pegasus-frontend.org/#downloads) (stable - Dec 13th)||
|file browser|mixplorer|[apkmirror](https://www.apkmirror.com/apk/hootan-parsa/mixplorer-hootanparsa/) (Feb 5th)|auto update notification|
|retroarch||[website](https://www.retroarch.com/?page=platforms) (1.10.0)||
|------|--------|------|--------|
|pokemon mini|pokemini|retroarch|rumble|
|gameboy/color*|gambatte|retroarch|rumble|
||sameboy|retroarch|rumble|
|gameboy advance|mgba|retroarch|rumble, tilt|
|virtual boy|beetle vb|retroarch|3d anaglyph|
|nds|drastic|[website](https://github.com/plaidman/retroid2plus/raw/main/drastic/DraStic_r2.5.2.2a.apk) (2.5.2.2a)|rumble, tilt|
|nes*|fceumm|retroarch||
||mesen|retroarch||
|snes*|snes9x|retroarch||
||bsnes|retroarch||
|n64|m64plus fz|google play|rumble|
|gamecube|dolphin mmjr2|setup wizard|rumble|
|------|--------|------|--------|
|gamegear|genesis plus gx|retroarch||
|genesis|genesis plus gx|retroarch||
|sega cd|genesis plus gx|retroarch||
|32x|picodrive|retroarch||
|saturn|yaba sanshiro 2|google play||
|dreamcast*|flycast|retroarch|rumble|
||flycast|[website](https://flyinghead.github.io/flycast-builds/) (Jan 29th)|rumble, microphone|
||redream|google play||
|------|--------|------|--------|
|psx*|duckstation|google play|rumble|
||swanstation|retroarch|rumble|
||pcsx-rearmed|retroarch|rumble|
|psp|ppsspp|google play||
|------|--------|------|--------|
|arcade|final burn neo|retroarch||
|atomiswave*|flycast|retroarch||
||flycast|website||
|pc engine|beetle pce|retroarch||
|ngp/color|race|retroarch||
|wswan/color|beetle cygne|retroarch||
|lynx|handy|retroarch||
|scumm|standalone|[website](https://www.scummvm.org/downloads) (2.5.1)||
|dos|dosbox-pure|retroarch||
|------|--------|------|--------|
|outrun|cannonball|retroarch||
|flashback|reminiscence|retroarch||
|metroid 2|a2mr|[website](https://am2r-another-metroid-2-remake.en.uptodown.com/android/download) (v1.5.2)||
|morrowind|openmw|[github](https://github.com/docent27/openmw-android/releases) (Jan 29th)||
|quake|quad touch|google play||
|doom|delta touch|google play||

---

nes notes:
- `fceumm` slightly less accurate for a few games but it's full speed even with overclocking, sprite limit removal, runahead and rewind.
- `mesen` is cycle accurate, for perfect accuracy, but some games (e.g. Kirby's Adventure) run less than full speed on RP2+ when you have runahead and rewind enabled.

dreamcast/atomiswave notes:
- `flycast RA` has high accuracy like standalone, but RA doesn't support microphone, so no Seaman. Works well with frontends.
- `flycast standalone` has higher accuracy than redream, and support for rumble AND microphone. Can be finicky with frontends like pegasus or dig.
- `redream` missing rumble and microphone support, and is less accurate, but it loads games from frontends, and doesn't have RA overhead. Redream does not support atomiswave.

playstation notes:
- `duckstation` is now closed source but is still being developed for Android, according to the dev. May have better performance than swanstation and no vibration slowdown.
- `swanstation` is the continuation of `duckstation`. Allows for 2x resolution and geometry correction. Slower than `pcsx rearmed` but plays full speed without rewind nor runahead. Vibration may cause some slowdown.
- `pcsx rearmed` plays full speed even with rewind (but not runahead). Lower accuracy than the others (e.g. Parasite Eve 2).

snes notes:
- `snes9x-current` slightly less accurate for a few games but runs full speed with runahead AND rewind.
- `bsnes` perfect cycle accuracy, some games may exhibit slowdown, especially with runahead or rewind.

gameboy notes:
- `gambatte` more palette options, network link cable connection, better color correction, interframe blending
- `sameboy` slightly more accurate for a few games, and has same-device link emulation
