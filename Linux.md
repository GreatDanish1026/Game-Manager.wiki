# Linux

GameAtlas supports Linux gaming systems with a focus on modern desktop distributions and gaming-focused environments such as **Bazzite**.

Linux support is designed around the tools Linux gamers actually use, including Steam, Proton, Heroic, Lutris, native Linux games, and Linux-specific performance utilities.

Because Linux and Windows expose different launchers, driver systems, filesystem layouts, and runtime tools, some GameAtlas features behave differently between platforms.

---

## Supported Linux Game Sources

GameAtlas can detect games from supported Linux sources including:

- Steam
- Heroic Games Launcher
- Lutris
- Native Linux installations
- Manually added games

Windows games running through compatibility layers such as **Proton** or **Wine** can also be detected when they are managed through supported launchers.

For more information, see:

- [[Game Detection]]
- [[Supported Launchers]]

---

## Steam on Linux

Steam is a primary game source on Linux.

GameAtlas can detect games installed in:

- The default Steam library
- Additional Steam library folders
- Secondary drives
- Custom Steam library locations

This includes:

- Native Linux games
- Windows games running through Proton
- Games installed across multiple drives

GameAtlas uses local Steam metadata to determine installation paths and other available game information.

---

## Proton Games

Many Windows games on Linux run through Proton.

GameAtlas treats these as Linux-hosted game installations using a compatibility layer rather than as native Windows installations.

This distinction matters because Proton games can involve:

- Wine prefixes
- Proton compatibility data
- Linux filesystem paths
- Windows-style paths inside a prefix
- Proton-specific runtime configuration
- Different save and configuration locations

Where appropriate, GameAtlas can use this context when presenting diagnostics or game information.

---

## Heroic Games Launcher

GameAtlas supports games installed through Heroic Games Launcher.

Heroic is commonly used on Linux to manage games from services such as:

- Epic Games
- GOG

GameAtlas can detect locally installed Heroic titles without requiring the native Windows Epic Games Launcher or GOG Galaxy applications.

Heroic installations may use:

- Wine
- Proton
- Wine-GE
- Proton-GE
- Other compatible runners

---

## Lutris

GameAtlas supports detection of games managed through Lutris.

Lutris can manage a wide variety of game types, including:

- Native Linux games
- Wine games
- Proton-based games
- Standalone Windows games
- Custom runners
- Emulator-based titles

GameAtlas uses the available Lutris configuration and installation information to identify supported titles.

---

## Native Linux Games

GameAtlas also supports native Linux game installations.

These are games that run directly on Linux without requiring Wine or Proton.

Native games may be installed through:

- Steam
- Lutris
- Standalone installers
- Manual installation

Where enough installation information is available, these games can participate in the same GameAtlas library and diagnostics experience.

---

## Manual Game Addition

Games that cannot be detected automatically can be added manually.

Manual entries are useful for:

- Standalone Linux games
- Custom Wine installations
- Source ports
- Portable games
- Emulator frontends
- Games installed outside supported launchers
- Unusual installation layouts

See [[Game Detection]] for more information.

---

# Linux Hardware Detection

GameAtlas detects gaming-relevant hardware on Linux.

This can include information such as:

- CPU
- GPU
- System memory
- Storage
- Display information
- Operating system
- Connected controllers

Hardware detection is used by several other GameAtlas features, including performance diagnostics.

See [[Hardware Detection]].

---

## GPU Detection

GameAtlas detects available graphics hardware on Linux.

This may include:

- AMD GPUs
- NVIDIA GPUs
- Intel GPUs
- Integrated graphics
- Multiple graphics adapters

Correct GPU detection is especially important on Linux because it affects:

- Performance diagnostics
- Driver-related information
- Display information
- GPU selection
- Performance tuning features

Systems with multiple GPUs may expose more than one adapter.

---

## Multiple GPUs

GameAtlas supports Linux systems with multiple graphics adapters.

