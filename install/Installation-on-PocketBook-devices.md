## Notice

These are instructions for devices running Pocketbook OS (based on Linux). If your Pocketbook is running Android please [use this instead](https://github.com/koreader/koreader/wiki/Installation-on-Android-devices)

## Installation
You need to obtain a recent PocketBook package from [the releases page](https://github.com/koreader/koreader/releases). Then unzip the archive on your computer. There will be two directories in the unzipped directory, namely `applications` and `system`.

Copy and merge both the `applications` and `system` directories into your PocketBook's USB root directory

## Run KOReader

On the PocketBook home screen, click on Apps, scroll down to USER'S and click on `@koreader`.

### Integration with PocketBook OS (optional)

You can associate the file extensions you want to open in KOReader directly from Pocketbook home/library.

1. Run KOReader
2. Open the main menu
3. Go to "Gear" → Device → Associate file extensions.

Choose the formats you want. You can enable all if you wish but **remember** that associating either `svg` or `log` files will expose a lot of internal KOReader files in your home. **Most people will want to avoid that**.

### Other tweaks

It is possible to customize Pocketbook OS in different manners. Some of which might be useful for some KOReader users.
If you're interested have a look at https://github.com/jjrrw174/PocketBook-Desktop-and-App-Customizations

**Note:** these changes are not supported here, so feel free to ask in the repo linked above.

### Known issues

On some devices a firmware update will remove KOReader launcher icon. To solve it see https://github.com/koreader/koreader/issues/12143#issuecomment-2507825532

As of May 18th 2026 it is not possible to make KOreader run on PocketBook InkPad One because it has a different type of processor and 64 bit architecture. Unlike all other PocketBook readers that run on 32bit allwinner InkPad One runs on Rockchip RK3566. It looks like devices with firmware with number 6.10,xyz can run KOreader and devices with firmware number 6.11.xyz can't yet. 
