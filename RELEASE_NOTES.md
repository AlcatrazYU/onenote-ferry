# OneNote Ferry 1.1.3

Pages and attachments are converted exactly as with 1.1.2.

## Changes

- When you import from OneDrive and the target folder already has a folder with a notebook's name that the plugin did not import, the notebook is now imported as "Name (2)" next to it, and that folder is left as it is. The import window says so. Before, the notebook could not be ticked. Notebooks from a folder downloaded from the OneDrive website, a zip or a `.onepkg` are found by their names, so for them nothing changes: choose another target folder, or rename that folder first.
- The settings now say that the download cache is shared by all vaults on this computer, so clearing it in one vault clears it for all of them. Clear it when no vault is importing or checking for updates.

## Fixes

- While the import window cannot tell yet how far it is, the sliding part of its progress bar now stays inside the bar.
- In a notebook imported as "Name (2)", links to its sections keep working after a check for updates writes a page again. A check for updates no longer takes "(2)" for a rename in OneNote when the conversion report has been deleted.

## Requirements

- Obsidian 1.13 or later, on a computer (not on phones or tablets). With an older Obsidian, Obsidian offers OneNote Ferry 1.0.1 instead.

## Release assets

This release includes the Obsidian plugin assets:

- `main.js`
- `manifest.json`
- `styles.css`
