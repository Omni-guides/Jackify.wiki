<p align="center">
<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_banner.png" width="800">
</p>

[Emissaries of Tux](https://www.nexusmods.com/enderalspecialedition/mods/789) _is a performance friendly Wabbajack list for the Steam version of Enderal SE, aiming to give the world of Vyn a more unique feel over Skyrim, targeting at minimum the hardware of the Steam Deck. The list has optional modern combat and EGO, plus some custom overhauls for enemies and armor._

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)


---


## Instructions

**The following has been tested on Emissaries of Tux v0.1**

This guide only covers getting the Modlist running. It does not cover downloading the Modlist via Wabbajack, or how to copy the Modlist to your Steam Deck/Linux system. If playing on the Steam Deck, these steps will need to be carried out in Desktop mode, but once complete you will be able to launch the Modlist and play the game from Game Mode. This guide assumes you have installed Emissaries of Tux and followed any post-install steps and can successfully load and play the modlist on the system used to download it.

I also assume that you have set a user password on the Steam Deck (or have sudo access if on a general Linux system).


---


### Step 1 - Install Enderal

Install Enderal on your Steam Deck/Linux system and set the Proton compatibility to Proton Experimental. You can of course use alternative Proton versions such as ProtonGE, but I have no visibility of anything being different with those.

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_ProtonVer.png" width="600">

Next, start Enderal and from the Launcher, load into the Main Menu of the game, and then exit.


---


### Step 2 - Install Protontricks

If you don't already have it installed, ProtonTricks can be installed via the Discover store as a flatpak:

![IMAGE ProtontricksSearch](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/shared/Shared-ProtontricksDiscover.png)

![IMAGE ProtontricksInstall](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/shared/Shared-ProtontricksDiscoverInstall.png)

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


### Step 3 - Create a temporary modlist directory

Create a new, temporary directory that will contain the Modlist Install Directory created by the Wabbajack Install.

```
mkdir -p /home/deck/Games/Enderal/EmissariesOfTuxTemp
```

The reason I call it Temp is that this directory and contents will eventually be deleted, as you'll see later in the guide.

Next you need to copy/sync the Emissaries of Tux Modlist directory from your Wabbajack system, into this new EmissariesOfTuxTemp directory. You can use Rsync, WinSCP, or many other methods to transfer files between Windows and Steam Deck/Linux, but how to do so is outside the scope of this guide - it should be fairly easy to research.

Once complete, you should have a path to ModOrganizer.exe such as:

```
/home/deck/Games/Enderal/EmissariesOfTuxTemp/ModOrganizer.exe
```

If that exists, you are good to proceed.


---


### Step 4 - Create a "Stock Game" directory

Create a new directory named "Stock Game" inside the Temp Modlist directory:

```
mkdir "/home/deck/Games/Enderal/EmissariesOfTuxTemp/Stock Game"
```

Copy the entire contents of your **clean** Vanilla Enderal directory, into this new Stock Game folder:

```
/bin/cp -r '/home/deck/.local/share/Steam/steamapps/common/Enderal/'* '/home/deck/Games/Enderal/EmissariesOfTuxTemp/Stock Game/'.
```


---


### Step 5 - Install RockerBacon MO2 for Linux

On Steam Deck, download the RockerBacon MO2 installer and extract it to it's own directory, e.g. /home/deck/Documents/RBMO2. The following one-liner will do that for you. If you wish to do this manually, you can get it from [here](https://github.com/rockerbacon/modorganizer2-linux-installer).

```
mkdir /home/deck/Documents/RBMO2 ; wget https://github.com/rockerbacon/modorganizer2-linux-installer/releases/download/5.0.3/mo2installer-5.0.3.tar.gz -O /home/deck/Documents/RBMO2/mo2installer-5.0.3.tar.gz ; tar -xpzvf  /home/deck/Documents/RBMO2/mo2installer-5.0.3.tar.gz -C /home/deck/Documents/RBMO2
```

Run the Rockerbacon ./install.sh script, and select Enderal:

```
/home/deck/Documents/RBMO2/install.sh
```

Scroll down a bit and select "Enderal" from the list of games, then click OK:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallNV.png" width="400">

