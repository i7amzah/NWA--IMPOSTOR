# NWA • IMPOSTOR — Among Us Mod Project

## Project target

Create a community mod that installs into the **original Among Us PC (Steam / Windows)**. This is not a standalone remake or browser game.

## Current repository state

- Existing `index.html` and `test.html` are early web concept previews, not game code.
- No compiled plugin DLL or verified C# mod project exists yet.
- No Among Us game files are stored in this repository.
- All development changes must stay on `mod-work`; leave `main` untouched.

## Technical direction

- Language: C#.
- Game loader: BepInEx IL2CPP.
- Mod framework: Reactor, using its current documented template and compatible dependencies.
- Build output: a plugin DLL installed in the game's `BepInEx/plugins` directory.
- Keep the original game files unchanged and provide a separate install/uninstall method.

## Milestones

1. Confirm the installed Steam Among Us version and Windows environment.
2. Set up a C# project from the current Reactor template; pin compatible dependency versions.
3. Build a minimal NWA plugin that loads and displays its required mod stamp.
4. Test the plugin in a private/local session and record the exact supported game + loader versions.
5. Prototype NWA cosmetic content locally, using original NWA-created artwork.
6. Add shared cosmetic synchronization only after verifying the supported all-client networking and mod-identification path.
7. Create a safe installer/uninstaller that backs up or leaves original files untouched.
8. Test updates, clean uninstall, and compatibility before publishing.

## Multiplayer and policy boundaries

- Cosmetic-only local changes and changes that affect other players are treated differently by Innersloth.
- If the mod changes gameplay or another player's experience, follow the current mod registration requirements and use the documented modded-lobby path.
- Do not attempt to bypass anti-cheat, matchmaking restrictions, account protections, or server validation.
- Do not distribute Among Us itself or proprietary game assets.
- Include the required mod stamp and the official disclaimer in the project and distribution page.

## Important disclaimer

This mod is not affiliated with Among Us or Innersloth LLC, and the content contained herein is not endorsed or otherwise sponsored by Innersloth LLC. Portions of the materials contained herein are property of Innersloth LLC. © Innersloth LLC.

## Notes

The original game may update and break mods. Compatibility must be rechecked against each supported game version. Innersloth does not provide official technical support for mod development.
