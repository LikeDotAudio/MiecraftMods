# Minecraft Plugin Development Guide (Java & Bedrock Compatibility)

This guide provides a comprehensive overview of how to create, compile, publish, and run Minecraft plugins for Java Edition, with support for Bedrock Edition players using GeyserMC and Floodgate.

## 1. Project Setup & Creation

The modern standard for Minecraft plugin development is using **Java** with the **Paper API** (a high-performance fork of Spigot).

### Prerequisites
- **Java Development Kit (JDK):** Version 17 or 21 (depending on the Minecraft version).
- **IDE:** [IntelliJ IDEA](https://www.jetbrains.com/idea/) is highly recommended.
- **IDE Plugin:** Install the **Minecraft Development** plugin from the IntelliJ Marketplace to scaffold projects easily.

### Workflow
1. **Initialize Project:** Open IntelliJ and Create a New Project. Select "Minecraft" from the sidebar.
2. **Platform:** Choose **Paper** or **Spigot**. Paper is recommended for its better performance and expanded API.
3. **Build System:** Use **Gradle (Kotlin DSL)** or **Maven**. Gradle is generally preferred for modern Java projects.
4. **Dependencies:** Your `build.gradle.kts` (or `pom.xml`) must include the Paper/Spigot API.

---

## 2. Bedrock Edition Compatibility (Cross-Play)

While standard Java plugins work on Bedrock via **GeyserMC**, you may want Bedrock-specific features (like custom menus or player detection).

### Adding Geyser/Floodgate API
To interact with Bedrock players, add the **Floodgate API** to your dependencies.

**Gradle (`build.gradle.kts`):**
```kotlin
repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://repo.opencollab.dev/maven-releases/") // Floodgate
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:1.20.1-R0.1-SNAPSHOT")
    compileOnly("org.geysermc.floodgate:api:2.2.2-SNAPSHOT")
}
```

### Bedrock-Specific Logic
- **Detection:** Use `FloodgateApi.getInstance().isFloodgatePlayer(uuid)` to check if a player is on Bedrock.
- **UI (Forms):** Bedrock players prefer native "Forms" (buttons/sliders) over Java's chest-based GUIs. Use the Floodgate API to send `SimpleForm` or `ModalForm` to Bedrock clients.

---

## 3. Compilation

Compiling turns your source code into a `.jar` file that the Minecraft server can load.

### Using Gradle
Run the following command in your project root:
```bash
./gradlew build
```
The compiled file will be located in `build/libs/`.

### Using Maven
Run the following command:
```bash
mvn clean package
```
The compiled file will be located in `target/`.

---

## 4. Loading and Execution

To run your plugin, you need a Minecraft server (e.g., Paper).

1. **Locate `plugins` folder:** In your server directory, find the `/plugins` folder.
2. **Install JAR:** Drop your compiled `.jar` file into this folder.
3. **Enable Cross-Play:** If you want Bedrock support, also install the **Geyser-Spigot** and **Floodgate-Spigot** plugins.
4. **Start Server:** Run the server. Your plugin will load during the startup sequence.
5. **Commands:** Test your plugin commands in the server console or in-game.

---

## 5. Publishing and Sharing

Once your plugin is ready, you can share it on various platforms:

- **[Modrinth](https://modrinth.com/):** The modern, performance-focused platform. Highly recommended.
- **[Hangar](https://hangar.papermc.io/):** The official repository for PaperMC plugins.
- **[SpigotMC](https://www.spigotmc.org/resources/):** The largest legacy community for Bukkit/Spigot plugins.
- **[GitHub Releases](https://github.com/):** Best for open-source projects where you want to provide source code alongside the JAR.

### Best Practices for Publishing
- Provide a clear `README.md`.
- Include a `plugin.yml` in your JAR with `name`, `version`, `main` class, and `api-version`.
- Document your commands and permissions.
