<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/readme/Jackify_Github_Banner.png" alt="Jackify Banner">

<div align="center">

[Nexus](https://www.nexusmods.com/site/mods/1427) | [Download](https://www.nexusmods.com/site/mods/1427?tab=files) | [Wabbajack Discord](https://discord.gg/wabbajack) | [Jackify Issues](https://github.com/Omni-guides/Jackify/issues) | [Ko-fi](https://ko-fi.com/omni1)

</div>

---

# Jackify

Jackify is a Linux application for installing and configuring Wabbajack modlists on Linux and Steam Deck. It automates the entire process — downloading, installing, Steam shortcut creation, Proton prefix setup, and post-install configuration — through both a GUI and a full-featured CLI.

> [!IMPORTANT]
> Most modlists are not officially supported on Linux. A successful installation does not guarantee the modlist will work on your system. For Linux-specific help, use [#unofficial-linux-help](https://discord.gg/wabbajack) on the Wabbajack Discord — do not contact the modlist author unless they explicitly support Linux.

---

## Getting Started

| Guide | When to use |
|---|---|
| [[Installing a Modlist with Jackify]] | You have **Nexus Premium** — fully automated, recommended |
| [[Installing a Modlist with Wabbajack]] | You **don't have Nexus Premium** — uses Wabbajack under Proton |
| [[Installing Additional Tools]] | Installing Protontricks and GE-Proton before you begin |

---

## Other Guides

| Guide | When to use |
|---|---|
| [[User Guide]] | Full guide to Jackify's features and workflows |
| [[Configure New Modlist]] | Modlist already downloaded, needs Steam integration |
| [[Configure Existing Modlist]] | Modlist already in Steam, needs reconfiguring |

---

## Requirements

- Linux system (Steam Deck, Ubuntu, Fedora/Nobara, Arch, etc.)
- Steam installed and configured
- **Protontricks** — see [[Installing Additional Tools]]
- **GE-Proton 10-14** — highly recommended, required for ENB compatibility — see [[Installing Additional Tools]]
- **Nexus Mods Premium** (required for automated downloads — non-premium support coming in a future release)
- **FUSE** (pre-installed on most distributions)
- **Ubuntu/Debian-based distros only** (Ubuntu, Kubuntu, Linux Mint, Pop!_OS, Zorin OS, elementary OS, and others): `sudo apt install libxcb-cursor-dev`

---

## Legacy Guides

The original bash scripts and manual installation guides are preserved in the [[Legacy Wiki Home]] for those who prefer them or need a fallback.

---

*For bugs and feature requests, use [GitHub Issues](https://github.com/Omni-guides/Jackify/issues).*
