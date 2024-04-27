# Logs

Syslog has an interesting design
> It allows separation of the software that generates messages, the system that stores them, and the software that reports and analyzes them. Each message is labeled with a facility code, indicating the type of system generating the message, and is assigned a severity level.

https://en.wikipedia.org/wiki/Syslog

## Boot and some devices (dmesg)

Last log
```shell
dmesg
```
All logs
```shell
journalctl --dmesg
```

## Kernel
/var/log/kern.log

## System

Get file
```shell
tail /var/log/syslog
```

Or invoke
```shell
journalctl --system --follow
```

```shell
journalctl --user --follow
```

Configuration is stored in `/etc/rsyslog.conf`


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