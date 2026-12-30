<p align="center">
  <img src="packaging/icons/papel-blood.svg" width="76" alt="Papel Notepad (Blood) icon" />
</p>

# Papel Notepad — Blood Edition (`papel-notepad-blood`)

A native, GPU-accelerated desktop notepad rebuilt **100% in the [Blood programming language](https://blood-lang.org)** (`v0.0.28`), forked from [papel-notepad](https://github.com/igormuntoreanu/papel-notepad).

- **Zero browser engine / WebKit / Electron / Node.js** — compiles directly to a ~2 MB native executable using Blood's GPU UI toolkit (`pkg/ui`: Vulkan + Wayland/X11 on Linux, Metal + AppKit on macOS, Direct3D 12 + DirectWrite on Windows).
- **100% compatible with existing `.papel` JSON v3 notes** — automatically reads and syncs `.papel`, `.quire`, `.txt`, and `.md` files in `~/Notes` (configurable via `PAPEL_FOLDER`).

## Features

- **Board & Focus Views** with a collapsible left sheet rail (`Ctrl+\`)
- **13 Papel Paper Skins** (signature **Blood** obsidian oxblood & crimson + 6 core: Sulphite, Paper, Ink, Carbon, Blueprint, Terminal + 6 paper shop: Legal Pad, Manila, Newsprint, Washi, Index Card, Chalkboard)
- **Interactive Checklists & Lists**: `[ ]`/`[x]` clickable checkboxes, Bullet (`•`), Numbered (`1.` / `1)`), Lettered (`a.`), auto-continue on `Enter`, `Tab`/`Shift+Tab` indentation (up to 3 levels), `Move checked to bottom`, `Clear checked`, live `done/total` Board badges
- **Per-Line Typography**: Paragraph Styles (`Body`, `Title`, `Subtitle`, `Heading`, `Subheading`), Font Faces (`Mono`, `Sans`, `Semibold`), and Alignment (`Left`, `Center`, `Right`)
- **Board Organization**: 5 coloured Card Tabs (`Wax red`, `Amber`, `Blue`, `Green`, `Violet`), Pin to top, 4 Sort modes (`Last edited`, `Title`, `Tab colour`, `Manual`), Filter pills, inline Rename (`F2`), Duplicate, Move Earlier/Later
- **Fuzzy Command Palette (`Ctrl+K`)** powered by Blood's `fuzzy` package (Actions, Templates, all 13 Paper Skins, and all Sheets)
- **Find & Replace (`Ctrl+F`)** below the toolbar (never hides formatting controls) + cross-sheet header Search
- **Safety & Portability**: Document Undo/Redo (`Ctrl+Z`/`Ctrl+Y`), instant Move-to-Bin + Undo toast, Bin modal (Restore/Purge/Empty), per-sheet Version History snapshots, Markdown (`.md`) export, pure-Blood ZIP backup export (`pkg/zip`), and English typo Autocorrect with custom dictionary
- **Atomic Disk Persistence**: `std.sys.Fs.write_atomic` for both `state.json` and `.papel` files; unit tests run against Blood's virtual `std.sys.MemFs`

## Building & Testing Locally

Install [Blood](https://blood-lang.org):

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
```

Run checks, linter, and all 11 unit + headless UI stress tests:

```bash
blood check
blood lint
blood test
```

### Linux Native GPU Window (`wgpu-native` v29)

On Arch / CachyOS, installing the release package `papel-blood-*.pkg.tar.zst` bundles `libwgpu_native.so` automatically:

```bash
sudo pacman -U papel-blood-0.9.3-1-x86_64.pkg.tar.zst
papel-blood
```

To build with full GPU rendering from source on Linux, unpack `wgpu-native` v29 (`wgpu-linux-x86_64-release.zip` from `gfx-rs/wgpu-native`) into `/usr/local`:

```bash
sudo cp -r ~/.local/wgpu-native/include/webgpu /usr/local/include/
sudo cp ~/.local/wgpu-native/lib/libwgpu_native.so /usr/local/lib/
blood build papel.main -o papel-blood
./papel-blood
```

On **macOS** (Metal) and **Windows** (D3D12), no extra graphics SDK is required:

```bash
blood build papel.main -o papel-blood
```