Examples include:

- Integrated graphics plus a dedicated GPU
- Laptop hybrid graphics
- Multiple dedicated GPUs
- Secondary GPUs used for specialized workloads

GameAtlas can surface available adapters and use that information for diagnostics.

---

# Controller Detection

GameAtlas can detect connected controllers on Linux and display them as part of the system information experience.

This helps confirm whether Linux can see the controller before investigating game-specific input problems.

Controller behavior may also be affected by:

- Steam Input
- SDL
- Wine
- Proton
- Kernel drivers
- Bluetooth configuration

See [[Controller Detection]].

---

# Linux Performance Tools

GameAtlas includes and continues to expand Linux-specific gaming performance functionality.

Linux gaming environments often rely on utilities and runtime controls that differ from Windows.

GameAtlas is designed to surface these tools in a consistent interface where possible.

---

## MangoHud

GameAtlas can integrate with or surface MangoHud-related functionality for supported Linux gaming environments.

MangoHud is commonly used for in-game performance monitoring and can expose information such as:

- FPS
- Frame time
- GPU usage
- CPU usage
- VRAM usage
- System memory
- Temperatures
- Frame pacing information

GameAtlas aims to make these capabilities easier to access without requiring users to manually build launch commands.

---

## FPS Limiting

Linux gaming workflows often benefit from explicit frame-rate limiting.

GameAtlas can surface performance controls intended to help users manage frame-rate targets.

FPS limiting can be useful for:

- Improving frame pacing
- Reducing GPU load
- Lowering power consumption
- Matching display refresh behavior
- Reducing unnecessary rendering
- Improving consistency with VRR displays

---

## Runtime and Performance Controls

GameAtlas Linux performance functionality can include support for or integration with relevant runtime controls.

Depending on the system and installed software, these may include:

- Performance overlays
- FPS limits
- Game launch options
- Runtime environment variables
- Compatibility-layer options
- Linux-specific performance utilities

The exact options available may depend on the distribution and installed tools.

---

# Performance Diagnostics

GameAtlas provides Linux performance diagnostics intended to help identify common gaming issues.

Diagnostics may consider information such as:

- CPU
- GPU
- VRAM
- System memory
- Storage
- Display refresh rate
- Runtime configuration
- Proton or Wine context
- Background applications
- GPU selection

Potential issues can include:

- Shader compilation
- CPU bottlenecks
- VRAM pressure
- Slow storage
- Incorrect GPU selection
- Refresh-rate mismatches
- Runtime configuration problems
- Compatibility-layer issues

See [[Performance Diagnostics]].

---

# Proton and Wine Context

Compatibility layers add additional complexity to Linux game troubleshooting.

A game's behavior may depend on:

- Proton version
- Wine version
- Compatibility prefix
- DXVK
- VKD3D-Proton
- Environment variables
- Launch options
- Runtime dependencies

GameAtlas can use available installation and runtime information to provide better context for supported games.

---

## Proton Prefixes

Windows games running through Proton often store Windows-style data inside a compatibility prefix.

This can affect locations for:

- Save files
- Configuration files
- Registry data
- AppData
- Documents
- User profiles

GameAtlas can use game and launcher context when determining where relevant files may be located.

---

# Save Management

GameAtlas supports save-management workflows on Linux for supported games.

This may include:

- Save-location detection
- Creating backups
- Restoring backups
- Managing snapshots
- Accessing configuration files

Linux save locations may exist in:

- Native Linux directories
- Steam userdata
- Proton prefixes
- Wine prefixes
- Launcher-specific directories
- Game installation folders

Save locations can differ between native Linux and Windows versions of the same game.

See [[Save Management]].

---

# Configuration Files

For supported titles, GameAtlas can surface configuration locations.

Linux configuration files may be stored in locations such as:

```text
~/.config
~/.local/share
~/.local/state
Steam userdata
Proton prefixes
Wine prefixes
Game installation directories