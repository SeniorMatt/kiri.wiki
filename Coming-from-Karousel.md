Kiri is a fork of Karousel. First turn Karousel off, or the two will fight over your windows: System Settings, Window Management, KWin Scripts, untick Karousel.

Copy your Karousel settings:
```
kiri-mode import --karousel
```
Add `--dry-run` to see what would change first. The stacking options are skipped, Kiri has tabbed columns instead.

Copy your Karousel shortcuts:
```
niri2kiri --karousel --apply
```
Leave out `--apply` to only look.

Both need the full version. Kiri doesn't change anything of Karousel's, so to go back, turn Kiri off and Karousel on.
