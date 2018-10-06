## Getting Started
First thing you'll need is a Sequestrum config in your dotfiles so it can properly manage your dotfiles.

See the [Configuration Wiki Page](https://github.com/iiPlasma/sequestrum/wiki/Configuration) for more details on how to configure the config.

## Running
```
usage: sequestrum [-h] [-i INSTALL | -r | -s | -u UNLINK]

optional arguments:
  -h, --help            show this help message and exit
  -i INSTALL, --install INSTALL
                        Install packages onto local system. Use all to install
                        all packages.
  -r, --refresh         Refresh your dotfiles based on your config.
  -s, --setup           Setup dotfile directory. Only run this once.
  -u UNLINK, --unlink UNLINK
                        Unlink packages from local system. Use all to unlink
                        all packages.
```
