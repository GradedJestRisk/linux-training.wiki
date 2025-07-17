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
diff <(echo "a" ) <(echo "a") | wc -l
#0
diff <(echo "a" ) <(echo "a") | xargs --no-run-if-empty echo "I shall not be displayed"
diff <(echo "a" ) <(echo "b") | xargs --no-run-if-empty echo "I've been run, with arguments"
```