Accept that the Proton version setting is "All done" (I have tested with and without setting the Proton version for Enderal to 8 instead of Experimental and it doesn't appear to make any difference for what we are doing):

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallProtonVer.png" width="400">

If asked about archiving and creating a clean Prefix, I just click No:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallCleanPrefix.png" width="400">

Then enter the path you want to store the modlist. I chose to store the list in /home/deck/Games/Enderal/EmissariesOfTux:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallDirectory.png" width="400">

Click Ok, it will then ask if you want to create the directory:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallCreateDir.png" width="400">

Click Yes, and this will now run through the installation and configuration of MO2, but it will also create a redirect from the Enderal game in Steam, to automatically load MO2 instead of starting Enderal directly.

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallProgress.png" width="400">

Finally displaying a success message:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_RBInstallSuccess.png" width="400">


---


### Step 6 - Copy Modlist Directories

We need to copy all the files and directories from the Emissaries of Tux WabbaJack Install directory (EmissariesOfTuxTemp), to the RockerBacon-created directory (/home/deck/Games/Enderal/EmissariesOfTux/modorganizer2/). You could do this directly from your Wabbajack system using your preferred method of transferring data to the Deck, but as above, I preferred to copy the WJ installed directory as a whole to the deck (the EmissariesOfTuxTemp directory created in Step 2).

So if you're following exactly my steps, then copy the entire contents of the EmissariesOfTuxTemp directory into the Rockerbacon-created directory, overwriting the contents:

```
/bin/cp -rf /home/deck/Games/Enderal/EmissariesOfTuxTemp/* /home/deck/Games/Enderal/EmissariesOfTux/modorganizer2/.
```

Eventually we can delete the EmissariesOfTuxTemp directory, but until we are happy all is well, leave it where it is.


---


### Step 7 - Launch MO2 and configure the instance.

To avoid an error launching MO2 regarding the downloads directory, we can blank out the path

```
sed -i "/download_directory/c\download_directory =" /home/deck/Games/Enderal/EmissariesOfTux/modorganizer2/ModOrganizer.ini
```

Launch Enderal from Steam, and as mentioned above, it should load up MO2 instead of the game launcher. You should see the Emissaries of Tux splash screen, and then MO2 will be displayed:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_MO2Splash.png" width="400">

We need to change the Game Path that MO2 has for the modlist to point to our recently created Stock Game directory. We can do this by clicking the "Configure Settings" cog icon in MO2:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_SettingsCog.png" width="400">

Switch the the "Paths" tab at the top, and then set the Game Path be the following by browsing to this location after clicking the three-dots:

```
Z:\home\deck\Games\Enderal\EmissariesOfTux\modorganizer2\Stock Game\
```

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_MO2GamePath.png" width="400">

Then click OK to save the changes. MO2 will then prompt you to restart, which you **must do**.

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_MO2Restart.png" width="400">

MO2 should restart automatically, but if it doesn't, just re-launch from steam, which should load up MO2 once again. Next click the "Configure Executables" button:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_MO2ExecutablesCog.png" width="400">

Edit the executable paths for the "Emissaries of Tux" and "Enderal Launcher" entries to match the following:

Emissaries of Tux entry, the path should be:

```
Z:\home\deck\Games\Enderal\EmissariesOfTux\modorganizer2\Stock Game\skse64_loader.exe
```

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_MO2ExecutablesCP.png" width="400">

Enderal Launcher entry, which should be:

```
Z:\home\deck\Games\Enderal\EmissariesOfTux\modorganizer2\Stock Game\Enderal Launcher.exe
```

with a "Start in" set as:

```
Z:\home\deck\Games\Enderal\EmissariesOfTux\modorganizer2\Stock Game
```

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_MO2ExecutablesLauncher.png" width="400">

Lastly for this step, click the Apply button, followed by OK.


---


### Step 8 - Install Proton Components

There are a number of Wine/Proton components required to ensure everything works with the base game and mods. Things like xact/xact_x64 to fix some audio issues, d3d additions for the use of Community Shaders as well as vcrun2022 (Microsoft Visual C++ Redistributable 2022) for some of the included mods.

The easiest way to install what we need is to use ProtonTricks, which should be installed already from Step 3 earlier in this guide.

Adding the required packages can be done via the ProtonTricks gui, but perhaps the easiest way is via command line. You can run the following one-liner to do it for you:

```
protontricks --no-bwrap 976620 -q xact xact_x64 d3dcompiler_47 d3dx11_43 d3dcompiler_43 vcrun2022
```


---


### Step 9 - Click Play!..

Back in MO2, it's finally time to play! Set the Launch option in MO2 back to Emissaries of Tux, and click Play:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_ClickPlay.png" width="400">

You may get a question about a read only configuration file - Select "Remember my choice" and then "clear the read only flag".

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_ReadOnlyFlag.png" width="400">

After a short wait, the game should launch with a non-vanilla loading screen:

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_GameLoading.png" width="400">

If you're not playing on Steam Deck, that should be things complete, and you can move to the Conclusion section.

Deck users, close the game down again, as you can now change back to Game Mode to run the game after considering Step 10, and the Conclusion.


---


### Step 10 - Optional but Strongly Recommended

Increase Steam Deck Swap Space, Swappiness and adjust Steam Deck VRAM

This may be optional, but there have been reports of far better stability and performance after increasing the swap space available to the deck when running Modlists. If you are experiencing stability issues, it might be worth investigating. How to do so is outside the scope of this guide, but there is plenty of information available elsewhere on how to do it - [CryoByte33](https://github.com/CryoByte33/steam-deck-utilities) has an excellent set of utilities available on github that can take care of this, and more!

Personally I have increased the VRAM in the deck bios to 4GB (see [here](https://www.youtube.com/watch?v=od9_a1QQQns&t=1377s) for details), 16GB Swap space, and a Swappiness of 1 - the recommended settings when you run Cryobyte33's Steam Deck Utilities. In fact, the [full video](https://www.youtube.com/watch?v=od9_a1QQQns) of Cryobyte33 explaining what this all means, is definitely worth a watch!

### Step 11 - Tidy up

Once you are absolutely happy and sure that everything is working correctly, you can now delete the temporary directory, if you followed my method.

```
rm -rf /home/deck/Games/Enderal/EmissariesOfTuxTemp
```


---


### Conclusion

At last!

If you've read this far, then well done! I'd very much appreciate a Star for this guide, just to show if I'm on the right track. I'm also open to any feedback, positive or negative.

I would love to hear your feedback on performance of this or other modlists, and any tweaks that you made!

As an addition to the disclaimer at the top of this guide, I have no visibility of longer term stability, so save often, and maybe even make backups of your save-games, just in case ;)

If you need help with any of the above, or better yet have another fix, tweak or workaround to help get these Modlists running on Linux, then please do stop by the #unofficial-linux-help channel on the Wabbajack Discord, I should be around so just @ me (@omni) on there!

Enjoy!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

<img src="https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/EmissariesOfTux/EmissariesOfTux_GameMenu.png" width="400">
