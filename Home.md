Welcome to the vstcm wiki!

Roadmap ideas (in no particular order):

Software

1. Be able to connect a USB game controller to play games executed directly by vstcm
2. Create a "waiting for USB connection" screen as default, with access to settings screen (and other games?)
3. MAME: send the shields box in Star Wars without clipping
4. MAME: enrich interface with additional data such as game ID in order to adapt settings on VSTCM
5. Be able to switch to settings screen from a game
6. Use a better font for the settings screen (Hershey?)
7. Separate code into different files to facilitate collaborative maintenance
8. Finish and incorporate Vectrex emulator (currently working slowly)
9. Overdrive colour brightness for Star Wars shields / Asteroids bullets
10. Show a splash screen with some sort of animation (logo or 3D object?) while waiting for user action (connecting USB for MAME, selecting an inbuilt game, accessing settings, ...)
11. Move the setting screen to a menu choice from the main splash screen
12. Automatically detect which game ROMs are present on the SD card, and put them in the menu
13. Rename certain settings to better describe functionality
14. Presets for certain hardware (WG6100, Amplifone, ...)
15. Get Teensy MAME working for vector games (WIP)

Hardware

1. Add audio: either by adding components or using improved AudioPWM (>= Teensyduino 1.57) which no longer conflicts with SPI
2. Add wireless to PCB in order to send vector game data to VSTCM in a arcade cabinet from a nearby computer (and also potentially data not present in the MAME interface such as game ID)
3. Switch to parallel DACs and LS95 shift registers (for added speed)
4. Add game controller connectors to facilitate connection either to dedicated controllers or a arcade cabinet control panel
5. Add connector on PCB to a edge connector for a arcade cabinet harness
6. Simplify power options, remove dependence on RB0512D (use 7805, 7905 etc regulators instead?)

Documentation

1. Simple document describing the most basic modification to a V2 board to be compatible with V3 software (traces to DACs?)
2. Archive v2 on Github
