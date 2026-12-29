# Photo Renamer

Rename your photos to match a photography competition's file name format, right in the browser.

**Live site:** https://shadman-11.github.io/Photo-Renamer/

## Why

Every competition asks for a different file name format. Renaming each photo by hand is slow and easy to get wrong.

## Features

- Custom name format using placeholders
- Save formats and reuse them later
- Rename several photos at once
- Live preview of each new name
- Download one by one, or all together as a ZIP
- The image is not resized, compressed or re-encoded
- Photos are not uploaded anywhere; renaming happens on your device

## How to use

1. Enter the name format, for example `{name}_{roll}_{title}_{no}`.
2. Fill in your details.
3. Choose or drag in your photos.
4. Type a title for each photo.
5. Check the new names, then download.

## Placeholders

| Placeholder | Meaning |
|---|---|
| `{name}` | Your name |
| `{roll}` | Roll or ID |
| `{dept}` | Department |
| `{inst}` | Institution |
| `{category}` | Photo category |
| `{title}` | Photo title |
| `{no}` | Serial number (01, 02, ...) |
| `{original}` | Original file name |

The file extension is kept as it is. If two photos get the same name, a number is added to the second one.

## Privacy

Your details and saved formats are stored only in your browser's local storage. The page loads a font from Google Fonts and the JSZip library from cdnjs.

## Built with

HTML, CSS, JavaScript and [JSZip](https://stuk.github.io/jszip/).

## Author

Md Shadman Sami, CSE, KUET
