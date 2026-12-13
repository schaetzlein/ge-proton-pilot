# How it works

Background for those who want to know what the script does in detail. For
installation and everyday use, see the [README](../README.md).

## What a run does

Each time you run `./ge-proton-pilot.sh` without options, the script:

1. **Checks for a new version.** It asks GitHub for the newest GE-Proton
   release.
2. **Installs it.** It downloads the correct file for your computer (normal
   PCs or ARM devices) and checks it against the official checksum, so a
   broken or tampered download is never installed.
3. **Sets it as Steam's default.** Steam uses the default for every game you
   haven't set to a version yourself. The script always asks first and
   backs up Steam's settings (see [Which files it changes](#which-files-it-changes)).
   Games set to an older build of the same series (for example
   GE-Proton11-8 when GE-Proton11-9 comes out) can be switched along with
   it. Games set to another series, such as GE-Proton10, stay on it. The
   script tells you which ones these are.
4. **Spots wrong downloads.** If a GE-Proton version made for a different
   kind of PC is installed (for example an ARM build on a normal PC), it is
   marked as **"wrong type for this PC"**. If Steam's default is set to
   one, the script warns you and offers to fix it. A wrong-type version a
   single game is set to stays as it is; change that game in Steam.
5. **Keeps older series up to date too.** If you also use an older series
   (see [Several GE-Proton series side by side](#several-ge-proton-series-side-by-side)),
   it offers that series' newest build and to switch the games that use it.
6. **Offers older series to test with.** If a game crashes or runs badly,
   an older series sometimes works better. The script asks whether to
   install the two series before the current one (for example GE-Proton10
   and GE-Proton9) if you don't have them yet. The answer is no unless you
   type `y`.
7. **Offers to clean up.** If older builds are still installed, it shows how
   much space they use and asks whether to delete them. Every version Steam
   is set to use, and every exact version you installed with `--install`,
   is always kept. If every version in the list is of the
   wrong type for this PC, the suggested answer is yes, since they can't
   run anyway. Otherwise nothing is deleted unless you type `y`. An older
   series that no game uses, for example GE-Proton10 left over from before
   GE-Proton11, gets its own question; if you keep it, you aren't asked
   about it again.

## Several GE-Proton series side by side

GE-Proton comes in series: the number after `GE-Proton` (9, 10, 11). Only one
series is made at a time. When a new series starts, the old one is finished
and gets no more updates: **GE-Proton9** ended with GE-Proton9-27 and
**GE-Proton10** with GE-Proton10-34. The script makes the newest series
Steam's default.

If a game works better with an older series, you can keep that series
installed next to the current one and switch games between them in Steam
(see [A game doesn't run well](../README.md#a-game-doesnt-run-well--what-now)).
From then on, each series is treated separately:

- A version a game is set to is never offered for deletion.
- A series you installed with `--install` or through the question about
  older series is never offered for deletion as a whole. Like in every
  series, an older build no game uses is still offered once a newer build
  of the same series is installed, unless you installed that exact build
  with `--install` (for example `--install GE-Proton10-20` next to
  GE-Proton10-34).
- An older series that no game uses is probably left over from when it was
  the newest. Clean-up asks once whether to delete it.
- When you switch the default to a new build, only games on the same series
  can be moved along. Games on another series stay where they are, and the
  script lists them.
- If a newer build of an older series you use exists, the script offers it
  and asks whether to move that series' games to it.

GE-Proton9 and 10 were only made for normal (x86_64) PCs, not for ARM
devices. On ARM devices the script doesn't offer them.

### The keep file

The script remembers the series and versions it must not offer for
deletion in
`~/.config/ge-proton-pilot/keep`, one entry per line. A series number is
added when you keep a series during clean-up, install one with `--install`
or install one through the question about older series. An exact version
you install with `--install`, such as `GE-Proton10-20`, is added by its
full name. If you remove a line from the file (or delete the file),
clean-up offers that series or build again once no game uses it.

To remove a series or build you kept, either remove its line from the keep
file and let clean-up ask, or close Steam and delete its folder from
`compatibilitytools.d` in Steam's folder (for standard Steam,
`~/.steam/steam/compatibilitytools.d`).

## Which files it changes

GE-Proton versions are unpacked into `compatibilitytools.d` in Steam's
folder. Downloads go to a temporary folder that is deleted afterwards. The
script's own memory is the [keep file](#the-keep-file).

To set GE-Proton as the default, the script **changes Steam's settings file**,
`config.vdf`. Where it is depends on how Steam is installed:

| Steam    | Settings file                                                     |
|----------|-------------------------------------------------------------------|
| Standard | `~/.steam/steam/config/config.vdf`                                |
| Flatpak  | `~/.var/app/com.valvesoftware.Steam/data/Steam/config/config.vdf` |
| Snap     | `~/snap/steam/common/.steam/steam/config/config.vdf`              |

To keep this safe, it:

- **asks you first** (except with `--auto`) and, if Steam is open, asks to
  close it before editing (Steam would otherwise overwrite the change). If
  you say no, nothing is changed. Afterwards it offers to start Steam
  again, but only if it closed Steam itself.
- **makes a backup** next to the file every time, named like
  `config.vdf.bak-20261018-153000`, and keeps the 3 newest backups. If the
  backup can't be made, nothing is changed.
- only changes the compatibility tool setting and leaves the rest of the
  file alone.

## Undo a change

Close Steam. List the backups to see their dates and times:

```bash
ls ~/.steam/steam/config/config.vdf.bak-*
```

Then copy the one you want over `config.vdf`, for example:

```bash
cp ~/.steam/steam/config/config.vdf.bak-20261018-153000 ~/.steam/steam/config/config.vdf
```

This is for standard Steam. For Flatpak or Snap Steam, use the folder from
the table in [Which files it changes](#which-files-it-changes).

## Advanced options

The options are listed in the [README](../README.md#all-options). Exit codes:

| Code | Meaning |
|------|---------|
| 0    | Everything worked, or nothing to do |
| 1    | Something went wrong (the message says what) |
| 2    | Wrong option, or more than one Steam and no `--steam` given |
| 3    | `--auto` only: Steam is running, so nothing was changed |
| 10   | `--check` only: an update is available, or installed but not used by Steam yet |

If the [one-time setup in Steam](../README.md#step-3-one-time-setup-in-steam-only-if-the-script-asks)
hasn't been done yet, `--check` returns 10 and says so, and `--auto`
installs the newest version but stops with code 1 and shows the setup steps.

Example: check, and update only if there is something to do:

```bash
./ge-proton-pilot.sh --check
if [ $? -eq 10 ]; then
    ./ge-proton-pilot.sh --auto
fi
```
