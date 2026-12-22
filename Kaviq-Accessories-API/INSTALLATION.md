# Installation

## Reference environment

Minecraft 26.4.1, Fabric Loader >= 0.20.1, compatible Fabric API, Java 25. Use matching library builds on client and server. The uploaded Fabric manifest requires Fabric API but does not pin its version.

## Local development

Build the library from its source checkout using Java 25:

```powershell
.\gradlew.bat :26.4.1-fabric:build --no-configuration-cache
Get-ChildItem .\versions\26.4.1-fabric\build\libs
```

Select the runtime JAR, not a sources JAR. Copy it into your Fabric Loom project's `libs` directory as `kaviqaccessories-local.jar`. In a Groovy Gradle build with Loom already configured:

```groovy
dependencies {
    modImplementation files('libs/kaviqaccessories-local.jar')
}
```

This is a local dependency pattern, not published coordinates. Do not shade the library into your own JAR. For normal gameplay install the matching library and Fabric API in the mods folder on both sides.

Add `"kaviqaccessories": "*"` to your existing `depends` object in `fabric.mod.json` for local experiments. Pin a tested version range before distributing your mod. Keep your existing Minecraft, Java and Fabric requirements. Initialize your declarations once in common mod initialization, after the library's built-in slots are initialized. Do not register separately on the client.

The local Gradle integration has not been tested in a separate consumer project in this documentation run. No public Maven repository is claimed.

---
[Overview](README.md) · [Quickstart](QUICKSTART.md) · [API reference](API.md) · [Compatibility](COMPATIBILITY.md)
