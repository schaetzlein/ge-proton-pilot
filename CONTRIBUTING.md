# Contributing

Thanks for helping to keep GE-Proton up to date on Linux!

## Reporting problems

[Open an issue](https://github.com/schaetzlein/ge-proton-pilot/issues) and
include the script's output and how Steam is installed (standard, Flatpak or
Snap). Please remove personal data (user names in paths) before posting.

GE-Proton Pilot only installs GE-Proton and can't fix a game itself. For
problems with a game under GE-Proton, see the
[GE-Proton project](https://github.com/GloriousEggroll/proton-ge-custom).

## Development

The tests run the script in a fake environment: a temporary home folder,
made-up Steam settings, and stand-ins for `curl`, `pgrep`, `steam`,
`flatpak`, `snap` and `uname`. They
never touch your real Steam or go online. Please keep it that way.

```bash
tests/run.sh            # run everything (also runs shellcheck if installed)
tests/run.sh cleanup    # run only tests whose name contains "cleanup"
```

To also run [shellcheck](https://www.shellcheck.net/), install it with
`sudo apt install shellcheck`. To use a copy that isn't on your PATH, set
`SHELLCHECK=/path/to/shellcheck`. Please run the tests before you open a
pull request.

## Pull requests

- Keep changes focused; one topic per pull request.
- Add or update tests for changed behaviour.
- Code, comments, docs and commit messages are in English.
- Add an entry to the `Unreleased` section of `CHANGELOG.md` if users notice
  the change.
