# dotfiles

Personal dotfiles for a Linux desktop setup.

This repository is organized as a set of modules. Each top-level directory mirrors the final path inside `$HOME`, which makes it easy to manage individual configs today and add more later without reorganizing the repo.

Right now the repo includes `hypr/` and `waybar/`, but the same layout can scale to other tools like `kitty/`, `nvim/`, `rofi/`, `zsh/`, or `.local/bin/` scripts.

## Current modules

- `hypr/` -> Hyprland config in `~/.config/hypr/`
- `waybar/` -> Waybar config in `~/.config/waybar/`

## Repository layout

```text
.
├── hypr/
│   └── .config/hypr/
│       ├── autostart.conf
│       ├── hyprland.conf
│       ├── keybinds.conf
│       └── programvariables.conf
├── waybar/
│   └── .config/waybar/
│       ├── config.jsonc
│       └── style.css
└── README.md
```

## Installation

Back up any existing config before linking or stowing these files.

### Option 1: GNU Stow

This layout is ready for `stow`, with one package per top-level directory.

```bash
git clone https://github.com/<your-username>/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
stow hypr
stow waybar
```

### Option 2: Manual symlinks

```bash
ln -s ~/.dotfiles/hypr/.config/hypr ~/.config/hypr
ln -s ~/.dotfiles/waybar/.config/waybar ~/.config/waybar
```

## Why this structure

- Modules stay separate, so you can install only what you want.
- New apps can be added without changing the existing layout.
- The repo stays readable as it grows beyond a single desktop setup.

## Adding more configs later

Add a new top-level directory for each app or tool, then mirror the target path under it.

Examples:

```text
kitty/.config/kitty/kitty.conf
nvim/.config/nvim/init.lua
scripts/.local/bin/screenshot
```

That keeps the repo easy to extend while still working cleanly with `stow` or manual symlinks.
