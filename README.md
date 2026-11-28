<h1 align="center">Vectorworks Spotlight 2026 - Lighting Design and Previz Suite on Windows 10/11</h1>

<p align="center"><i>Vectorworks Spotlight 2026 is a stage, event and entertainment lighting design platform used by lighting designers, master electricians, and production technicians. This page documents the Windows build: system requirements, configuration paths, CLI flags, shortcuts, and fixes for common render and licensing issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Vectorworks Spotlight 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://preciousdesign.github.io/vectorworks-spotlight-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#render-engine-comparison">Render Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Vectorworks Spotlight 2026 combines 2D drafting, 3D modeling, photorealistic previz, and paperwork generation in a single Windows application. This section summarizes scope and build contents.

### What It Does

The application models truss, rigging points, fixtures, and stage geometry, then renders the rig with physically based lighting. It exports lighting plots, channel hookups, fixture schedules, and focus charts from the same document, so design intent and paperwork stay synchronized through revisions.

### Who It Is For

Lighting designers, associate designers, master electricians, production managers, and venue technical staff who need to plan a rig before load-in. Workflow leans on Vectorworks file formats plus MVR and DWG exchange with console and previsualization tools.

### What Ships in the Build

The Windows installer delivers the core application, the Vision previz companion, the Resource Manager library, Vectorworks Scripting (Python and Vectorscript) runtimes, and the paperwork worksheet templates. Sample files and the default workspace templates are installed under the user profile on first launch.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | Intel Core i5 or AMD Ryzen 5, 2.5 GHz | Intel Core i7/i9 or AMD Ryzen 7/9, 3.5 GHz+ |
| RAM | 16 GB | 32 GB or more for large rigs and Vision previz |
| GPU / Display | 4 GB VRAM, DirectX 12, 1920x1080 | 8 GB+ VRAM, dedicated GPU, 2560x1440 or higher |
| Storage | 30 GB free SSD space | 60 GB free NVMe SSD |
| Lighting I/O | MVR and DMX-over-Ethernet support | sACN / Art-Net interface for Vision previz |

## Key Features

* **Fixture and Truss Modeling** , places parametric lighting devices, truss runs, and rigging points from the Resource Manager library.
* **Photorealistic Previz** , renders the rig with beam, gobo, and color simulation using the integrated render engine or Vision handoff.
* **Paperwork Automation** , generates channel hookups, instrument schedules, and focus charts directly from the drawing data.
* **MVR Export and Import** , exchanges full rig geometry and fixture metadata with consoles and previz applications.
* **Vision Integration** , streams the design to Vision for real-time DMX-driven previsualization with programmable fixtures.
* **Python and Vectorscript** , automates repetitive layout, numbering, and worksheet tasks through Vectorworks scripting.
* **Data Visualization** , color-codes and reports on fixtures by type, position, channel, or any attached record field.
* **Redshift and Renderworks Rendering** , produces high-fidelity stills and animations for client presentation.

## Configuration

