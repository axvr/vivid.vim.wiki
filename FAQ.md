### What is Vivid?

**Vivid is a [Vim] plugin manager** built to be minimal, fast and efficient.
Vivid is designed to allow Vim users to fine tune exactly when their plugins are
loaded into Vim. The user is encouraged to use the tools provided by Vivid to
define custom rules for managing their plugins, whilst keeping the process as
simple as possible.

**Designed to be extensible**, additional plugins can be added to change the
default behaviour of Vivid, or add additional features and tools (**WIP**).

**Vivid can be integrated into other plugins**, through the "[*Vivid Layer
Framework*](https://github.com/axvr/Vivid.vim/wiki/VLF)" (**WIP**). This allows
the creation of more powerful and faster plugins, with much simpler
implementation. The *VLF* essentially allows plugins to manage other plugins,
independent of what plugin manager the user chose to use. This is possible with
very little overhead because of its sheer speed, and tiny size.


### What can Vivid do?

Vivid can:

* Install plugins
* Update plugins
* Enable plugins exactly when you want them enabled
* Auto-enable plugins
* Check if a plugin is enabled
* Auto generate [help tags] for each plugins
* Change the directory plugins are installed to


### Why use Vivid over other plugin managers?

Vivid is an extremely different type of [Vim] plugin manager, as mentioned
before Vivid is focused on "lazy loading" and user control.


**Speed and size**

Because of the large focus on "lazy loading" and tiny codebase, Vivid has a very
quick start-up time.

This is a chart comparing the start up times of [Vim] when using different
plugin managers (Lower is better). The chart was generated using a slightly
modified version (to add Vivid support) of Junegunn's [vim-startuptime-benchmark](https://github.com/junegunn/vim-startuptime-benchmark)

![Vim plugin manager startup times compared](https://github.com/axvr/codedump/raw/master/Vim/vim-startuptime-benchmark/current.jpg)

The chart shows the start up time of Vim when using different plugin managers
(vanilla is stock Vim).  Looking at the Vivid columns, we can see that when
using lazy loading (the darker column) Vivid can run at somewhere between 2 to 3
times faster than [Vim-Plug], this is due to the extreme "lazy loading" that
Vivid is designed to achieve.

The lighter column shows start up time without lazy loading, so for Vivid this
required some configuration (`call vivid#enable()` or `PluginEnable!`) as it is
not default behaviour, unlike all of the other plugin managers. Vivid was
designed for lazy load optimisation, therefore it is about on par with
[Vundle]'s speed, as they use very similar methods of enabling (all) plugins at
start up.


**Detailed documentation and wiki**

*A vimdoc will be created soon*

Vivid has extremely well documented features with examples to help it's users
out, to find the solutions to almost any problem they may be having. If a
solution cannot be found in the wiki, just leave an issue on the [GitHub issue board](https://github.com/axvr/Vivid.vim/issues).

This is especially necessary because of how different it is to traditional
Vim plugin managers.

* [Vivid Wiki](https://github.com/axvr/Vivid.vim/wiki)
* [README.md](https://github.com/axvr/Vivid.vim/blob/master/README.md)
* [Vimdoc (pending)](https://github.com/axvr/Vivid.vim/blob/master/doc/Vivid.txt)


**Few dependencies**

Vivid relies on very little other software to run, in fact the only dependencies
are a recent version of Vim and Git (more info can be found [here](https://github.com/axvr/Vivid.vim/wiki/Installing-Vivid#what-dependencies-does-vivid-require))

**Simple and minimal design**

Vivid does not need very much boilerplate code to run, see this comparison below:


<table>
<tr>
<td>
Vivid
</td>
<td>
Vundle
</td>
<td>
Vim-Plug
</td>
</tr>
<tr>
<td>
<pre lang="vim">
packadd Vivid.vim
Plugin 'romainl/vim-qf'
Plugin 'rhysd/committia.vim'
Plugin 'tpope/vim-fugitive'
" Conditions to enable plugins
" go below here
</pre>
</td>
<td>
<pre lang="vim">
filetype off
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()
Plugin 'VundleVim/Vundle.vim'
Plugin 'romainl/vim-qf'
Plugin 'rhysd/committia.vim'
Plugin 'tpope/vim-fugitive'
call vundle#end()
filetype plugin indent on
syntax enable
</pre>
</td>
<td>
<pre lang="vim">
call plug#begin()
Plug 'romainl/vim-qf'
Plug 'rhysd/committia.vim'
Plug 'tpope/vim-fugitive'
call plug#end()
</pre>
</td>
</tr>
</table>

Unlike [Vundle] and [Vim-Plug], [Vivid] does not change your Vim settings, or
require you to change settings, for example `filetype off` and `filetype plugin
indent on` in [Vundle] has to be changed by the user, and in [Vim-Plug] it is
automatically changed, but in [Vivid] those don't even need to be changed.


**Uses built in Vim features**

Vivid aims to always follow [#vim]'s "do no harm" plugin rules. This means that
it will not break core Vim features, it will play nice with other plugins and
will always respect and never change your Vim settings. 

Vivid latches on top of Vim's built-in package feature and adds "[Vundle] style"
features to it. It also uses Vim's messages feature (`:messages`) to display
update and install information to the user.

In fact other plugin managers can be easily used alongside Vivid, if need be.


**Automatically manage plugin directories**

Unlike [Pathogen], Vivid will manage your plugin directories for you, so you
don't have to manually update and install them yourself. Just one of those
things to make your life easier.

No need for bash scripts ([vim8-pack](https://github.com/mkarpoff/vim8-pack)) 
or separate programs like [vim-pck](https://github.com/nicodebo/vim-pck), [pack](https://github.com/maralla/pack)
or [infect](https://github.com/csexton/infect) (which require other 
dependencies) to manage your plugins, Vivid lives inside of your Vim instance, 
and is written in pure Vim script.


**Encourages users to learn how their plugins work**

Vivid encourages the user to learn how their plugins work and how they can work
together more efficiently and fluidly, to improve their Vim workflow and
efficiency. This will allow optimisation of your Vim environment as you create
the perfect conditions of a plugin to be used.

It will even make you think about whether you really need all of those plugins
you have buried somewhere in your `$MYVIMRC` file.


### Are there any planned features?

These are the planned features for Vivid:

* Remove unused plugins
* Async update and install of plugins
* Local plugin repositories (file://)
* Freeze plugins to a specific version or commit
* Update by tags
* Update from a chosen branch
* Vim help doc (similar to the Vivid wiki)
* More verbose processes (can be toggled on or off)


### The origin of Vivid

The Vivid project originally started as a fork of [Vundle] which became Vivid,
now [Vivid-Legacy](https://github.com/axvr/Vivid-Legacy.vim). I later
realised that a full rewrite was necessary to add such extreme "lazy loading"
features to the Vundle base. This was why this version of Vivid was created. The
current version of Vivid has ended up being a fraction of the size of the
original Vundle based version (and Vundle), it has also been massively optimised
and has fixed many of the bugs which [Vundle] had.

Due to [Vundle] being [Vivid]'s "ancestor", Vivid has inherited many of the same
commands as Vundle originally had. There are a few other things that are Vundle
like in Vivid which you can find detailed in this wiki.



[Vim]:http://www.vim.org
[Vivid]:https://github.com/axvr/Vivid.vim
[Pathogen]:https://github.com/tpope/vim-pathogen
[Vim-Plug]:https://github.com/junegunn/vim-plug
[Vundle]:https://github.com/VundleVim/Vundle.vim
[help tags]:http://vimdoc.sourceforge.net/htmldoc/helphelp.html#:helptags
[#vim]:https://www.vi-improved.org/

