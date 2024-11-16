# What is key mapping?

KoReader supports key mapping, i.e. associate different actions to physical buttons (for devices such as Kobo, PocketBook, etc.).

# How does key mapping work?

You need to create the file (if it doesn't already exist) `koreader/settings/event_map.lua`. There you can edit key bindings. For each button, an integer key is associated to an event. The format of the file is as follows:
```
return {
   [<Integer key for button A>] = "<Event X>",
   [<Integer key for button B>] = "<Event Y>",
   [<Integer key for button C>] = "<Event Z>",
   ...
}
```

## How to find the key associated to each physical button?

Each vendor defines its own set of keys associated to the physical buttons. See vendor specific examples below.

A more generic way is to check the logs associated with pressing button events.

### Kobo devices

The keys for Kobo devices can be found in [`frontend/device/kobo/device.lua`](https://github.com/koreader/koreader/blob/ea424e621ea88ef0519e86112b0373adb5b6efa2/frontend/device/kobo/device.lua#L243-L250):
```
        event_map = {
            [59] = "SleepCover",
            [90] = "LightButton",
            [102] = "Home",
            [116] = "Power",
            [193] = "RPgBack",
            [194] = "RPgFwd",
        },
```

For instance:
* the key `102` corresponds to the _Home_ button
* the key `193` corresponds to the _Back_ button
* etc.

### PocketBook devices

For PocketBook devices, the keys used in [`frontend/device/pocketbook/device.lua`](https://github.com/koreader/koreader/blob/fd3727274b44a7ba6531aa778189e0ab3a6e05fa/frontend/device/pocketbook/device.lua#L191-L200) are defined in [`ffi/inkview_h.lua`](https://github.com/koreader/koreader-base/blob/8d469790473a5986db02a4f4535a1a49751b6ff9/ffi/inkview_h.lua#L818-827) (which can be found under the [koreader/koreader-base](https://github.com/koreader/koreader-base) project):
```
        event_map = setmetatable({
            [C.KEY_HOME] = "Home",
            [C.KEY_MENU] = "Menu",
            [C.KEY_PREV] = "LPgBack",
            [C.KEY_NEXT] = "LPgFwd",
            [C.KEY_UP] = "Up",
            [C.KEY_DOWN] = "Down",
            [C.KEY_LEFT] = "Left",
            [C.KEY_RIGHT] = "Right",
            [C.KEY_OK] = "Press",
        },
```
```
static const int KEY_OK = 10;
static const int KEY_UP = 17;
static const int KEY_DOWN = 18;
static const int KEY_LEFT = 19;
static const int KEY_RIGHT = 20;
static const int KEY_MINUS = 21;
static const int KEY_PLUS = 22;
static const int KEY_MENU = 23;
static const int KEY_PREV = 24;
static const int KEY_NEXT = 25;
static const int KEY_HOME = 26;
```

### How to find the keys in the logs?

1. Enable the verbose logs
  - Check Settings > More tools > Developer options > Enable debug logging
  - Check Settings > More tools > Developer options > Enable verbose debug logging
2. Press each button on your device
3. Open the `koreader/crash.log` file
4. Search for lines with the following pattern: `DEBUG key event`

For instance, pressing the _Menu_, _Previous page_, _Next page_ and _Home_ buttons on a PocketBook device generates the following lines in the log file:
```
...
11/16/24-11:12:45 DEBUG key event => code: 23 (Menu), value: 1, time: 1731751992.873064 
...
11/16/24-11:12:40 DEBUG key event => code: 24 (LPgBack), value: 1, time: 1731751987.199226 
...
11/16/24-11:12:41 DEBUG key event => code: 25 (LPgFwd), value: 1, time: 1731751988.055044 
...
11/16/24-11:12:53 DEBUG key event => code: 26 (Home), value: 1, time: 1731752000.164119 
```

# Key mapping use-cases

## Inverting page turn buttons

A common use-case for changing key mapping is to invert the _Next page_ and _Previous page_ buttons.

**Important note:** recent versions of KoReader have a built-in feature for inverting page turn buttons (under Settings > Navigation > Physical buttons > Invert page turn buttons), so this key mapping trick is now obsolete.

For inverting page turn buttons, simply swap the keys associated with the `"RPgBack"` and `"RPgFwd"` events.

Kobo example:
```
return {
            [194] = "RPgBack",
            [193] = "RPgFwd",
 }
```

More info on this can be found [here](https://github.com/koreader/koreader/issues/4446).

## Replace _Esc_ action with the old _Backspace_ action on ReaderBack

One example is shown [here,](https://github.com/koreader/koreader/pull/3862#issue-181100453) with example below:
```
return {
   [42] = "Back"
}
```

## Complex use-cases (for advanced users)

`event_map.lua` is limited to associating predefined actions with each button. It is however possible to create customized actions, but this requires patching the KoReader code. See [this discussion](https://github.com/koreader/koreader/issues/9695#issuecomment-2476920164) for more details.