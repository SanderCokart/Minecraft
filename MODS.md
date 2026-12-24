# Mod inventory

The server runs Minecraft 26.1.2 with NeoForge 26.1.2.130. These are the latest stable NeoForge releases I found for that game version. Older duplicate JARs have been replaced. `client-mods/` is intentionally not mounted into the server.

| Mod | Previous JAR version(s) | Selected release | Installed in | Source |
|---|---|---|---|---|
| Animal Feeding Trough | 1.2.0 (1.21.11) | 1.2.1 (26.1.2) | `mods/` | [Modrinth](https://modrinth.com/mod/animal_feeding_trough) |
| Architectury | 19.0.1 | 20.2.20 | `mods/` | [Modrinth](https://modrinth.com/mod/architectury-api) |
| Auto Replant (JayMivi) | 1.0.2 (1.21.11) | 1.0.2 (26.1.2 NeoForge) | `mods/` | [CurseForge file](https://www.curseforge.com/minecraft/mc-mods/auto-replant-automatically-replant-your-crops/files/7931943) |
| Balm | 21.11.6 | 26.1.2.16 | `mods/` | [Modrinth](https://modrinth.com/mod/balm) |
| Collective | 8.13 | 9.8 | `mods/` | [Modrinth](https://modrinth.com/mod/collective) |
| FallingTree | 1.21.11.2, 1.21.11.3 | 26.1.2.5 | `mods/` | [Modrinth](https://modrinth.com/mod/fallingtree) |
| Inventory Essentials | 21.11.3, 21.11.4 | 26.1.2.8 | `mods/` | [Modrinth](https://modrinth.com/mod/inventory-essentials) |
| Jade | 21.0.1 | 26.1.12 | `mods/` | [Modrinth](https://modrinth.com/mod/jade) |
| Just Enough Items (JEI) | 27.4.0.15 | 29.54.0.123 | `mods/` | [Modrinth](https://modrinth.com/mod/jei) |
| Sophisticated Core | 1.4.0, 1.4.6 | 1.5.53.2545 | `mods/` | [Modrinth](https://modrinth.com/mod/sophisticated-core) |
| Sophisticated Storage | 1.5.28, 1.5.35 | 1.5.146.2286 | `mods/` | [Modrinth](https://modrinth.com/mod/sophisticated-storage) |
| spark | 1.10.156 | 1.10.199 | `mods/` | [Modrinth](https://modrinth.com/mod/spark) |
| Stack Refill | 5.0 | 6.2 | `mods/` | [Modrinth](https://modrinth.com/mod/stack-refill) |
| TrashSlot | 21.11.4 | 26.1.2.5 | `mods/` | [Modrinth](https://modrinth.com/mod/trashslot) |
| Wooden Hopper | 3.8.0.0 | 4.0.0.2 | `mods/` | [Modrinth](https://modrinth.com/mod/wooden-hopper) |
| Mouse Tweaks (client-only) | 2.30 | 2.31 | `client-mods/` | [Modrinth](https://modrinth.com/mod/mouse-tweaks) |
| ToolSwap (client-only) | 21.11.0 | 26.1.1 | `client-mods/` | [Modrinth](https://modrinth.com/mod/automatic-tool-swap) |

## Not included

- **Mod Menu (NeoForge Edition) 1.0.3** is client-only and has no NeoForge 26.1.2 release; the existing build targets Minecraft 1.21.11. It is not needed by the server. The project page is [on CurseForge](https://www.curseforge.com/minecraft/mc-mods/mod-menu-neoforge-edition).
- The similarly named [Auto Replant Tree](https://modrinth.com/mod/auto-replant-tree) is a different mod from the installed crop-replant mod. It was not substituted.
