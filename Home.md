**Thinkyhead Marlin**

Welcome to the Thinkyhead Marlin fork. Here you'll find any features currently in-progress, plus my cutting-edge branch, which contains all my modifications in a single place.

Most of my emphasis has so far been on improving the Marlin user experience as it applies to my one-and-only printer, a RepRap with an Arduino Mega2560 and a G3D LCD panel with SD card slot. Since I do all my printing from SD, I decided to first add features to enhance and speed up SD card navigation. Even modest boards should be able to use sorting, while boards with a bit more SRAM can buffer file listings for much faster (and glitch-free) file navigation.

Another feature that seems desirable is a progress bar for small LCD screens like mine. It's nice to be able to see print progress from across the room. So I started to make a progress bar, and of course it didn't work. I didn't realize that my LCD controller can only create 8 custom characters, and they're all used up by Marlin already. Rather than throw it in, I came up with a compromise. You can have a progress bar, or you can have three special characters that you'll hardly miss. I prefer the progress bar.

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