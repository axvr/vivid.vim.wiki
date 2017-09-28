### What is Vivid?

Vivid is a plugin manager for [Vim], designed to fast, minimal & efficient. Vivid gives the user control and freedom over their plugins, by providing many options for plugin management.

The main differentiator between Vivid and other [Vim] plugin managers is the focus on lazy loading. By default Vivid does not enable any plugins, Vivid encourages the user to define and create the rules, for exactly when plugins should be enabled. These conditions can be as complex or simple as the user wishes them to be. In fact if wanted, there is a command to just enable all of the plugins to make Vivid behave like Vundle.


### What can Vivid do?

Vivid can:

* Install plugins
* Update plugins
* Enable plugins exactly when you want them enabled
* Auto-enable plugins
* Check if a plugin is enabled
* Auto generate [help tags] for each plugins


### Any current major problems?

There is one major problem currently, and that is the lack of Windows support. Windows support is planned, and help would be appreciated (as I don't have any Windows machines to test on).


### Why use Vivid over other plugin managers?

<!-- TODO rewrite this -->

Vivid is an extremely different type of [Vim] plugin manager, as mentioned
before Vivid is focused on "lazy loading" and user control.

Because of the large focus on "lazy loading" and tiny codebase, Vivid has a very
quick start-up time.

![Vim plugin manager startup times compared](https://github.com/axvr/Vivid.vim/raw/master/images/start-up-speed-test-results.jpg)

<!-- TODO extend this -->

* Extremely quick Vim start-up time (unlike [vundle], [dein])
* Highly focused on lazy loading (unlike any other)
* Very simple and minimal design (unlike [vundle])
* Detailed documentation with examples
* Few dependencies (unlike [vundle], [vim-plug])
* Encourages user to learn how their plugins work and how they can work together more efficiently and fluidly
* Low amount of boiler-plate code to get Vivid working (unlike [vundle])
* Use either commands or functions (unlike [dein])
* Automatically manages plugin directories (unlike [vim-pathogen])


### Are there any planned features?

These are the planned features for Vivid:

* Remove unused plugins
* Async update and install of plugins
* Windows support
* Local plugin repositories (file://)
* Freeze plugins to a specific version or commit
* Update by tags
* Update from a chosen branch
* Vim help doc (similar to the Vivid wiki)
* More verbose processes (can be toggled on or off)
* Change the directory plugins are installed to



[Vim]:http://www.vim.org
[Vivid]:https://github.com/axvr/Vivid.vim
[vim-pathogen]:https://github.com/tpope/vim-pathogen
[vim-plug]:https://github.com/junegunn/vim-plug
[vundle]:https://github.com/VundleVim/Vundle.vim
[dein]:https://github.com/Shougo/dein.vim
[minpac]:https://github.com/k-takata/minpac
[pack]:https://github.com/maralla/pack
[infect]:https://github.com/csexton/infect
[vim-pck]:https://github.com/nicodebo/vim-pck
[vim8-pack]:https://github.com/mkarpoff/vim8-pack
[help tags]:http://vimdoc.sourceforge.net/htmldoc/helphelp.html#:helptags

