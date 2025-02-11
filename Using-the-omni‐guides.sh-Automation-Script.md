![Omni-guides Banner](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/WabbajackModlistsBanner2.png)

DISCLAIMER - I am not affiliated with the Wabbajack group in any way, just a gamer trying to help other gamers. You may be able to get assistance with this guide from the #unofficial-linux-help channel of the main [Official Wabbajack Discord](https://discord.gg/wabbajack), but it may be best to @ me on Discord (@omni). Due to this being an unofficial guide, assistance on this from Wabbajack support directly, or the Modlist developers, is highly unlikely.

## Introduction

Although the script is still in an alpha state, I've done my best to try and capture as many eventualities as I can - but there will always be some that slip through the net. Some Linux distro's keep things in different locations, have slight variations on command syntax, and so on, but I've done what I can to allow this to be as compatible as possible. I have mostly tested this on my Nobara (Fedora) system and Steam Deck, though technically it should work on any distro, keeping in mind the above potential for variations.

Only Skyrim Special Edition and Fallout 4 are supported at this time - the older games are much harder to get running at the best of times, and would be even harder to automate, but who knows in future.. I've tested and had success with the following Modlists (except where denoted, other users have reported success), but my aim is to make the script work with any Modlist.

| Skyrim  | Fallout 4 |
| ------------- | ------------- |
|  Tuxborn  |  Welcome to Paradise  |
|  Anvil  |  Life in the Ruins  |
|  Licentia DECK  |  Fusion  |
|  Eldryn  |  Anomaly  |
|  Keizaal  |  Wasteland of Depravity*  |
|  Living Skyrim 4 (GE) |  Masterstroke*  |
|  Nordic Souls  |  |
|  Legends of the Frost  |  |
|  The Phoenix Flavour  |  |
|  Lost Legacy (GE) |  |
|  Morning Star  |  |
|  Fahluaan  |  |
|  Winds of the North  |  |
|  Elysium*  |  |
|  Deckborn*  |  |

*Reported success by other users.

Entries noted with **(GE)** require Proton GE (latest version is fine) to be used. This is due to the requirement of dotnet4 being installed in the prefix for .Net Script Framework to work correctly.

**PLEASE NOTE:** The Anvil modlist was used as an example in the below steps, _you should use the name of the modlist you are trying to install instead_.

For best results, the script expects a newly installed and unchanged modlist directory from Wabbajack, and a newly created but untouched Non-Steam Game Entry in steam, as per the steps below. I'm aiming so that it doesn't matter the path to your modlist, but it's hard to capture all possibilities, so I'd recommend storing the Modlist Install directory in, for example, /home/USER/Games/Skyrim/Anvil, and calling the Steam Entry (e.g) "Skyrim - Anvil", "Skyrim - Lost Legacy", "Skyrim - Living Skyrim 4", and so on.

For a list of what the Automation Script does and doesn't do, please see the [Additional Notes](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/wiki/_new#additional-notes) at the end of this page.

Please do let me know if all or part of the script doesn't work on your platform and I'll try to expand the compatibility - this will help us all.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---

## Steps Required *BEFORE* you run the script

While the script can handle most of the process, there are a couple of things it cannot do; Copying the Modlist Directory from Windows to Linux, Creating the Non-Steam Game entry in Steam, and setting the Name and Proton version of that entry. You will have to create those yourself first. 

