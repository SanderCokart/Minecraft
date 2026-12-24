# Minecraft Server Profiles

This repository holds independent Minecraft server profiles. Each top-level profile folder targets one Minecraft version or modpack and contains its own Dockerfile, Compose file, profile documentation, and either its mod files or modpack install settings. Deploy only the folder for the profile you want to run.

## Profiles

- [`neoforge-26.1.2/`](neoforge-26.1.2/): current NeoForge server for Minecraft 26.1.2. See its [README](neoforge-26.1.2/README.md) and [mod index](neoforge-26.1.2/MODS.md).
- [`fabric-1.20.1-homestead/`](fabric-1.20.1-homestead/): Homestead 2.0.2 on Fabric for Minecraft 1.20.1. The modpack is fetched by the itzg image when the server is started.

## Deploy a profile

Each profile is self-contained with its own `Dockerfile` and `docker-compose.yml`. In Dokploy, point the build/Compose path at the profile folder you want. For a local deployment, run Compose from that folder:

```powershell
cd D:\minecraft\neoforge-26.1.2
docker compose config -q
docker compose up -d
```

For another profile, use its folder instead. Each Compose file resolves relative paths from its own profile directory. Check the profile README for version details, required resources, and any profile-specific settings before starting it.

Back up the profile's persistent world data before changing Minecraft versions or mod sets. The Homestead profile is a separate starting point and should not share a world with the NeoForge profile.
