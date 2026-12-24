# Overview
It is possible to add or change some provided features in KOReader by user patches (introduced in https://github.com/koreader/koreader/pull/9104).

For implementing or applying such patches only limited support _might_ be given by the KOReader developers.

# Installation
It is necessary to create a subfolder named `patches` in the `koreader` folder. (On Android this folder is located on the SD-card.)

The patch can than be put into a file in `koreader\patches`. The content of the file has to be `Lua` code and the extension of the file as to be `.lua`

The name of a patch has to start witch a number followed by a minus (`1234-name-of-the-patch.lua`).

The execution time of a patch is determined by the first digit of the number in the patch name. If there are several patches starting with the same digit, the execution order is the natural order (`1`<`10`<`11`<`12`<`13`<...<`109`<...<`10010`).

Names starting with:
* `0` are executed very early and only once after an update,
* `1` are executed very early on every start of KOReader (but after `0` if applicable),
* `2` are executed after UIManager is ready on every start of KOReader,
* `3-7` reserved
* `8` are executed before exit and before settings get saved,
* `9` are executed right before exit.

# Known limitations
* On Android user patches don't work in the [FDroid version of KOReader](https://f-droid.org/en/packages/org.koreader.launcher.fdroid/). The package id for such version is `org.koreader.launcher.fdroid` and it is installed either from FDroid application or using the apk file available at the mentioned page. You have to manually install the release version that has the package id `org.koreader.launcher`

# [View issues to see recent patches not yet on the Notable patches list](https://github.com/koreader/koreader/issues?q=+label%3A%22User+patch+available%22+)

# Notable patches
## Device independent
* [2-cre-rotate-japanese-book.lua](https://gist.githubusercontent.com/equwal/28561ed2b44e28989291a9ca367422fc/raw/c20b9987f1fad6964966a0878b9b99c153d39fea/2-cre-rotate-japanese-book.lua): Formats books vertically for Japanese, Chinese etc. The fonts are not rotated -- you need to rotate the font itself. This is usually done with fontforge. [One script that can do it is tategakifont](https://github.com/MyK00L/tategakifont). This solution is hacky and user edits to the patch are recommended. [#11469](https://github.com/koreader/koreader/issues/11469)
* [2-custom-sort.lua](https://gist.github.com/wfdewith/978e4f8e09f481a480cb1bf645e8d518): An example of what you can do with custom file sorting algorithms.
* [2-dict-auto-copy-current-definition.lua](https://gist.githubusercontent.com/equwal/1de4816b70dfbed95ba0ae8b3e87bd48/raw/c31239609fab68d2fd4a9a2fc35a9b400055524a/2-dict-auto-copy-current-definition.lua): Possibility to share and/or copy into the clipboard dictionary definitions. [#9336](https://github.com/koreader/koreader/issues/9336)
* [2-dict-book-language.lua](https://gist.github.com/benoitperrin/f0683940c94228e87dc75065a5b50b7e): In a book that declares its language, the dictionaries for this language come first. [#9410](https://github.com/koreader/koreader/issues/9410)
* [2-infomessage-opening-filemanager.lua](https://gist.github.com/noxhirsch/47d0cb4ee35980ec3c5bc4fc6f2afd2a) Show InfoMessage while opening the filemanager [#12281](https://github.com/koreader/koreader/issues/12281)
* [2-limit-crashlog-size.lua](https://gist.github.com/zwim/9896498977c8eeb679b516059e752de7): Limits the size of the `crash.log` file (if available on the platform), can be of interest when verbose debugging is enabled.
* [2-movable-not-movable.lua](https://gist.githubusercontent.com/equwal/6f39b71af18663dbbe6a7d63f61bae6f/raw/6292a2535c5962aa2c455f5690e9d1c31c144572/2-movable-not-movable.lua): Disable floating window movement? [#9646](https://github.com/koreader/koreader/discussions/9646)
* [2-no-jump-in-flipping-mode.lua](https://gist.githubusercontent.com/equwal/612eab3221f312f5d7744d5358251bcb/raw/2f61108672a7198322e711d827b69e87097272e6/2-no-jump-in-flipping-mode.lua): Is it possbile to disable touch (navigate) property of the progress bar? [#9277](https://github.com/koreader/koreader/issues/9277)
* [2-no-keyboard-shortcuts.lua](https://gist.github.com/zwim/e5f9a12922f645fdf390faaadfeb5ac7): Disable keyboard shortcuts on devices with keyboard (like the emulator). [#10177](https://github.com/koreader/koreader/issues/10177)
* [2-opening-message.lua](https://gist.github.com/benoitperrin/929651bafcb273e5b04edc0b25945a1c): Customizes the "Opening file" message: book title, authors, series or file name. [#16574](https://github.com/koreader/koreader/issues/16574)
* [2-overlap_arrow_32.lua](https://gist.githubusercontent.com/equwal/6fddf7d93fafb1d4ffbec1f9a5558b32/raw/b5aa4ef880850e175b597b7895f007ae2abcdd41/2-overlap_arrow_32.lua):  How can I modify arrow of page overlap function? [#9181](https://github.com/koreader/koreader/issues/9181)
* [2-TOC-title-patch.lua](https://gist.github.com/zwim/1edcd34ef8a59166f203d5ee8c08f7e3): adds a button in the table of contents to toggle between the book name and `Table of contents`. The selection is book specific, this was the origin of developing user-patches (thanks to @poire-z).
* [2-touchmenu-update-clock.lua](https://gist.github.com/zwim/40ab3866bee35f414feed95d1717e4c1): Enable updating clock and battery state in the touchmenu every minute.
* [2-translator-http-override.lua](https://gist.githubusercontent.com/equwal/865272f14ec6aaae2766d9438e3e7bfc/raw/f89b040a01d9013a184bfb80ad17e55317d804ab/2-translator-http-override.lua): Translation has not been available in China since about one day ago [#9574](https://github.com/koreader/koreader/issues/9574)
* [2-sleep-overlay.lua](https://github.com/omer-faruq/koreader-user-patches/blob/main/2-sleep-overlay.lua): combines your transparent image with the current wallpaper image ( book cover, etc) to use as the wallpaper
* [2-exclude-books-from-wallpaper-cover-mode.lua](https://github.com/omer-faruq/koreader-user-patches/blob/main/2-exclude-books-from-wallpaper-cover-mode.lua): to set custom screensaver for only specific books
* [2-book-receipt-shortcut-and-lockscreen.lua](https://github.com/omer-faruq/koreader-user-patches/blob/main/2-book-receipt-shortcut-and-lockscreen.lua): Displays reading progress in a visual "receipt" format showing book/chapter progress, estimated time remaining, and book cover.
* [2-dim-during-refresh.lua](https://github.com/Euphoriyy/KOReader.patches/blob/master/2-dim-during-refresh.lua): Dims the frontlight during refreshes in night mode to prevent bright white flashes from being shown.


## Device specific

### Kobo
* [2-disable-hw-invert.lua](https://gist.github.com/NiLuJe/4be737eb123cf1199590b626be131345): disables hardware inversion for nightmode, in case it's unreliable on your device (generally, *really* old devices).
* [2-toggle-usbnet.lua](https://gist.github.com/zwim/b0d46fa83d9dbb853324f3e0c17562b5): adds an entry in the `Network` menu to toggle usbnet.