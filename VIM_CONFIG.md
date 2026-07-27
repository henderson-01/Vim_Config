# ✅ Vim_Config

## Install the plugin manager

First, download vim-plug so Vim knows how to handle the status bar. Paste this into your terminal and press Enter:
Terminal 👇

```bash
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
---

Create your `.vimrc` file:Command: `vim ~/.vimrc`.
Open your new configuration file in Vim by typing `vim ~/.vimrc` in your terminal.

Press `i` to enter Insert Mode, and paste this entire block of code:
Vimrc Script 👇

```bash

" ---------------------------------------------
" Plugins (vim-plug)
" ---------------------------------------------
call plug#begin('~/.vim/plugged')
Plug 'vim-airline/vim-airline'
Plug 'vim-airline/vim-airline-themes'
call plug#end()

" ---------------------------------------------
" Airline Status Bar Settings
" ---------------------------------------------
let g:airline_powerline_fonts = 0
let g:airline_theme = 'deus'
let g:airline#extensions#whitespace#enabled = 0


" ---------------------------------------------
" Visual UI & Layout Options
" ---------------------------------------------
set nocompatible         " Disable VI Compatibility
set nonumber             " Hide line numbers for a cleaner look
set ruler                " Show line/column position at bottom right
set showmatch            " Briefly highlight matching brackets
set showmode             " Show the current mode (e.g., INSERT)
set showcmd              " Show partial command keystrokes
set title                " Update the terminal window title

" ---------------------------------------------
" Syntax & Filetypes
" ---------------------------------------------
syntax on                   " Enable syntax highlighting
filetype plugin indent on   " Enable file-type specific rules and plugins

" ---------------------------------------------
" Python Specific Settings
" ---------------------------------------------
autocmd FileType python setlocal expandtab shiftwidth=4 softtabstop=4 tabstop=4

" ---------------------------------------------
" Theme & Colors
" ---------------------------------------------
colorscheme default      " Use the built-in default theme
set background=dark     " Force the dark version of the theme

" Custom Highlight Overrides
hi Comment ctermfg=63         " Make comments bright blue/purple
hi Search ctermbg=LightYellow " Make search results stand out in yellow
highlight Pmenu ctermbg=233 ctermfg=250 " Darken auto-complete menu

" Highlight unwanted trailing whitespace in bright green
highlight RedundantWhitespace ctermbg=green guibg=green
match RedundantWhitespace /\s\+$\| \+\ze\t/

" ---------------------------------------------
" Spell Check Highlighting
" ---------------------------------------------
highlight clear SpellBad
highlight SpellBad term=standout cterm=underline ctermfg=red

```

Once pasted, `press Esc` to leave Insert Mode. Type `:wq` and press `Enter` to save and quit.

---

## Download the status bar

Open `Vim` again by typing just `vim`.

Don't worry if it looks a little plain right now; the status bar hasn't been downloaded yet.

Type this command and press Enter:

Vim Script 👇

```bash
:PlugInstall
```

You will see a window split open showing the installation progress.

Restart and enjoy:

Once it says "Done" at the bottom, type `:qa` and press `Enter` to completely exit Vim.

---

## Final steps

The next time you open `Vim`, the entire visual setup, including the "deus" colored status bar and the light theme, will be active.
