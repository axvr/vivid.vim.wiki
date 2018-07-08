### Adding Plugins

In order for Vivid to know which plugins to manage, you will need to "add" them.
Adding plugins is a simple process, and can be easily done through the `Plugin`
command or the `vivid#add` function. Both the command and the function work in
mostly the same way.

Vivid heavily relies upon [Git](https://git-scm.com), this allows Vivid to fetch
plugins from many different sources, even your own filesystem.

A shorthand method of adding plugins from [GitHub](https://github.com) is built
into Vivid. This allows the URLs of plugins to be shortened from
`https://github.com/tpope/vim-fugitive` to `tpope/vim-fugitive`.


##### The `Plugin` Command

```vim
packadd Vivid.vim  " Required (this enables Vivid)

Plugin 'tpope/vim-fugitive'                     " Simple adding from GitHub
Plugin 'https://github.com/tpope/vim-fugitive'  " Using full remote address to plugin
Plugin 'tpope/vim-fugitive', { 'enabled': 1, }  " Enable plugin by default
Plugin 'tpope/vim-fugitive', {                  " Other options to provide to Vivid
        \ 'name': 'fugitive',
        \ 'enabled': 1,
        \ }
```


##### The `vivid#add` Function

```vim
packadd Vivid.vim  " Required (this enables Vivid)

call vivid#add('tpope/vim-fugitive')                    " Simple adding from GitHub
call vivid#add('https://github.com/tpope/vim-fugitive') " Using full remote address to plugin
call vivid#add('tpope/vim-fugitive', { 'enabled': 1, }) " Enable plugin by default
call vivid#add('tpope/vim-fugitive', {                  " Other options to provide to Vivid
        \ 'name': 'fugitive',
        \ 'enabled': 1,
        \ })
```


#### Plugin Options

When you are adding a plugin to Vivid, options can be provided to override the
default behaviour for that particular plugin. These options are:
* `'name'`
* `'enabled'`
* `'command'`
<!-- * `'depth'` -->

##### The `'name'` Option

`'name'` allows the user to override the [default name](#default-plugin-naming)
a plugin is assigned. This option accepts a string.

```vim
Plugin 'tpope/vim-fugitive', { 'name': 'fugitive' }
```

##### The `'enabled'` Option

This option makes it possible to set whether the plugin is enabled or disabled
by disabled. It accepts a boolean (`0` or `1`) value, and the default is `0`.

```vim
Plugin 'tpope/vim-fugitive', { 'enabled': 1 }
```

##### The `'command'` Option

This option allows the user to easily define specific commands which will enable
a plugin. This is very useful when there is a specific command that a plugin
uses, and you would like the plugin to only be enabled when that command is run.

This option accepts a list of strings.

```vim
Plugin 'mbbill/undotree', { 'command': ['UndotreeToggle', 'UndotreeShow'] }
```

In the above example running any of `UndotreeToggle`, `UndotreeShow` or
`UndotreeFocus`, will enable the `mbbill/undotree` plugin then will execute the
command again, so that the undo tree is displayed.

<!-- Idea abandoned, it caused too many issues
##### The `'depth'` Option

This option allows you to set how much of the commit history is retrieved when
installing and updating plugins. By default Vivid uses a git fetch depth of 1 to
optimise install and update times, and reduce the size of the installed plugin.

This option accepts an integer.

```vim
Plugin 'tpope/vim-fugitive', { 'depth': 5 }
```
-->


#### Default Plugin Naming

If a name has not been provided for a plugin, Vivid will automatically create a
name for it, here are some examples of the name it creates:

```vim
Plugin 'tpope/vim-fugitive'   " Name would be: vim-fugitive
Plugin 'rhysd/committia.vim'  " Name would be: committia.vim
Plugin 'https://github.com/wellle/targets.vim.git'  " Name would be: targets.vim
```

**NOTE**: Plugins cannot have the same name, if they do Vivid will only accept
the first one. To resolve this issue, you will have to make use of the [`'name'`
option](#the-name-option).


<!-- TODO: using local plugins, file:// ssh, etc -->

---

### Installing Plugins

Vivid can either install plugins "on demand" or "when needed". The "on demand"
method is when the user invokes the install command (or function).
Alternatively, Vivid will install plugins "when needed", which essentially means
that the plugin will auto-install when enabled.


##### The `PluginInstall` Command

```vim
" To install the vim-fugitive and committia plugins
:PluginInstall vim-fugitive committia.vim

" To install all plugins
:PluginInstall
```


##### The `vivid#install` Function

```vim
" To install the vim-fugitive and committia plugins
:call vivid#install('vim-fugitive', 'committia.vim')

" To install all plugins
:call vivid#install()
```

---

### Updating Plugins

Who would have guessed it? Vivid can also update your plugins! This can be
easily achieved by using either the command or the function provided.


##### The `PluginUpdate` Command

```vim
" Update specified plugins: vim-fugitive and committia
:PluginUpdate vim-fugitive committia.vim

" Update all plugins
:PluginUpdate
```


##### The `vivid#update` Function

```vim
" Update specified plugins: vim-fugitive and committia
:call vivid#update('vim-fugitive', 'committia.vim')

" Update all plugins
:call vivid#update()
```

---


### Enabling Plugins

One of Vivid's main selling points is its focus on "lazy loading". This means
that there would have to be some way of enabling the plugins.

As you may already know, by default Vivid loads no plugins, and encourages the
user to write their own rules for when to enable plugins. Vivid provides simple
tools to help create these rules.

These tools are:
* The `PluginEnable` command and `vivid#enable` function,
* The `vivid#enabled` function,
* The `'command'` option (provided when adding plugins).


##### The `PluginEnable` Command

```vim
" Enable specified plugins: vim-fugitive and committia
:PluginEnable vim-fugitive committia.vim

" Enable all plugins (Vundle like behaviour)
:PluginEnable
```

##### The `vivid#enable` Function

```vim
" Enable specified plugins: vim-fugitive and committia
:call vivid#enable('vim-fugitive', 'committia.vim')

" Enable all plugins
:call vivid#enable()
```

##### The `vivid#enabled` Function

Refer to [this section](#check-plugin-status).

##### The Plugin Adding `command` Option

Refer to [this section](#the-command-option).

#### Examples

This is an example of a possible use case in a vimrc:

```vim
function! s:enable_git_plugins() abort
    if system('git rev-parse --is-inside-work-tree') =~# '\m\C^true'
        call vivid#enable('vim-fugitive', 'committia.vim', 'vim-gitgutter')
    endif
endfunction
autocmd! BufReadPre * call s:enable_git_plugins()
" ^ This could be better optimised
```

And another:

```vim
Plugin 'leafgarland/typescript-vim'
Plugin 'Quramy/tsuquyomi'

autocmd! FileType typescript call vivid#enable('typescript-vim', 'tsuquyomi')
autocmd! BufRead,BufNewFile *.ts setlocal filetype=typescript
```

---

### Check Plugin Status

Some vim plugins set a `g:plugin_name_loaded` variable to allow the user to
check if a particular plugin is enabled. The problem here is that not all plugin
author's add that in, and even if they did, you would still have to spend some
time determining what they actually named that variable.

To provide a simple solution to this problem Vivid allows you to ask it whether
it has enabled a particular plugin, through the `vivid#enabled` function.

The function outputs a boolean value which represents:
* `0` : Disabled or not managed
* `1` : Enabled

Example use case of configuring the git commit window:

```vim
Plugin 'rhysd/committia.vim'

function! s:configure_committia() abort
    if vivid#enabled('committia.vim') &&
                \ expand('%:t') =~# '\m\C__committia_\(diff\|status\)__'
        setlocal nocursorline colorcolumn=
    endif
endfunction

autocmd BufReadPre COMMIT_EDITMSG call vivid#enable('committia.vim')
autocmd FileType diff,gitcommit call <SID>configure_committia()
```

---

### Cleaning Plugins

Like all good plugin managers, Vivid is able to clean up unused plugins from the
plugin directory (where Vivid is stored).


##### The `PluginClean` Command

```vim
" Remove all unmanaged plugins
:PluginClean

" Remove specified managed plugins: vim-fugitive and committia
:PluginClean vim-fugitive committia.vim
```

##### The `vivid#clean` Function

```vim
" Remove all unmanaged plugins
call vivid#clean()

" Remove specified managed plugins: vim-fugitive and committia
call vivid#clean('vim-fugitive' 'committia.vim')
```


#### Fixing Broken Plugins

Occasionally a plugin may not be able to be updated (this is usually caused by
the user). If this happens to you, there is no reason to worry, it can be easily
fixed by removing the plugin (using `PluginClean` or `vivid#clean`) then
reinstalling it.

---

### Error Messages

Vivid uses the `:messages` window to store logs and error messages, however only
messages from the current session can be viewed from it.
