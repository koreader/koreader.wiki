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

## `mul` (fixed setting that cannot be modified, value = 1.5)
Multiply the delay with each subsequent input that happens, scales up to max