### Required dependencies

The dependencies for Vivid are:
* Git (version 1.8.5 or higher),
* Vim (version 8 or higher) or Neovim (compiled with the `+packages` and `+jobs`
  features).


### How to install Vivid

This is quite easily done by running the following command.

```sh
git clone https://github.com/axvr/Vivid.vim ~/.vim/pack/vivid/opt/Vivid.vim
```

For Neovim, you will need to modify the install path appropriately.

**NOTE:** For Microsoft Windows you may have to modify the `packpath` option so
that Vim can find Vivid. See `:h 'packpath'` and the [next
section](#can-i-install-vivid-somewhere-else-on-my-machine).


### Can I install Vivid somewhere else on my machine?

Vivid can be installed anywhere you wish, but you must add that location to the
`packpath` option in Vim (see `:h 'packpath`). Just bear in mind that Vivid will
also install plugins to the same location.

For example, if you wanted to install Vivid and your plugins to `~/.vim/bundle`.
You would need to place `set packpath+=~/.vim/bundle` before the `packadd
Vivid.vim` command in your Vim config.


### Auto-installing Vivid

Vivid can be easily installed automatically if it is not already installed. This
can be done by placing the following code in your Vim config (preferably before
any plugin configuration).

```vim
if !filereadable(expand($HOME . '/.vim/pack/vivid/opt/Vivid.vim/autoload/vivid.vim'))
    silent !git clone https://github.com/axvr/Vivid.vim.git ~/.vim/pack/vivid/opt/Vivid.vim
endif
```

