# ISPF Edit commands → IDz HLASM Editor equivalents

IBM Developer for z/OS (IDz) has a second, distinct editor for Assembler
besides LPEX: the Eclipse-native **HLASM Editor** (`HLASMEditor` in
[`ISPF-IDz-mapping.bib`](ISPF-IDz-mapping.bib)). It has no ISPF
personality: no command line and no prefix commands. Most equivalents are
keys, menu actions and preferences.

This page covers the whole editor: what IBM added for HLASM and what it
inherits from Eclipse. The first two tables are keyed by ISPF command and
list every one; the tables after them list what the editor does that has
no ISPF Edit command.

The **Source** column says where each entry comes from:

- **IBM**: the IDz 18.0 documentation (`HLASMEditor`, `IDzEditorFeatures`)
- **Eclipse**: the Eclipse text editor and workbench (`EclipseKeys`,
  `EclipseTextEditor`, `EclipseTextPrefs`, `EclipseHistory`)
- **IBM: no**: IBM's feature table or list of limitations says that the
  HLASM Editor does not have it

Eclipse entries come from Eclipse's documentation and source and have not
been tried in IDz. Keys are the Windows defaults; IDz may be built on a
different Eclipse release, so press `Ctrl+Shift+L` in the editor for the
keys that are active. Where both the equivalent and the source are blank,
none of these sources documents one; that does not prove there is none.

Links verified 2026-12-18.

## Primary commands

| ISPF command | HLASM Editor equivalent | Source | Notes |
|---|---|---|---|
| AUTOLIST | | | |
| AUTONUM | | IBM: no | No sequence number support |
| AUTOSAVE | | IBM: no | |
| BOUNDS | | | Block selection (`Alt+Shift+A`) limits one edit to a range of columns; there are no standing bounds |
| BROWSE | Browse action | IBM | Opens the file read-only |
| BUILTIN | | | |
| CANCEL | Close (`Ctrl+W`), declining to save; File > Revert | Eclipse | Revert returns to the last saved state and leaves the file open |
| CAPS | To Upper Case (`Ctrl+Shift+X`); Save Actions preferences | Eclipse, IBM | The save actions uppercase instruction statements, comment statements or both, when the file is saved rather than as it is typed |
| CHANGE | Find/Replace (`Ctrl+F`) | Eclipse | Case, whole word, regular expression, selection only, replace all |
| COMPARE | Quick Diff; Compare Current With Revision in the History view | Eclipse | Quick Diff marks changed lines against the version on disk. IBM's feature table says no to File Compare for this editor |
| COPY | | | Copies in another member: open it, then copy and paste |
| CREATE | Save As | Eclipse | Saves the whole file, not a range of lines |
| CUT | Cut (`Ctrl+X`) or Copy (`Ctrl+C`) | Eclipse | ISPF has named clipboards; Eclipse has the one system clipboard |
| DEFINE | | | |
| DELETE | Delete Line (`Ctrl+D`); `Delete` on a selection | Eclipse | |
| EDIT | Open the other file in its own tab | Eclipse | |
| EDITSET | Window > Preferences | IBM, Eclipse | |
| END | Close (`Ctrl+W` or `Ctrl+F4`) | Eclipse | |
| EXCLUDE | | IBM: no | No folding, expanding or collapsing |
| FIND | Find/Replace (`Ctrl+F`); Incremental Find (`Ctrl+J`, reverse `Ctrl+Shift+J`) | Eclipse | See also Find References below |
| FLIP | | IBM: no | No excluded lines |
| HEX | | IBM: no | |
| HIDE | | IBM: no | No excluded lines |
| HILITE | Syntax coloring | IBM | Not configurable |
| IMACRO | | | |
| LEVEL | | | |
| LOCATE | Go to Line (`Ctrl+L`); Outline view | Eclipse, IBM | The Outline view finds symbols and sections by name |
| MODEL | | IBM: no | No templates |
| MOVE | | | Moves in another member; see COPY |
| NONUMBER | | IBM: no | No sequence number support |
| NOTES | | | |
| NULLS | | | |
| NUMBER | | IBM: no | No sequence number support. Show Line Numbers displays relative line numbers and stores nothing in the file |
| PACK | | | |
| PASTE | Paste (`Ctrl+V`) | Eclipse | |
| PRESERVE | Clear *Remove trailing whitespace* in Save Actions | IBM | Partial: a save action, with no documented connection to record format |
| PROFILE | HLASM > Editor preferences; General > Editors > Text Editors | IBM, Eclipse | One set of preferences, not one for each data set type |
| RCHANGE | Replace in the Find/Replace dialog | Eclipse | |
| RECOVERY | Local History | Eclipse | Keeps a copy at each save of a workspace file, not of unsaved changes |
| RENUM | | IBM: no | |
| REPLACE | Save As, over an existing file | Eclipse | Saves the whole file, not a range of lines |
| RESET | | | |
| RFIND | Find Next (`Ctrl+K`); Find Previous (`Ctrl+Shift+K`) | Eclipse | Looks for the selected text |
| RMACRO | | | |
| SAVE | Save (`Ctrl+S`); Save All (`Ctrl+Shift+S`) | Eclipse | IBM: warns before truncating lines longer than the record length |
| SETUNDO | *Undo history size* preference | Eclipse | Default 200 |
| SORT | | | |
| STATS | | | |
| SUBMIT | | IBM: no | |
| TABS | *Custom tab stops* preference | IBM | Default 10 16 40 72 |
| UNDO | Undo (`Ctrl+Z`) | Eclipse | Redo is `Ctrl+Y` |
| UNNUMBER | | IBM: no | |
| VERSION | | | |
| VIEW | View mode | IBM | For MVS files |

