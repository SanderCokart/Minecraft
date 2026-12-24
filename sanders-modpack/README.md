# Sanders Mod Pack — NeoForge 26.1.2

This is Sanders' custom Minecraft mod pack, configured for Minecraft 26.1.2
with NeoForge 26.1.2.130. It uses the official
[itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) image
and includes the selected server-compatible mods listed in [MODS.md](MODS.md).

## Features

- **NeoForge Mod Loader**: Minecraft 26.1.2 with NeoForge 26.1.2.130
- **Pre-installed Mods**: 15 server-compatible mods; see [MODS.md](MODS.md) for the version index
- **Docker-based**: Easy deployment and management
- **Environment Variable Configuration**: Full configuration through environment variables
- **Persistent Storage**: World data and configurations preserved in volumes

## Quick Start

### Build the Image

```bash
docker build --pull -t sanders-modpack-server .
```

### Run the Server

```bash
docker run -d \
  --name sanders-modpack \
  -p 25565:25565 \
  -e EULA=TRUE \
  -e TYPE=NEOFORGE \
  -e VERSION=26.1.2 \
  -e NEOFORGE_VERSION=26.1.2.130 \
  -e REMOVE_OLD_MODS=TRUE \
  -v minecraft-data:/data \
  -v ./mods:/mods:ro \
  sanders-modpack-server
```

## Environment Variables

Configure the server using environment variables. All variables from the [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io/en/latest/variables/) documentation are supported.

### Required Variables

| Variable | Value | Description |
|----------|-------|-------------|
| `EULA` | `TRUE` | **Required**: Accept Minecraft EULA |
| `TYPE` | `NEOFORGE` | Server type (automatically configured for NeoForge) |
| `VERSION` | `26.1.2` | Minecraft version (matches installed mods) |
| `NEOFORGE_VERSION` | `26.1.2.130` | NeoForge release for Minecraft 26.1.2 |

### Common Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `MOTD` | `A Minecraft Server` | Server message of the day |
| `DIFFICULTY` | `easy` | Server difficulty (peaceful/easy/normal/hard) |
| `MAX_PLAYERS` | `20` | Maximum number of players |
| `MEMORY` | `1G` | Java heap memory size |
| `MAX_MEMORY` | `1G` | Maximum Java heap memory |
| `VIEW_DISTANCE` | `10` | Server-side viewing distance |
| `SIMULATION_DISTANCE` | `10` | Simulation distance |
| `ENABLE_RCON` | `true` | Enable RCON for remote administration |
| `RCON_PASSWORD` | *(auto-generated)* | RCON password |
| `ONLINE_MODE` | `true` | Enable online mode authentication |

## Pre-installed Mods

The server mods are listed with their previous and selected releases in [MODS.md](MODS.md). Client-only Mouse Tweaks and ToolSwap are kept in `client-mods/` and are not mounted into the server. The old Mod Menu NeoForge Edition only supports Minecraft 1.21.11, so it is not included for this server version.

## File Structure

```
sanders-modpack/
├── Dockerfile              # Docker image definition
├── docker-compose.yml      # Server image, versions, volumes, and ports
├── mods/                   # Server-compatible NeoForge mod JARs
├── client-mods/            # Optional client-only mods
├── MODS.md                 # Mod compatibility and release index
├── .dockerignore         # Docker build exclusions
└── README.md             # This file
```

## Docker Configuration

### Dockerfile

The Dockerfile extends the latest `itzg/minecraft-server` image and copies server mods to the image's mod sync directory:

```dockerfile
FROM itzg/minecraft-server:latest
COPY mods/ /mods/
EXPOSE 25565
```

### Volumes

Mount persistent volumes for data persistence:

```bash
-v minecraft-world:/data  # World saves, configs, and mods
```

### Ports

- `25565` - Minecraft server port
- `25575` - RCON port (when enabled)

## Deployment Options

### Docker Compose

The checked-in `docker-compose.yml` uses `itzg/minecraft-server:latest`, pins Minecraft/NeoForge to versions compatible with the indexed mods, and mounts `mods/` read-only. `REMOVE_OLD_MODS` clears stale JARs from persistent `/data/mods` before syncing the checked-in set. A local `.env` is optional and is not committed; keep any secrets out of Git.

### Dokploy/Kubernetes

Set environment variables in your deployment platform:

```bash
EULA=TRUE
TYPE=NEOFORGE
VERSION=26.1.2
NEOFORGE_VERSION=26.1.2.130
MOTD=Welcome to My Server!
DIFFICULTY=normal
MAX_PLAYERS=20
MEMORY=4G
MAX_MEMORY=4G
ENABLE_RCON=TRUE
RCON_PASSWORD=secure_password
```

## Updating

The image tag is `latest`; the NeoForge/Minecraft and mod versions are pinned for compatibility. Back up the world before changing Minecraft versions: world-format upgrades may not be reversible. The container has not been deployed or restarted as part of this repository update.

## Mod Management

### Adding Mods

To add additional mods:

1. Download mod JAR files
2. Place them in the `mods/` directory
3. Keep the mod compatible with Minecraft 26.1.2 and NeoForge

### Updating Mods

1. Download updated mod versions
2. Replace files in `mods/` directory
3. Update [MODS.md](MODS.md) and redeploy when you choose to do so

### Removing Mods

1. Delete mod files from `mods/` directory
2. Update [MODS.md](MODS.md) and redeploy when you choose to do so

## Server Configuration

The server stores `server.properties` in `/data`. Settings supported by the image can be overridden using environment variables. Common configurations:

### Performance Tuning

```bash
MEMORY=6G
MAX_MEMORY=6G
USE_AIKAR_FLAGS=TRUE
VIEW_DISTANCE=16
SIMULATION_DISTANCE=12
NETWORK_COMPRESSION_THRESHOLD=512
```

### Security Settings

```bash
ONLINE_MODE=TRUE
ENABLE_RCON=TRUE
RCON_PASSWORD=your_secure_password
PREVENT_PROXY_CONNECTIONS=TRUE
```

### Gameplay Settings

```bash
DIFFICULTY=hard
MAX_PLAYERS=50
PVP=TRUE
SPAWN_PROTECTION=0
HARDCORE=FALSE
```

## Troubleshooting

### Common Issues

1. **"EULA not accepted"**: Set `EULA=TRUE` environment variable
2. **Mods not loading**: Ensure mods are compatible with NeoForge and Minecraft version
3. **Memory issues**: Increase `MEMORY` and `MAX_MEMORY` values
4. **Port conflicts**: Change host port mapping or container port

### Logs

View server logs:
```bash
docker logs minecraft-server
```

### Debug Mode

Enable debugging:
```bash
DEBUG=TRUE
DEBUG_EXEC=TRUE
```

## License

This project uses Minecraft, which requires acceptance of the [Minecraft EULA](https://www.minecraft.net/en-us/eula).

## Contributing

1. Fork the repository
2. Add/modify mods in the `mods/` directory
3. Test your changes
4. Submit a pull request

## Support

- [itzg/minecraft-server Documentation](https://docker-minecraft-server.readthedocs.io/)
- [NeoForge Website](https://neoforged.net/)
- [Minecraft Wiki](https://minecraft.wiki/)