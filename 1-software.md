|system|software|source|features|
|------|--------|------|--------|
|frontend|pegasus|[website](https://pegasus-frontend.org/#downloads) (stable - Dec 13th)||
|file browser|mixplorer|[apkmirror](https://www.apkmirror.com/apk/hootan-parsa/mixplorer-hootanparsa/) (Feb 5th)|auto update notification|
|retroarch||[website](https://www.retroarch.com/?page=platforms) (1.10.0)||
|------|--------|------|--------|
|pokemon mini|pokemini|retroarch|rumble|
|gameboy/color|gambatte|retroarch|rumble|
|gameboy advance|mgba|retroarch|rumble, tilt|
|virtual boy|beetle vb|retroarch|3d anaglyph|
|nds|drastic|google play|rumble, tilt|
|nes*|fceumm|retroarch||
|nes*|mesen|retroarch||
|snes|snes9x|retroarch||
|n64|m64plus fz|google play|rumble|
|gamecube|dolphin mmjr2|setup wizard|rumble|
|------|--------|------|--------|
|gamegear|genesis plus gx|retroarch||
|genesis|genesis plus gx|retroarch||
|sega cd|genesis plus gx|retroarch||
|32x|picodrive|retroarch||
|saturn|yaba sanshiro 2|google play||
|dreamcast**|redream|google play||
|dreamcast**|flycast|[website](https://flyinghead.github.io/flycast-builds/)|rumble, microphone|
|------|--------|------|--------|
|psx|swanstation|retroarch|rumble|
|psx|pcsx-rearmed|retroarch|rumble|
|psp|ppsspp|google play||
|------|--------|------|--------|
|arcade|final burn neo|retroarch||
|pc engine|beetle pce|retroarch||
|ngp/color|race|retroarch||
|wswan/color|beetle cygne|retroarch||
|scumm|standalone|[website](https://www.scummvm.org/downloads) (2.5.1)||
|dos|dosbox-pure|retroarch||
|------|--------|------|--------|
|outrun|cannonball|retroarch||
|flashback|reminiscence|retroarch||
|metroid 2|a2mr|[website](https://am2r-another-metroid-2-remake.en.uptodown.com/android/download) (v1.5.2)||
|morrowind|openmw|[github](https://github.com/docent27/openmw-android/releases) (Jan 29th)||
|quake|quad touch|google play||
|doom|delta touch|google play||

\* nes notes:
- `mesen` is cycle accurate, for perfect accuracy, but some games (e.g. Kirby's Adventure) run less than full speed on RP2+.
- `fceumm` is full speed on all games, even with overclocking, sprite limit removal, etc - but it doesn't have perfect accuracy. It's probably rare that you'll run into a game with problems but they do exist.

\** dreamcast notes:
- `flycast standalone` has higher accuracy and support for rumble, microphone (for Seaman). Unfortunately I haven't found a good config to make it run games directly with Pegasus.
- `flycast RA` has higher accuracy but RA doesn't support microphone, so no Seaman.
- `redream` plays games fine for the most part, and works directly loading games with pegasus, but it's missing features.

\*** playstation notes
- `pcsx rearmed` plays full speed even with rewind (but not runahead), thanks to improvements in the dynarec. Lower accuracy than the others (e.g. Parasite Eve 2). 
- `swanstation` is the continuation of `duckstation`. Plays full speed without rewind nor runahead. Higher accuracy than `pcsx rearmed`. Allows for 2x resolution. Vibration may cause some slowdown.
- `duckstation` is no longer being developed.
