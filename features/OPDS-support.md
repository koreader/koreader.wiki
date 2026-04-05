This plugin adds an OPDS browser to the filemanager, which lets you browse public online OPDS catalogs and download ebooks from these. You can even add your own custom OPDS server. An overview of OPDS catalogs can be found in the [MobileRead Wiki](https://wiki.mobileread.com/wiki/OPDS).  

There is an option to enable synchronizing with OPDS servers. Servers must be sorted by new. This can be done by adding a custom catalog that is sorted by new, or adding a sub-catalog (for example: selecting "Standard Ebooks" -> "Newest Standard Ebooks" then clicking the "plus" icon to add the sub-catalog to the main list).   

A catalog can also have Sync enabled, which will allow it to be synchronized using the "Sync all" button in the menu accessed via the "plus" icon.

Configurable global sync settings include:
- Max number of files to sync — The number of books to download from each catalog when performing any syncing. Defaults to 50
- File types to sync — A comma-separated list of accepted filetypes to download while syncing. Defaults to allow all file types with an empty string. 
- Sync folder — Destination folder for files downloaded via sync feature. Must be set to perform any sync. 

There is also a downloads list that can be added to by holding down on a desired filetype on a specific book in any catalog. The list can be downloaded later either individually or as a whole. These files are downloaded according to the settings specified when they were added to the list, not the most up-to-date settings.

**Note**: In order to access an OPDS catalog search you have to go to:
1. file browser (the OPDS catalog button is not available in book reading mode)
2. "magnifying glass" toolbar icon
3. OPDS menu item

[![OPDS catalog](https://github.com/koreader/koreader/wiki/screenshots/screenshot_opds.png)](https://github.com/koreader/koreader/wiki/screenshots/screenshot_opds.png)

[![OPDS catalog](https://github.com/koreader/koreader/wiki/screenshots/screenshot_opds_server.png)](https://github.com/koreader/koreader/wiki/screenshots/screenshot_opds_server.png)



**How to access your own Calibre library on your wifi network using OPDS**
<BR>
<BR>
1 In Calibre:
Connect/Share > Start Content Server
<BR>
-a) Note the address and port
<BR><BR>
2. In KOReader go to Search (magnifying glass) > OPDS Catalog
<BR><BR>
3. Click the icon in the top left to Add a new catalog
<BR><BR>
4. Enter the following:
<BR>
- Calibre host: the address shown in Calibre (at 1a)
- Port: the port (at 1a)
- Username/password if necessary
<BR>
5. Tap on LOCAL CALIBRE LIBRARY again. You will see a list of parameters that will match various parameters in your Calibre library - including custom columns you created yourself. On newer version, there is an top-left plus sign button, tap on it, provide your favorite connection name and also provide URL to Calibre server content host. E.g.: "http://192.168.10.123:8080/opds.

Note: if you are using [calibre-web](https://github.com/janeczku/calibre-web), you may need to make sure you have a trailing slash after `opds`, like `http://192.168.10.123:8080/opds/`


Eg.<BR>
- By Newest<BR>
- By Title<BR>
- By Authors<BR>
- By Tags<BR>
- By [your custom parameter]<BR>
<BR><BR>
6. By tapping on one of these you will see the books that match that parameter
<BR><BR>
7. Tapping on a book will bring up a dialog to allow you to download it

## Notes

If either of these are running, it is not a problem:
 * KOReader: the wireless connection (via Tools > Connect)
 * Calibre: Connect/Share > 'Wireless device connection'

If Calibre is set to require authentication, it must use "basic" authentication, not "digest" authentication.  Digest authentication is the default for unencrypted communications, but KOReader doesn't support digest authentication.  See [issue #3953](https://github.com/koreader/koreader/issues/3953).  **Warning**: Unencrypted basic authentication is *insecure*.  Anyone who can inspect your network traffic will be able to see your password.  Only use basic authentication with SSL or when it's only run on a completely-trusted network without being exposed to the Internet.