# Pipes

## Piping

Pass some content to another command
```
echo "." | ls
```

## pass argument

Sometimes the command doesn't read form stdin, eg. `git add`

Use `xargs` to send stdin in argument  ([SO](https://unix.stackexchange.com/questions/244169/pipe-filelist-into-git-add))
```
echo "hello" | xargs echo $1
hello
```

Run command only if the pipe send something
```
echo "hello" | xargs --no-run-if-empty echo $1
```