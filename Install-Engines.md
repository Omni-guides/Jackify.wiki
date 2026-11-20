Jackify supports more than one install engine. All engines download and install the same mod files, but they differ in approach, speed, and maturity. You can switch engines with the **Use Wabbajack Linux Beta** checkbox on the Install Modlist screen, or set a default in **Settings** (Install Engine tab) or the Tools Hub.

Whichever engine installs the modlist, Jackify still creates the Proton prefix, configures the modlist, adds the Steam shortcut and applies the Linux fixes.

---

## jackify-engine

**Default engine. Recommended for most users.**

jackify-engine was created before a native Linux version of Wabbajack was available. It follows Wabbajack's own installation behaviour: archives are downloaded, hash-verified against the Wabbajack manifest, and extracted. For texture conversion it runs `texconv.exe` through Proton, which gives output that hash-matches Wabbajack on Windows. It has been tested across a wide range of modlists and is the most stable option as things stand, being the engine used for over a year of Jackify's development and use by thousands of players.

- Hash-verified at each step, matching Wabbajack's own output exactly
- Well-covered edge cases across a wide range of modlists
- Modlist updates use hash-matching to ensure only changed files are updated
- Works on most major Linux distributions
- Currently the best option for Steam Deck and other handheld users, because of texture conversion (see below)

---

## Wabbajack Linux Beta

**Wabbajack's own Linux install engine. Beta.**

The Wabbajack team have released a version of Wabbajack that runs natively on Linux. Jackify can use its command line install engine for the modlist installation phase. Jackify downloads it from the Tools Hub (**Wabbajack Linux CLI (Beta)**) the first time you need it.

You can use it in two ways:
- Tick **Use Wabbajack Linux Beta** on the Install Modlist screen for a single install
- Tick **Use Wabbajack Linux Beta as default install engine** in **Settings**, on the **Install Engine** tab, to use it for all installs. The checkbox on the Install screen still overrides this per install

Things to know:
- Made by the Wabbajack project, so installs behave like upstream Wabbajack
- Jackify adds a few small improvements to its install progress output
- Beta, both for the Wabbajack project and for Jackify. Please report anything odd and say which engine you were using
- Texture conversion needs a GPU driver. See below

### Slow texture conversion

Many modlists include textures that must be converted during install. The Wabbajack Linux Beta does this on your GPU, but only if it can use a GPU compute driver: CUDA (NVIDIA) or OpenCL (AMD, Intel and others).

If neither is available, it converts textures on the CPU instead. On a texture-heavy modlist that can take hours instead of minutes, in some cases per texture.

Jackify shows **NOT RECOMMENDED ON THIS SYSTEM** next to the option when it cannot find CUDA or OpenCL.

**Who is affected**
- Steam Deck. SteamOS has no OpenCL driver.
- Systems with a weaker integrated GPU, or an AMD or Intel GPU where no OpenCL driver is installed.
- Other handheld Linux systems, depending on whether an OpenCL driver is installed.

Having a GPU is not enough. The driver has to be present.

**What to do**

Use jackify-engine. Making the Wabbajack Linux client usable on the Steam Deck needs work by the Wabbajack project.

---

## CLF3 (Experimental)

CLF3 (by SulfurNitride) is still available from the Tools Hub.

CLF3 is an independent project. If you hit a problem that only occurs with CLF3, report it via [GitHub Issues](https://github.com/Omni-guides/Jackify/issues) and say which engine you were using. It may need to be passed to the CLF3 project.

---

## Which should I use?

Use **jackify-engine** if you want the most reliable option, are on a Steam Deck or other handheld, or are troubleshooting an installation problem.

Use the **Wabbajack Linux Beta** if you want to try Wabbajack's own Linux engine on a system with CUDA or OpenCL, and are happy to report anything odd.

---

## Switching engines

- **Per install**: use the **Use Wabbajack Linux Beta** checkbox on the Install Modlist screen
- **Default for all installs**: tick **Use Wabbajack Linux Beta as default install engine** in **Settings**, on the **Install Engine** tab
- **Tools Hub**: open it from Additional Tasks, select an engine, and choose **Set Active**
