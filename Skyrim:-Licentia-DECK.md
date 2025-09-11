![Licentia Banner](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-Logo.png)

From the Author: [Licentia DECK](https://github.com/cacophony-wj/licentia_black/blob/main/README.md) _is the FIRST Wabbajack modlist designed to run NATIVELY on the Steam Deck as its primary platform. Solid 40 - 50 FPS is possible in all exteriors at the Deck's native resolution of 1280x800, unfortunately I have had to sacrifice a lot graphically (including ENB, SSS, and the complex lighting and weather mods), but the list still looks pretty good and all the Licentia gameplay goodness is here -- Vokriinator, CGO, TUDM, all that rot._

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

A _**HUGE**_ thank you to Cacophony for putting in the time and effort to create a version of their modlist specifically aimed at running well on the Steam Deck. It really does look and perform fantastically on the Deck's screen and form factor. Great work!

---


## Automated Configuration

While this guide contains the step by step process to get the modlist up and running, Licentia DECK has been tested against my automation script successfully.

If you wish to carry out the steps manually because you want to learn the process, or simply enjoy tinkering, then absolutely feel free to follow the below steps. Otherwise, you can find the Automation Script and instructions for use here - [Using the Omni-Guides Automation Script](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/wiki/Using-the-omni%E2%80%90guides.sh-Automation-Script).


---



## Instructions

**The following has been tested on Licentia DECK v0.2**

This guide only covers getting the Modlist running. It does not cover downloading the Modlist via Wabbajack, or how to copy the Modlist to your Steam Deck/Linux system. For now, the Licentia DECK .wabbajack file can be found [HERE](https://discordapp.com/channels/719714673431150627/874774200387248208/1187413411424911381) but it should be available soon as an Unofficial list via Wabbajack itself.

Once you have the list downloaded and installed on a Windows system, and then copied to your Linux/Steam Deck system, these steps will need to be carried out in Desktop mode, but once complete you will be able to launch the Modlist and play the game from Game Mode. I also assume that you launched Vanilla Skyrim at least once, and have set a user password on the Steam Deck.

The steps below may seem wordy and plentiful, but they can be carried out relatively quickly - I just wanted to give context and description to each step.

---

### Step 1 - Create the directory

Once Wabbajack has successfully completed the download and installation of the Modlist on your Windows system, create a new directory on the Steam Deck to house the required files - this can either be on the internal storage, or with the use of a specific launch parameter described below, can live on the SD Card. Open up Konsole terminal and run **only one** of the following, depending on where you want to store the Modlist:

Create Directory on **Internal Storage**:
```
mkdir -p /home/deck/Games/Skyrim/Licentia
```

OR

Create Directory on **SD Card**:
```
mkdir -p /run/media/mmcblk0p1/Games/Skyrim/Licentia
```

(Note: Valve plan to change the default mount point of SD Cards within SteamOS soon, I'll update this guide once that chance is in place)

Technically you can use any path or naming convention you like, but for simplicity of following this guide it may be best just to copy the paths I use. **I recommend not including any spaces in the Directory Name** - it does not play well with the Proton/MO2 combination even with the spaces being escaped, for whatever reason..

Copy the Modlist directory from Windows into this newly created directory. There are many ways to do this. I chose to enable ssh on my Deck, and then use rsync to transfer. There are too many options to discuss here, but it should be relatively easy to search for methods. I copied the Modlist Install directory contents from Windows to the newly created directory on the Deck: /home/deck/Games/Skyrim/Licentia/

Finally for this step, it's best to make sure that the newly copied files have sufficient permissions for your user. Run **only one** of the following for each action (owner and permissions), depending on where you want to store the Modlist:

Change the owner and permissions of the directory on **Internal Storage**:
```
sudo chown -R deck:deck /home/deck/Games/Skyrim/Licentia
```
```
sudo chmod -R 755 /home/deck/Games/Skyrim/Licentia
```

OR

Change the owner and permissions of the directory on **SD Card**:
```
sudo chown -R deck:deck /run/media/mmcblk0p1/Games/Skyrim/Licentia
```
```
sudo chmod -R 755 /run/media/mmcblk0p1/Games/Skyrim/Licentia
```

---


### Step 2 - Install Proton-GE (via ProtonUp-Qt)

The stable version of Proton provided by Steam tends to end up in some random crashes when running Licentia DECK. To increase stability, it is recommended to switch to Proton-GE. You can acquire this using an application from the Discover store called ProtonUp-Qt.

![IMAGE AddNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtonUpQTDiscoverSearch.png)

Once installed, run ProtonUp-Qt, ensure that Stem is selected at the top, and then click the "Add version" button:

![IMAGE AddNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtonUpQT-AddVersion.png)

Keep the defaults for Compatibility Tool and Version (Currently GE-Proton8-25 is the latest version), and click Install:

![IMAGE AddNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtonUpQT-InstallVersion.png)

Once complete, fully exit and restart Steam, so that ProtonGE will become an option later in the guide.

---

### Step 3 - Add ModOrganizer.exe as a Non-Steam Game

The next step is to add ModOrganizer.exe to Steam as a non-steam game. In Steam, click Games, then "Add a Non-Steam Game to My Library". The latest version of Steam should use the regular File Browser from your system, older versions of Steam had a built-in file browser.


![IMAGE AddNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-AddNonSteamGame.png)

Click Browse:

![IMAGE BrowseNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-BrowseNonSteamGame.png)

Browse to the path of your modlist. e.g. /home/deck/Games/Skyrim/Licentia, select ModOrganizer.exe, and click Open.

![IMAGE SearchNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-SearchNonSteamGame.png)

Ensure ModOrganizer.exe is present and ticked, and then click Add Selected Program.

![IMAGE AddMO2NonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-AddMO2NonSteamGame.png)

Once added, search for the new ModOrganizer.exe entry in your Steam Library and edit the properties of the new ModOrganizer.exe entry. You can give it a more sensible name - I used "Skyrim - Licentia":

![IMAGE PropertiesNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-PropertiesNonSteamGame.png)

Then in the Compatibility tab tick the box for 'Force the use of a specific Steam Play compatibility tool', then select the Proton version - I use Proton 8.0-4 which was the latest stable Proton version provided by Valve at time of writing.. IF you have crashing issues with some animations, it has been suggested that switching from Proton 8 from Valve to Proton-GE can help. Proton-GE can be acquired by using the ProtonUp-QT application available in the Discover store on deck. Some more information and steps can be found [here](https://www.rockpapershotgun.com/how-to-install-proton-ge-on-the-steam-deck).

![IMAGE ProtonNonSteamGame](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-ProtonNonSteamGame.png)

**IMPORTANT FOR SD CARD USERS** - You must add the following to the Launch Options for the ModOrganizer.exe Non-Steam game, otherwise the Proton environment won't have access to your SD Card contents:

```
STEAM_COMPAT_MOUNTS=/run/media/mmcblk0p1 %command%
```
Like so:

![IMAGE STEAM_COMPAT_MOUNTS](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-STEAM_COMPAT_MOUNTS.png)

---

### Step 4 - Install Protontricks

If you don't already have it installed, ProtonTricks can be installed via the Discover store as a flatpak:

![IMAGE ProtontricksSearch](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtontricksDiscover.png)

![IMAGE ProtontricksInstall](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtontricksDiscoverInstall.png)

To enable the use of protontricks via the command line, open a Konsole terminal and run the following command to add an alias:

```
echo "alias protontricks='flatpak run com.github.Matoking.protontricks'" >> ~/.bashrc
```

then close and reopen Konsole. We can now invoke protontricks from the command line. Next, we need to allow protontricks access to the filesystem location (adjust as needed if you used a different path):

```
sudo flatpak override com.github.Matoking.protontricks --filesystem=/home/deck/Games
```

That should be protontricks installed and ready to use later in the guide.


---

### Step 5 - Start and Configure ModOrganizer2

Click play on this new entry "Skyrim - Licentia" (or whatever you renamed it to) in Steam - Depending on the path on Windows that you copied the Modlist files from, you may see an error pop-up about your account lacking permission:


![IMAGE MO2DownloadsError](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-MO2DownloadsError.png)

To fix this, we just need to strip the now incorrect download directory from the ModOrganizer.ini file. in  Konsole terminal, run:

```
sed -i "/download_directory/c\download_directory =" /home/deck/Games/Skyrim/Licentia/ModOrganizer.ini
```

then re-run "Skyrim - Licentia" from Steam.

Another error box will appear, complaining that it "Cannot open instance 'Portable'. This is because we copied the Modlist directory (inclusive of the built-in MO2) from Windows, so the path has changed:

![IMAGE MO2PortableError](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-MO2PortableError.png)

To fix this, we need to point MO2 to our new location. Click OK, and then Browse. The path we are looking for is: 

```
Z:\home\deck\Games\Skyrim\Licentia\Stock Game
```

![IMAGE BrowseLocalBlur](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-BrowseLocalBlur.png)

If you installed vanilla Skyrim to an SD Card or a different Library location, then you will have to browse to that location, or the equivalent SD Card path in /run/media/mmcblk0p1, which will be mounted inside Proton as the E: Drive.

Click Open, and the splash screen for Licentia should hopefully now appear:

![IMAGE MO2Splash](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-MO2Splash.png)

You may also get a pop-up asking if you want to Register for handling nxm links, like so:


![IMAGE HandleNXMLinks](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-MO2RegisterNXMLinks.png)

I usually just hit "Yes" and move on with my life.

Getting close now. Next, we have to ensure that ModOrganizer2 is pointing to the correct location for the required executable. In MO2, click the little Arrow icon at the top, which will bring up the Modify Executables window:


![IMAGE MO2ExecutableCog](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-MO2ExecutablesCog.png)

For the SKSE executable, we need to point MO2 to the skse64_loader.exe file contained within the Stock Game folder. The path you need will be:

```
Z:\home\deck\Games\Skyrim\Licentia\Stock Game\skse64_loader.exe
```

![IMAGE MO2Executables](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-MO2Executables.png)

If you installed vanilla Skyrim to an SD Card, then you will have to replace with the above with the equivalent path in /run/media/mmcblk0p1.

---

### Step 6 - Install Required Wine Additions

There is an issue with missing NPC Voices - apparently this is an issue with Proton, so it may ultimately be resolved in time with a newer version of Proton without needing these steps. For now though, we need to install xact and xact_x64 to the Wine/Proton environment Steam created for our "Skyrim - Licentia" entry. Licentia also requires Microsoft Visual C++ Redistributable 2022 for some of it's mods. 

The easiest way to install what we need is to use ProtonTricks, which should be installed already from Step 3 earlier in this guide. 

Adding the required packages can be done via the ProtonTricks gui, but perhaps the easiest way is via command line. You can run the following one-liner to do it for you, or if you prefer, you can manually run the individual steps noted below (replace "Skyrim - Licentia" with the name of your Non-steam game entry, if you called it something else):

```
APPID=`protontricks -l | grep -i "Skyrim - Licentia" | awk {'print $NF'} | sed 's:^.\(.*\).$:\1:'` ; protontricks --no-bwrap $APPID xact xact_x64
```

Alternatively, **If you prefer to run this manually**, see an alternative step-by-step method in the **Additional Notes** section below.

---

### Step 7 - Install VCREDIST2022

Next up is the requirement of vcredist2022. Unfortunately this isn't available directly through protontricks as per xact, so we will have to install it semi-manually. The following one-liner should do everything you need (replace "Licentia" with the name of your Non-steam game entry, if you called it something else):

```
APPID=`protontricks -l | grep -i "Skyrim - Licentia" | awk {'print $NF'} | sed 's:^.\(.*\).$:\1:' | tail -1` ; wget https://aka.ms/vs/17/release/vc_redist.x64.exe -O '/home/deck/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/drive_c/vc_redist.x64.exe' ; protontricks --no-bwrap -c 'wine /home/deck/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/drive_c/vc_redist.x64.exe /Q' $APPID
```

---

### Step 8 - Set Resolution

Next, we should set the resolution so that the deck isn't doing more work than it needs to. There's no point in asking Skyrim to render at 1440p, and then have the game squeezed into an 800p screen on the deck. To do this in MO2, filter for the entry for "SSE Display Tweaks", and double-click it:

![IMAGE IniEditor](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-SSEDisplayTweaks.png)

Switch to the INI Tab, highlight the INI File on the left, and then scroll down until you see the line that reads "#Resolution=1920x1080". Remove the # at the start of the line, and then set the resolution to be 1280x800:

![IMAGE SetResolution](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-SetResolution.png)

Finally, click the Close button and select "Yes" to save the changes.

---

### Step 9 - Install and Configure CryoUtilities

Increase Steam Deck Swap Space, Swappiness and adjust Steam Deck VRAM

Normally this step is optional, but for Licentia DECK it is particularly important for stability and performance to use CryoUtilities to increase the swap space available to the deck. The steps to install and configure CryoUtilities are outside the scope of this guide, but there is plenty of information available elsewhere on how to do it - [CryoByte33](https://github.com/CryoByte33/steam-deck-utilities) has an excellent set of utilities available on github that can take care of this, and more!

Personally I have increased the VRAM in the deck bios to 4GB (see [here](https://www.youtube.com/watch?v=od9_a1QQQns&t=1377s) for details), 16GB Swap space, and a Swappiness of 1 - the recommended settings when you run Cryobyte33's Steam Deck Utilities. In fact, the [full video](https://www.youtube.com/watch?v=od9_a1QQQns) of Cryobyte33 explaining what this all means, is definitely worth a watch!

### Conclusion

At last!

If you've read this far, then well done! I'd very much appreciate a Star for this guide, just to show if I'm on the right track. I'm also open to any feedback, positive or negative.

With NPC Voices fixed, and vcredist2022 installed, we should now be ready! Click the Run button in Mod Organizer, and wait.... 

![IMAGE Licentia-MO2Play.png](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-MO2Play.png)

This takes quite a bit of time to start. Once it had loaded though, performance was as expected in the menus.

**Please adhere to any guidelines or recommendations given by the modlist when starting a new game. Things like waiting for ALL MCM messages in the top left of the screen to stop loading when you first start a new game or load in.**

On Steam Deck, I limit FPS and Refresh rate to 45, and it does a pretty good job of maintaining that. If you want absolutely no fluctuations at all, you'd likely have to lock to 40fps, but I find sticking it at 45Hz/FPS, and then turning off the FPS counter lets me just get on with the game, feeling fluid enough that I don't think about the FPS any more.

As an addition to the disclaimer at the top of this guide, I have no visibility of longer term stability, so save often, and maybe even make backups of your save-games, just in case ;)

If you need help with any of the above, or better yet have another fix, tweak or workaround to help get these Modlists running on Linux, then please do stop by the #unofficial-linux-help channel on the Wabbajack Discord, I should be around so just @ me (@omni) on there!

Enjoy!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

![IMAGE LicentiaMenu](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/Licentia/Licentia-Menu.png)




---



## Additional Notes


### Install VCREDIST2022 manually

If you prefer to install vcredist manually instead of using my one-liner, you can follow these steps. Unfortunately this isn't available directly through protontricks as per xact, so we will have to install it semi-manually. The following one-liner should do everything you need (replace "Skyrim - Licentia" with the name of your Non-steam game entry, if you called it something else):

```
APPID=`protontricks -l | grep -i "Skyrim - Licentia" | awk {'print $NF'} | sed 's:^.\(.*\).$:\1:' | tail -1` ; wget https://aka.ms/vs/17/release/vc_redist.x64.exe -O '/home/deck/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/drive_c/vc_redist.x64.exe' ; protontricks --no-bwrap -c 'wine /home/deck/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/drive_c/vc_redist.x64.exe' $APPID
```

![IMAGE AdditionalVCRedistStart](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-VCRedistInstallStart.png)

Check the box to agree, and then click install. It should complete quickly.

![IMAGE AdditionalComplate](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-VCRedistInstallComplete.png)

Alternatively, **If you prefer to run this manually, step-by-step**, you can do the following. Firstly, we need to download the vc_redist.x64.exe installer inside the Proton prefix. Run the following command, replacing my Game ID (3595949753) with your own which you can get by running protontricks -l in Konsole:

```
wget https://aka.ms/vs/17/release/vc_redist.x64.exe -O /home/deck/.local/share/Steam/steamapps/compatdata/3595949753/pfx/drive_c/vc_redist.x64.exe
```

Then we can enter the shell of our Proton environment:

```
protontricks --no-bwrap 3595949753 shell
```

If successful, it should display a little C: prompt in your terminal window. Your terminal may misbehave after running the wine command - you can regain control by typing 'reset', even if you can't see the characters as you type.

Finally, run the installer:

```
wine vc_redist.x64.exe
```

![IMAGE AdditionalVCRedistStart](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-WineShell.png)

![IMAGE AdditionalVCRedistStart](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-VCRedistInstallStart.png)

Check the box to agree, and then click install. It should complete quickly.

![IMAGE AdditionalComplate](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-VCRedistInstallComplete.png)

When running wine commands in Konsole, it usually mangles the terminal a bit - text you type wont be shown (though it technically is still being printed in the terminal) - to get out of that state, either close and reopen Konsole, or just type 'reset' and hit enter, even if you can't see the characters.

### Install wine requirements manually (xact, xact_x64)

first find the AppID of the Non-Steam Game we added for mo-redirect.exe. In a terminal run:

```
protontricks -l | grep -i "Skyrim - Licentia"
```

Replace "Skyrim - Licentia" if you have renamed the Non-Steam Game added earlier. The output should look something like below, though your AppID will differ from mine:

```
Non-Steam shortcut: Skyrim - Licentia (3595949753)
```

With the AppID now known, install the required xact and xact_x64 packages into this Proton environment (use your own AppID from the command above):

```
protontricks --no-bwrap 3595949753 xact xact_x64
```

This may take a little time to complete, but just let it run the course. Your terminal may misbehave after running the protontricks/wine command - you can regain control by typing 'reset', even if you can't see the characters as you type.
