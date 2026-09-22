# GameAtlas

GameAtlas is an open-source desktop companion for managing, inspecting, optimizing, and troubleshooting PC games on **Windows and Linux**.

Version 2.4 combines a unified installed-game library with save tools, compatibility resources, diagnostics, performance capture, and platform-appropriate mod-management workflows.

> The Linux mod manager and Nexus Mods connection are currently testing integrations.

## Start here

- [[Getting Started]]
- [[Windows Installation|Installation-Windows]]
- [[Linux Installation|Installation-Linux]]
- [[Features]]
- [[Privacy and Security]]

## Unified game library

GameAtlas discovers games from supported local launchers and combines them into one library.

**Windows:** Steam, Epic Games Launcher, GOG Galaxy, Ubisoft Connect, EA App, Xbox/Microsoft Store, and manual entries.

**Linux:** Steam, Proton, Heroic Games Launcher, Lutris, native Linux installations, and manual entries.

See [[Game Detection]] and [[Supported Launchers]].

## Current capabilities

### Game information

GameAtlas can surface installation paths, executables, versions, engines, graphics APIs, launcher context, storage information, saves, configuration paths, screenshots, and external compatibility resources.

See [[Game Information]].

### Diagnostics Center

The expanded Diagnostics Center coordinates display validation, crash investigation, runtime dependencies, configuration validation, mod and DLL conflicts, launch failures, background conflicts, graphics drivers, shader caches, and Proton-aware troubleshooting.

See [[Diagnostics Center]].

### Performance capture

GameAtlas records presented-frame data with PresentMon on Windows and MangoHud on Linux. Captures can report average FPS, low-percentile performance, frame-time percentiles, and large spikes.

See [[Performance Capture]] and [[Performance Diagnostics]].

### Save and configuration management

Supported games can expose save and configuration locations, backups, restore points, snapshots, and validation or repair workflows.

See [[Save Management]].

### Modding integrations

GameAtlas detects resources such as RenoDX, Luma, ReShade, Fluffy Mod Manager, and Vortex support.

On Linux, GameAtlas 2.4 also includes a managed mod library with safe archive extraction, deployment previews, enable/disable controls, priority and conflict handling, profiles, verification, repair, purge/redeploy, metadata, and transactional upgrades.

See [[Vortex]], [[Linux Mod Manager]], and [[Nexus Mods Integration]].

## Platforms

- [[Windows]] documents Windows-native discovery, diagnostics, PresentMon, and official Vortex workflows.
- [[Linux]] documents Steam/Proton, Heroic, Lutris, MangoHud, runtime tools, and the Linux mod manager.

GameAtlas uses a shared interface while retaining platform-specific implementations where operating-system behavior differs.

## Privacy

GameAtlas performs most processing locally and does not operate advertising, analytics, or telemetry services. Network features connect directly to their named providers. Nexus testing credentials remain in process memory and are not written to disk.

See [[Privacy and Security]] and the repository [privacy notice](https://github.com/GreatDanish1026/Game-Manager/blob/main/PRIVACY.md).

## Help and project information

- [[Settings]]
- [[Troubleshooting]]
- [[FAQ]]
- [[Roadmap]]
- [[Contributing]]
- [GitHub repository](https://github.com/GreatDanish1026/Game-Manager)
- [Releases](https://github.com/GreatDanish1026/Game-Manager/releases)
