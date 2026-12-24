FROM itzg/minecraft-server:latest

# Athena is client-marked in Modrinth metadata, so the modpack server installer
# omits it even though Chipped declares it as a required Fabric dependency.
# Fetch the pinned artifact directly: Dokploy's current build context does not
# include the profile's mods/ directory. Make the file and attach point readable
# by the itzg image's non-root server user.
ADD --chmod=0644 --checksum=sha256:da18e81a3b72263a67c40e325537c587b48fff2fabb625c612ca4d7c2f386ecd https://cdn.modrinth.com/data/b1ZV3DIJ/versions/mXJWSwbJ/athena-fabric-1.20.1-3.1.2.jar /mods/athena-fabric-1.20.1-3.1.2.jar
RUN chmod -R a+rX /mods

EXPOSE 25565
