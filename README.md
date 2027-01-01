# MultiversionExampleModBuild

**Reusable project-structure backup, not a released or compiled Minecraft mod.**

This template illustrates a central workspace for **Fabric ExampleMod**, **Forge ExampleMod**, and **NeoForge ExampleMod**, each organized by Minecraft Java Edition release. Project names can later be changed to **Fabric Fixes / Forge Fixes / NeoForge Fixes** without publishing private code.

## Structure

```text
MultiversionExampleModBuild/
├── common/
│   ├── shared/src/main/{java,resources}/
│   ├── fabric/src/main/{java,resources}/
│   ├── forge/src/main/{java,resources}/
│   └── neoforge/src/main/{java,resources}/
├── fabric/<mc-version>/src/main/{java,resources}/
├── forge/<mc-version>/src/main/{java,resources}/
├── neoforge/<mc-version>/src/main/{java,resources}/
├── config/versions.json
├── settings.gradle
├── build.gradle
├── gradle.properties
├── gradlew / gradlew.bat
└── gradle/wrapper/
```

All 19 release-version directories occur under each loader: **57 combinations**. This archive excludes snapshots and pre-releases.  

Minecraft releases: `1.21`, `1.21.1`–`1.21.11`, `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3`, `26.4`, `26.4.1`.

## Version branches

| Minecraft releases | Example mod branch | Java reference |
| --- | --- | --- |
| 1.21.x | 2.3.x | 21 |
| 26.1.x | 2.4.x | 25 |
| 26.2.x | 2.5.x | 25 |
| 26.3.x | 2.6.x | 25 |
| 26.4.x | 2.7.x | 25 |  

`config/versions.json` records example initial patch `.0`. **Each branch's patch number is independent**; this file is illustrative and does not override actual Gradle project versions.  
!! Make sure setting up "compatibilityLevel": "JAVA_17", if you are using mixins !!

## Gradle commands

--[BuildAllDependencies]--

```powershell
.\gradlew.bat buildAll --refresh-dependencies

``````powershell
.\gradlew.bat clean buildAll
```  

--[BuildAllDependencies]--

```powershell
.\gradlew.bat :modloader:[version]:build

.\gradlew.bat :forge:26.4:build
```  

--[BuildAllDependencies]--

```powershell
.\gradlew.bat listVersions
```  

--[BuildAllDependencies]--

```powershell
.\gradlew.bat listModules
```  

No actual builds are activated by default: empty example directories cannot produce functional JARs.  
To enable one, create its actual `loader/version/build.gradle` and mod sources/metadata from the matching loader MDK,  
then set `active_modules=forge:26.4,neoforge:1.21.9` (for example).  

After that:

```powershell
.\gradlew.bat buildAll
.\gradlew.bat :forge:26.4:build
```

**Do not use the example version/loader combinations as proof that a particular loader version exists or supports that Minecraft release.** Verify dependency versions, mappings, language level, `pack.mcmeta`, mixins and loader-specific metadata in each actual module. Embedded mod resources and standalone data/resource packs should be validated separately.

## Why this archive is separate

It contains **no** working source from your existing Forge Fixes or NeoForge Fixes mods and does not modify them. It is a clean blueprint for backups or future projects.

## Template verification

- Minecraft release versions: 1.21 - 26.4.1
- Loaders: fabric, forge, neoforge
- Version-loader folders: 57
- All version directories include source/resource subdirectories and an explanatory README.
- All Gradle modules are inactive until a loader-specific `build.gradle` exists and `active_modules` is set.
- No releases or JAR builds are claimed.  

## No Bugs - Only compiler infos

```powershell
Fehler: unable to resolve class groovy.json.JsonSlurper
 @ line 1, column 8.
```  

```powershell
Fehler: unable to resolve class GradleException
 @ line 17, column 19.
```  
