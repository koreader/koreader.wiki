## Customize keys

KOReader supports [keymapping](https://github.com/koreader/koreader/wiki/Keymapping). While most phones and tablets use common keycodes defined by AOSP, some "closed-android" E-ink vendors use their own scheme.

**NOTE:** it is impossible for a non-launcher app to override the behaviour of the home key. The rest of physical/virtual keys can be mapped.

To know which keycodes are being emitted by your device, please follow [this link](https://github.com/koreader/koreader/issues/12541#issuecomment-2388522276).

### Some examples:

#### Nook Glowlight 3

Top keys as page back and bottom keys as page forward (Cf. [post on MobileRead forums](https://www.mobileread.com/forums/showpost.php?p=3922840&postcount=23)): 

```lua
return {
   [139] = "LPgBack", -- Nook Left Page Back (left lower button)
   [140] = "LPgFwd",  -- Nook Left Page Forward (left upper button)
   [141] = "LPgFwd",  -- Nook Right Page Forward (right upper button)
   [142] = "LPgBack", -- Nook Right Page Back (right lower button)
}
```

#### Tolino

Direction pad left/right as page back/forward:

```lua
return {
   [21] = "LPgBack",
   [22] = "LPgFwd",
}
```

#### Onyx T68 and clones

Keymap like default reader

```lua
return {
    [104] = "LPgBack",
    [109] = "LPgFwd",
    [139] = "Menu",
}
```

#### Big Me

Fingerprint button as page forward:

```lua
return {
    [139] = "LPgFwd",
}
```

## Customize dictionary list

Since v2019.11.69 you can customize your third party dictionary list by creating koreader/dictionaries.lua

Check the [default list](https://github.com/koreader/koreader/blob/master/frontend/device/android/device.lua#L49-L63) and create your own based on your preferences.

You can also configure an action without a specific package. In that case the application picker will be shown with all the available options.

#### example 1: a simple list with 2 dicts, the first one  will show the app picker with all the apps that can manage the "send" action. The second one will open the query in Colordict if the app is installed.

```lua
return {
    { "Generic", "App picker", true, nil, "send" },
    { "ColorDict", "ColorDict", false, "com.socialnmobile.colordict", "colordict" },
}
```

#### example 2: like example 1 but without checking if Colordict is available each time the app runs

```lua
return {
    { "Generic", "App picker", true, nil, "send" },
    { "ColorDict", "ColorDict", true, "com.socialnmobile.colordict", "colordict" },
}
```

#### example 3: open the app picker for each kind of generic intent

```lua
return {
    { "Send", "App picker (send)", true, nil, "send" },
    { "Search", "App picker (search)", true, nil, "search" },
    { "TextProcessing", "App picker (text processing)", true, nil, "text" },
}
```


#### example 4: FOSS dictionary apps

Some open-source dictionary apps that work with KOReader but aren't in the default list:

- [Ciyue](https://github.com/mumu-lhl/Ciyue) — a Flutter-based MDict (.mdx) dictionary app ([F-Droid](https://f-droid.org/en/packages/org.eu.mumulhl.ciyue/))

```lua
return {
    { "Ciyue", "Ciyue", false, "org.eu.mumulhl.ciyue", "send" },
}
```

## ADB Stuff

Android Debug Bridge (ADB) stands as a multifaceted command-line utility, facilitating seamless communication with your Android device.

### USB Driver Setup

To enable the USB driver on your device, follow these general steps:

1. Connect your Android device to your computer using a USB cable.
2. Access the device's settings and navigate to the "Developer Options" section. If "Developer Options" are not visible, go to "About Phone" and tap on the "Build Number" multiple times until you unlock developer access.
3. Within "Developer Options," locate and enable the "USB Debugging" feature.
4. A prompt may appear on your device asking for permission to enable USB debugging. Allow this access.
5. Once USB debugging is enabled, your Android device is ready to communicate with ADB.

Note: The exact steps may vary slightly depending on your device model and Android version.

### Onyx Devices

#### Light drivers, permissions

For Onyx devices running Android version 11 and above, enabling the Lights driver requires specific steps due to restrictions on non-SDK interfaces:

1. Check if the variable is set:
    ```bash
    adb shell settings get global hidden_api_policy
    ```

2. Set the permission to use non-SDK hidden API:
    ```bash
    adb shell settings put global hidden_api_policy 1
    ```

3. Execute only if the test fails or if you want to remove the permission:
    ```bash
    adb shell settings delete global hidden_api_policy
    ```

Note: After applying the permission changes in step 2, it is important to close and reopen KOReader for the changes to take effect.

## Tolino B300 devices (Shine 4, Vision 6, Epos 3)

These devices have a quirk with the E-ink controller: if `persist.mode.global` is not `0`, the driver will not function correctly. The official Tolino app sets this value to `8000`, but this can be reliably set back to `0` by going into the AOSP settings, scroll around to trigger a screen refresh, and then launching KOReader.

## Follow the device's orientation (auto-rotate)

KOReader on Android does not follow the accelerometer: it keeps the rotation set in Settings → Screen → Rotation ([#13038](https://github.com/koreader/koreader/issues/13038); native support is in progress in [#15507](https://github.com/koreader/koreader/pull/15507)). Until then, the third-party plugin [koreader-follow-rotation](https://github.com/6801318d8d/koreader-follow-rotation) makes KOReader turn with the device like other apps, with no rebuild, also on the F-Droid build: copy its `followrotation.koplugin` folder into `koreader/plugins/` and restart KOReader. The system rotation lock still works; while the plugin is enabled, KOReader's own Rotation menu no longer locks the orientation.

## Smoother scrolling in continuous mode

In continuous mode, a drag can feel slow to start and then jerky. Three causes:

- **Activation delay.** While the menus open with a swipe (Settings → Taps and gestures → Activate menu, by default "swipe and tap") or multiswipes are on, KOReader waits 500 ms before a drag scrolls. Set Settings → Taps and gestures → Scrolling → Activation delay to 0 ms. A swipe that opens a menu then moves the page for a moment before it snaps back.
- **Pan threshold.** A touch becomes a drag only after it has moved 35 density-independent pixels, about 7 mm on a 270 ppi tablet. Android's own scrolling views start after 8 (Android's touch slop).
- **Redraw cap.** Scrolling redraws at most 30 times per second on every non-eInk device ([#12947](https://github.com/koreader/koreader/issues/12947)): about 23 frames per second on a 120 Hz tablet.

Only the first has a setting. The third-party plugin [koreader-scroll-tuning](https://github.com/6801318d8d/koreader-scroll-tuning) lowers the pan threshold to 8 density-independent pixels (about 1.5 mm) and raises the redraw cap to 120 per second (56 frames per second on the same tablet). It also keeps a drag scrolling when the finger comes back past its starting height, where KOReader v2026.07.1 freezes the page for about half a second (fixed in the development version by [#16451](https://github.com/koreader/koreader/pull/16451)). It works on the F-Droid build too: copy its `scrolltuning.koplugin` folder into `koreader/plugins/` and restart KOReader.

## Other settings

**Enable USB debugging**: Apps > top right hamburger icon > App Management > USB Debug Mode: enable

**Enable orientation change within KOReader**: Apps > top right hamburger icon > App Management > Force to follow system orientation > KOReader: disable
