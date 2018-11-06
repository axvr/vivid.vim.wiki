### What is Vivid?

**Vivid is a [Vim] plugin manager**, built to be minimal, fast and efficient.
Vivid provides Vim users with simple, but powerful tools, which allow them to
fine tune exactly when their plugins should be enabled.

Vivid focuses on being as minimal as possible, while still getting the job
done, because of this some features (e.g. parallel install/update of plugins)
are outside the scope of the project.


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
* And even more.


### Why use Vivid over other plugin managers?

Here are only some of the many reasons to use Vivid over any of the other plugin
managers currently available for Vim.


#### Tiny size

One major goal of Vivid is to be as minimal as possible while still providing
all the necessary features required of a plugin manager. It strives to follow
the Unix philosophy as closely as possible. Because of this (somewhat extreme)
minimalism, there are some features which are very common in other plugin
managers that are not included in Vivid, as they do not align with this goal.
Probably the biggest of these features is the parallel install and update of
plugins.

There are many advantages to having such a small codebase, one of the big ones
is it has very little impact on the start-up time of Vim. Another is the
reduced likelihood of bugs, and that code is much easier to hack on.


#### Detailed documentation

Vivid provides 3 places to find help, these are the [Vivid wiki], the project
[README] and of course a [Vim doc]. Each of these cover a different scope of
Vivid's features.

* The [README] gives a basic overview of all of Vivid's core features, but
  mainly focuses on the fundamentals of plugin management with Vivid.
* The [Vim doc] focuses on plugin management with Vivid, and goes more in
  depth than the project README (it does not contain info about installation).
* The [Vivid wiki] contains all information related to Vivid, and contains
  information on installation, plugin management and a FAQ.


#### Few dependencies

Vivid requires Git and Vim 8+ (or Neovim).

Unlike some Vim plugin managers, Vivid is written in pure Vim script, so no need
to suffer through hours of pain trying to get the Python (or Ruby) bindings set
up (especially on Windows).

Exact versions of the dependencies required can be found
[here](Installing-Vivid#required-dependencies).


#### Simple and minimal design

Vivid requires minimal boilerplate code in order to run, see the comparison
below:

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

Unlike other plugin managers such as [Vundle] and [Vim-Plug], [Vivid] does not
change your Vim settings, nor does it require you to change any settings in
your Vim config. This can be clearly seen with the `filetype off` and `filetype
plugin indent on` settings.  For [Vundle] these need to be changed by the user,
whereas [Vim-Plug] changes them automatically, but [Vivid] doesn't even need
these to be modified at all.


#### Uses built in Vim features

Vivid tries to follow [#vim]'s "do no harm plugin" rules. This means that it
will never break (or replace) core Vim features, it will play nice with other
plugins and will always respect and never change your Vim settings.

Vivid latches on top of Vim's built-in package feature and adds "[Vundle]-like"
features to it (as well as many of it's own features). It even uses Vim's
`:messages` feature to display update and install information to the user.


#### Automatically manage plugin directories

Unlike plugin managers such as [Pathogen] and the stock Vim packages feature,
Vivid will automatically manage your plugins for you. This means that you don't
have to manually update and install them yourself!

There is no need for or separate programs (such as
[pack](https://github.com/maralla/pack),
[vim-pck](https://github.com/nicodebo/vim-pck),
[vim8-pack](https://github.com/mkarpoff/vim8-pack) or
[infect](https://github.com/csexton/infect) which all require additional
dependencies) to manage your plugins. Instead, Vivid lives inside of your Vim
instance, and is written in pure Vim script.


#### Encourages users to learn how their plugins work

Vivid will encourage you the user to learn how your plugins actually work, and
how to make them work together much more efficiently and consistently. This can
allow you to significantly improve your workflow, and optimise your Vim
configuration.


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