The script also assumes that you have *sudo* access for your user. There are only a couple of items the script performs that requires sudo, but you should have sudo access set up prior to running (most modern distro's have this set up by default anyway, but on Steam Deck, you will have to have set a password for the deck user.)

I will use Anvil as an example Modlist for this guide.

** IMPORTANT **: _Once you have added the Non-Steam Game entry, click Play on it in Steam at least once, even if it fails or gives an error. This is required to register the Game Entry so that Protontricks can manage it._

---

### Step 1 - Create the directory

Once Wabbajack has successfully completed the download and installation of the Modlist on your Windows system, create a new directory on the Steam Deck to house the required files - this can either be on the internal storage, or with the use of a specific launch parameter described below, can live on the SD Card. Open up Konsole terminal and run **only one** of the following, depending on where you want to store the Modlist:

Create Directory on **Internal Storage**:
```
mkdir -p /home/deck/Games/Skyrim/Anvil
```

OR

Create Directory on **SD Card**:
```
mkdir -p /run/media/mmcblk0p1/Games/Skyrim/Anvil
```

(Note: Valve plan to change the default mount point of SD Cards within SteamOS soon, I'll update this guide once that chance is in place)

Technically you can use any path or naming convention you like, but for simplicity of following this guide it may be best just to copy the paths I use. **I recommend not including any spaces in the Directory Name** - it does not play well with the Proton/MO2 combination even with the spaces being escaped, for whatever reason..

Copy the Modlist directory from Windows into this newly created directory. There are many ways to do this. I chose to enable ssh on my Deck, and then use rsync to transfer. There are too many options to discuss here, but it should be relatively easy to search for methods. I copied the Modlist Install directory contents from Windows to the newly created directory on the Deck: /home/deck/Games/Skyrim/Anvil/

---

### Step 2 - Add ModOrganizer.exe as a Non-Steam Game

The next step is to add ModOrganizer.exe to Steam as a non-steam game. In Steam, click Games, then "Add a Non-Steam Game to My Library":

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/shared/Shared-AddNonSteamGame.png" width="400">

Click Browse:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/shared/Shared-BrowseNonSteamGame.png" width="400">

Browse to the path of your Modlist. e.g. /home/deck/Games/Skyrim/Anvil, select ModOrganizer.exe, and click Open.

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/Anvil/Anvil-AddMO2NonSteamGame.png" width="400">

Ensure ModOrganizer.exe is present and ticked, and then click Add Selected Program.

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/Anvil/Anvil-AddSelectedNonSteamGame.png" width="400">

Once added, edit the properties of the new ModOrganizer.exe entry. The script expects the Shortcut Name to contain either "Skyrim" for Skyrim modlists, or "Fallout" for Fallout based modlists - for example "Skyrim - Anvil" or "Fallout - Life in the Ruins". This is because not limiting the search for game entries the script will find to only Skyrim or Fallout, would mean listing literally all games you have installed.

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/Anvil/Anvil-PropertiesNonSteamGame.png" width="400">

Then in the Compatibility tab tick the box for 'Force the use of a specific Steam Play compatibility tool', then select the Proton version - Personally I now use Proton Experimental which has recently been updated by Valve to be based on Proton 9, and is actually slightly newer than the Proton 9 (Beta) option. This has some very useful fixes for Wabbajack Modlists and Bethesda game mods in general. The script will automatically handle any additional tasks required if you do still need to select Proton 8 for whatever reason. 

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/omni-guides.sh/Omni-Guides-sh_proton9.png" width="400">

**IMPORTANT FOR SD CARD USERS** - You must add the following to the Launch Options for the ModOrganizer.exe Non-Steam game, otherwise the Proton environment won't have access to your SD Card contents:

```
STEAM_COMPAT_MOUNTS=/run/media/mmcblk0p1 %command%
```
Like so:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/shared/Shared-STEAM_COMPAT_MOUNTS.png" width="400">


******IMPORTANT**:**** _As a reminder - Once you have added the Non-Steam Game entry, click Play on it in Steam at least once, even if it fails or gives an error. This is required to register the Game Entry so that Protontricks can manage it._

---

### Step 3 - Running the Script

You can run the script directly from GitHub - this will ensure you are using the most up to date version. Run the following command in a terminal/konsole:

```
bash <(curl -s https://raw.githubusercontent.com/Omni-guides/Wabbajack-Modlist-Linux/main/binaries/omni-guides.sh)
```

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/omni-guides.sh/Omni-Guides-sh_RunScript.png" width="600">

A banner and a short note will be displayed, and a request to press any key to continue:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/omni-guides.sh/Omni-Guides-sh_BannerContinue.png" width="600">

The script will then attempt to detect all the Wabbajack Modlists you have installed and added to Steam. Press the corresponding number for the Modlist you with to configure:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/omni-guides.sh/Omni-Guides-sh_SelectModlist.png" width="600">

You will be asked to confirm you want to continue, and the script will move on to detecting the Modlist Install directory - if multiple possibilities are found, you'll be asked to select the right one. If nothing can be found automatically, you'll be asked to manually input the path to the Modlist directory.

You will be prompted for your *sudo* password so that protontricks permissions can be set correctly, and the script will continue through more automated tasks:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/omni-guides.sh/Omni-Guides-sh_SudoPassword.png" width="600">

Lastly, you will be asked if you want to set the resolution. This is optional but I'm trying to reduce the manual steps as much as I can. If you're running this on a Steam Deck, it will assume the desired resolution is 1280x800 (If you are going to be playing while docked, you will have to manually alter the resolution via MO2 for skyrimprefs.ini/fallou4prefs and SSEDisplayTweaks). If you are not running this script on a Steam Deck, you will be asked to input your desired resolution, in the format 1920x1080. 

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/omni-guides.sh/Omni-Guides-sh_SetResolution.png" width="600">

---

### Post-script tasks

And that's it! You should now be able to click Play on the Modlist entry in Steam. MO2 should start and now be pre-configured correctly - as much as I can, anyway. You may still have to/want to disable any features or mods you don't want or aren't compatible - things such as ENB. For the most part, any Modlist-specific steps will still be listed in my manual guide for that Modlist, but I will also soon be attempting to add Modlist-specific steps to the automation script, where required.

**PLEASE NOTE** - I have also seen a number of Modlists hang on first launch - either before displaying the Main Menu options (New Game etc), or after clicking New Game. This only seems to happen the first time, and is fine every subsequent time - I believe at this time that it is related to Shader Cache building, but I haven't been able to pin it down or resolve it. There are also some odd cases when on first launch, some mods may fail to load - again this is usually only for the first launch, but there have been times when a restart of Steam has been required (or just a reboot of the deck) - I haven't been able to find out why.. at least it is only a minor annoyance and subsequent launches are fine.

This is not unique to this automation script, and is a minor annoyance more than anything.

---

### Conclusion

As an addition to the disclaimer at the top of this guide, I have no visibility of longer term stability, so save often, and maybe even make backups of your save-games, just in case ;)

If you need help with any of the above, or better yet have another fix, tweak or workaround to help get these Modlists running on Linux, then please do stop by the #unofficial-linux-help channel on the Wabbajack Discord, I should be around so just @ me (@omni) on there!

Enjoy!

---

### Additional Notes

What this script *does not* do:

```
* Create the Modlist directory on Linux and copy the Modlist from Windows.
* Install Protontricks without flatpak - This is far too platform specific. The script will ask the user if they want to install the flatpak version of protontricks, but if not, it's down to the user to source and install.
* Disabling any mods - such as ENB or mods that don't work via Proton - not sure if there's any way to influence the enabled mods in MO2 without doing so through the graphical application.
```

What this script *does* do: 

```
* Detect installed Modlists and ask the user to select the Modlist to configure.
* Detect if running on a Steam Deck.
* Detect protontricks and install via flatpak if not found.
* Detect which game the Modlist is for (or asks if unsure).
* Detect the Steam Library Location (or asks if unsure).
* Handle locations on disk or SDCard (for Steam Deck).
* Detects the modlist directory location (or asks if unsure).
* Set protontricks permissions appropriately.
* Enables the visibility of (.)dotfiles in the proton prefix
* Installs the required Wine components via protontricks
* Checks the MO2 version for compatibility.
* If MO2 2.5 and Proton 8 are detected, offer the option to automatically downgrade to MO2 2.4.
* Chown/Chmod the Modlist directory.
* Backup ModOrganizer.ini prior to making changes.
* Handle the download_directory entry in ModOrganizer.ini.
* Detect and replace the gamePath entry in ModOrganizer.ini appropriately.
* Detect and replace the workingDirectory paths in ModOrganizer.ini appropriately.
* Edit the Resolution based on user entry.
* Any smaller additional tasks for compatibility.
```

---

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

![IMAGE GAMEMenu](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/Anvil/)







