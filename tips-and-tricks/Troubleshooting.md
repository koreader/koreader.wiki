### 1. My Kindle keeps "rebooting" after some page turns in reflowing mode for some PDF files.
A: The Kindle devices have limited free RAM leaving for Koreader. And reflowing requires heavy image manipulation which is memory demanding especially when font size is set too large. And background rendering (hinting) may take up last bit of spare RAM. One solution to this problem is decreasing default hinting page number to restrain background rendering activity. For more info about setting hinting number please refer the `DHINTCOUNT` entry in [[Change defaults]].

### 2. change you screenshot save directory (改变Koreader截屏保存位置）
A: modify in the screenshoter.lua file ,which location is /koreader/frontend/ui/widget/.

### 3. My Kobo device keeps freezing.
A: This seems to happen on the Libra 2/Nia/Clara 2E. Try disabling "auto refresh" on the Status Bar, as well as disabling all notifications under the "Screen" menu. This seems to reduce the frequency of freezing.

This is discussed at length at [#9806](https://github.com/koreader/koreader/issues/9806#issuecomment-1404222457)
