You can configure every game separately using unified configuration file.
<br>
```ux0:data/VitaGrafix/config.txt```

___

### MAIN section
- This section applies to all games, unless specific entry for a game exists. Available options are listed below.
```
[MAIN]
# Same options as in GAME section are permitted here.
```

___

### GAME section
- This section applies to a single game (one TITLE ID). These options override the [MAIN] section (for that game). Each game supports different options! Refer to the compatibility table of your patchlist.txt
```
[PCSB00245]    <- TITLE ID of your game (if you're not sure, start your game
                   and check log.txt using VitaShell)
ENABLED=1      <- Setting this to 0 disables all game modifications.
                  (default = 1)
                  Valid options:
                    1
                    0
OSD=1          <- Setting this to 0 disables in game on-screen display
                  (shown during few seconds at the beginning).
                  (default = 1)
                  Valid options:
                    1
                    0
LOG=1          <- Setting this to 0 disables VitaGrafix logging (log.txt)
                  (default = 1)
                  Valid options:
                    1
                    0
FB=960x544     <- Framebuffer resolution. Setting this to OFF disables this feature.
                  (default = OFF)
                  Valid options:
                    960x544
                    720x408
                    640x368
                    OFF
IB=960x544     <- Internal buffer resolution. Setting this to OFF disables this feature.
                  (default = OFF)
                  Valid options:
                    WxH (where 1 <= W <= 960 and 1 <= H <= 544)
                    WxH,WxH,... (ONLY if the game supports multiple IB res. options)
                    OFF
FPS=60         <- FPS cap. Setting this to OFF disables this feature.
                  (default = OFF)
                  Valid options:
                    60
                    30
                    20
                    OFF
MSAA=4         <- Multisample anti-aliasing. Setting this to OFF disables this feature.
                  (default = OFF)
                  Valid options:
                    4
                    2
                    1
                    OFF
```

___

### Example config.txt
```
# This is a comment, comments start with # char

[MAIN]
# Set default options for all games
FB=960x544
IB=960x544
FPS=60
MSAA=4

# Persona 4 Golden [EU], disable osd
# Notice that IB=960x544 is redundant here as it is
#  the same resolution as the default one in [MAIN] section above.
#  This of course doesn't cause any harm.
[PCSB00245]
OSD=0
IB=960x544

# Ninja Gaiden Sigma 2 Plus, uses dynamic resolution scaling
#  and switches between two specified IB resolutions when patched
#  (based on framerate)
# Override the [MAIN] IB resolution(s) for this game.
[PCSB00294]
IB=960x544,720x408

# LittleBigPlanet res. patch introduces some glitches,
#  let's disable it here.
[PCSA00017]
ENABLED=0

# GoW won't reach 60 FPS @ 960x544 very often, so let's
#  keep it locked to 30 (default FPS cap).
[PCSF00438]
FPS=OFF

# I think you get what this does by now.
[PCSB00204]
IB=OFF
```
NOTE: If some options are left out, the plugin will use their default values.