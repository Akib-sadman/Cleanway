# Clearway

**An offline Windows app that shows what is slowing your PC, explains every program in plain words, suggests fixes you can try, and checks whether they actually helped.**

Clearway changes nothing by itself: every action needs a button press and a confirmation. It runs fully offline, sends nothing anywhere, and saves nothing unless you turn it on.

This is the Rust version: one ~2 MB `.exe` with no Python or other runtime to install. (The first version, in Python, is [`jahin-7/clearway`](https://github.com/jahin-7/clearway).)

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue)
![Language](https://img.shields.io/badge/language-Rust-orange)
![Version](https://img.shields.io/badge/version-0.3.0-informational)
![Tests](https://img.shields.io/badge/tests-134-success)
youtube vidoe:https://youtu.be/6G0UK_422Dc

---

## Contents

- [Why Clearway](#why-clearway)
- [Features](#features)
- [Quick start](#quick-start)
- [Build from source](#build-from-source)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Safety rules](#safety-rules)
- [Privacy](#privacy)
- [Sensors and what this PC can report](#sensors-and-what-this-pc-can-report)
- [The FPS overlay](#the-fps-overlay)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Further documentation](#further-documentation)

---

## Why Clearway

Task Manager shows raw numbers but does not explain them, suggest a fix, or tell you whether the fix worked. Clearway is built around three ideas:

1. **Observed is not tested.** A busy program is shown as a reading, never as a proven cause.
2. **The user stays in control.** Nothing is closed, paused, slowed down or deleted without a button press and a confirmation.
3. **No invented data.** A sensor this PC does not expose is shown as "not available" with the reason, never estimated.

---

## Features

| Screen | What it does |
|---|---|
| **Board** | What is using the PC right now, ranked, with a plain-words headline, a suggested fix and a before/after check |
| **Programs** | Every program with a plain explanation; close, run at lower priority, pause; Focus mode |
| **Disk** | Where the space went (read-only scan) and a short, safe cleanup list |
| **Network** | Which programs have connections open, and to what kind of place |
| **Graphics** | How busy the graphics card is, what each engine is doing, its memory, and which programs use it |
| **Sensors** | Live readings, drive temperatures and (AMD) graphics temperature, fan and clocks with no admin rights; processor temperature and fans when HWiNFO, MSI Afterburner or LibreHardwareMonitor is sharing |
| **History** | Optional saved readings (one line a minute), with the busiest moments |
| **Start-up** | Programs that start with Windows, with impact words and an on/off switch |
| **Services** | Windows services and scheduled tasks, read-only |
| **Speed up, Checks** | Suggestions from real readings, and measured before/after results |
| **Settings** | Light or dark theme, tray icon, alerts, start with Windows, saved history, and the overlay |

Plus:

- **Tray icon and alerts** (off by default): a notice when memory, processor or disk stays high for a while, never for a short spike, at most once every 30 minutes per resource.
- **FPS overlay**: a small always-on-top window with FPS and system load, toggled with a button, the tray menu or **Ctrl+Alt+O**.
- **Pause live readings** with the **Live** button or **Ctrl+P**.

---

## Quick start

### Requirements

- Windows 10 or 11
- Microsoft Edge (part of Windows) or Google Chrome, used for the app window

### Run the packaged app

1. Download `Clearway.zip` from the [Releases](../../releases) page.
2. **Before extracting**, right-click the zip, choose **Properties**, tick **Unblock**, and press **OK**. This avoids the SmartScreen warning (see [Troubleshooting](#troubleshooting)).
3. Extract it and double-click `Clearway.exe`. No installation is needed.
4. Close the window to quit. Nothing keeps running unless you turn on the tray icon in Settings.

Settings and saved history live in `%LOCALAPPDATA%\Clearway`.

---

## Build from source

Install the [Rust toolchain](https://rustup.rs/) (stable, with Cargo), then from the repository root:

```text
cargo run                               run from the source tree (debug build)
cargo test                              run all tests
cargo build --release                   build target\release\clearway.exe
powershell -File scripts\package.ps1    build dist\Clearway\ and dist\Clearway.zip
```

The packaging script builds the release `.exe`, copies it with `packaging/README.txt` into `dist/Clearway/`, zips it, and prints the size and SHA-256 hash.

The release profile is tuned for size: `opt-level = "s"`, link-time optimisation, one codegen unit and stripped symbols.

### Command-line options

| Option | Meaning |
|---|---|
| `--background` | Start in the tray with no window (used when Windows starts Clearway; needs the tray icon turned on) |
| `--no-window` | Start the server without opening a window (tests drive the page with their own browser) |
| `--url-file PATH` | Write the launch address to a file (for tests and support) |

### Environment variables

| Variable | Meaning |
|---|---|
| `CLEARWAY_DATA=<folder>` | Use another data folder, so end-to-end runs never touch your own settings |

---

## How it works

Clearway is one Rust program. It serves a small web interface on `127.0.0.1` at a random port and shows it in a Microsoft Edge `--app` window (no tabs, no address bar). The interface files are compiled into the `.exe` by `build.rs`.

```text
 ┌──────────────── Interface (ui/) ────────────────┐
 │  App window       FPS overlay       Tray icon   │
 └──────────────────────┬──────────────────────────┘
                        │  HTTP on 127.0.0.1, random port
              ┌─────────▼─────────┐
              │   Local server    │  cookie + Host + X-BL checks, strict CSP
              └─────────┬─────────┘
 ┌──────────────────────▼─────── Engine ───────────────────────┐
 │  Shared state (app.rs)   Advisor (advisor.rs)   Actions     │
 │  settings, history,      ranking, fixes,        close,      │
 │  alerts, 1 s loop        before/after check     pause, clean│
 │                 ▲                                    │      │
 │        Sensor layer (sensors, gpu, fps, hwmon)       │      │
 └─────────────────┬────────────────────────────────────┼──────┘
                   │ read only                          │ after confirmation
 ┌─────────────────▼──── Windows and local tools ───────▼──────┐
 │  Win32 APIs    PDH counters    ETW (DXGI)    HWiNFO / LHM   │
 └─────────────────────────────────────────────────────────────┘
```

### The sampling loop

Once a second, the engine takes a process snapshot and reads Windows performance counters. Per-process CPU use is the change in kernel plus user time, divided by elapsed time and the number of logical processors. Disk and network come from PDH counters; GPU use comes from the `GPU Engine` counters Task Manager uses.

### The board

Each resource (memory, processor, disk, network, graphics) gets a level: **ok**, **busy** or **tight**. The programs using the most of the busiest resources are ranked, and a program is named in the headline only if it accounts for at least 20% of that resource. If no program explains the load (for example Windows' own paging), Clearway says so instead of blaming the biggest one.

### The before/after check

This is how Clearway decides whether a fix helped:

1. Record 20 readings before the fix (4 blocks of 5, one per second).
2. The user applies the fix and presses **After**; record 20 more readings.
3. Compute the percentage change for each block.
4. Build a 95% bootstrap confidence interval of the mean change (2,000 resamples, fixed seed, so the same readings always give the same answer).
5. Give a verdict against a 5% practical threshold:

| Verdict | Rule |
|---|---|
| Improved | the whole interval is above +5% |
| Got worse | the whole interval is below −5% |
| No real change | the whole interval is within ±5% |
| Can't tell yet | anything else |

It also refuses to print a percentage when a reading was missing or the starting value was almost zero.

---

## Project structure

```text
src/main.rs        launcher: server, window, tray lifecycle, command-line options
src/app.rs         shared state: advisor, activity record, settings, history, alerts, tray
src/server.rs      loopback HTTP: cookie + Host + X-BL checks, strict CSP, routes
src/sensors.rs     Windows readings with no driver and no admin (memory, CPU, processes, disk, network)
src/gpu.rs         graphics use by engine, memory and program (read only)
src/hwmon.rs       temperatures and fans from HWiNFO, MSI Afterburner or LibreHardwareMonitor (read only)
src/fps.rs         frames per second from Windows' own frame events (DXGI Present), only while the overlay shows
src/overlay.rs     the always-on-top overlay window (never touches a game)
src/advisor.rs     ranking, plain words, held (amber) changes, fixes, before/after check
src/stats.rs       the estimator: per-block effects, bootstrap interval, verdict
src/actions.rs     close a program, start-up items, suggestions; the PROTECTED list
src/procs.rs       what a program is, lower priority, pause, Focus mode
src/disk.rs        folder scan, file kinds, safe cleanup
src/network.rs     connections by program, adapters
src/startup.rs     Run keys + Startup folders, impact words
src/services.rs    services and scheduled tasks (read only)
src/settings.rs    settings file, start with Windows
src/history.rs     optional saved history (one line a minute)
src/alerts.rs      sustained-high alerts with a cooldown
src/tray.rs        notification-area icon and its menu
src/views.rs       data each screen asks for
src/win.rs         small Windows helpers
src/*_tests.rs     tests for each module
ui/                plain HTML/CSS/JS, one file per screen, charts drawn as inline SVG
assets/            icon and Windows manifest
scripts/           packaging script
packaging/         README shipped inside the zip
docs/              architecture notes
build.rs           embeds ui/ and the icon into the .exe
```

### Tech stack

| | |
|---|---|
| Language | Rust (edition 2021); HTML, CSS, JavaScript for the interface |
| Windows API | [`windows-sys`](https://crates.io/crates/windows-sys) 0.59 |
| HTTP server | [`tiny_http`](https://crates.io/crates/tiny_http) 0.12 |
| JSON | [`serde`](https://crates.io/crates/serde) and `serde_json` |
| Build resources | [`winresource`](https://crates.io/crates/winresource) 0.1 |

---

## Safety rules

The code keeps these rules everywhere:

- **Protected programs:** Windows' own programs, other users' programs and Clearway itself are never offered for closing, pausing or slowing down.
- **Confirmation required:** every action needs `confirm: true`; a value that only looks true (such as a string) is refused.
- **Everything is undone:** slowing down, pausing and Focus mode are undone on quit. A pause also ends by itself after 10 minutes, and a pause left by a crashed run is undone at the next start. Process records store the creation time, so a reused process ID is never touched.
- **Safe cleanup:** cleaning only touches a fixed list of folders and the Recycle Bin, only files untouched for two days, never follows a link, skips files in use, and needs a confirmation. Picked files go to the Recycle Bin.
- **Locked-down local server:** loopback only, a per-launch cookie, a `Host` header check (blocks DNS rebinding), a custom `X-BL` header on every change, and a strict Content Security Policy. Since the interface files are compiled in, a request can only name one of them.
- **Safe tests:** tests never touch a real program. They use fake process IDs, or a throw-away copy of `ping.exe` the test starts itself.

---

## Privacy

- Works fully offline. Nothing is sent anywhere.
- Nothing is saved unless you turn on saved history in Settings.
- Background features (tray icon, alerts, start with Windows, saved history) are **off by default**.
- All data stays in `%LOCALAPPDATA%\Clearway`.

---

## Sensors and what this PC can report

| Reading | Source | Needs |
|---|---|---|
| Memory, processor, processes | Windows process and memory APIs | nothing |
| Disk, network, graphics | Windows performance counters (PDH) | nothing |
| Drive temperatures | Windows storage queries | nothing |
| AMD graphics temperature, fan, clocks | AMD driver | nothing |
| NVIDIA graphics temperature, power, fan | `nvidia-smi`, when installed | nothing |
| Processor temperature, fans | HWiNFO, MSI Afterburner or LibreHardwareMonitor | that tool running and sharing |
| Frames per second | Windows event tracing (DXGI Present) | admin, or membership of "Performance Log Users" |

Windows only gives processor temperature and fan speeds to a kernel driver with administrator rights, which Clearway does not install. To see them:

- **HWiNFO:** Settings → **Shared Memory Support** (the free edition limits this to 12 hours per run).
- **LibreHardwareMonitor:** Options → **Remote Web Server** → Run, on port **8085**.
- **MSI Afterburner:** leave it running; Clearway reads what it shares.

---

## The FPS overlay

A small window that stays on top and shows FPS, the PC's load, and temperatures if shared. Choose its style (bars, text or circles), what it shows, and how see-through it is in Settings.

- It is a separate Clearway window. It **never opens, hooks or injects into a game**, which is what anti-cheat programs watch for. (Check your game's rules to be sure.)
- It shows over windowed and borderless games, not exclusive full-screen.
- FPS counts DirectX 9 to 12 games and browsers.
- To allow FPS for a normal account, an administrator runs this once, then you sign out and back in:

```text
net localgroup "Performance Log Users" %USERNAME% /add
```

---

## Testing

```text
cargo test
```

The project has **134 tests** covering:

- the advisor and estimator logic, checked against reference values from the Python version;
- the server's access rules over real sockets;
- the interface files (all local, escaped, and parseable);
- every feature module in a sandbox, using fake process and registry layers (`ProcOps`, `Reg`);
- real Windows APIs on the test PC (sensors, services, connections, tray).

Set `CLEARWAY_DATA=<folder>` for end-to-end runs so they never touch your own settings.

---

## Troubleshooting

**"Windows protected your PC" (SmartScreen).**
The app is not signed with a paid certificate. Before extracting, right-click the zip → Properties → tick **Unblock** → OK. If you already see the message, click **More info** → **Run anyway**.

**Windows 11 Smart App Control blocks it.**
Smart App Control blocks every unsigned app with no way to allow one. It can only be turned off in Windows Security → App & browser control.

**My antivirus blocks it.**
This is a false alarm common to unsigned apps built this way. Allow it, or build it yourself from source.

**FPS says it is not available.**
Add your account to "Performance Log Users" (see [The FPS overlay](#the-fps-overlay)), then sign out and in.

**No processor temperature.**
Expected without a sensor tool. Run HWiNFO, MSI Afterburner or LibreHardwareMonitor with sharing on (see [Sensors](#sensors-and-what-this-pc-can-report)).

**The window does not open.**
Clearway needs Microsoft Edge or Chrome. Without either, it opens in your default browser instead.

---

## Known limitations

- Vulkan and OpenGL games that skip DXGI are not counted for FPS.
- The overlay cannot appear over exclusive full-screen games.
- Processor temperature needs a third-party sensor tool.
- Start-up boot timings need administrator rights, so start-up impact is estimated from current use and process start times.
- Per-program network bandwidth is not available from Windows' built-in sensors, so network load is shown as a whole.
- The `.exe` is not code-signed.

---

## Further documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): module map and design rules
- [`PRODUCT.md`](PRODUCT.md): product purpose, users and principles
- [`DESIGN.md`](DESIGN.md): visual design system
- [`packaging/README.txt`](packaging/README.txt): the user guide shipped inside the zip
