A plugin is a folder named `<name>.koplugin` that adds features to KOReader. This page lists the plugins shipped with KOReader and some third-party plugins.

## Installing and managing plugins

- Built-in plugins are already in your installation. Enable or disable them under **Tools → More tools → Plugin management**; changes apply after a restart.
- To install a third-party plugin, copy its `*.koplugin` folder into the `koreader/plugins/` folder of your device (so that `koreader/plugins/<name>.koplugin/main.lua` exists) and restart KOReader. Follow the plugin's own README for setup.
- Third-party plugins are not maintained or reviewed by the KOReader team. Check each project's page for compatibility and support, and report problems to its author.
- To change behaviour without a plugin, see [[User patches]].

## Built-in plugins

Descriptions follow each plugin's `_meta.lua` in [`plugins/`](https://github.com/koreader/koreader/tree/master/plugins) on master. Where this wiki has a page, the name links to it.

| Plugin | What it does |
| --- | --- |
| [Archive viewer](ZIP) | Explore the content of zip archives. |
| [Auto standby](Auto-Standby) | Put the device into standby on no input and wake it up on UI input. |
| [Auto power save](Auto-suspend) | Put the device into standby, suspend or power off after a period of inactivity. |
| Automatic dimmer (`autodim`) | Dim the frontlight after a period of inactivity. |
| Auto warmth and night mode (`autowarmth`) | Set frontlight warmth and night mode automatically. |
| Autoturn | Turn pages automatically after a set time. |
| [Battery statistics](Battery-statistics) | Collect and display battery statistics. |
| Book shortcuts | Assign a book shortcut to a gesture. |
| [Calibre](calibre) | Send documents from a calibre library over Wi-Fi and search calibre metadata. See also [[Calibre wireless connection]]. |
| Cloud storage | Access cloud storage. |
| [Cover browser](Cover-browser) | Alternative display modes for the file browser and history. |
| [Cover image](Coverimage) | Store the cover image of the current book to a file. |
| [Tweak document settings by directory](Tweak-document-settings-by-directory) | Tweak document settings before a document is loaded, based on external factors. |
| [Export highlights](Highlight-export) | Export highlights and notes. |
| External keyboard | Manage USB OTG and configure an external keyboard. |
| [Gestures](KOReader-Gestures) | Gesture support. |
| Hello | A debugging plugin. |
| Hotkeys | Custom shortcuts for devices with physical keys. |
| HTTP KOReader Inspector | Browse KOReader internal objects over HTTP. Aimed at developers; enable it only on networks you trust. |
| [Japanese support](Japanese-Support) | Yomichan-style deinflection and text scanning for dictionary lookups. |
| [Keep alive](Keep-alive) | Keep the device awake to prevent automatic Wi-Fi disconnects. |
| [Progress sync](Progress-sync) (`kosync`) | Synchronize reading progress to a server across your devices. |
| Move to archive | Move or copy the current book to the archive folder. |
| [News downloader](News-downloader) | Retrieve RSS and Atom entries and save them as HTML files. |
| [OPDS](OPDS-support) | Download books from online catalogs. |
| [Perception expander](Perception-Expander-plugin) | Two vertical lines over the text to help reading speed. |
| [[Profiles]] | Combine several settings into switchable profiles. |
| QR from clipboard | Generate a QR code from the clipboard content. |
| [Read timer](Read-timer) | Show an alarm after a specified amount of time. |
| [Reading statistics](Statistics-plugin) | Keep and display your reading statistics. |
| [[SSH]] | Connect to the device and transfer files using SSH. |
| [System statistics](System-statistics) | Show system statistics. |
| [Terminal emulator](Terminal-emulator) | KOReader's terminal emulator. |
| Text editor | A basic editor for small changes to plain text files. |
| [Time sync](Time-sync) | Synchronize the device time with NTP servers. |
| [Vocabulary builder](Vocabulary-builder) | Process dictionary lookups and review them with spaced repetition. |
| [[Wallabag]] | Synchronize articles with a Wallabag server. |

Other pages related to plugins: [Auto frontlight](Auto-frontlight), [Background runner](Background-runner), [Frontlight gesture controller](Frontlight-gesture-controller), [[Send2Ebook]], [[Goodreads]] (deprecated).

## Third-party plugins

Star counts and last-push dates are those of the GitHub repositories on 2026-12-13. The descriptions summarise each project's own description or README; follow the link for details, requirements and supported devices.

### Dictionary, AI and language

