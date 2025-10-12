# Installation

[Server List Explorer](https://github.com/SpoilerRules/server-list-explorer) is distributed as portable Windows bundles and cross-platform JAR files. Choose the package that matches your platform and Java setup, then follow the instructions below.

## Before You Begin

- Install a [Java 21 or newer runtime](https://adoptium.net/temurin/releases/?version=21) if you plan to use any of the JAR-based builds. Verify your setup with `java -version`.
- The Windows portable bundles ship with an embedded runtime and do not require a separate Java installation.
- All downloads are published on the [Server List Explorer releases page](https://github.com/SpoilerRules/server-list-explorer/releases). Direct links are provided in the table below for convenience.

## Supported Packages by Platform

| Platform                                        | Primary Package                                                                                                                                                                                        | Alternate Options                                                                                                                                                                                                                                             | Notes                                                                                                                 |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| [Windows x64](#windows)                         | [ServerListExplorer-minified_portable-<latest-version\>.zip](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-minified_portable-<latest-version\>.zip) | [ServerListExplorer_portable-<latest-version\>.zip](https://github.com/SpoilerRules/server-list-explorer/releases/latest)                                                                                                                                     | Bundled JRE. The minified build is the preferred portable experience.                                                 |
| [Windows AArch64](#windows)                     | [ServerListExplorer-all.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-all.jar)                                                                 | [ServerListExplorer-minified_portable-<latest-version\>.zip](https://github.com/SpoilerRules/server-list-explorer/releases/latest), [ServerListExplorer_portable-<latest-version\>.zip](https://github.com/SpoilerRules/server-list-explorer/releases/latest) | Portable bundles are not yet verified on Windows AArch64; use the all-in-one JAR if the portable builds do not start. |
| [macOS](#macos)                                 | [ServerListExplorer-all.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-all.jar)                                                                 | [ServerListExplorer.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer.jar)                                                                                                                                | Requires a locally installed Java runtime. Works on both Intel and Apple Silicon when launched through Java.          |
| [Linux](#linux)                                 | [ServerListExplorer-all.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-all.jar)                                                                 | [ServerListExplorer.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer.jar)                                                                                                                                | Requires a locally installed Java runtime.                                                                            |
| [All platforms (advanced)](#advanced-plain-jar) | [ServerListExplorer.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer.jar)                                                                         | None                                                                                                                                                                                                                                                          | Ships without third-party dependencies. Intended for advanced users who manage the classpath manually.                |

## Windows

### Portable builds (bundled JRE)

1. Download the [ServerListExplorer-minified_portable-<latest-version\>.zip](https://github.com/SpoilerRules/server-list-explorer/releases/latest). If you have issues with the minified version, switch to [ServerListExplorer_portable-<latest-version\>.zip](https://github.com/SpoilerRules/server-list-explorer/releases/latest).
2. Right-click the archive, select **Extract All...**, and choose a destination folder with write access.
3. Launch the application with the included `ServerListExplorer.exe`. 
4. Keep the extracted folder intact. The embedded JRE and resource files must remain in place for future launches.

**AArch64 note:** The portable builds are not yet confirmed on Windows AArch64. If it fails to start, try the non-minified portable archive or use the all-in-one JAR as described below.

### Using the all-in-one JAR

1. Make sure a Java 21 or newer runtime is installed (for example, [Temurin 21](https://adoptium.net/temurin/releases/?version=21)).
2. Download [ServerListExplorer-all.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-all.jar) and place it in a convenient folder.
3. Open a terminal and launch the application:

```powershell
java -jar ServerListExplorer-all.jar
```

## macOS

1. Install a Java 21 or newer runtime. The universal builds from [Temurin](https://adoptium.net/temurin/releases/?version=21) work on both Intel and Apple Silicon.
2. Download [ServerListExplorer-all.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-all.jar).
3. In Terminal, navigate to the download location and start the app:

```bash
java -jar ServerListExplorer-all.jar
```

4. On first launch, macOS Gatekeeper may block the app. Right-click the JAR, choose **Open**, and confirm the prompt to trust it.

## Linux

1. Ensure a Java 21 or newer runtime is available. Packages from your distribution or [Temurin](https://adoptium.net/temurin/releases/?version=21) are both suitable.
2. Download [ServerListExplorer-all.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer-all.jar).
3. Launch the application from a terminal:

```bash
java -jar ServerListExplorer-all.jar
```

## Advanced: Plain JAR with manual dependencies

The [ServerListExplorer.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer.jar) artifact omits bundled dependencies. Choose this build only if you need full control over the classpath.

1. Download [ServerListExplorer.jar](https://github.com/SpoilerRules/server-list-explorer/releases/latest/download/ServerListExplorer.jar).
2. Place `ServerListExplorer.jar` alongside the provided `lib` folder.
3. Launch with an explicit classpath.

## Troubleshooting

- **`java` command not found:** Reinstall a Java 21+ runtime and make sure it is ahead of older JVMs in your `PATH`.
- **Failed to launch JVM:** This usually occurs when the installed Java version is older than 21. In some cases, it can also result from a corrupted or incomplete Java installation. Verify your Java installation with `java -version` and ensure it is correctly configured. If the issue persists after updating Java,  [open an issue](https://github.com/SpoilerRules/server-list-explorer/issues/new/choose) with details about your environment.
