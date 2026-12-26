## v0.2.5 – 2026-12-26

macOS apps that ship an input method or a helper app inside.

### Features

- Added `contents` to the macOS config: a folder beside your binary that goes into the app's `Contents`, such as an input method or a helper app, each `.app` in it signed before yours. (#27)
- Added `--no-timestamp` to `shipo sign`, to sign a local build on a Mac offline. (#26)

**Full Changelog**: https://github.com/vladkens/shipo/compare/v0.2.4...v0.2.5

## v0.2.4 – 2026-12-06

Command-line tools signed with their entitlements.

### Features

- Added `--entitlements` to `shipo sign`, to sign a command-line tool with an entitlements plist, such as macOS 26's Enhanced Security.

**Full Changelog**: https://github.com/vladkens/shipo/compare/v0.2.3...v0.2.4

## v0.2.3 – 2026-12-04

Command-line tools signed for macOS too, on Linux as on a Mac.

### Features

- Added `shipo sign`, which signs a command-line tool's macOS binary in place with your Developer ID, such as for a Homebrew tarball, with no app config. It never signs ad hoc: without a Developer ID it fails.

**Full Changelog**: https://github.com/vladkens/shipo/compare/v0.2.2...v0.2.3

## v0.2.2 – 2026-11-18

Updates users can follow and cancel, and macOS apps in more languages than English.

### Features

- Added `shipo::stage`, which downloads, checks and prepares an update step by step with progress and can be cancelled, so your app can show "Downloading… Cancel", then "Install and Relaunch" when the user clicks it.
- Added `localizations` to the macOS config: macOS lists your app's languages and shows Info.plist texts, like the microphone prompt, in the user's language.

**Full Changelog**: https://github.com/vladkens/shipo/compare/v0.2.1...v0.2.2

## v0.2.1 – 2026-11-02

Dev builds of your app next to the released one, and help for every command.

### Features

- Added `--id`, `--name` and `--icon` to `shipo app`, to build a dev copy of your macOS app that sits next to the released one without replacing it.
- Added `--help` to every command, showing its options.
- Added the command's usage to errors for a wrong argument; they now exit with code 2 instead of 1.

**Full Changelog**: https://github.com/vladkens/shipo/compare/v0.2.0...v0.2.1

## v0.2.0 – 2026-10-31

A classic Windows setup wizard, and every installer packed on any OS.

### Features

- Added a new Windows setup with a classic install wizard, an optional desktop shortcut and a silent `/S` mode.
- Windows apps installed with v0.1 move to the new setup on their next update, with no reinstall.
- Updates now work for Windows apps installed in a custom folder, picked in the wizard or set with `/D=`.
- Added packing on Windows: Linux, macOS or Windows builds every installer, with nothing else to install.
- Added a prebuilt packer for Windows.
- Added `SHIPO_FAKE_UPDATE=<version>` to preview your app's update UI without a release, for feeds marked `.fakeable()`.
- Added reproducible packages: with `SOURCE_DATE_EPOCH` set, every OS packs the same bytes, apart from a DMG signed with an identity and the feed listing it.

### Fixes

- Fixed update network errors on Windows showing a bare code instead of a message.

**Full Changelog**: https://github.com/vladkens/shipo/compare/v0.1.0...v0.2.0

## v0.1.0 – 2026-10-30

First release: ship your desktop app to macOS, Windows and Linux from one machine, and let it update itself.

### Features

- Added installers for macOS (DMG), Windows (setup) and Linux (AppImage, .deb), all packed on one Linux machine or Mac.
- Added signing and notarization of macOS builds without a Mac.
- Added `shipo release`: one command makes the installers and a signed update feed, ready for a GitHub release.
- Added in-app updates: a small library downloads the update and installs it after the app quits.
- Added signed updates, with a spare key to replace a leaked one.
- Added an open, plain-text update feed ([spec.md](https://github.com/vladkens/shipo/blob/v0.1.0/spec.md)).

**Full Changelog**: https://github.com/vladkens/shipo/commits/v0.1.0
