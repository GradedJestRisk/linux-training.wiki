# Logs

Crash 13/02/2024 on 10:33AM

## Kernel
/var/log/kern.log

## System
/var/log/syslog

## Trace a process

### strace

```shell
strace <COMMAND>
```

```shell
strace echo Hello, world!
```

List:
- system calls only `--summary-only`
- filter a system call `-e <CALL>`

Check network call
```shell
strace -e trace=network curl httpbin.org/get
```