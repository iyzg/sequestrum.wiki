## Config File
The Sequestrum config system uses YAML. Your config file has to be named within config.yaml for Sequestrum to detect it.

## Example Config
```
options:
    base: &base
        dotfileDirectory: .dotfiles
    
    vimPackage:
        directoryName: vim
        links:
            - vimrc: .vimrc
            - vim-plugins: .vim/plugins
```

In this example config, we've included the bare minimums. You'll need to start your config with `options:`. 
Then you'll need a base package which has the folder your dotfiles are stored in. The rest can be directly copied
from this example config. Sequestrum handles files in the same way a package manager would with different "packages"

## Packages
As you'll notice the each set of links you want to group will need their own package.
You can name these whatever you like as long as they end in "Package" (ex.
vimPackage or binPackage). 

## Options
- [Mandatory] directoryName: Name of package folder
- [Mandatory] links: Self explanatory
- [Optional] commandsBefore: Commands ran before operations
- [Optional] commandsAfter: Commands ran after operations

## Option Formats
1. directoryName:
```
directoryName: <name>
```
2. links:
```
links:
    - <dotfile filename>: <local filename>
```    
3. commandsBefore:
```
commandsBefore:
    - (list of commands to run)
    - (second command)
    - (etc.)
```
4. commandsAfter:
```
commandsAfter:
    - (list of commands to run)
    - (second command)
    - (etc.)
```