| Plugin | What it does | Link |
| --- | --- | --- |
| AI Dictionary | Context-aware AI lookups using the book's context: Dictionary (definition with pronunciation, example, synonyms, etymology), Explain (concepts, characters, places) and Simplify. Optional translation line, Wikipedia images, vocabulary report from your lookups and Word Sense annotations. Pronunciation on Android. Works with any OpenAI-compatible endpoint (OpenAI, OpenRouter, ...); you supply the API key. | [ai-dictionary-koreader](https://github.com/SahandMalaei/ai-dictionary-koreader) |
| KOAssistant | An AI assistant integrated into KOReader. | [koassistant.koplugin](https://github.com/zeeyado/koassistant.koplugin) |
| Anki | Generate Anki cards for words looked up in the internal dictionary. | [anki.koplugin](https://github.com/Ajatt-Tools/anki.koplugin) |
| Floating Dictionary | A lightweight floating dictionary shown instead of the full dictionary popup. | [Floating-Dictionary.koplugin](https://github.com/DisastrousPatience83/Floating-Dictionary.koplugin) |
| Foot-cream | Converts measurements in the text to units you understand. | [foot-cream](https://github.com/Fank1/foot-cream) |

### Libraries, sync and online services

| Plugin | What it does | Link |
| --- | --- | --- |
| Z-library | Search and download from Z-library. | [zlibrary.koplugin](https://github.com/ZlibraryKO/zlibrary.koplugin) |
| OPDS Plus | Enhanced OPDS catalog browser with cover display and grid/list views. | [opds_plus.koplugin](https://github.com/greywolf1499/opds_plus.koplugin) |
| Readeck | Access a Readeck server. | [readeck.koplugin](https://github.com/iceyear/readeck.koplugin) |
| Miniflux | Read the entries of a Miniflux RSS instance, with offline capability. | [miniflux.koplugin](https://github.com/AlgusDark/miniflux.koplugin) |
| RSS reader | RSS reader with accounts, local feeds and offline reading. | [rssreader.koplugin](https://github.com/omer-faruq/rssreader.koplugin) |
| Readwise Reader | Plugin for Readwise Reader. | [readwisereader.koplugin](https://github.com/Endle/readwisereader.koplugin) |
| Zotero | Display a Zotero collection. | [zotero.koplugin](https://github.com/stelzch/zotero.koplugin) |
| Highlight sync | Sync highlights, notes and bookmarks across devices through cloud storage such as WebDAV or Dropbox. | [highlightsync.koplugin](https://github.com/gitalexcampos/highlightsync.koplugin) |
| Annotation sync | Background sync of highlights, notes, bookmarks and reading progress across devices. | [AnnotationSync.koplugin](https://github.com/dani84bs/AnnotationSync.koplugin) |
| WeRead | Read WeChat Reading (微信读书) books and articles, with progress sync. | [weread.koplugin](https://github.com/finlater/weread.koplugin) |

### Interface and appearance

| Plugin | What it does | Link |
| --- | --- | --- |
| SimpleUI | Customizable home screen, bottom navigation bar, top bar and modules. | [simpleui.koplugin](https://github.com/doctorhetfield-cmd/simpleui.koplugin) |
| Bookends | Configurable text overlays with tokens, icons and presets. | [bookends.koplugin](https://github.com/AndyHazz/bookends.koplugin) |
| Appearance | Color options for the interface and books, themes. | [appearance.koplugin](https://github.com/Euphoriyy/appearance.koplugin) |
| Customisable sleep screen | Show reading stats and book info on the sleep screen, with presets. | [customisablesleepscreen.koplugin](https://github.com/pxlflux/customisablesleepscreen.koplugin) |
| Reading insights | Full-screen overview of reading history from the statistics database. | [readinginsights.koplugin](https://github.com/peterboda236/readinginsights.koplugin) |
| Menu customizer | Hide menus and plugins to simplify KOReader. | [Koreader-Menu-customizer](https://github.com/JoeBumm/Koreader-Menu-customizer) |
| Screen lock PIN | Protect KOReader with a PIN. | [koreader-screenlockpin](https://github.com/oleasteo/koreader-screenlockpin) |
| Follow device rotation (Android) | The screen follows the device orientation. | [koreader-follow-rotation](https://github.com/6801318d8d/koreader-follow-rotation) |
| Scroll tuning (Android) | Smoother continuous-mode scrolling. | [koreader-scroll-tuning](https://github.com/6801318d8d/koreader-scroll-tuning) |

### Comics and manga, notes, tools

| Plugin | What it does | Link |
| --- | --- | --- |
| Comic reader | Tools for reading comics or any paged document. | [comicreader.koplugin](https://github.com/KORComic/comicreader.koplugin) |
| PanelsPlus | Panel-by-panel reading of manga and comics with auto-zoom. | [PanelsPlus](https://github.com/KristanLaimon/PanelsPlus) |
| Ink Away | Drawing, notebooks and ink annotations on documents. | [ink-away.koplugin](https://github.com/EmirErtorer/ink-away.koplugin) |
| Glimpse | Peek at maps, family trees and other reference images from anywhere in a book without losing your position. | [glimpse](https://github.com/Fank1/glimpse) |
| Audiobook | Text-to-speech support. | [audiobook.koplugin](https://github.com/stradichenko/audiobook.koplugin) |
| Tailscale | A Tailscale client for reaching services across networks. | [koreader-tailscale](https://github.com/victoria-riley-barnett/koreader-tailscale) |
| File sync | Wireless file manager. | [filesync.koplugin](https://github.com/abrahamnm/filesync.koplugin) |
| App store | Discover, install and update community plugins and user patches from the device. | [appstore.koplugin](https://github.com/omer-faruq/appstore.koplugin) |
| Updates manager | Manage updates of patches and plugins from several GitHub repositories. | [updatesmanager.koplugin](https://github.com/advokatb/updatesmanager.koplugin) |

## Adding a plugin to this list

The wiki is edited like any other page. To add a plugin, give it a one-line factual description and a link to its repository. Please list only plugins that work with current KOReader and are still maintained, and put the plugin in the category that fits best.
