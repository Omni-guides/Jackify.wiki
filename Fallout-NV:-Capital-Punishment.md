![Capital Punishment Banner](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/CapitalPunishmentBanner.png)

[Capital Punishment](https://www.nexusmods.com/newvegas/mods/80042) _is a hardcore survival oriented list which seeks to fully overhaul most elements of the Capital & Mojave world spaces. Utilizing Tale of Two Wastelands as the framework of the list, we have curated the following overhaul mods below to hopefully create a unique, fun, and challenging experience._

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---

A massive thanks to users **ghrsch** and **Bort** for their efforts pinning this method down, and for the contained DXVK configuration tweaks!

---

## Instructions

**The following has been tested on Capital Punishment v1.5.0.3**

These steps will need to be carried out in Desktop mode, but once complete you will be able to launch the Modlist and play the game from Game Mode. This guide assumes you have installed Capital Punishment on your Windows system and can successfully load and play the modlist. I also assume that you have set a user password on the Steam Deck and have a preferred method for transferring data from your Windows System to the deck (Rsync, WinSCP, whatever). As far as I am aware, New Vegas *must* be installed on the internal drive of the deck, and not an SDCard, but I am still trying to see if that is possible.

---

### Step 1 - Install both Fallout New Vegas and Fallout 3 

Install both games on your Steam Deck and set the Proton compatibility to the latest Steam stable version, which as of now is 8.0-2. You can of course use alternative Proton versions such as ProtonGE, more on this in Step 9 at the end of the guide.

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ProtonCompatibility.png)

Next, start Fallout New Vegas and from the Launcher, click Play to load into the Main Menu of the game, and then exit. Do the same for Fallout 3.

---

### Step 2 - Install RockerBacon MO2 for Linux

On Steam Deck, download the Rocker Bacon MO2 installer and extract it to it's own directory, e.g. /home/deck/Documents/RBMO2. The following one-liner will do that for you. If you wish to do this manually, you can get it from [here](https://github.com/rockerbacon/modorganizer2-linux-installer).

```
mkdir /home/deck/Documents/RBMO2 ; wget https://github.com/rockerbacon/modorganizer2-linux-installer/releases/download/4.3.1/mo2installer-4.3.1.tar.gz -O /home/deck/Documents/RBMO2/mo2installer-4.3.1.tar.gz ; tar -xpzvf  /home/deck/Documents/RBMO2/mo2installer-4.3.1.tar.gz -C /home/deck/Documents/RBMO2
```

Run the Rockerbacon ./install.sh script, and select Fallout New Vegas:

```
/home/deck/Documents/RBMO2/install.sh
```

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-RBInstall1.png)

Accept that the Proton version setting is done (I have tested with and without setting Proton to 6.3-8 instead of 8.0-2 and it doesn't appear to make any difference):

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-RBInstall2.png)

Then enter the path you want to store the modlist. I chose to store the list in /home/deck/Games/Fallout/CapitalPunishment:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-RBInstall3.png)

Click Ok, it willthen ask if you want to create the directory:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-RBInstall4.png)

Click Yes, and this will now run through the installation and configuration of MO2, but it will also create a redirect from the Fallout New Vegas game in Steam, to automatically load MO2 instead of starting NV directly.

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-RBInstall5.png)

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-RBInstall6.png)

---

### Step 3 - Copy Modlist Directories

We need to copy in only the Stock Game, Profiles and mods directories from the Capital Punishment WJ Install directory, to the RockerBacon-created directory(/home/deck/Games/Fallout/CapitalPunishment/modorganizer2/). You could do this directly from Windows using your preferred method of transferring data to the Deck, but I preferred to copy the WJ installed directory as a whole to the deck, and then only move the needed directories when I was ready:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-MoveFromWJ.png)

---

### Step 4 - Launch MO2 and configure the instance.

Launch Fallout New Vegas from Steam, and as mentioned above, it should load up MO2 instead of the game launcher. A little terminal window should appear:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-MO-terminal.png)

You will be prompted to Create a new instance:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NewInstance1.png)

Next, select Portable, then TTW

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NewInstance2.png)

Select TTW:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NewInstance3.png)

Then click Next to accept the path:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NewInstance4.png)

Hit Next again, and then Finish:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NewInstance5.png)

MO2 itself should now load, though it may complain that the profile 'default' doesn't exist, so it will use 1. HIGH instead:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ProfileError.png)

If asked, click No to the MO2 Tutorial:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-MO2Tutorial.png)

Likewise pick as you like from the options regarding NXM Handler:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NXMHandler.png)

Finally, once MO2 has loaded, ensure that it lists mods in the left hand of the window, it should look something like this:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ModsArea.png)

---

### Step 5 - Profile, Managed Game and Executable Paths

Change profile to your preferred CapitalPunishment profile if it's not already seleted, I just stuck with the "High" profile.

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-MO2ProfileSelect.png)

Next click the wrench 

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-Wrench.png)

