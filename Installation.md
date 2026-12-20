<!-- Generated from docs/ by tools/make_wiki.py. Do not edit in the wiki. -->

CactusPlot is a single program, `cactusplot`. It needs no other software: on Windows and macOS, and
in the Linux AppImage, everything it needs is bundled. The `.deb` and `.rpm` packages use the Qt 6
libraries that your distribution provides.

Check for packages on the [Releases page](https://github.com/StochasticCactus/CactusPlot/releases).

## Windows 10 and 11

- **Installer:** download `CactusPlot-<version>-win64.exe` and run it. It adds a Start menu entry
  and lets you open `.cplot`, `.agr` and `.xvg` files with CactusPlot.
- **Portable:** download the `.zip`, unpack it anywhere and run `bin\cactusplot.exe`.

Windows SmartScreen may warn about an "unrecognised app", because the program is not signed with a
paid certificate. Click **More info ▸ Run anyway**.

## macOS 11 (Big Sur) and later

Download `CactusPlot-macOS-universal.dmg`, open it and drag **CactusPlot** to **Applications**.
The same app runs natively on Apple silicon and Intel Macs. It is a normal macOS app:
**XQuartz is not needed.**

The app is not notarised by Apple, so the first launch is blocked. Either:

- right-click (or Control-click) CactusPlot in Applications and choose **Open**, then **Open** again; or
- run this once in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/CactusPlot.app
```

To use the command line on a Mac, call the program inside the bundle, for example:

```bash
/Applications/CactusPlot.app/Contents/MacOS/CactusPlot -hardcopy data.dat -o figure.pdf
```

### Terminal launcher for a macOS source install

After installing to `~/Applications`, run the following from the repository root.
This replaces a previous symlink without writing through it to the app executable.

```bash
mkdir -p "$HOME/.local/bin"
if [ -L "$HOME/.local/bin/cactusplot" ]; then unlink "$HOME/.local/bin/cactusplot"; fi
install -m 755 packaging/macos/cactusplot "$HOME/.local/bin/cactusplot"
export PATH="$HOME/.local/bin:$PATH"
cactusplot --version
```

Add the export line to `~/.zshrc` if needed. For a system-wide app, also set
`export CACTUSPLOT_APP=/Applications/CactusPlot.app`. The launcher uses the bundled
Cocoa plugin first and checks Homebrew Qt if it is missing. Its Qt settings apply
only to CactusPlot.

## Linux

### AppImage (any distribution)

The AppImage runs on Ubuntu 22.04 and newer and on Linux Mint 21 and newer. It also runs on Debian
12, current Fedora, openSUSE, Arch, Pop!_OS and other distributions of the same age, on X11 and on
Wayland (GNOME, KDE Plasma, COSMIC, Cinnamon and others).

1. Download `CactusPlot-x86_64.AppImage`.
2. Make it executable: right-click ▸ **Properties** ▸ **Permissions** ▸ tick **Allow executing file
   as program**. In a terminal, run `chmod +x CactusPlot-x86_64.AppImage` instead.
3. Double-click it, or run `./CactusPlot-x86_64.AppImage`.

If nothing happens, your system lacks FUSE 2, which AppImages need. Install it:

```bash
sudo apt install libfuse2t64      # Ubuntu 24.04, Mint 22, Pop!_OS 24.04
```
```bash
sudo apt install libfuse2         # Ubuntu 22.04, Mint 21
```
```bash
sudo dnf install fuse-libs        # Fedora
```

You can also run it without FUSE: `./CactusPlot-x86_64.AppImage --appimage-extract-and-run`.

### Ubuntu, Debian, Linux Mint, Pop!_OS (`.deb`)

The `.deb` needs Qt 6.4 or newer. That means Ubuntu 24.04, Debian 12, Linux Mint 22 or Pop!_OS 24.04
and later. On older releases, use the AppImage.

```bash
sudo apt install ./cactusplot_*_amd64.deb
```

Each build's package has its own version (for example `0.9.0-15`), so installing a newer one
replaces the old one. `cactusplot -version` shows which build is installed.

This adds a menu entry, opens `.cplot`, `.agr` and `.xvg` files by double-click, and installs two
commands: `cactusplot` and `cactusbat` (the batch version, like `gracebat`). Remove it with
`sudo apt remove cactusplot`.

### Fedora, openSUSE (`.rpm`)

```bash
sudo dnf install ./cactusplot-*.x86_64.rpm
```

### Arch Linux and Manjaro

A `PKGBUILD` is in `packaging/arch/`:

From the root of your local checkout, run

```bash
cd packaging/arch && makepkg -si
```

This builds the checked-out branch.

### Flatpak

A Flatpak manifest is in `packaging/flatpak/`. It is not on Flathub yet. To build it yourself, see
[Development](Development#flatpak).

## Building from source

If there is no package for your system, building takes a few minutes. See
[Development](Development#building).

## Checking the installation

On macOS, use the executable inside the app bundle. For a source install, run
`"$HOME/Applications/CactusPlot.app/Contents/MacOS/CactusPlot" -version`.

On Linux with a system package, run

```bash
cactusplot -version
```

This prints the version, the Qt version, and the output formats your build can write.
