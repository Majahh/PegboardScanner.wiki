## Installing Raspbian
Follow the guides from http://raspberrypi.org to transfer Raspbian to the SD Card.

## Disabling window manager
We don't intend to connect a monitor to the LCD. Let's disable the desktop environment to save power.

Disabling GUI is done through the `raspi-config` command in the terminal, as described here:
https://raspberrypi.stackexchange.com/a/1320

## Setting Up WiFi
WiFi setup can be done through the command line as follows:
https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

## SSH
### Enabling SSH
See how here: https://www.raspberrypi.org/documentation/remote-access/ssh/

### Raspberry IP Address
The Raspberry will by default be accessible over the local network as `raspberrypi.local` (mDNS, Bonjour network name). For instance, we can PING it:
```dybber@yoga:~$ ping raspberrypi.local
PING raspberrypi.local (192.168.8.109) 56(84) bytes of data.
64 bytes from raspberrypi (192.168.8.109): icmp_seq=1 ttl=64 time=1.54 ms
64 bytes from raspberrypi (192.168.8.109): icmp_seq=2 ttl=64 time=2.13 ms
...
```

We can change the hostname of the Raspberry Pi in `/etc/hostname`, which will be reflected in its mDNS network name. E.g. editing the hostname to "pi0"


### Accessing the Raspberry Pi via SSH
```ssh pi@pi0.local```

### Transferring files to the Raspberry Pi
```scp your/local/file pi@pi0.local:./where/to/place/on/the/pi```

### Changing file permissions.
It might be that you can't run a file that you have transferred to the Raspberry Pi ### because it is not executable. To check and change the permissions to executable

```ls -l```
```chmod +x [filename]```

### Mounting the Pi locally as a remote filesystem
```sshfs pi@pi0.local:. /mnt/yourmountpoint```

### Rebooting remotely
```sudo shutdown now -r```


### Using SSHFS to Mount Remote File Systems Over SSH
#### On Mac OSX
1. Download FUSE and SSHFS from the [Osxfuse site](https://osxfuse.github.io/)
2. Create a local directory in which to mount the droplet's file system
```sudo mkdir /mnt/droplet <--replace 'droplet' whatever you prefer```
3. Use sshfs to mount the file system locally
```sudo sshfs -o allow_other,defer_permissions root@xxx.xxx.xxx.xxx:/ /mnt/droplet```
4. Now you can work with files on your droplet as if it were a physical device attached to your local machine

