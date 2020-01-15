= Virtualbox =

Steps:
* install virtualbox
* install kernel images: <code>sudo apt install --reinstall linux-headers-$(uname -r) virtualbox-dkms dkms</code>

Check UEFI is enabled:
* install UEFI boot manager: <code>sudo apt install efibootmgr</code>
* load it: <code>sudo efibootmgr</code>
* you should NOT get <code>EFI variables not supported</code>, but 
<pre>
BootCurrent: 0000
Timeout: 0 seconds
BootOrder: 0000,0004,0001,0002,0005,0003
</pre>

Then:
* download image: [https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/ IE on Windows]
* import in Virtualbox (File/import appliance)
* start
* if you get this error message <code>Kernel driver not installed (rc=-1908)</code>, go on:
* run <code> sudo modprobe vboxdrv </code>
* if you get <code>modprobe: ERROR: could not insert 'vboxdrv': Operation not permitted</code>
* disable UEFI secure boot in BIOS