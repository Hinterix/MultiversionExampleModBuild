# Common source roots

- `common/shared/`: pure Java helpers with no loader-specific dependencies.
- `common/fabric/`: Fabric-specific reusable implementation.
- `common/forge/`: Forge-specific reusable implementation.
- `common/neoforge/`: NeoForge-specific reusable implementation.

These directories are not Gradle modules by default. Include their source roots explicitly in each real loader module's Gradle configuration, or convert to dedicated common projects as needed. Java source files requiring Minecraft/loader APIs must only be included where those APIs are available.
