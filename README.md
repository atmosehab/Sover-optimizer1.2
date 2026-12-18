# Sover Optimizer (Minecraft 1.21.11, Fabric)

Client-side Fabric mod:

- **Nametags** — FIXED / DISTANCE / COMBINED scale, hide beyond distance
- **Item Scale** — scale dropped items in the world (general + distance factor)
- **Sorting** — Sort & Merge buttons on inventory / container screens
- **Inventory HUD** — cached always-on inventory overlay
- **Ping / FPS HUD** — real RTT + FPS
- **Config UI** — tabbed Mod Menu screen + drag HUD editor

Config file: `config/sover_optimizer.json`

## Build
Needs **JDK 21** and **Gradle 9.2+** (Loom 1.14 wants Gradle 9).

```bash
# if you don't have a wrapper yet:
gradle wrapper --gradle-version 9.2.0
./gradlew build        # jar: build/libs/sover-optimizer-1.1.0.jar
./gradlew runClient
```

Or use the GitHub Actions workflow in `.github/workflows/build.yml`.

## New in 1.1.0
- Item Scale tab (dropped items)
- Sorting tab + Sort/Merge buttons on container GUIs
- Cleaner config UI (5 tabs, panel background, ON/OFF colors)
