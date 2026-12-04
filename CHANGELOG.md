# Change Log

## [1.0.0]

- Fix fatal bug 'Received response while no command sent' resulting in a desynchronization between visual proof state in the editor and actual proof state within the squirrel instance.
- Lift restriction on proof execution: a user can now process several commands at a time by repeatedly using `nextProof`, even when the last command is not done processing.
- Lift the same restriction for `interpretToDot` (also lifted when combining the two commands).

## [0.8.0]
- Update grammar for syntax highlighting.
- Fix bug with error highlighting: before, if two consecutive `nextProof` (e.g. on an `include` command) resulted in first an error, and then a valid command, highlighting of error stayed.
- Fix bug displaying system declaration in yellow/orange as a warning. 

## [0.7.5]
- Fix include bug: now fetch includes in current workspace too (in addition to /path/to/squirrel/theories folder). If no workspace is active, defaults to the extension path (may changed in future update).

## [0.7.0]
- Add more decoration options
- minor bug fix

## [0.6.96]
- Fix minor bug on HTML display

## [0.6.95]
- Fix minor bug on HTML display

## [0.6.9]

- Fix bug with color of proof goals: now sets to default foreground color, instead of always white (making the proof mode unusable with a white theme).
- Fix size of webview panel so it fits in the height of the screen.

## [0.6.8]

- Update README with clearer installation instructions
- Add "VSquirrel Prover" category to commands.

## [0.6.7]

- Nested comments are now properly highlighted
- Nested comments are taken into account when searching for next command.

## [0.6.6]

- Webview now displays file name instead of path

## [0.6.5]

- Fix encoding error in communciation between LSP client and server.

## [0.6.0]

- Add setting for font size in webview.
- Update autoclosing pairs to match squirrel's syntax.

## [0.5.0]

- Explained in more detail possible errors on extension's startup.
- Implement highlighting of `admit` and `Abort` commands.
- Add two customizable colors for highlighting these two commands.
- Add settings to disable highlighting of `admit` and/or `Abort`.

## [0.2.0]

- Fix syntax highlighting, now correctly colors identifiers starting with a capital letters as identifiers.
- Fix undo issue when deleting dots in a processed proof.

## [0.1.0]

- Add support for proof processing via squirrel's interactive mode.
- Add syntaxic highlighting for squirrel's files.