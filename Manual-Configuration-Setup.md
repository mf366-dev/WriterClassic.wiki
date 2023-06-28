Step-by-step guide on how to do a manual configuration of WriterClassic (v7.0.4+).

Are you Portuguese? See the Portuguese version of this page [here](https://github.com/MF366-Coding/WriterClassic/wiki/Manual-de-Configura%C3%A7%C3%A3o-do-WriterClassic-(Vers%C3%A3o-Portuguesa---Portugal))!

# WARNING!
**CHANGING ANY OF THESE SETTINGS IN A WRONG WAY WILL RESULT INTO WRITERCLASSIC NOT RUNNING! IF YOU DON'T KNOW WHAT YOU'RE DOING, DON'T CHANGE ANYTHING!!**

# Language
To change the language of WriterClassic, you'll need to change the following file(s):
```
config/lang.txt
```
The content of this file must two-letter only.

The possible languages are:
* br (Portuguese - Brazil)
* cs (Czech)
* da (Danish)
* de (German)
* el (Greek)
* en (English - USA)
* es (Spanish - Spain)
* fr (French - France)
* it (Italian)
* nb (Norwegian)
* pt (Portuguese - Portugal)
* sk (Slovak/Slovakian)
* sv (Swedish)
* uk (Ukranian)

That's all the possibilities for v7.0.4+.

# Theme
The theme is a *.json file and it requires more attention.

The file is the following:
```
config/theme.json
```

The structure must be the following...
```
{
    "color": "1",
    "ct": "2",
    "fg": "3",
    "mfg": "4",
    "menu": "5"
}
```

...or...

```
{"color": "1", "ct": "2", "fg": "3", "mfg": "4", "menu": "5"}
```

Don't forget the indentations for the first structure! Or you can use the other one...

Don't forget to replace each number from 1 to 5 with the HEX code for your color.

Below is a list showing that the numbers on the left must be replaced with the wanted color for every situation on the right.
* 1 -> Background color for WriterClassic
* 2 -> Cursor color (not the actual cursor, it's the text cursor, the bar that appears and keeps looping between visible and invisible when the text editor is selected - if you don't know what this is, use the same value as the replacement for 3)
* 3 -> Foreground color (a.k.a. the color of text you type)
* 4 -> [LINUX ONLY] Menu foreground color (the color of text in the menus)
* 5 -> [LINUX ONLY] Menu background color (the color of the menu's background)

For the [LINUX ONLY] ones, if you're using Windows or MacOS, any color will do - BUT DO NOT KEEP IT BLANK!

If you're making a theme you will distribute and you're a Windows/MacOS, it's highly recommended to also theme the menu, even thought its colors are only visible on Linux.

# Font
The fonts are stored in this file:
```
config/font.json
```

The structure must be the following, since we're dealing with a JSON file:
```
{
    "font-type": "1",
    "font-size": 2
}
```

Or instead do:
```
{"font-type": "1", "font-size": 2}
```

Don't forget to replace the numbers with their meaning:
* 1 -> The name of a font family you have installed.
* 2 -> The size of that same font when displaying it.


# Window size
The size of the window when it opens is a string set on the following file:
```
config/geom.txt
```

The value must be like the following:
```
1x2
```

Don't forget to replace:
* the 1 with the width value
* the 2 with the height value

# Check for Updates on Startup
The most simple is the following config file:
```
config/startup.txt
```

The value inside must be either: `1` or `0`, where:
* 1 is True: check for updates on startup
* 0 is False: don't check for updates on startup

# Plugins
For Plugins Info, check https://github.com/MF366-Coding/WriterClassic/wiki/Plugin-Setup.

> # Thanks for downloading WriterClassic! :heart: