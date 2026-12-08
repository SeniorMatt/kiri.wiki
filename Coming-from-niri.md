Kiri can read your niri config and bring over what it can: layout, gaps, focus ring, border, shadows, animations, window rules and binds. This needs the full version.

See what it would do. This writes nothing:
```
niri2kiri
```
Lines that start with `# skipped:` are things Kiri can't do. If it looks right:
```
niri2kiri --apply
```
It reads `~/.config/niri/config.kdl`. For another file, put the path after the command.

Binds that start a program become Plasma shortcuts. `niri2kiri --remove-spawn` removes them again.

The same thing is in the settings: Advanced, "Import niri config...".

If you still use niri too, you can paste your `config.kdl` into that page and turn on "Use this niri config". Kiri then reads it every time you change a setting.

Kiri never touches `~/.config/niri`.
