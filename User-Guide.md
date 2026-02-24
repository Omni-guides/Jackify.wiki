<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/readme/Jackify_Github_Banner.png" alt="Jackify Banner">

<div align="center">

[Wiki](https://github.com/Omni-guides/Jackify/wiki) | [Nexus](https://www.nexusmods.com/site/mods/1427) | [Download](https://www.nexusmods.com/site/mods/1427?tab=files) | [Wabbajack Discord](https://discord.gg/wabbajack) | [Jackify Issues](https://github.com/Omni-guides/Jackify/issues) | [Ko-fi](https://ko-fi.com/omni1)

</div>

---

# Jackify - User Guide

> **New to Jackify?** Read our [[Home|Introduction]] to understand what Jackify is and why it exists.

Jackify automates the installation, configuration, and Steam integration of Wabbajack modlists on Linux and Steam Deck. Use the guides below for your scenario.

**IMPORTANT:** Most modlists are not officially supported on Linux. Do not contact the modlist author for support unless they explicitly support Linux. For Linux-specific help, use the #unofficial-linux-help channel on the [Wabbajack Discord](https://discord.gg/wabbajack).

---

## Installation Guides

| Guide | When to use |
|---|---|
| [[Installing a Modlist with Jackify]] | You have **Nexus Premium** — fully automated, recommended |
| [[Installing a Modlist with Wabbajack]] | You **don't have Nexus Premium** — uses Wabbajack under Proton |

> [!NOTE]
> Native non-Premium support is coming to Jackify in a future release — automated downloads without Nexus Premium, no Wabbajack required. A [3-day free trial](https://www.nexusmods.com/users/myaccount?tab=subscriptions) is available if you want to use the fully automated route in the meantime.

## Configuration Guides

| Guide | When to use |
|---|---|
| [[Configure New Modlist]] | Modlist installed by another method, needs Steam integration |
| [[Configure Existing Modlist]] | Modlist already in Steam, needs reconfiguring |

## Additional Tools

| Guide | When to use |
|---|---|
| [[Installing Additional Tools]] | Installing GE-Proton, Protontricks |

---

## Launching Jackify 
- See the Install guide for more detailed guidance.

**GUI mode** (default — double-click the AppImage, or run):
```bash
./Jackify.AppImage
```

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/Jackify/jackify-main-window.png" width="800">

*Screenshot: Jackify main window*

**CLI mode** (text-based interface, same functionality):
```bash
./Jackify.AppImage --cli
```

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/UserGuide/JackifyCLI_MainMenu.png" alt="CLI Main Menu" width="800">

---

## Settings

The GUI Settings menu allows you to configure:

- **Resource Limits**: Threads available for downloads and installation
- **Debug Mode**: Enable detailed logging for support purposes
- **Nexus API Key**: Set or clear the stored API key
- **Default Directories**: Pre-fill install and download paths for future installs

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/UserGuide/JackifyGUI_SettingsMenu.png" alt="GUI Settings Menu" width="600">

---

## Getting Help

**Logs**: Jackify writes logs to `~/Jackify/logs/` — check these first when something goes wrong.

**Community**: [#unofficial-linux-help](https://discord.gg/wabbajack) on the Wabbajack Discord.

**Bugs and feature requests**: [GitHub Issues](https://github.com/Omni-guides/Jackify/issues).
