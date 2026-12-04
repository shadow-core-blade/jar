# XY Camera Swap — Minecraft Java 26.1 / Fabric

This is a **source project**, not a prebuilt or tested JAR. It is configured to build in GitHub Actions so you can start the build from an Android browser.

## Behaviour
The mixin redirects the local player's mouse-look call and exchanges its two deltas:
`player.turn(pitchDelta, yawDelta)`

It does not alter movement keys, server code, packets, or server files. Since it changes the local camera input before vanilla sends the resulting player rotation, it is intended for multiplayer use on servers that allow ordinary client-side mods. Server anti-cheat rules still apply.

## Build using only Android
1. Download and unzip this project.
2. In your browser, create a new GitHub repository.
3. Upload all the files and folders from this project to the repository (keep `.github/workflows/build.yml`).
4. Open the repository's **Actions** tab and run **Build XY Camera Swap** (or push to `main`).
5. If the build succeeds, open the workflow run, find **Artifacts**, and download `xy-camera-swap-minecraft-26.1`.
6. Extract the artifact and copy the JAR into the `mods` folder for your Zalith Launcher 2 Fabric 26.1 profile.
7. Launch the game and test in a single-player world first, then on a server.

## Important
- This project has not been compiled or tested here. A successful GitHub Actions build is required before installing it.
- Minecraft 26.1 uses Java 25 and Fabric's new non-remapping Loom plugin. Fabric's 26.1 guidance lists Loom 1.15, Gradle 9.4.0, and Loader 0.18.4 as the baseline.
- If the GitHub build fails, do not install any JAR from the failed run. Share the build log so the project can be corrected.
- Make a backup of your game profile before testing.
