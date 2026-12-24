# Window Title Applet

A Plasma 6 applet that shows the current window title and icon in your panels. It was originally developed for [Latte Dock](https://invent.kde.org/plasma/latte-dock) and works in Plasma panels as well.

<p align="center">
<img src="https://i.imgur.com/Zdjshmt.png" width="580"><br/>
<i>Window Title next to the Plasma global menu</i>
</p>

<p align="center">
<img src="https://imgur.com/ZOlnDvv.png" width="580"><br/>
<i>Appearance Settings</i>
</p>

<p align="center">
<img src="https://imgur.com/Y2L7AZj.png" width="580"><br/>
<i>Behavior Settings</i>
</p>

# Features

- shows the application name or window title
- optional window icon
- per-screen last active window tracking
- activity and virtual desktop filtering
- optional placeholder text when no window is available

# Requires

- Plasma >= 6.0
- Qt >= 6.6
- KF6 >= 6.0

# Install

Install the applet from the Plasma Widgets Explorer, or from the command line:

```bash
kpackagetool6 --type Plasma/Applet --install .
```

After installation, restart Plasma Shell:

```bash
systemctl --user restart plasma-plasmashell
```

# Authors

- **George Smith** <georgy.smith.rus@gmail.com> — Plasma 6 port
- **Michail Vourlakos** — author
