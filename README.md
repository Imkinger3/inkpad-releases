# Inkpad Releases

Official prebuilt installers for **Inkpad** (handwritten Xournal++ `.xopp` notebook with Typst & true RTL support).

This repository hosts **compiled release binaries only** (no source code) so Inkpad's built-in updater can check for and download updates automatically without requiring a GitHub account or token.

## Download & Install

Grab the latest release from the **[Releases](https://github.com/Imkinger3/inkpad-releases/releases/latest)** page:

### Windows (x64)
- Download and run **`InkPad-GTK-Setup-<version>.exe`**. InkPad tells you when a newer version is out.
- Or extract **`InkPad-GTK-<version>-windows-portable.zip`** for a portable copy.

### Arch Linux (x86_64)
- Download **`inkpad-gtk-<version>-1-x86_64.pkg.tar.zst`** and install via `pacman`:
  ```bash
  sudo pacman -U inkpad-gtk-<version>-1-x86_64.pkg.tar.zst
  ```

### Verify Downloads
Compare file hashes against **`SHA256SUMS.txt`** attached to each release.
