# RAM & VRAM layout

The TIC-80 has 96kb of addressable "hardware" memory.

```
.-----------------------------------.
|           96KB RAM LAYOUT         |
|-----------------------------------|
| ADDR  | INFO              | BYTES |
|-------+-------------------+-------|
| 00000 | <VRAM>            | 16384 | Video RAM (see table below)
| 04000 | TILES             | 8192  | 256 8x8 4bit bg sprites (tiles) - #0 to #255
| 06000 | SPRITES           | 8192  | 256 8x8 4bit fg sprites - #256 to #511
| 08000 | MAP               | 32640 | 240x136 map cells - holds index of tile/sprite
| 0FF80 | GAMEPADS          | 4     | state for 4 gamepads
| 0FF84 | MOUSE             | 4     | mouse state X / Y / buttons / scroll
| 0FF88 | KEYBOARD          | 4     | keyboard state, codes for 4 pressed buttons
| 0FF8C | SFX STATE         | 16    |
| 0FF9C | SOUND REGISTERS   | 72    | ...
| 0FFE4 | WAVEFORMS         | 256   | 16 waveforms, each 32 x 4bit values
| 100E4 | SFX               | 4224  | ...
| 11164 | MUSIC PATTERNS    | 11520 | ...
| 13E64 | MUSIC TRACKS      | 408   | ...
| 13FFC | SOUND STATE       | 4     | ...
| 14000 | STEREO VOLUME     | 4     |
| 14004 | PERSISTENT MEMORY | 1024  | 256 32-bit values, unique per cartridge
| 14404 | SPRITE FLAGS      | 512   |
| 14604 | SYSTEM FONT       | 2048  | 256 8x8 1bit font (used by print)
| 14E04 | ... (free)        | 12796 |
'-----------------------------------'
```

## VRAM

```
.-----------------------------------.
|           16KB VRAM LAYOUT        |
|-----------------------------------|
| ADDR  | INFO              | BYTES |
|-------+-------------------+-------|
| 00000 | SCREEN            | 16320 | 240x136 = 32640 4bit pixels
| 03FC0 | PALETTE           | 48    | 16 x 24bit RGB color values
V 03FF0 | PALETTE MAP       | 8     | 16 x 4bit color indexes (for palette swapping of individual sprites)
R 03FF8 | BORDER COLOR      | 1     | 4bit color value
A 03FF9 | SCREEN OFFSET     | 2     | horz/vert screen offset [-128...+127]
M 03FFB | MOUSE CURSOR      | 1     | sprite to use for mouse pointer
| 03FFC | BLIT SEGMENT      | 1     | ...
| 03FFD | ... (reserved)    | 3     |
'-----------------------------------'
```

## Palette

`PALETTE` stores the currently active [palette](palette).  Each entry in the palette includes a red, green, and blue component - allowing over 16 million colors (24-bit color).

```
.----------------------------------.
|              PALETTE             |
|----------------------------------|
| .-------------------------.      |
| | red component    | 8bit |      |
| | green component  | 8bit | x 16 | = 48 bytes
| | blue component   | 8bit |      |
| '-------------------------'      |
'----------------------------------'
```

## Palette Map

`PALETTE MAP` controls how [palette](palette) indexes are applied when writing to VRAM.  This can be used to easily swap palette colors.  The mapped color index (not the original) is written to the `SCREEN`.  With sprite-drawing functions (`spr`, `map`, `textri`), this color swap is done when reading the color from sprite memory.

`transparent` index parameters are applied on source colors, swapping out color indices before remapping. (?)

