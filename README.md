# ⚡ Quick Translator

A Chrome extension that lets you translate any selected text on a webpage in one click or keystroke — the result is copied straight to your clipboard, with optional visual feedback and a side panel view.

## Features

- 🖱️ **Right-click context menu** — select text, right-click, and choose "Translate to [Language]"
- ⌨️ **Keyboard shortcut** — select text and press **Alt/Option + Q** (fired via a `keydown` listener) to translate instantly
- 📋 **Auto-copy to clipboard** — every translation is copied automatically so you can paste it wherever you need
- 🔔 **On-page notifications** — success/error toasts appear in the top-right corner of the page
- 👁️ **Visual feedback** — optionally highlights the selected text while translating and on success
- 📁 **Side panel view** — keep a running view of the original and translated text, with its own copy buttons
- 🌐 **15 languages supported** — including Bengali, English, Spanish, French, German, Chinese, Japanese, Korean, Russian, Arabic, Hindi, Portuguese, Italian, Turkish, and Dutch
- 🔍 **Auto-detect source language**, or pin a specific source language
- ⚙️ **Simple settings popup** to configure source/target language and toggle features

## Screenshots
<img width="1061" height="1001" alt="2026-08-26_223119" src="https://github.com/user-attachments/assets/84a83198-3bdb-40ad-af1a-93132727e3b3" />


## How It Works

Quick Translator uses Google Translate's public web endpoint (`translate.googleapis.com`) to translate text — no API key required.

1. Select any text on a webpage
2. Translate it via the context menu or the keyboard shortcut
3. The translated text is copied to your clipboard and (optionally) shown as a highlight + notification on the page
4. If the side panel is open, both the original and translated text also appear there

## Installation

Since this extension isn't (yet) published on the Chrome Web Store, install it manually:

1. Download or clone this repository
2. Open Chrome and go to `chrome://extensions`
3. Enable **Developer mode** (top-right toggle)
4. Click **Load unpacked** and select the project folder
5. The Quick Translator icon will appear in your toolbar

## Usage

### Right-click menu
1. Highlight text on any page
2. Right-click → **Translate to [Language]**
3. The translation is copied to your clipboard, and a confirmation notification appears

### Keyboard shortcut
1. Highlight text
2. Press **Alt/Option + Q**
3. The translation is copied to your clipboard automatically

### Settings
Click the extension icon in the toolbar to open the settings popup, where you can:
- Choose a **source language** (or leave it on Auto-detect)
- Choose a **target language**
- Enable/disable the **right-click context menu**
- Enable/disable **visual feedback** (highlighting) during translation
- Enable/disable the **side panel**

### Side panel
Enabling the side panel option opens Chrome's side panel, which displays the most recent original text and its translation, each with its own "Copy" button. It stays open as you browse and updates with each new translation.

## Permissions

| Permission | Why it's needed |
|---|---|
| `storage` | Save your language and feature preferences |
| `clipboardWrite` | Copy translated text to your clipboard |
| `scripting` | Support content-script functionality |
| `contextMenus` | Add the right-click "Translate to..." option |
| `activeTab` | Interact with the current tab when triggered |
| `sidePanel` | Show the translation side panel |
| `host_permissions` (`translate.googleapis.com`, `translate.google.com`) | Send text to Google Translate's endpoint |

## Known Limitations

- Relies on the unofficial `translate.googleapis.com` endpoint, which is not guaranteed to remain stable or available indefinitely

## Contributing

Issues and pull requests are welcome. If you spot a bug or want to add a language, feel free to open a PR.

## License

This project is licensed under the [MIT License](https://github.com/habibahsan/quick-translator/blob/main/LICENSE).
