<div align="center">

<img src="docs/logo.png" alt="shipo" width="600" />

**Releases and updates for desktop apps**

[<img src="https://badges.ws/crates/v/shipo" alt="version" />](https://crates.io/crates/shipo)
[<img src="https://badges.ws/crates/docs/shipo" alt="docs" />](https://docs.rs/shipo)
[<img src="https://badges.ws/github/license/vladkens/shipo" alt="license" />](https://github.com/vladkens/shipo/blob/main/LICENSE)
[<img src="https://badges.ws/badge/follow-@uid127-black" alt="follow @uid127" />](https://x.com/uid127)

</div>

The `shipo` command turns your app's built binaries into installers for macOS, Windows and Linux, plus a signed update feed. The `shipo` crate runs inside your app and updates it in place from that feed. Any one machine, Linux, Mac or Windows, packs every platform.

## 🌟 Features

- 📦 **Every installer from one machine**: DMG, Windows setup, AppImage and .deb
- 🍏 **Builds and signs the DMG on Linux**: a Mac is optional
- 🧰 **Runs with just `curl`** on Linux, a Mac or Windows
- 🪟 **Installs for the current user** on Windows, with a Start menu entry
- 🪶 **A tiny updater**: 1 dependency on Linux, 3 on Windows, 8 on macOS
- 🔐 **Signed updates**, with a spare key to replace a leaked one
- 🔄 **Updates silently after the app quits**, restarts it and reports any failure
- 📄 **A plain-text feed** any client can read ([Feed](#-feed))

## ⚡ Quick start

```sh
cargo install --locked shipo
```

1. Make the feed's keys: `shipo keygen update.key update-spare.key` ([Keys](#-keys)).
2. Add the `shipo` crate to your app with both public keys ([Updater](#-updater)).
3. Put the built binaries in `dist/` and pack a release: `shipo release dist --tag v1.0.0` ([Packer](#-packer)).

## 🔑 Keys

The feed is signed with Ed25519. Your app holds two public keys and takes a feed signed by either: the working key signs every release, the spare stands by to replace it. Use a key pair per app, so each app takes only its own feed: the feed doesn't name its app.

```sh
shipo keygen update.key update-spare.key
```

It writes each private key to its file, readable by you alone, and prints both public keys for your app. Then:

1. Set `update.key` as the release job's secret: `gh secret set SHIPO_UPDATE_KEY < update.key`.
2. Keep `update-spare.key` in your password manager, out of CI.
3. Delete both files.

`shipo keygen --public <file>` prints a key file's public key, to tell which is which.

A PEM key, as `openssl genpkey -algorithm ed25519` writes it, works too, in a file or the secret.

### Replacing a key

When the working key leaks, the spare signs the release that drops it:

1. Make a new spare, `shipo keygen update-spare-2.key`, and keep it in your password manager.
2. In the app, replace the leaked public key with the new spare's.
3. Set `SHIPO_UPDATE_KEY` to the old spare and release at once: the installed apps trust it, so they take the release that no longer trusts the leaked key. The old spare is the working key from now on.

A leaked or lost spare is replaced the same way, with the working key signing. With both keys lost, people download the next release by hand.

## 📚 Updater

```sh
cargo add shipo --no-default-features
```

```rust
/// The feed and the public keys `shipo keygen` printed: the working one and the spare.
const FEED: shipo::Feed = shipo::Feed::new(
  "https://github.com/me/hello/releases/latest/download/update.txt",
  &["<working public key>", "<spare public key>"],
);

fn main() {
  // First, before the arguments and any window. Your app's binary is also its installer:
  // started by an update, `finish` installs it and exits; otherwise it returns.
  if let Some(e) = shipo::finish() {
    eprintln!("the update failed: {e}"); // the installer's error, once, to show in your UI
  }

  // The app.
}

/// On a thread of the app's own, when the user asks; the app quits after it, within 30 s.
fn update() -> shipo::Result<()> {
  let Some(release) = shipo::check(&FEED, env!("CARGO_PKG_VERSION"))? else { return Ok(()) };
  let staged = shipo::download(&release, |done, total| println!("{done} of {total}"))?;
  shipo::install(staged)
}
```

To show the steps and install only when the user says so, as Sparkle's Ready to Install does, call `stage` instead of `download`: it tells each `shipo::Step` (the bytes, then `Verify`, then `Unpack`, which on macOS mounts the image and checks the new app's signature) and stops with `Error::Cancelled` once its `AtomicBool` is set from another thread, removing what it fetched. Nothing is installed before `install`, so the app can keep the `Staged` update until the user clicks, and drop it to throw it away.

The installer waits for the app to quit, puts the new version in and restarts it with the same arguments. If that fails, macOS and Linux put the old version back and Windows reruns the app in its folder; the next `finish` returns the error. `shipo::supported()` tells up front whether this install can update in place, and [examples/update.rs](examples/update.rs) is a console app that updates itself.

A pre-release (a version with `-`, such as `1.3.0-rc.1`) doesn't update itself, not even to `1.3.0`: `check` returns `Error::Unsupported`, and testers install the next build by hand. A release does update to a newer pre-release the feed offers. So publish pre-releases with `gh release create --prerelease`, and the `releases/latest` feed stays on the last release.

The updater uses the system's HTTP; the dependency counts above leave out 6 crates that derive the error type at build time.

### Fake update

To see your updater's offer, progress and error screens with no release, mark the feed fakeable and run the app with `SHIPO_FAKE_UPDATE` set, a dev build too. `check` offers that version (`none`: nothing newer) after a second with no network, `download` counts to 100% in about 5 s and unpacks for a second, fetching nothing, and `install` fails with `Error::Install`, nothing installed. A suffix `:fail-check` fails the check with `Error::Http` as offline (a malformed value too), `:fail-download` the download with `Error::Mismatch` at 40%. `check` ignores the variable for a feed not marked; `shipo::supported()`, which knows no feed, is `Ok` while it is set, and `shipo::faking()` tells whether it is, for the app's own gates of its updater. `SHIPO_UPDATE_ERROR=<text>` shows the failed-relaunch screen: `shipo::finish()` returns it as `Error::Install`.

```rust
const FEED: shipo::Feed = shipo::Feed::new(URL, KEYS).fakeable();
```

```sh
SHIPO_FAKE_UPDATE=1.2.0 ./app   # or none, 1.2.0:fail-check, 1.2.0:fail-download
```

## 📦 Packer

shipo packs on Linux (x86_64 or aarch64), an Apple silicon Mac or x64 Windows. It needs `curl`; on a Mac it also uses the tools macOS ships.

Your app's `Cargo.toml` describes the app:

```toml
[package]
name = "hello"
version = "1.2.0"
authors = ["Jane Doe <jane@example.com>"]
repository = "https://github.com/me/hello"

[package.metadata.shipo]
id = "com.example.hello"
name = "Hello"
icon = "assets/icon.png"
comment = "Says hello"
publisher = "Example Labs"

[package.metadata.shipo.macos]
accessory = true
entitlements = "assets/hello.entitlements"
plist.NSMicrophoneUsageDescription = "Hello hears you."
localizations.ru.NSMicrophoneUsageDescription = "Hello слышит вас."

[package.metadata.shipo.windows]
app-id = "7d3f1c2a-5b8e-4f61-9a0d-2c4e6b8f1a35"
copyright = "© 2026 Example Labs"

[package.metadata.shipo.linux]
categories = ["Utility"]
deb-package = "hello"
deb-depends = ["libasound2t64 | libasound2"]
deb-recommends = ["libgtk-3-0"]
```

shipo reads these from `[package]`, or from `[workspace.package]` for `version`, `authors` and `repository`:

- `version`: the release's version, so its tag is `v1.2.0`; macOS and Windows keep its numbers (1.2.0 of 1.2.0-beta.1)
- `authors`: the first is the publisher by default; the .deb needs one with a mail, `Name <mail>`
- `repository`: the GitHub repository whose release the feed links, for `--tag`
- `name`, `default-run`, the bin targets: the binary to pack, the only one, else `default-run`, else the one named as the package

`[package.metadata.shipo]` takes these keys, any other is an error; paths are from the `Cargo.toml`'s folder:

| Key | Type | Default | What it does |
|---|---|---|---|
| `id` | string | required | the reverse-DNS bundle id: never change it |
| `name` | string | required | the name people see, and the files' prefix |
| `icon` | path | required | a square PNG, 1024 px or more |
| `comment` | string | none | a line about the app, for the menus and the .deb |
| `publisher` | string | the first author, else from `id` | who makes the app, on Windows and in the .deb |

`[package.metadata.shipo.macos]`:

| Key | Type | Default | What it does |
|---|---|---|---|
| `accessory` | bool | `false` | a menu bar app, without a Dock icon |
| `entitlements` | path | none | the entitlements plist to sign with; not the App Sandbox, as a sandboxed app can't update itself |
| `contents` | path, from the binary's folder | none | a folder copied into the app's `Contents`, such as `Library/Input Methods/Hello Input.app`; each `.app` in it is signed before yours, anew and with no entitlements; no symlinks |
| `plist` | table | none | Info.plist keys to add or override, like usage strings |
| `localizations` | table | none | the app's languages besides English, by their `.lproj` names (`ru`, `pt-BR`, `zh-Hans`), each a table of `plist` strings translated; `de = {}` only lists a language |

`[package.metadata.shipo.windows]`:

| Key | Type | Default | What it does |
|---|---|---|---|
| `app-id` | string, a GUID | made from `id` | the setup's AppId: never change it |
| `copyright` | string | `© <publisher>` | the exe's and setup's copyright |

`[package.metadata.shipo.linux]`:

| Key | Type | Default | What it does |
|---|---|---|---|
| `categories` | list | `["Utility"]` | the app menu's categories |
| `deb-package` | string | the binary's name, lowercase, `_` as `-` | the .deb's package name |
| `deb-depends` | list | `libc6 (>= <the binary's glibc>)` | the packages the .deb needs; shipo adds that `libc6` unless you list one |
| `deb-recommends` | list | none | the packages the .deb recommends |

On Linux, set your window's app id (Wayland) and WM_CLASS (X11) to `id`, so docks match the window to the app's menu entry and icon. The binary needs the glibc it was built with or newer, so build it on the oldest Ubuntu you support: shipo writes that glibc into the .deb's `Depends`.

Put the release builds, x86_64 or aarch64, in `dist/<target>/<bin>[.exe]`, such as `dist/aarch64-apple-darwin/hello`, and run:

```sh
shipo release dist                   # the installers of a dev build, Hello-dev-*
shipo release dist --tag v1.2.0      # a release, Hello-v1.2.0-*: signed, notarized, and update.txt
shipo feed --url https://example.com/hello/{version} dist/*.dmg dist/*-setup.exe dist/*.AppImage
shipo app --bin target/release/hello # the signed Hello.app alone, to try it on a Mac
```

`shipo app` also takes `--id`, `--name` and `--icon` in place of the config's, for a dev build beside the installed app, such as `Hello Dev.app`.

A CLI ships its bare binary, in a tarball for Homebrew say, and needs no config: `shipo sign hello --id com.example.hello` signs a macOS binary in place by the Developer ID, with the hardened runtime, the identifier `--id` and, with `--entitlements <plist>`, its entitlements. On a Mac the keychain's Developer ID signs, elsewhere the `APPLE_CERTIFICATE` secrets below; without one it fails, never signing ad hoc. A build that stays on your Mac takes `--no-timestamp`: it signs offline, without Apple's timestamp, which only notarization needs.

Ship one OS only? Put only its build in `dist/`: shipo packs what it finds.

It writes the installers into `dist/`, and with `--tag` the signed feed, `update.txt`:

| File | Updated by |
|---|---|
| `Hello-dev-macos-aarch64.dmg` | shipo |
| `Hello-dev-windows-x64-setup.exe` | shipo |
| `Hello-dev-linux-x86_64.AppImage` | shipo |
| `Hello-dev-linux-x86_64.deb` | apt or the user |

With `--tag v1.2.0`, `v` and the app's version, the files are `Hello-v1.2.0-…` and the feed links them in that GitHub release: upload them as they are. GitHub keeps only `A-Z a-z 0-9 . _ -` in file names, so a release's `name` takes only these.

`shipo feed` signs a feed for files served elsewhere and writes it to `target/distrib/update.txt`. `shipo --help` lists the commands, and `shipo <command> --help` the options of each.

macOS releases need a paid Apple Developer ID, and an App Store Connect API key for notarization. A release takes these secrets:

| Variable | What |
|---|---|
| `SHIPO_UPDATE_KEY` | the feed's private key, see [Keys](#-keys); or `--key <file>` |
| `APPLE_CERTIFICATE` | the Developer ID Application certificate, a base64 `.p12` (OpenSSL 3 exports one with `-legacy`) |
| `APPLE_CERTIFICATE_PASSWORD` | its password |
| `APPLE_API_KEY` | the App Store Connect API key, the `.p8`'s text, for notarization |
| `APPLE_API_KEY_ID` | its key id |
| `APPLE_API_ISSUER` | its issuer id |

On Linux shipo signs the app and the DMG with the certificate and notarizes the DMG. On a Mac the keychain's Developer ID signs, and the `APPLE_CERTIFICATE*` secrets go unused. On macOS the updater installs only a release signed with the same Developer ID as the running app.

A dev build, without `--tag`, needs no secrets. The app is signed ad hoc on Linux, or on a Mac by a local identity shipo creates in the login keychain. The DMG is notarized only when the `APPLE_API_*` secrets are set.

## 📄 Feed

The feed is one signed text file, `update.txt`: host it anywhere, no update server needed. `shipo release --tag` writes it beside the installers, and `shipo feed` for files served elsewhere:

```text
version 1.2.0
notes https://github.com/me/hello/releases/tag/v1.2.0
macos-aarch64 394788 <sha512> https://github.com/me/hello/releases/download/v1.2.0/Hello-v1.2.0-macos-aarch64.dmg
windows-x86_64 285930 <sha512> https://github.com/me/hello/releases/download/v1.2.0/Hello-v1.2.0-windows-x64-setup.exe
linux-x86_64 412204 <sha512> https://github.com/me/hello/releases/download/v1.2.0/Hello-v1.2.0-linux-x86_64.AppImage
sig <signature>
```

| Line | What it holds |
|---|---|
| `version <version>` | the release's version without `v`, such as `1.2.0` or `1.3.0-rc.1`; versions compare in semver order, `1.2` equals `1.2.0` and a `+build` is ignored |
| `notes <url>` | optional: the release's page |
| `<os>-<arch> <size> <sha512> <url>` | a platform's file: its size in bytes, its SHA-512 and its URL |
| `sig <signature>` | the Ed25519 signature of every byte before this line |

A platform is `macos`, `windows` or `linux` and `x86_64` or `aarch64`, as Rust names them, so the record is `windows-x86_64` while the file name says `x64`, as Windows does.

- One record per line, fields split by single spaces, lines ending in LF or CRLF, UTF-8, at most 1 MiB.
- No empty lines; `version` once; `notes` and each platform at most once; `sig` last. The SHA-512 and the signature are 128 hex digits, either case.
- URLs are https, or http to `127.0.0.1`, `localhost` or `[::1]` for tests. An app skips a line whose first word it doesn't know, so a newer feed still updates an app on an older shipo.

## 🚀 Releasing from GitHub Actions

Build the binaries on each OS, then pack them on Ubuntu, where the secrets are; the apps find the feed at `https://github.com/me/hello/releases/latest/download/update.txt`:

```yaml
on:
  push:
    tags: ["v*"]

jobs:
  build:
    strategy:
      matrix:
        include:
          - { os: macos-latest, target: aarch64-apple-darwin }
          - { os: windows-latest, target: x86_64-pc-windows-msvc }
          - { os: ubuntu-22.04, target: x86_64-unknown-linux-gnu } # its glibc is the oldest the app runs on
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - run: cargo build --release --target ${{ matrix.target }}
      - uses: actions/upload-artifact@v7
        with:
          name: ${{ matrix.target }}
          path: target/${{ matrix.target }}/release/hello${{ runner.os == 'Windows' && '.exe' || '' }}

  release:
    needs: build
    runs-on: ubuntu-latest
    permissions: { contents: write }
    steps:
      - uses: actions/checkout@v7
      - uses: actions/download-artifact@v8
        with: { path: dist } # dist/<target>/hello[.exe]
      - run: cargo install --locked shipo
      - run: shipo release dist --tag "$GITHUB_REF_NAME"
        env:
          SHIPO_UPDATE_KEY: ${{ secrets.SHIPO_UPDATE_KEY }}
          APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
          APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
          APPLE_API_KEY: ${{ secrets.APPLE_API_KEY }}
          APPLE_API_KEY_ID: ${{ secrets.APPLE_API_KEY_ID }}
          APPLE_API_ISSUER: ${{ secrets.APPLE_API_ISSUER }}
      - run: gh release create "$GITHUB_REF_NAME" dist/Hello-* dist/update.txt
        env: { GH_TOKEN: "${{ github.token }}" }
```

## 🆚 Compared

Every crate an updater pulls in ships inside your app and must be trusted: shipo's updater adds only 8 to 15 crates and uses the OS's own HTTP.

| | **shipo** | [cargo-packager](https://github.com/crabnebula-dev/cargo-packager) | [Tauri](https://v2.tauri.app/distribute/) | [Velopack](https://github.com/velopack/velopack) | [Sparkle](https://sparkle-project.org) | [Conveyor](https://conveyor.hydraulic.dev) |
|---|---|---|---|---|---|---|
| Packs every OS from one machine | ✅ | ❌ | ❌ | ✅ on a Mac | ➖ updater only | ✅ |
| macOS release from Linux | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Crates in your app, Linux / Windows / macOS | **8 / 10 / 15** | 114 / 117 / 125 | +42 / +42 / +53 | 107 / 115 / 107 | — | — |
| Signs and notarizes macOS | ✅ | ✅ | ✅ | ✅ | ➖ left to the developer | ✅ |
| Signs Windows (Authenticode) | ❌ | ✅ signtool or a custom command | ✅ signtool or a custom command | ✅ signtool, Azure Trusted Signing | — macOS only | ✅ from any OS, cloud signing |
| Signed updates | ✅ with a spare key | ✅ one key | ✅ one key | ❌ HTTPS only | ✅ one key | ✅ |
| Delta updates | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| License | MIT | MIT/Apache-2.0 | MIT/Apache-2.0 | MIT | MIT | paid (free for open source) |

Crates: `cargo tree` of an app with only the updater, on 2026-10-30; for Tauri, what its updater adds. One key: a leaked key can't be replaced by an update. HTTPS only: whoever can change the hosting can ship an update. Sparkle is the reference on macOS; cargo-packager and Tauri also make MSI, .rpm or pacman.

## 🗺️ Roadmap

- Windows code signing (Authenticode) from any OS, with cloud signing services.
- A C library (a .dylib, .so or .dll and a header), so apps in other languages can use the updater.
- Update channels, such as beta and stable.
- A minimum OS version per release, so an app on an older system skips an update it can't run.

## 🤖 How it's made

shipo is built with AI agents following [AGENTS.md](AGENTS.md): I choose what to build, review the changes and test them on real machines. Before agents, I wrote software by hand for years ([macmon](https://github.com/vladkens/macmon), [twscrape](https://github.com/vladkens/twscrape), [ecloop](https://github.com/vladkens/ecloop)). Releases are rare on purpose: I'd rather test and polish a set of changes than ship each one as it lands, and I try not to break your config or data; when something has to break, [changelog.md](changelog.md) says so.

## 🤝 Contributing

Pull requests are welcome, including ones made with agents: point yours at [AGENTS.md](AGENTS.md).

## 📝 License

Distributed under the [MIT License](LICENSE).
