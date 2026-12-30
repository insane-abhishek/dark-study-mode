# 🌙 Dark Study Mode — Chrome Extension

Reduce glare from bright lecture videos and white-background PDFs. Automatically applies GPU-accelerated dark mode filters so you can study comfortably in a dark environment.

---

## Features

| Feature | Description |
|---|---|
| **Video Dark Mode** | Inverts bright lecture slides in `<video>` elements across YouTube, Coursera, Udemy, and more |
| **PDF Dark Mode** | Detects embedded PDFs (`<embed>`, `<iframe>`, `<object>`) and applies color inversion |
| **Keyboard Shortcut** | Assign your own shortcut to toggle video dark mode across enabled sites |
| **Site Blacklist** | Disable the extension on specific domains via the popup |
| **Persistent Settings** | All preferences stored with `chrome.storage.sync` |

---

## Installation (Developer / Unpacked)

1. **Download or clone** this project to your computer.

2. Open **Google Chrome** and navigate to:
   ```
   chrome://extensions/
   ```

3. Enable **Developer mode** (toggle in the top-right corner).

4. Click **"Load unpacked"**.

5. Select the `dark-study-mode/` folder (the one containing `manifest.json`).

6. The extension icon will appear in your toolbar. Pin it for easy access.

---

## Testing

### Video Dark Mode
1. Go to [youtube.com](https://youtube.com) and play any lecture/presentation video.
2. Video dark mode starts off on a fresh installation. Assign a shortcut as described below.
3. Press the shortcut to apply the video filter.
4. Move the pointer over and away from the video. The filter should stay on.
5. Press the same shortcut again to restore the original colors. PDF mode stays unchanged.

### PDF Dark Mode
1. Open any page with an embedded PDF (e.g., a Google Docs PDF viewer or a site with `<embed src="file.pdf">`).
2. The PDF should appear with inverted colors for dark-mode reading.

### Popup Controls
1. Click the extension icon in the toolbar.
2. Toggle **Video Dark Mode** on/off.
3. Toggle **PDF Dark Mode** on/off.
4. Toggle **Disable on This Site** to blacklist/whitelist the current domain.

### Keyboard Shortcut
- In Chrome, click **Set shortcut** in the popup or open `chrome://extensions/shortcuts`.
- In Firefox, open `about:addons` → gear menu → **Manage Extension Shortcuts**.
- Find **Dark Study Mode → Toggle Video Dark Mode** and enter an available key combination.
- Reopen the popup to see the assigned shortcut. The video setting persists across tabs and browser restarts.

---

## Publishing to Chrome Web Store

1. **Prepare assets:**
   - 128×128 icon (already included)
   - At least one 1280×800 or 640×400 screenshot
   - A short description (40 chars) and detailed description

2. **Create a ZIP** of the `dark-study-mode/` folder:
   ```bash
   zip -r dark-study-mode.zip dark-study-mode/
   ```

3. Go to the [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole).

4. Pay the one-time **$5 developer registration fee** (if you haven't already).

5. Click **"New Item"**, upload the ZIP, fill in listing details, and submit for review.

6. Review typically takes **1–3 business days**.

---

## Publishing to Firefox Add-ons (AMO)

The extension is compatible with Firefox (uses the `browser` API polyfill and includes `browser_specific_settings` in `manifest.json`).

1. **Package the extension:**
   ```bash
   zip -r dark-study-mode-firefox.zip dark-study-mode/ -x "*.git*"
   ```

2. Go to the [Firefox Add-on Developer Hub](https://addons.mozilla.org/en-US/developers/).
3. Click **Submit a New Add-on**.
4. Choose how to distribute (On this site or On your own).
5. Upload the `dark-study-mode-firefox.zip` file.
6. Firefox will run automated validation. Once passed, submit for review.

---

## Project Structure

```
dark-study-mode/
├── manifest.json      # MV3 extension manifest
├── background.js      # Service worker (shortcuts, badge, defaults)
├── content.js         # Content script (filters, detection, observer)
├── content.css        # GPU-accelerated filter CSS classes
├── popup.html         # Popup UI markup
├── popup.js           # Popup logic and storage management
├── popup.css          # Dark-themed popup styles
├── README.md          # This file
└── icons/
    ├── icon16.png     # Toolbar icon (16×16)
    ├── icon48.png     # Extensions page icon (48×48)
    └── icon128.png    # Web Store / install icon (128×128)
```

---

## Technical Notes

- **GPU Acceleration**: Filters use `will-change: filter` and `transform: translateZ(0)` to ensure GPU compositing.
- **MutationObserver**: Efficiently watches for dynamically loaded video/PDF elements without polling.
- **No Performance Impact**: Filters are CSS-only; no canvas manipulation or frame-by-frame processing.
- **Manifest V3**: Uses the modern service worker architecture (no persistent background page).

---

## License

MIT — free to use, modify, and distribute.
