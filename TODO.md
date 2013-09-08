* Dereference symlinks
* Rich text in info box
* Disallow non-UTF8 text (invalidCharacters unit test)
* Fix loading of some dynamic symbols (__libc_start_main etc)
* Fix tab order in GUI
* Improve lookup (multiple addresses, names, linux-style backtraces)
* Find middle of strings when doing lookup, not just start

## Bugs
* assertion g_utf8_validate for source buffers
* The source line is not always centered in the source view
* Some server/client issue with downloading new insns?

## Done
* Fix loading of files without symbols
* Remember window size in the preferences
