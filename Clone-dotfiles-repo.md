Avoid cloning this repo as a normally, instead use following approach to manage the dotfiles:

`$ git clone --bare <git-repo-url> $HOME/.dotfiles`

`$ alias dotfiles='/usr/bin/git --git-dir="$HOME/.dotfiles/" --work-tree="$HOME"'`

`$ dotfiles checkout`

`$ dotfiles config --local status.showUntrackedFiles no`

As shown in Arch docs, see https://wiki.archlinux.org/title/Dotfiles

