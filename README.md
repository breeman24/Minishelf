# Minishelf
Minimal KOReader bookshelf theme plugin made for Kindle 3 Keyboard

**Version 1.0**

A compact, bookshelf-style launcher plugin for [KOReader](https://github.com/koreader/koreader), built for keyboard e-readers such as the Kindle 3. It replaces the file list with a grid of covers, a header showing the selected book, and tabs for browsing by history, series, author, genre and folder. It also includes a metadata editor that writes changes back into the EPUB itself.

Inspired by the Bookshelf plugin. A miniature bookshelf in the palm of your hand.

<p align="center">
  <img width="300" alt="Minishelf screenshot 1" src="https://github.com/user-attachments/assets/0a84a835-7be1-4eab-a416-4060b79d41f3" />
  <img width="300" alt="Minishelf screenshot 2" src="https://github.com/user-attachments/assets/1765cfb6-9c6f-4867-908c-f442ee668cb6" />
  <img width="300" alt="Minishelf screenshot 3" src="https://github.com/user-attachments/assets/773ca261-7452-4659-a34d-7b303a805218" />
  <img width="300" alt="Minishelf screenshot 4" src="https://github.com/user-attachments/assets/f2f49843-e617-40aa-8101-ac5a67a45656" />
  <img width="300" alt="Minishelf screenshot 5" src="https://github.com/user-attachments/assets/6c570159-6481-4aea-92a5-053126d48a84" />
  <img width="300" alt="Minishelf screenshot 6" src="https://github.com/user-attachments/assets/710f5dec-1fe2-4c39-8c3b-cfaf3f677cb1" /><br/><br/>
   Alternate Grid Layout (5x4)<br/>
  <img width="450" alt="Minishelf screenshot 7" src="https://github.com/user-attachments/assets/9d0429e5-7c37-40be-8a69-bb44d92ed46e" />
</p>

> **Tested on:** Kindle 3 (keyboard) running KOReader v2026.07.1. This was written with the Kindle 3 keyboard in mind so some features require specific button presses on the physical keyboard. Most features should work on newer touchscreen Kindles, but if not, it shouldn't be too difficult to set those button presses up using gestures, so any feedback to help me make those changes would be appreciated.

---

## Features

### Browsing

| Tab | What it shows |
|---|---|
| **Home** (open-book icon) | Your reading history, newest first. Falls back to all books if the history is empty. |
| **Series** | Books grouped by series, ordered by series number. |
| **Authors** | Books grouped by author and sorted by last name (see below). |
| **Genres** | Books grouped by their Tags (EPUB subjects). |
| **Folders** | Your Books folder, folder by folder, books sorted by filename. |
| **Search** (magnifier icon) | Search by words in the file path. |

- **Series, Authors and Genres** open into a list of that group's books. Back returns to the group list.
- **Authors** are filed by surname. The surname is the last capitalized word plus common prefixes (Mc, Mac, Le, La, De, Van, Von, O, and so on), so "Ursula K. Le Guin" is under L. Suffixes such as Jr. and III are ignored. A name already written as "Last, First" is used as written. A book with several authors (one per line in the Author field) appears under each. Books with no author go under "Unknown author", at the end.
- **Single-book authors** show the book's cover with the author's name under it. Selecting it opens the book directly.
- **Genres** come from the Tags field, split at line breaks, commas and semicolons. A book with several tags appears under each. Books without tags go under "No genre", at the end.
- **Wrap-around paging:** Left on the first book jumps to the last one, and Right on the last book jumps to the first. The page keys and the tab bar wrap the same way.

### Header

The selected book's cover and details show above the shelf:

- Large title (custom font supported)
- Series and number, with the author: `Series #3 | Author`
- Description
- Reading progress: bold percentage, progress bar, and **pages left** (or "Finished")

### Grid

- Layouts from 2×2 up to 6×4. The footer label (for example `4×2`) opens the layout picker.
- Covers are scaled to fill a fixed box and centre-cropped, so every cover is the same size.
- Cover quality setting: Standard, High or Max.
- A thick selection border with a white gap, bold condensed titles under each cover, and tight spacing.
- Folders and series show a `×N` count badge.

### Status bar

Book count and free space on the left, a 12-hour clock in the centre, and battery on the right, all with pixel icons. It refreshes every minute and after waking the device. No timers run while the device sleeps.

### Metadata editor

Select a book and press **Sym** (configurable). Fields: Title, Author, Series, Series #, Description, Publisher, Tags, Language and Filename.

- **EPUB:** changes are written into the book itself (its OPF metadata, with Calibre-style series fields), so there is one up-to-date copy. The file is rewritten to a temporary copy, verified, then swapped in. An optional `.bak` of the original can be kept.
- **Other formats (MOBI, AZW3 and so on):** changes go to the book's `custom_metadata.lua` sidecar, because they can't be safely written into the file from Lua.
- **Renaming:** changing the Filename renames the file and moves its `.sdr` folder, reading history and last-file entry with it.
- **Editing keys:** Up/Down choose a field, Select edits it, Left/Right move the cursor, Sym opens a character picker, Menu saves, Back cancels.

### Outside changes

If another app (Calibre for example) changes a book's metadata, Minishelf picks it up. The newest copy wins, and there is no private metadata database to get out of sync.

- The selected book is checked every 5 seconds.
- A book is re-checked when you select it, and after the device wakes or leaves USB mode.
- The changed EPUB's metadata and cover are read directly and shown straight away.

### Navigation and shortcuts

| Key | Action |
|---|---|
| Arrow keys | Move the selection or the tab focus |
| Press (Select) | Open the book, group or folder, or switch to the focused tab |
| Page forward / back | Next / previous page (wraps) |
| **Home** | On the Home tab: asks "Exit Minishelf?". On any other tab: jumps to Home. |
| **Back** | Returns to the last tab or folder you were in. It never exits. |
| **Menu** | Opens KOReader's menu on the Minishelf tab |
| **Sym** | Edit metadata for the selected book (key can be changed) |
| **Del** | Remove the selected book from Home (see below) |

### Remove from Home

Press **Del** (or use the menu entry) on the Home tab to remove a book from the list. This removes it from KOReader's reading history, so it also disappears from KOReader's own History list. The book file, your reading position and your metadata are not touched. Opening the book again puts it back at the top. It works only on the Home tab.

### Menu

Pressing **Menu** opens KOReader's own menu with a Minishelf tab (a four-book shelf icon) as its first tab. The tab exists only while Minishelf is running, and it is removed when Minishelf closes. If it can't be added, a plain button list opens instead. Entries:

- Edit metadata, Refresh metadata, and Remove from Home (selected book)
- Metadata shortcut key (press the new key to set it)
- Grid layout and Cover quality
- Set Books folder, Rescan library, Covers on/off
- Start with Minishelf / File browser
- Reopen after closing a book
- Keep .bak when writing EPUB
- Close Minishelf

### Startup behaviour

- **Start with Minishelf:** open Minishelf instead of the file browser when KOReader starts.
- **Reopen after closing a book:** return to Minishelf when you close a book, with a short delay so the file browser barely shows.
- Also available from **Tools → Minishelf**, and as the dispatcher action **Open Minishelf**.

---

## Requirements

- KOReader, tested on v2026.07.1.
- The **CoverBrowser** plugin enabled (it is on by default). Minishelf uses its book information cache for covers, series, authors and genres. Without it the grid still works, but there are no covers, and the Series, Authors and Genres tabs show a message.
- Built and tested on a keyboard device (Kindle 3). Touch support is included (tap, long-press to edit, swipe to page) but untested.

## Installation

1. Download this repository, or the latest release.
2. Copy the **`minishelf.koplugin`** folder into KOReader's `plugins` folder. On a Kindle, connect it by USB and the path is `koreader/plugins/minishelf.koplugin/`.
3. The folder must contain:
   ```
   minishelf.koplugin/
   ├── _meta.lua
   ├── main.lua
   ├── minishelf_view.lua
   ├── minishelf_editor.lua
   └── minishelf_epub.lua
   └── minishelf_lookup.lua
   └── minishelf_restart.lua
   ```
4. Eject the device and **fully restart KOReader**.
5. Open it from **Tools → Minishelf** (the top menu, Tools tab).
6. Optional: from the Minishelf menu, set **Start with: Minishelf**, and **Reopen after closing a book**.

The first time you open Series, Authors or Genres, the status bar may show "Indexing N" while CoverBrowser's cache is filled. This happens once per book.

### Books folder

Minishelf looks for `Books` inside your KOReader home folder, then in `/mnt/us/documents/Books` and `/mnt/us/Books`, and falls back to the home folder. To use a different location, choose **Menu → Set Books folder**.

### Fonts (optional)

The look in the screenshots uses extra fonts. They are not included in this repository, and each has its own license, so check it before using or redistributing a font.

| Font | Used for | Download |
|---|---|---|
| Roboto Condensed SemiBold (`roboto-condensed-semibold.ttf`) | Titles under covers | [Google Fonts](https://fonts.google.com/specimen/Roboto+Condensed) |
| Belight Script (`BelightScript.otf`) | Large title in the header | [dafont.com](https://www.dafont.com/belight-script.font) |

To install them, copy the font files into `koreader/fonts/` and fully restart KOReader. Then set the names in the constants at the top of `minishelf_view.lua`:

```lua
local LABEL_FONT = "roboto-condensed-semibold.ttf"  -- titles under covers
local BRAND_FONT = "BelightScript.otf"              -- "Minishelf" in the footer
local TITLE_FONT = "BelightScript.otf"              -- large title in the header
```

Names are case-sensitive and include the extension, so match them to your downloaded files exactly. If a font is missing or misnamed, Minishelf quietly falls back to KOReader's default fonts. Set a font constant to `nil` to use the default on purpose.

## Customization

Most appearance settings are constants at the top of `minishelf_view.lua`:

| Constant | Controls |
|---|---|
| `SEL_GAP`, `SEL_THICK` | White gap and thickness of the selection border |
| `LABEL_SIZE`, `LABEL_LIFT` | Size of the title under covers, and how far it is pulled up |
| `STATUS_SIZE` | Status bar text size |
| `TITLE_SIZE`, `TITLE_RAISE`, `TITLE_TIGHTEN` | Header title size and spacing above and below it |
| `HEADER_FRAC` | Header height as a share of the screen |
| `TAB_H`, `TAB_GAP_TOP`, `TAB_GAP_BOTTOM` | Tab bar thickness and the gaps around it |
| `POLL_SECS` | How often the selected book is checked for outside changes |
| `LAYOUTS` | The grid sizes offered in the picker |
| `NAME_PREFIXES`, `NAME_SUFFIXES` | Words used when filing authors by surname |
| `REMOVE_KEYS` | Key names that remove a book from Home |

Settings you change from the menu are saved in `koreader/settings/minishelf.lua`. The menu icon is written to `koreader/icons/minishelf.svg` the first time the menu opens.

## Notes and limitations

- **Back up your library before editing metadata.** Saving an EPUB rewrites the file. It writes to a temporary copy and verifies it first, but this has only been tested on one device and one library. Turn on **Keep .bak** if you want the original kept each time.
- **Non-EPUB formats** keep edits in the sidecar, not in the file.
- **Authors** are split only on line breaks, not commas. A field written as `A, B` counts as one author. Put each author on their own line. Capitalization matters, so `Greg Bear` and `greg bear` are separate authors.
- **Genres** use the Tags field as it is. Values like `Fiction / Fantasy` stay as one genre.
- **Pages left** comes from the page count KOReader saved when you last read the book. For EPUBs this depends on your font and layout settings, so it can be off until you reopen the book.
- **Remove from Home** also removes the book from KOReader's History list.
- **Menu tab:** the Minishelf tab is added as KOReader's first menu tab so that its highlight matches. KOReader's normal tabs sit one place to the right while Minishelf is open, and return to normal when it closes.
- **Dense grids** (for example 6×4) draw up to 24 covers per page and may feel slower on low-memory devices.
- **Tested on one device only** (Kindle 3). See the note at the top, and please report what you find on others.

## Troubleshooting

- **Plugin doesn't appear:** check that the folder is named exactly `minishelf.koplugin` and sits directly in `koreader/plugins/`, then restart KOReader fully.
- **"Error loading module" at startup:** a file is missing or was edited with a syntax error. Check the log (`koreader/crash.log`) for the line number.
- **No covers, or empty Series/Authors/Genres:** make sure the CoverBrowser plugin is enabled. Then use **Menu → Rescan library**.
- **A font doesn't change:** check the file name (case-sensitive), that the file is directly in `koreader/fonts/`, and that KOReader was fully restarted.
- **A shortcut key does nothing:** every key press is logged as `Minishelf key: <name>` in the log. Use the name it reports.
- **Stale tile after editing a book elsewhere:** the selected book refreshes within a few seconds. Other books refresh when you select them. **Menu → Rescan library** refreshes everything.

## Reporting problems and testing on other devices

If you try Minishelf on a device other than the Kindle 3, please open an issue with:

- your device model and KOReader version
- whether you use keys or touch
- what worked, what didn't, and any relevant lines from `koreader/crash.log`

## AI assistance

This project was coded with assistance from Claude Sonnet 5.5 (Anthropic). The design decisions, testing on a real Kindle 3 and the final choices were made by the author. All code was tested on the device by the author, and bug reports are welcome.

## Credits

Inspired by the [Bookshelf plugin for KOReader](https://github.com/AndyHazz/bookshelf.koplugin). Built for [KOReader](https://github.com/koreader/koreader).

## License

MIT [LICENSE](https://github.com/breeman24/Minishelf/blob/main/LICENSE)
