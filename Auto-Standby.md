# Disclaimer

This plugin is platform-specific (PocketBook) and depends on obscure behavior from the stock system. As such, it may not behave as expected, and may cause various glitches, ranging from missing refreshes to weirder and harder to debug mishaps. See [#9493](https://github.com/koreader/koreader/issues/9493) for some context.

Help is very much wanted to rethink the whole thing in a sensible way (i.e., a `Device:standby()` method handled via the `AutoSuspend` plugin, see `Kobo` for a canonical implementation).

----

# Purpose of this plugin

The purpose of this plugin is to prevent a device from going into standby too early, in order to perform some automatic operations scheduled in the near future.

## Meaning of standby

When a device is idle (i.e. while staying on the current page and not interacting with it), it keeps consuming battery despite not necessarily having to refresh the screen. Indeed, it needs to constantly be ready to perform certain operations, such as:
* respond to a user interaction, e.g. press the screen or a physical button
* refresh a section of the screen, e.g. clock

In order to avoid draining too much battery when idle, certain devices go into a mode known as standby. Standby is a low consumption mode where the device waits for a user interaction. As an example, a PocketBook InkPad 3 device will consume 20 times less battery after entering standby mode

On some PocketBook devices, standby mode can be visualized by the power button LED, assuming the InkPad setting _Personalize > LED Indication_ is set to _On_:
* When the LED is on, the device is awake
* As soon as the device enters standby, the LED turns off

If this plugin is disabled (i.e. when _Tools > More tools > Plugin management > Auto Standby_ is unchecked), the device will instantly enter standby mode after each user interaction. To the contrary, if this plugin is enabled and standby is forbidden (i.e. when the [_Allow auto-standby_ setting](#allow-auto-standby) is unchecked), the device will never be allowed to enter standby mode.

## Distinction between standby mode and sleep mode

Standby mode should not be confused with sleep mode (a.k.a. screen lock a.k.a. "Zzzz" on PocketBook devices). Standby mode can be seen as a light sleep, while a device entering sleep mode is in some kind of deep sleep.

Sleep mode consumes very little battery but the device needs more time to wake up. Also, when entering sleep mode, the device will display the lock screen. Common ways to send a PocketBook device to sleep include:
* Pressing the power button
* Closing the case
* Leaving the device inactive for the duration configured in the _Saving Power > Auto screen lock_ InkPad setting

Contrary to standby mode, pressing the screen when the device is in sleep mode won't wake it up. Common ways to wake up from sleep mode include:
* Pressing the power button
* Opening the case

## Standby mode incompatibilities with KOReader

When idle (i.e. while staying on the same page) and depending on its configuration, KOReader will usually schedule several automatic operations for being performed in the near future. A common example is to refresh the status bar every minute (e.g. to actualize the clock and battery level). Another example is the Automatic dimmer that can be configured to dim the frontlight after a period of inactivity.

However, on devices that automatically go into standby mode when idle, KOReader is unable to perform these operations. Indeed, a device will only be waken up from standby by the next user interaction. Until then, it won't be able to perform any operation. For instance, when the device is in standby mode, KOReader won't be able to refresh the status bar every minute or to dim the frontlight after the period of inactivity.

## How the plugin works

The purpose of this plugin is to prevent the device from going to sleep too early, in order to provide enough time for KOReader to perform the automatic operations scheduled in the near future. Basically, it consists in defining a period following the last user interaction during which the device won't go to sleep.

When using this plugin, there's no guarantee that all the operations scheduled in the future will be performed. For instance, if the plugin configuration results into the device staying awake for 5 minutes after the last user interaction before it enters standby mode, KOReader will be able to automatically refresh the status bar during these 5 minutes, but after that it won't be able to refresh the status bar (at least not until the next user interaction/standby cycle).

For this reason, each KOReader user should configure this plugin based on their specific needs. It's very important to strike the right balance between:
* preventing the device from entering standby too early, in order to perform the desired automatic operations
* not letting the device awake for too long, in order not to drain the battery too much

See [Settings](#settings) and [Plugin usage examples](#plugin-usage-examples) sections below for more details.

# Settings

The _Auto Standby_ plugin settings can be found under _Settings > Device > Auto-standby settings_.

## Allow auto-standby

Allow the device to enter standby mode or not.

**Warning:** Not allowing a device to enter standby mode will result in extreme battery drain. Use this option with caution.

For example, below is a comparison of battery consumption made with a PocketBook InkPad 3 left idle for 4 hours:
* Device allowed to enter standby mode: 1% of battery used
* Device forbidden to enter standby mode: 20% of battery used

## Min input idle seconds
Initial delay period during which we won't standby

## Max input idle seconds
Input that happens further than N seconds since last input one reset delay back to `min`, a.k.a. _Min input idle seconds_

## Input window seconds
Additional time window to consider input contributing to standby delay

## Always standby if battery below
If battery is below this percent, make auto-standby aggressive again (disables scaling by `mul`, see below)

## Fixed settings

The following settings cannot be modified from the menus. It is however possible to modify these settings. To do so, simply edit this configuration file:

`<KOReader folder>/settings/autostandby.lua`

### `filter` (default value = 1)
Consider input only further than this many seconds apart

### `mul` (default value = 1.5)
Multiply the delay with each subsequent input that happens, scales up to max

# Plugin usage examples

## Dim the headlight after a period of inactivity

For the reasons mentioned above, the _Automatic dimmer_ plugin is incompatible with the standby mode. For this reason, in order to allow the plugin to dim the light after the specified period of inactivity, it is necessary to configure the _Auto Standby_ plugin in a way that it will prevent the device from entering standby before the dim operation has ended.

For instance, let's assume the _Automatic dimmer_ plugin is configured to start dimming the light after 10 minutes of inactivity and dim it for 5 seconds, e.g.:
* _Automatic dimmer idle time_ = 10
* _Automatic dimmer duration_ = 5

This means the light dimmer requires the device to **not** enter standby mode for at least 605 seconds:
* 600 seconds for the 10 minutes inactivity period
* 5 seconds for dimming the light

A possible configuration for the _Auto Standby_ plugin could be:
* _Min input idle seconds_ = 610, to give enough time for the dim operation to run before going into standby
* _Input window seconds_ = 0, to send the device to standby right after the standby timer is reached
* _Max input idle seconds_ = 610, since it should be >= `min` + `win`