# MSI Power Control: power modes, fan boost and MSI Center fixes for MSI laptops

![MSI Power Control](docs/banner.png)

A free Windows 10 / 11 app for **MSI laptops**. One click switches the **Windows power plan, MSI performance mode, fans and screen refresh rate** together, with Cooler Master, GPU overclock, battery charge limit and live sensors in the same window.

**Bonus:** it also deals with common MSI Center annoyances: the **keyboard backlight turning on by itself after sleep or hibernate**, **Fn+F8 and other Fn keys not working**, and power modes changing on their own.

### [Download the latest installer](https://github.com/h21-x/msi-power-control/releases/latest)

Under **Assets**, get `MSIPowerControl-Setup-<version>.exe` (about 33 MB). No Python or .NET needed. [Web page](https://h21-x.github.io/msi-power-control/) | [Keyboard backlight and Fn key fix guide](https://h21-x.github.io/msi-power-control/msi-keyboard-backlight-after-sleep-fix.html)

![MSI Power Control main window: five power modes, Cooler Master, GPU overclock, charge limit and live sensor gauges](docs/screenshot.png)

## Bonus: fixes for MSI keyboard backlight, Fn key and MSI Center problems

| Problem | What the app does |
|---|---|
| **Keyboard backlight turns on by itself after sleep or hibernate, and Fn+F8 stops responding** | About 20 seconds after wake it puts the light back to the level it had before the sleep (off stays off) and restarts MSI's keyboard light program. Switch: **Restore light after wake** (on by default). |
| **Fn+F8 changes nothing** because the Mystic Light services were stopped or disabled | **Keep Fn+F8 working** keeps the services behind the key running and re-enables them if something disabled them. |
| **Fn keys, brightness keys, keyboard backlight or the mute light stop reacting** | **Fix Fn keys** (Ctrl+Alt+K) restarts MSI's hotkey services and keyboard light program and resyncs the mute light. No reboot, and your power mode stays as it is. |
| **Power plan or MSI mode changes by itself** | **Keep my mode** puts your chosen mode back within a few seconds, and tells you when another program keeps undoing it. |
| **MSI's Fn+F7 overlay only changes MSI's side** | **Follow Fn+F7** applies the matching full mode, Windows plan included (new; reports welcome). |

**About the wake fix:** on the test laptop, MSI's own Mystic Light log showed `LEDKeeper2` throwing `PBT_APMRESUMEAUTOMATIC ex: ThreadStateException: Thread has not been started` on bad wake-ups. Restarting that program brings the light and key back. The automatic repair after wake is new (since 1.6.1) and has not yet been confirmed across enough real sleep cycles: please [report whether it works on your model](https://github.com/h21-x/msi-power-control/issues). All of these were developed on the Katana GF66 12UCOK only.

## Smart fans, games and battery (1.7.0)

| Feature | What it does |
|---|---|
| **Smart fan control** | Shapes MSI's own fan curve to what the PC is doing: quieter when idle, earlier cooling under load and in games. MSI's temperature steps are kept, the two hottest speeds are never below MSI's, and switching it off (or quitting) hands the fans back. Only on controller firmware whose tables were checked (Katana GF66, 1584IMS1). |
| **Quiet hours** | Keeps the fans low between times you choose, unless the PC gets hot. |
| **Game profiles** | On the charger, a game switches to the mode you give it and your earlier mode returns when it closes. |
| **After-game summary** | Peak temperatures, average power, fan speed and time spent near the heat limit. |
| **Adaptive Charging status** | The button fills to your battery level, marks your limit and says what the battery is doing. |
| **Charge to 100% once** | For a trip; your limit comes back by itself. |
| **Battery health and drain** | Capacity against the original over time, and which programs are using the CPU or keeping the NVIDIA GPU awake. |
| **Low battery switch** | Moves to Power Saving at the level you choose. |
| **Last hour** | Tap any gauge for its graph. |
| **Why is it slow?** | Says when heat, the battery or the mode is holding the processor back. |
| **Fan and dust check** | Suggests cleaning when the same load runs hotter than it used to. |

## Five one-click power modes

| Mode | Windows power plan | MSI mode | Also |
|---|---|---|---|
| **Highest Performance** (Ctrl+Alt+1) | MSI Power Control Max Performance | Extreme | Highest screen refresh rate |
| **Game** (Ctrl+Alt+2) | MSI Power Control Max Performance | Extreme | GPU overclock +150 core / +150 VRAM, smart fans, optional clean |
| **Balanced** (Ctrl+Alt+3) | Windows Balanced | Balanced | Highest screen refresh rate |
| **Quiet** (Ctrl+Alt+4) | MSI Power Control Quiet | Balanced | Low screen refresh rate |
| **Power Saving** (Ctrl+Alt+5) | MSI Power Control Power Saver | Super Battery | Low screen refresh rate, Battery Saver |

### What is inside the power plans

The app creates its own plans from standard Windows ones and leaves your existing plans alone.

| Setting (plugged in / on battery) | Max Performance | Quiet | Power Saver |
|---|---|---|---|
| Maximum CPU state | 100 % | 70 % / 60 % | 50 % / 40 % |
| Minimum CPU state | 100 % | 5 % | 5 % |
| CPU turbo boost | Aggressive | Off | Off |
| Cooling policy | Active | Passive | Passive |
| Core parking | Off (all cores awake) | Windows default | At most 25 % of cores |
| PCIe and Wi-Fi power saving | Off | Windows default | Maximum |
| Screen off after | 15 min / 10 min | Windows default | 2 min / 1 min |
| Sleep after | Never | Never | Never (hibernate never too) |

- **Max Performance** is built on Windows' Ultimate Performance plan and merges the settings of the *ChrisTitus - Ultimate Power Plan* and *Bitsum Highest Performance*, tuned further.
- **Power Saver** also uses the most efficient processor preference, ramps the CPU up only under heavy load, and dims the screen to 70 % through Battery Saver (your brightness comes back when you leave the mode). Windows may keep Battery Saver off while plugged in; the app says so.
- Settings your CPU or Windows build does not have are skipped.
- What happens when you close the lid is never changed.

## Everything else

| | |
|---|---|
| **Cooler Master** | One-click full fan speed (Ctrl+Alt+C), remembered across reboots. |
| **GPU overclock** | +150 core / +150 VRAM on NVIDIA models (Ctrl+Alt+O), read back from the GPU. |
| **Battery charge limit** | Adaptive charging that stops at 60 / 70 / 80 / 90 %. |
| **Live sensors** | CPU and GPU temperature, both fans, power, clocks, load, RAM, VRAM, commit and page file. Total power is measured on battery and estimated on the charger (hover to see the breakdown). |
| **Thermal guard** | Turns Cooler Master on when the CPU or GPU runs hot and off when it cools. |
| **Stay awake with lid closed** | Closing the lid does not put the laptop to sleep, with a separate choice for Power Saving. |
| **Auto-switch** | Changes mode when you plug in or unplug the charger. A mode you pick yourself stays until the next plug or unplug. |
| **Mode picker** | Hold Ctrl+Alt and tap F7: an on-screen bar steps through the modes, and the one you stop on is applied when you let go. MSI keyboards that send their own code for that key (GF66) are handled too. |
| **Quick response** | Sensors refresh about twice a second while the window is open, and Cooler Master switched from the keyboard shows almost at once. |
| **Refresh rate** | Follow the mode, leave it unchanged, or pin one rate. External monitors are not touched. |
| **RAM / CPU cleaner** | Ctrl+Alt+R, optional auto-clean at a threshold, warnings when a program keeps growing in memory, and your own exclusion list. |
| **Revert** | Ctrl+Alt+0 puts the settings back to how they were before the app changed them. |
| **Updates** | One Update button: the app downloads the installer, checks its SHA-256, installs it, restarts and removes the download. Settings are kept. |
| **Other MSI laptops** | **Set up this laptop** learns your model's controller map by watching MSI Center, writing nothing it has not seen MSI change. |

## Requirements

| Requirement | Needed for |
|---|---|
| Windows 10 or 11 (64-bit) | the app |
| An MSI laptop | everything hardware related (Windows plans and the cleaner work anywhere) |
| **MSI Center** (with the MSI NBFoundation service) | MSI modes, Cooler Master, fans and temperatures, charge limit, GPU overclock |
| Graphics driver | GPU readout (NVIDIA: `nvidia-smi`; AMD / Intel: Windows GPU counters) |

It works **alongside** MSI Center and uses MSI's driver, so keep MSI Center installed.

**Tested on:** MSI Katana GF66 12UCOK. Other MSI laptops start read-only until you run **Set up this laptop**. AMD and Intel are supported in code; the AMD paths have not been run on real Ryzen or Radeon hardware yet. GPU overclock is NVIDIA only.

## Install

1. Download the Setup file from the [latest release](https://github.com/h21-x/msi-power-control/releases/latest) and run it.
2. The installer is not code-signed, so SmartScreen may warn ("More info", then "Run anyway"). Verify the download first: `certutil -hashfile <Setup file> SHA256` and compare with `SHA256SUMS.txt` in the same release.
3. The app needs administrator rights because MSI's driver does. The **Start with Windows** option starts it in the tray without a prompt.

## Questions

**Why does my MSI keyboard light turn on after sleep or hibernation?**
On the tested laptop, MSI's keyboard light program could crash while Windows woke up, leaving the light on and Fn+F8 dead until a restart. The app restarts it after each wake. Other models may have a different cause.

**Fn+F8 cycles colours instead of switching off. Is that broken?**
On RGB models the key can step through colours with an "off" step in the cycle. That is the keyboard's normal behaviour.

**Do I need to uninstall MSI Center?**
No. The app depends on it.

**Is it free?**
Yes.

## Safety

This app writes to your laptop's embedded controller through MSI's own driver. It only writes registers that are in a verified profile or that it has watched MSI Center change itself; unknown laptops start read-only. **Use at your own risk**, no warranty.

## Help and feedback

Open an [issue](https://github.com/h21-x/msi-power-control/issues) for bugs, to say whether the fixes work on your model, or to share a laptop profile (the setup dialog has a share button that pre-fills one).

## Terms

Free to use and to share unmodified. The source code is not published. Provided as is, without warranty.
**Not affiliated with, endorsed by or sponsored by MSI (Micro-Star International).** MSI, MSI Center, Mystic Light and Katana are trademarks of their respective owners and are used only to say which laptops and software this works with.

by H21x
