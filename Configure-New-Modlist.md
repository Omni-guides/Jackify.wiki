<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/readme/Jackify_Github_Banner.png" alt="Jackify Banner">

<div align="center">

[Wiki](https://github.com/Omni-guides/Jackify/wiki) | [Nexus](https://www.nexusmods.com/site/mods/1427) | [Download](https://www.nexusmods.com/site/mods/1427?tab=files) | [Wabbajack Discord](https://discord.gg/wabbajack) | [Jackify Issues](https://github.com/Omni-guides/Jackify/issues) | [Ko-fi](https://ko-fi.com/omni1)

</div>

---

# Configure New Modlist (Post-Download)

> [!NOTE]
> This guide uses **Tuxborn** (a Skyrim Special Edition modlist) as a worked example throughout. The steps are identical for any Wabbajack modlist — substitute your modlist name and game wherever Tuxborn and Skyrim appear.

Use this workflow if you have a modlist that was installed with another method (such as Wabbajack on Windows, or following older guides) and want to integrate it properly with Steam on Linux. See [[Installing a Modlist with Jackify]] for the full end-to-end guide if you are starting from scratch (or [[Installing a Modlist with Wabbajack]] if you do not have Nexus Premium).

This workflow will:
- Create a proper Steam shortcut
- Configure Proton settings
- Set up launch options
- Install any missing compatibility components

---

## Step 1: Open Configure New Modlist

From the Jackify main menu, select **Modlist Tasks**, then **Configure New Modlist (Post-Download)**.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/Wabbajack/jackify-modlist-tasks-configure.png" alt="Modlist Tasks menu — Configure New Modlist highlighted" width="800">

*Modlist Tasks menu — select Configure New Modlist (Post-Download)*

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/ConfigureNew/jackify-configure-new-blank.png" alt="Configure New Modlist - Initial" width="800">

*The configuration screen for bringing an existing modlist installation into Steam*

---

## Step 2: Locate Your ModOrganizer.exe

Browse to your existing `ModOrganizer.exe` file. This tells Jackify where your modlist is installed.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/ConfigureNew/jackify-configure-new-browse-mo2.png" alt="Configure New Modlist - Browse to MO2" width="800">

*Browse to locate your ModOrganizer.exe — Jackify will analyse the installation and configure Steam integration automatically*

Jackify analyses:
- Game type and version
- Required compatibility components
- Steam integration requirements

---

## Step 3: Set Name and Resolution

Enter a name for the modlist and select your display resolution.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/ConfigureNew/jackify-configure-new-filled.png" alt="Configure New Modlist - Completed" width="800">

*Name, path and resolution filled in — ready to start configuration*

---

## Step 4: Start Configuration

Click **Start Configuration**. Jackify will:

- Create a Steam shortcut
- Configure Proton settings
- Set up launch options
- Install any missing compatibility components

Once complete, open Steam and click Play to launch Mod Organizer 2, then run the game from there.

---

*Back to [[User Guide]] | See also: [[Configure Existing Modlist]]*
