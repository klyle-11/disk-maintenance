# Building Disk Intelligence

The desktop app is a Tauri app: the React UI (`frontend/src/`) plus a Rust
core (`core/`) compiled into one native binary. There is no Python backend to
bundle, no port and no sidecar.

## Prerequisites

### All platforms
- Node.js 18+
- Rust (stable, 1.77+): https://rustup.rs

### Windows
- Microsoft C++ Build Tools ("Desktop development with C++")
- WebView2: built into Windows 11. On Windows 10 the installer downloads it.

### macOS
- Xcode Command Line Tools (`xcode-select --install`)
- macOS 10.15+

### Linux (Debian/Ubuntu/Raspberry Pi OS)
```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file \
  libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

## CI builds (no local toolchain needed)

`.github/workflows/build.yml` runs on every push to `main` and every pull
request. It tests the Rust core and the di bridge, and builds the installers on
Windows, macOS, Linux x64 and Linux arm64 (Raspberry Pi). Download them from
the run's **Artifacts** (`disk-intelligence-windows`, `-macos`, `-linux`,
`-linux-arm64`). Run it by hand from the
Actions tab ("Run workflow") when you just need fresh installers.

## Quick start

```bash
./scripts/package.sh            # macOS: .app + .dmg
./scripts/package-linux.sh      # Linux: .deb, .rpm, AppImage
```
```batch
scripts\package.bat             :: Windows: .msi + setup .exe
```

Each script runs `npm install` and then `npm run dist` (`tauri build`), which
builds the frontend, compiles the Rust core in release mode and bundles it.
Build each OS's installers on that OS.

## Manual steps

```bash
cd frontend
npm install
npm run dist                    # = tauri build
npx tauri build --bundles deb   # just one bundle type
npx tauri build --debug --no-bundle   # quick debug binary, no installer
```

Development:

```bash
cd frontend
npm run dev                     # Vite dev server + Tauri window, with hot reload
cargo test --manifest-path ../core/Cargo.toml   # core tests (no GUI needed)
```

## Output files

Everything lands in `frontend/src-tauri/target/release/bundle/`:

| Platform | Files |
|---|---|
| Windows | `msi/Disk Intelligence_1.0.0_x64_en-US.msi`, `nsis/Disk Intelligence_1.0.0_x64-setup.exe` |
| macOS | `macos/Disk Intelligence.app`, `dmg/Disk Intelligence_1.0.0_aarch64.dmg` (or `_x64`) |
| Linux | `deb/Disk Intelligence_1.0.0_amd64.deb`, `rpm/…`, `appimage/…` (arm64 on ARM) |

### Raspberry Pi / Linux arm64

CI builds the arm64 installers on GitHub's ARM runners: take
`disk-intelligence-linux-arm64` from a run's Artifacts and install the .deb on
the Pi with `sudo apt install ./Disk*Intelligence_*_arm64.deb`. It needs
64-bit Raspberry Pi OS (Bookworm or later) on a Pi 3, 4, 5 or Zero 2 W; 32-bit
(armhf) Pi OS is not built. The AppImage needs `libfuse2` (`libfuse2t64` on
Pi OS "trixie") to run.

To build on the Pi itself instead (a Pi 5 is fine; the first Rust build takes
a while), install the Linux packages above plus Node.js and Rust, then run
`./scripts/package-linux.sh`.

On ARM Linux the app sets `WEBKIT_DISABLE_DMABUF_RENDERER=1` (unless already
set), because WebKitGTK's GPU buffer path often draws a blank window on the
Pi. Set it to `0` to try the GPU path.

### The tray on Linux

The tray icon uses appindicator: it shows on desktops with a
StatusNotifierItem tray (Raspberry Pi OS's taskbar, KDE, Xfce, LXQt, GNOME with
the AppIndicator extension) or an X11 system tray. Closing the main window
leaves the app running in the tray only while such a tray is there (checked at
each close); on a desktop without one (stock GNOME) closing quits, as nothing
could bring the window back. Linux trays open the icon's menu on any click, so
the quick panel is the menu's **Quick panel** item. `scripts/ci/linux-tray-check.sh`
tests both cases in CI.

## The di window and Python

`di` stays Python. The app bundles diskcli's sources (`bundle.resources` in
`tauri.conf.json` puts `backend/diskcli/*.py` under `py/diskcli/`) and runs
them with a Python 3.9+ (`core/src/python.rs`):

1. `DI_PYTHON`, if set.
2. The Python the app set up earlier (see 4).
3. `py -3` / `python` / `python3` on the PATH (never macOS's `/usr/bin/python3`
   stub), then where installers put Python, since an app opened from the Finder
   or Start menu doesn't get a shell's PATH: Homebrew, python.org and, last,
   the Python in Apple's command line developer tools (by its real path, so
   the stub never runs) on macOS; `%LOCALAPPDATA%\Programs\Python` and
   Program Files on Windows.
4. None found: the first di command downloads a self-contained CPython from
   python-build-standalone (about 35 MB; the release and each platform's
   SHA-256 are pinned in `python.rs`), checks it, and unpacks it into
   `<local data>/DiskIntelligence/python` (%LOCALAPPDATA% on Windows,
   ~/Library/Application Support on macOS, ~/.local/share on Linux). No
   administrator, nothing system-wide; progress shows in the di window. Delete
   that folder to undo it.

A failed search isn't remembered, so a Python installed while the app runs
is used by the next command, without a restart.

To move to a newer Python build: pick a python-build-standalone release at
least two weeks old, take the six `install_only_stripped.tar.gz` lines from
its SHA256SUMS, and update `RELEASE`, `VERSION` and `BUILDS`.

## App icon

The source is `frontend/src-tauri/icons/icon.svg` (a #FFFFFC wrench on a
#6414D9 square). After editing it, regenerate every size with:

```bash
cd frontend && npm run icons
```

`frontend/public/icon.svg` (the window favicon) is a copy of the same icon.

## Database location

Snapshots live in the same SQLite file the old Electron app used, so they carry over:

- Windows: `%APPDATA%\DiskIntelligence\disk_intelligence.db`
- macOS: `~/Library/Application Support/DiskIntelligence/disk_intelligence.db`
- Linux: `~/.local/share/DiskIntelligence/disk_intelligence.db`

## Code signing

Builds are unsigned by default. On macOS they get an ad-hoc signature
(`signingIdentity: "-"` in `tauri.conf.json`), which Apple Silicon needs to run
the app at all; the first launch may need right-click → Open.

- **macOS**: set `APPLE_SIGNING_IDENTITY` (and `APPLE_CERTIFICATE`,
  `APPLE_CERTIFICATE_PASSWORD` in CI). For notarization also set `APPLE_ID`,
  `APPLE_PASSWORD` (an app-specific password) and `APPLE_TEAM_ID`.
- **Windows**: set `bundle.windows.certificateThumbprint` (or a `signCommand`)
  in `tauri.conf.json`. See https://v2.tauri.app/distribute/sign/windows/.

## Troubleshooting

- **`webkit2gtk-4.1` not found (Linux)**: install the packages listed above.
- **Stale build**: `cargo clean --manifest-path frontend/src-tauri/Cargo.toml`.
- **Blank window in dev**: the Vite server must be on 127.0.0.1:5176
  (`npm run dev` starts it for you).
