# My Neovim Config

Personal Neovim configuration written in **Lua**, using [lazy.nvim](https://github.com/folke/lazy.nvim) for plugin management.

## Structure

- `init.lua` — Entry point
- `lua/` — Modular configuration files and plugin specs
- `lazy-lock.json` — Pinned plugin versions for reproducible installs

## Installation

Back up any existing Neovim config, then clone this repository into your Neovim config directory:

```bash
# Linux / macOS
git clone https://github.com/Swapnamoy3/My-nvim-config.git ~/.config/nvim

# Windows (PowerShell)
git clone https://github.com/Swapnamoy3/My-nvim-config.git "$env:LOCALAPPDATA\nvim"
```

Open Neovim (`nvim`) and `lazy.nvim` will automatically install plugins based on `lazy-lock.json`.
