<!--
TODO: Add an introduction

Mention:
* Commands are for usability (wrappers around the functions)
* Really simple to use Vivid
* Like other plugin managers
* Similarity with Vundle and same commands
* If commands don't work see the FAQ
-->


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

* `'name'`: Accepts a string, this allows the overriding to the default plugin
  name. E.g. `Plugin 'tpope/vim-fugitive', { 'name': 'fugitive' }`
* `'enabled'`: Accepts a boolean value (default: `0`), which will determine if
  the plugin should be enabled by default.
  E.g. `Plugin 'tpope/vim-fugitive', { 'enabled': 1 }`

More options will be added in the future, but not many, as Vivid is designed to
be simple.


#### Default Plugin Naming

If a name has not been provided for a plugin, Vivid will automatically create a
name for it, here are some examples of the name it creates:

```vim
Plugin 'tpope/vim-fugitive'   " Name would be: vim-fugitive
Plugin 'rhysd/committia.vim'  " Name would be: committia.vim
Plugin 'https://github.com/wellle/targets.vim.git'  " Name would be: targets.vim
```

**NOTE**: Plugins cannot have the same name, if they do Vivid will only accept
the first one.


<!-- TODO: using local plugins, file:// ssh, etc -->


### Installing Plugins

Vivid has a built in plugin install feature so you don't need to manually clone
the plugins, and create git submodules for them.

Vivid can install plugins using one of the 3 method: commands, functions, or
when needed.

The command method can have plugins specified, if plugins are not specified it
will install all plugins.

```vim
" To install the vim-fugitive and committia plugins
:PluginInstall vim-fugitive committia.vim

" To install all plugins
:PluginInstall
```

The function method can also have plugins specified, and again if plugins are
not specified, it will install all plugins which were added for Vivid to manage.

```vim
" To install the vim-fugitive and committia plugins
:call vivid#install('vim-fugitive', 'committia.vim')

" To install all plugins
:call vivid#install()
```

The final method of installing plugins is by enabling them, if the plugin cannot
be found Vivid will automatically install it.

```vim
:PluginEnable vim-fugitive committia.vim
```


### Updating Plugins

Vivid is capable of updating your plugins. It can update them all or only update
specific specified plugins.

Command method:

```vim
" Update specified plugins: vim-fugitive and committia
:PluginUpdate vim-fugitive committia.vim

" Update all plugins
:PluginUpdate
```

Function method:

```vim
" Update specified plugins: vim-fugitive and committia
:call vivid#update('vim-fugitive', 'committia.vim')

" Update all plugins
:call vivid#update()
```


### Enabling Plugins

The biggest feature of Vivid is the "lazy loading" controls it provides, which
surprisingly is not that many.

As you may already know, by default Vivid loads no plugins, and encourages the
user to write their own custom rules for when plugins should be enabled. Vivid
provides a simple command and function which can be used to create these rules.

The command:

```vim
" Enable specified plugins: vim-fugitive and committia
:PluginEnable vim-fugitive committia.vim

" Enable all plugins (Vundle like behaviour)
:PluginEnable
```

The function:

```vim
" Enable specified plugins: vim-fugitive and committia
:call vivid#enable('vim-fugitive', 'committia.vim')

" Enable all plugins (Vundle like behaviour)
:call vivid#enable()
```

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
augroup clang
    autocmd!
    " Automatically enable clang specific plugins when in a clang file
    autocmd FileType c,h,cpp,hpp,cc,objc call vivid#enable('vim-clang-format', 'vim-cpp-enhanced-highlight')
augroup END
```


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

*This feature is a work in progress*

#### Fixing Broken Plugins

<!-- Sometimes a plugin may break, sometimes due user modding of code or a -->
<!-- broken Git history. To fix this problem see the plugin cleaning section -->
<!-- of this document. -->

*Work in progress*

<!-- TODO -->


### Error Messages

Previous error messages from Vivid can be found in the `:messages` window Vim
provides. Only messages from the current session can be viewed in this window.


<!-- Links -->
[Vivid]:https://github.com/axvr/Vivid.vim
[Vim]:http://www.vim.org
[Neovim]:https://neovim.io
[Vivid's origins]:https://github.com/axvr/Vivid-Legacy.vim
[Vundle]:https://github.com/VundleVim/Vundle.vim
