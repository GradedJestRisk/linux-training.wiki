# Bluetooth

## Configure controller

Start controller
```shell
bluetoothctl power on
bluetoothctl discoverable on
bluetoothctl pairable on
```

## Setup device

Search all devices (Stop it after a while)
```shell
bluetoothctl scan on
```

List discovered services
```shell
bluetoothctl devices
```

You'll get Mac adresses and devices names
```shell
Device 88:C9:E8:D6:76:0B HEADPHONES
Device E4:CD:7D:FA:70:24 MOUSE
```

Then pair (one time)
```shell
bluetoothctl pair $DEVICE_MAC_ADRESS
```

Prevent auto-pairing
```shell
bluetoothctl untrust $DEVICE_MAC_ADRESS
```

## Connect and disconnect device

Connect
```shell
bluetoothctl connect $DEVICE_MAC_ADRESS
```

Disconnect
```shell
bluetoothctl disconnect $DEVICE_MAC_ADRESS
```



## Packages

`bluez` apt package provide a CLI `bluetoothctl`
https://www.bluez.org/

`blueman` apt package provide a GUI
https://github.com/blueman-project/blueman

