This module has no settings.
## Installation:
You must install the luarocks rock pulseaudio_dbus, and also enable the `module-dbus-protocol` module for pulseaudio.

To enable the module add `pactl load-module module-dbus-protocol` to your .xinitrc or whatever is your de startup file is.

luastatus will crash if it tries to load the pulse module and the `module-dbus-protocol` is not loaded.