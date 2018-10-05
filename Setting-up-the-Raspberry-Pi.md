# Installing Raspbian
Follow the guides from http://raspberrypi.org

# Disabling window manager
We don't intend to connect a monitor to the LCD. Let's disable the desktop environment to save power.

Disabling GUI is done through the `raspi-config` command in the terminal, as described here:
https://raspberrypi.stackexchange.com/a/1320

# Setting Up WiFi
WiFi setup can be done through the command line as follows:
https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

# SSH
## Enabling SSH
See how here: https://www.raspberrypi.org/documentation/remote-access/ssh/

## Raspberry IP Address
The Raspberry will by default be accessible over the local network as `raspberrypi.local`. For instance, we can PING it:
```dybber@yoga:~$ ping raspberrypi.local
PING raspberrypi.local (192.168.8.109) 56(84) bytes of data.
64 bytes from raspberrypi (192.168.8.109): icmp_seq=1 ttl=64 time=1.54 ms
64 bytes from raspberrypi (192.168.8.109): icmp_seq=2 ttl=64 time=2.13 ms
...
```

## Accessing the Raspberry Pi via SSH

## Tranfering files to the Raspberry Pi

## Mounting the Pi locally as a remote filesystem

