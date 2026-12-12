MEOW KEYS — REQUIRED CLIENT + SERVER MOD
Version: 1.1.0
Minecraft: 1.21.1
Loader: NeoForge 21.1.172
Java: 21

FEATURES
1) MEOW
- On the client, pressing a keyboard key assigned to a Minecraft/mod KeyMapping plays the vanilla cat ambient sound.
- It does not meow for ordinary typing in chat or while a GUI screen is open.

2) HIDDEN REWARD KEY
- Press ; (semicolon) while in-game.
- The client sends a small custom network payload to the server.
- The SERVER creates and gives the player:
  * 1 Netherite Block
  * 1 Netherite Upgrade Smithing Template
- The semicolon key is not registered as a KeyMapping and does not appear in Controls.
- No /give command, cheats, or OP permission is required.

INSTALLATION
- Install the SAME mod JAR on the dedicated server and on every client that joins.
- Because the network payload is required, clients without the mod cannot join this modded server.
- Restart the server and clients after installing.

BUILD
1. Install Java 21.
2. Open this folder in IntelliJ IDEA, or run gradlew.bat build on Windows.
3. The compiled JAR will be in build/libs/.

NOTES
- This is a source project; it is not a precompiled JAR.
- The reward is server-authoritative: item creation happens on the server, not locally on the client.
- This build intentionally grants the items to any player who sends the registered request.
  The client shortcut is hidden from Controls, but this is not an anti-cheat or permission system.


BUILD WITHOUT INSTALLING GRADLE ON YOUR PC
This project includes a GitHub Actions workflow at .github/workflows/build.yml.
1. Create a GitHub repository and upload all files from this project.
2. Open the repository's Actions tab.
3. Select "Build Meow Keys" and run the workflow (or push to main/master).
4. When it finishes, open the workflow run and download the "MeowKeys-1.21.1-JAR" artifact.
This builds the JAR on GitHub's runner; no local Gradle installation is needed.
