### What is Vivid?

<!-- This section is taken from the README -->

**Vivid is a [Vim] plugin manager** built to be minimal, fast and efficient.
Vivid is designed to allow Vim users to fine tune exactly when their plugins are
loaded into Vim. The user is encouraged to use the tools provided by Vivid to
define custom rules for managing their plugins, whilst keeping the process as
simple as possible.

**Designed to be extensible**, additional plugins can be added to change the
default behaviour of Vivid, or add additional features and tools (**WIP**).

**Vivid can be integrated into other plugins**, through the "[*Vivid Layer
Framework*]()" (**WIP**). This allows the creation of more powerful and faster
plugins, with much simpler implementation. The *VLF* essentially allows plugins
to manage other plugins, independent of what plugin manager the user chose to
use. This is possible with very little overhead because of its sheer speed, and
tiny size.


### What can Vivid do?

Vivid can do everything you would expect a plugin manager to be capable of
doing, this includes:

* Install plugins.
* Update plugins.
* Clean up unused plugins.
* Auto-enable plugins.
* Auto generate [help tags] for each plugin.

However, Vivid's feature set does not stop there, as it can also do these:

* Enable plugins exactly when you want them enabled, through scripting.
* Allow you to check if a plugin is enabled within your Vim config (even for
  plugins that don't set a `g:plugin_name_enabled` variable).
* Optimise Vim start-up time to the extreme.
* Create more powerful plugins, by utilising the *Vivid-Layer-Framework*.
* And much more.


### Why use Vivid over other plugin managers?

Here are only some of the many reasons to use Vivid over any of the other plugin
managers currently available for Vim.


#### Speed and size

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


#### Detailed documentation

Because Vivid is so very different in comparison to your typical Vim plugin
manager, documentation is of high importance to the project. Every feature
**must** be documented, and if appropriate examples should also be provided.

Vivid provides 3 places to find help, these are the [Vivid wiki], the project
[README] and of course a [Vim doc]. Each of these cover a different scope of
Vivid's features.

* The [README] gives a basic overview of all of Vivid's core features, but
  focuses on the fundamentals (and getting started) of Vivid plugin management.
* The [Vim doc] also focuses on Vivid plugin management, and goes more in depth
  than the project README (it does not contain info about installation).
* The [Vivid wiki] is the central hub which contains all information related to
  Vivid, and is by far, the most in depth of all of the documentation sources.
  The wiki is also the place to find out more about the *VLF* and Vivid
  extensions.


#### Few dependencies

Vivid requires Git and Vim 8+ (or Neovim).

Unlike some Vim plugin managers, Vivid is written in pure Vim script, so no need
to suffer through hours of pain trying to get the Python (or Ruby) bindings set
up on Windows.

Exact versions of the dependencies required can be found
[here](https://github.com/axvr/Vivid.vim/wiki/Installing-Vivid#required-dependencies).


#### Simple and minimal design

Vivid requires minimal boilerplate code in order to run, see the comparison
below:

<table>
<tr>
<td>
[Vivid]
</td>
<td>
[Vundle]
</td>
<td>
[Vim-Plug]
</td>
</tr>
<tr>
<td>
<pre lang="vim">
packadd Vivid.vim
Plugin 'romainl/vim-qf'
Plugin 'rhysd/committia.vim'
Plugin 'tpope/vim-fugitive'
" Your rules to enable plugins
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

Unlike [Vundle] and [Vim-Plug], [Vivid] does not change your Vim settings, nor
does it require you to change any settings in your Vim config, for example
`filetype off` and `filetype plugin indent on` in [Vundle] has to be changed by
the user, and in [Vim-Plug] it is automatically changed, but for [Vivid] those
don't even need to be changed.


#### Uses built in Vim features

Vivid aims to always follow [#vim]'s "do no harm" plugin rules. This means that
it will not break core Vim features, it will play nice with other plugins and
will always respect and never change your Vim settings.

Vivid latches on top of Vim's built-in package feature and adds "[Vundle] style"
features to it. It also uses Vim's messages feature (`:messages`) to display
update and install information to the user.

In fact other plugin managers can be easily used alongside Vivid, if need be.


#### Better integration with Vim Layers

Since *Vim Layers* were made possible by this project and the creation of the
*Vivid Layer Framework*, it should come as no suprise that Vivid (the core of
the *VLF*), provides the best support for *Vim layers*.


#### Automatically manage plugin directories

Unlike [Pathogen], Vivid will manage your plugin directories for you, so you
don't have to manually update and install them yourself. Just one of those
things to make your life easier.

No need for bash scripts ([vim8-pack](https://github.com/mkarpoff/vim8-pack))
or separate programs like [vim-pck](https://github.com/nicodebo/vim-pck), [pack](https://github.com/maralla/pack)
or [infect](https://github.com/csexton/infect) (which require other
dependencies) to manage your plugins, Vivid lives inside of your Vim instance,
and is written in pure Vim script.


#### Encourages users to learn how their plugins work

Vivid encourages the user to learn how their plugins work and how they can work
together more efficiently and fluidly, to improve their Vim workflow and
efficiency. This will allow optimisation of your Vim environment as you create
the perfect conditions of a plugin to be used.

It will even make you think about whether you really need all of those plugins
you have buried somewhere in your `$MYVIMRC` file.


### Why are the commands not working?

Because the *Vivid Layer Framework* enables the creation of *Vim Layers*, these
layers have to be able to work along side any Vim plugin manager. Unfortunately
this means that command collisions are likely (especially with Vundle). So a
conscious design decision was made to prevent the overwriting existing commands,
as this could confuse and inconvenience the user.

Luckily Vivid's commands are just links to functions to improve usability, and
these functions can be used in place of the commands.


### The origin of Vivid

Vivid originally started as a fork of [Vundle] \(which is now known as
[Vivid-Legacy](https://github.com/axvr/Vivid-Legacy.vim)\). The goal of the
original Vivid was to continue the development of Vundle (which had become
increasingly stagnant since 2014). Vivid also worked towards full backwards
compatibility and Vundle emulation, while improving the ease of use and cleaning
up the ancient codebase.

I soon realised that a full rewrite would be necessary to add the additional
features I wanted in Vivid, and to remove (what I considered to be) the bloat
from the Vundle base. The new version of Vivid has ended up being a fraction of
the size of Vundle, it has also been massively optimised and has fixed many of
the bugs which Vundle had.

*Vivid's goals have significantly changed since the days of Vivid-Legacy.*

Because Vivid is somewhat a descendent of Vundle, Vivid has ended up inheriting
several of Vundle's commands. There are various other things that are
"Vundle-like" in Vivid which you can find detailed in this wiki.



[Vim]:http://www.vim.org
[Vivid]:https://github.com/axvr/Vivid.vim
[Pathogen]:https://github.com/tpope/vim-pathogen
[Vim-Plug]:https://github.com/junegunn/vim-plug
[Vundle]:https://github.com/VundleVim/Vundle.vim
[help tags]:http://vimdoc.sourceforge.net/htmldoc/helphelp.html#:helptags
[#vim]:https://www.vi-improved.org/
[Vivid wiki]:https://github.com/axvr/Vivid.vim/wiki
[README]:https://github.com/axvr/Vivid.vim/blob/master/README.md
[Vim doc]:https://github.com/axvr/Vivid.vim/blob/master/doc/vivid.txt

