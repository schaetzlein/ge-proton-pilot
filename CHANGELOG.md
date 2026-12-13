# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased

### Changed

- README rewritten to be easier to follow: what you need, installation in
  numbered steps, what to do when a game doesn't run well, and all options.
  Special cases moved to `docs/troubleshooting.md`, background (series side
  by side, keep file, changed files, undo, exit codes) to
  `docs/how-it-works.md`, and the developer notes to `CONTRIBUTING.md`.
- The docs now say how to update the script itself (download it again),
  that `--install` and the offer of older series also add to the keep file,
  that clean-up suggests yes when every listed version is of the wrong
  type for this PC, and that only a wrong default is fixed automatically,
  not a wrong version a single game uses.
- New answers for "Steam was not found", a missing program, GE-Proton not
  showing up in Steam's list, and `--auto` before the one-time setup.

### Fixed

- `--check` returned 0 ("Up to date") when the newest version was installed
  but Steam had never saved a compatibility setting, so Steam wasn't using
  it. It now returns 10 and says that the one-time setup in Steam is needed.
- Clean-up offered an exact version installed with `--install` (for example
  `--install GE-Proton10-20`) for deletion on the next run when a newer
  build of the same series was installed. Such builds are now kept; the
  keep file lists them by name.
- If `sha512sum` was missing, the script suggested
  `sudo apt install sha512sum`, a package that doesn't exist. It now
  suggests `coreutils`.
