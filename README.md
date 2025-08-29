# EZ Mac

Automation and documentation for setting up (my) Macbooks.

## Standard OOB Install

Follow the standard install process and create your user(s).

## Install Homebrew

This could be handled by Ansible, but I would rather use Homebrew to get Ansible.
The alternative would be to get Ansible from pip, but there is some extra setup and management there.
Since Homebrew will be managing the rest of my packages, I'll just start there.

https://brew.sh/

## Install Ansible via Homebrew

`brew update && brew install ansible`

## Clone the repo

`cd && mkdir git && cd git`
`git clone https://github.com/yamlinson/ez-mac.git`
`cd ez-mac`

## Customize config.yml, or copy existing file from archive

You will likely want to keep copies of each of the config.yml files you use for each machine somewhere safe.

## Let it rip

`ansible-playbook -K main.yml`

## Manual post steps

Open things like

- karabiner-elements
- neovim

Log into things like

- bitwarden
- firefox
- nextcloud

Set up things like

- Joplin syncing
