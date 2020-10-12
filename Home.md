# Welcome To The StreamPlay Wiki!

StreamPlay Is A Basic Batch and VBScript Based Music Player, for Streamers.

Its main purpose Is to play music while being minimized, and to provide a way to display the 'Now Playing' Music in live streams.

## Get Started

1. Download The Latest Stable Release of StreamPlay. As Of Now, it is v9.1.1-beta.
2. Place Both Files Inside Of The Same Directory (for eg. both are in desktop). This will be referred to as '_**working directory**_'
3. Inside of VbsMaker.bat, change the **execPath** and **execPathSlashed** variables to the path of the folder where the music is. The **execPath** variable should have '/' (Slashes) and **execPathSlashed** should have '\\' (Backslashes) Between Directories
4. Run ExternalCall.bat And Enjoy!

If you want to stop the music, just open Windows Media Player and 'cross' (kill) it, and kill the Windows Script Host/Wait for the remaining duration of the song. [The Second Step might not be necessary, but it is for safe and normal termination of the process: remember to kill the windows script host if you are not sure about whether another program is using it! It is totally safe to wait for the remaining duration of the song]

## Display The Now Playing Song In Streamlabs/OBS/XSplit/Any Other Livestreaming Software

Your software of preference should have the option of adding a text source where it can 'read from a text file'.

1. In Your Livestreaming Software, check the 'read from a text file' option and input the \<path of the working directory\>/nowPlaying.txt (eg. **__C:__/__Music__/nowPlaying.txt**)
2. Execute ExternalCall.bat and enjoy!