<p align="center">
<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls_Banner.png" width="800">
</p>

[Nordic Souls](https://www.fgsmodlists.com/docs/living-skyrim/) _is a comprehensive visual and gameplay overhaul for Skyrim SE/AE designed to "freshen up" and streamline the game while staying true to Skyrim's Nordic theme. It provides a perfect balance between a lot of lore-friendly content in the form of new quests and loot, a complete SimonRim gameplay overhaul, and beautiful yet performance-friendly visuals._

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)


---


WARNING - There is currently an issue running v2.3.4.1 of Nordic Souls that can result in a full game hang just before the main menu options appear. This does not happen for everyone and I'm doing my best to narrow down the cause and workaround. If you suffer from this, then the best I can offer at the moment is to delete the entry in Steam for Nordic Souls and re-create it.

Because it's a hang rather than a crash, it's far harder to pinpoint the cause, but I'll do what I can.


---


## Automated Configuration

While this guide contains the step by step process to get the modlist up and running, Nordic Souls has been tested against my automation script successfully.

If you wish to carry out the steps manually because you want to learn the process, or simply enjoy tinkering, then absolutely feel free to follow the below steps. Otherwise, you can find the Automation Script and instructions for use here - [Using the Omni-Guides Automation Script](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/wiki/Using-the-omni%E2%80%90guides.sh-Automation-Script).


---


## Instructions

**The following has been tested with Nordic Souls v2.3.3**

Nordic Souls is too heavy for the Steam Deck. Without heavy modification to the modlist to reduce the requirements, I consider this list a PC-Only modlist.

This guide only covers getting the Modlist running. It does not cover downloading the Modlist via Wabbajack, or how to copy the Modlist to your Linux system. Once you have the list downloaded and installed on a Windows system, and then copied to your Linux system, follow the steps below to get things up and running.

The steps below may seem wordy and plentiful, but they can be carried out relatively quickly - I just wanted to give context and description to each step.


---


### Step 1 - Create the directory

Once Wabbajack has successfully completed the download and installation of the Modlist on your Windows system, create a new directory on Linux to house the required files. Open up a terminal/Konsole and run the equivalent of the following command. You will have to replace 'omni' with the name of your Linux user:

Create Directory:
```
mkdir -p /home/omni/Games/Skyrim/NordicSouls
```

Technically you can use any path or naming convention you like, but for simplicity of following this guide it may be best just to copy the paths I use. **I recommend not including any spaces in the Directory Name** - it does not play well with the Proton/MO2 combination even with the spaces being escaped, for whatever reason..

Copy the Modlist Install directory from Windows into this newly created directory. There are many ways to do this. I chose to enable ssh on my Linux system, and then use rsync to transfer. There are too many options to discuss here, but it should be relatively easy to search for methods. I copied the Modlist Install directory contents from Windows to the newly created directory on the Linux filesystem, /home/omni/Games/Skyrim/NordicSouls/

Finally for this step, it's best to make sure that the newly copied files have sufficient permissions for your user.

Change the owner and permissions of the directory :
```
sudo chown -R omni:omni /home/omni/Games/Skyrim/NordicSouls
```
```
sudo chmod -R 755 /home/omni/Games/Skyrim/NordicSouls
```


---


### Step 2 - Add ModOrganizer.exe as a Non-Steam Game

The next step is to add ModOrganizer.exe to Steam as a non-steam game. In Steam, click Games, then "Add a Non-Steam Game to My Library":

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-AddNonSteamGame.png" width="600">

Click Browse:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-BrowseNonSteamGame.png" width="600">

Browse to the path of your modlist. e.g. /home/omni/Games/Skyrim/NordicSouls, select ModOrganizer.exe, and click Open.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-AddMO2NonSteamGame.png" width="600">

Ensure ModOrganizer.exe is present and ticked, and then click Add Selected Program.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-AddSelectedNonSteamGame.png" width="600">

Once added, edit the properties of the new ModOrganizer.exe entry. You can give it a more sensible name - I used "Skyrim - Nordic Souls":

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-PropertiesNonSteamGame.png" width="600">

Then in the Compatibility tab tick the box for 'Force the use of a specific Steam Play compatibility tool', then select the Proton version - It's important to pick Proton Experimental here so that it uses Proton 9. If for whatever reason Proton Experimental is still utilising Proton 8 for you, you should also have an entry for Proton 9 (Beta) that  you can select.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-ProtonNonSteamGame.png" width="600">


