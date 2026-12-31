<div align="center">

<a href="https://github.com/oviron/AyuGramDesktop"><img src="https://raw.githubusercontent.com/oviron/oviron/main/brand/banner-AyuGramDesktop.jpg" alt="AyuGram Desktop: AyuGram on current Telegram Desktop" width="100%"></a>

<p>
  <a href="https://github.com/oviron/AyuGramDesktop/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/AyuGramDesktop?style=flat-square&color=5CB3FF" alt="Release"></a>
  <a href="https://github.com/oviron/AyuGramDesktop/actions/workflows/checks.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/AyuGramDesktop/checks.yml?branch=dev&style=flat-square&label=checks" alt="Checks"></a>
  <img src="https://img.shields.io/badge/platform-Windows_x64_%7C_macOS-162B3D?style=flat-square" alt="Windows x64 and macOS">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-2B6CB0?style=flat-square" alt="License: GPL-3.0"></a>
</p>

</div>

# AyuGram

![AyuGram Logo](.github/AyuGram.png) ![AyuChan](.github/AyuChan.png)

[ English  |   [Русский](README-RU.md) ]

This maintenance fork of [AyuGram](https://github.com/AyuGram/AyuGramDesktop)
follows Telegram Desktop releases and adds the fixes listed in the
[changelog](CHANGELOG.md). It adds no fork-specific features or personal
branding and preserves upstream attribution. These builds are not official
upstream releases.

**Status:** maintained fork. Ready-made builds: Windows x64, and macOS for
Apple Silicon and Intel. On Linux, use the upstream packages below.

Release artifacts are built from the tagged source by GitHub Actions with
automatic updates disabled. See [release details](docs/releasing.md).

## Features

- Full ghost mode (flexible)
- Messages history
- Anti-recall
- Font customization
- Streamer mode
- Local Telegram Premium
- Translator
- Media preview & quick reaction on force click (macOS)
- Enhanced appearance

And many more. Check out our [Documentation](https://docs.ayugram.one/desktop/).

<h3>
  <details>
    <summary>Preview</summary>
    <table>
      <tr>
        <td><img src='.github/demos/demo1.png' width='268' alt='Preferences'></td>
        <td><img src='.github/demos/demo2.png' width='268' alt='AyuGram Options'></td>
        <td><img src='.github/demos/demo3.png' width='268' alt='Message Filters'></td>
      </tr>
      <tr>
        <td><img src='.github/demos/demo4.png' width='268' alt='Appearance'></td>
        <td><img src='.github/demos/demo5.png' width='268' alt='Chats'></td>
      </tr>
    </table>
  </details>
</h3>

## Downloads

Technical maintenance builds for macOS and Windows are available from this
fork's [Releases](https://github.com/oviron/AyuGramDesktop/releases). They are
not publisher-signed or notarized; verify `SHA256SUMS.txt` before installation.
Package-manager commands below still belong to upstream or their maintainers.

### Windows

#### Official

You can download prebuilt Windows binary from [Releases tab](https://github.com/AyuGram/AyuGramDesktop/releases) or from
the [Telegram channel](https://t.me/AyuGramReleases).

#### Winget

```bash
winget install RadolynLabs.AyuGramDesktop
```

#### Scoop

```bash
scoop bucket add extras
scoop install ayugram
```

#### Self-built

Follow [official guide](https://github.com/AyuGram/AyuGramDesktop/blob/dev/docs/building-win-x64.md) if you want to
build by yourself.

### macOS

#### Official

You can download prebuilt macOS package from [Releases tab](https://github.com/AyuGram/AyuGramDesktop/releases).

#### Homebrew

```bash
brew install --cask ayugram
```

### Arch Linux

#### From source (recommended)

Install `ayugram-desktop` from [AUR](https://aur.archlinux.org/packages/ayugram-desktop).

#### Prebuilt binaries

Install `ayugram-desktop-bin` from [AUR](https://aur.archlinux.org/packages/ayugram-desktop-bin).

Note: these binaries aren't officially maintained by us.

### NixOS

#### Flake (recommended)

Install `ayugram-desktop` from [ndfined-crp/ayugram-desktop](https://github.com/ndfined-crp/ayugram-desktop)

#### Nixpkgs

Install `ayugram-desktop` from [nixpkgs](https://search.nixos.org/packages?channel=unstable&show=ayugram-desktop)

### ALT Linux

[Sisyphus](https://packages.altlinux.org/en/sisyphus/srpms/ayugram-desktop/)

### Gentoo Linux

See [this repository](https://codeberg.org/OverLessArtem/ayugram-ebuild-gentoo) for installation manual.

### Void Linux
See [this repository](https://codeberg.org/OverLessArtem/ayugram-template-void) for installation manual.

### EPM

`epm play ayugram`

### Fedora

From [RPM Fusion](https://admin.rpmfusion.org/pkgdb/package/free/ayugram-desktop/) repository.

```bash
dnf install ayugram-desktop
```

### Any other Linux distro

Flatpak: https://github.com/0FL01/AyuGramDesktop-flatpak

Or follow the [official guide](https://github.com/AyuGram/AyuGramDesktop/blob/dev/docs/building-linux.md).

## Related projects

- [taugram](https://github.com/oviron/taugram): Telegram for macOS with ghost mode, a fork of kidzyaka/taugram
- [regram](https://github.com/oviron/regram): Telegram for Windows 11 with ghost mode, a fork of Unigram
- [NagramXF-personal](https://github.com/oviron/NagramXF-personal): Nagram XF for Android with fixes that are still waiting upstream

## Donation

Enjoy using **AyuGram**? Consider sending us a tip!

[Here's available methods.](https://docs.ayugram.one/donate/)

## Credits

### Telegram clients

- [Telegram Desktop](https://github.com/telegramdesktop/tdesktop)
- [Kotatogram](https://github.com/kotatogram/kotatogram-desktop)
- [64Gram](https://github.com/TDesktop-x64/tdesktop)
- [Forkgram](https://github.com/forkgram/tdesktop)

### Libraries used

- [JSON for Modern C++](https://github.com/nlohmann/json)
- [SQLite](https://github.com/sqlite/sqlite)
- [sqlite_orm](https://github.com/fnc12/sqlite_orm)
- [androidx sources](https://github.com/androidx/androidx)

### Icons

- [Solar Icon Set](https://www.figma.com/community/file/1166831539721848736)

### Bots

- [TelegramDB](https://t.me/tgdatabase) for username lookup by ID (until closing free inline mode at 2 April 2026)