### Configuration files and folders

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Nemetschek\Vectorworks\2026\` | Per-user preferences, workspace, and recent file list |
| `%APPDATA%\Nemetschek\Vectorworks\2026\Libraries\` | User-created and downloaded resource libraries |
| `%LOCALAPPDATA%\Nemetschek\Vectorworks\2026\Cache\` | Render cache, thumbnail store, and shader cache |
| `%LOCALAPPDATA%\Nemetschek\Vectorworks\2026\Logs\` | Application logs, script errors, and crash dumps |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\2026\` | Machine-wide resources, shared libraries, and license cache |
| `%PROGRAMFILES%\Vectorworks 2026\` | Application binaries and default workspace templates |

### Key settings

| Setting | Default | Notes |
| --- | --- | --- |
| Workspace | Spotlight | Switch to Spotlight with Vision or Designer under Tools > Workspaces |
| Auto-save interval | 15 minutes | Adjust under Preferences > Session; lower to 5 for long sessions |
| Backup files | Every save | Preferences > Backup keeps `.vwx` copies in the user profile |
| Render engine | Renderworks (Fast) | Switch to Redshift for photoreal stills; slower but higher fidelity |
| Update channel | Release | Options: Release, Service Pack only, or Notify only |
| Undo memory | 512 MB | Raise to 1024 MB for heavy modeling; costs RAM |
| Gobo and texture library path | Default Resources | Redirect to a shared network folder for team libraries |

## Render Engine Comparison

| Engine | Rendering Mode | Typical Still Time (1080p, 50 fixtures) | VRAM Use | Best For |
| --- | --- | --- | --- | --- |
| OpenGL / Shaded | Interactive viewport | Under 1 second | 1 GB | Layout review and beam checks |
| Renderworks Fast | CPU/GPU hybrid | 20 to 45 seconds | 2 GB | Draft-quality client previews |
| Renderworks Final | CPU | 3 to 8 minutes | 4 GB | Presentation stills with shadows |
| Redshift | GPU-accelerated | 15 to 60 seconds | 6 to 8 GB | Photoreal finals and animations |
| Vision Previz | Real-time DMX stream | Real time (60 fps) | 4 GB | Live cue response before load-in |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Fit drawing to window | `Ctrl` + `4` |
| Cycle 2D / Top / 3D view | `Ctrl` + `1` / `Ctrl` + `2` / `Ctrl` + `3` |
| Insert lighting device | `Ctrl` + `L` |
| Open Resource Manager | `Ctrl` + `R` |
| Open Object Info palette | `Ctrl` + `I` |
| Toggle selection highlight | `Ctrl` + `Shift` + `S` |
| Export as MVR | `Ctrl` + `Shift` + `E` |
| Send to Vision | `Ctrl` + `Shift` + `V` |
| Save and publish to PDF | `Ctrl` + `Shift` + `P` |
| Open scripting console | `Ctrl` + `Shift` + `G` |

## Command-Line Options

Vectorworks ships a helper executable, `VectorworksCLI.exe`, used for batch rendering, scripted documentation, and file conversion.

| Flag | Argument | Purpose |
| --- | --- | --- |
| `-file` | path to `.vwx` | Opens a document for batch processing |
| `-runscript` | script name or path | Executes a Python or Vectorscript file against the document |
| `-export` | format (`pdf`, `dwg`, `mvr`, `image`) | Exports the active document to the given format |
| `-render` | engine name (`redshift`, `renderworks`) | Renders active sheet layers with the chosen engine |
| `-workspace` | workspace name | Loads a specified workspace before running the task |
| `-noUI` | none | Runs headless (no window), useful on build servers |
| `-log` | path | Writes a processing log to the given file |
| `-exit` | none | Closes the application after the task completes |

```bash
VectorworksCLI.exe -file "C:\Rigs\MainStage.vwx" -workspace Spotlight -runscript "C:\Scripts\export_mvr.py" -export mvr -noUI -exit
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Success, task completed |
| 1 | Invalid argument or missing file |
| 2 | Script runtime error |
| 3 | License or activation failure |
| 4 | Render or export failure |

## Troubleshooting

### Vision Previz Does Not Receive DMX

Vision connects but fixture channels remain dark in the previz window even though the console sends levels.

1. Confirm the interface is set to sACN or Art-Net under Vision Preferences > DMX Inputs.
2. Verify the Windows Firewall allows UDP ports 5568 (sACN) and 6454 (Art-Net) on the active profile.
3. Check that the fixture patch universe in Vision matches the console patch universe number.
4. Reboot the network switch or disable Wi-Fi to isolate a broadcast loop between adapters.

### Redshift Render Fails With VRAM Error

Redshift aborts renders on large rigs with an "out of GPU memory" message.

1. Lower the tile size under Render Settings > Redshift > Memory and retry.
2. Close Vision, browsers, and other GPU-hungry apps before rendering.
3. Update the GPU driver to the vendor's current Studio or Creator branch.
4. Move gobo and texture maps from high-resolution originals to the cached lower-res copies.

### Paperwork Worksheet Shows Blank Fields

Channel hookups and instrument schedules export with empty cells for position or fixture type.

1. Confirm each fixture has the record attached under Object Info > Data.
2. Verify the worksheet formula references the correct record field name.
3. Recalculate the worksheet with `Ctrl` + `Shift` + `R` to refresh cached values.
4. Check that the sheet layer is the one being exported, not a design layer.

### License Server Unreachable on Launch

The application launches into viewer mode because it cannot reach the license server.

1. Verify the machine can reach the license server host and port over the LAN.
2. Confirm the `%PROGRAMDATA%\Nemetschek\Vectorworks\2026\` license cache has not been corrupted; rename the folder to force re-activation.
3. Add the license server hostname to the Windows hosts file if DNS resolution is failing.
4. Check the vendor portal for seat availability and any expired service packs.

## FAQ

### Can I open a 2025 Vectorworks file in Spotlight 2026?

Yes. Files saved in 2019 through 2025 open in 2026 with automatic migration on first save; the older file is retained by the migration prompt. Save a copy under a new name if you need to keep the legacy version.

### Does Spotlight 2026 support MVR for console handoff?

Yes. The MVR exporter writes fixture geometry, patch channels, universe assignments, and truss positions. Import it into grandMA3, ETC Eos, or any MVR-compatible previz tool to mirror the rig.

### Can Vision run on the same Windows machine as Spotlight?

Yes, on a machine meeting the recommended spec with a discrete GPU and adequate VRAM. For very large rigs, run Vision on a second machine and connect over the network with sACN or Art-Net.

## Notes

Vectorworks, Spotlight, Vision, Renderworks, and Redshift are trademarks of Nemetschek Group and its subsidiaries. Windows is a trademark of Microsoft Corporation. Refer to the vendor documentation for current service pack notes and licensing terms.