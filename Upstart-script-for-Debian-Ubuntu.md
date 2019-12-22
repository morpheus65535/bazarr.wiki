## Be aware that this is provided as-is without any support from the team.

It is assumed that you've followed the installation instructions described here: https://github.com/morpheus65535/bazarr/wiki/Installation-Running-from-Source.

This is an init upstart file. It assumes you've installed Bazarr in:
/opt/bazarr

You have to create a bazarr.conf file in /etc/init/ (sudo nano /etc/init/bazarr.conf) that would contain the following text:

```php
description "Upstart Script to run Bazarr as a service on Ubuntu/Debian based systems, as well as others"
author "A Bazarr User"

#Set user and group for the process if desired
#setuid myUserID
#setgid myGroupID

#start after all services come up
start on runlevel [2345]
stop on runlevel [016]

# Automatically restart process if crashed
respawn

# Make sure script is started with system locale
script
    if [ -r /etc/default/locale ]; then
        . /etc/default/locale
        export LANG
    fi
    exec python /opt/bazarr/bazarr.py
end script
```
Tested on linux mint 17.2 XFCE (Ubuntu 14.04) / python 2.7.12

