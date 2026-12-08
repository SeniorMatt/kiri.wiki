Open an [issue](https://github.com/SeniorMatt/kiri/issues) and say which Kiri and Plasma version you have.

### Log
Kiri writes to KWin's log. Every line starts with `Kiri:`.
```
journalctl --user -b | grep Kiri:
```

### A window that misbehaves
Run this and click the window:
```
qdbus6 org.kde.KWin /KWin org.kde.KWin.queryWindowInfo
```
Paste what it prints into the issue.
