# RenoDX

GameAtlas can detect whether a selected game has **RenoDX** support and surface that information directly in the game details view.

RenoDX is a community project focused on improving rendering, HDR, color presentation, and display behavior in supported games.

GameAtlas does not replace RenoDX. Instead, it helps users quickly determine whether support exists for the selected title and provides an easier path to the relevant resources.

---

## What GameAtlas Detects

When a game is selected, GameAtlas can check whether RenoDX support is available for that title.

Depending on the available information, GameAtlas may show:

- Whether RenoDX support exists
- A direct link to the relevant RenoDX page or project
- Game-specific RenoDX availability
- Supporting information related to the selected title

This removes the need to manually search for every game.

---

## Why RenoDX Is Useful

RenoDX is commonly used to improve presentation in games where the original rendering pipeline has limitations.

Depending on the title, RenoDX may help with areas such as:

- HDR presentation
- Black levels
- Highlight detail
- Color grading
- Tonemapping
- Display output
- SDR-to-HDR behavior
- Rendering adjustments
- Image presentation

The exact improvements depend on the individual game and RenoDX implementation.

---

## HDR

One of the most common reasons users look for RenoDX is HDR.

A supported RenoDX implementation may improve or add HDR behavior in games where the original implementation is limited or unavailable.

Potential improvements may include:

- Better peak brightness behavior
- Improved shadow detail
- Better black levels
- More natural highlight roll-off
- Reduced clipping
- Improved color presentation
- Better control over tonemapping

HDR behavior varies significantly between games, displays, operating systems, and RenoDX implementations.

---

## Per-Game Support

RenoDX support is game-specific.

A game appearing in GameAtlas does **not** mean RenoDX is automatically available.

GameAtlas only surfaces RenoDX information when a corresponding implementation or supported project can be identified.

This means two visually similar games may have completely different RenoDX availability.

---

## How Game Matching Works

GameAtlas attempts to match the selected local game with the appropriate RenoDX-supported title.

Matching can use information such as:

- Game title
- Executable name
- PCGamingWiki information
- Known game identifiers
- Launcher metadata
- Local installation details

Title matching is important because games may use different names across:

- Steam
- Epic Games
- GOG
- Regional releases
- Remasters
- Special editions

---

## Opening RenoDX Resources

When GameAtlas finds RenoDX support, it can provide a direct path to the relevant RenoDX resource.

This makes it easier to:

- Review installation instructions
- Check compatibility
- Read known limitations
- Find required files
- Review game-specific options
- Check whether additional tools are needed

Always follow the instructions for the specific RenoDX implementation rather than assuming the same installation process applies to every game.

---

## Installation

GameAtlas currently focuses on **detecting and surfacing RenoDX support**.

The actual RenoDX installation process is controlled by the RenoDX project or implementation for that game.

Depending on the title, installation may involve:

- Downloading files
- Placing files in the game directory
- Using a mod manager
- Installing a shader or injection framework
- Adjusting configuration options
- Applying game-specific setup steps

Refer to the linked RenoDX documentation for the selected title.

---

## Game Updates

Game updates can sometimes affect community rendering modifications.

After a game update, a RenoDX implementation may:

- Continue working normally
- Require an update
- Temporarily stop working
- Require different files
- Need new configuration values

If RenoDX stops working after a game patch, check the linked project for updated compatibility information.

---

## Windows

RenoDX is primarily designed around Windows game rendering environments.

GameAtlas can surface RenoDX availability for supported Windows titles directly from the selected game view.

Windows installations may involve rendering technologies such as:

- DirectX 11
- DirectX 12
- Other supported graphics paths

See [[Windows]] for more information about Windows-specific GameAtlas functionality.

---

## Linux and Proton

Some Windows games with RenoDX support may also run through Proton on Linux.

However, RenoDX compatibility under Linux can vary depending on:

- Proton version
- Wine version
- DXVK
- VKD3D-Proton
- Injection method
- Game update
- RenoDX implementation

GameAtlas can still surface RenoDX availability for the game, but the existence of a RenoDX project does not guarantee that the modification will work under Proton.

Linux users should review the RenoDX project's compatibility notes before installation.

See [[Linux]].

---

## PCGamingWiki and RenoDX

PCGamingWiki information can help provide additional technical context for a RenoDX-supported title.

For example, PCGamingWiki may provide information about:

- Graphics API
- HDR support
- Known rendering issues
- Configuration files
- Game version differences
- Launcher-specific behavior

See [[PCGamingWiki]].

---

## Multiple Editions

Some games have several editions or versions, such as:

- Original release
- Remaster
- Remake
- Definitive Edition
- Complete Edition
- Special Edition

RenoDX support may exist for only one specific version.

GameAtlas attempts to match the selected installation to the correct supported title, but users should verify that the RenoDX project corresponds to their exact game edition.

---

## No RenoDX Support Found

If GameAtlas reports that RenoDX support is unavailable, this can mean:

- No RenoDX implementation currently exists
- The game has not been added to the RenoDX project
- The selected edition is unsupported
- GameAtlas could not confidently match the title
- The relevant RenoDX information is not currently available

This does not indicate a problem with the game itself.

---

## Incorrect Detection

If GameAtlas reports no support for a game that does have RenoDX support, or links to the wrong project, the game match may need to be corrected.

Useful information when reporting an issue includes:

- Game title
- Launcher
- Executable name
- Game edition
- GameAtlas version
- Correct RenoDX project link

This helps improve future matching.

---

## RenoDX and Mod Managers

Some RenoDX implementations may be installed manually, while others may work alongside mod managers or other community tools.

GameAtlas treats RenoDX detection separately from Vortex support.

A game may have:

- RenoDX support but no Vortex extension
- Vortex support but no RenoDX project
- Both
- Neither

See [[Vortex]].

---

## Compatibility Considerations

Before installing RenoDX, consider:

- Whether the current game version is supported
- Whether anti-cheat is involved
- Whether the game is single-player or multiplayer
- Whether other graphics mods are installed
- Whether another injection framework is already present
- Whether the game is running through Proton or Wine

Conflicting rendering modifications can sometimes cause:

- Crashes
- Graphical corruption
- Missing effects
- Startup failures
- Unexpected HDR behavior

---

## Troubleshooting

If RenoDX does not work after installation:

1. Confirm the exact game version is supported.
2. Verify that the files were installed in the correct location.
3. Review the RenoDX instructions for the specific game.
4. Check whether the game was recently updated.
5. Temporarily disable conflicting graphics modifications.
6. Verify that the selected executable is correct.
7. If using Linux, check Proton or Wine compatibility.
8. Review known issues for the RenoDX implementation.

GameAtlas identifies support, but game-specific RenoDX troubleshooting is generally best handled through the documentation for that implementation.

---

## Related Documentation

- [[Game Information]]
- [[PCGamingWiki]]
- [[Vortex]]
- [[Windows]]
- [[Linux]]
- [[Performance Diagnostics]]
- [[Troubleshooting]]