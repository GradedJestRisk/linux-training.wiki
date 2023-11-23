## Docker
[https://github.com/GradedJestRisk/cicd-training/wiki/Docker Docker]

## Virtualbox

Steps:
* install virtualbox
* install kernel images: <code>sudo apt install --reinstall linux-headers-$(uname -r) virtualbox-dkms dkms</code>

Check UEFI is enabled:
* install UEFI boot manager: <code>sudo apt install efibootmgr</code>
* load it: <code>sudo efibootmgr</code>
* you should NOT get <code>EFI variables not supported</code>, but something like
```shell
BootCurrent: 0000
Timeout: 0 seconds
BootOrder: 0000,0004,0001,0002,0005,0003
```



Then:
* download image: [https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/ IE on Windows]
* import in Virtualbox (File/import appliance)
* start
* if you get this error message <code>Kernel driver not installed (rc=-1908)</code>, go on:
  * run <code> sudo modprobe vboxdrv </code>
  * if you get `modprobe: ERROR: could not insert 'vboxdrv': Operation not permitted`, then disable UEFI secure boot in BIOS - [Here for HP](https://support.hp.com/sg-en/document/c04784866) 

## LXC/LXD

[Source](https://ubuntu.com/tutorials/how-to-install-a-windows-11-vm-using-lxd#4-install-windows)

[Source](https://discourse.ubuntu.com/t/how-to-install-a-windows-11-vm-using-lxd/28940/14)

### Install 

```shell
snap install lxd
# https://linuxcontainers.org/lxc/getting-started/
sudo apt-get install lxc
lxc-checkconfig
sudo snap install distrobuilder --classic
sudo apt-get install wimtools
sudo apt-get install libwin-hivex-perl
sudo apt-get install virt-viewer
sudo apt-get install virt-viewer
```

### Create VM

```shell
export VM=windows11
lxc stop --force $VM
lxc delete $VM
lxc init $VM --vm --empty
# Add enough disk space
lxc config device override $VM root size=60GiB
# Setup RAM and CPU
lxc config set $VM limits.cpu=4 limits.memory=8GiB
# Trusted Platform Module - For Windows
lxc config device add $VM vtpm tpm path=/dev/tpm0
```

### Create installation ISO

```shell
export SOURCE_ISO_FILE=Win11_22H2_English_x64v2.iso
export TARGET_ISO_FILE=win11.lxd.iso
cd ~/Downloads
sudo distrobuilder repack-windows $SOURCE_ISO_FILE $TARGET_ISO_FILE
```

### Mount ISO to VM

The ISO will be mounted as CDROM with highest boot priority
```shell
lxc config device add $VM install disk source=<PATH-TO-ISO> boot.priority=10
```

### Start VM to install OS

```shell
lxc start $VM --console=vga
# Press a key to start from CDROM
# If you're not quick enough, boot will go on over network (PXE)
```

### Interact with container

You can connect to a running container
```shell
lxc list
lxc console $VM --type=vga
lxc config device add $VM eth1 nic name=eth1 nictype=bridged parent=lxdbr0
```


```shell
# get logs
lxc info --show-log $VM

# stop it forcefully
lxc stop --force $VM

# check configuration
lxc config show --expanded $VM
```

#### Network

https://documentation.ubuntu.com/lxd/en/latest/howto/network_create/
https://wiki.debian.org/LXC#Networking_Essentials
```shell
# Check default = here lxcbr0 LXC bridge 0
> cat /etc/lxc/default.conf
#lxc.net.0.type = veth
#lxc.net.0.link = lxcbr0

# Check available
lxc network list

# Check used

```

## QubeOS
https://www.qubes-os.org/doc/installation-guide/

https://forum.qubes-os.org/t/how-do-i-install-windows/12769


## Boxes
https://www.ctrl.blog/entry/how-to-win11-in-gnome-boxes.html