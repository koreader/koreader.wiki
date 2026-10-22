## Supported Devices
KOReader can be installed on all *jailbroken* Kindle devices.

# **IMPORTANT: KOReader’s best supported format is EPUB. Other formats like MOBI may not support all features. KFX is not supported at all. DRM-protected books are not supported either.**

**NOTE:** The ability to jailbreak a Kindle device depends on both the model, the specific variant of its model, and the current firmware version (FW) it's running. Detailing the whole process is out of scope for this document, so, please check the current state of things on [Kindle Modding](https://kindlemodding.org/jailbreaking/) and [MobileRead](https://www.mobileread.com/forums/forumdisplay.php?f=150). Currently, [Find My Jailbreak](https://kindlemodding.org/jailbreak-wizard.html) should be a good starting point for relatively modern Kindles, and [this thread](https://www.mobileread.com/forums/showthread.php?t=320564) for older ones.
In general, the newer the device, the trickier it gets.


**MAKE SURE TO READ ALL THE PROVIDED INSTRUCTIONS THOUGHOUHLY!**


## Installation

**The following steps assume that:**\
**1) You have already jailbroken your Kindle and all required post-JB steps are complete**\
**2) Kindle OTA updates are blocked**\
**3) You removed temporary filler files to prevent OTA (and emptied the Trash/Recycle bin!)**

Refer to the original instructions/sources of the jailbreaking method for details and help, if you are uncertain.

To open KOReader, you will need to have its **files copied** to Kindle as well as a **launcher**.
As of August 2026, there are a few ways to install and launch KOReader depending on the firmware and the jailbreak method used. This guide sorts the installation types from most recent to legacy.

For **non-touch** devices such as the Kindle 4 Non-Touch (NT), Kindle 3 Keyboard, and Kindle 2, refer to "Manual copying and KUAL (deprecated starting from FW 5.19.4)" installation method below. Certain minor features may currently still be unavailable on these devices. Don't hesitate to check and open an issue if you encounter such a problem.

***

## 1) Kindle Package Manager (KPM)
If you have jailbroken your Kindle with updated WinterBreak (around June 2026 and later), updated AdBreak or NoseBleed (around August 2026 and later), SpringBreak, Sanctuary, Véra, and other JBs released afterwards, you should have Kindle Package Manager (KPM) bundled with Kindle.
To install KOReader, enable Wi-Fi on Kindle and search for these commands in Kindle search bar one by one:

`;kpm update`

`;kpm upgrade`

`;kpm install koreader`

This should install KOReader in `/mnt/us/koreader` as well as a scriplet in `documents` folder. You should see a new "book" (the scriplet) among Kindle documents. Tap it to open KOReader.

KPM-installed KOReader supports OTA updates from within KOReader as well as KPM-side updates. 

Alternatively, if you don't see the scriplet, search for `;kpm launch koreader`. Also please report the scriplet not appearing issue on Discord so it can be fixed.

Should you wish to delete KOReader, search for `;kpm uninstall koreader`.
If the KPM method doesn't work for you, feel free to try other methods below.

