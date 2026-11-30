# OneNote Ferry 1.1.4

## Changes

- Table cells keep their lines. Everything in a cell (several paragraphs, list items, pictures, files, handwriting) used to be joined into one line; now each is on a line of its own, separated by `<br>`, since a Markdown table cannot break a line otherwise. List items in a cell keep their bullet or number, and what is under a list item is indented. The text in the cells is unchanged.
- Every tag on a paragraph is shown. A paragraph with several tags showed only the first; now each of its tags shows its symbol, each symbol once. Tags other than To Do, star, question mark, exclamation mark and light bulb were left out without notice; they are now written as 🏷️ with their name, such as 🏷️〔Contact〕.
- A line break inside a paragraph (Shift+Enter in OneNote) is now a line break. Outside tables it was written as an unseen character, so the two lines ran together.

## Fixes

- Highlighter strokes on pictures in text boxes: when working out where a picture sits, line breaks inside the paragraphs above it are now counted as lines, and a table cell with more than one line makes the place of a picture below the table unsure, so its strokes go into a folded copy instead of being drawn where they may not belong. On the notebooks we test with, no drawing changed.

## Notes imported before

- Checking for updates rewrites only the pages you changed in OneNote, so the other pages keep the old layout. To get the new layout in a section, open the update window, click the section marked `No changes` so that it shows `Convert again`, and update. Pages you edited in Obsidian are left as they are.

## Requirements

- Obsidian 1.13 or later, on a computer (not on phones or tablets). With an older Obsidian, Obsidian offers OneNote Ferry 1.0.1 instead.

## Release assets

This release includes the Obsidian plugin assets:

- `main.js`
- `manifest.json`
- `styles.css`
