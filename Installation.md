# Installation

> As this library requires much of flash memory, it's recommanded to use an **Arduino Mega 2560 R3** or **Zero** with a **Yún Shield** if your pre-existed sketches were large.

## Arduino Library

- In Arduino IDE, select `Sketch > Include Library > Add .ZIP Library`.
- Choose **DuoKit** folder within the `/lib/` folder of this repo.
- Restart Arduino IDE.

*Or simply create a symlink to the repo (e.g. macOS):*
```
ln -s lib/Arduino/DuoKit ~/Documents/Arduino/libraries/DuoKit
```

## OpenWRT Configuration

### For Arduino Yún:

> Make sure you have firmware version **v1.5.3** or higher to prevent network issues.

- Set **REST API Access** to **Open** in WebUI on your Arduino Yún before using this example.
- SSH into your Arduino Yún via `ssh root@arduino.local`.
- Use the following command to add `_http._tcp` service to avahi-daemon:

```
wget --no-check-certificate -O /etc/avahi/services/duokit.service https://raw.githubusercontent.com/x43x61x69/DuoKit/master/misc/avahi-service/duokit.service
avahi-daemon --reload
```

> If you get `wget: can't execute 'openssl': No such file or directory` error:
> ```
> opkg update
> opkg install wget ca-certificates
> ```

### For LinkIt 7688 Duo:

> Make sure you have firmware version **v0.9.4** or higher to prevent network issues.

Enable Yun Bridge on LinkIt 7688 Duo before use this library:
```
uci set yunbridge.config.disabled='0'
uci commit
reboot
```
### For other Arduino Yún compatibles:

You may need to setup **Avahi** to be discovered by Bonjour:
```
opkg update
opkg install dbus dbus-utils
opkg install avahi-daemon
opkg install avahi-dnsconfd avahi-utils
reboot
```