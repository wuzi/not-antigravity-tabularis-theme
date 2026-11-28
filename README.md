# not-antigravity-tabularis-theme

An Antigravity-inspired theme package for [Tabularis](https://github.com/TabularisDB/tabularis), featuring deep obsidian (`#101011`) and zinc (`#18181b`) surfaces, crisp hairline borders, cool steel-blue/periwinkle accents (`#5a82c9` / `#7aa2e3` / `#9bb7e8`), and a matching Monaco SQL editor palette.

## Variants Included

| File | Name | Mode |
| :--- | :--- | :--- |
| [`themes/dark.json`](themes/dark.json) | **Not Antigravity Dark** | Dark |
| [`themes/light.json`](themes/light.json) | **Not Antigravity Light** | Light |

## Installation

Copy this package folder into Tabularis’s local theme plugins directory, then open **Settings → Appearance** and select **Not Antigravity Dark** (or **Not Antigravity Light**).

### Linux
```bash
mkdir -p ~/.local/share/tabularis/plugins/themes/not-antigravity-theme
cp -r .tabularium README.md LICENSE.txt themes ~/.local/share/tabularis/plugins/themes/not-antigravity-theme/
```

### macOS
```bash
mkdir -p "$HOME/Library/Application Support/tabularis/plugins/themes/not-antigravity-theme"
cp -r .tabularium README.md LICENSE.txt themes "$HOME/Library/Application Support/tabularis/plugins/themes/not-antigravity-theme/"
```

### Windows (PowerShell)
```powershell
$dest = "$env:APPDATA\tabularis\plugins\themes\not-antigravity-theme"
New-Item -ItemType Directory -Force -Path $dest
Copy-Item -Recurse .tabularium, README.md, LICENSE.txt, themes $dest
```

## Notes

- Validated against Tabularis `theme-definition-v1` (`schemaVersion: 1`, `min_runtime_version: 0.26.0`).
- Companion T3 Code theme: [not-antigravity-t3code-theme](https://github.com/wuzi/not-antigravity-t3code-theme).
