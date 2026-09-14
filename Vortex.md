# Vortex

GameAtlas can detect whether a selected game has a supported **Vortex** extension and surface that information directly in the game details view.

Vortex is a mod manager commonly used with Nexus Mods. GameAtlas does not replace Vortex; instead, it helps users quickly determine whether a compatible extension exists for the selected title and provides a direct path to the relevant extension or mod-management resources.

---

## What GameAtlas Detects

When a game is selected, GameAtlas can check whether a Vortex extension is available for that title.

Depending on the available information, GameAtlas may show:

- Whether Vortex support exists
- The relevant extension name
- A direct link to the extension page
- Game-specific support information

This makes it easier to determine whether a game can be managed through Vortex without manually searching Nexus Mods.

---

## Why Vortex Support Matters

Vortex extensions provide the game-specific logic needed for Vortex to recognize, install, deploy, and manage mods for a title.

Without an appropriate extension, Vortex may not know:

- Where the game is installed
- Which folders mods should use
- How files should be deployed
- Which game-specific rules apply
- How to handle plugin or archive formats

A supported extension makes mod management much easier for compatible games.

---

## Game Matching

GameAtlas attempts to match the selected game with the correct Vortex extension.

Matching can use information such as:

- Game title
- Executable name
- Launcher metadata
- Local installation information
- Known title aliases
- Nexus/Vortex extension metadata

This is important because game names can differ between:

- Steam
- Epic Games
- GOG
- Regional releases
- Remasters
- Special editions
- Internal executable names

---

## Extension Availability

Vortex support is game-specific.

A game appearing in GameAtlas does **not** automatically mean that Vortex support exists.

A title may have:

- A built-in Vortex extension
- A downloadable community extension
- Partial Vortex support
- No Vortex support

GameAtlas surfaces support only when it can identify a relevant extension.

---

## Downloadable Extensions

Some Vortex extensions are distributed separately through Nexus Mods rather than being bundled directly with Vortex.

GameAtlas can detect supported downloadable extensions and provide a direct path to the appropriate extension page.

This is especially useful for games that are supported by community-maintained extensions.

---

## Opening the Extension Page

When GameAtlas identifies a Vortex extension, it can provide a direct link to the corresponding extension resource.

From there, users can review:

- Installation instructions
- Supported game versions
- Required dependencies
- Extension limitations
- Update history
- User feedback

Always review the extension documentation before installing it.

---

## Installing Vortex Extensions

GameAtlas currently focuses on **detecting and surfacing Vortex support**.

The actual extension installation process is handled through Vortex or Nexus Mods.

Depending on the extension, installation may involve:

- Installing directly through Vortex
- Downloading the extension from Nexus Mods
- Restarting Vortex
- Enabling the extension
- Manually locating the game
- Selecting the game installation path

Refer to the extension's own documentation for the correct procedure.

---

## Supported Game Installations

Whether Vortex can manage a detected game may depend on how that game was installed.

Factors can include:

- Launcher
- Installation path
- Game edition
- File permissions
- Executable location
- Store restrictions

For example, a traditional Steam or GOG installation may expose more modding flexibility than some protected or sandboxed store installations.

---

## Steam

Steam games are commonly supported by Vortex where a game-specific extension exists.

GameAtlas can use the detected Steam installation and title information when matching against available Vortex extensions.

---

## Epic Games

Some games installed through the Epic Games Launcher can also be managed by Vortex.

Support depends on the extension and whether it recognizes the Epic installation layout.

GameAtlas may detect a compatible extension even if the game was not installed through Steam.

---

## GOG

GOG installations are often well suited to modding because of their conventional filesystem layout.

When a Vortex extension supports the title, GameAtlas can surface that information for GOG installations as well.

---

## Xbox / Microsoft Store

Vortex support for Xbox or Microsoft Store installations can vary significantly.

These versions may use:

- Different folder structures
- Restricted directories
- Package-based installations
- Different executable layouts

As a result, the existence of a Vortex extension does not guarantee that every store version of the game is supported.

