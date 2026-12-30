# NWA • IMPOSTOR MOD

A community-made mod project for the **original Among Us PC (Steam / Windows)**.

> This repository contains mod source code and development documentation only. It does not include Among Us game files.

## Project direction

- Build a C# plugin for Among Us using the BepInEx IL2CPP loader and the Reactor modding framework.
- Keep the original Among Us installation intact; the mod is installed as a separate plugin.
- Start with a safe, local cosmetic prototype, then develop shared cosmetic support only through documented and policy-compliant mod networking.
- Keep the mod version and supported Among Us version explicit. Game updates may break mods.

## Development status

The repository currently contains an early web-based concept preview. It is **not yet a compiled Among Us plugin**. The next milestone is to replace the standalone-game assumptions with a real C# mod project and verify it against the user's installed Steam game version.

See [PROJECT-PLAN.md](PROJECT-PLAN.md) for milestones and [MOD-ARCHITECTURE.md](MOD-ARCHITECTURE.md) for technical boundaries.

## Requirements for local development

- Windows PC with the original Among Us installed through Steam.
- .NET SDK compatible with the selected Reactor template.
- BepInEx IL2CPP and Reactor versions compatible with the installed Among Us build.
- A C# development environment (VS Code or Visual Studio).

Do not upload or commit the original game's executable, assemblies, assets, or other proprietary game files.

## Important policy notice

This mod is not affiliated with Among Us or Innersloth LLC, and the content contained herein is not endorsed or otherwise sponsored by Innersloth LLC. Portions of the materials contained herein are property of Innersloth LLC. © Innersloth LLC.

The mod must display the required in-game mod stamp. Any gameplay changes or changes to another player's experience must follow Innersloth's current mod registration and networking requirements. Review the official [Among Us Mod Policy](https://www.innersloth.com/among-us-mod-policy/) before distributing builds.

## Branch policy

Development takes place on `mod-work`. Do not make project changes directly on `main`.
