# Just

Just is like makefile or package.json, except you don't want to compile at all.
It contains local aliases to command you run frequently in a project.

https://cheatography.com/linux-china/cheat-sheets/justfile/

## Install

Install
```
```

Add completion
```shell
mkdir --parents ~/.zsh/completion
just --completions zsh > ~/.zsh/completion/just.zsh
source ~/.zshrc
```

Create
```shell
touch justfile
``` 

Define your recipe
```text
hello:
   echo "Hello, world!"
```

Call it
```shell
just hello
```


## Integrate

Load `.env` file
```shell
set dotenv-load
```