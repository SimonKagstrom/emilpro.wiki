## Qt GUI
* Implement (due to bugs/limitations in the GTK version)
* Center source view around line
* Set column sizes statically
* Add target column data for instructions
* Implement jump arrow display
* Fill in symbol references
* Add lookup history
* Correct update-source-view-on-select-next-instruction
* Implement instruction info view/edit
* Implement handling of the lookup bar
* All the menus...

## GUI general
* Split out findBestSymbol from GTK implementation
* Search and find patterns in the hexview
* Add button to shift between LE/BE hexdump views
* Mangle names with @plt after
* Remember size of instruction window in prefs
* Highlight stuff by regexp like in dissy

## GTK GUI
* Source view loses highlighting after first display in a file
* Rich text in info box
* Status bar where things like network activity shows
* Fix tab order in GUI
* Correct colors: Theme setting: [stackoverflow answer](http://stackoverflow.com/questions/14887646/can-an-application-override-a-gtk-theme-for-one-property-of-one-widget)
* Make lines solid (not dashed which is caused by some pixel distance in the GTK treeview lines)
* The source line is not always centered in the source view
* Color symbols by type

## Infrastructure
* Add way of passing in base addresses to start the code on
* Implement debug logging
* Register representation
* Heuristics for crash dumps (pasting into the location bar)
* Reverse symbol references (call-outs from a function)
* Enable basic block handling

## Server
* Nicer statistics generation (CSS)
* Verify all XML and warn about broken XML
* Still something strange with how MIPS timestamps are handled

## Low prio
* Binutils handles most architectures, but not all. Adding support for these requires registering another disassembler implementation.
* Thus: Add support for 6502 disassembly.