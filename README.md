# Wallpaper Maker

Draws wallpapers of layered hills, live, to your settings: colours, shape, sun or moon, stars, mist; or from words, with a local AI.

```
scripts/wallmaker
```

Needs: Quickshell, Python 3, ImageMagick; awww to set the wallpaper and matugen (with your own config) to take the desktop's colours from it; Ollama with qwen3:8b for the words, and the Material Symbols Rounded font for the icons. Its look is Material 3
Expressive; the colours are in `shared/wallmaker/settings/Colors.qml` (link it to a matugen output to follow
your wallpaper). Its sounds are at half volume: `{"sounds": 0}` in `~/.local/state/dotfiles-shared.json`
turns them off. The `.desktop` file in `shared/wallmaker/` points at the script by an absolute path: change it
to where you put this.

This repo is a copy of `shared/wallmaker` from [Boing-Git/Dotfiles](https://github.com/Boing-Git/Dotfiles), made
by its `dotfiles publish`: changes are made there, so open issues and pull requests there.
