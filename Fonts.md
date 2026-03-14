KOReader has some built-in fonts, and you can also install your own fonts.

## Installing Fonts

You *must* use `.ttf` [TrueType](https://en.wikipedia.org/wiki/TrueType) or `.otf` [OpenType](https://en.wikipedia.org/wiki/OpenType). The `.pfb` and `.pfa` formats are also supported. You cannot use `.woff`, `.woff2`, `.eot`, `.svg` or other font types.

Also, when adding fonts, they can be in many different types (i.e. different file names). Very useful info about which font types (i.e. file names) to use  can be found [here](https://github.com/koreader/koreader/issues/4174#issuecomment-698520071).

### Android
On Android devices, copy the `.ttf` font file to:

`/koreader/fonts/`

You may need to create the `/fonts/` directory

### PocketBook

For each font, make a directory in `/applications/koreader/fonts/` and copy the `.ttf` file(s) there.

### Kobo

For each font, make a directory in `/.adds/koreader/fonts/` and copy the `.ttf` file(s) there.

### Desktop

To use a custom font on desktop, install the font to your system, then toggle the Use System Fonts option under font settings.

## Recommended fonts

* [Chareink](https://www.mobileread.com/forums/showthread.php?t=184056) is a Serif font specifically designed for eInk devices.
* [Fanwood](https://www.theleagueofmoveabletype.com/fanwood) is tailored to increase readability on eInk screens.
* [Andika](https://software.sil.org/andika/download/) features clear, simply designed letters. Ideal for people learning to read.
* [Charis](https://software.sil.org/charis/) a Unicode-based font family that supports the wide range of languages that use the Latin and Cyrillic scripts. It is specially designed to make long texts pleasant and easy to read, even in less than ideal reproduction and display environments.

## Where to get more fonts

* [FontSquirrel](https://www.fontsquirrel.com/)
* [Google Fonts](https://fonts.google.com/)
* [League of Moveable Type](https://www.theleagueofmoveabletype.com/)
* [Font Library](https://fontlibrary.org/en)
* [Velvetyne](https://velvetyne.fr/)
* [WP Fonts](https://github.com/Chairzard/WP-Fonts) is a repository of fonts which are modified to include small-caps, for use with KOReader.