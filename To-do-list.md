**Last updated:** Dec 31 2018

***

Strings: we know UTF-8 is used for ESP-side Papyrus data, but what’s used when displaying strings in-game? If you pop a message box (or Debug.MessageBox) using, say, Chinese text, will you see mojibake, tombstone glyphs, empty space, or (somehow) the proper glyphs? (I can’t find Chinese glyphs in extracted UI font files.) We should test this; if the UI text encoding is per-language like in ESP files, that's something we'll need to document. (Might it be something we can query?)

It's worth noting that for SkyUI, translation files must be encoded using UTF16 LE (aka UCS-2 LE) with BOM.

***

Test the the batch move/spawn/set-motion-type tasks, now that they consistently use refr_ptr.

***

Modify our internal MCM test suite to be more suitable for end users, and get the stuff we use to generate it up onto Github. The test suite would make for a good demo.