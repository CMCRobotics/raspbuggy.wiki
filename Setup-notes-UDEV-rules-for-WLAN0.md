In order to ensure the Wifi adapter always gets assigned device **wlan0**, we need to set a udev rule :

Contributed by O. Keller (inspired by https://www.linux-tips.org/article/73/persistent-device-naming-with-udev)

```shell
# Add a new rule like so 
# KERNELS=="1-2:1.0", SUBSYSTEMS=="usb", DRIVERS=="rtl8192cu", NAME=“wlan0"
sudo nano /etc/udev/rules.d/70-persistent-net.rules
```

So as long as there is only one usb device using the rtl8192cu driver, it always gets the wlan0 assigned.
