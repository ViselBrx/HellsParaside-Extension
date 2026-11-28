<div align="center">

<img src="./Assets/sagiri.jpg" alt="Sagiri from Hell's Paradise: Jigokuraku" width="250">

# 地獄楽 · Hell's Paradise Theme

A VS Code color theme collection inspired by *Hell's Paradise: Jigokuraku*.<br>
Gabimaru, Yamada Asaemon Sagiri, Yuzuriha and Tao Fa each get their own look.

![Product icons](https://img.shields.io/badge/product%20icons-included-9333EA?style=flat-square)
![License](https://img.shields.io/badge/license-MPL--2.0-EC4899?style=flat-square)

</div>

---

## Pick your fighter

| Theme | Mood | Key colors |
| --- | --- | --- |
| ⚪ **Gabimaru** | Dark charcoal, white and grey text | ![](https://img.shields.io/badge/-%23171717-171717) ![](https://img.shields.io/badge/-%23454545-454545) ![](https://img.shields.io/badge/-%23F5F5F5-F5F5F5) |
| 🔴 **Sagiri** | Graphite with deep crimson | ![](https://img.shields.io/badge/-%23101010-101010) ![](https://img.shields.io/badge/-%234A0909-4A0909) ![](https://img.shields.io/badge/-%23B91C1C-B91C1C) |
| 🟣 **Yuzuriha** | Deep purple and lavender | ![](https://img.shields.io/badge/-%232E1048-2E1048) ![](https://img.shields.io/badge/-%239333EA-9333EA) ![](https://img.shields.io/badge/-%23E9D5FF-E9D5FF) |
| 🌸 **Tao Fa** | Dark wine and pink | ![](https://img.shields.io/badge/-%23500D30-500D30) ![](https://img.shields.io/badge/-%23EC4899-EC4899) ![](https://img.shields.io/badge/-%23FCE7F3-FCE7F3) |

All four themes are dark. Each one has its own backgrounds, accents, selections, terminal colors and syntax palette.

---

## Theme previews

These screenshots show each theme with JavaScript code and the VS Code interface.

### Gabimaru

![Gabimaru theme with JavaScript code](./Assets/screens/gabimaru-theme.png)

### Sagiri

![Sagiri theme with JavaScript code](./Assets/screens/sagiri-theme.png)

### Yuzuriha

![Yuzuriha theme with JavaScript code](./Assets/screens/yuzuriha-theme.png)

### Tao Fa

![Tao Fa theme with JavaScript code](./Assets/screens/taofa-theme.png)

---

## Quick start

1. Open this repository in Visual Studio Code.
2. Press **F5** to launch an **Extension Development Host** window.
3. In that window, run **Preferences: Color Theme** (`Ctrl+K Ctrl+T`) and choose any **Hell's Paradise** theme.
4. Run **Preferences: Product Icon Theme** and choose **Hells Paraside Product Icons**.

### Install locally

```sh
npx @vscode/vsce package --githubBranch main
```

Then run **Extensions: Install from VSIX...** and select the generated `.vsix` file.
Marketplace publishing is a separate step.

---

## What gets themed

| Area | Covered |
| --- | --- |
| **Navigation** | Explorer, Activity Bar, trees, breadcrumbs, tabs |
| **Editing** | Editor, minimap, selection, search, hover and suggestion widgets |
| **Terminal** | Integrated terminal with the full 16-color ANSI palette |
| **Commands** | Title bar, Command Center, menus, Quick Pick, buttons, inputs, notifications |
| **Tooling** | Source control, diff, debugging, problems, settings, notebooks |

---

## Syntax highlighting

TextMate rules and semantic colors work together to style keywords, strings, functions, classes, types, properties, comments and more.

Code text follows each theme's identity:

| Theme | Code palette |
| --- | --- |
| **Gabimaru** | Greys |
| **Sagiri** | Warm reds |
| **Yuzuriha** | Violet |
| **Tao Fa** | Pink |

**Languages with dedicated rules:**
JavaScript · TypeScript · JSX · TSX · HTML · CSS · JSON · Python · Java · C · C++ · PHP · Dart · SQL · Markdown

> Results may vary depending on the grammar and language extension you have installed.

---

## Product icons

The optional **Hells Paraside Product Icons** theme replaces the built-in icons below. Select it through **Preferences: Product Icon Theme**.

The icons inherit their color from the active color theme. File and folder icons keep their selected file icon theme.

---

## About this extension

The four theme files in `themes/` are used directly by VS Code. The extension has no runtime dependencies or external services.

`package.json` registers the four color themes, the product icon theme, the Gabimaru extension icon, and search keywords for *Hell's Paradise*, *Jigokuraku* and its characters.

---

## Contributing

Suggestions for contrast, syntax tweaks and visual improvements are welcome. Open an issue or a pull request.

## Credits 

A fan-made collection, not affiliated with the rights holders of *Hell's Paradise: Jigokuraku*.

---

### Thank you for using this extension. Enjoy! ^^🤍
