# primary-tmux

Matching tmux and Neovim status lines with a Catppuccin Frappe palette and Nerd Font icons.

![Matching tmux and Neovim status lines](Screenshot.png)

## tmux

Tested with tmux 3.5a. Use a [Nerd Font](https://www.nerdfonts.com/) for the icons. If you already have a tmux config, merge the files instead of replacing it.

```sh
git clone https://github.com/naivecynics/primary-tmux.git ~/.config/tmux
```

For battery, CPU, memory, and extrakto, install [TPM](https://github.com/tmux-plugins/tpm) if you don't already have it:

```sh
git clone https://github.com/tmux-plugins/tpm.git ~/.tmux/plugins/tpm
```

Start tmux, or reload with `tmux source-file ~/.config/tmux/tmux.conf` if it's already running. Press the prefix (backtick), then uppercase `I` to install the plugins.

| After the prefix | Action |
| --- | --- |
| `r` | Reload the config |
| `\` / `/` | Split side by side / top and bottom |
| `h` `j` `k` `l` | Move between panes (hold Ctrl to resize) |
| `v` | Enter vi copy mode |

## Neovim

With [lazy.nvim](https://github.com/folke/lazy.nvim), place [`lualine.lua`](lualine.lua) in your imported plugin directory (usually `~/.config/nvim/lua/plugins/`). It configures [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim); Gitsigns or Fugitive supplies the branch name when available.

Inspired by [this Catppuccin tmux setup](https://github.com/catppuccin/tmux/discussions/317#discussioncomment-11064512).
