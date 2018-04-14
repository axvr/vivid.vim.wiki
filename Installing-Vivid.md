### Required dependencies

The dependencies for Vivid are:
* Git (version 1.8.5 or higher),
* Vim (version 8 or higher) or Neovim (compiled with the `+packages` feature).


### How do I install Vivid?

Run the appropriate command in a terminal emulator (PowerShell for Windows) from the list below.

#### Vim (on a UNIX based system. e.g. Linux, macOS)

```sh
git clone https://github.com/axvr/Vivid.vim ~/.vim/pack/vivid/opt/Vivid.vim
```

#### Vim (on a DOS based system. e.g. Windows)

```sh
cd /d %USERPROFILE%
mkdir vimfiles\pack\vivid\opt
cd vimfiles\pack\vivid\opt
git clone https://github.com/axvr/Vivid.vim.git
```

#### Neovim (on a UNIX based system. e.g. Linux, macOS)

```sh
git clone https://github.com/axvr/Vivid.vim ~/.config/nvim/pack/vivid/opt/Vivid.vim
```

#### Neovim (on a DOS based system. e.g. Windows)

```sh

```

### Is there a way I can install Vivid and plugins in any location on my machine?

You can install Vivid anywhere you wish, but you must add that location to the
`packpath`.

For example:

* You want to install Vivid and your plugins in `~/.vim/bundle`
* Vivid **must** be stored in the same location as your plugins
* Before your `packadd Vivid.vim` line in your `$MYVIMRC`, place `set packpath+=~/.vim/bundle`

### Is there a way to auto-install Vivid from my `$MYVIMRC`?

Yes, there is. Just place the appropriate version of this code above anything in your `$MYVIMRC` which has anything to do with Vivid.

#### Vim (on a UNIX based system. e.g. Linux, macOS)

```vim
if !filereadable(expand($HOME . '/.vim/pack/vivid/opt/Vivid.vim/autoload/vivid.vim'))
    silent !git clone https://github.com/axvr/Vivid.vim.git ~/.vim/pack/vivid/opt/Vivid.vim
endif
```

#### Vim (on a DOS based system. e.g. Windows)

```vim

```

#### Neovim (on a UNIX based system. e.g. Linux, macOS)

```vim
if !filereadable(expand($HOME . '/.config/nvim/pack/vivid/opt/Vivid.vim/autoload/vivid.vim'))
    silent !git clone https://github.com/axvr/Vivid.vim.git ~/.config/nvim/pack/vivid/opt/Vivid.vim
endif
```

#### Neovim (on a DOS based system. e.g. Windows)

```vim

```

#### Cross-platform (both Vim and Neovim)

```vim
if has('nvim')
    if has('win64') || has('win32')
        " In progress
    else
        if !filereadable(expand($HOME . '/.config/nvim/pack/vivid/opt/Vivid.vim/autoload/vivid.vim'))
            silent !git clone https://github.com/axvr/Vivid.vim.git ~/.config/nvim/pack/vivid/opt/Vivid.vim
        endif
    endif
else
    if has('win64') || has('win32')
        " In progress
    else
        if !filereadable(expand($HOME . '/.vim/pack/vivid/opt/Vivid.vim/autoload/vivid.vim'))
            silent !git clone https://github.com/axvr/Vivid.vim.git ~/.vim/pack/vivid/opt/Vivid.vim
        endif
    endif
endif
```
