# GitHub Copilot Instructions for Heavy Melee Weapons (Continued) Mod

## Mod Overview and Purpose

Heavy Melee Weapons (Continued) is a RimWorld mod that adds powerful and oversized melee weapons to the game. The mod aims to enhance melee combat by introducing weapons that are capable of dealing significant damage and have unique abilities. The mod is compatible with several other popular mods and has been updated to work with RimWorld 1.1.

## Key Features and Systems

### Weapons
- **Big Swords:** Heavy melee weapons that can deal massive damage.
- **Exoframes:** Equipment that allows pawns to wield oversized weapons.
- **Incendiary Cannons:** Weapons that can set enemies on fire and cause continuous damage.
- **Psychic Warhammers:** Weapons that can disrupt enemy pawns and cause additional damage.

### Systems
- **Compatibility:** The mod includes patches for several other mods to ensure smooth integration.
- **Requirements:** The mod requires the EnableOversizedWeapons mod to be enabled instead of including its features.
- **Localization:** The mod includes a Chinese localization patch.

## Coding Patterns and Conventions

The mod is written primarily in C# and uses XML for defining game assets. The following coding patterns and conventions are used throughout the mod:

### C#
- **Classes and Methods:** All C# classes are named in PascalCase, and methods are named in camelCase.
- **Namespaces:** The mod uses the `HeavyMelee` namespace for all C# classes and methods.
- **Comments:** All methods and classes are well-documented with XML comments to provide clarity on their purpose and functionality.
- **Error Handling:** The mod includes error handling mechanisms to ensure that any issues are caught and logged appropriately.

### XML
- **Naming Conventions:** All XML elements and attributes are named in lowerCamelCase.
- **Def Files:** The mod uses separate XML files for different types of game assets, such as weapons, maneuvers, and sound effects.
- **Def Types:** The mod uses various def types, such as `ThingDef`, `ManeuverDef`, and `SoundDef`, to define game assets.
- **Localization:** The mod includes localization keys in the XML files to enable localization support.

## XML Integration

The mod uses XML extensively to define game assets, such as weapons, maneuvers, and sound effects. The following XML files are included in the mod:

- **ManeuverDefs:** Defines the maneuvers used by the oversized weapons.
- **SoundDefs:** Defines the sound effects used by the weapons.
- **ThingDefs_Misc:** Defines miscellaneous items, such as armor and apparel.

To integrate XML into the mod, the following steps are taken:

1. **Create XML Files:** XML files are created for different types of game assets.
2. **Define Defs:** Defs are defined in the XML files using appropriate def types.
3. **Localize:** Localization keys are included in the XML files to enable localization support.
4. **Load Defs:** The mod loads the XML files at runtime to ensure that the game assets are available.

## Harmony Patching

Harmony is used to patch vanilla and other mod code to enable the mod's functionality. The following Harmony patches are included in the mod:

- **Combat Extended:** Patches the Combat Extended mod to enable compatibility with Heavy Melee Weapons.
- **Vanilla Weapons Expanded:** Patches the Vanilla Weapons Expanded mod to enable compatibility with Heavy Melee Weapons.
- **Misha's Craftable Royalty Weapons:** Merges the research required to craft HMWs into Ultratech Weapons.
- **Persona Bond Forge:** Adds craftable persona variants of Heavy Melee Weapons.

To apply Harmony patches, the following steps are taken:

1. **Create Patch Class:** A patch class is created to define the Harmony patches.
2. **Define Patch Methods:** Patch methods are defined to modify the vanilla or other mod code.
3. **Apply Patches:** The patch methods are applied using Harmony's patching mechanisms.

## Suggestions for Copilot

The following suggestions are provided for Copilot to assist with the development of the Heavy Melee Weapons (Continued) mod:

- **C# Support:** Provide code snippets for C# classes and methods related to the mod's functionality.
- **XML Support:** Provide code snippets for XML elements and attributes related to the mod's game assets.
- **Harmony Support:** Provide code snippets for Harmony patches to enable compatibility with other mods.

By following these instructions, Copilot can assist with the development of the Heavy Melee Weapons (Continued) mod and provide valuable code snippets and suggestions to enhance the mod's functionality.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

