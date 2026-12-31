# Myth.Cool Skin Hack

> **Don't replace the vendor app — patch its skin at runtime.**
>
> Add data fields, restyle widgets and re-layout the built-in skin of Myth.Cool
> (the official app for Valkyrie PC-case LCDs and AIO coolers). Vendor files stay intact.
> The installer creates separate local files and startup tasks.
> See the rollback instructions below.

[中文](README.md) · English

---

## Copy this prompt to install the skill

Send this to an agent with web access and permission to write local files.

```text
Install or update the Myth.Cool skill mythcool-injector for me.
Download the main branch of https://github.com/abc1317679842-ui/mythcool-skin-hack yourself.
Copy only the contents of skill/ into mythcool-injector/ in your active user-level skills directory.
Back up any previous version outside the skills directory first. Do not run bundled scripts,
install the injector or change display settings. Verify that SKILL.md is at the skill root,
all files are present and the skill is discoverable. Report the path, verification results
and whether I need to start a new session.
```

[Manual installation and updates](skill/README.md)

## Companion AI skill

For a custom background, follow [Chapter 6](docs/06-自定义皮肤与启动底图.md) (Chinese).
[Download the ZIP](https://github.com/abc1317679842-ui/mythcool-skin-hack/archive/refs/heads/main.zip), extract it and open skill/preview.html locally.
Export the clean PNG, mock layout and CSV. Add live widgets manually in Myth.Cool.
The offline example uses simulated readings and cannot control the first boot frame.

For AI assistance, see [installation and updates](skill/README.md) and the [custom layout checklist](skill/custom.md).
The V22 quick start below applies to built-in skins. It skips the custom page.
The example targets VK03. Check geometry and sensor availability on other devices.

---

## What it is

Myth.Cool is the official software for the whole Valkyrie line of LCD-equipped
hardware (E / V / B / B-GT / GLA / N series AIO coolers, R / AL / ML / DX series
air coolers, VK02 / VK03 / VK03-TOU / VK05 case screens).

Its skins are locked down: fixed layout, fixed set of data fields, memory/VRAM
shown only as a percentage. The skins live inside `webapp.gpk`, which is
**integrity-checked** — editing the file breaks the whole skin.

This project uses **Frida runtime injection** instead: a small script is pushed
into the Myth.Cool Electron main process, which forwards a patch to the renderer
(the skin page). The patch consists of

1. a `<style>` element (layout, font sizes, colors, positions)
2. a few self-created DOM nodes (new data fields)
3. a 3-second refresh tick so the new fields keep updating

**Everything lives in memory. No files written, no gpk touched, no USB driver
changed.** A scheduled task re-applies the patch whenever Myth.Cool restarts
(boot / wake from sleep / manual restart).

---

## How it differs from the "replace the vendor app" projects ★

Several open-source projects take the other route — bypass Myth.Cool entirely and
drive the USB display directly:

| Project | Lang | Route |
|---|---|---|
| [ZGMFX01A/MythCool-Lite](https://github.com/ZGMFX01A/MythCool-Lite) | Rust | Full replacement, own driver stack |
| [itsmylife44/LcdFusion](https://github.com/itsmylife44/LcdFusion) | C# | Direct USB, needs Zadig to rebind the driver |
| [codehz/msdisplay](https://github.com/codehz/msdisplay) | Python | Linux userspace driver |
| [kerbalwzy/lcdcanvas](https://github.com/kerbalwzy/lcdcanvas) | Python | Themed drawing framework |

Those are a better fit if you want to get rid of the vendor app entirely, or want
the (much lower) resource usage they advertise.

**This project is a better fit if you want to keep the vendor app:**

| | Replacement route | **This project** |
|---|---|---|
| Official features (sensors, skin store, RGB, fan control) | ❌ must close the app | ✅ **kept** |
| Official skins (incl. paid/collab ones) | ❌ unusable | ✅ **still work** |
| USB driver | ⚠️ Zadig rebind required | ✅ **untouched** |
| Touch / native interaction | ⚠️ may break | ✅ **kept** |
| File modification | — | ✅ **none** |
| Reversibility | uninstall driver | ✅ delete one scheduled task |
| Adding fields to the built-in skin | ❌ build your own panel | ✅ **add directly** |
| Live tweaking | recompile / restart | ✅ **edit a JSON, effective in 1s** |
| Dependency on the vendor app | ✅ none at all | ❌ **hard dependency** — vendor stops updating / changes the rendering stack or V8 → this project **breaks with it, possibly silently** (see below) |

**One line:** they *replace* the app; this project *modifies* it.

### Version-upgrade self-check (do this after every official app update) ★

The injection chain resolves **V8 MSVC mangled symbol names** (`?GetCurrent@Isolate@v8@@...`)
inside the Myth.Cool main process via Frida — these names are **tightly coupled to the V8
version**. When the vendor ships a new Electron/V8, the names change:

- **v20+**: missing symbols are reported explicitly — `SYM MISS` in the log,
  `"symMiss": true` in `last_result.json`, exit code 3. **No silent failure.**
- **v19 and earlier**: fails silently — everything looks fine but injection never succeeds.

After an official update: restart Myth.Cool, check the tail of `log\inject.log` for
`SYM MISS`; if present, re-dump symbols with `Module.enumerateExports` (match demangled
names like `Isolate::GetCurrent`), fill them back into the `Syms` table, run `synchk.py`,
then deploy. Also: `ProcessNotRespondingError` on attach usually means the **target process
runs elevated** while your terminal doesn't — check that before blaming symbols.

---

## Features

- 🎛 **Full control over the built-in skin** — position, size, color, spacing, order
- ➕ **New data fields** — mainboard temp/voltage, memory temp, VRAM temp, memory/VRAM in GB…
- 🔄 **Own refresh tick** — aligned with the native 3 s beat, value-deduplicated so it never fights Vue
- 🚀 **Auto-start** — a scheduled task checks every minute and re-patches when the
  process changed **or when the injector itself changed**. Sub-second per check.
  (v22 dropped the "pid unchanged -> skip" shortcut: it silently swallowed every
  injector update. Correctness beats the few hundred milliseconds it saved.)
- 🪟 **No window flash** — launched via `wscript.exe` (GUI subsystem) with a hidden child
- 🧩 **Idempotent** — only acts when the process or the injector changed; failures are never booked, so it retries
- 🎨 **Skin-aware** — layout applies only to the skins you list. Switch to another skin
  (including **custom skins** and anything unrecognised) and every change is **undone**
- 🩹 **Self-healing** — switching skins recreates the page and wipes the patch; a guard
  in the main process notices and **re-applies immediately**
- 🔥 **Hot tuning** — edit `tune.json`, saved = live. No restart, no reinstall, no UAC
- ♻️ **Fully reversible** — delete the task and the folder, nothing left behind

## Requirements

- Windows 10 / 11
- Official **Myth.Cool** installed and working
- **Python 3.9+** on PATH (the installer builds a private venv; if no base Python is found it
  falls back to the bundled embedded runtime -- the injector **resolves the interpreter at
  runtime**, hard-coding either layout breaks the other with `FATAL missing python`)

## Supported devices

> ⚠️ **Skin ids are device-specific.** The built-in ids (`AeeBiCui`, `DreamMonitoring`,
> `FallFlower2` — mode 31 / 29 / 30) were measured on **one** VK03 unit. Official skins get
> added and removed, and different devices ship with different defaults, so copying them
> to another machine will most likely match nothing.
> Run `skill/tools/probe_skins.py` (read-only) first: it lists the skins actually installed,
> their root class and mode number, and prints a ready-to-paste `_skinRules` block.
> Unrecognised = **left untouched** on purpose (safe default, not a failure).

Everything Myth.Cool drives, in principle — only the layout numbers in `tune.json`
need re-measuring per skin:

| Kind | Series |
|---|---|
| AIO liquid coolers | **E** / **V** / **B / B-GT** / **GLA** / **N** series (LCD models) |
| Air coolers | **R** / **AL** / **ML** / **DX** series (LCD models) |
| Case screens | **VK02** / **VK03** / **VK03-TOU** / **VK05** |

USB ids: case screens `345F:9132` (MS9132), AIO screens `374A:A021`.

## Brief black flashes on the Museum 1 skin

**December 31, 2026 · One VK03 case display running the AeeBiCui Museum 1 skin in Myth.Cool.** A brief flash cleared on its own. With other CSS animations and transitions disabled, the author saw the flash again soon after restoring all six rotating swirls. It also recurred when only the two largest swirls rotated together.

- **About 92 days without a noticed flash** refers to everyday use with CSS animations and transitions disabled on that skin. The pipe-smoking character kept moving because it uses an animated GIF. The clock and readings kept updating. The swirls-only pause had a much shorter trial.
- **Optional experiment.** Six transparent GIFs replaced the CSS rotation at four seconds per turn. The first set rotated with no flash noticed in the first few minutes. The recolored set still needs follow-up. Neither set has long-term results.
- **Scope.** The cause inside the rendering or display pipeline remains unknown. Other case displays, cooler screens and skins may behave differently. Compare one setting at a time on your own hardware.

Animations stay enabled by default. The [case notes in Chinese](docs/05-闪黑排查.md) describe a targeted CSS rule, a local GIF experiment and rollback. The [diagnostic tool](freeze-anim/README.md) pauses CSS animations and transitions across the selected skin. No third-party skin artwork is bundled with this experiment.

## Keywords

Valkyrie · Myth.Cool · case screen · sub display · secondary LCD · AIO cooler display ·
LCD skin · runtime skin patching · Frida injection · Electron patch · add sensor fields ·
memory & VRAM in GB · mainboard / memory / VRAM temperature · case mod · PC modding ·
hardware monitor overlay · VK02 · VK03 · VK03-TOU · VK05 · MS9132 · 345F:9132

**flicker / blackout**
screen flicker · flicker to black · black screen · screen goes black briefly ·
screen flashing · display flickering · LCD blackout · secondary screen flicker ·
case screen blackouts · screen flicker troubleshooting · flicker caused by injector?

(中文关键词见 [README.md](README.md#关键词))

## Install

1. Download this repo anywhere (not a temp folder)
2. **Right-click → Run as administrator**: `tools\Install.bat`
3. The skin should visibly change right away

## Docs

All documentation is currently written in Chinese, with English summaries where it
matters. Start here:

| Doc | Content |
|---|---|
| [`docs/01-原理.md`](docs/01-原理.md) | Why injection; the V8 injection chain; why frida can detach |
| [`docs/02-使用与调参.md`](docs/02-使用与调参.md) | Install, `tune.json` reference, measuring positions |
| [`docs/03-持久化.md`](docs/03-持久化.md) | Scheduled-task design: idempotency (PID + injector hash), no window, **self-healing after the page is rebuilt**, performance |
| [`docs/04-踩坑合集.md`](docs/04-踩坑合集.md) | ★ **32 real pitfalls**, each with symptom → cause → fix |
| [Flicker case notes](docs/05-闪黑排查.md) | VK03 Museum 1 tests, limits and optional workarounds (Chinese) |
| [Custom skins and startup backgrounds](docs/06-自定义皮肤与启动底图.md) | Official background and widget setup, experimental overlay notes and startup limitations (Chinese) |
| [`freeze-anim/`](freeze-anim/) | Flicker diagnostic tool (**independent of the injector**): freeze / undo / status the CSS animations of one skin, for A/B testing whether flicker comes from page animation |

## Uninstall

First check what the task is actually called on your machine (older installers
used a different name):

```bat
schtasks /Query /FO LIST | findstr /i MythCool
```

```bat
schtasks /Delete /TN MythCoolInject /F
rmdir /s /q C:\ProgramData\MythCoolInject
```

**Scheduled tasks used by this project**: `MythCoolInject` (older installers may
have registered the legacy name `MythCoolSkinHack` — either name is fine to
delete, there is no third one). If your machine also
has `MythCoolScreenFix` / `MythCoolFix` (`C:\ProgramData\MythCoolFix\`) — that is a
**separate** wake-from-sleep repair tool (restarts Myth.Cool after sleep), **not part of
this project**. The two coexist fine: after it restarts Myth.Cool, this project's task
re-injects within a minute.

## Disclaimer

- This project modifies a **running process's memory only**. It does not modify,
  copy or redistribute any file, binary or asset belonging to Myth.Cool / Valkyrie.
- "Valkyrie", "Myth.Cool" are used descriptively to indicate compatibility.
  Not an official product; no affiliation or endorsement.
- Injecting into a third-party process carries a theoretical stability risk.
  Use at your own discretion.

## License

MIT — see [LICENSE](LICENSE)
