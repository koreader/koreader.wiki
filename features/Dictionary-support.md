### How to lookup a word

KOReader supports dictionary lookup in EPUB and PDF/DJVU documents.
To select a phrase for the dictionary or Wikipedia, simply hold on a word or, hold and drag to select multiple words for other functions.

[![Dictionary lookup](https://github.com/koreader/koreader/wiki/screenshots/dictionary_lookup.png)](https://github.com/koreader/koreader/wiki/screenshots/dictionary_lookup.png)

### How to install a dictionary

To use the dictionary lookup function, you first need to install one or more dictionaries in the [StarDict](https://en.wikipedia.org/wiki/StarDict) format. 

The StarDict-format dictionary files have suffixes `*.idx`, `*.ifo` or `*.ifo.gz`, `*.dict` or `*.dict.dz`.

The dictionaries need to be installed into one of these directories:
  * `/sdcard/koreader/data/dict` directory for Android
  * `/mnt/private/koreader/data/dict` for Cervantes
  * `koreader/data/dict` directory for Kindle
  * `.adds/koreader/data/dict/` directory for Kobo
  * `applications/koreader/data/dict` directory for Pocketbook
  * `$HOME/.config/koreader/data/dict` directory for Linux
  * `$HOME/Library/Application Support/koreader/data/dict` directory for macOS

Since *v2020.04* you can override the directory where dictionaries are installed. This is useful if your device has more than one application that can read StarDict dictionaries to avoid duplicates. To do so, you'll need to add the full path to `defaults.custom.lua`. For example: `STARDICT_DATA_DIR = "/mnt/onboard/.adds/vlasovsoft/dictionary"`.

### Where to find dictionaries
You can download dictionaries from the internet within KOReader as shown [here.](https://github.com/koreader/koreader/wiki/Dictionary-download)

- The [**reader.dict**](https://www.reader-dict.com) (ex "BoboTiG/ebook-reader-dict") project provides StarDict dumps of [Wiktionary](https://www.wiktionary.org/) dictionaries. The monolingual versions are free, the bilingual ones are paid.
- [inkdict](https://github.com/6801318d8d/inkdict), a fork of reader.dict, provides free monolingual and bilingual StarDict dictionaries built from [Wiktionary](https://www.wiktionary.org/) dumps, for 30 languages and the pairs among them (for example English words explained in Italian, from the Italian Wiktionary), rebuilt with each new dump: [download the ready-made dictionaries](https://github.com/6801318d8d/inkdict#ready-made-dictionaries). It can also build them on your own computer, with a graphical interface for Windows and Linux.
- [ai-dictionary-koreader](https://github.com/SahandMalaei/ai-dictionary-koreader) provides AI-enhanced explanations, simplifications, and definitions. You need an OpenAI compatible endpoint. Not a dictionary in the technical sense but a plugin, so follow the installation instructions in that repo, not the ones here.
- The [WikDict](https://www.wikdict.com) project provides free bilingual dictionaries based on [Wiktionary](https://www.wiktionary.org/) for a lot of language pairs. StarDict versions can be [downloaded from here](https://download.wikdict.com/dictionaries/stardict/).
- [wiktionary_stardict](https://xxyzz.github.io/wiktionary_stardict/): Monolingual and bilingual dictionaries based on Wiktionary. Updated monthly.
- [koreader-dicts](https://danielgregorini.github.io/koreader-dicts) provides free bilingual and monolingual StarDict dictionaries for 16 languages, built from WordNet, the Open Multilingual Wordnet and Wiktionary, with inflected forms indexed and measured coverage for every dictionary.
- The [DictInfo](https://www.dictinfo.com/) website provides outdated monolingual dictionaries based on [Wiktionary](https://www.wiktionary.org/).
- The [Firedict site](https://tuxor1337.frama.io/firedict/dictionaries.html) contains a list of freely available dictionaries.
- [Fictionaries](https://fictionary.gumroad.com/) provides dictionaries for various speculative fiction books and series.
- [World Factbooks Archive](https://github.com/MilkMp/CIA-World-Factbooks-Archive-1990-2025) provides 36 years of CIA's World Factbook dictionaries in StarDict format.
- [DPD](https://github.com/digitalpalidictionary/dpd-db) provides high quality Pāḷi-to-English dictionary in multiple formats including Stardict. They also provide other Pāḷi, Sanskrit, and Sinhala language dictionaries [here](https://github.com/digitalpalidictionary/other-dictionaries).
- [Ordbøkene for lesebrett](https://github.com/sinic/ordboekene-for-lesebrett) provides StarDict versions of high quality monolingual Norwegian dictionaries for Bokmål and Nynorsk.
- [Greenfield New Testament Greek-English Lexicon](https://github.com/open-greek/greenfield-nt-lexicon/releases/latest) provides a public-domain Greek-to-English StarDict dictionary with 5,334 headwords.
- The [StarWiki](https://github.com/oneorseveralcats/starwiki) project provides the introduction section of Wikipedia articles in StarDict format for the top 1 million articles in a growing list of languages.

**Abandoned**

- The [`Vuizur/Wiktionary-Dictionaries`](https://github.com/Vuizur/Wiktionary-Dictionaries) repository contains dictionaries based on [Wiktionary](https://www.wiktionary.org/) from many languages to English, including English-English.

### Tools to create StarDict format dictionaries

- One can convert between different dictionaries formats using [PyGlossary](https://github.com/ilius/pyglossary).
- It is also possible to convert [dict.cc](https://www.dict.cc/) dictionaries to the StarDict format with [dictcc-stardict](https://github.com/Linus789/dictcc-stardict).
- Some freely available dictionaries can be converted to the StarDict format with [stardicter](https://blog.cihar.com/archives/2017/01/27/stardicter-011/). See also [wiktionary-to-stardict](https://gitlab.com/artefact2/wiktionary-to-stardict).
- You can convert OPF or EPUB to StarDict via [Kindling](https://github.com/ciscoriordan/kindling#stardict-export).
- You may also be able to use `DICT` files used by the [standard dictd daemon](https://manpages.debian.org/dictd) and the related [dict packages](https://packages.debian.org/search?keywords=dict-) that contain `.dict` files. Those files can be converted to `stardict` format using the `/usr/lib/stardict-tools/dictd2dic` command provided in the `stardict-tools` package, although it seems to fail to create the necessary metadata files like the `.ifo` file.

### HTML encoding within StarDict dictionaries supported

You can use HTML encoded dictionaries, as described [here.](https://github.com/koreader/koreader/pull/3573)

Also, dictionaries can be tweaked with a custom CSS file, as described [here](https://github.com/koreader/koreader/pull/3585) and [here.](https://github.com/koreader/koreader/pull/3573#issuecomment-355848649) You can find sample files showing how to tweak them [here.](https://github.com/koreader/koreader/pull/3585#issuecomment-361203757) And some more discussion can be found [here](https://github.com/koreader/koreader/issues/3606).

MuPDF is used to render the HTML dictionary results. If KOReader notices MuPDF didn't like the HTML, it falls back to stripping tags, keeping line feeds, and gives it back to MuPDF.

We can't easily fix up HTML, but one can add a `.lua` file in the `dict` directory with code to tweak the output before feeding it to MuPDF.

You need to be at ease with Lua, or just hack the [samples](https://github.com/koreader/koreader/pull/3585#issuecomment-361203757) @poire-z created for some french dicts. More details in #3585 (and  #3606, [#3611](https://github.com/koreader/koreader/issues/3611#issuecomment-361557060)).

#### To strip inline CSS
You can strip (or more simply make them not interpreted by MuPDF) the inline CSS with something like the following in the `<dictfilename>.lua`:
```lua
return function(html)
    -- html = html:gsub(' style=', ' zzztyle=')
    html = html:gsub(' [Ss][Tt][Yy][Ll][Ee]=', ' zzztyle=')
    return html
end
```
#### An example of how to apply this on a dictionary
1) Edit an `.ifo` file in the dictionary folder. There should be a parameter `sametypesequence`. To make CSS stripping work it should be `sametypesequence=h`.
2) Keep in mind that CSS stripping is a very powerful tool which can lead to enormous substitutions. To play it safe, check the output of the Stardict binary to find out what tags are used in the HTML layout. For example, from SSH or a terminal on a device, go to the `koreader/` directory and call `sdcv -02 data/dict quaint`, where `data/dict` is the dictionary folder and `quaint` in the search query. The output should look like this:
```
[root@kindle koreader]# ./sdcv -02 data/dict/ quaint
Found 2 items, similar to quaint.
-->Longman Dictionary of Contemporary English 5th Ed. (En-En)
-->quaint

<k>quaint</k>
<c c="blue"><b>quaint</b></c> /kweɪnt/ <abr>BrE</abr> <rref>bre_quaint0205.wav</rref> <abr>AmE</abr> <rref>ame_quaint.wav</rref><i><c> adjective</c></i>
<blockquote><blockquote>[<c c="lightcoral">Date: </c><c c="darkgray">1100-1200</c>; <c c="lightcoral">Language: </c><c c="darkgray">Old French</c>; <c c="lightcoral">Origin: </c><c c="darkgray">cointe</c><c c="darkgray"> </c><i><c c="lightseagreen">&apos;clever&apos;</c></i><c c="darkgray">, from </c><c c="darkgray">Latin</c><c c="darkgray"> </c><c c="darkgray">cognitus</c><c c="darkgray"> </c><i><c c="lightseagreen">&apos;known&apos;</c></i>]</blockquote></blockquote>
<blockquote><blockquote> unusual and attractive, especially in an old-fashioned way: </blockquote></blockquote>
<blockquote><blockquote><blockquote><blockquote>  <rref>exa_p008-000464505.wav</rref> <ex>a quaint little village in Yorkshire</ex></blockquote></blockquote></blockquote></blockquote>
```
From the output, several things can be extracted. One - the main tag for paragraphs is `<blockquote>`. Two - the main tag for colored text is `<c c="color">` which is not a classical CSS-coloring scheme. Moreover, colors themselves are written out as text instead of HTML-RGB references, so they might be completely ignored by KOReader. Three - there are references to `.wav` sound files, which are redundant for KOReader. In dictionary applications that support such references, these are essentially small icons of a speaker action as a button to trigger the sound. However in KOReader, they will be rendered plainly as in the html source, e.g. `bre_quaint0205.wav`. Four - there is an extra word of the query in the `<k>` tag.

3) After you figure out what you would like to replace, create a `.lua` file with exactly the same name as the `.ifo` file (before the file extension). Here is an example content of such a file to replace color schemes and definitions with classical ones, in it, we replaced `.wav` references with a Unicode icon of a speaker (to distinguish sound examples from the word explanation), we removed any `<k>` tag words, and made sure the images are pointing to the right path, realtive to `...koreader/data/dict/DICTNAME/res/` directory.
```lua
return function(html)
    html = html:gsub('<rref[^>]*>[^<]*%.wav</rref>', '🔊')
    html = html:gsub('<k[^>]*>[^<]*</k>', '')
    html = html:gsub('<c>', '<span>')
    html = html:gsub('</c>', '</span>')
    html = html:gsub('<c c="', '<span style="color:')
    html = html:gsub('"color:indigo"', '"color:#4B0082"')
    html = html:gsub('"color:darkgray"', '"color:#A9A9A9"')
    html = html:gsub('"color:lightcoral"', '"color:#F08080"')
    html = html:gsub('"color:lightseagreen"', '"color:#20B2AA"')
    html = html:gsub('"color:darkgoldenrod"', '"color:#B8860B"')
    html = html:gsub('<rref[^>]*>', '<img src="/')
    html = html:gsub('.jpg</rref>', '.jpg">')
    return html
end
```
4) If you want to tweak the text output with css, create a `.css` file with the same name as the `.ifo` and `.lua` files (before the file extension). For this particular example, the CSS file looks like:
```
blockquote{
    margin-left: 1.0rem;
    margin-right: 0.5rem;
    text-align: justify;
}
```
Here is a screenshot of how it was before with `sametypesequence=x` by default, and after making it `sametypesequence=h` and adding `.lua` and `.css`:

<div>
<img width=40% alt="v1" src="https://github.com/user-attachments/assets/5ee5caea-ede1-4475-95ef-f4b217eb932f" />
<img width=40% alt="v1 copy" src="https://github.com/user-attachments/assets/81cf28b5-bd37-4ff7-86c2-f3178e21ba77" />
</div>

### Dictionary lookups in scanned pages

KOReader has a built-in OCR engine for recognizing words in scanned PDF/DJVU pages. To use OCR on scanned pages, you need to install the appropriate Tesseract trained data set and add new document languages to `koreader/defaults.lua` (if your language is other than English or Chinese).

1) Download [language data files for Tesseract 4.00+](https://tesseract-ocr.github.io/tessdoc/Data-Files) and copy the appropriate language data file (e.g. `eng.traineddata` in the `tesseract-fast repository` for English and `spa.traineddata` for Spanish) into `koreader/data/tessdata`.

2) To add new languages, open `koreader/defaults.custom.lua` and add languages via their `ISO 3-letter code` (important, this needs to match the training data filename!) to the `DKOPTREADER_CONFIG_DOC_LANGS_CODE` array:
```
DKOPTREADER_CONFIG_DOC_LANGS_CODE = {"eng", "chi_sim"}    -- language code, make sure you have corresponding training data
```
For example, for Kazakh these would be `kaz`; for Russian - `rus`, etc. If you are unsure of the code for your language, look at the tessdata filenames first.

If you've never customized any advanced settings before, the file will *not* exist, in which case, just follow the directions in the next sentence, any modified entries will appear in bold, and will automatically be added to the file on exit (this will also help making sure that file is syntactically sound). 

If you don't need to *add* new entries, and simply want to modify the existing ones, you can also go to `Tools` > `More tools` > `Advanced settings` in the file-manager's top menu, and find the `DKOPTREADER_CONFIG_DOC_LANGS_CODE` entry there.

`Forced OCR` option make KOReader to ignore any built-in text layers that come with pdf/djvu and use only OCR tessdata instead.

### Sorting how dictionaries are displayed

You can configure the order of dictionaries in the interface below.

![](https://user-images.githubusercontent.com/9250103/95028137-68560780-069e-11eb-8127-15a81499c64e.png)

Tap the name of one dictionary (not the checkbox) to select it, you can then move it up or down using the buttons at the bottom of the screen.

More info can be found [here.](https://github.com/koreader/koreader/pull/6751)

### Tips and tricks

To look up a word in the dictionary, press and hold on the word. If you press and hold for more than 3 seconds, it will open a menu with more options, as described [here](https://github.com/koreader/koreader/pull/3199).

The dictionary supports a history of searched words, accessible through the menu. More info can be found [here](https://github.com/koreader/koreader/pull/3161) (with images).

You can cancel any search by tap. More on this [here.](https://github.com/koreader/koreader/pull/3228)