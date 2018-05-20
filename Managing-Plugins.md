<!--
TODO: Add an introduction

Mention:
* Commands are for usability (wrappers around the functions)
* Really simple to use Vivid
* Like other plugin managers
* Similarity with Vundle and same commands
* If commands don't work see the FAQ
-->

---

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

This option accepts either a string or a list of strings.

```vim
Plugin 'mbbill/undotree', { 'command': [ 'UndotreeToggle', 'UndotreeShow', 'UndotreeFocus' ] }
```

In the above example running any of `UndotreeToggle`, `UndotreeShow` or
`UndotreeFocus`, will enable the `mbbill/undotree` plugin then will execute the
command again, so that the undo tree is displayed.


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
* The `command` option (provided when adding plugins).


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
autocmd! FileType c,h,cpp,hpp,cc,objc call vivid#enable('vim-clang-format', 'vim-cpp-enhanced-highlight')
```

---

### Check Plugin Status

Vivid allows you to write complex scripts in your `$MYVIMRC`, one of the
features it provides is checking whether a plugin is enabled or not. The simple
feature opens many possibilities, such as commands are mapped when the plugin is
enabled, or a different config and plugins in [Neovim] than in Vim when using
the same configuration file.

This is a much needed feature as not all plugins set the `g:loaded_plugin_name`
variable, Vivid does set this variable: `g:loaded_vivid` so that you can check
if Vivid is enabled.

The function is `vivid#enabled('plugin-name-here')`, and it takes only one
argument, the name of the plugin to check the status of.

Outputs from this function are as follows:
* `0` : Disabled or not added for Vivid to manage
* `1` : Enabled

Example of plugin status checking in a vimrc

```vim
" Add Git branch to Vim statusline if vim-fugitive is on and
" is in a git controlled repo to avoid any errors
function! GitBranch() abort
    if vivid#enabled('vim-fugitive') && fugitive#head() != ''
        return '  ' . fugitive#head() . ' '
    else | return ''
    endif
endfunction
set statusline=%#LineNr#%{GitBranch()}   " Git branch name
```


### Cleaning Plugins

<!-- TODO -->

#### Fixing Broken Plugins

<!-- Sometimes a plugin may break, sometimes due user modding of code or a -->
<!-- broken Git history. To fix this problem see the plugin cleaning section -->
<!-- of this document. -->


### Error Messages

Vivid uses the `:messages` window to store logs and error messages, however only
messages from the current session can be viewed from it.


<!-- Links -->
[Vivid]:https://github.com/axvr/Vivid.vim
[Vim]:http://www.vim.org
[Neovim]:https://neovim.io
[Vivid's origins]:https://github.com/axvr/Vivid-Legacy.vim
[Vundle]:https://github.com/VundleVim/Vundle.vim
