### Description
MIDI Ex Machina is a composition tool for the Reaper MIDI Editor.  Originally released as the MIDI Note Randomizer, the latest version has expanded the feature set and now includes a Euclidean sequence generator (Bjorklund algorithm), and a monophonic random sequence generator, as well as a cheezy rebrand...

I wrote this primarily for my own needs, but if you like a little random with your riffs, you might find it useful.

If you find any bugs, or have any suggestions for features please let me know.  If it's a bug then I'll try to fix it asap; If it's an FR, and it fits with the general philosophy of the thing, then I might try to incorporate it.

MIDI Note Randomizer has been retired, so if you used it then I'd advise switching to this shiny new version.  It implements all the old functionality, and adds some some new bling.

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
  * Scale based note randomization
  * Per-note probability sliders
  * Special 'Permute' scale for randomizing only selected note values
  * Force first note to scale root
  * Randomize all or selected notes, even if using Permute
  * Octave doubling with probability slider
* Sequencer
  * Monophonic random note generator
  * Grid size selector
  * Note length probability sliders
  * Accent/Velocity randomization
  * Legato randomization
  * Force first grid slot to contain a note
  * Pass-thru to Note Randomizer
* Euclidean Generator
  * Euclidean sequence generator (Bjorklund algorithm)
  * Grid size selector
  * Sliders for number of Pulses, number of Slots, and sequence Rotation
  * Accent/Velocity randomization
  * Pass-thru to Note Randomizer
* General
  * Re-sizable interface

### Work In progress
Save script state to the Reaper project file. Almost all script state is saved in the Reaper project file, meaning that closing and reopening the script between sessions will retain any changes to the settings.  Only the Note Length sliders in the sequencer are not saved and these will reset when changing grid size. It will be added shortly.

That said, it's quite resilient, and you can switch between MIDI items without closing the script.

### Roadmap
* Load/Save script state between Reaper projects.  (in progress...)
* Reset script state to defaults
* Sequence Repeat - non-destructively repeat a section of a sequence x number of times
* 'Shift' sequences left/right within item (wrapped) by grid length
* Note Randomizer Repeat (repeat a section of randomized notes x number of times)
* Arpeggiator (current scale - Up, Down, UpDown, DownUp)
* Presets for all sections
* Custom user scales
* Loading of ZMod ReaScales

### Known Issues
The scripts behaviour is unpredictable if the MIDI item is not an exact multiple of the current grid size. If you experience any unexpected weirdness, check the length of the item first and glue it if necessary.

### DANGER ! 
It does not like Ghost/Pooled MIDI items, at all. Reaper will hang - you have been warned!

### Disclaimer
While I've done a fair bit of testing and use this in production a lot, it's highly unlikely to be bug-free but it's also highly unlikely that it will eat your latest masterpiece (chances are it will throw an error and nothing more but see the note about Ghost/Pooled MIDI items above). Of course, you are sensible and save regularly and often anyways. :-)
However, if the shit does hit the fan then please send me a nice bug report, and I'll try to fix asap. 👍  

### Credits
 * The GUI is a fork of [Eugen2771](https://github.com/EUGEN27771)'s superb Lua GUI Template for Reaper. 
 * The Persistence library is by [Gerhard Roethlin](https://the-color-black.net/blog/LuaTablePersistence)
 * The Bjorklund library is from https://codegists.com/snippet/lua/bjorklundlua_ptrv_lua
 * The Pickle table serialisation code is by [Steve Dekorte](http://lua-users.org/wiki/PickleTable) (updated for Lua 5.3 by RobU)

### Other Stuff

All other code, copyright Rob Urquhart 2016, 2017.  Licensed under the GPL version 3

If you find this script useful, and would like to buy me a beer then the internets has the answer... [Beer Donation](https://www.paypal.me/RobUrquhart)

Cheers - RobU