---


### Step 3 - Install Protontricks


If you don't already have it installed, ProtonTricks can be installed via the Discover store as a flatpak, and is likely also available from your distribution's package manager. Personally I use the version from flatpak/Discover Store:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtontricksDiscover.png" width="600">

Click the Protontricks entry, and then click the Install button in the top right.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-ProtontricksDiscoverInstall.png" width="600">

To enable the use of protontricks via the command line, open a Konsole terminal and run the following command to add an alias(If you use a shell other than bash, you will have to adapt the following for your own login script location):

```
echo "alias protontricks='flatpak run com.github.Matoking.protontricks'" >> ~/.bashrc
```

then close and reopen your terminal/Konsole. We can now invoke protontricks from the command line. Next, we need to allow protontricks access to the filesystem location (adjust as needed if you used a different path):

```
sudo flatpak override com.github.Matoking.protontricks --filesystem=/home/omni/Games
```

That should be protontricks installed and ready to use later in the guide.


---


### Step 4 - Start and Configure ModOrganizer2

Click play on this new entry "Skyrim - Nordic Souls" (or whatever you renamed it to) in Steam - Depending on the path on Windows that you copied the Modlist files from, you may see an error pop-up about your account lacking permission:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-MO2DownloadsError.png" width="600">

To fix this, we just need to strip the now incorrect download directory from the ModOrganizer.ini file. in Konsole terminal, run:

```
sed -i "/download_directory/c\download_directory =" /home/omni/Games/Skyrim/NordicSouls/ModOrganizer.ini
```

then re-run "Skyrim - Nordic Souls" from Steam.

Another error box will appear, complaining that it "Cannot open instance 'Portable'. This is because we copied the Modlist directory (inclusive of the built-in MO2) from Windows, so the path has changed:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-MO2PortableError.png" width="600">

To fix this, we need to point MO2 to our new location. Click OK, and then Browse. The path we are looking for is:

```
Z:\home\omni\Games\Skyrim\NordicSouls\Game Root
```


<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-BrowseLocalBlur.png" width="600">

The splash screen for Nordic Souls should hopefully now appear:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-MO2Splash.png" width="600">

You may also get a pop-up asking if you want to Register for handling nxm links, like so:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-MO2RegisterNXMLinks.png" width="600">

I usually just hit "Yes" and move on with my life.

Getting close now. Next, we have to ensure that ModOrganizer2 is pointing to the correct location for the required executable. In MO2, click the little two-cog icon at the top, which will bring up the Modify Executables window:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-MO2ExecutablesCog.png" width="400">

For the NordicSouls executable, we need to point MO2 at a file that may not actually exist yet (but it will exist, once Rootbuilder does it's thing when you click launch - and is then removed again when the game closes).

The path you need for the Nordic Souls executable will be:

```
Z:\home\omni\Games\Skyrim\NordicSouls\mods\Skyrim Script Extender (SKSE64)\Root\skse64_loader.exe
```

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-MO2Executables.png" width="800">


---


### Step 5 - Install Required Wine Additions

There is an issue with missing NPC Voices - apparently this is an issue with Proton, so it may ultimately be resolved in time with a newer version of Proton without needing these steps. For now though, we need to install xact and xact_x64 to the Wine/Proton environment Steam created for our "Skyrim - Nordic Souls" entry, and a few others for the use of Community Shaders. Nordic Souls also requires Microsoft Visual C++ Redistributable 2022 for some of it's mods.

The easiest way to install what we need is to use ProtonTricks, which should be installed already from Step 3 earlier in this guide.

Adding the required packages can be done via the ProtonTricks gui, but perhaps the easiest way is via command line. You can run the following one-liner to do it for you, or if you prefer, you can manually run the individual steps noted below (replace "Skyrim - Nordic Souls" with the name of your Non-steam game entry, if you called it something else):

```
APPID=`protontricks -l | grep -i "Skyrim - Nordic Souls" | awk {'print $NF'} | sed 's:^.\(.*\).$:\1:'` ; protontricks --no-bwrap $APPID -q xact xact_x64 d3dcompiler_47 d3dx11_43 d3dcompiler_43 vcrun2022 dotnet40 dotnet6 dotnet7
```

Alternatively, **If you prefer to run this manually**, see an alternative step-by-step method in the **Additional Notes** section below.


---


### Step 6 - Set Resolution

Next, we should set the resolution to match your monitor resolution. To do this in MO2, filter for the entry for "SSE Display Tweaks", and double-click it:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-SSEDisplayTweaks.png" width="600">

Switch to the INI Tab, highlight the INI File on the left, and then scroll down until you see the line that reads "#Resolution=1920x1080". Remove the # at the start of the line, and then set the resolution to be what you need:

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-SetResolution.png" width="600">

Finally, click the Close button and select "Yes" to save the changes. Optionally, you can also set an FPS limit by editing the FramerateLimit line, e.g "FramerateLimit = 60", or whatever your target FPS is.


---


### Conclusion

At last!

If you've read this far, then well done! I'd very much appreciate a Star for this guide, just to show if I'm on the right track. I'm also open to any feedback, positive or negative.

With NPC Voices fixed, and vcredist2022 installed, we should now be ready! Click the Play button in Mod Organizer, and wait.... This takes quite a bit of time to start. Once it had loaded though, performance was as expected once you're in the menus.

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-MO2Play.png" width="300">

As an addition to the disclaimer at the top of this guide, I have no visibility of longer term stability, so save often, and maybe even make backups of your save-games, just in case ;)

