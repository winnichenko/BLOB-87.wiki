<!-- to resize -->
# <img alt="Logo" src="https://user-images.githubusercontent.com/13716824/93653165-a3560b00-fa0f-11ea-880b-550c7184ecbc.png" width="100" valign="middle"> TIC-80 tiny computer

### 

TIC-80 is a **FREE** and **OPEN SOURCE** fantasy computer for making, playing and sharing tiny games.
**[https://tic80.com](https://tic80.com)**

Built-in development tools include code, sprite, map, sound and music editors. Along with the command line tools this provides everything you need to create a mini retro game. Once your game is finished you can export it to a cartridge file, which can be stored and uploaded to the [TIC-80 website](https://tic80.com/). Alternatively, it can be packed into a stand-alone player that works on all popular platforms and can be distributed as you wish. 

To make a retro styled game, the whole process of creation takes place under some technical limitations: 

|| Specifications |
| --- | --- |
| Resolution | 240x136 pixel [display](coordinate) |
| Color | 16 color [palette](palette) (chosen from 24-bit colorspace) |
| Input | 4 gamepads with 8 buttons / mouse / keyboard |
| Sprites | 256 foreground sprites and 256 background tiles (8x8 pixel) |
| Map | 240x136 tiles (ie, 1920x1088 pixels) |
| Sound | 4 channels (with editable waveform envelopes) |
| Code | Up to 64KB of compressed code |
| Memory | 96kb of [RAM](ram) (including 16KB of [VRAM](ram))
| Bankswitching |  Up to 8 [banks](Bankswitching) in cart ([PRO version](pro-version) only) |


### Table of Contents

1. [Console](#console)
1. [Code Editor](#code-editor)
1. [Sprite Editor](#sprite-editor)
1. [Map Editor](#map-editor)
1. [SFX Editor](#sfx-editor)
1. [Music Editor](#music-editor)
1. [Supported Platforms](#supported-platforms)
1. [Mods](#mods)


## Console

![Console Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/console.gif)

The Console provides a command line interface to many common commands such as changing folders, creating and saving cartridges, etc. It's similar to Mac OS Terminal or Windows Command Prompt, but specifically suited for doing TIC-80 related development.    Type `help` to get started or review the [full list of commands](Console#available-commands).

- For those operating systems that support it, tab completion and command history is available.

[Learn more about the Console](Console).



## Code Editor

![Code Editor Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/code.gif)

TIC-80 includes a powerful built-in code editor to assist with game development.   It's entirely possible to design, code, and maintain a game without ever leaving the TIC-80 environment.

- Multiple supported languages: [Lua](https://www.lua.org),
  [Moonscript](https://moonscript.org),
  [Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript),
  [Wren](http://wren.io/), [Fennel](https://fennel-lang.org), and
  [Squirrel](http://www.squirrel-lang.org).
- It's also easy to use an [external editor](external-editor) such as VS Code, Atom, etc. if that is your preference.

Before getting started you may want to [learn a bit more about the code](the-code) or review our detailed [API Reference](API).


## Sprite Editor

![Sprite Editor Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/sprite.gif)

The Sprite Editor allows editing of two 128x128 pixel sprite sheets, one for the foreground and one for the background.  The terms 'sprite' and 'tile' are sometimes used interchangeably, yet 'tile' usually refers to background sprites that make up a game's map.

- 256 foreground sprites and 256 background tiles (each 8x8 pixels)
- Includes brush, select, move, fill, flip, rotate and other tools
- Edit a 8x8, 16x16, 32x32, or 64x64 segment at once
- Edit your game's starting [palette](palette) colors

You'll usually render your sprites to the screen using the [spr](spr) and [map](map) API functions.

[Learn more about the Sprite Editor](sprite-editor).

## Map Editor

![Map Editor Demo](https://user-images.githubusercontent.com/1101448/105969223-11cf6780-6099-11eb-9dbb-48609c43c568.gif)

[Learn more about the Map Editor](Map-Editor).

## SFX Editor

![SFX Editor Screen Capture](http://i.imgur.com/DBkl0C0.gif)

TIC-80 allows up to 64 sound effects which may also can be used as instruments in the [Music Editor](Music-Editor).  The [sfx](sfx) API allows for playing individual sound effects.

[Learn more about the SFX Editor](SFX-Editor).

## Music Editor

![Music Editor Screen Capture](http://i.imgur.com/Wr4vuRo.gif)

TIC-80 allows up to 8 **tracks** that act like separate pieces of music. The music editor makes it easy to compose and editing your tracks.

[Learn more about the music editor](Music-editor).



## Supported Platforms

TIC is developed in pure C, with SDL and Lua libraries. It works on all popular platforms, including:

- HTML5               
- Windows             
- Windows 10 UWP      
- Linux 32/64bit      
- Android             
- Mac OS
- Raspberry Pi        
- Pocket CHIP         
- iOS (courtesy of CliffsDover and Bruno Philipe)
- libretro            

Native versions of TIC support [command line arguments](command-line-arguments) when called from the command line or other programs (such as an [external editor](external-editor)). 

You can find the iOS/tvOS versions here:

- 0.60.3: https://github.com/brunophilipe/TIC-80
- 0.45.0: https://github.com/CliffsDover/TIC-80

## Mods

There is a fork of TIC-80 that supports game scripting with the Brainfuck language. See https://github.com/lolbot-iichan/TIC-80/wiki for details and samples.

There is a fork of TIC-80 that supports exercises within Lua (with multiple unit tests, progress save, and other features) to help with teaching programming and game development. This university project was renamed 'FEUP-8' and can be found here [afonsojramos/feup-8](https://github.com/afonsojramos/feup-8/).


## Translators

* French translation (WIP)         : [GitHub @Red-Rapious](https://github.com/Red-Rapious/TIC-80/blob/master/README.md)
* Chinese translation              : [GitHub @Ark2000](https://github.com/Ark2000/TIC-80/blob/master/README.md)
* Brazilian Portuguese translation : [GitHub @h3nr1ke](https://github.com/h3nr1ke/TIC-80/blob/master/README.md)