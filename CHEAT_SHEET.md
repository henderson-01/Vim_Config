# 📝 Cheat Sheet

## Basic Commands covering essential

Since you are using a custom .vimrc, I have added a note under the search section about how your specific setup will look when you use these commands!

---

### 🔄 The Two Main Modes

Vim always starts in Normal Mode (for navigating and running commands). You have to switch to Insert Mode to actually type text.

* `i` → Enter Insert Mode (start typing where your cursor is).
* `Esc` → Return to Normal Mode (always press this if you are confused!).

---

### 💾 Saving & Quitting in (Normal Mode)

*Always press Esc before typing these.*

* `:w` → Save (Write) the file but keep it open.
* `:q` → Quit (will warn you if you have unsaved changes).
* `:wq` or :x → Save and Quit at the same time.
* `:q!` → Force Quit (abandon unsaved changes).

---

### 🧭 Moving Around in (Normal Mode)

*You can use your arrow keys, but the classic Vim way is to keep your hands on the home row:*

* `h j k l` → Left, Down, Up, Right.
* `w`→ Jump forward one word.
* `b` → Jump back one word.
* `gg` → Jump to the absolute top of the file.
* `G` → Jump to the absolute bottom of the file.
* `0` → Jump to the beginning of the current line.
* `$` → Jump to the end of the current line.

---

### ✂️ Editing & Undoing in (Normal Mode)

* `u` → Undo your last action.
* `Ctrl + r` → Redo.
* `x` → Delete the single character under the cursor.
* `dd` → Delete (cut) the entire current line.
* `yy` → Yank (copy) the entire current line.
* `p` → Paste the copied or deleted line below your cursor.

---

### 🔍 Searching in (Normal Mode)

* `/word` → Search forward in the document for "word" and press Enter. (Because of your.vimrc, the results will light up in bright yellow).
* `n` → Jump to the next search result.
* `N` → Jump to the previous search result.
* `:noh` → Clear the yellow search highlights once you are done finding what you need.

---

### 🛟 The Lifesavers

* `:help` [keyword] → Open the manual.
* `q:` → Open your history of past : commands.
