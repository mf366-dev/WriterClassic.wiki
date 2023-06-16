Step-by-step guide on how to do a manual configuration of WriterClassic (v7.0.1+).

# WARNING!
**CHANGING ANY OF THESE SETTINGS IN A WRONG WAY WILL RESULT INTO WRITERCLASSIC NOT RUNNING! IF YOU DON'T KNOW AHT YOU'RE DOING, DON'T CHANGE ANYTHING!!**

# Language
To change the language of WriterClassic, you'll need to change the following file(s):
```
config/lang.txt
```
The content of this file must two-letter only.

The possible languages are:
* pt (Portuguese)
* br (Brazilian)
* en (English)
* uk (Ukranian)
* sk (Slovakian)
* es (Spanish)
* sv (Swedish)
* fr (French)
* it (Italian)
* el (Greek)

That's all the possibilities for v7.0.0+.

# Theme
The theme is a *.json file and it requires more attention.

The file is the following:
```
theme.json
```

The structure must be the following:
```
{"color": "1",
"ct": "2",
"fg": "3",
"mfg": "4",
"menu": "5"}
```

Don't forget the indentations! Or you can just do it in only one line.

Don't forget to replace each number from 1 to 5 with the HEX code (highly recommended) for your color or the default tkinter color name (not recommended).

Below is a list showing that the numbers on the left must be replaced with the wanted color for every situation on the right.
* 1 -> Background color for WriterClassic
* 2 -> Cursor color (not the actual cursor, it's the text cursor, the bar that appears and keeps looping between visible and invisible when the text editor is selected - if you don't know what this is, use the same value as the replacement for 3)
* 3 -> Foreground color (a.k.a. the color of text you type)
* 4 -> [LINUX ONLY] Menu foreground color (the color of text in the menus)
* 5 -> [LINUX ONLY] Menu background color (the color of the menu's background)

For the [LINUX ONLY] ones, if you're using Windows or MacOS, just put in a random color or just type "white" or "black" - DO NOT KEEP IT BLANK!

# Font
more coming tomorrow :heart:

