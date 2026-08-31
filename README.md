# Cendre Theme for Omarchy & Aether

> Warm ash and coal palette based on Planck's law and OKLCH emission spectra.
> Upstream palette: [Aejkatappaja/cendre](https://github.com/Aejkatappaja/cendre) (Hard variant)

![Preview](preview.png)

## Installation

```bash
omarchy theme install https://github.com/S1NXIAN/omarchy-theme-cendre.git
```

Or switch directly if cloned locally:

```bash
cp -r ~/Projects/omarchy-theme-cendre ~/.config/omarchy/themes/cendre
omarchy theme set cendre
```

### Aether (Blueprint)

Import `blueprint.json` into Aether:

```bash
aether --import-blueprint ~/Projects/omarchy-theme-cendre/blueprint.json
```

Or copy to Aether blueprints directory:

```bash
cp ~/Projects/omarchy-theme-cendre/blueprint.json ~/.config/aether/blueprints/cendre-hard.json
```

---

## Palette Roles & Pigments

| Role | Color | Hex | Pigment Spectrum |
| :--- | :--- | :--- | :--- |
| **Background** | `bg0` | `#171311` | Wood ash ground under 1300 K flame |
| **Foreground** | `fg` | `#e6d5c2` | Spectrally flat ink |
| **Accent / Cursor** | `ember` | `#ea9875` | Blackbody 1300 K radiation (43.8°) |
| **Selection BG** | `vis` | `#2f1e17` | Warm tinted ground |
| **Red (Keywords)** | `cinder` | `#d1766e` | CaOH band 622 nm (25.9°) |
| **Green (Literals)** | `sap` | `#99af6b` | C2 Swan 563 nm (123.4°) |
| **Yellow (Functions)** | `brass` | `#fcba81` | Sodium D 589 nm (61.4°) |
| **Cyan (Types)** | `frost` | `#4e89a2` | C2 Swan 474 nm (227.4°) |
| **Blue (Info)** | `info` | `#58bdff` | Diagnostic spectral line (240.4°) |
| **Magenta** | `potassium`| `#9480ba` | Potassium 404 nm (299.7°) |
| **Muted / Comments**| `comment`| `#73665b` | Quiet ash tone |

---

## Extras Included

All tool overrides live in `extras/`:
- **Terminals**: `foot`, `kitty`, `alacritty`, `ghostty`, `wezterm`, `konsole`, `macos-terminal`, `windows-terminal`
- **Shells & Utilities**: `eza`, `fzf`, `starship`, `tmux`, `bat`, `delta`, `lazygit`, `yazi`
- **Editors**: `neovim`, `helix`, `zed`, `vscode`, `vim`, `herdr`, `obsidian`
- **System**: `btop`, `kde`
