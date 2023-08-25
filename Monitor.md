# Monitor display
A general purpose monitor display implemented in the emulator to help test and develop on the HBC-2.<br />

Resolution: 256 * 192 pixels<br />
Refresh rate: 60 frames per second<br />
Color palette: 16 colors (see below)<br />

## Display modes
### Colored text mode
The colored text mode can show 95 ascii characters with a given foreground and background color, each chosen in a fixed 16 colors palette.<br />

42 columns * 24 rows (252 * 192 pixels)<br />
6 * 8 pixels characters<br />
2,016 bytes data buffer (2 bytes per character)<br />

The first byte represents the colors used for foreground (least significant bits) and bakground (most significant bits).
The second byte represents the ascii character.

Only characters from value 0x32 to 0x126 are represented, this Ascii table shows why:
![alt text](https://github.com/SteriCraft/hbc2-ide/blob/main/Documentation/Screen/ASCII%20table.png)

### Pixel mode
Draws the whole screen pixel by pixel. Each pixel can be chosen in a fixed 16 colors palette.<br />

256 * 192 pixels<br />
4 bits per pixel (16 colors)<br />
24,576 bytes (2 pixels per byte)<br />

## Physical implementation
During development, I have decided to implement a simple monitor display for the emulator.<br />
This is very likely not the way I'm gonna work it out when building the thing for real.<br />
I have not yet looked at video chips, VGA interface etc.<br />

However, you may be interested in the home-made graphics card made by Ben Eater:<br />
[World's worst video card (on Ben Eater's website)](https://eater.net/vga)