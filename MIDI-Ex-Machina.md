### Description
MIDI Ex Machina is a composition tool for the Reaper MIDI Editor.  Created originally as the MIDI Note Randomiser, the latest version has expanded and, it now  includes a Euclidean sequence generator (Bjorklund algorithm), and a monophonic randomising sequencer, as well as a redundant rebrand...

Written mainly for personal use, I decided to release it into the wild in the hope that someone finds it useful.  If you find any bugs, or have any suggestions for features please let me know and, if it's the former I'll try to fix it, or if it's the latter and it fits with the general philosophy of the thing, then I might try to incorporate it.

MIDI Note Randomiser has been retired, so if you used it then I'd advise switching to the new version.  It implements all the old functionality, and adds some new features.

### Screenshots
![MIDI Note Randomiser](http://stash.reaper.fm/30594/Note%20Randomiser%20-%20RobU%20_%20MIDI%20Ex%20Machina%20-%20v1.2.1.png)
![Monophonic Sequencer](http://stash.reaper.fm/30595/Sequencer%20-%20RobU%20_%20MIDI%20Ex%20Machina%20-%20v1.2.1.png)

![Euclidean Generator](http://stash.reaper.fm/30596/Euclidean%20Generator%20-%20RobU%20_%20MIDI%20Ex%20Machina%20-%20v1.2.1.png) in progress

### To do...
Save script state to the Reaper project file.  At present, closing the script resets everything back to the defaults.

### Planned features
* Sequencer/Randomiser 'Repeat' function (repeat a section of a sequence x number of times)
* Arpeggiator
* Loading of ZMod ReaScales
* Load/Save script state between Reaper projects

### Known Issues
The scripts behaviour is undefined if the MIDI item is not exactly a multiple of the current grid size. If you see any weirdness, check the length of the item first and glue it if necessary.

