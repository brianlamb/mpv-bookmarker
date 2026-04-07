# Bookmarker Menu for mpv v2.0

A bookmarker menu to manage all your bookmarks in MPV. This script is based on [mpv-bookmarker](https://github.com/nimatrueway/mpv-bookmark-lua-script) and has been rewritten to include a bookmarker menu, per-file portable bookmarks, tagging, and smart file search.

**Notice:** Bookmarks created with [mpv-bookmarker](https://github.com/nimatrueway/mpv-bookmark-lua-script) can be loaded by this script and will be automatically converted. However, the bookmarks created with this script are not compatible with those created with [mpv-bookmarker](https://github.com/nimatrueway/mpv-bookmark-lua-script).

## New in version 2.0

* **Per-file bookmarks** -- bookmarks are saved alongside the video as `{filename}.bookmarks.json` (e.g., `movie.mkv.bookmarks.json`). Move the video and its bookmark file together, and bookmarks just work.
* **Tags** -- add comma-separated tags to any bookmark (`t` key). Tags display inline in green in the menu.
* **Scope toggle** -- press `g` to cycle between file/global/both views.
* **Global/universal bookmarks** -- press `G` to save a bookmark to the global store. The global file (`bookmarker.json`) remains for streams/URLs and as a universal collection.
* **Auto-load** -- per-file bookmarks load automatically when a video opens.
* **Smart file search** -- if a global bookmark's file has moved, the script searches the original directory by filename (configurable).
* **Auto-migration** -- existing global bookmarks for a video are automatically copied to per-file storage the first time that video is opened.
* **Data model v3** -- bookmarks now include a `tags` field. All older bookmarks are migrated automatically.

## Installation

Copy `bookmarker-menu.lua` to the scripts folder for mpv then add the following lines to `input.conf`:

```
B script_message bookmarker-menu
b script_message bookmarker-quick-save
ctrl+b script_message bookmarker-quick-load
```

The keys are only a suggestion, and can be changed to something else.

### Scripts folder location

* **Linux/macOS:** `~/.config/mpv/scripts/`
* **Windows:** `%APPDATA%/mpv/scripts/`

### Lua version

mpv ships with built-in LuaJIT (Lua 5.1 compatible). No separate Lua installation is needed.

### Debian / Ubuntu

```bash
sudo apt install mpv
mkdir -p ~/.config/mpv/scripts
cp bookmarker-menu.lua ~/.config/mpv/scripts/
```

## Settings

Open `bookmarker-menu.lua` in a text editor to change these settings:

```lua
-- Maximum number of characters for bookmark name
local maxChar = 100
-- Number of bookmarks to be displayed per page
local bookmarksPerPage = 10
-- Whether to close the Bookmarker menu after loading a bookmark
local closeAfterLoad = true
-- Whether to close the Bookmarker menu after replacing a bookmark
local closeAfterReplace = true
-- Whether to ask for confirmation to replace a bookmark
local confirmReplace = false
-- Whether to ask for confirmation to delete a bookmark
local confirmDelete = false
-- The rate (in seconds) at which the bookmarker refreshes its interface
local rate = 1.5
-- The filename for the global bookmarks file
local bookmarkerName = "bookmarker.json"
-- Whether to save bookmarks alongside the video as {filename}.bookmarks.json
local perFileBookmarks = true
-- Whether to auto-load per-file bookmarks when a video opens
local autoLoadBookmarks = true
-- Whether to show both per-file and global bookmarks together in the menu
local showBothScopes = true
-- Whether to prompt for a custom name on every save
local promptForName = false
-- Whether to prompt for tags after saving a bookmark
local promptForTags = false
-- Fallback search mode when a global bookmark's file is not found: "none", "filename", or "fuzzy"
local fileSearchMode = "filename"
```

## Bookmark Storage

### Per-file bookmarks (default)

When `perFileBookmarks = true`, bookmarks are saved alongside the video file:

```
/path/to/movie.mkv
/path/to/movie.mkv.bookmarks.json
```

Per-file bookmark format (no `path` field needed -- the filename is the association):

```json
[
  {
    "name": "Fight scene @ 00:13:41.673",
    "pos": 821.673,
    "tags": ["favorite", "action"],
    "version": 3
  }
]
```

**Portability:** Move the video and its `.bookmarks.json` file together and bookmarks continue to work.

### Global bookmarks

The global file (`~/.config/mpv/bookmarker.json`) is used for:
* Streams and URLs (no local directory to save to)
* Bookmarks explicitly saved to global with `G`
* Universal bookmark collection across all videos

Global bookmarks include the full file path:

```json
[
  {
    "name": "Stream highlight",
    "pos": 3600.0,
    "path": "https://example.com/stream.m3u8",
    "tags": [],
    "version": 3
  }
]
```

## Usage

#### When the Bookmarker menu is closed

* *`B`*: Pull up the Bookmarker menu
* *`b`*: Quickly add a new bookmark (saves to per-file if available)
* *`ctrl+b`*: Quickly load the latest bookmark

#### When the Bookmarker menu is open

* *`B`* or `ESC`: Close the Bookmarker menu
* `UP/DOWN`: Navigate through bookmarks (hold to scroll)
* `LEFT/RIGHT`: Navigate through pages (hold to scroll)
* `ENTER`: Load the currently selected bookmark
* `DELETE`: Delete the currently selected bookmark
* `s`: Save a bookmark of the current file and position
* `shift+s`: Save a bookmark with a custom name (text input)
* `p`: Replace the currently selected bookmark with current position
* `r`: Rename the currently selected bookmark
* `f`: Change the filepath of the currently selected bookmark
* `m`: Move the currently selected bookmark in the list
* `t`: Add or edit tags on the currently selected bookmark
* `g`: Toggle scope view (file / global / both)
* `G`: Save a bookmark to the global/universal store

#### When allowing text input (Typer)

* `ESC`: Cancel and return to menu
* `ENTER`: Confirm input
* `LEFT/RIGHT`: Move cursor (hold to scroll)
* `BACKSPACE`: Remove character before cursor
* `DELETE`: Remove character after cursor
* Any text character: Type for input

For bookmark names, `%t` expands to `hh:mm:ss.mmm` and `%p` expands to raw seconds.

#### When entering tags

Tags are entered as comma-separated text. For example: `favorite, action, rewatchable`

Tags display inline in the bookmark list in green: `1: Fight scene [favorite, action]`

#### When moving bookmarks

* `ESC`: Cancel moving
* `ENTER` or `m`: Confirm move
* `s`: Save a new bookmark
* `UP/DOWN`: Navigate (hold to scroll)
* `LEFT/RIGHT`: Navigate pages (hold to scroll)

## Migration

### From v1.x

Existing bookmarks in the global `bookmarker.json` file are automatically migrated to v3 format (adding the `tags` field). When you play a video that has matching global bookmarks, they are automatically copied to a per-file bookmark file alongside the video.

### From mpv-bookmarker

Bookmarks created with [mpv-bookmarker](https://github.com/nimatrueway/mpv-bookmark-lua-script) are automatically detected and converted on first load.

## Changelog

#### Version 2.0

* Per-file bookmarks: `{filename}.bookmarks.json` saved alongside video files
* Tag support with comma-separated input and inline display
* Scope toggle (file/global/both) with `g` key
* Explicit global save with `G` key
* Auto-load bookmarks on file open
* Smart file search for moved files (global bookmarks)
* Auto-migration of existing global bookmarks to per-file
* Data model v3 with `tags` field
* Bookmark replacement now preserves tags

#### Version 1.3.1

* `DEL` button now deletes the character after the cursor instead of clearing the whole string
* Styling added for certain lines
* Currently selected line is now bold and yellow
* Typer cursor changed from `;` to a bold and yellow `|`

#### Version 1.3.0

* Added the ability to replace bookmarks with the currently playing file and position
* Bookmarks from mpv-bookmarker can now be loaded and will be automatically converted
* Certain keys are now repeated while holding the button
* Added the option to automatically close the menu after replacing a bookmark
* Added the option whether to ask for confirmation before replacing/deleting a bookmark

#### Version 1.2.0

* Added a cursor to the Typer
* Added the ability to change the filepath of a bookmark
* Changed the way filepaths are saved and loaded
* Introduced version numbers to the bookmarks for backward compatibility
* The default bookmark name now uses `media-title` instead of `filename`

#### Version 1.1.0

* Added property expansion (`%t`, `%p`) to the Typer
* Added checks and error messages for faulty behavior

#### Version 1.0.2

* Added keypad keys to the Typer

#### Version 1.0.1

* Added the option to close the bookmarker menu after loading a bookmark

#### Version 1.0.0

* Initial release
