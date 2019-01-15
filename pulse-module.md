This module has no settings.
## Local Installation (recommended):
First enable the pulseaudio dbus module by writing the following lines in `~/.config/pulse/default.pa`:
```ini
### Load system-wide config
.include /etc/pulse/default.pa

### DBus protocol, used by coffeestatus
.ifexists module-dbus-protocol.so
load-module module-dbus-protocol
.endif
```

Then install the luarocks rock using the following command:
```bash
luarocks install --local pulseaudio_dbus
```

Finally make sure that the path set by luarocks is exported before starting coffeestatus. For example you could add the following line to your `~/.xinitrc`:
```bash
eval $(luarocks path --bin)
```

You should now be able to add the pulse module to your coffeestatus config and see it working.

## Global Installation (not recommended):
First enable the pulseaudio dbus module by adding/uncommenting the following lines config in `/etc/pulse/default.pa`:
```ini
.ifexists module-dbus-protocol.so
load-module module-dbus-protocol
.endif
```

Then install the luarocks rock using the following command:
```bash
sudo luarocks install pulseaudio_dbus
```

You should now be able to add the pulse module to your coffeestatus config and see it working.