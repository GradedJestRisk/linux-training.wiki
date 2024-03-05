# Kernel

## Get version

```shell
uname -r
```

## Upgrade

```shell
sudo add-apt-repository ppa:cappelikan/ppa
sudo apt update
sudo apt install mainline
```

Disable UEFI or sign with https://github.com/berglh/ubuntu-sb-kernel-signing
https://www.baeldung.com/linux/grub-set-default-entry


```shell
sudo grub-set-default 0
```
