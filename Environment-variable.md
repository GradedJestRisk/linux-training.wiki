# Environment variables

https://barker.codes/blog/loading-dot-env-files-in-a-unix-shell/

## bash

The file containing environment variable definition can be anywhere, not only in the local folder. 

```shell
FOO=bar
```

Set from `.myenvfile`
```shell
export $(grep -v '^#' .myenvfile | xargs)
```

Unset from `.myenvfile`
```shell
unset $(grep -v '^#' .myenvfile | awk 'BEGIN { FS = "=" } ; { print $1 }')
```


## direnv 
List:
* load .envrc file
* regular package

[here](https://github.com/direnv/direnv)

Make it load .env file, see [here](https://github.com/direnv/direnv/issues/348)

## dotenv 

List:
* load .env file
* zsh pluhin

[Here](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/dotenv)

## fish
Use (set -U)[http://fishshell.com/docs/current/cmds/set.html]
