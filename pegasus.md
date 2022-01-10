- system metadata corrections:
    - remove task start/stop modification flags
        - `--activity-clear-task`
        - `--activity-clear-top`
        - `--activity-no-history`
    - aarch64 launch command looks a bit different from the default metadata
```
am start
  -n com.retroarch.aarch64/com.retroarch.browser.retroactivity.RetroActivityFuture
  -e ROM {file.path}
  -e LIBRETRO /data/data/com.retroarch.aarch64/cores/<CORENAME>_libretro_android.so
  -e CONFIGFILE /storage/emulated/0/Android/data/com.retroarch.aarch64/files/retroarch.cfg
  -e IME com.android.inputmethod.latin/.LatinIME
  -e DATADIR /data/data/com.retroarch.aarch64
  -e APK /data/app/com.retroarch.aarch64-1/base.apk
  -e SDCARD /storage/emulated/0
  -e EXTERNAL /storage/emulated/0/Android/data/com.retroarch.aarch64/files
  --activity-clear-task
  --activity-clear-top
  --activity-no-history
```
- utilities:
    - [skyscraper for android](https://github.com/SoumyBhow/Skyscraper-Android-Installer-Script)
    - [ES theme converter](https://retropie.org.uk/forum/topic/24610/es-to-pegasus-theme-converter/2)
- scummvm:
    - starting the application, options are hard-coded. will need modification to specify a game id
- android:
    - empty xyz.android file in the folder
    - xyz.png files for media
    - each game will have a custom launch entry in metadata to point to the game
