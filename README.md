<p align="center">
  <img src="images/logo.png" width="96" alt="Vanta Client logo">
</p>

<h1 align="center">Vanta Client</h1>

<p align="center">
  A clean, free Minecraft: Java Edition launcher for Windows, with a built-in HUD editor.<br>
  Non-commercial · official Microsoft sign-in only · no offline mode
</p>

<p align="center">
  <img src="images/launcher-home.png" width="820" alt="Vanta Client home screen">
</p>

## What it is

Vanta Client is a desktop launcher for **Minecraft: Java Edition** (Windows 10/11), plus a small Fabric mod that adds an in-game menu and HUD editor. It is a personal, non-commercial project used by its developer and a few friends.

It is not affiliated with or endorsed by Mojang Studios or Microsoft.

## Features

- **Instances**: vanilla, Fabric, Forge and NeoForge, for any version. Game files come from Mojang's official servers, loaders from their official metadata, and downloads are checked against their SHA-1 hashes.
- **Modrinth browser**: search the whole Modrinth catalogue, install mods with their dependencies, and import `.mrpack` modpacks. Mods for other loaders or versions are refused.
- **In-game client** (Fabric 1.21.11 and 26.3): Right Shift opens the Vanta menu and a drag-and-drop HUD editor with 21 modules (FPS, coordinates, keystrokes, armour and more).
- **Screenshots**: a gallery for every instance.
- **Skins**: a 3D preview, saved skin presets, and applying a skin to your own account through Mojang's skin API.
- **Performance profiles** and an optional Wi-Fi helper that pauses Windows background Wi-Fi scans while the game runs.

| Mod browser | HUD editor |
|---|---|
| <img src="images/mod-browser.png" alt="Mod browser"> | <img src="images/hud-editor.png" alt="HUD editor"> |
| **Skins** | **In-game wardrobe** |
| <img src="images/skins.png" alt="Skins page"> | <img src="images/wardrobe.png" alt="Wardrobe"> |

## Sign-in and account security

<img src="images/sign-in.png" width="560" align="right" alt="Sign-in dialog">

Vanta signs in **only** with Microsoft's official OAuth 2.0 flow:

1. **Microsoft account**: the authorization-code flow with PKCE, in Microsoft's own sign-in page (`login.live.com`). The device-code flow is a fallback. Vanta never sees or stores a password.
2. **Xbox Live and XSTS**: the standard user and XSTS tokens.
3. **Minecraft**: `login_with_xbox`. Vanta then checks the **game licence** with `/entitlements/mcstore` and reads `/minecraft/profile`. Accounts that do not own Minecraft: Java Edition cannot play.

Security:

- Tokens are encrypted with Windows DPAPI (`safeStorage`) and kept on the user's PC only. Nothing is sent to any server other than Microsoft's and Mojang's.
- There is no offline or "cracked" mode, and no way to skip the authentication, ownership or licence checks.
- Vanta has no telemetry, and crash logs stay on the user's PC.
- Modpack imports are checked for path traversal and only download from allowed hosts.

## Minecraft services APIs used

| API | Why |
|---|---|
| `api.minecraftservices.com/authentication/login_with_xbox` | Get the Minecraft access token used to launch the game |
| `api.minecraftservices.com/entitlements/mcstore` | Check that the account owns Minecraft: Java Edition |
| `api.minecraftservices.com/minecraft/profile` | Username, UUID, skins and capes |
| `api.minecraftservices.com/minecraft/profile/skins` and `/capes/active` | Let users change their own skin and pick an owned cape |

## Status

Version 0.1.0, in active development. Every loader is tested by booting it to the title screen: vanilla 1.21.11, Fabric 1.21.11 and 26.3, NeoForge 1.21.1 and Forge 1.20.1. Signing in will work once the Azure application is approved for the Minecraft services APIs.

## Legal

*Minecraft* is a trademark of Mojang Studios. Vanta Client is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft. It follows the [Minecraft EULA and Usage Guidelines](https://aka.ms/mcusageguidelines).
