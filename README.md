# 💻 Vim Config & Help Guild

We are starting with a blank slate; you can copy and paste from the `vim_config.md` to get both the light minimalist UI and the colorful status bar at the same time.

---

## Screenshot

Showing the status bar in vim editor with part of the config vimrc.

![Screenshot](image/Screenshot.png)

---

### Other Guide

I have also added a `cheat_sheet.md` for references as a help guide in this repo.

*And if you are looking for help with getting to grips with `Vim` right now check out these steps:* 👇

---

## We all forget commands its completely normal 🤣

Vim has a steep learning curve, and even veteran developers have to look things up.

If your mind goes blank, you have a few excellent built-in safety nets that don't require you to leave your terminal or open a web browser.

### Use the Built-In Help Manual

Vim has one of the most comprehensive built-in manuals of any software. If you can only remember one command, make it this one:

* Type `:help` (or just `:h`) and press Enter.

This splits your screen and opens the main help document. You can also ask it for help on specific topics or keywords. For example:

* `:help save` -> will take you directly to the commands for saving files.
* `:help quit` -> will explain how to exit.

* Type `:q` to close the help window when you are done reading.

---

### View Your Command History

If you know you typed a command successfully five minutes ago but cannot remember what it was, Vim keeps a history of your `:` -> commands.

> [!TIP]
> In `Normal mode` (press `Esc` a few times to be sure), type `q:` *(that is a lowercase q followed by a colon)*.

This opens a small window at the bottom of the screen showing a list of your most recently used commands. You can use your arrow keys to scroll up and down through the list, and press `Enter` to run one again. Type `:q` to close this window.

---

### Run Vimtutor 🧠

If you feel like you are forgetting the fundamentals, your computer actually has a built-in interactive lesson.
Instead of opening Vim, open your regular terminal and type:

* Terminal 👇

```bash
vimtutor
```

This opens a special, temporary text file that takes about 30 minutes to read through. It asks you to actually edit the file as you read, forcing your hands to practice moving, deleting text, saving, and quitting until the commands become muscle memory.

## ⚠️ Disclaimer

> [!CAUTION]
> This is provided "as is" without warranty of any kind. I am not responsible for any damage, data loss, or issues caused by the use of this information. **Use it at your own risk.**
