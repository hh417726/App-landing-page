# Simple Fast Translation

[中文文档](README-zh.md)

A lightweight, responsive landing page for a macOS translation app. Built with pure HTML, CSS, and JavaScript — no frameworks required.

## Features

- 🎯 Responsive design for all devices
- 📱 One-click translation by selecting text
- ⌨️ Keyboard shortcut for quick translation
- 🖼️ Image carousel with touch/click navigation
- 🌐 Multi-language support
- 🔒 Fully offline, privacy-first
- 🚀 Zero external dependencies

## Tech Stack

- **Pure HTML5 / CSS3 / JavaScript** — no frameworks
- **CSS Flexbox** — flexible responsive layout
- **CSS Scroll Snap** — native carousel scrolling

## Project Structure

```
.
├── web/                # Web frontend source
│   ├── index.html      # Main landing page
│   ├── privacy.html    # Privacy policy page
│   └── images/
│       ├── app-icon.png
│       ├── screenshot-*.jpg
│       └── *-badge.svg
├── .gitignore
├── LICENSE             # MIT license
├── README.md
└── README-zh.md
```

## Getting Started

1. Clone this repository:
   ```bash
   git clone <repo-url>
   ```
2. Replace images in `web/images/`:
   - `app-icon.png` — your app icon
   - `screenshot-*.jpg` — your screenshots
   - `*-badge.svg` — store badges
3. Edit `web/index.html`:
   - App name & description
   - Download links
   - Features list
   - Contact info
   - Footer

## Customization

### 🎨 Colors
Edit the `<style>` section in `web/index.html`:
- Background: `#f8f9fa`
- Footer: `#2c3e50`
- Description text: `#666`

### 📐 Responsive Breakpoints
- **Mobile**: ≤ 768px (single column)
- **Tablet**: 769px ~ 1024px (dual column carousel)
- **Desktop**: ≥ 1025px (three column carousel)

## License

**MIT License** — see [LICENSE](LICENSE).

## Contact

- 📧 xu42.cn+simpletranslate@gmail.com
- 💬 Open an issue