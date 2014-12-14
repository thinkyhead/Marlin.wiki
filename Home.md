**Thinkyhead Marlin**

Welcome to the Thinkyhead Marlin fork. Here you'll find any features currently in-progress, plus my cutting-edge branch, which contains all my modifications in a single place.

Most of my emphasis has so far been on improving the Marlin user experience as it applies to my one-and-only printer, a RepRap with an Arduino Mega2560 and a G3D LCD panel with SD card slot. Since I do all my printing from SD, I decided to first add features to enhance and speed up SD card navigation. Even modest boards should be able to use sorting, while boards with a bit more SRAM can buffer file listings for much faster (and glitch-free) file navigation.

**Progress Bar**
I just added a progress bar for small LCD screens and it's pretty nice. I like being able to see print progress from across the room. When I first wrote the code, of course it didn't work. I didn't realize that the Hitachi HD44780 LCD controller can only use 8 custom characters, and they're already used up by Marlin. Rather than throw it in, I found a compromise. You can have a progress bar, or you can have three special characters that you'll hardly miss. I prefer the progress bar.

There was the question of what to do about the LCD Status Message. That's pretty important! The status message is shown immediately and remains visible for 2 seconds. Then it alternates with the progress bar every 2 seconds. This timing can be adjusted.

The downside to keeping the lcd status message alive (indefinitely) is that some messages get stale, and others don't need repetition. Some slicers print messages like "Heating Done" as part of their Start GCode, which then hang around, blinking, forever. If you want to see the progress bar and nothing else, just add "M117" to the end of your Start GCode in your slicer. This clears the status message so only the progress bar will be visible.

**Pending Features - Not yet in the main Marlin branch**

1. SD Card Sorting: List files alphabetically using extra RAM. (not printing, are ya?)
  (We "cheat" by pre-reading the dir and producing a sort-key, 1 byte per file/folder.)
1. Readable Z: Show Z more like X and Y, with minimal digits.
1. LCD Progress Bar: Show a graphical progress bar on small LCD screens when SD printing.
1. LCD Long Filenames: Show the long filename when starting a print.
1. Safe Home: Raise the nozzle a few mm before homing. (Rare that Z is at its apex.)
1. LCD Marquee: For LCDs with only one message line, scroll/page longer messages.

**Previous Features**

- Make M0 & M1 work like M117, as in: "M0 Insert Filament Now"
- Prevent "Wait for user" click from activating the menu
- SD Card Depth: Added more levels of SD Card navigation for better organizing files.
- Custom Mendel Name: Change the name of the printer in the "Ready" message.
- Set Home Offsets: This sets Home Offsets based on the current position. (Used after homing and moving axes, usually the Z axis as a lazy way to avoid moving the Z endstop.)
- LCD Z Pos: Round up Z display to work around float precision issues.