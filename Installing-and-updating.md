Kiri needs Plasma 6.6 or newer. Kubuntu and Ubuntu 26.04 work.

### Install
Download `kiri_<version>.tar.gz` from the [releases](https://github.com/SeniorMatt/kiri/releases), unpack it and run:
```
./install.sh
```
It lists what it will do and asks first. On Arch, use `yay -S kwin-kiri`. On NixOS, see the README.

### Update
Kiri checks for a new release once a day and asks before it installs anything. You can also run:
```
kiri-update install
```

### KDE Store version
The store version is the light one: only the KWin script. The overview, touchpad gestures, Kiri's own animations, `kiri-mode` and `niri2kiri` are missing.

Once per version it shows a popup, and the settings page has an "Install full version" button. Both open a terminal that downloads the release and runs `install.sh`. Nothing happens before you press the button.

### Uninstall
```
./uninstall.sh
```
It asks whether to delete your settings too.
