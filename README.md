# my-recipes

Personal [aerynOS](https://aerynos.com/) package repository and `boulder` (`stone.yaml`) recipes for packages not yet available in upstream [`aerynOS/recipes`](https://github.com/aerynOS/recipes).

## Packages

- `a/aseprite` - Animated sprite editor & pixel art tool (no bin)
- `b/bibata-cursor-theme` - Open-source Material-based cursor theme
- `g/granite` - Library that extends GTK with common widgets and utilities
- `m/mpvpaper` - A video wallpaper program for wlroots based wayland compositors.
- `o/ouch` - Painless compression and decompression in the terminal
- `p/python-pypresence` - A complete Discord IPC and Rich Presence wrapper library in Python!
- `s/swaync` - A simple GTK based notification daemon for any Wayland compositor
- `v/vesktop` - is a custom Discord desktop app
- `x/xdg-desktop-portal-termfilechooser` - backend for choosing files with your favorite file chooser
- `x/xmake` - Cross-platform build utility based on Lua

## Installation (Binary Repository)

Add the repository to `moss`:

```sh
sudo moss repo add sayavc https://sayavc.github.io/my-recipes/x86_64/stone.index
sudo moss repo update
```

Then install any package from it:

```sh
sudo moss pkg add xmake
```

## Building from Source (Optional)

If you prefer to build `.stone` packages locally using `boulder`:

```sh
git clone https://github.com/sayavc/my-recipes
cd my-recipes/x/xmake
boulder build
```

Index the resulting `.stone` files and add the local directory to `moss`:

```sh
mkdir -p ~/.local/share/aeryn-local
cp *.stone ~/.local/share/aeryn-local/
cd ~/.local/share/aeryn-local
moss index
sudo moss repo add local "file://$HOME/.local/share/aeryn-local/stone.index" -p 100
sudo moss repo update
sudo moss pkg add xmake
```

## Chained dependencies

If a package depends an another locally built package, add your local repository to a new `boulder` profile:

```bash 
boulder profile add \
  --repo name=volatile,base-uri=https://cdn.aerynos.dev,channel=main,version=stream/volatile,priority=0 \
  --repo name=local,uri="file://$HOME/.local/share/aeryn-local/stone.index",priority=50 \
  local-x86_64
```

Then build against this profile:

```sh
boulder build -p local-x86_64
```

## Note

These packages and recipes are maintained primarily for personal use (or while waiting for upstream package requests/PRs). Use at your own discretion.
