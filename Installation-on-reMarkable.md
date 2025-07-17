## Installation via Toltec

1. Install [Toltec](https://toltec-dev.org/) (check system version requirements on their website *before* attempting anything!)
2. Run: 
```
opkg install koreader
```

- You may also install a [launcher](https://toltec-dev.org/stable#section-launchers)

## Manual installation on reMarkable 1 & 2

0. Install [rm2fb](https://github.com/ddvk/remarkable2-framebuffer#installation) (reMarkable 2 only; check system version requirements at the link first!)
1. Download the [latest release](https://ota.koreader.rocks/) of KOReader
2. Copy the file to your device:
```
scp koreader-remarkable-* root@10.11.99.1:
```
3. Log into your device:
```
ssh root@10.11.99.1
```
4. Extract the contents of the file:
```
tar -xf /home/root/koreader-remarkable-*
```
5. Copy the systemd unit file to the system directory:
```
cp /home/root/koreader/koreader.service /etc/systemd/system/
```
6. Launch KOReader:
```
systemctl start koreader
```

- To launch KOReader by holding down the middle button for 3 seconds (reMarkable 1):
```
cp /home/root/koreader/button-listen.service /etc/systemd/system/
systemctl enable --now button-listen
```
- To launch KOReader at startup:
```
systemctl disable --now xochitl && systemctl enable --now koreader
```
- To allow KOReader screensavers for poweroff and reboot events:
```
systemctl disable remarkable-shutdown remarkable-reboot
```

## Manual Installation on reMarkable Paper Pro

KOReader support for the reMarkable Paper Pro has not yet been released, but early [nightly builds](https://build.koreader.rocks/download/nightly/) are available.

### Pre-installation steps

1. Install [xovi](https://github.com/asivery/rm-xovi-extensions) by using included installation script.
2. Install qt-resource-rebuilder (from the xovi repo), [rm-appload](https://github.com/asivery/rm-appload), and [qtfb](https://github.com/asivery/qtfb) (you need to compile it yourself with reMarkable official toolchain) as xovi extension.
3. Compile [rmpp-qtfb-shim](https://github.com/asivery/rmpp-qtfb-shim) with reMarkable official toolchain, and copy the resulting qtfb-shim.so somewhere (e.g. `/home/root/shims/qtfb-shim.so`)
4. (Re)build hashtab by running:
```
xovi/rebuild_hashtable
```
5. Run xovi by running (you must do this after reboot, you can automate this by writing systemd service):
```
xovi/start
```

### Installation steps

1. Download the [latest release](https://ota.koreader.rocks/) of KOReader (Use the [nightly builds](https://build.koreader.rocks/download/nightly/) for now).
2. Copy the file to your device:
```
scp koreader-remarkable-aarch64-* root@10.11.99.1:
```
3. Log into your device:
```
ssh root@10.11.99.1
```
4. Extract the contents of the file:
```
tar -xf /home/root/koreader-remarkable-aarch64-*
```
5. Create `xovi/exthome/appload/koreader` folder and cd into the directory by:
```
mkdir -p xovi/exthome/appload/koreader
cd xovi/exthome/appload/koreader
```
6. Create `external.manifest.json` in the directory and write this into the file:
```
{
    "name": "KOReader",
    "application": "reader.lua",
    "workingDirectory": "/home/root/koreader",
    "environment": {
      "LD_PRELOAD": "(absolute path of where you put qtfb-shim.so file)",
      "KO_DONT_GRAB_INPUT": "1",
      "QTFB_SHIM_INPUT": "false",
      "QTFB_SHIM_MODEL": "false",
      "QTFB_SHIM_MODE": "RGB565"
    }
}
```
   - KO_DONT_GRAB_INPUT being set here will result in taps on the reMarkable lock screen being sent to KOReader in the background. This will result in page turns, and other interactions. If you remove this line you will be unable to interact with the reMarkable lock screen on resume, and will be forced to reboot your device. If you choose to remove the KO_DONT_GRAB_INPUT line, you will need to turn off the reMarkable autosleep and autoshutdown features.
7. Launch KOReader by opening sidebar, touch "AppLoad", and launch KOReader from the AppLoad menu.