## Line commands

| ISPF command | HLASM Editor equivalent | Source | Notes |
|---|---|---|---|
| ( | Shift Left (`Shift+Tab`) | Eclipse | Shifts by one indent unit, not by a given number of columns; select whole lines first |
| ) | Shift Right (`Tab`) | Eclipse | Same |
| < | Shift Left (`Shift+Tab`) | Eclipse | Same; no protection against loss of data is documented |
| > | Shift Right (`Tab`) | Eclipse | Same |
| A, AK | Place the cursor, then Paste (`Ctrl+V`) | Eclipse | |
| B, BK | Place the cursor, then Paste (`Ctrl+V`) | Eclipse | |
| BOUNDS | | | See the primary command |
| C, CC | Copy (`Ctrl+C`); Copy Lines (`Ctrl+Alt+Down`) | Eclipse | Copy Lines puts the copy next to the original |
| COLS | Horizontal ruler; column in the status bar; column indicator line | IBM | |
| D, DD | Delete Line (`Ctrl+D`) | Eclipse | |
| F | | IBM: no | No excluded lines |
| I | Insert Line Below (`Shift+Enter`); Insert Line Above (`Ctrl+Shift+Enter`) | Eclipse | |
| L | | IBM: no | No excluded lines |
| LC, LCC | To Lower Case (`Ctrl+Shift+Y`) | Eclipse | Acts on the selection |
| M, MM | Move Lines Up, Down (`Alt+Up`, `Alt+Down`); Cut, then Paste | Eclipse | |
| MASK | | | |
| MD | | | |
| O, OK | | | |
| R, RR | Copy Lines (`Ctrl+Alt+Down`); Duplicate Lines (`Ctrl+Alt+Up`) | Eclipse | One copy each time |
| S | | IBM: no | No excluded lines |
| TABS | *Custom tab stops* preference | IBM | |
| TE | Type or paste | Eclipse | |
| TF | | | Toggle Word Wrap (`Alt+Shift+Y`) affects the display only |
| TS | Place the cursor and press `Enter` | Eclipse | Join Lines (`Ctrl+Alt+J`) does the reverse |
| UC, UCC | To Upper Case (`Ctrl+Shift+X`) | Eclipse | Acts on the selection |
| X, XX | | IBM: no | No folding, expanding or collapsing |

## Features with no ISPF Edit command

### HLASM Editor features (IBM)

| Feature | How | What it does |
|---|---|---|
| Content assist | `Ctrl+Space` | Suggests symbols, instructions, `SYS1.MACLIB` macros, and local and remote custom macros |
| Find References | `Ctrl+Shift+G` | Lists the other occurrences of the selected element in the Search view and highlights them |
| Open Declaration | `F3` or `Ctrl`+click | Opens the definition of a symbol, copy member or macro; not of symbols declared in macros |
| Hover help | Point at the name | Describes symbols, instructions, copy members and macros |
| Outline view | Click an entry | Navigates by macro, CSECT, DSECT, RSECT, COM, LOCTR, branch target and symbol |
| Real-time syntax checking | Automatic; *Disable problems* turns it off | Marks missing copy members, misplaced continuations, wrong number of machine-instruction operands and unknown macros |
| Toggle Line Comment | `Ctrl+Shift+C` | Comments or uncomments the selected lines; no block comments |
| Margins | HLASM > Editor preferences | Draws the chosen margin lines |
| z/OS Macros Version | HLASM > Editor preferences | Chooses the z/OS release for macro support |
| File locking | Automatic | Opens an MVS file read-only, with a warning, when it is locked |

### Editing and navigation (Eclipse)

| Feature | Key |
|---|---|
| Toggle Block Selection | `Alt+Shift+A` |
| Toggle Word Wrap | `Alt+Shift+Y` |
| Toggle Overwrite | `Insert` |
| Show Whitespace Characters | Toolbar |
| Select All | `Ctrl+A` |
| Word Completion | `Alt+/` |
| Join Lines | `Ctrl+Alt+J` |
| Delete Next Word, Previous Word | `Ctrl+Delete`, `Ctrl+Backspace` |
| Delete to End of Line | `Ctrl+Shift+Delete` |
| Next Word, Previous Word | `Ctrl+Right`, `Ctrl+Left` |
| Text Start, Text End | `Ctrl+Home`, `Ctrl+End` |
| Scroll Line Up, Down | `Ctrl+Up`, `Ctrl+Down` |
| Previous, Next Edit Location | `Ctrl+Alt+Left` (or `Ctrl+Q`), `Ctrl+Alt+Right` |
| Backward, Forward History | `Alt+Left`, `Alt+Right` |
| Next, Previous annotation (such as an error) | `Ctrl+.`, `Ctrl+,` |
| Show Tooltip Description | `F2` |
| Multiple selections | No default key |
| Remove Trailing Whitespace | No default key; also an IBM save action |
| Convert Line Delimiters | No default key; IBM lists line break conversions as unsupported |
| Zoom In, Zoom Out | `Ctrl++`, `Ctrl+-` |
| Print | `Ctrl+P` |
| Search dialog | `Ctrl+H` |
| Show active key bindings | `Ctrl+Shift+L` |

### Features that IBM says this editor lacks

Autosave, bidirectional text, bookmarks, DBCS, File Compare, folding,
mark occurrences, matching parentheses, quick fixes, quick outline,
rename, source formatting, task tags and templates. IBM's feature table
also says no to "Search Text in File" without explaining the entry;
Eclipse's Find/Replace is a function of its text editors generally.
