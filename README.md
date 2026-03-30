# Cheat Sheet Viewer

A lightweight, single-file web app that turns a plain text file into a navigable cheat sheet with sidebar navigation, search, and optional bilingual support.

## Features

- **Emoji-based markup** — structure your notes with `⭐` (sections), `🟡` (sub-sections), and `🔸` (sub-sub-sections)
- **Sidebar navigation** — collapsible sections with search filtering
- **Bilingual support** — toggle between languages using flag markers (e.g. `🇫🇷`, `🏴󠁧󠁢󠁥󠁮󠁧󠁿`)
- **Zero dependencies** — a single HTML file, no build step

## Quick Start

1. Place `index.html` and your `.txt` file in the same folder
2. Start a local server:
   ```bash
   python3 -m http.server
   ```
3. Open `http://localhost:8000` in your browser

## Text File Format

```
⭐ Section Title
Some introductory text for the section.

🟡 Sub-section Title
Content for this sub-section.

🔸 Child Item
Content for this child item.
```

### Language Blocks

Prefix a line with a language marker to create a language-specific block:

```
🇫🇷 Ce texte s'affiche en français.
🏴󠁧󠁢󠁥󠁮󠁧󠁿 This text shows in English.
```

Text without a language marker is displayed as neutral content (always visible).

## Configuration

Edit the `CONFIG` object at the top of `index.html`:

- `fileUrl` — path to your text file
- `markers` — customize the section/sub-section/child emoji markers
- `languages` — define language markers and labels, or set to `[]` to disable

## Example

A `sample.txt` file is included to demonstrate the format and features.
