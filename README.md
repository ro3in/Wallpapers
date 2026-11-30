# Wallpapers

My wallpaper collection, kept here so a fresh install can pull them back.

```
Wallpapers/            my own picks
Catppuccin Mocha/      Catppuccin Mocha recolours
```

## Getting them back

```bash
git clone https://github.com/ro3in/Wallpapers ~/Pictures/Wallpapers
```

Then point the shell at the folder — `SUPER + SHIFT + W` (or Settings → Wallpapers) — or
add it as a wallpaper source so the picker lists everything inside.

## Adding more

```bash
cd ~/Pictures/Wallpapers
cp /path/to/new-wallpaper.jpg Wallpapers/
git add -A && git commit -m "add: new-wallpaper" && git push
```

## Credits

`Catppuccin Mocha/` is [orangc's walls](https://github.com/orangci/walls-catppuccin-mocha),
recoloured with lutgen. None of these are mine — collected from many sources over the years.
If you are the artist of one and want it credited or removed, open an issue.
