# Homestead 2.0.2 — Fabric 1.20.1

This profile prepares a dedicated server for the Homestead cozy modpack. It uses
the itzg Minecraft Server image's Modrinth installer to download the exact
Homestead 2.0.2 release (Modrinth version ID `6C8Kc0Ea`) when the container is
started. The modpack files are not vendored into this repository. Athena
3.1.2 is tracked under `mods/`; the Dockerfile fetches that exact Modrinth
artifact with a SHA-256 check because Dokploy's current build context omits
the profile's `mods/` directory. It is included because the server-side pack
filter omits this client-marked mod, while Chipped 3.0.7 declares Athena as a
required Fabric dependency.

## What's included

- Minecraft 1.20.1 with the Fabric loader selected by the Homestead pack
- The official Homestead 2.0.2 server-compatible pack files and configuration,
  installed from Modrinth at startup
- Athena 3.1.2 for Fabric 1.20.1, copied from `mods/` into the server's
  `/mods` attach point to satisfy Chipped's dependency
- A separate `homestead-data` Docker volume for the server world and data
- Host port `25566` mapped to container port `25565`, so it can coexist with
  the Sanders mod pack profile's usual port

This is a starting point for adding and testing quality-of-life mods later.
Additions should be checked for compatibility with the pinned Minecraft,
Fabric, and Homestead versions.

## Before starting

The Homestead server-pack documentation recommends at least 8–12 GB of RAM.
This constrained profile sets the Java heap target to 2 GB. Dokploy is
configured with a 2 GiB reservation and a 3 GiB limit (`3221225472` bytes);
expect less headroom than the pack's recommendation and monitor memory during
startup and play.

The server installer requires accepting the Minecraft EULA; `EULA=TRUE` is
configured in Compose. Review the [Minecraft EULA](https://www.minecraft.net/en-us/eula)
before running the server.

## Run locally

```powershell
docker compose config -q
docker compose up -d
```

Compose mounts `mods/` into the image's `/mods` attach point. Connect using
the host's address and port `25566`. Persistent data is stored in the profile's
`homestead-data` named volume. Dokploy builds this folder's Dockerfile and uses
the same 2 GiB heap, 2 GiB reservation, and 3 GiB memory limit.

## Sources

- [Homestead 2.0.2 on Modrinth](https://modrinth.com/modpack/homestead/version/6C8Kc0Ea)
- [Homestead server-pack documentation](https://cozystudios.org/homestead/server-pack/)
- [itzg Modrinth modpack installer documentation](https://docker-minecraft-server.readthedocs.io/en/latest/types-and-platforms/mod-platforms/modrinth-modpacks/)
