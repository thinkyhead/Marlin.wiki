**Planned Features**

1. SD Card Sorting: List files alphabetically using extra RAM. (not printing, are ya?)
  (We "cheat" by pre-reading the dir and producing a sort-key, 1 byte per file/folder.)
1. Safe Home: Raise the nozzle a few mm before homing. (Rare that Z is at its apex.)
1. LCD Marquee: For LCDs with only one message line, scroll/page longer messages.
1. Readable Z: Show Z space-padded in front, with no trailing "0"
1. LCD Progress Bar: For 20x4 LCD replace the "Printing..." message with a bar.

**Previous Features**

- Make M0 & M1 work like M117, as in: "M0 Insert Filament Now"
- Prevent "Wait for user" click from activating the menu
- SD Card Depth: Added more levels of SD Card navigation for better organizing files.
- Custom Mendel Name: Change the name of the printer in the "Ready" message.
- Set Home Offsets: This sets Home Offsets based on the current position. (Used after homing and moving axes, usually the Z axis as a lazy way to avoid moving the Z endstop.)
- LCD Z Pos: Needed to round up Z to the nearest 0.0001 to hide float precision issues.
