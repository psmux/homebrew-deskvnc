# DeskVNC Homebrew tap

A [Homebrew](https://brew.sh) tap for the macOS builds of
[DeskVNC](https://github.com/psmux/DeskVNC), a native VNC, RDP and SSH client.

## Install

```sh
brew tap tarasifua/deskvnc
brew install --cask deskvncviewer    # the viewer app
brew install --cask deskvnc-support  # the Support app, for helping someone else
```

Homebrew asks you to trust a third-party tap the first time, with
`brew trust tarasifua/deskvnc`.

## Available casks

| Cask | App | Release asset |
| --- | --- | --- |
| `deskvncviewer` | `DeskVNCViewer.app` | `DeskVNCViewer_<version>_universal.dmg` |
| `deskvnc-support` | `DeskVNC Support.app` | `DeskVNC-Support-macOS.zip` |

Both need macOS 12 (Monterey) or newer. The builds are signed and notarized by
the DeskVNC author; this tap only points Homebrew at the release files.

## Upgrade and remove

```sh
brew upgrade --cask deskvncviewer deskvnc-support
brew uninstall --cask deskvncviewer deskvnc-support
brew uninstall --zap --cask deskvncviewer deskvnc-support   # also settings
```

## Updating for a new release

```sh
scripts/homebrew-update.sh <version>   # rewrites Casks/ from the release SHA256SUMS.txt
```

The casks are generated, so edit the script rather than the files under
`Casks/`. `brew livecheck --cask deskvncviewer deskvnc-support` tells you when a
release is waiting.

## License

The cask definitions here are released into the public domain (see `LICENSE`).
DeskVNC itself is dual licensed MIT OR Apache-2.0 by its author.
