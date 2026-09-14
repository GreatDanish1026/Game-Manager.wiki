# Roadmap

GameAtlas is under active development.

The roadmap tracks planned improvements, platform parity work, diagnostics, and quality-of-life features that are not yet considered complete.

This page is intentionally separate from [[Features]] so that planned functionality is not confused with functionality that is already available.

---

## Current Development Focus

The current development target is **GameAtlas 2.2**.

The primary focus for 2.2 is:

- Windows feature expansion
- Linux parity and quality improvements
- Better performance diagnostics
- Shader cache management
- Graphics driver diagnostics
- Expanded controller information
- Linux gaming performance controls
- General UI and reliability fixes

---

# GameAtlas 2.2

## Windows

### Shader Cache Management

GameAtlas 2.2 expands shader cache tooling on Windows.

Planned and in-progress goals include:

- Detecting relevant shader cache locations
- Distinguishing game-specific and driver-level caches
- Providing safe cache-clearing workflows
- Surfacing cache scope before deletion
- Improving troubleshooting guidance around shader compilation

See [[Shader Cache Management]].

---

### Graphics Driver Diagnostics

Graphics driver diagnostics are part of the 2.2 Windows work.

The goal is to provide better visibility into:

- Installed graphics driver information
- GPU vendor
- Driver state
- Potential graphics driver problems
- Conditions that may contribute to poor performance or instability

Driver diagnostics are intended to complement [[Performance Diagnostics]] rather than replace vendor driver software.

---

### Performance Diagnostics

Performance diagnostics will continue to expand.

Areas of focus include detecting or surfacing likely causes such as:

- Shader compilation
- VRAM pressure
- CPU bottlenecks
- Storage bottlenecks
- Overlay conflicts
- Refresh-rate mismatches
- V-Sync mismatches
- Incorrect GPU usage

See [[Performance Diagnostics]].

---

### Clean Launch Improvements

Clean Launch will continue to gain better recognition of gaming-related background applications.

Future improvements may include:

- Broader overlay detection
- Better process matching
- More communication software detection
- Additional recording and capture applications
- Improved descriptions of why an application was flagged

See [[Clean Launch]].

---

### Controller Diagnostics

Controller support is planned to expand beyond basic connected-device detection.

Potential improvements include:

- Controller conflict detection
- Steam Input conflict detection
- Physical vs virtual controller identification
- Duplicate controller detection
- Input translation warnings
- Better multi-controller diagnostics

See [[Controller Detection]].

---

# Linux 2.2 Work

Linux is a major development focus for GameAtlas 2.2.

The goal is not to make Linux behave exactly like Windows, but to provide equivalent functionality using tools and workflows that make sense on Linux.

---

## Linux Performance Controls

Linux performance tooling previously planned for a later release has been moved into the 2.2 scope.

Areas of focus include:

- MangoHud integration
- FPS limiting
- Runtime performance controls
- Game-specific launch options
- Relevant environment variables
- Proton-aware performance configuration

See [[Linux]].

---

## MangoHud

GameAtlas aims to make MangoHud easier to use without requiring users to manually construct launch commands.

Possible functionality includes:

- Enabling MangoHud for a selected game
- Surfacing common overlay options
- Simplifying performance monitoring
- Integrating MangoHud with game-specific launch configuration

---

## FPS Limiting

GameAtlas will provide easier access to frame-rate limiting on Linux.

This can help users:

- Improve frame pacing
- Match VRR targets
- Reduce GPU saturation
- Lower power consumption
- Reduce heat and fan noise
- Maintain more consistent performance

---

## Proton-Aware Diagnostics

Linux troubleshooting will continue to gain better awareness of Proton and Wine environments.

Areas of focus include:

- Proton version context
- Compatibility prefix information
- DXVK context
- VKD3D-Proton context
- Runtime environment variables
- Prefix-aware file locations

---

## Linux Hardware Detection

Hardware detection will continue to be improved across Linux configurations.

This includes better handling of:

- AMD GPUs
- NVIDIA GPUs
- Intel GPUs
- Integrated graphics
- Multiple GPUs
- Gaming-focused distributions
- Immutable systems such as Bazzite

---

## Linux UI and Platform Parity

GameAtlas 2.2 also includes Linux quality and parity work.

Areas of focus include:

- Correct platform-specific labels
- GPU detection reliability
- Better controller detection
- Matching Windows UI behavior where appropriate
- Eliminating Windows-only assumptions
- Improving error messages

---

# Known Issues Planned for Fixes

Some known issues are tracked as part of the current development work.

---

## Linux Update Detection

The GitHub Updates area currently has a Linux-specific issue where the expected Linux platform artifact may not be found.

This can result in an error similar to:

```text
None of the fallback platforms were found in the response platforms object.