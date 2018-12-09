![Settings - Sonarr](https://github.com/morpheus65535/bazarr/blob/master/screenshot/5-settings/settings-2-sonarr.png?raw=true)
## Connection settings
### Settings validation:
You have to click the "Test" button after filling in the other fields. You can't save settings until the test is successful.
### Hostname or IP address:
Enter the hostname or the IP address of the computer running your Sonarr instance. Be aware that when using Bazarr in docker, you cannot reach another container on the same Docker host using the loopback address (ex.: 127.0.0.1). Loopback address refer to the Bazarr Docker container, not the Docker host.
### Listening port:
Enter the TCP port of your Sonarr instance. Default is 8989.
### Base URL:
Mainly used by those who expose Sonarr behind a reverse proxy (ex.: /sonarr). Don't forget the leading slash. In fact, it should look exactly the same as in Sonarr settings.
### SSL enabled:
Enable this if your Sonarr instance is exposed trough SSL.
### API key:
Enter your Sonarr API key here.
## Synchronization
### Full sync frequency:
Choose the frequency used for full refresh of subtitles available on disk.