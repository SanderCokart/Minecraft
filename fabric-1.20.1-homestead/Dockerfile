FROM itzg/minecraft-server:latest

# Dokploy deploys this profile as a Dockerfile application, so keep the pack
# exclusions in the image environment as well as in docker-compose.yml.
ENV MODRINTH_EXCLUDE_FILES="fallingtrees-fabric-mc1.20-0.13.2-SNAPSHOT.jar,pandalib-fabric-mc1.20-0.5.2-SNAPSHOT.jar" \
    MODRINTH_FORCE_SYNCHRONIZE=true

# Athena is client-marked in Modrinth metadata, so the modpack server installer
# omits it even though Chipped declares it as a required Fabric dependency.
# Fetch the pinned artifact directly: Dokploy's current build context does not
# include the profile's mods/ directory. Make the file and attach point readable
# by the itzg image's non-root server user.
ADD --chmod=0644 --checksum=sha256:da18e81a3b72263a67c40e325537c587b48fff2fabb625c612ca4d7c2f386ecd https://cdn.modrinth.com/data/b1ZV3DIJ/versions/mXJWSwbJ/athena-fabric-1.20.1-3.1.2.jar /mods/athena-fabric-1.20.1-3.1.2.jar
ADD --chmod=0644 --checksum=sha256:6e955383d1e261d3fd67d378f0f4851425cb5ef499590c5734961d23dd710df8 https://cdn.modrinth.com/data/i2kUe4lq/versions/wW9lDbIZ/fallingtrees-fabric-1.20.1-0.14.0.jar /mods/fallingtrees-fabric-1.20.1-0.14.0.jar
ADD --chmod=0644 --checksum=sha256:f33f739ec6145283437d17a42ca69dad1550dc2186c6f713a8998228b1fa0b37 https://cdn.modrinth.com/data/mEEGbEIu/versions/fik3rI85/pandalib-fabric-1.20.1-0.6.2.jar /mods/pandalib-fabric-1.20.1-0.6.2.jar
RUN chmod -R a+rX /mods

EXPOSE 25565
