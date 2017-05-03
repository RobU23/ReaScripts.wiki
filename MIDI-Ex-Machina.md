### Description
MIDI Ex Machina is a composition tool for the Reaper MIDI Editor.  Originally released as the MIDI Note Randomizer, the latest version has expanded the feature set and now includes a Euclidean sequence generator (Bjorklund algorithm), and a monophonic randomizing sequence generator, as well as a cheezy rebrand...

Written mainly for personal use, but I decided to release it into the wild in the hope that someone finds it useful.  If you find any bugs, or have any suggestions for features please let me know and, if it's the former I'll try to fix it, or if it's the latter and it fits with the general philosophy of the thing, then I might try to incorporate it.

MIDI Note Randomizer has been retired, so if you used it then I'd advise switching to this shiny new version.  It implements all the old functionality, and adds some new major features.

If you use [ReaPack](https://reapack.com/), the URL to import is: 

`   https://github.com/RobU23/ReaScripts/raw/release/index.xml `

If for some reason you decide not to use ReaPack; Go to this repository's 'Release' branch, download all files, copy them to your scripts directory, and then Load 'RobU - MIDI Ex Machina.lua' from the Action List in the MIDI Editor.  

I highly recommend the [ReaPack](https://reapack.com/) method though.  It makes script management easy, you're always up to date with the latest script versions, and there are a ridiculous amount of fantastic scripts available.

### Screenshots
![MIDI Note Randomizer](http://stash.reaper.fm/30594/Note%20Randomiser%20-%20RobU%20_%20MIDI%20Ex%20Machina%20-%20v1.2.1.png)
![Monophonic Sequencer](http://stash.reaper.fm/30595/Sequencer%20-%20RobU%20_%20MIDI%20Ex%20Machina%20-%20v1.2.1.png)

![Euclidean Generator](http://stash.reaper.fm/30596/Euclidean%20Generator%20-%20RobU%20_%20MIDI%20Ex%20Machina%20-%20v1.2.1.png)

### Features
* Note Randomizer
  * Scale based randomisation (including chromatic)
  * Scale note probability sliders
  * Special 'Permute' scale for randomising only selected note values
  * Force first note to scale root
  * Randomise all or selected notes (even if using Permute)
  * Octave doubler with probability slider
* Sequencer
  * Monophonic randomizing note generator
  * Preferred grid size selector
  * Grid size probability sliders
  * Accent/Velocity randomisation
  * Legato randomisation
  * Force first grid slot to contain a note
  * Pass-thru to Note Randomizer
* Euclidean Generator
  * Bjorklund algorithm
  * Preferred grid size selector
  * Slider for Pulses, Slots, and Rotation
  * Accent/Velocity randomisation
  * Pass-thru to Note Randomizer

### Work In progress
Save script state to the Reaper project file.  At present, only the scale, octave, and key, the options for randomizer, sequencer, and euclidean generator, the note and euclidean sliders are saved within the project. Closing the script resets the sequencer, velocity, accent, and legato probability sliders back to the defaults.  However, it's quite resilient, and you can switch between MIDI items without closing the script. The remaining state saving will be added shortly.

### Planned features
* Sequence Repeat (repeat a section of a sequence x number of times)
* Note Randomizer Repeat (repeat a section of randomized notes x number of times)
* Arpeggiator (current scale - Up, Down, UpDown, DownUp)
* Presets for the Euclidean generator
* Load/Save script state between Reaper projects (in progress...)
* 'Shift' sequences left/right within item (wrapped) by grid length
* Loading of ZMod ReaScales

### Known Issues
The scripts behaviour is undefined if the MIDI item is not exactly a multiple of the current grid size. If you see any weirdness, check the length of the item first and glue it if necessary.

DANGER ! It does not like Ghost/Pooled MIDI items, at all. Reaper will hang - you have been warned!

### Disclaimer
While I've done a fair bit of testing and use this in production a lot, it's highly unlikely to be bug-free but it's also highly unlikely that the script will eat your latest masterpiece (chances are it will throw an error and nothing more but see the note about Ghost/Pooled MIDI items above). Of course, you are sensible and save regularly and often anyways. :-)
However, if the shit does hit the fan then please send me a nice bug report, and I'll try to fix asap. 👍  


### Credits
 * The GUI is a fork of [Eugen2771](https://github.com/EUGEN27771)'s superb Lua GUI Template for Reaper. 
 * Persistence library by [Gerhard Roethlin](https://the-color-black.net/blog/LuaTablePersistence)
 * Bjorklund library from https://codegists.com/snippet/lua/bjorklundlua_ptrv_lua
 * Pickle table serialisation by [Steve Dekorte](http://lua-users.org/wiki/PickleTable)