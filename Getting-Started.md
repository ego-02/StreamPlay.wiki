1. Download The Latest Stable Release of StreamPlay. As Of Now, it is v1.0.0-prod.
2. Place ExternalCall.bat outside music dir (for eg. in desktop). This will be referred to as 'working directory'. Place Vbsmaker.bat Inside Music dir.
3. Inside of ExternalCall.bat, change the **execPath** and **execPathSlashed** variables to the path of the folder where the music is. The **execPath** variable should have '/' (_**Slashes**_) and **execPathSlashed** should have '\\' (_**Backslashes**_) Between Directories
4. Run ExternalCall.bat And Enjoy!

### Important
If you want to stop the music, just open Windows Media Player and 'cross' (kill) it, and kill the Windows Script Host/Wait for the remaining duration of the song. [The Second Step might not be necessary, but it is for safe and normal termination of the process: DO NOT kill the windows script host if you are not sure about whether another program is using it! It is totally safe to wait for the remaining duration of the song]