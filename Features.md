# Features

GameAtlas combines game discovery, system information, troubleshooting tools, save management, modding resources, and platform-specific gaming utilities into one application.

This page provides an overview of the major features currently available in GameAtlas.

---

## Unified Game Library

GameAtlas automatically scans supported game platforms and combines detected games into a single library.

Depending on the operating system and launcher, GameAtlas can identify:

- Installed games
- Install locations
- Executables
- Store or launcher source
- Game-specific metadata
- Version information

For more information, see:

- [[Game Detection]]
- [[Supported Launchers]]

---

## Game Information

Selecting a game opens a detailed view containing information gathered from the local system and supported external resources.

GameAtlas can surface information such as:

- Game title
- Installation path
- Executable path
- Game version
- Cover artwork
- Platform or launcher
- Local game data
- Relevant compatibility and modding resources

See [[Game Information]].

---

## PCGamingWiki Integration

GameAtlas integrates PCGamingWiki information into the game details experience.

This makes it easier to reach useful information such as:

- Configuration locations
- Save locations
- Known issues
- Fixes and workarounds
- Graphics information
- Input information
- Compatibility notes

See [[PCGamingWiki]].

---

## RenoDX Detection

For supported titles, GameAtlas checks for RenoDX support and surfaces that information directly in the game details view.

This helps users quickly determine whether a game has a RenoDX implementation available without needing to search manually.

See [[RenoDX]].

---

## Vortex Support Detection

GameAtlas can determine whether a game has a supported Vortex extension.

When support is found, GameAtlas can provide direct access to the relevant extension information.

This is particularly useful for players who use Nexus Mods and Vortex for game mod management.

See [[Vortex]].

---

## Save Management

GameAtlas includes tools for working with game save data.

Supported workflows can include:

- Detecting save locations
- Creating backups
- Restoring backups
- Managing snapshots
- Surfacing configuration locations
- Accessing game-related files more easily

Save behavior may vary depending on the game and operating system.

See [[Save Management]].

---

## Clean Launch

Clean Launch helps identify background software that may interfere with a game or negatively affect performance.

GameAtlas can look for running software such as:

- Game overlays
- Recording utilities
- Monitoring tools
- Launcher-related background processes
- Communication software
- Other applications that may hook into games

The goal is to help users quickly identify applications worth closing before launching a game for troubleshooting or benchmarking.

See [[Clean Launch]].

---

## Shader Cache Management

GameAtlas includes shader cache tools intended to simplify shader-related troubleshooting.

These tools can help users:

- Identify relevant shader caches
- Inspect cache locations
- Clear cached shader data when necessary
- Understand when shader caches may affect game behavior

Shader cache handling varies by GPU vendor, platform, and game.

See [[Shader Cache Management]].

---

## Performance Diagnostics

GameAtlas provides system and game-related diagnostics intended to help identify common performance problems.

Diagnostics can use information such as:

- CPU
- GPU
- System memory
- Storage
- Display configuration
- Refresh rate
- Background applications
- Graphics configuration
- GPU usage and selection

GameAtlas is designed to help surface likely causes of issues such as:

- Stuttering
- Poor frame pacing
- Unexpectedly low performance
- Refresh-rate mismatches
- V-Sync issues
- Wrong-GPU usage
- Hardware bottlenecks

See [[Performance Diagnostics]].

---

## Hardware Detection

GameAtlas detects gaming-relevant system hardware and uses that information throughout the application.

Detected information can include:

- CPU
- GPU
- Installed memory
- Storage devices
- Display information
- Operating system
- Connected controllers

Hardware information supports several other GameAtlas features, including performance diagnostics and compatibility checks.

See [[Hardware Detection]].

---

## Controller Detection

GameAtlas can identify connected game controllers and display them as part of system information.

This can help users confirm whether a controller is visible to the operating system before troubleshooting a game-specific input problem.

Controller-related diagnostics are expected to expand over time.

See [[Controller Detection]].

---

## Windows Features

GameAtlas includes functionality designed specifically for Windows gaming environments.

Windows-focused features include areas such as:

- Windows game discovery
- Executable version detection
- GPU and hardware inspection
- Save management
- Shader cache tools
- Clean Launch diagnostics
- Performance troubleshooting
- Graphics driver diagnostics
- Controller inspection

Some functionality depends on Windows-specific APIs or filesystem locations.

See [[Windows]].

---

## Linux Features

GameAtlas also supports Linux gaming systems, including distributions such as Bazzite.

Linux support includes areas such as:

- Linux game discovery
- Steam and Proton-related detection
- Hardware detection
- Performance information
- Linux-native gaming diagnostics
- Gaming runtime integration

Linux feature parity continues to improve as GameAtlas develops.

See [[Linux]].

---

## Settings

GameAtlas provides application settings that control behavior such as:

- Startup destination
- Platform-specific options
- Interface behavior
- Other user preferences

See [[Settings]].

---

## Cross-Platform Design

GameAtlas is designed around a shared Windows and Linux experience while still allowing each platform to expose the tools that make sense for that operating system.

Some features are universal, while others are platform-specific because Windows and Linux expose different APIs, launchers, file structures, and gaming runtimes.

Where possible, GameAtlas aims to present these differences clearly rather than hiding them.

---

## Feature Availability

Not every feature applies to every game.

Availability can depend on factors such as:

- Operating system
- Game launcher
- Game engine
- Install method
- Modding support
- PCGamingWiki coverage
- Save file structure
- GPU vendor
- Driver configuration

GameAtlas will generally only show features that are relevant or available for the selected game or system.

---

## Planned Expansion

GameAtlas continues to expand in areas such as:

- Deeper Linux gaming support
- Additional launcher detection
- More advanced performance diagnostics
- Better controller troubleshooting
- Expanded graphics driver diagnostics
- More save and configuration management features
- Additional modding integrations

For future development plans, see [[Roadmap]].