The following are some tips for regularly reported issues.

---

**The mo-redirect.exe terminal window flicks up for a second, then vanishes!**

This is usually caused by either incorrect paths in the instance_path.txt and instance_download_path.txt files, or by the path to the Modlist containing a space. For example '/home/deck/Games/Skyrim/LostLegacy' is fine, but '/home/deck/Games/Skyrim/Lost Legacy' is not, even if you escape the space with a backslash.

---

**Skyrim crashes on startup after a short black flicker on the screen!**

Make sure you definitely disabled ENB - either by renaming the d3d11.dll file, or by disabling the mods, depending on your Modlist.

---

**My shell is messed up after using protontricks and I cant see anything I type!**

This is just something that happens when dealing with wine prefixes in a terminal. You can regain control of your terminal by typing 'reset' end hitting return, even if you can't see the characters you type.

---

**My ModList requires a vc_redist dependency**

VC Redist versions up to 2019 can be installed easily with protontricks, e.g. protontricks <APPID> vcredist2019 

However, some newer lists also now require VC Redist 2022 and that has to be manually installed into the Proton prefix.

You can find it here for a manual download : https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads

At the time of writing this, the latest redistributable bundles all versions from 2015 up to 2022. You can run the following one-liner to install vcredist2022, or follow the steps below it to do so manually:

```
APPID': APPID=`protontricks -l | grep "Journey" | awk {'print $6'} | sed 's:^.\(.*\).$:\1:' | tail -1` ; wget https://aka.ms/vs/17/release/vc_redist.x86.exe -O '/home/omni/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/dosdevices/c:/vc_redist.x86.exe' ; protontricks -c 'wine /home/omni/.local/share/Steam/steamapps/compatdata/'"$APPID"'/pfx/dosdevices/c:/vc_redist.x86.exe' $APPID
```

To install it manually, download the vc_redist.x64.exe file to your linux system, then jump into a protontricks shell and run `wine vc_redist.x64.exe` at the file's location to install it. Replace the APPID 3595949753 below with your APPID from protontricks -l

```
wget https://aka.ms/vs/17/release/vc_redist.x64.exe -O /home/omni/.local/share/Steam/steamapps/compatdata/3595949753/pfx/drives/c/vc_redist.x64.exe
```
If running it directly via terminal, run:

```
protontricks -c 'wine /home/omni/.local/share/Steam/steamapps/compatdata/3595949753/pfx/dosdevices/c:/VC_redist.x64.exe'
```

If you are running it via ssh, you will have to run it 'headless':

```
protontricks -c 'wine /home/omni/.local/share/Steam/steamapps/compatdata/3595949753/pfx/dosdevices/c:/VC_redist.x64.exe  -q -norestart'
```

---

**binkw64.dll error when clicking play in MO2**

This is a known issue and happens on both Windows and Linux. Apparently it can be safely ignored. So far I can only attribute it to something in the 'Game Root' mechanism, but I do not yet have a way to fix or suppress the error, you can just close the window.

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/Septimus4-binkError.png)

---

**My Modlist uses 'Game Root' and keeps crashing**

I have seen instances of Game Root being built when starting the game, but it doesn't get 'unbuilt' if the game crashes. This can range from an error about not being able to find SkyrimSE.exe, all the way to continually loading the ENB binary even if you have disabled it in MO2.

To clean things up, you can go to the Tools menu in MO2, then Tool Plugins -> Root Builder -> clear

Than launch the game again, and it should rebuild the Game Root cleanly.

![image](https://github.com/Omni-guides/Wabbajack-Modlist-Linux/blob/main/images/Septimus4CleanGameRoot.png)

