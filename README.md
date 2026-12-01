<div align="center">

<img src="docs/assets/logo.svg" width="88" height="88" alt="Vim Cheat Sheet icon">

<h1>Vim Cheat Sheet</h1>

**Less searching. More editing.**

A practical Vim command reference with clear explanations and examples.<br>From essential commands to macros and editor configuration.

[![OPEN CHEAT SHEET](https://img.shields.io/badge/OPEN%20CHEAT%20SHEET-019833?style=for-the-badge)](#exit-saving-and-file-editing)

[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![Languages EN and RU](https://img.shields.io/badge/languages-EN%20%2F%20RU-019833)
![Reference](https://img.shields.io/badge/type-cheat%20sheet-555)

[English](README.md) · [Русский](README-ru.md)

[Navigation](#navigation) · [Editing](#editing) · [Search](#search) · [Macros](#macros) · [Configuration](#configuration-vimrc)

</div>

---

Vim commands are case-sensitive. `Shift+n` means uppercase `N`, not lowercase `n`. Spaces between key combinations indicate consecutive key presses, not the Space key. Unless stated otherwise, commands are entered in Normal mode (`Esc`); press `Enter` after commands starting with `:`, `/` or `?`.

**Contents**

- [Exit, saving and file editing](#exit-saving-and-file-editing)
- [Navigation](#navigation)
- [Character navigation](#character-navigation)
- [Insert mode](#insert-mode)
- [Editing](#editing)
- [Visual mode](#visual-mode)
- [Copy and paste](#copy-and-paste)
- [Search](#search)
- [Replace](#replace)
- [Text objects](#text-objects)
- [Buffers](#buffers)
- [Windows](#windows)
- [Tabs](#tabs)
- [Macros](#macros)
- [Indentation](#indentation)
- [Marks and jumps](#marks-and-jumps)
- [Folding](#folding)
- [Help](#help)
- [Configuration (.vimrc)](#configuration-vimrc)
- [Useful links](#useful-links)
- [License](#license)

## Exit, saving and file editing

Commands can be combined, for example `:wq` saves the file and closes the current window. `:q!` discards changes when abandoning the current buffer; use `:qa!` to discard all unsaved changes and exit.

| Command | Description |
| --- | --- |
| `:q` | Close the current window (exit Vim if it is the last one) |
| `:q!` | Close without saving changes to the current buffer if it is being abandoned |
| `:w` | Save the file |
| `:wq` | Save the file and close the window |
| `:x` | Save only if changed and close the window |
| `Shift+z Shift+z` | Same as :x |
| `Shift+z Shift+q` | Same as :q! |
| `:qa` | Close all windows and exit Vim |
| `:qa!` | Exit without saving any changes |
| `:wa` | Save all modified files |
| `:wqa` | Save all modified files and exit |
| `:e` | Reload the file (refresh its contents from disk) |
| `:e!` | Reload the file, discarding unsaved changes |
| `:w filename` | Write the current contents to the specified file |
| `!` | A modifier in commands such as :q! or :e! to force the action |

## Navigation

| Command | Description |
| --- | --- |
| `h` | Left |
| `j` | Down |
| `k` | Up |
| `l` | Right |
| `w` | Start of the next word |
| `b` | Start of the current or previous word |
| `e` | End of the current or next word |
| `Shift+w` | Start of the next whitespace-separated word |
| `Shift+b` | Start of the current or previous whitespace-separated word |
| `0` | Beginning of the line |
| `^` | First non-blank character of the line |
| `$` | End of the line |
| `gg` | Beginning of the file |
| `Shift+g` | End of the file |
| `42 Shift+g` | Go to line 42 |
| `:42` | Go to line 42 |
| `50%` | Go to the middle of the file (by line count) |
| `Ctrl+b` | One screen up |
| `Ctrl+f` | One screen down |
| `Ctrl+u` | Half a screen up (by default) |
| `Ctrl+d` | Half a screen down (by default) |
| `%` | Jump to a matching bracket |

## Character navigation

| Command | Description |
| --- | --- |
| `10\|` | Go to screen column 10 |
| `fx` | Go to the next character x on the line |
| `Shift+f x` | Go to the previous character x on the line |
| `tx` | Go just before the next x |
| `Shift+t x` | Go just after the previous x |
| `;` | Repeat the last character search |
| `,` | Repeat the character search in the opposite direction |

## Insert mode

| Command | Description |
| --- | --- |
| `i` | Insert before the cursor |
| `a` | Insert after the cursor |
| `Shift+i` | Insert before the first non-blank character of the line |
| `Shift+a` | Insert at the end of the line |
| `o` | Open a new line below and start typing |
| `Shift+o` | Open a new line above and start typing |
| `gi` | Resume typing at the position of the last insertion |
| `Esc` or `Ctrl+[` | Return to Normal mode |

## Editing

| Command | Description |
| --- | --- |
| `x` | Delete the character under the cursor |
| `Shift+x` | Delete the character before the cursor |
| `rx` | Replace the character under the cursor with x |
| `Shift+r` | Enter Replace mode (overwrite characters as you type) |
| `dd` | Delete (cut) the current line |
| `dw` | Delete from the cursor to the start of the next word |
| `cw` | Change the word from the cursor and enter Insert mode |
| `cc` | Replace the contents of the current line |
| `Shift+d` | Delete to the end of the line |
| `Shift+c` | Change text to the end of the line |
| `Shift+j` | Join the current and next lines |
| `~` | Toggle the case of the character under the cursor |
| `u` | Undo the last change |
| `Ctrl+r` | Redo an undone change |
| `.` | Repeat the last change |

## Visual mode

| Command | Description |
| --- | --- |
| `v` | Select text by character |
| `Shift+v` | Select whole lines |
| `Ctrl+v` | Select text by columns (rectangular block) |
| `gv` | Restore the last selection |
| `Esc` | Exit Visual mode |

## Copy and paste

| Command | Description |
| --- | --- |
| `y` | Copy selected text in Visual mode |
| `yy` | Copy the current line into Vim's internal buffer |
| `5yy` | Copy 5 lines |
| `p` | Paste from Vim's buffer after the cursor (or below the line) |
| `Shift+p` | Paste from Vim's buffer before the cursor (or above the line) |
| `"+y` | Copy selected text to the system clipboard |
| `"+yy` | Copy the current line to the system clipboard |
| `"+p` | Paste from the system clipboard |

The system clipboard requires a Vim build with clipboard support and access to the desktop clipboard. No plugin is required.

- Check support: `:echo has('clipboard')` (`1` = supported, `0` = not supported).
- If support is missing, install a suitable Vim build. For example, on Ubuntu/Debian: `sudo apt install vim-gtk3`.
- To use the system clipboard by default, add `set clipboard=unnamedplus` to `.vimrc`.
- Over SSH or without a graphical session, clipboard access may need additional configuration.
- Read more: [Vim clipboard help](https://vimhelp.org/gui_x11.txt.html#quoteplus).

## Search

| Command | Description |
| --- | --- |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next match in the search direction |
| `Shift+n` | Next match in the opposite direction |
| `*` | Search for the word under the cursor forward |
| `#` | Search for the word under the cursor backward |
| `:noh` | Clear search highlighting until the next search |
| `/pattern\c` | Case-insensitive search |
| `/pattern\C` | Case-sensitive search |

## Replace

| Command | Description |
| --- | --- |
| `:s/old/new/` | Replace the first match on the current line |
| `:s/old/new/g` | Replace all matches on the current line |
| `:%s/old/new/g` | Replace all matches in the file |
| `:%s/old/new/gc` | Replace all matches in the file with confirmation |
| `:10,20s/old/new/g` | Replace all matches on lines 10–20 |

## Text objects

Edit whole words or the contents of quotes and brackets without selecting them manually. `i` means inside, `a` includes the surrounding characters.

| Command | Description |
| --- | --- |
| `ciw` | Change the word under the cursor |
| `diw` | Delete the word under the cursor |
| `yiw` | Copy the word under the cursor |
| `viw` | Select the word under the cursor |
| `ci"` | Change the contents of double quotes |
| `ci'` | Change the contents of single quotes |
| `ci(` | Change the contents of parentheses |
| `di(` | Delete the contents of parentheses |
| `da(` | Delete the contents including the parentheses |
| `ci{` | Change the contents of braces |
| `cit` | Change the contents of an HTML/XML tag pair |

## Buffers

Buffers let you work with multiple files without opening separate tabs. A buffer holds file contents; a window displays a buffer.

| Command | Description |
| --- | --- |
| `:ls` | List buffers |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |
| `:b 2` | Switch to buffer number 2 |
| `:b filename` | Switch to a buffer by name |
| `:bd` | Close the current buffer |
| `:e filename` | Open a file |

## Windows

| Command | Description |
| --- | --- |
| `Ctrl+w s` | Split the window horizontally |
| `Ctrl+w v` | Split the window vertically |
| `Ctrl+w h/j/k/l` | Move to the window on the left/down/up/right (choose one key) |
| `Ctrl+w w` | Go to the next window |
| `Ctrl+w q` | Close the current window |
| `Ctrl+w o` | Close all other windows |
| `Ctrl+w Shift+k` | Move the current window to the top |
| `Ctrl+w _` | Maximize the current window height |
| `Ctrl+w \|` | Maximize the current window width |
| `Ctrl+w =` | Equalize window sizes |

## Tabs

| Command | Description |
| --- | --- |
| `:tabnew [filename]` | Open a new tab (filename is optional) |
| `:tabf pat*ern` | Find a file using the pattern in 'path' and open it in a new tab |
| `:tabs` | List open tabs |
| `gt` or `:tabn` | Next tab |
| `g Shift+t` or `:tabp` | Previous tab |
| `:tabfirst` or `:tabfir` | First tab |
| `:tablast` | Last tab |
| `:tabm n` | Move the tab after tab n (0 = first position) |
| `:tabclose` | Close the current tab |
| `:tabonly` | Close all other tabs |
| `:tabdo command` | Run a command in each tab |

## Macros

Record a sequence of actions to repeat it later.

| Command | Description |
| --- | --- |
| `qa` | Start recording macro a |
| `q` | Stop recording |
| `@a` | Play macro a |
| `10@a` | Play macro a 10 times |
| `@@` | Repeat the last executed macro |

## Indentation

| Command | Description |
| --- | --- |
| `>>` | Increase the line indentation |
| `<<` | Decrease the line indentation |
| `==` | Automatically fix indentation of the current line |
| `gg=Shift+g` | Automatically fix indentation of the entire file |
| `>` | Increase indentation of selected lines in Visual mode |
| `<` | Decrease indentation of selected lines in Visual mode |

## Marks and jumps

| Command | Description |
| --- | --- |
| `ma` | Set mark a |
| `'a` | Go to the line of mark a |
| `` `a`` | Go to the exact position of mark a |
| `:marks` | List marks |
| `Ctrl+o` | Go back in the jump history |
| `Ctrl+i` | Go forward in the jump history |

## Folding

| Command | Description |
| --- | --- |
| `za` | Toggle a fold |
| `zo` | Open a fold |
| `zc` | Close a fold |
| `z Shift+r` | Open all folds |
| `z Shift+m` | Close all folds |

## Help

| Command | Description |
| --- | --- |
| `:help` | Open the built-in help |
| `:help command` | Help for a specific command |
| `:version` | Show the Vim version and compiled features |
| `vimtutor` | Built-in interactive tutorial (run in the terminal) |

## Configuration (.vimrc)

### Configuration file location

| OS | Configuration file |
| --- | --- |
| Linux | `~/.vimrc` |
| macOS | `~/.vimrc` |
| Windows | `%USERPROFILE%\_vimrc` |

These are common locations. Check the actual configuration file loaded by Vim: `:echo $MYVIMRC`. If no file exists, create one in the appropriate location. Add the desired settings to it; to apply them, restart Vim or run `:source $MYVIMRC` if the variable is set.

### Indentation

| Setting | Description |
| --- | --- |
| `set tabstop=4` | Display a tab as 4 columns |
| `set shiftwidth=4` | Use a 4-column indentation step |
| `set softtabstop=4` | Make Tab and Backspace work in steps of 4 columns when typing indentation |
| `set expandtab` | Insert spaces instead of tabs |

To use 4 spaces instead of tabs, add the following to your `.vimrc`:

```vim
set tabstop=4
" When indenting with >, use a 4-column indentation step
set shiftwidth=4
set softtabstop=4
" On pressing Tab, insert spaces
set expandtab
```

### Search settings

| Setting | Description |
| --- | --- |
| `set hlsearch` | Highlight search matches |
| `set ignorecase` | Ignore case in searches |
| `set incsearch` | Show matches as you type a search pattern |
| `set smartcase` | With ignorecase, use case-sensitive search when the pattern contains uppercase letters |

With `ignorecase` and `smartcase` enabled, searching for `hello` finds `hello`, `Hello` and `HELLO`, while searching for `Hello` matches that case.

### Interface

| Setting | Description |
| --- | --- |
| `set number` | Show line numbers |
| `set relativenumber` | Show relative line numbers (distance from the current line) |
| `set laststatus=2` | Always show the status line |
| `set title` | Show the file name in the window or terminal title (if supported) |
| `set cursorline` | Highlight the current line |
| `set scrolloff=5` | Keep up to 5 lines visible above and below the cursor |
| `set wrap` | Enable visual wrapping of long lines |
| `set nowrap` | Disable visual wrapping of long lines |
| `set mouse=a` | Enable mouse support in all modes |
| `syntax enable` | Enable syntax highlighting |

Combine `number` and `relativenumber` to show the actual number on the current line and the distance on other lines. For example, `2k` moves two lines up and `2j` moves two lines down. Choose either `wrap` or `nowrap` depending on your preference.

### Editing and undo history

| Setting | Description |
| --- | --- |
| `set undofile` | Keep undo history after closing a file |
| `set autoindent` | Copy indentation from the previous line when creating a new line |
| `filetype plugin indent on` | Enable file type detection, built-in file type plugins and indentation rules |
| `set clipboard=unnamedplus` | Use the system clipboard by default (requires clipboard support) |

`undofile` creates persistent undo files; by default they may appear next to edited files. See `:help undodir` to choose another location. For clipboard requirements, see [Copy and paste](#copy-and-paste).

### Use arrows to move through documents

In modern Vim configurations, arrow keys usually work without additional settings. If they do not work, try installing a full Vim package (for example, `sudo apt install vim` on Ubuntu/Debian). This installs the version available in your distribution's repositories. If you cannot upgrade or Vim is running in Vi-compatible mode, try adding this to your `.vimrc` (preferably before other settings):

```vim
set nocompatible
```

This disables Vi compatibility mode; it is not a dedicated arrow-key setting. If the problem persists, check the terminal configuration as well.

*For touch typing, using arrow keys to navigate in Vim is usually slower than `hjkl`: you have to move your right hand away from its usual position. You can still use arrows while learning Vim.*

### Indent settings for YAML

It could be a little bit annoying while editing some files (e.g. YAML): [Vim will auto-indent your file](https://stackoverflow.com/questions/51059357/vim-wrong-indent-when-comment-lines-of-yaml-file).

Add this to your `.vimrc` file after enabling file type indentation (`filetype plugin indent on`) to disable automatic reindentation when typing `#` (hash) at the start of a line and set Tab and automatic indentation to 2 spaces for YAML files:

```vim
autocmd FileType yaml setlocal indentkeys-=0# tabstop=2 shiftwidth=2 softtabstop=2 expandtab
```

To debug your current indent settings use this command:

```vim
:verbose set autoindent? smartindent? cindent? cinkeys? indentexpr? indentkeys?
```

Read more about this [in Vim help](https://vimhelp.org/options.txt.html#:set-verbose) and [on Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/106526/stop-vim-from-messing-up-my-indentation-on-comments).

### Enable .vimrc for sudo

Best practice is to use `sudoedit` instead of `sudo vim`. Make sure your editor environment variable points to Vim (it may already be the default; you can set it in your shell configuration if needed). `sudoedit` opens a temporary copy using your own user account, so Vim can use your normal configuration without running the editor as root. The edited file is copied back with elevated privileges.

```bash
sudoedit filename
```

* Check the current `EDITOR` value: `echo $EDITOR`
* Set the `EDITOR` value: `export EDITOR='vim'`
* `sudoedit` also checks `SUDO_EDITOR` and `VISUAL` (they take precedence over `EDITOR` when allowed by sudo configuration).

### Set Vim as default editor

To set Vim as your default editor, add the following lines to `~/.bashrc` (Bash) or `~/.zshrc` (Zsh):

```bash
export EDITOR='vim'
export VISUAL='vim'
```

Open a new terminal or reload your shell configuration. Check the values:

```bash
echo $EDITOR
echo $VISUAL
```

## Useful links

### Vim and Neovim

| Resource | Description |
| --- | --- |
| [Vim](https://github.com/vim/vim) | Official Vim repository |
| [Vim.org](https://www.vim.org/) | Official Vim website |
| [Neovim](https://github.com/neovim/neovim) | Modern fork of Vim |

### Documentation and learning

| Resource | Description |
| --- | --- |
| `vimtutor` | Built-in interactive tutorial (run in the terminal) |
| [Vim Help](https://vimhelp.org/) | Online version of Vim's built-in help |
| [Vim Cheat Sheet](https://vim.rtorr.com/) | Alternative cheat sheet, also available in Russian |
| [Vim Galore](https://github.com/mhinz/vim-galore) | Guide and collection of Vim resources |

### Plugin and resource catalogs

| Resource | Description |
| --- | --- |
| [Vim Awesome](https://vimawesome.com/) | Vim plugin catalog |
| [Awesome Vim](https://github.com/akrawchyk/awesome-vim) | Vim plugins and resources |
| [Awesome Neovim](https://github.com/rockerBOO/awesome-neovim) | Neovim plugins and resources |

### Vim in other applications

| Resource | Description |
| --- | --- |
| [Vimium](https://github.com/philc/vimium) | Vim-style keyboard navigation in the browser |
| [Vimium C](https://github.com/gdh1995/vimium-c) | Alternative browser extension with additional features |
| [VSCodeVim](https://github.com/VSCodeVim/Vim) | Vim emulation in Visual Studio Code |
| [VSCode Neovim](https://github.com/vscode-neovim/vscode-neovim) | Neovim integration in Visual Studio Code |
| [IdeaVim](https://github.com/JetBrains/ideavim) | Vim commands in JetBrains IDEs |

### Ready-to-use Neovim configurations

For those who want a development environment based on Neovim without configuring everything from scratch.

| Resource | Description |
| --- | --- |
| [LazyVim](https://github.com/LazyVim/LazyVim) | Extensible Neovim configuration |
| [AstroNvim](https://github.com/AstroNvim/AstroNvim) | Neovim configuration with IDE features |
| [NvChad](https://github.com/NvChad/NvChad) | Neovim configuration with a preconfigured interface |
| [Kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) | Minimal starting point for your own Neovim configuration |

## License

* [MIT](./LICENSE) — for this repository's own material and contributions.
