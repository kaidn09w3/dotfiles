# Setup

Notes for getting these dotfiles running on a fresh Mac.

## Prerequisites

- Git
- Homebrew
- Node.js (via nvm or fnm)

## Install

Clone this repo into `~/.dotfiles`, then symlink the configs:

```sh
cd ~/.dotfiles
ln -sf ~/.dotfiles/.zshrc ~/.zshrc
ln -sf ~/.dotfiles/.gitconfig ~/.gitconfig
ln -sf ~/.dotfiles/.vimrc ~/.vimrc
```

Then reload your shell:

```sh
source ~/.zshrc
```

## Next steps

- Install global npm packages: `npm install -g pnpm eslint prettier`
- Generate a new SSH key if needed: `ssh-keygen -t ed25519 -C you@example.com`
