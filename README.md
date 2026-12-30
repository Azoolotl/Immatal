# Immatal

A Java 21 Gradle project configured to compile source code and package it as a JAR.

## Add your source code

Put Java source files in `src/main/java/`, keeping their folder structure consistent with their Java package declarations.

## Build locally

Requirements: JDK 21 and Gradle.

```bash
gradle clean build
```

The compiled JAR is written to:

```
build/libs/Immatal-1.0.0.jar
```

## Build automatically on GitHub

Every push or pull request targeting `main` runs the **Build JAR** workflow. You can also start it manually from the repository's **Actions** tab. When the build succeeds, open that workflow run and download the **Immatal-JAR** artifact.

The repository currently uses a plain Java Gradle build. A Minecraft Fabric/Forge/NeoForge project needs its matching build plugin and game dependencies configured as well.
