# Material You with ASCII Wallpaper

Validated on Plasma 6.8.4/Wayland with KDE Material You Colors 2.3.0. The
backend captures the desktop wallpaper through KWin's screenshot API and
generates `MaterialYouDark`. Startup extraction waits 12 seconds for the Black
Hole birth animation to finish. The supplied configuration keeps the rice's
Plasma style and Flatery-Black icons. It extracts colors once per wallpaper
change, avoiding repeated palette changes during the ASCII animation.

## User-local installation

Requirements: the rice's Qt 6 build dependencies, `pkg-config`, `qmake6`,
Python **3.12 or newer**, and [uv](https://docs.astral.sh/uv/). Version 2.3.0
uses Python syntax that does not run under Python 3.11 despite its package
metadata allowing it. Pass a recent interpreter explicitly:

```sh
uv tool install --python /usr/bin/python3 'kde-material-you-colors[cli]==2.3.0'
```

The screenshot helper is required for the custom ASCII plugin. The
[upstream installation instructions](https://github.com/luisbocanegra/kde-material-you-colors#installing)
provide a system-wide CMake installer. A user-local build using the Qt tools
already needed by this rice is also supported by the helper's source:

```sh
git clone https://github.com/luisbocanegra/kde-material-you-colors.git
cd kde-material-you-colors
git checkout --detach 254d779816ee8e3e997b583af465921e2a355696
install -d "$HOME/.local/bin" "$HOME/.local/share/applications"
c++ -std=c++17 -O2 -fPIC src/screenshot_helper/main.cpp \
  -I "$(qmake6 -query QT_INSTALL_ARCHDATA)/mkspecs/linux-g++" \
  $(pkg-config --cflags --libs Qt6Gui Qt6DBus) \
  -o "$HOME/.local/bin/kde-material-you-colors-screenshot-helper"
python3 - <<'PY'
from pathlib import Path
source = Path('src/screenshot_helper/desktop/kde-material-you-colors-screenshot-helper.cmake').read_text()
source = source.replace('${KDE_INSTALL_FULL_BINDIR}', str(Path.home() / '.local/bin'))
target = Path.home() / '.local/share/applications/kde-material-you-colors-screenshot-helper.desktop'
target.write_text(source)
PY
kbuildsycoca6 --noincremental
kpackagetool6 --type Plasma/Applet --install src/plasmoid/package
```

The widget is optional for operation: it is available in **Add Widgets**,
while the service can manage colors without adding another panel item.

## Start with the rice

From the `kde-plasma-rice` repository root, save any existing Material You
configuration before replacing it with this preset:

```sh
install -Dm644 config/material-you-colors.conf \
  "$HOME/.config/kde-material-you-colors/config.conf"
install -Dm644 packaging/kde-material-you-colors.service \
  "$HOME/.config/systemd/user/kde-material-you-colors.service"
systemctl --user daemon-reload
systemctl --user enable --now kde-material-you-colors.service
journalctl --user -u kde-material-you-colors.service -n 30
```

The unit uses the user-local executable installed by uv. Do not also enable
the widget's backend autostart or `kde-material-you-colors -a`; the service
already starts the backend after Plasma and ASCII Wallpaper.

The preset selects alternative color `ncolor = 2` to favor the amber strands
over the large black background. Change it if another wallpaper produces a
better color candidate. Keep Plasma's accent setting at **From color scheme**.

To stop or disable the service:

```sh
systemctl --user stop kde-material-you-colors.service
systemctl --user disable --now kde-material-you-colors.service
```

Stopping the color generator leaves the last applied scheme selected; select
another scheme in System Settings to change it. If KWin rejects screenshot
capture after installing the helper, consult the upstream screenshot-helper
troubleshooting instructions. This setup was validated without restarting
SDDM or KWin.
