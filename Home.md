Welcome to the vstcm wiki!

Roadmap ideas (in no particular order):

Software

1. Be able to connect a USB game controller to play games executed directly by vstcm

DONE 2. Create a "waiting for USB connection" screen as default, with access to settings screen (and other games?)

3. MAME: send the shields box in Star Wars without clipping

4. MAME: enrich interface with additional data such as game ID in order to adapt settings on VSTCM

5. Be able to switch to (superimpose?) settings screen inside a game in order to tweak values directly

DONE 6. Use a better font for the settings screen (Hershey?)

DONE 7. Separate code into different files to facilitate collaborative maintenance

8. Finish and incorporate Vectrex emulator (currently working slowly)

9. Overdrive colour brightness for Star Wars shields & torpedoes / Asteroids bullets

DONE 10. Show a splash screen with some sort of animation (logo or 3D object?) while waiting for user action (connecting USB for MAME, selecting an inbuilt game, accessing settings, ...)

DONE 11. Move the settings screen to a menu choice from the main splash screen

12. Automatically detect which game ROMs are present on the SD card, and put them in the menu

13. Rename certain settings to better describe functionality

14. Presets for certain hardware (WG6100, Amplifone, ...)

DONE 15. Get Teensy MAME working for vector games

DONE 16. Adapt pseudo OpenGL or other 2D/3D library to facilitate game development for VSTCM (several examples on Github): create vector pong!

DONE 17. Add Vecsim (currently working for Battlezone and Asteroids) to main codebase to allow these to be selected as menu choices

18. Add options to tweak gamma

19. Add options to tweak pincushion

20. MAME: Be able to return to menu from a game without having contextual pop menu appear (setting in .rc?)

21. Separate best values for the settings screen from those for games?

22. Render a limited set of SVG graphics, or create an inkscape plugin or something similar to allow graphics to be easily edited (FYI I have a WIP on some code which can render .OBJ files on the VSTCM based on a Github tiny renderer)

23. Incorporate adjustments for auto tuning of draw routines

24. Add some sort of credits/acknowledgements screen

25. Add a reset settings option to return to defaults

DONE 26. Port Battlezone to V3

27. Add a "box" test pattern and/or "dot" pattern for adjusting convergence in addition to the crosshatch. 

28. Add a "screen capture" button where it would dump all of the vector commands for a screen to a file (or set of files) on the SD card.  These could then be used for a screensaver (or for the "waiting for connection" screen?) or use the buttons to go through all the saved screens.  This would be helpful for some debugging (like finding places where glitches show up). Screen dumps of the various games test patterns would also let you customize the test pattern display as well.

29. Have several options for the on-screen status during the game play:  DT, FPS, or maybe even one where it only appears if the DT<=1 so you know you are not drawing fast enough to draw the frame when that shows up.

30. Have a more flexible menu system which allows for text values, as well as numeric ranges.

31. Have a screen showing the contents of the SD card: ROMs, sound files, etc.

32. Suggestion from smdjeff: [vstcm/Teensy code/vst_Colour_Mod_v3/drawing.cpp]
 xcorr = xf * (1.0 - yf * yf * .000000013) + 2048.0;  //These are experimental at this point but seem to do OK on the 6100 monitor 
Some vector games have linearity and pincushion in the deflection board, some are on the game boards. Consider adding linearity. Consider making them adjustable values, not just on / off.

Hardware

1. Add audio: either by adding components (including 3.5mm connector) or using improved AudioPWM (>= Teensyduino 1.57) which no longer conflicts with SPI
2. Add wireless to PCB in order to send vector game data to VSTCM in a arcade cabinet from a nearby computer,or data not present in the MAME interface such as game ID, or copy ROMs to SD card
3. Switch to parallel DACs and LS95 shift registers for X & Y (for added speed); use cheaper, lower res DACs for colours
4. Add game controller connectors to facilitate connection either to dedicated controllers or a arcade cabinet control panel
5. Add connector on PCB to a edge connector for a arcade cabinet harness
6. Simplify power options, remove dependence on RB0512D (use 7805, 7905 etc regulators instead?)
7. Add connector on PCB for IR remote
8. Any requirement for fuses/diodes to protect PCB or power supply from component failure?
9. Remove any unnecessary components (inductor?)

Documentation

DONE 1. Simple document describing the most basic modification to a V2 board to be compatible with V3 software (traces to DACs?)

DONE 2. Archive v2 on Github

DONE 3. Update the Github project readme with improvements made for V3

