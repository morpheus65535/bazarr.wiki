## Be aware that this is provided as-is without any support from the team.

It is assumed that you've followed the installation instructions described here: https://github.com/morpheus65535/bazarr/wiki/Installation-Running-from-Source.

This is a systemd service file created by a user (@neuman1812) of Bazarr. It assume you've installed Bazarr in: `/opt/bazarr`.

You have to create a `bazarr.service` file in `/etc/systemd/system` that would contain the following text:

```
[Unit]
Description=bazarr Daemon
After=syslog.target network.target

[Service]
User=pi  (or user name of choice)
Group=pi

Type=simple
ExecStart=/usr/bin/python /opt/bazarr/bazarr.py
TimeoutStopSec=20
KillMode=process
KillSignal=SIGINT
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

@neuman1812 says:
> This is tested and working on my Raspberry pi 3, running Debian Stretch and python 2.7.13