**Please keep in mind that KPM is an experimental installation method and there might be KPM-specific bugs in KOReader. Feel free to report such bugs in [KMC](https://discord.gg/kindle-modding-community-1083603487025274911) Discord server and KOReader's GitHub Issues page.**

***

## 2) Manual copying and scriplet
If you have jailbroken your Kindle using older WinterBreak (before June 2026), WinterBreak2, older AdBreak or NoseBleed (before August 2026), you will need to copy KOReader files and a **scriplet** manually.

1. Read [this section at the end of the page](#err-there-are-four-kindle-packages-to-choose-from-which-do-i-pick) to figure out which Kindle release you want to download. E.g., you will need "koreader-kindle**hf**" package if your Kindle FW is at or above 5.16.3.
      1. Download the latest Kindle package from [this page](https://github.com/koreader/koreader/releases).
      1. Unzip the whole archive into the Kindle's USB root directory. `koreader` and `extensions` must end up in "USB root" of Kindle.
      1. Download the "KOReader Launcher" scriplet from https://scriptlets.notmarek.com/  and put the `sh` file into `documents` folder.
      1. **Safely eject** and unplug Kindle. A new "book" (scriplet) should appear at the top of the Kindle documents. Tap it to open KOReader.
      1. Alternatively, use "KOReader launcher (stop framework)" scriplet if you need to free up more RAM before opening KOReader. Although it will take longer to exit from KOReader. You can have both versions side by side and open KOReader with either as you like.


***

## 3) Manual copying and Booklet
If you have jailbroken your Kindle using even older JB methods (LanguageBreak, WatchThis, KindleBreak, Legacy), you can use a Booklet as a launcher.
1. Read [this section at the end of the page](#err-there-are-four-kindle-packages-to-choose-from-which-do-i-pick) to figure out which Kindle release you want to download. E.g., you will need "koreader-kindle**hf**" package if your Kindle FW is at or above 5.16.3.
      1. Download the latest Kindle package from [this page](https://github.com/koreader/koreader/releases).
      1. Unzip the whole archive into the Kindle's USB root directory. `koreader` and `extensions` must end up in "USB root" of Kindle.
1. You will need to have MRPI (MobileRead Package Installer) files copied to Kindle. See [this guide](https://kindlemodding.org/jailbreaking/Legacy/post-jailbreak/installing-kual-mrpi/) for details, if not already done.
1. Download an installer package for KOL (**KO**reader **L**auncher) Booklet from [here](https://github.com/yparitcher/KUAL_Booklet/releases). Put the two **bin** files with "installer" and "hotfix" in the filename to `mrpackages` folder on Kindle.
1. **Safely eject** and unplug the Kindle. Search for `;log mpri` in the Kindle search bar. You should see an installation progress, and "Success!" in the end. If it throughs an "Application Error" click OK and wait.
1. After that, Kindle UI should come back and a new KOReader "book" (Booklet) should appear on Kindle. Tap it to launch KOReader.
1. Alternatively, install "KOL Frameworkless" Booklet if you need to free up more RAM before opening KOReader. Although it will take longer to exit from KOReader. You can have both versions side by side and open KOReader with either as you like.
1. If you wish to remove the KOL Booklet, install the **bin** package with "uninstall" in the filename using MRPI.

***

## 4) Manual copying and KUALA (for Kindle firmware 5.16.3 or above)
1. Read [this section at the end of the page](#err-there-are-four-kindle-packages-to-choose-from-which-do-i-pick) to figure out which Kindle release you want to download. E.g., you will need "koreader-kindle**hf**" package if your Kindle FW is at or above 5.16.3.
      1. Download the latest Kindle package from [this page](https://github.com/koreader/koreader/releases).
      1. Unzip the whole archive into the Kindle's USB root directory. `koreader` and `extensions` must end up in "USB root" of Kindle.
1. You will need to have KUALA (**K**indle **U**nified **A**pplication **L**auncher **After** Java) installed on Kindle:
      1. Download the latest release of KUALA from [here](https://github.com/kasparcode/kuala/releases)
      1. Extract `documents` and `kuala` folders to Kindle's USB root folder.
1. Safely eject and unplug Kindle from PC.
1. Open KUALA in Kindle and select KOReader - Start KOReader.
1. Alternatively, use "Start KOReader (no framework)" if you need to free up more RAM before opening KOReader. Although it will take longer to exit from KOReader.

## 5) Manual copying and KUAL (for Kindle firmware <5.16.3)
1. Read [this section at the end of the page](#err-there-are-four-kindle-packages-to-choose-from-which-do-i-pick) to figure out which Kindle release you want to download. E.g., you will need "koreader-kindle**pw2**" package if your Kindle FW is lower than 5.16.3.
      1. Download the latest Kindle package from [this page](https://github.com/koreader/koreader/releases).
      1. Unzip the whole archive into the Kindle's USB root directory. `koreader` and `extensions` must end up in "USB root" of Kindle.
1. You will need to have KUAL (**K**indle **U**nified **A**pplication **L**auncher) installed on Kindle. See [this guide](https://kindlemodding.org/jailbreaking/Legacy/post-jailbreak/installing-kual-mrpi/) for details, if not already done.
1. Safely eject and unplug Kindle from PC.
1. Open KUAL in Kindle and select KOReader - Start KOReader.
1. Alternatively, use "Start KOReader (no framework)" if you need to free up more RAM before opening KOReader. Although it will take longer to exit from KOReader.

*** 

## What else to know and install
[**KOReader User Guide**](https://koreader.rocks/user_guide/) - it is strongly recommended to read the guide. It is a well-structured documentation with thorough explanations of KOReader features.

[KOmpanion](https://github.com/[notmarek/koreader-companion](https://github.com/notmarek/koreader-companion)) - if your Kindle supports KPM and scriplets, install KOmpanion by searching for `;kpm install kompanion` in the Kindle search bar. This will allow you to copy your EPUB books (other formats support pending) in KOReader directly from Kindle documents list. Again, this is an experimental feature, so feel free to report about issues on [KMC](https://discord.gg/kindle-modding-community-1083603487025274911) Discord server.

**Install plugins and patches (optional)** - feel free to install plugins and patches to `koreader/plugins` and `koreader/patches` folders, respectively. Keep in mind that most of them are not endorsed by KOReader developers and there might be broken features and KOReader crashes. Refer to their respective origins for debugging.

**Install StarDict dictionaries (optional)** - copy StarDict format dictionary files (*.idx, *.ifo, *.dict) into the `koreader/data/dict` directory.

**Install Tesseract language data (optional)** - copy [Tesseract-OCR language data files (eng.*) for Tesseract 4.00+](https://tesseract-ocr.github.io/tessdoc/Data-Files) into the `koreader/data/tessdata` directory.


## OTA Update of KOReader
1. In KOReader, open Top menu - "Hamburger" icon - Update. Internet connection needed, of course.
1. Default channel is stable, but you can also select Development (Nighlty). For details about their differences, see [FAQ: How to track latest nightly builds](https://github.com/koreader/koreader/issues/11068)
1. Most of the time OTA updates work seamlessly. Should you encounter any problems with OTA updating, refer to "Manual Update" section below.


## Manual Update
If your KOReader installation got damaged, or OTA update fails, you can always restore KOReader functionality by a manual update.
1. Make sure your problems are not related to a plugin or a patch (refer to their origins for help).
1. Download the latest version as described in the [Install section](#installation). Copy the **koreader-kindle\*.zip** or **koreader-kindle\*.tar.gz** in the Kindle USB root folder, agreeing to **overwrite** files. Open KUALA (or KUAL), go to KOReader -> Tools -> Update KOReader.
1. Your settings will be preserved, as long as you don't delete `koreader` folder.


## USB
**IMPORTANT NOTE:** Switching your device to USBMS mode (by plugging it to a computer over USB) while KOReader is running is *entirely unsupported*, and risks crashing in fun and interesting ways, both KOReader, and possibly the Kindle's underlying system. Recent KOReader versions make an attempt at avoiding complete and utter mayhem, but it's still not recommended to try to test that theory ;).
If you need to charge your device while KOReader is running, either do it with a charger, or switch your device to USBNet mode first.


## Err, there are four Kindle packages to choose from, which do I pick?
They're indicative of the earliest device family the binaries support (and are optimized for). Ideally, you choose the one that most closely matches your actual device, in order to enjoy the best possible performance.

* **KindleHF**: Any Kindle running firmware >= 5.16.3
* **PW2**: All other touchscreen devices, starting from the PW2, running firmware <= 5.16.2 (i.e., PW2, KV, KT2, PW3, KOA, KT3, KOA2, PW4, KT4, KOA3, PW5, KS).
* **Kindle**: Silver/Black Kindle 4, kindle Touch and original Paperwhite. i.e K4, K5 (KT), PW1
* **Legacy**: Kindles with physical keyboards. i.e K2, DX, K3 (and all their variants).

If you're unsure of which exact model you have, or if those nicknames confuse you, please refer to [this handy table](https://wiki.mobileread.com/wiki/Kindle_Serial_Numbers) ;).