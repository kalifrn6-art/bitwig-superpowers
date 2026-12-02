# Bitwig Superpowers

Native MIDI Tools and Audio Tools for Bitwig Studio.

This repository is the public download page. The implementation and development
history are private. Installers do not include Bitwig Studio, Bitwig vendor JARs,
license keys, or a Bitwig license. You must use your own valid Bitwig installation
and license.

**Superpowers is free and made by one person.** If it helps your music, please
[support the project](https://buy.stripe.com/9B64gA1b04jzaJbgyi1Jm00). It keeps new tools coming.

Website and feature tour: [kalifrn.com/superpowers](https://kalifrn.com/superpowers/)

## Downloads

Superpowers is distributed **only as Patchbay mods**: no installers, and
Bitwig Studio itself stays unmodified. Install Patchbay
(`0.36.0-dev.16` or `0.36.0-dev.17+`) or **Patchbay Launcher**, point it at your
unmodified Bitwig installation, and add the mods. Readable project
implementation source is not distributed. Compiled code can still be reverse-engineered.

Download only from the [Releases](https://github.com/kalifrn6-art/bitwig-superpowers/releases)
page (or through Patchbay Launcher). Do not use GitHub's automatically generated
"Source code" archives; they contain only this README and mod manifests.

### Recommended: Patchbay Launcher (one universal catalog, all OSes)

Each Superpowers mod is shipped as a **single universal ZIP** (`<mod-id>-<version>.zip`)
that works on **macOS, Windows, and Linux** — no platform filename filter needed:

1. Open **Patchbay Launcher → Sources → Add source** (group: **Mods**) and enter:
   `kalifrn6-art/bitwig-superpowers` (leave the file filter blank).
2. In the **Mods** tab, install any Superpowers mods you want. Patchbay Launcher
   automatically pulls the 3 required Patchbay frameworks (**Actions and Menus**,
   **Inspector**, **Settings**) from `shaboogen-dev/Mods`.
3. **Avoid duplicate hooks:** some older standalone versions of kalifrn mods also live
   in `shaboogen-dev/Mods` (for example `capture-midi`, `midi-tools`, `ramp-velocity`,
   `audio-clip-*`, `device-collapse-keys`, `stem-export-bus-fx`, `track-collapse-keys`,
   `shift-select-across-groups`, `split-notes-at-grid`, `drag-selection-follows-content`).
   Keep only one of each pair enabled so Patchbay does not report a hook overlap.
4. On Bitwig **6.1.8–6.1.10**, import the map pack for your OS and Bitwig version from
   the [6.0.3-dev.1 release](https://github.com/kalifrn6-art/bitwig-superpowers/releases/tag/superpowers-patchbay-6.0.3-dev.1)
   (not needed on 6.1.7).

### Spectra Stretch

**Spectra** integrates [Signalsmith Stretch](https://github.com/Signalsmith-Audio/signalsmith-stretch) (MIT) natively at the top of Bitwig's **Spectral** stretch modes with Formant controls, Formant Expression lane, and per-clip **Profiles** (`Harmonic`, `Balanced`, `Transients`, `Ultra-Tight`, `Low CPU`). Real-time native engine included for **macOS** (Apple Silicon & Intel universal) and **Windows x64** (no extra runtime needed); Linux native engine pending.

Spectra is a standalone mod under **Audio Editor** in Patchbay Launcher.

### Arranger Fit

With the Arranger focused, **H** fits and centers the tracks containing the selected clips, or fits all track heights when no clips are selected. **W** fits the selected clips or time range, centers a single Time Selection point, or fits the whole arrangement when there is no selection. Press the same key again to restore that axis of the previous view.

Arranger Fit is a standalone mod under **Arranger** in Patchbay Launcher.

### Parameter Nudge

Click any supported native Bitwig parameter to focus it (with theme-adaptive focus corners), then press **Up / Down** to step in its displayed units (**Shift** for half steps). Typing a number opens Bitwig's inline editor while preserving the current unit.

Parameter Nudge is a standalone mod under **Interface** in Patchbay Launcher.

### Manual all-in-one bundles: Superpowers for Patchbay 6.0.3-dev.1 (Bitwig 6.1.7 to 6.1.10)

| Platform | Bitwig | Bundle | Status |
|---|---|---|---|
| macOS (Apple Silicon) | **6.1.7** | [macOS ZIP](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-patchbay-6.0.3-dev.1/Superpowers-Patchbay-6.0.3-dev.1-macos.zip) | Tested by the author |
| macOS (Apple Silicon) | **6.1.8, 6.1.9, 6.1.10** | [macOS ZIP](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-patchbay-6.0.3-dev.1/Superpowers-Patchbay-6.0.3-dev.1-macos.zip) (map packs included) | Tested by the author on 6.1.10; offline checks on 6.1.8 and 6.1.9 |
| Windows x64 | **6.1.7, 6.1.9, 6.1.10** | [Windows ZIP](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-patchbay-6.0.3-dev.1/Superpowers-Patchbay-6.0.3-dev.1-windows.zip) (map packs included) | **Experimental:** Spectra verified on Windows 11; remaining mods offline-checked, interactive validation in progress |
| Linux x64 | **6.1.7, 6.1.9, 6.1.10** | [Linux ZIP](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-patchbay-6.0.3-dev.1/Superpowers-Patchbay-6.0.3-dev.1-linux.zip) (map packs included) | **Experimental:** offline checks only (Spectra Linux native `.so` pending) |

Each platform ZIP includes everything in one download: the 25 universal Superpowers mods
and 3 required frameworks in `mods/`, plus the map packs for that OS in `maps/`
(macOS: 6.1.8, 6.1.9 and 6.1.10; Windows and Linux: 6.1.9 and 6.1.10).

**Manual install**

1. Download the ZIP for your OS and extract it. Leave the 28 ZIPs inside `mods/` compressed.
2. On Bitwig 6.1.8–6.1.10 (macOS) or 6.1.9 / 6.1.10 (Windows and Linux): in Patchbay, use **Import Map…**
   with the ZIP in `maps/` for your Bitwig version, leaving it compressed. Not needed on 6.1.7.
3. In Patchbay, choose your unmodified Bitwig installation in Settings, then use
   **Mods → Add Mod…** to add all 28 ZIPs from `mods/`.
4. Enable the mods you want (plus the 3 frameworks) and click **Load**.

Updating from 6.0.2-dev.1 or earlier: add the new ZIPs over the old ones (or update in Patchbay Launcher); Patchbay replaces mods with the same id.

Included: 25 Superpowers mods (including **Spectra Stretch**, **Audio Tools NextGen + Cloud Stems**, **Arranger Fit**, **Parameter Nudge**, and **Clean Waveforms**).

**New in 6.0.3-dev.1**

- **Three new mods in the public catalog (25 mods total):**
  - **Audio Editor: Spectra Stretch** — real-time Signalsmith Stretch (MIT) with Formant & per-clip Profiles (macOS universal + Windows x64).
  - **Arranger: Fit Height and Width** — `H`/`W` smart fit and restore.
  - **Interface: Parameter Nudge** — arrow-key parameter stepping with Shift half steps and unit-preserving inline typing.
- **Audio Tools NextGen models & unified dialogs:** redesigned native dialogs for **Separate Stems** (`Local Fast 4-stem / HQ 6-stem` or `Cloud (Modal)`), **Audio to MIDI** (`Full Mix` or `Single Instrument` with native Sensitivity slider, **ADTOF** 5-class drums, and peak/sub-bass-normalized **Basic Pitch**), and **Detect Event Key** (**Deezer S-KEY** neural detector) with live 0–100 % progress and Cancel. Includes cross-platform `local-runtime/` and `cloud-runtime/` installers inside the mod.
- **Theme-adaptive UI across every Bitwig theme:** **MIDI Tools**, **MIDI Comp**, **Parameter Nudge**, and **Audio Tools** dialogs now follow the active Bitwig theme (Stock, Ghosty, Minimal Dark, Maschine, light themes, and custom `.bte` themes) with automatic contrast checks.
- **Windows data & logs cleanup:** Superpowers now stores Windows data, config, and caches under `%LocalAppData%\Superpowers` and logs under `%LocalAppData%\Superpowers\Logs` instead of creating macOS-style `Library` or dotfiles directly in `%USERPROFILE%`.
- **Windows Audio to MIDI fixes & diagnostics:** forces UTF-8 mode on Python audio subprocesses, resolves bundled `media/bin` tools (`ffmpeg`/`ffprobe`) from the active runtime root, automatically retries direct Audio to MIDI if `--studio` stem separation fails or yields no target notes, and logs detailed failure output to `%LocalAppData%\Superpowers\Logs\superpowers.log`.

Offline checks don't cover every project, plug-in or workflow. Save and back up your projects before trying a new version.

[Release notes](https://github.com/kalifrn6-art/bitwig-superpowers/releases/tag/superpowers-patchbay-6.0.3-dev.1) · [SHA-256 checksums](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-patchbay-6.0.3-dev.1/SHA256SUMS-6.0.3-dev.1.txt) · [Feature tour](https://kalifrn.com/superpowers/)

### Audio Tools Setup

Audio Tools runs its models in an isolated **Python 3.11** environment on your machine (or optionally on your own Modal account for Cloud Stems). Existing local runtimes from 6.0.0–6.0.2 continue to work automatically; run the local installer below to unlock the new NextGen models (**Deezer S-KEY**, **ADTOF** drums, **HTDemucs 6-stem HQ**, and peak/sub-bass-normalized **Basic Pitch**).

#### 1. Local NextGen runtime (recommended — MIT / Apache-2.0 models)

Open a terminal in the `local-runtime` folder inside your installed `mods/superpowers-audio-tools/` directory (or extract `superpowers-audio-tools/local-runtime` from the ZIP) and run:

macOS or Linux:

```sh
python3.11 install_local_runtime.py
```

Windows PowerShell:

```powershell
py -3.11 install_local_runtime.py
```

This installs the open-source models into `%LocalAppData%\Superpowers\audio-runtime` (Windows), `~/Library/Application Support/Bitwig Superpowers/audio-runtime` (macOS), or `~/.local/share/bitwig-superpowers/audio-runtime` (Linux) and configures `audio-runtime.properties` automatically (reusing existing FFmpeg binaries on Windows if present). Optional flags:

- `--hq-model YOUR_SIX_STEM_MODEL.ckpt`: installs `audio-separator` and uses your chosen six-stem checkpoint for Local HQ (under that model's own terms); otherwise Local HQ uses MIT-licensed `htdemucs_6s`.
- `--with-cloud`: also installs the `modal` client in the same environment so Local and Cloud Stems share one venv.

#### 2. Optional Cloud Stems with Modal

In Bitwig, right-click an audio clip, open **Separate Stems**, and switch **Process on** to **Cloud (Modal)** to run six-stem separation in your own Modal workspace. Use the included `cloud-runtime` folder inside `mods/superpowers-audio-tools/` (or extract `superpowers-audio-tools/cloud-runtime` from the ZIP) for the one-time setup below.

You need **Python 3.11** and a **Modal account** with a payment method on file.
Modal Starter includes **US$30 of compute credit per month**. Review your
workspace's spend limit before deploying. [Modal pricing](https://modal.com/pricing) ·
[Usage & Billing](https://modal.com/settings/usage) · [Spend limits](https://modal.com/docs/guide/budgets)

**1. Install the cloud runtime.** Open a terminal in the extracted
`superpowers-audio-tools/cloud-runtime` folder and run the commands for your OS.

macOS or Linux:

```sh
python3.11 install_runtime.py --root "$HOME/.superpowers-cloud-stems"
cd "$HOME/.superpowers-cloud-stems"
.venv/bin/python -m modal setup
```

Windows PowerShell:

```powershell
py -3.11 install_runtime.py --root "$env:LOCALAPPDATA\Superpowers\Cloud Stems"
Set-Location "$env:LOCALAPPDATA\Superpowers\Cloud Stems"
.\.venv\Scripts\python.exe -m modal setup
```

Finish authorizing the workspace in your browser. If you already have a Modal
Token ID and Token Secret, use `-m modal token set` with the same Python executable
to enter them in Terminal. [Modal account setup](https://modal.com/docs/guide/getting-started)

**2. Deploy once.** Skip this step if `superpowers-stems-v1` is already deployed
in the workspace you authorized. Otherwise, choose the exact catalog filename of
an Audio Separator checkpoint that produces six stems and whose terms permit
your use on Modal. Replace `YOUR_SIX_STEM_MODEL.ckpt` below. The bundle includes
the deployment script. Weights are downloaded by Modal for your deployment.
[Audio Separator model catalog](https://github.com/nomadkaraoke/python-audio-separator#available-models)

macOS or Linux:

```sh
export SUPERPOWERS_CLOUD_MODEL='YOUR_SIX_STEM_MODEL.ckpt'
.venv/bin/python -m modal deploy modal_stems_app.py
```

Windows PowerShell:

```powershell
$env:SUPERPOWERS_CLOUD_MODEL = 'YOUR_SIX_STEM_MODEL.ckpt'
.\.venv\Scripts\python.exe -m modal deploy modal_stems_app.py
```

**3. Separate in Bitwig.** Load Bitwig through Patchbay, right-click an audio
clip, open **Separate Stems**, choose **Process on → Cloud (Modal)**, pick the
stems you want, and click **Separate**. This uploads the clip's full source file
to your Modal workspace and downloads lossless FLAC stems for the Arranger.

If Bitwig prompts you to sign in or deploy, check the active workspace with
`-m modal app list` using the cloud runtime's Python. The list should include
`superpowers-stems-v1` in the **deployed** state.

### Previous releases

**Beta 6.0.0 standalone installers (exactly Bitwig 6.1.7)** — the last installer-based release:
[macOS DMG](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-beta-6.0.0/Bitwig-Superpowers-macOS-AppleSilicon-Beta-6.0.0.dmg) ·
[Windows EXE](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-beta-6.0.0/Superpowers-Windows-x64-Beta-6.0.0.exe) ·
[Linux GZ](https://github.com/kalifrn6-art/bitwig-superpowers/releases/download/superpowers-beta-6.0.0/Superpowers-Linux-x64-Beta-6.0.0.tar.gz) ·
[Release notes](RELEASE-6.0.0.md). For Bitwig 6.1.5 keep [Beta 5.0.2](https://github.com/kalifrn6-art/bitwig-superpowers/releases/tag/superpowers-beta-5.0.2);
for 6.1.3/6.1.4 keep [Beta 5](https://github.com/kalifrn6-art/bitwig-superpowers/releases/tag/superpowers-beta-5); for 6.1.1/6.1.2 keep Beta 4.3.

**Fixed in 5.0.2**

- **Projects that would not open** ("Unknown enum value with id 7 for enum quantize_grid_subdivision",
  [#19](https://github.com/kalifrn6-art/bitwig-superpowers/issues/19)): projects saved with a 5T / 7T
  grid failed to load. The cause was the Cmd+3 straight / triplet toggle, which is now **removed**;
  the grid works exactly like stock Bitwig again. Your projects were never damaged.
- **Shortcuts you can change:** Collapse / Expand Device and Collapse / Expand Track are now listed in
  Settings > Shortcuts. Remap or remove their keys there; the defaults (`-`, `+` / `=`, Left, Right)
  no longer override your choice.

**New in Beta 5** (also in 5.0.2)

- **Capture MIDI:** keeps the last 30 seconds you played; each capture uses up the buffer, so the next one never repeats notes.
- **Freeze:** one progress window for the whole queue, no repeated missing-plug-in prompts, clips keep their shape with hatched tails, Unfreeze waits until plug-ins reload, 24-bit renders.
- **Export with Group, Return and Master effects:** a new option in Export Audio.
- **Ramp:** Start / End velocity under the Velocity lane of the piano roll.
- **Piano roll:** selection follows moved notes, Cmd+E splits at the grid and keeps the pieces selected, Duplicate copies the full length. (Beta 5 also had Cmd+3 straight / triplet, removed in 5.0.2.)
- **Detect Event Key:** right-click an audio clip; its key is added to the clip name.
- **Device Keys:** `-` collapses the selected device, `+` / `=` expands it.
- **Groups:** lighter group summaries, a compact height toggle, Left / Right fold and unfold tracks, visible Shift ranges.
- **Linux** support (Bitwig 6.1.5).

**Something not working? Use Send Report.** Every installer has it (Linux:
`python3 superpowers_linux.py report`). It saves a zip with your logs on the
Desktop, with your user name and folders removed, and opens a prefilled GitHub
issue. Drag the zip in and submit. Nothing is sent automatically.

The installers check your exact Bitwig version and stop on an unknown or modified
Bitwig JAR instead of guessing. The Mac app is ad-hoc signed, not Developer ID
signed or notarized; the Windows EXE is not code-signed.

## Before installing

Save your projects and fully quit Bitwig Studio, its audio engine, and plug-in
hosts. Keep the installer for access to its restore tools. The installer verifies
the target and creates a verified backup
before replacing anything.

The optional Audio Tools setup downloads pinned Python packages and optional
models over outbound HTTPS. If the Microsoft Visual C++ x64 runtime is missing,
the Windows installer downloads Microsoft's signed installer and shows its normal
license UI. No inbound firewall rule is required.

## Safety and support

If these tools help your music, consider supporting the project. Your support
helps me maintain and improve Superpowers. Support is always optional.
[Support Superpowers through Stripe](https://buy.stripe.com/9B64gA1b04jzaJbgyi1Jm00)

Use beta software on backed-up projects. Nothing is uploaded automatically. To
report a problem, open a GitHub issue with your operating system, exact Bitwig
version, installer version, steps to reproduce, and sanitized logs. Never upload
your Bitwig JAR, license data, private projects, credentials, or personal paths.

Bitwig Studio is a product of Bitwig GmbH. This project is independent and is not
affiliated with or endorsed by Bitwig GmbH.