---

## Manual Installations

Manually added games can still be matched against Vortex support where enough information is available.

GameAtlas may use:

- Executable name
- Title
- Installation path
- PCGamingWiki information

to identify the correct game.

---

# Windows

Vortex is primarily a Windows-focused mod manager.

GameAtlas can surface Vortex support directly for compatible Windows installations.

Commonly supported workflows can include:

- Mod installation
- File deployment
- Load-order management
- Extension-managed configuration
- Nexus Mods integration

See [[Windows]].

---

# Linux

Vortex does not have the same native Linux workflow as it does on Windows.

Linux users may instead use:

- Native mod managers
- Game-specific mod tools
- Wine-based Vortex installations
- Proton prefix tooling
- Manual mod installation

GameAtlas may still surface Vortex support for a title because that information is useful, but successful use under Linux can require additional setup.

See [[Linux]].

---

## Vortex Under Wine or Proton

Some users run Vortex through Wine or other compatibility solutions.

This can introduce additional complexity involving:

- Windows path translation
- Proton or Wine prefixes
- Drive mappings
- Permissions
- Deployment methods
- Symlink behavior
- Game-specific compatibility

GameAtlas does not currently automate those compatibility-layer workflows.

---

## Vortex and RenoDX

Vortex support and RenoDX support are detected separately.

A game may have:

- Vortex support only
- RenoDX support only
- Both
- Neither

These features serve different purposes:

- **Vortex** focuses on mod management
- **RenoDX** focuses primarily on rendering, HDR, and presentation improvements

See [[RenoDX]].

---

## Vortex and PCGamingWiki

PCGamingWiki can provide additional technical information that complements Vortex support.

For example:

- Installation locations
- Configuration paths
- Executable names
- Known modding limitations
- Store-specific differences

See [[PCGamingWiki]].

---

## Extension Matching Limitations

Vortex extension matching can sometimes be difficult when games have similar names.

Examples include:

- Original and remastered versions
- Sequels
- Definitive editions
- Special editions
- Collections
- Regional variants

GameAtlas attempts to match the correct extension, but users should verify that the linked extension applies to their exact game version.

---

## No Vortex Support Found

If GameAtlas reports that Vortex support is unavailable, this may mean:

- No Vortex extension exists
- The extension has not been published
- The game is unsupported by Vortex
- The title could not be matched confidently
- The supported extension uses a different game identifier
- The extension source is temporarily unavailable

This does not mean the game cannot be modded.

Many games use:

- Manual mod installation
- Game-specific mod managers
- Steam Workshop
- Mod Organizer 2
- Engine-specific tools
- Community launchers

---

## Incorrect Detection

If GameAtlas reports no Vortex support for a game that does have a valid extension, the title or extension matching may need to be corrected.

Useful information when reporting an issue includes:

- Game title
- Game edition
- Launcher
- Executable name
- Correct Vortex extension
- Extension link
- GameAtlas version

This information helps improve future detection.

---

## Extension Updates

Vortex extensions can change over time.

An extension may:

- Add support for a new game version
- Gain support for another launcher
- Change its installation process
- Fix deployment problems
- Become deprecated
- Be replaced by another extension

If GameAtlas points to an outdated extension, report the issue so the matching information can be updated.

---

## Troubleshooting

If GameAtlas reports Vortex support but Vortex does not recognize the game:

1. Confirm the extension is installed.
2. Verify that the extension supports your exact game edition.
3. Check that Vortex can access the game directory.
4. Confirm that Vortex has detected the correct installation.
5. Review the extension documentation.
6. Check for launcher-specific limitations.
7. Restart Vortex after installing a new extension.
8. Manually select the game path if the extension supports that workflow.

For GameAtlas-specific detection problems, see [[Troubleshooting]].

---

## Related Documentation

- [[Game Information]]
- [[RenoDX]]
- [[PCGamingWiki]]
- [[Game Detection]]
- [[Supported Launchers]]
- [[Windows]]
- [[Linux]]
- [[Troubleshooting]]