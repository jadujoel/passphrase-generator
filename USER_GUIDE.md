# Passphrase Generator — User Guide

## Overview

A web-based passphrase generator that creates long, random passwords using real English words. Passphrases are easier to remember yet harder to crack than traditional passwords.

## Getting Started

```bash
# Install dependencies
bun install

# Start development server (with HMR)
bun dev

# Production start
bun start

# Build for production
bun run build
```

## Features

### Generate Passphrases
A new passphrase is generated automatically when you open the app or change any option. Click the **dice icon** (🎲) to regenerate at any time.

### Word Count
Use the **slider** to choose between 3 and 12 words. More words = stronger passphrase.

### Capitalize
Toggle the **Capitals** checkbox to capitalize the first letter of each word (e.g., `Horse-Brick-Flame` vs `horse-brick-flame`).

### Include Numbers
Toggle the **Numbers** checkbox to append a random digit to one of the words (e.g., `Horse-Brick7-Flame`).

### Separator
Choose from six separator characters:
| Button | Character |
|--------|-----------|
| `-`    | Hyphen    |
| `.`    | Period    |
| `_`    | Underscore|
| `!`    | Exclamation |
| `?`    | Question mark |
| `␣`    | Space     |

### Strength Indicator
A color-coded bar and label show the estimated strength:
- 🔴 **Weak** — fewer than ~40 bits of entropy
- 🟡 **Fair** — ~40–60 bits
- 🟢 **Strong** — ~60–80 bits
- 🟢 **Very Strong** — 80+ bits

### Copy to Clipboard
Click the yellow **Copy** button to copy the passphrase. The button turns green and shows "Copied!" for confirmation.

### Show / Hide
Click the **eye icon** (👁) to toggle passphrase visibility. When hidden, characters are replaced with bullets (•).

## Security Notes

- Words are selected using the browser's `crypto.getRandomValues()` — a cryptographically secure random number generator.
- No passphrase is ever sent to a server; everything runs client-side.
- The wordlist contains ~1,500 common English words.
