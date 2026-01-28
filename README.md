# chadwm config

Custom chadwm configuration with dwm-rev1 style aesthetics.

## Files

| File | Destination |
|------|-------------|
| `config.def.h` | `~/.config/arco-chadwm/chadwm/config.def.h` |
| `dwm.c` | `~/.config/arco-chadwm/chadwm/dwm.c` |
| `themes/zythrosdark.h` | `~/.config/arco-chadwm/chadwm/themes/zythrosdark.h` |
| `sxhkdrc` | `~/.config/arco-chadwm/sxhkd/sxhkdrc` |

## Installation

```bash
# Copy files
cp config.def.h ~/.config/arco-chadwm/chadwm/
cp dwm.c ~/.config/arco-chadwm/chadwm/
cp themes/zythrosdark.h ~/.config/arco-chadwm/chadwm/themes/
cp sxhkdrc ~/.config/arco-chadwm/sxhkd/

# Remove old config.h to force regeneration
rm ~/.config/arco-chadwm/chadwm/config.h

# Rebuild chadwm
cd ~/.config/arco-chadwm/chadwm && sudo make clean install

# Reload sxhkd
pkill -x sxhkd; sleep 0.3; sxhkd -c ~/.config/arco-chadwm/sxhkd/sxhkdrc &

# Restart chadwm: MOD+Shift+R
```

## Features

- Teal accent color (#99f6e4) matching dwm-rev1/dmenu
- Dark black bar (#0a0a0a)
- Disabled systray, bar launchers, colorful tags, underlines
- Tag indicator: only selected tag highlighted, small square for occupied tags
- Keybinds: MOD+d (dmenu), MOD+space (keybinds), MOD+s (screenshot), MOD+w (wallpaper)
