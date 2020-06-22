## Be aware that this is provided as-is without any support from the team.

It is assumed that you've followed the installation instructions described here: https://github.com/morpheus65535/bazarr/wiki/Installation-Running-from-Source.

This is a systemd service file created by users of Bazarr. It assume you've installed Bazarr in: `/opt/bazarr`.

You have to create a `bazarr.service` file in `/etc/systemd/system` that would contain the following text:

```php
[Unit]
Description=Bazarr Daemon
After=syslog.target network.target
# After=syslog.target network.target sonarr.service radarr.service

[Service]
WorkingDirectory=/opt/bazarr/
User=your_user(username of your choice)
Group=your_group(group of your choice)
UMask=0002
Restart=on-failure
RestartSec=5
Type=simple
ExecStart=/usr/bin/python3 /opt/bazarr/bazarr.py
KillSignal=SIGINT
TimeoutStopSec=20
SyslogIdentifier=bazarr
ExecStartPre=/bin/sleep 30

[Install]
WantedBy=multi-user.target
```

Then you need to enable the service using `sudo systemctl enable bazarr`

