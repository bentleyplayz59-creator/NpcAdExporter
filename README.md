# NPC Ad Exporter

<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Creator-8B5CF6?style=for-the-badge" alt="BentleyPlayz Creator" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/NpcAdExporter/build.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/NpcAdExporter/workflows/build/main/NpcAdExporter.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Latest%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest successful build artifact" /></a>
  <a href="https://github.com/bentleyplayz59-creator/NpcAdExporter/releases"><img src="https://img.shields.io/badge/DOWNLOAD-GitHub%20Releases-7C3AED?style=for-the-badge&logo=github" alt="Download releases" /></a>
  &nbsp; <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
</p>

NPC Ad Exporter is a SMAPI utility mod for collecting visual and layout assets used when creating advertisements for Stardew Valley NPCs and shops.

## What it exports
- Shopkeeper interiors and exteriors as rendered images and layout data.
- Tilesheets used by the relevant locations.
- NPC portraits and sprites.
- Exported data needed to design NPC advertisements.

The exporter runs when a world loads. Use its on-screen button to run the export again; progress is reported in SMAPI chat.

## Requirements
- Stardew Valley 1.6+
- SMAPI 4.0.0+

## Install
1. Open the [GitHub Releases page](https://github.com/bentleyplayz59-creator/NpcAdExporter/releases).
2. Download the installable `NpcAdExporter.zip` asset.
3. Extract it so the archive's `NpcAdExporter/` folder is directly inside `Mods/`.
4. Start Stardew Valley through SMAPI.

Expected layout:

```text
Stardew Valley/
└── Mods/
    └── NpcAdExporter/
        ├── manifest.json
        └── NpcAdExporter.dll
```

## Build
GitHub Actions builds the mod using the official SMAPI build environment. The workflow verifies the compiled output and publishes downloadable build artifacts.

## Support
For help, join the [BentleyPlayz Discord Support Server](https://discord.gg/g88sJZpdq9). Include your platform, game version, SMAPI version, and SMAPI log when reporting an issue.