You may notice that the Game Path (under the Paths tab) shows the FalloutNV.exe location from the vanilla game directory (in /home/deck/.local/share/Steam/steamapps/common/Fallout New Vegas). 

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-IncorrectGamePath.png)

We need to change this and make sure the Game Path is set to /home/deck/Games/Fallout/CapitalPunishment/modorganizer2/Stock Game/FalloutNV.exe

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ManagedGameBrowse.png)

Click OK:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ManagedGamePath.png)

and it will prompt you to restart MO2, do so:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ManagedGameRestart.png)

Once MO2 restarts, click the cog icon:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-CogIcon.png)

Edit the executable paths for NVSE, Tale of Two Wastelands and Fallout Launcher to be the respective paths in /home/deck/Games/Fallout/apitalPunishment/modorganizer2/Stock Game. E.g for NVSE, click the browse button/three dots next to the Binary path:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-ExecutableThreeDots.png)

Browse to the path /home/deck/Games/Fallout/CapitalPunishment/modorganizer2/Stock Game, highlight the nvse_loader.exe file, and click OK:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NVSEBrowse.png)

Set the Start In path to be Z:\home\deck\Games\Fallout\CapitalPunishment\modorganizer2\Stock Game:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NVSEPath.png)

Do the same for the "Tale of Two Wastelands" and "Fallout Launcher" executable entries:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-TTWPath.png)

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-NVLauncher.png)

---

### Step 7 - Copy in tweaked DXVK.conf file for better performance

Thanks to users ghrsch and Bort, we can apply a dxvk configuration that should hopefully increase the performance of the list on Steam Deck. To grab it, run the following command in a Konsole terminal window:

```
wget https://github.com/Omni-guides/Wabbajack-Modlist-Linux/raw/main/docs/FNV_CapitalPunishment_dxvk.conf -O /home/deck/Games/Fallout/CapitalPunishment/modorganizer2/Stock\ Game/dxvk.conf
```

This tweaks a few settings, and caps the framerate to 40FPS, which you can then match with the Steam Deck's performance settings.

---

### Step 8 - Click Play!.. Almost..

With the executable paths set, Change the Launch Option to be Fallout and set the desired Options.

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-FOLauncher.png)

You can set these how you want for performance, but I'd recommend setting to High instead of Very High, and increase the actor fade to the maximum. 


![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-LauncherGraphics.png)

Accept the Graphics options, and now it's finally time to play! Set the Launch option back to Tale of Two Wastelands, and click Play:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-TTWPlay.png)

You may get a question about a read only configuration file, select the option to clear the read only flag.

Some text will scroll by in the little terminal window that opened when you launched New Vegas from Steam, and all being well after a short wait, the game should launch:

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-GameMenu2.png)

---

### Step 9 - Optional but Recommended

Increase Steam Deck Swap Space, Swappiness and adjust Steam Deck VRAM

This may be optional, but there have been reports of far better stability and performance after increasing the swap space available to the deck when running Modlists. This is an optional step, but if you are experiencing stability issues, it might be worth investigating. How to do so is outside the scope of this guide, but there is plenty of information available elsewhere on how to do it - [CryoByte33](https://github.com/CryoByte33/steam-deck-utilities) has an excellent set of utilities available on github that can take care of this, and more!

Personally I have increased the VRAM in the deck bios to 4GB (see [here](https://www.youtube.com/watch?v=od9_a1QQQns&t=1377s) for details), 16GB Swap space, and a Swappiness of 1 - the recommended settings when you run Cryobyte33's Steam Deck Utilities. In fact, the [full video](https://www.youtube.com/watch?v=od9_a1QQQns) of Cryobyte33 explaining what this all means, is definitely worth a watch!

Switch to an even newer Proton Version

Using an application such as ProtonUP-QT (available on Deck via the Discover store), you can install alternative versions of Proton, such as ProtonGE by GloriousEggroll. You may see some benefits in switching to the latest version of ProtonGE instead of using the version that Valve currently use by default, but it's entirely optional.

### Conclusion

At last!

If you've read this far, then well done! I'd very much appreciate a Star for this guide, just to show if I'm on the right track. I'm also open to any feedback, positive or negative.

On Steam Deck, I limit FPS and Refresh rate to 40, and it does a great job at maintaining that in the Capital Punishment. The combination of increasing the size of the swap space available to the deck and the customised dxvk.conf definitely help with this. I would love to hear your feedback on performance of this or other modlists, and any tweaks that you made!

As an addition to the disclaimer at the top of this guide, I have no visibility of longer term stability, so save often, and maybe even make backups of your save-games, just in case ;)

If you need help with any of the above, or better yet have another fix, tweak or workaround to help get these Modlists running on Linux, then please do stop by the #unofficial-linux-help channel on the Wabbajack Discord, I should be around so just @ me (@omni) on there!

Enjoy!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/CapitalPunishment/FNV-GameMenuDeck.png)
