# Mahakal-Explorer
Dual-pane file explorer with Wi-Fi Drop for Windows &amp; macOS
# Mahakal Explorer (`v029`)

**Mahakal Explorer** is a fast, modern, dual-pane file explorer with built-in **Wi-Fi Drop** for **Windows** and **macOS**.  
It is free to use for everyone and designed for quick everyday file management and effortless wireless transfers between your computer and phone.

Download : https://github.com/nileshpatel2511/Mahakal-Explorer/releases/tag/v029

---

## Features

- **Fast File Browsing & Multi-Tab Interface**
  - Open multiple folders in tabs (`Ctrl+T` / `Cmd+T`), pin folders to Quick Access, and navigate with clickable breadcrumbs or an editable path bar (`Ctrl+L` / `Cmd+L`).
  - Instant live folder filtering plus deep recursive search.
- **Dual-Pane Side-by-Side View (`F6`)**
  - Compare and manage two folders side-by-side with independent Back / Forward / Up navigation.
  - Dedicated **COPY**, **CUT**, and **PASTE** buttons right next to the Up arrow in both panes.
  - **Drag & Drop** files or folders from Left Pane → Right Pane or Right Pane → Left Pane to copy seamlessly.
- **Built-in Wi-Fi Drop (iPhone & Android)**
  - Transfer files wirelessly between your PC/Mac and any phone over your local Wi-Fi network.
  - Scan the generated **QR code** from your phone's browser—no cables, accounts, or extra mobile apps required.
- **Smart File Transfers & Conflict Handling**
  - Live transfer progress bar with transfer speed, file count, and ETA, plus **Pause / Resume / Cancel**.
  - Clear **File Conflict** dialog with **Skip**, **Keep Both (`_1`)**, **Overwrite**, and **Apply to all**.
- **Preview Pane (`Alt+P`)**
  - Inspect file details and previews directly inside the explorer without opening external apps.
- **Dark & Light Themes**
  - Switch between **Mahakal Dark** and **Mahakal Light** themes with one click.

---

## Quick Start

### Windows
1. Download `MahakalExplorer.exe` from the **Releases** page.
2. Double-click `MahakalExplorer.exe` to run (standalone single-file executable—no installation required).

### macOS
1. Download the `.dmg` from **Releases** (or build on macOS with `./build-mac-app.sh osx-arm64` / `./build-mac-app.sh osx-x64`).
2. Drag **Mahakal Explorer.app** to **Applications**.
3. If macOS Gatekeeper blocks the unsigned app on first launch, right-click the app → **Open** → **Open** (or run `xattr -cr "/Applications/Mahakal Explorer.app"` in Terminal).

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl/Cmd + T` | New Tab |
| `Ctrl/Cmd + W` | Close Tab |
| `F6` | Toggle Dual-Pane Split View |
| `Alt + P` | Toggle Preview Pane |
| `Ctrl/Cmd + H` | Show / Hide Hidden Files |
| `Ctrl/Cmd + L` | Edit Path / Address Bar |
| `F5` | Refresh Current Folder |
| `Ctrl/Cmd + C` / `X` / `V` | Copy / Cut / Paste |

---

## Developer

- **Name:** Nilesh Patel
- **GitHub:** [@nileshpatel2511](https://github.com/nileshpatel2511)
- **Email:** [nileshpatel2511@gmail.com](mailto:nileshpatel2511@gmail.com)

---

## Acknowledgements

Special thanks to **[@Himasnhu-AT](https://github.com/Himasnhu-AT)** for the open-source project **[Rusty-Explorer](https://github.com/Himasnhu-AT/rusty-explorer)**, parts and concepts of which were used in developing Mahakal Explorer.

---

## Open-Source Technologies Used

- **.NET 9** — MIT License
- **Windows Presentation Foundation (WPF)** (Windows) — MIT License
- **Avalonia UI** (macOS) — MIT License
- **QRCoder** — MIT License

---

## License & Usage

**Mahakal Explorer** is free to use for everyone and is provided *"as is"* without warranty of any kind.