If you need help with any of the above, or better yet have another fix, tweak or workaround to help get these Modlists running on Linux, then please do stop by the #unofficial-linux-help channel on the Wabbajack Discord, I should be around so just @ me (@omni) on there!

Enjoy!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

<img src="https://raw.githubusercontent.com/Omni-guides/Jackify/main/assets/images/wiki/ModlistGuides/NordicSouls/NordicSouls-GameMenu.png" width="1000">

---




## Additional Notes


### Install VCREDIST2022 manually

If you prefer to install vcredist manually instead of using my one-liner, you can follow these steps. Unfortunately this isn't available directly through protontricks as per xact, so we will have to install it semi-manually. The following one-liner should do everything you need (replace "Nordic Souls" with the name of your Non-steam game entry, if you called it something else):

```
APPID=`protontricks -l | grep -i "Skyrim - Nordic Souls" | awk {'print $NF'} | sed 's:^.\(.*\).$:\1:' | tail -1` ; wget https://aka.ms/vs/17/release/vc_redist.x64.exe -O '/home/omni/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/drive_c/vc_redist.x64.exe' ; protontricks --no-bwrap -c 'wine /home/omni/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/drive_c/vc_redist.x64.exe' $APPID
```

![IMAGE AdditionalVCRedistStart](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-VCRedistInstallStart.png)

Check the box to agree, and then click install. It should complete quickly.

![IMAGE AdditionalComplate](https://raw.githubusercontent.com/Omni-guides/Jackify/main/Legacy/images/shared/Shared-VCRedistInstallComplete.png)

Alternatively, **If you prefer to run this manually, step-by-step**, you can do the following. Firstly, we need to download the vc_redist.x64.exe installer inside the Proton prefix. Run the following command, replacing my Game ID (3595949753) with your own which you can get by running protontricks -l in Konsole:

```
wget https://aka.ms/vs/17/release/vc_redist.x64.exe -O /home/omni/.local/share/Steam/steamapps/compatdata/3595949753/pfx/drive_c/vc_redist.x64.exe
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

### Install wine requirements manually (xact, xact_x64, etc)

first find the AppID of the Non-Steam Game we added for mo-redirect.exe. In a terminal run:

```
protontricks -l | grep -i "Skyrim - Nordic Souls"
```

Replace "Nordic Souls" if you have renamed the Non-Steam Game added earlier. The output should look something like below, though your AppID will differ from mine:

```
Non-Steam shortcut: Skyrim - Nordic Souls (3595949753)
```

With the AppID now known, install the required xact and xact_x64 and other packages into this Proton environment (use your own AppID from the command above):

```
protontricks --no-bwrap 3595949753 xact xact_x64 d3dcompiler_47 d3dx11_43 d3dcompiler_43 vcrun2022 dotnet6 dotnet7
```

This may take a little time to complete, but just let it run the course. Your terminal may misbehave after running the protontricks/wine command - you can regain control by typing 'reset', even if you can't see the characters as you type.



