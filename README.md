# GE-Proton Pilot

Keeps **GE-Proton** up to date for Steam on Linux.

Some Windows games don't start or run badly with Steam's own Proton.
GE-Proton, a community-made version of Proton, often fixes that. GE-Proton
Pilot downloads it, checks the download, installs it and makes it Steam's
default, so you don't have to do this by hand. It asks before every step,
and nothing changes without your answer.

> **Credit:** GE-Proton is created and maintained by
> [GloriousEggroll](https://github.com/GloriousEggroll) and its contributors:
> **[github.com/GloriousEggroll/proton-ge-custom](https://github.com/GloriousEggroll/proton-ge-custom)**.
> GE-Proton Pilot only downloads and sets up their releases. It is not
> affiliated with the GE-Proton project. All the credit for making games
> run better goes to them. If GE-Proton helps you, consider supporting
> their work.

## What you need

- **Linux** with **Steam**, from the Steam website, your package manager
  (for example `steam` on Ubuntu or Linux Mint), as a Flatpak (for example
  from Flathub or the Software Manager) or as a Snap. If more than one is
  installed, the script asks which one to use.

  > **Note:** Flatpak and Snap Steam have so far only been tested in the
  > automated tests, not with a real Flatpak or Snap Steam. If something
  > doesn't work there, please
  > [open an issue](https://github.com/schaetzlein/ge-proton-pilot/issues).
- **curl** and **python3**, which most Linux systems already have. If one
  is missing, the script tells you how to install it, for example
  `sudo apt install curl python3`.

## Installation

### Step 1: Download the script

Open a terminal and run these two commands (`chmod` makes the file
runnable; you only need it once):

```bash
curl -LO https://raw.githubusercontent.com/schaetzlein/ge-proton-pilot/main/ge-proton-pilot.sh
chmod +x ge-proton-pilot.sh
```

The file lands in the folder the terminal is in; a new terminal starts in
your home folder, which is a good place to keep it.

Instead of `curl`, you can also download the file from this page: click
`ge-proton-pilot.sh`, then **Download raw file**. The browser saves it in
your Downloads folder, so type `cd ~/Downloads` in the terminal first, then
run the `chmod` command.

### Step 2: Run it

In the terminal, in the folder with the file (`cd ~/Downloads` first if
you downloaded it with the browser), run:

```bash
./ge-proton-pilot.sh
```

Then answer the questions. Press **Enter** to take the suggested answer
(the capital letter), or type `y` or `n` and press **Enter**. A typical run
looks like this:

```text
  ▌ Your current setup

    Steam:                   Steam (standard install)
    Installed versions:      GE-Proton11-8-x86_64
    Steam is using:          GE-Proton11-8-x86_64

  ▌ Checking for updates

    Looking for the newest version online...
    Newest version:          GE-Proton11-9-x86_64

    ✔ A new version is available!

  ➜ Download and install GE-Proton11-9-x86_64 now? (about 565 MB) [Y/n]
```

The script installs the newest GE-Proton and asks whether Steam should use
it as the default. If Steam is open, it asks to close it for a moment and
offers to start it again afterwards. It backs up Steam's settings before
changing them. Afterwards it offers to clean up older versions that no game
needs. [How it works](docs/how-it-works.md) has the details.

To start the script with a double-click instead, see
[How do I start it from the desktop?](docs/troubleshooting.md#how-do-i-start-it-from-the-desktop)

### Step 3: One-time setup in Steam (only if the script asks)

The script can only switch Steam to GE-Proton once Steam has saved a
compatibility setting. If you have never changed it, the script shows these
steps and, if Steam isn't open, offers to open it:

1. Open Steam.
2. Click **Steam** (top left), then **Settings**.
3. Click **Compatibility** on the left.
4. Under **Default compatibility tool**, choose the GE-Proton version the
   script installed. If it isn't in the list, restart Steam.

After that, the script switches versions for you.

### Step 4 (optional): Check that it works

Run `./ge-proton-pilot.sh` again. It should show the new version next to
**Steam is using:** and say **Everything is up to date.** If you just did
step 3 and it still shows the old setting, close Steam once so it saves its
settings, then run the script again.

### Updates

Run the script again whenever you want to check for a new GE-Proton. To
update the script itself, download it again as in
[step 1](#step-1-download-the-script).

## A game doesn't run well – what now?

Go through these steps in order:

1. **Make sure the newest GE-Proton is used:** run `./ge-proton-pilot.sh`.
2. **Try an older GE-Proton series.** GE-Proton comes in series (9, 10, 11,
   …), and a game sometimes works better with an older one. If the two
   series before the current one aren't installed yet, the script asks
   whether to install them (GE-Proton9 and 10 only on normal x86_64 PCs):

   ```text
     ➜ Install GE-Proton10 or GE-Proton9 as well, to test a game with it? [y/N]
   ```

   Type `y`, then answer yes or no for each of them. For any other series
   or an exact version, run for example `./ge-proton-pilot.sh --install 10`
   or `./ge-proton-pilot.sh --install GE-Proton9-27`. This doesn't change
   Steam's default.
3. **Choose the version for this game only:** in your Steam library,
   right-click the game → **Properties** → **Compatibility**, and pick the
   version under **Select compatibility tool**. If it isn't in the list,
   restart Steam. Steam's own Proton versions are in the same list.
4. **To go back to the settings from before a change,** put back one of the
   backups the script made, see
   [Undo a change](docs/how-it-works.md#undo-a-change).

GE-Proton Pilot only installs GE-Proton and can't fix a game itself. For
problems with a game under GE-Proton, see the
[GE-Proton project](https://github.com/GloriousEggroll/proton-ge-custom).
For messages from the script, see
[Questions and problems](docs/troubleshooting.md).

## All options

Without options, the script asks before every step. The options are for
single tasks and for running it from other scripts or on a schedule:

| Option | What it does |
|---|---|
| `--check` | Only checks. Prints whether an update is available or Steam isn't using the newest version yet, and changes nothing. |
| `--auto` | Installs the newest version and makes it Steam's default **without asking**. Only runs while Steam is closed. Games you set to a specific version and old versions are left alone. |
| `--install VERSION` | Installs one version **without** changing Steam's default, for example for a game that needs an older one. `VERSION` is a series like `10` (its newest release) or an exact version like `GE-Proton10-34` (without `-x86_64` at the end). Clean-up never offers that series, or an exact version installed this way, for deletion afterwards. Steam may stay open; restart it afterwards so the version shows up. |
| `--steam KIND` | Which Steam to use if more than one is installed: `native`, `flatpak` or `snap`. Needed with `--check`, `--auto` or `--install` in that case. |
| `-h`, `--help` | Shows a short help text. |

Exit codes and an example for a schedule are in
[How it works](docs/how-it-works.md#advanced-options).

## More

- [Questions and problems](docs/troubleshooting.md): messages from the
  script, desktop shortcut, several Steam installations
- [How it works](docs/how-it-works.md): what a run does, GE-Proton series
  side by side, which files it changes, how to undo a change, exit codes
- [Contributing](CONTRIBUTING.md): reporting problems, running the tests
- [bnet-proton-guard](https://github.com/schaetzlein/bnet-proton-guard): if
  you run Battle.net in Steam, it keeps Battle.net starting after a game
  crash

## License

[MIT](LICENSE). GE-Proton itself has its own license; see the
[GE-Proton project](https://github.com/GloriousEggroll/proton-ge-custom).
