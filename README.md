# Old Wolf: GTA VI on PC with an old GPU (RX 580)

Fork focused on adding Dualsense/Dualshock 4 support and general repo cleanup.

**Old Wolf** is a free Windows launcher that runs your own copy of the Xbox Series version of GTA VI on a PC, tuned for older graphics cards like the **AMD Radeon RX 580 8 GB**. You click **Play**, it starts the game with the right settings.

It is built on **Simo's fork of [VIctory](https://github.com/Marvisak/VIctory)**, the Xbox Series runtime by Marvisak and contributors.

> [!WARNING]
> **Experimental.** Expect low fps (about 10-18), slow first minutes, missing textures and possible GPU freezes. **Save your work before you play.**

> [!IMPORTANT]
> **No game files are included and none ever will be.** You need your own legally owned copy of the game files.

---

## 1. Run this repo

**Step 1: Download Rust**

Go to **[rust-lang.org](https://rust-lang.org/tools/install/)** and install the appropriate distribution for your system.

**Step 2: Install .NET 8 Desktop Runtime** (once)

Open [dotnet.microsoft.com/download/dotnet/8.0](https://dotnet.microsoft.com/download/dotnet/8.0). In the **.NET Desktop Runtime** row, click **x64** under *Windows*, then run the installer. Skip this if you already have it: Old Wolf tells you if it is missing.

**Step 3: Build**

Download the code **Code -> Download zip** (or `git clone` the repo), unarchive it and naviate to that directory.
Launch `cmd` and `cd` to that folder.
Run `cargo build --release` and wait until it finishes.

**Step 4: Run the new binary in `OldWolf.exe`**

Copy the new `victory.exe` from `victory-rx580-extra\target\release`, navigate to the installation folder of the original **[repo](https://github.com/bymsec/victory-rx580/releases)** (where `OldWolf.exe` exists), open `\simo\` and replace `victory.exe` with the new binary

**Step 5: Pick your game folder**

Click **Select** (in the Advanced view: **Browse**) and choose the folder that has `game_scarlett_master.exe` in it. You should see **"Game files verified"**. The button then says **Change**, in case you want to pick another folder later.

**Step 6: Click Prepare** (only the first time)

This translates the game's shaders for your PC. It takes a while (step 1 alone was about 6.5 minutes on our PC) and runs at low priority. Wait until both steps are done.

**Step 7: Click Play**

The game window opens. The first start takes longer than later ones.

---

## 2. Launcher settings

In **Advanced** view (button at the top) you can set the launch variables (Test settings) separated by `;`. These apply when the game starts, not while it runs:

| Setting | What it does |
|---|---|
| **VICTORY_PROMPTS** | `default`: PlayStation when DualSense/DS4 is active, key caps for keyboard/mouse, Xbox for XInput; `playstation` (`ps`, `dualsense`), `keys`, `xbox`, `gamepad`. |
| **VICTORY_DUALSENSE** | `0` disables native PlayStation HID; `1`/unset enables it. |
| **VICTORY_DS_TRIGGERS** | `0`/`off`, `1`/`on`, `2` (strong test), `3` (preset demo); `unset` = auto when a PlayStation pad is connected. |
| **VICTORY_DS_TRIGGER_STRENGTH** | `strong` (default), `medium`, `weak`, `off`. |
| **VICTORY_DS_TRIGGER_RUMBLE** | unset = auto (on), `wall` for rigid feedback instead of dynamic vibration fallback. |
| **VICTORY_DS_LIGHTBAR** | unset = title-controlled dynamic light bar, `#RRGGBB`, `off`, `blue`, `red`, `amber`, `magenta`, `white`. |
| **VICTORY_DS_TOUCHPAD** | `auto`/`1`/`on` (default), `map`, `split`, `0`/`off` |
| **VICTORY_DS_HAPTICS** | `0`/`off`, `1`/`on` (unset = auto when a PlayStation pad is connected; requires audio enabled, e.g. `-Sound` if using `rx580/run_rx580.ps1` |
| **VICTORY_HAPTICS_GAIN_DB** | actuator gain in dB (default `8.0`). |

These do not exist in the "Test switches..." menu, so you need to put them in the input field yourself.
---

## 3. Problems and fixes

| Problem | Fix |
|---|---|
| Incorrect in-game glyphs | Try setting them manually with `VICTORY_PROMPTS` or unbind keyboard controls. |
| No rumble/adaptive triggers on supported controllers | Close all controller remapping software like DS4Windows and Steam and relaunch the game. |
| Pipelines are not compiling (being skipped as unstable) | GPU driver problem: reinstall your GPU drivers, clear the shader cache (delete all folders in `C:\Users\YOUR_USERNAME\AppData\Local\OldWolf\cache-simo`) and try again. |

---

## Credits
- **[Revive](https://github.com/VictoryX-dev/Revive)**: Dualsense support taken from Revive by VictoryX-dev
- **Simo**: the runtime is Simo's fork of VIctory; the main work is Simo's
- **[VIctory](https://github.com/Marvisak/VIctory)**: Xbox Series runtime by Marvisak and contributors
- **[Biskwit/VIctory-reloaded](https://github.com/Biskwit/VIctory-reloaded)**: submit-thread speedups
- **[ToLIManl/VIctory-Hydra](https://github.com/ToLIManl/VIctory-Hydra)**: quality patch ideas and addresses
- Skip lists partly from Dathinel/victory-4gb and vix0e0e/VIctory-LITE
- RX 580 settings, mod menu and the Old Wolf launcher: bymsec

## Linux

Old Wolf is Windows only. For Linux (Proton) there is a community guide: **[LINUX_GUIDE.md](LINUX_GUIDE.md)** (not tested by us).

## License

**GPL-3.0-or-later**, see [LICENSE](LICENSE).
