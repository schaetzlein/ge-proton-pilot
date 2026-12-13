# Questions and problems

Answers for special cases. For the usual steps, see the
[README](../README.md): [installation](../README.md#installation) and
[what to do when a game doesn't run well](../README.md#a-game-doesnt-run-well--what-now).

## "GitHub is getting too many update checks from your internet connection."

GitHub limits how often it can be asked without an account. Wait until the
time shown and try again.

## "Steam did not close by itself."

The script waited a minute for Steam to close. Close Steam yourself
(**Steam** menu → **Exit**) and run the script again.

## "Steam was not found on this PC."

The script looks for the folders of standard, Flatpak and Snap Steam.
Steam creates them when it starts for the first time, so start Steam once,
then run the script again.

## "A required program is missing"

The script needs `curl`, `python3`, `sha512sum` and `tar`. Install the one
the message names, for example:

```bash
sudo apt install curl python3
```

`sha512sum` is part of the package `coreutils`, which every Linux system
has.

## A version is marked "wrong type for this PC"

It was made for a different processor (for example an ARM build on a
normal PC) and can't run on your PC. If Steam's default is set to it, the
script offers to switch to a version that works. The clean-up step offers
to delete it, unless a game is set to it: then change that game in Steam
first (right-click the game → **Properties** → **Compatibility**).

## GE-Proton doesn't show up in Steam's list

Steam only looks for new compatibility tools when it starts. Restart Steam
(**Steam** menu → **Exit**, then start it again), then look again.

## `--auto` says "Steam has to be set up once by hand first"

Steam has never saved a compatibility setting, so the script can't change
it yet. Do the
[one-time setup in Steam](../README.md#step-3-one-time-setup-in-steam-only-if-the-script-asks)
once. After that, `--auto` works.

## More than one Steam is installed

Without options, the script asks which one to use. With `--check`,
`--auto` or `--install`, add `--steam native`, `--steam flatpak` or
`--steam snap`, otherwise the script stops with exit code 2.

## How do I start it from the desktop?

To start the script by double-clicking an icon on your desktop, open a
terminal in the folder where `ge-proton-pilot.sh` is and run:

```bash
ln -s "$PWD/ge-proton-pilot.sh" "$(xdg-user-dir DESKTOP)/GE-Proton Pilot"
```

This puts a link called **GE-Proton Pilot** on your desktop.
`xdg-user-dir DESKTOP` finds your desktop folder, even if it has a
different name in your language (for example `Schreibtisch`). Because it's
a link, don't move or delete the original file afterwards.

When you double-click the icon:

- **Linux Mint (Cinnamon):** choose **Run in Terminal**.
- **Ubuntu (GNOME):** right-click the icon and choose **Allow Launching**
  once, then right-click → **Run as a Program**.
- **Other desktops:** if your desktop runs the script without opening a
  terminal window, start it from a terminal instead, since the script needs
  a window to ask its questions.

The window stays open at the end until you press **Enter**, so you can read
what happened.

## How do I get rid of a series or version I kept?

See [The keep file](how-it-works.md#the-keep-file).
