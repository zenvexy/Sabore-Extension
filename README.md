<div align="center">

<img src="./Assets/icon.png" width="240" alt="Sabore Logo" />

# Sabore Themes

**Sabore's visual identity in three dark themes for Visual Studio Code.**

*Green, emerald, and pink to bring a new flavor to your editor.*

<br/>

![Themes](https://img.shields.io/badge/Themes-3-77D6A0?style=for-the-badge&logoColor=white)
&nbsp;
![License](https://img.shields.io/badge/License-GPL%203.0-EAA0BE?style=for-the-badge&logoColor=white)

</div>

---

## 📋 Overview

**Sabore Themes** is a color theme extension for Visual Studio Code, inspired by the Sabore project's visual identity. It brings natural colors, layered dark backgrounds, and soft accents to your development environment.

The extension also includes **Sabore Product Icons**, a set of culinary symbols designed to match all three color themes.

Choose from three palettes: **Sabore**, with dark green, coral, and gold; **Emerald Florest**, with the atmosphere of a deep forest; and **Rosewood**, a pink variation of Emerald Florest with equally deep rosewood backgrounds and the same natural syntax colors.

### ✨ Highlights

| ⚙️ | Feature |
|:------:|:--------|
| 🎨 | Three dark themes with distinct palettes |
| 🖥️ | Colors for the editor, Explorer, tabs, menus, and panels |
| 💻 | All 16 ANSI terminal colors customized |
| 🧩 | Syntax highlighting with TextMate rules and semantic tokens |
| 🌿 | Git decorations and code diff colors |
| 🍳 | Culinary product icons that follow the active theme's colors |
| 🔍 | Balanced contrast between text and backgrounds |

---

## 🎯 Project Goals

- Bring Sabore's visual identity to the development environment
- Offer three distinct palettes built around layered dark backgrounds
- Keep the editor, terminal, and interface visually consistent
- Support code readability with clear syntax colors and balanced contrast

---

## 🎨 Available Themes

<div align="center">

| Theme | Inspiration | Editor Background | Accent Color |
|:------|:------------|:-----------------:|:------------:|
| **Sabore** | Dark green, coral, and gold from Sabore's visual identity | `#1B2D27` | `#F18A7A` |
| **Emerald Florest** | A dark forest, emerald, and sage green | `#0D1B16` | `#77D6A0` |
| **Rosewood** | Emerald Florest's depth and natural syntax colors, with dark rosewood surfaces and soft pink accents | `#1B1119` | `#D68EAF` |

</div>

Syntax highlighting combines TextMate rules with semantic tokens, depending on support from the language and installed extensions.

---

## 🍳 Product Icons

**Sabore Product Icons** brings recipe books, herb leaves, spice jars, a kitchen timer, and a chef's hat to the interface. The icons use consistent outlines and inherit their colors from the active theme.

| Area | Icon |
|:-----|:-----|
| Explorer | Recipe book |
| Search | Magnifying glass with a leaf |
| Source Control | Branch with an herb leaf |
| Run and Debug | Kitchen timer with a play symbol |
| Extensions | Spice jars and an add symbol |
| Settings | Stove control dial |
| Built-in Chat | Chef's hat with a sparkle |
| Terminal | Cooking pot with a command prompt |
| Accounts | Profile with a chef's neckerchief |

To enable them, open **Preferences: Product Icon Theme** in the Command Palette and choose **Sabore Product Icons**. File icons and icons supplied directly by other extensions keep their own appearance.

---

## 📸 Screenshots

### Sabore
![Sabore](./Assets/screenshots/screenshot1.png)

### Emerald Florest
![Emerald Florest](./Assets/screenshots/screenshot2.png)
 
### Rosewood
![Rosewood](./Assets/screenshots/screenshot3.png) 

---

## 🛠️ Technologies Used

<div align="center">

| Area | Technology | Purpose |
|:-----|:-----------|:--------|
| **Editor** | ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) | Theme registration and interface customization |
| **Themes** | ![JSON](https://img.shields.io/badge/JSON-292929?style=flat-square&logo=json&logoColor=white) | Color definitions and highlighting rules |
| **Product Icons** | SVG / WOFF | Vector artwork and the bundled icon font |
| **Packaging** | `vsce` | Building the installable `.vsix` package |

</div>

Themes are defined directly in the JSON files in `themes/`. Node.js is only required to run the packaging tool.

---

## 📦 How to Build the Extension

With **Node.js 22 or later** installed, open **Windows Command Prompt (CMD) in the project folder**, where `package.json` is located.

1. Install the packaging tool once:

   ```bat
   npm install --global @vscode/vsce
   ```

2. Build the extension package:

   ```bat
   vsce package
   ```

---

## 👥 Credits

The visual identity behind these themes comes from the **Sabore** project. Its original team is:

<div align="center">

| Name | GitHub |
|:-----|:------:|
| Isabelle Borges | [![GitHub](https://img.shields.io/badge/IsabelleBorges26-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/IsabelleBorges26) |
| Maria Eduarda Urbano | [![GitHub](https://img.shields.io/badge/mariaeduardaurbano-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/mariaeduardaurbano) |
| Gabrielly Souza | [![GitHub](https://img.shields.io/badge/gabsouza05-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/gabsouza05) |
| Mirella Brolezi | [![GitHub](https://img.shields.io/badge/MIRELLA--02-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MIRELLA-02) |
| Enzo Toniato | [![GitHub](https://img.shields.io/badge/zenvexy-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/zenvexy) |
| Davi Moratório | [![GitHub](https://img.shields.io/badge/davi--lm7-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/davi-lm7) |

</div>

---

<div align="center">
  <sub>Made with ❤️ to bring Sabore's visual identity to your editor.</sub>
</div>
