# Keltios Launcher

Keltios Launcher is a small Windows launcher for **Keltios**, a private Minecraft: Java Edition adventure server currently in development. It installs the modpack the server needs, keeps it up to date and starts the game.

## What it does

- Installs Fabric and the mods required by the server in a separate folder, without touching the player's other Minecraft profiles
- Downloads third-party mods from Modrinth and checks every file (SHA-1)
- Updates the server's own client mod
- Adds the Keltios server to the player's server list

## Account and game ownership

A Microsoft account that owns Minecraft: Java Edition is **required**. There is no offline mode and no way to skip sign-in or the ownership check.

The current version starts the game through the official Minecraft Launcher, which handles sign-in. The next version is planned to offer Microsoft sign-in directly:

- sign-in takes place on Microsoft's own page, and the launcher never sees the password
- game ownership is checked before the game can start
- tokens stay on the player's computer and are only sent to Microsoft, Xbox and Minecraft services

## Status

In development. The server is not open to the public yet; access is limited to a few testers.

## En français

Le launcher installe et met à jour les mods du serveur Keltios. Il faut un compte Microsoft qui possède Minecraft Java. Le serveur est encore en développement et réservé à quelques testeurs.

---

Keltios Launcher is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
