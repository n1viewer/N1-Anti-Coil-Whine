# N1 Anti Coil Whine 1.2.18 Beta

An unsigned Windows 11 x64 tray utility for reducing coil whine from CPU power circuitry at idle. Designed for laptops; it may help on some desktops. It does not address GPU coil whine.

## Downloads

Free to use, with optional donations. [Official product page](https://n1viewer.com/anti-coil-whine/).

[Get the installer or portable ZIP from the 1.2.18 Beta release](https://github.com/n1viewer/N1-Anti-Coil-Whine/releases/tag/v1.2.18-beta). The portable ZIP contains a ready-to-run EXE. This repository distributes binaries, not application source code.

## How it works

Pick Mild, Standard, or Alternative in the tray. When sustained CPU or GPU activity rises, the selected quiet profile pauses and resumes automatically when activity settles. It uses workload rather than application names or full-screen state. If G-Helper or Armoury Crate changes the active Windows power plan, the utility lets the new plan settle before resuming.

On the developer’s ASUS ROG Zephyrus M16 GU604, Mild made the whine much quieter and Standard made it inaudible on that unit. Results vary by hardware.

The utility requests administrator permission to adjust the power plan. Profiles can affect power use and performance. The app does not monitor CPU temperature. Use Off to pause the profile or Exit and restore normal to quit. Startup with Windows and diagnostic logging are optional. Donate opens [N1 Development on Ko-fi](https://ko-fi.com/n1development).
