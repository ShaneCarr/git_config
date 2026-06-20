# Git Review Config

Portable Git/lazygit/delta/fzf setup for PR-style review workflows.

## Backed up files

- gitconfig.mac: Mac ~/.gitconfig
- lazygit/config.yml: lazygit config
- bin/git-pr-review: fzf + delta PR review navigator
- gitignore_global: optional global gitignore

## Core concepts

pr-committed = merge-base(origin/master, HEAD) -> HEAD
pr-staged    = merge-base(origin/master, HEAD) -> staging area
pr-working   = merge-base(origin/master, HEAD) -> working tree
drift         = merge-base(origin/master, HEAD) -> origin/master

## Mac restore

cpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcp_glcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcpcpcpcpc$Pcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpc 'ecpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcpcconfcpcpcgit git-delta fzf ripgrep

## Linux restore

Install tools first.

Ubuntu/Debian:

sudo apt update
sudo apt install -y git fzf ripgrep
sudo apt install -y git-delta lazygit || true

Fedora:

sudo dnf install -y git fzf ripgrep git-delta lazygit

Arch:

sudo pacman -S git fzf ripgrep git-delta lazygit

Restore files:

mkdir -p ~/.config/lazygit ~/.local/bin

cp lazygit/config.yml ~/.config/lazygit/config.yml
cp bin/git-pr-review ~/.local/bin/git-pr-review
chmod +x ~/.local/bin/git-pr-review

cp gitignore_global ~/.gitignore_global 2>/dev/null || true

Make sure ~/.local/bin is in PATH:

echo $PATH | grep -q "$HOME/.local/bin" || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

Do not blindly copy gitconfig.mac to Linux if it contains Mac paths or Mac credential helper paths. Use it as a reference.

On Linux, change this:

[core]
    excludesfile = ~/.gitignore_global
    pager = delta

Avoid copying Mac-specific credential helper paths unless those paths exist on Linux.

## Commands

git-pr-review working
git-pr-review staged
git-pr-review committed
git-pr-review drift

Meaning:

working   = fork point -> working tree
staged    = fork point -> staging area
committed = fork point -> HEAD
drift     = fork point -> origin/master

Inside lazygit, custom keys should map to:

P = PR working-tree preview
I = PR staged/index preview
H = PR committed-only preview
D = master drift preview
