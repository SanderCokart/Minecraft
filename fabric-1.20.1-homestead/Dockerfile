FROM itzg/minecraft-server:latest

# Athena is client-marked in Modrinth metadata, so the modpack server installer
# omits it even though Chipped declares it as a required Fabric dependency.
COPY mods/ /mods/

EXPOSE 25565
