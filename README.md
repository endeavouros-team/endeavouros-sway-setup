# EndeavourOS Sway setup

![Stars](https://img.shields.io/github/stars/endeavouros-team/endeavouros-sway-setup.svg?style=flat) ![Forks](https://img.shields.io/github/forks/endeavouros-team/endeavouros-sway-setup.svg?style=flat) ![Contributors](https://img.shields.io/github/contributors/endeavouros-team/endeavouros-sway-setup.svg?style=flat) ![Maintenance](https://img.shields.io/maintenance/yes/2026.svg)

Sway setup for EndeavourOS, evolved from the [i3 setup](https://github.com/endeavouros-team/endeavouros-i3wm-setup).

**Get It, Break It, Love It**

![EndeavourOS Sway desktop screenshot](https://raw.githubusercontent.com/endeavouros-team/artwork-images-logo/refs/heads/master/eos-sway/eos-sway.png)
<small>Wallpaper credits go to: <https://github.com/UncleSpellbinder/EndeavourOS-HD-Wallpaper></small>

## What's included

1. [Waybar](https://github.com/Alexays/Waybar) as the panel, with tray, power menu, system monitors, workspace buttons and audio control.
2. [Rofi](https://github.com/davatorium/rofi) for menus (application menu and others).
3. [SwayNC](https://github.com/ErikReider/SwayNotificationCenter) for notifications, including a notification center for easy access to old notifications.
4. [sway_tools](https://github.com/killajoe/sway_tools) to enhance and expand the Sway setup as a desktop.
5. [greetd](https://git.sr.ht/~kennylevinsen/greetd) with [tuigreet](https://github.com/apognu/tuigreet) as the login manager.
6. [nwg-look](https://github.com/nwg-piotr/nwg-look) and [nwg-displays](https://github.com/nwg-piotr/nwg-displays) to change the GTK theme and display settings. Awesome tools made by Piotr, see [nwg-shell](https://nwg-piotr.github.io/nwg-shell/).
7. [Thunar](https://docs.xfce.org/xfce/thunar/start) as the file manager, including custom actions to open a terminal in the current path and to extract archives.
8. [Bash](https://www.gnu.org/software/bash/bash.html) with a nice welcome message and fortune cookies enabled, plus history search with the up and down arrow keys.
9. [gtklock](https://github.com/jovanlanik/gtklock) as the lock screen.
10. [SwayOSD](https://github.com/ErikReider/SwayOSD) as the OSD for volume, brightness and others.
11. [foot](https://codeberg.org/dnkl/foot) as the terminal.

## The panel (Waybar)

![Waybar panel with numbered elements](https://raw.githubusercontent.com/endeavouros-team/artwork-images-logo/refs/heads/master/eos-sway/doc.png)

1. [Workspaces](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/skel/.config/sway/config.d/workspaces)
2. [App menu](https://github.com/killajoe/sway_tools/tree/main/app_menu) (Rofi)
3. [Waybar panel](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/skel/.config/waybar/config.jsonc)
4. [Tray icons](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/skel/.config/waybar/config.jsonc)
5. [Power profiles switcher](https://github.com/killajoe/sway_tools/tree/main/power_profiles_switcher)
6. [Waybar reload button](https://github.com/killajoe/sway_tools/tree/main/waybar_toggle)
7. [Notifications](https://github.com/endeavouros-team/endeavouros-sway-setup/tree/main/skel/.config/swaync) (SwayNC)
8. [Simple keybinding hints](https://github.com/killajoe/sway_tools/tree/main/keyhint) (YAD)
9. [Power menu](https://github.com/killajoe/sway_tools/tree/main/powermenu) (it [gracefully exits the session](https://github.com/killajoe/sway_tools/tree/main/gracefully_exit))

## Manual install

```
wget https://raw.githubusercontent.com/endeavouros-team/endeavouros-sway-setup/refs/heads/main/install
chmod +x ./install
./install
```

### What will the `install` script do?

The script backs up existing dotfiles to a timestamped directory, then clones the EndeavourOS Sway repositories and installs the required packages.

After that, it deploys the custom configuration files, Rofi themes and helper utilities directly into the current user's home directory. Finally, it enables greetd with the tuigreet greeter (session login), so a fully preconfigured, ready-to-use Sway environment is waiting for you after a reboot.

## Dive into configuring your Sway setup

### Default Sway config

You can find the main config drop-ins under `$HOME/.config/sway/config.d/`.

Use these drop-in configs to change settings:

* **autostart** - everything that starts automatically with the session
* **defaults** - default window handling
* **input** - input device configuration
* **workspaces** - workspace handling
* **keybindings** - custom keybindings

They are sourced into the main user config automatically, so edit them instead of `$HOME/.config/sway/config`.

### User scripts and sway_tools

User scripts can be found under `$HOME/.local/bin/`. Make sure to mark them as executable so they can be used in Waybar or other tools.

To edit one of the [sway_tools](https://github.com/killajoe/sway_tools), copy it to the user's path, for example:

```
cp /usr/bin/sway-powermenu $HOME/.local/bin/
```

Edit it from there. It will take precedence over the system-wide script as long as the name stays the same.

For example, to exclude more apps from the transparency of unfocused windows, copy the script:

```
cp /usr/bin/inactive-window-transparency.py $HOME/.local/bin/
```

Then add the `app_id` of the app to this line in the copied script, and log out and back in:

```python
EXCLUDED_APPS = ["firefox", "mpv"]
```

If you used the manual install, the scripts are already in `$HOME/.local/bin/`, so you can skip the copy step.

These [sway_tools](https://github.com/killajoe/sway_tools) are currently used by default:

* `app_id`
* `app_menu`
* `audio-device-switch`
* `bandwidth2`
* `import-gsettings`
* `inactive-window-transparency.py`
* `keyhint` and `keyhint2`
* `sway-gracefully-exit`
* `sway-new-workspace`
* `sway-openweather`
* `sway-power-profiles`
* `sway-powermenu`
* `swaycast`
* `swayshot`
* `terminal-alias`
* `waybar-toggle`

The [Rofi themes](https://github.com/killajoe/sway_tools/tree/main/rofi_themes) are part of sway_tools, too.

### Config paths of the default tools

* `$HOME/.config/foot`
* `$HOME/.config/gtklock`
* `$HOME/.config/rofi`
* `$HOME/.config/swaync`
* `$HOME/.config/swayosd`
* `$HOME/.config/waybar`

### Environment variables

Environment variables can easily be set in [`$HOME/.profile`](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/skel/.profile).

The file already contains some common variables with explanatory comments, ready to be uncommented.

Example:

```
# uncomment if running in QEMU and the cursor is upside down
#export WLR_RENDERER=pixman
# may be needed in VMs to show the cursor correctly
#export WLR_NO_HARDWARE_CURSORS=1
```

Log out and back in once to apply the changes.

## You want it more fancy?

Install [SwayFX](https://github.com/WillPower3309/swayfx) from the AUR and let it replace the `sway` package:

```
yay -S swayfx
```

Then uncomment the rounded corner and dimming settings in [`config.d/defaults`](https://github.com/endeavouros-team/endeavouros-sway-setup/blob/main/skel/.config/sway/config.d/defaults#L54):

```
# round corners --> needs swayfx: `yay -S swayfx`
corner_radius 6
```

```
# default sway options for focus indicator
# set transparency for unfocused windows
# firefox and mpv are excluded inside the script (EXCLUDED_APPS)
# to exclude more apps, copy the script to your user path and edit it there:
# `cp /usr/bin/inactive-window-transparency.py $HOME/.local/bin/`
exec inactive-window-transparency.py -o 0.8

# swayfx only options for focus indicator
# dim unfocused windows to indicate focused
default_dim_inactive 0.2
dim_inactive_colors.unfocused #030210
# exclude apps that show changing content
for_window [app_id="firefox"] dim_inactive 0.0
for_window [app_id="mpv"] dim_inactive 0.0
```

## Links

* [Sway website](https://swaywm.org/)
* [Sway wiki](https://github.com/swaywm/sway/wiki)
* [Sway on the ArchWiki](https://wiki.archlinux.org/title/Sway)
