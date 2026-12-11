# Roomtone Amp Sim

A free amp simulator / distortion effect plugin (VST3) for Windows, by **Northern Valley Audio**.

**[⬇ Download v1.2.25 for Windows (64-bit)](https://github.com/bp417/roomtone-amp-sim/releases/latest/download/Roomtone-Amp-Sim-v1.2.25-VST3-Win-x64.zip)** (27 MB)

or see all versions on the [Releases page](https://github.com/bp417/roomtone-amp-sim/releases).

This plugin is **free**. You may download, use and share it at no cost. If you share it, please share the original, unmodified zip or link back here.

## Requirements

- Windows 10 or 11, 64-bit
- A DAW that supports VST3 plugins (REAPER, Ableton Live, FL Studio, Cubase, Studio One, Bitwig, Cakewalk, …)
- No extra runtimes or installers needed

Not available for macOS or Linux.

## Install

1. Download and unzip the file.
2. Copy the whole **`Roomtone Amp Sim.vst3`** folder into:
   ```
   C:\Program Files\Common Files\VST3\
   ```
   Copy the entire folder, not just the file inside it. Windows will ask for administrator permission. Click **Continue**.
3. Open your DAW and rescan plugins.
4. Look for **Roomtone Amp Sim** under effects (category: Fx / Distortion, vendor: Northern Valley Audio).

> Don't rename the folder or the file inside it. The names must match, or some DAWs won't load the plugin.

## Uninstall

Delete `C:\Program Files\Common Files\VST3\Roomtone Amp Sim.vst3`.

## Troubleshooting

**The plugin doesn't show up in my DAW**
- Check that the folder sits directly in `...\Common Files\VST3\`, not inside an extra folder (e.g. `...\VST3\Roomtone Amp Sim\Roomtone Amp Sim.vst3`).
- Check that your DAW scans the standard VST3 folder, then rescan.
- Use a 64-bit DAW.

**Windows or my antivirus shows a warning**
The plugin isn't code-signed, which is normal for free plugins from independent developers, so SmartScreen or antivirus may warn about it. Check the checksum below before allowing it.

## Verify your download

SHA-256 of `Roomtone-Amp-Sim-v1.2.25-VST3-Win-x64.zip`:

```
c9e2a483096f9446da3043eab8134336f9eeab5a17c5e235bc6bccafebb2709a
```

SHA-256 of the plugin file (`Roomtone Amp Sim.vst3\Contents\x86_64-win\Roomtone Amp Sim.vst3`):

```
f246904a8dd878ecf7fd0b3fdb8e2e78a2acbb1812038976a6cc245e2d128f26
```

To check in PowerShell:

```powershell
Get-FileHash .\Roomtone-Amp-Sim-v1.2.25-VST3-Win-x64.zip
```

## Disclaimer

Provided "as is", without warranty of any kind. Use at your own risk.
