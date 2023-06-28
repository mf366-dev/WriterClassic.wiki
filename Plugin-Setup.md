# Introduction

**WARNING!**
Python skills are very important when it comes to plugins! Some of the following tutorials can be barely done without Python skills but the difficulty is extremely hard! Also, **CHANGE ANYTHING AT YOUR OWN RISK!**

No mather what, **the file `data/plugins.py` must always exist and have the following code**:
```
import tkinter as tk
from tkinter import messagebox as mb

# Plugins for WriterClassic

title_1 = "No plugin found."
def plugin_1(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_2 = "No plugin found."
def plugin_2(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")

title_3 = "No plugin found."
def plugin_3(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_4 = "No plugin found."
def plugin_4(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")

title_5 = "No plugin found."
def plugin_5(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_6 = "No plugin found."
def plugin_6(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")

title_7 = "No plugin found."
def plugin_7(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
```

This is the default and if you don't intend to use plugins, just leave it as it is.

The code doesn't need to be the one above, but the variables and functions above must be defined and must have only 2 arguments (for the functions): `tk_root` and `tk_text`.

# Using already made plugins
Let's say you discovered a really cool plugin. You want to use it, right?

IF YOU DON'T HAVE PYTHON EXPERIENCE, THIS IS NOT RECOMMENDED!

Here's how:
1. Pick a slot. Do you want it to be your plugin number 1, 2, 3, 4, 5, 6 or 7?
2. Open `data/plugins.py`.
3. Replace the title and function of your slot with the code the plugin's distributor offers.

**Warning!**
Plugins from sources that are not official might contain malware!

# Restoring plugins
Need to restore a plugin? No problem.

Just follow the same first 2 steps from the above tutorial.

The third step goes like this:
* Replace the title and function of your slot with the code from `title_backup` and `def plugin_backup`.
* Don't forget to change the `backup` part to the number of the slot you want to restore.

# Create plugins
Creating plugins requires Python experience and, depending on what type of plugin you want, `tkinter` skills.

There's no reason to give instructions again so I'll just say:
* `tk_root` doesn't need to be used in the code and stands for the main window of WriterClassic
* `tk_text` doesn't need to be used in the code and stands for the TextWidget of WriterClassic's main window

# RESTORING THE FULL FILE
WriterClassic might not run if `plugins.py` is messed up.

Just replace `plugins.py`'s content with this one:
```
import tkinter as tk
from tkinter import messagebox as mb

# Plugins for WriterClassic

title_1 = "No plugin found."
def plugin_1(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_2 = "No plugin found."
def plugin_2(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")

title_3 = "No plugin found."
def plugin_3(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_4 = "No plugin found."
def plugin_4(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")

title_5 = "No plugin found."
def plugin_5(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_6 = "No plugin found."
def plugin_6(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")

title_7 = "No plugin found."
def plugin_7(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
    
title_backup = "No plugin found."
def plugin_backup(tk_root, tk_text):
    mb.showinfo("Custom Plugins [BETA]", "Plugin not found.")
```

> # Enjoy! And thanks for using WriterClassic! ❤️ 