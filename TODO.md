## Release critical
* Run and check for bugs
* Download link on the web page
* Make src pane fixed size
* Update README.md to describe dependencies to packages and install
* Build everything from clean state
* Source view loses highlighting after first display in a file

## GUI
* When refreshing, source files are not updated
* Remember size of instruction window in prefs
* Rich text in info box
* Status bar where things like network activity shows
* Fix tab order in GUI
* Correct colors: Theme setting: [stackoverflow answer](http://stackoverflow.com/questions/14887646/can-an-application-override-a-gtk-theme-for-one-property-of-one-widget)
* Add button to shift between LE/BE hexdump views
* The source line is not always centered in the source view
* Highlight stuff by regexp like in dissy

## Infrastructure
* Implement debug logging
* Register representation
* Heuristics for crash dumps (pasting into the location bar)
* Reverse symbol references (call-outs from a function)

## Server
* Nicer statistics generation (CSS)
* Verify all XML and warn about broken XML
