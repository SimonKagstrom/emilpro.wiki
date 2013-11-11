## Release critical
* Run and check for bugs
* Download link on the web page
* Report errors with printf
* Make src pane fixed size

## GUI
* Remember size of instruction window in prefs
* Rich text in info box
* Status bar where things like network activity shows
* Fix tab order in GUI
* Correct colors: Theme setting: [stackoverflow answer](http://stackoverflow.com/questions/14887646/can-an-application-override-a-gtk-theme-for-one-property-of-one-widget)
* Add button to shift between LE/BE hexdump views
* The source line is not always centered in the source view

## Other
* HTML generator miscounts mips insns for some reason
* Implement debug logging

## Done
* List of things to help with on the web page
* Correct right arrow at in up
* Make source view expand and encoding fixed-sized
* Remove printout of "got remote insn"
* Provide disassembly hooks for AVR, SPARC, m68k, z80, yada yada in bfd-disassembly.cpp
* Fix hexview/insn encoding padding on corner cases
* Edit README.md to describe how to build, what it is etc
* Implement follow-branch-within-symbol
* Add opt-out option of statistics
* Proper argv handling
* Some server/client issue with downloading new insns? (Can't reproduce right now)
* Gui: Add label with current source file in sourceview
* Correct File/Refresh
* Disallow non-UTF8 text (invalidCharacters unit test - but now the escaping fails)
* Dual symbols in kcov?
* ARM: hide $a $d etc symbols
* Make ctrl-d focus insns/data
* Strange crash in some derived functions (very big symbol size)
* Correct the emilpro_glade.hh build bug...
* Statistics for instructions
* Implement statistics from the server (plus send architecture type)
* Check that all menu entries do something...
* Find middle of strings when doing lookup, not just start
* Implement opening of a new file if a file is already open
* Download and build binutils locally
* Close stderr to hide GTK assertion failures... (enable again via an option)
* Implement File/open...
* If multiple symbols have the same address, prefer the one which the user clicked on
* Markup in the hexview doesn't always work (I think it works now...)
* On PowerPC, almost everything is seen as an address becuase the encoding vector splits 0,(,r2,) (Partially)
* Improve lookup (multiple addresses, names, linux-style backtraces)
* assertion g_utf8_validate for source buffers
* Dereference symlinks
* Crash with some kernel modules (std::bad_alloc)
* Fix loading of files without symbols
* Remember window size in the preferences
* Fix loading of some dynamic symbols (__libc_start_main etc - synthetic symbols)