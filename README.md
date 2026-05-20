# Hermes VS Code Dark Theme Pack

**Three premium dark themes for VS Code — one perfect for every mood.**

---

## 🦉 Hermes Night Owl

A deep purple-and-blue theme inspired by late-night coding sessions. The dark indigo background (`#011627`) paired with vibrant blues, purples, and warm accents creates a highly readable, eye-strain-reducing environment.

**Screenshot Description:**
![Hermes Night Owl Screenshot](https://via.placeholder.com/800x500/011627/82aaff?text=Hermes+Night+Owl+Theme)
*Preview shows a TypeScript file with indigo background, blue function names (#82aaff), purple keywords (#c792ea), green strings (#addb67), and orange numbers (#f78c6c). The sidebar and activity bar use a slightly darker shade (#011113) with a blue accent border.*

**Key Colors:**
- Background: `#011627`
- Foreground: `#d6deeb`
- Accent: `#82aaff` (blue), `#c792ea` (purple)
- Strings: `#addb67`
- Numbers: `#f78c6c`

**Best for:** JavaScript, TypeScript, Python, React, Vue, and general-purpose development

---

## 🌿 Hermes Matrix Code

A green-on-black theme inspired by the Matrix films. Every element glows in shades of green — from deep forest shadows to bright neon highlights — on a pure black background (`#000804`).

**Screenshot Description:**
![Hermes Matrix Code Screenshot](https://via.placeholder.com/800x500/000804/00ff48?text=Hermes+Matrix+Code+Theme)
*Preview shows a Python file on a near-black background. Keywords glow bold neon green (#00ff48), strings are soft mint (#99ffbb), functions are bright green (#66ffaa), and types are pale green-white (#ccffdd). The sidebar and activity bar fade into the darkness with subtle green borders.*

**Key Colors:**
- Background: `#000804`
- Foreground: `#00cc41`
- Accent: `#00ff48` (neon green), `#33ff77`
- Strings: `#99ffbb`
- Comments: `#004d1a`

**Best for:** Python, terminal work, cybersecurity, late-night hackers, Matrix fans

---

## 🔥 Hermes Ember Glow

A warm amber-orange dark theme that feels like coding by a fireplace. Rich earthy browns blend with glowing amber, orange, and golden highlights on a deep warm background (`#1a0f0a`).

**Screenshot Description:**
![Hermes Ember Glow Screenshot](https://via.placeholder.com/800x500/1a0f0a/ff8844?text=Hermes+Ember+Glow+Theme)
*Preview shows a Go file with a warm dark brown background (#1a0f0a). Keywords glow orange (#ff8844), functions are golden (#ffaa66), strings are warm tan (#e8a87c), and types are soft cream (#f7d9a8). The sidebar uses a darker brown (#140c08) with amber borders.*

**Key Colors:**
- Background: `#1a0f0a`
- Foreground: `#e8c9a0`
- Accent: `#ff8844` (orange), `#ffaa66` (gold)
- Strings: `#e8a87c`
- Comments: `#6b4730`

**Best for:** Go, Rust, C/C++, Java, evening coding sessions

---

## 📦 Installation

### Option 1: Manual Installation
1. Download all `.json` theme files
2. Place them in your VS Code extensions folder: `~/.vscode/extensions/` or `~/.vscode/extensions/your-theme-folder/themes/`
3. Create a `package.json` in the theme folder (see below)

### Option 2: Package as Extension
Create a `package.json`:
```json
{
  "name": "hermes-dark-theme-pack",
  "displayName": "Hermes Dark Theme Pack",
  "description": "3 premium dark themes: Night Owl, Matrix Code, Ember Glow",
  "version": "1.0.0",
  "publisher": "hermes",
  "engines": { "vscode": "^1.60.0" },
  "categories": ["Themes"],
  "contributes": {
    "themes": [
      { "label": "Hermes Night Owl", "uiTheme": "vs-dark", "path": "./themes/theme-night-owl.json" },
      { "label": "Hermes Matrix Code", "uiTheme": "vs-dark", "path": "./themes/theme-matrix.json" },
      { "label": "Hermes Ember Glow", "uiTheme": "vs-dark", "path": "./themes/theme-ember.json" }
    ]
  }
}
```

### Option 3: Install from VSIX
Package with `vsce package` and install via Extensions > ⋮ > Install from VSIX.

---

## 💖 Support

If you enjoy these themes, consider buying me a coffee:

**[PayPal.Me — paypal.me/quisware/3](https://paypal.me/quisware/3)**

Your support helps create more themes and tools for the developer community!

---

## 📄 License

MIT — use freely, modify, and share.
