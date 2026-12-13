# MojoFast PvP

Lightweight client-side Fabric mod project for Minecraft 1.21.11.

## Features in this source version
- Right Shift opens the MojoFast PvP settings screen.
- Toggle the Skibidi visual effect and its sound independently.
- Client-side cosmetic toilet fly-by effect and bundled custom sound/texture.

The project is experimental source code. It has not yet been compiled or tested in Minecraft 1.21.11 with Sodium. The elimination trigger currently uses the local player-kill statistic and the last player targeted while attacking, so it may not identify every elimination correctly. It does not create a server-side player corpse or change combat.

## Build
Requires JDK 21 and Gradle. Run `gradle build`; the JAR is created in `build/libs/`.

## Build online from a phone with GitHub Actions
1. Create a GitHub repository.
2. Upload the contents of this project folder to the repository root (including the hidden `.github` folder).
3. Commit the upload.
4. Open **Actions** and run **Build Fabric mod**.
5. When the workflow completes, download the `MojoFast-HUD` artifact. Extract its ZIP to get the mod JAR.

The default menu key is Right Shift. It can also be changed in Minecraft Options > Controls > Key Binds under the MojoFast PvP category.
