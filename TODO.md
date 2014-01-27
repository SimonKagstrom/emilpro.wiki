## Qt GUI
* Set column sizes statically
* Implement handling of the lookup bar
* Follow jump-within-functions on activation
* Implement interactive search-for-symbol-name/address
* Correct scrolling for the hex data view
* Refresh current instruction list on File/Refresh
* Remember current symbol on File/Refresh
* Remember current instruction on File/Refresh
* Save preferences on quit
* File/Refresh
* File/Open
* File/Quit
* View/Toggle data instructions
* Help/About

## Release critical
* gtk gui (or server?): Scrub away HTML from instruction info

## GUI general
* Center view on symbol when entered in location bar
* Search and find patterns in the hexview (and instructions for that matter)
* Add button to shift between LE/BE hexdump views
* Mangle names with @plt after
* Remember size of instruction window in prefs
* Highlight stuff by regexp like in dissy
* Color symbols by type

## GTK GUI
* Rich text in info box
* Source view loses highlighting after first display in a file
* Status bar where things like network activity shows
* Fix tab order in GUI
* Correct colors: Theme setting: [stackoverflow answer](http://stackoverflow.com/questions/14887646/can-an-application-override-a-gtk-theme-for-one-property-of-one-widget)
* Make lines solid (not dashed which is caused by some pixel distance in the GTK treeview lines)
* The source line is not always centered in the source view

## Infrastructure
* Add way of passing in base addresses to start the code on
* Implement debug logging
* Register representation
* Heuristics for crash dumps (pasting into the location bar)
* Reverse symbol references (call-outs from a function)
* Enable basic block handling
* Correct mangling/unmangling for libxml

## Server
* Nicer statistics generation (CSS)
* Verify all XML and warn about broken XML
* Still something strange with how MIPS timestamps are handled

## Low prio
* Binutils handles most architectures, but not all. Adding support for these requires registering another disassembler implementation.
* Thus: Add support for 6502 disassembly.