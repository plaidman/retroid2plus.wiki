- [pegasus installer](https://www.pegasus-installer.com/)
    - all in one script to install pegasus and scrape your games directly on the device

- custom android collection
    - settings -> sources -> android apps will create a new collection named `Android`, shortname `android`
        - you can turn this source off, and replace with your own collection, and themes will pick it up like normal.
        - if you create this custom collection, but leave the android source on, it will overwrite the custom collection.
    - [sample metadata file for custom android collection](https://github.com/plaidman/retroid2plus/blob/main/pegasus/android/metadata.pegasus.txt)
        - notice the collection has a dummy launch command, and the game has redefined the launch command
    - in this example, each game will be represented by a blank `.and` file in the collection folder
        - each `.and` file will act like a rom file, it can have metadata, boxart, and everything

- pico8 collection
    - each game will need its own launch command to open a browser directly into the lexaloffle site
    - `am start -a android.intent.action.VIEW -d https://www.lexaloffle.com/bbs/?pid=59253#p`
    - still need a game file and a copy of the game file in metadata for screenshots
    - unfortunately android webapp has stuttery sound, but still full speed. it's a known thing.

- scummvm
    - CLI options are hard coded, so a game cannot be started directly
    - you must load ScummVM app, then navigate to the game
