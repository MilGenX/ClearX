# ClearX — START HERE

**What it is:** an open-source memory and performance manager for macOS. A per-user background service
(Python 3, standard library only) checks memory pressure, swap, VRAM, heat and disk latency every 10 s. Under
strain it freezes hidden idle apps, moves heavy jobs to background priority and sizes builds to the memory that is
free. A native menu-bar app (Swift, no dependencies) sits on top. No admin rights are needed, and it never kills a
process. Users read [README.md](../README.md); every setting and command is in [REFERENCE.md](REFERENCE.md).

## Build, run, test, install

```sh
python3 -m unittest discover -s tests -v   # unit tests on a fake Mac (no real signals) — same as CI
app/build.sh                               # builds app/build/ClearX.app (no Xcode project)
./install.sh                               # LaunchAgents + ~/Applications/ClearX.app + ~/.local/bin/clearx
clearx status                              # run the CLI (bin/clearx → src/clearx.py)
./uninstall.sh                             # undoes everything (resumes paused apps first)
```

CI: [.github/workflows/test.yml](../.github/workflows/test.yml) runs the unit tests and `app/build.sh` on macOS
for every push and PR.
GPU tool (separate, opt-in): see [gpu/README.md](../gpu/README.md) (`swift build` in `gpu/`).

> Inside the Claude Code sandbox `test_keeper` fails and `swiftc` cannot build its module cache. Run both outside
> the sandbox; that is how the green baseline was checked.

## Where things live

| Area | Path | What's there |
|---|---|---|
| Service + CLI | `src/clearx.py` | the daemon tick (pressure → freeze / QoS / build sizing / reserve), every `clearx` command, the remote "requests" handler (incl. `hub …`) |
| Maintenance | `src/maint.py` | maintenance and checks (DNS, disk, caches …) |
| Health watch | `src/health.py` | runaway/stuck process report |
| Disk keeper | `src/keeper.py` | finds rebuildable build folders, archives them and puts them back |
| Notes | `src/notes.py` | the note/log helpers the service writes |
| Menu-bar app | `app/Sources/` | `main.swift` (UI, menus), `Freezer.swift`, `Targets.swift`, `Settings.swift`, `Turbine.swift` (icon); `app/build.sh`, `app/ClearX.icns` |
| Command shim | `bin/clearx` | runs `src/clearx.py` from wherever the repo is |
| Config | `config/` | `clearx.conf` defaults, `clearx.local.conf.example`, LaunchAgent templates in `config/launchd/` (`__CLEARX__` = repo path) |
| GPU tool | `gpu/` | Swift package `ClearXGPU` (SMC/IOKit governor), `.command` helpers, `opencore/`, `vbios/` |
| Tests | `tests/` | `test_*.py` (unit, fake Mac via `fake_machine.py`), `selftest-v3.py` + `hog.c`/`spin.c` (live stress) |
| Benchmarks | `benchmarks/` | measurement scripts and recorded runs, see its README |
| Docs | `docs/` | `REFERENCE.md`, `MEASUREMENTS.md`, `DISTRIBUTION.md`, `images/`, this file |
| Install | `install.sh`, `uninstall.sh` | repo root |

**Why files are not regrouped into deeper folders:** installed Macs run the code from this checkout.
The LaunchAgent points at `<repo>/src/clearx.py`, `~/.local/bin/clearx` links to `bin/clearx`, and `install.sh`
copies `app/build/ClearX.app`. Moving these paths would break every running install until it is reinstalled.

## Link to the Hub repo

`src/clearx.py` (requests handler, the `hub install|status|ini-file|to-switch|uninstall|find-tv|tv-render|restart`
commands) clones or pulls **[MilGenX/Hub](https://github.com/MilGenX/Hub)** into `~/Developer/Hub`. It then runs
Hub's own `server/hubd.py --<cmd>`, or `launchctl kickstart gui/<uid>/com.milgenx.hub` for `restart`. ClearX
holds no Hub code. Change Hub in its own repo.
**Open point:** the Mac's checkout of Hub is now `~/Developer/Work/Hub`, so these commands would make a second
copy at `~/Developer/Hub`. Changing that path is a behaviour change and was left for a separate decision.