For an example see [Swapping Palette Colors](Palette#swapping-palette-colors).


## Blit Segment

`BLIT SEGMENT` controls how sprite drawing functions will read sprites in memory. It specifies the amount of [bits per pixel](bpp) and the position of the spritesheet.

See [Blit Segment](blit-segment) and [BPP](BPP#address-list) for more information.


## Mouse Cursor
`MOUSE CURSOR` specifies which cursor to use:
```
0 = Disabled
1...127 = Sprite (#257 to #383 in 4bpp mode)
128 = ARROW
129 = HAND
130 = IBEAM
131...255 = Reserved
```

## Tiles/Sprites
SPRITES: Each sprite/tile is laid out sequentially in memory. Each sprite/tile is 32 bytes long, so sprite #i starts at `0x4000+(32*i)`. Each byte in the sprite represents a pair of pixels (since each pixel is 4 bits). The low 4 bits are the _left_ pixel, and the high 4 bits are the _right_ pixel. Pixels are laid out from left to right, top to bottom row.
```
Example sprite          Representation
(each hex digit
represents a pixel)
   01234567             0x10 0x32 0x54 0x76
   89abcdef             0x98 0xba 0xdc 0xfe
   01234567             0x10 0x32 0x54 0x76
   89abcdef             0x98 0xba 0xdc 0xfe
   01234567             0x10 0x32 0x54 0x76
   89abcdef             0x98 0xba 0xdc 0xfe
   01234567             0x10 0x32 0x54 0x76
   89abcdef             0x98 0xba 0xdc 0xfe
```

Sprites 0 to 255 are "background sprites" that can be part of a map; 256 to 511 are "foreground sprites" that cannot be on the map (but can still be drawn by `spr` and other means.) Background sprites are also called "tiles".

## Map

The `MAP` is a grid of 240x136 tiles. Each byte represents a single tile of the map. Like the sprites, the map's tiles are laid out from left to right, top to bottom row. Convenience functions [mset](mset) and [mget](mget) are provided for working with map data.

## Mouse
```
.-------------------.
|       MOUSE       |
|-------------------|
| x position | 8bit |
| y position | 8bit |
| left       | 1bit |
| middle     | 1bit | = 4 bytes
| right      | 1bit |
| h scroll   | 6bit |
| v scroll   | 6bit |
| (reserved) | 1bit |
'-------------------'
```
The X and Y position values represent _where_ in the TIC-80 screen the mouse is pointing to, but they may exceed the 240x136 range of the screen.

The H and V scroll values are used for the horizontal and vertical mouse wheel delta. These represent the amount of "steps" they had moved in the last frame. These are two's complement numbers, with their sign indicating which direction they're scrolling.

This data is most easily accessed using the [mouse](mouse) function.

## Sound Registers
```
.-----------------------.
|     SOUND REGISTER    |
|-----------------------|
| frequency | 12bit     | x 4 channels = 72 bytes
| volume    | 4bit      |
| waveform  | 32 x 4bit |
'-----------------------'
```
The frequency value is converted to a period value (clamped to 10...4096) suited for a virtual 1.8 MHz clock. This period value produces an update frequency that is close to `32*frequency` (for waveform envelopes) or `16*frequency` (for noise output). At the update frequency, the 32-step counter pointing to the current waveform step will increment, or the noise [LFSR](https://en.wikipedia.org/wiki/Linear-feedback_shift_register) will update.

Noise output occurs when the waveform is empty (zero-filled). This produces a pseudo-random binary output sequence, with a length of 32767 samples. The noise sequence is the same as the NES.

You can update the Sound Registers every tick (60 times per second) to generate sound independently from the built-in API functions. To read the frequency and volume, use the following code:
```lua
value = peek(0xFF9C+18*channel+1)<<8|peek(0xFF9C+18*channel)
frequency = (value&0x0fff)
volume = (value&0xf000)>>12
```

## SFX
```
.--------------------------.
|           SFX            |
|--------------------------|
|                          |
| .-----------------.      |
| | volume   | 4bit |      |
| | wave     | 4bit | x 30 |
| | arpeggio | 4bit |      |
| | pitch    | 4bit |      |
| '-----------------'      |
|                          |
| .-----------------.      |
| | octave   | 3bit |      | x 64 = 4224 bytes
| | pitch16x | 1bit |      |
| | speed    | 3bit |      |
| | reverse  | 1bit |      |
| | note     | 4bit |      |
| | temp     | 4bit |      |
| '-----------------'      |
|                          |
| .--------------.         |
| |     LOOP     |         |
| |--------------| x 4     |
| | start | 4bit |         |
| | size  | 4bit |         |
| '--------------'         |
|                          |
'--------------------------'
```
Volume is inverted, so volumes 15...0 in the volume macro editor are treated as values 0...15 in these volume values.

The octave value is one lower than described in the editor. As such, values 0...7 correspond with SFX octaves 1...8.

The speed value and the pitch values are all two's complement numbers.

Note numbers 0...11 are mapped to C...B. Note numbers 12...15 are mapped to C...D# on the next higher octave, which is an "undocumented" SFX feature.

There are four loop fields, each with a start index and loop size. The order of the fields is:
Wave, Volume, Arpeggio, Pitch

## Music Patterns

The `MUSIC PATTERNS` stores the tracker pattern data.

```
.---------------------------.
|        MUSIC PATTERN      |
|---------------------------|
|                           |
| .------------------.      |
| |    PATTERN ROW   |      |
| |------------------|      |
| | note      | 4bit |      |
| | param1    | 4bit | x 64 | x 60 = 11520 bytes
| | param2    | 4bit |      |
| | command   | 3bit |      |
| | sfx       | 6bit |      |
| | octave    | 3bit |      |
| '------------------'      |
|                           |
'---------------------------'
```

Please also see the source for [tic_track_row](https://github.com/nesbox/TIC-80/blob/v0.80.1344/src/tic.h#L242).

`note` describes which note to play.

```
0 = No Action
1 = Note Off
2,3 = Reserved (same as 0)
4...15 = Notes C...B
```

`command` is a SFX command (such as volume, slide, pitch, etc). [See the source](https://github.com/nesbox/TIC-80/blob/master/src/tic.h#L228).

`param1` and `param2` are parameters for the various SFX commands.

`sfx` refers to the SFX id of the sound to use to play the given note.

One should be careful when setting/reading `sfx` with simple bit shifts (as it crosses a byte boundary).  Bit offset 15 contains the high bit of `sfx` while bit offsets 16-20 contain the remaining bits. If done incorrectly you'll end up with the LSB in offset 15, instead of the MSB, which is incorrect.  For example, SFX indexes `05` and `33` in the tracker come back as 10 and 3 when read _incorrectly_.

The `octave` value is one lower than described in the tracker. As such, values 0...7 correspond with octaves 1...8.

## Music Tracks

The `MUSIC TRACKS` stores the track data.

```
.-----------------------------.
|         MUSIC TRACK         |
|-----------------------------|
|                             |
| .--------------------.      |
| | pattern ch0 | 6bit |      |
| | pattern ch1 | 6bit | x 16 |
| | pattern ch2 | 6bit |      |
| | pattern ch3 | 6bit |      |
| '--------------------'      | x 8 tracks = 408 bytes
|                             |
| .--------------.            |
| | tempo | 8bit |            |
| | rows  | 8bit |            |
| | speed | 8bit |            |
| '--------------'            |
|                             |
'-----------------------------'
```
The `TEMPO` (32..255) of the music track is 150 plus the value of `tempo`.

The number of `ROWS` (1..64) in the music track is 64 minus the value of `rows`.

The `SPD` (1..31) of the music track is 6 plus the value of `speed`.


## Sound State
```
.-----------------.
|   SOUND STATE   |
|-----------------|
| track | 8bit    |
| frame | 8bit    |
| row   | 8bit    |
|-----------------|
|                 | = 4 bytes
| .-------------. |
| |    FLAGS    | |
| |-------------| |
| | loop | 1bit | |
| | ...  | 7bit | |
| '-------------' |
|                 |
'-----------------'
```
The Track value is 255 (-1) when no track is playing.

## Sprite Flags

Stores the sprite flags in RAM.  See [fset](fset) and [fget](fget).

<a id="#font"></a>
## System Font

Stores the default system font which is used by [print](print).  A game can modify this font by simply updating this area of RAM.

* 256 characters (default includes two fonts, the second in ASCII 128-255)
* 1 bit, 8x8 pixel font (ie, 8 bytes per character)

```
The letter 'A'.

 Binary        Lit Pixels
00000100       .....*..
00001010       ....*.*.
00011111       ...*****
00010001       ...*...*
00010001       ...*...*
00000000       ........
00000000       ........
00000000       ........
```

See the [font demo](system-font).

## Persistent Memory

Every cartridge has 1 KB of persistent memory.  This is useful for saving high-scores, level advancement or achievements.  This memory can be updated directly using [poke](poke) and  automatically persists across restarts of your cartridge.

This memory can also be retrieved and updating using the [pmem](pmem) function.  The pmem function divides this RAM into 256 individual 32-bit slots storing unsigned integers (from 0 to 4294967295).


