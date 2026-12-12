# CodeSnap

Turns code from your clipboard into a clean, syntax-highlighted PNG image, handy for sharing snippets on social media or in docs.

## Features

- Reads code straight from the clipboard
- Detects the language automatically (Pygments)
- Dark theme, rounded window frame and gradient background
- Colourful terminal menu built with `rich`

## Install

```bash
pip install -r requirements.txt
```

## Usage

```bash
python codesnap.py
```

1. Copy some code.
2. Pick **1** in the menu. The image is saved as a PNG next to the script.

The `yazilimlar/` folder has small sample files in several languages for trying it out.

## License

MIT
