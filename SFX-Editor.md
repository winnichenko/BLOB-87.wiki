![SFX Editor Screen Capture](http://i.imgur.com/DBkl0C0.gif)

You can define 64 sound effects which also can be used in the _Music Editor_ as instruments.

Once in the editor you will see two inputs near the top, **Index** (IDX) and **Speed** (SPD). Index controls which sound effect you are editing (from 00 to 63) and Speed controls how fast that sound effect plays (from -4 to 03). Next, there are 4 ways to affect how your instrument sounds, on the left. These are: 

* **Wave** For changing the type of waveform your instrument uses. The options are a set of waveforms defined in the waveform tab of the editor. A new cartridge will already have waveforms setup for **Square**, **Triangle**, **Saw** or **Noise** (usually used for percussion, explosions etc)
* **Volume** How loud your instrument is. If you want your SFX to fade in or out, this is the way to do it.
* **Arpeggio** Changing note, relative to the base note played. This can be used to play through chords.
* **Pitch** Change the base note.

The **Octave** (OCT) option at the bottom changes the octave your keyboard plays in. You can play notes with the `Z` `S` `X` `D` `C` `V` `G` `B` `H` `N` `J` `M` keys. The keys are mapped as if the bottom row on a standard qwerty keyboard are one octave of a piano, with sharps and flats on the row above. Pressing `SPACE` will play your last played key.

The **Loop** function lets you repeat parts of your SFX. The first number controls the length of the loops (From 0-15) and the second number controls its position (Also 0-15). This will loop the current pattern for the selected option on the left. You can control the loops for all the options separately and they do not affect each other.

Use the [sfx](sfx) API function to play your sound effect.
