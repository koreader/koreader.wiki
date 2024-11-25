/!\ This plugin is platform-specific (PocketBook) and depends on obscure behavior from the stock system. As such, it may not behave as expected, and may cause various glitches, ranging from missing refreshes to weirder and harder to debug mishaps. See [#9493](https://github.com/koreader/koreader/issues/9493) for some context.

Help is very much wanted to rethink the whole thing in a sensible way (i.e., a `Device:standby()` method handled via the `AutoSuspend` plugin, see `Kobo` for a canonical implementation).

----

Put into standby on no input, wake up from standby on UI input.

# Settings

## Min input idle seconds
Initial delay period during which we won't standby

## Max input idle seconds
Input that happens further than N seconds since last input one reset delay back to `min`, a.k.a. _Min input idle seconds_

## Input window seconds
Additional time window to consider input contributing to standby delay

## Always standby if battery below
If battery is below this percent, make auto-standby aggressive again (disables scaling by `mul`, see below)

# Fixed settings

The following settings cannot be modified from the menus. It is however possible to modify these settings. To do so, simply edit this configuration file:

`<KOReader folder>/settings/autostandby.lua`

## `filter` (default value = 1)
Consider input only further than this many seconds apart

## `mul` (default value = 1.5)
Multiply the delay with each subsequent input that happens, scales up to max