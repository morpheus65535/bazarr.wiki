![image-20191224224330445](images/image-20191224224330445.png)

## Connection settings
#### Settings validation:
You have to click the "Test" button after filling in the other fields. You can't go further until the test is successful.

#### Use Radarr:
Enable this to use Radarr integration. Required if you want to get subtitles for your movies.

#### Hostname or IP address:
Enter the hostname or the IP address of the computer running your Radarr instance.
>**Be aware that when using Bazarr in docker, you cannot reach another container on the same Docker host using the loopback address (ex.: 127.0.0.1). Loopback address refer to the Bazarr Docker container, not the Docker host.**

#### Listening port:
Enter the TCP port of your Radarr instance. Default is 8989.

#### Base URL:
Mainly used by those who expose Radarr behind a reverse proxy (ex.: /radarr). Don't forget the leading slash. In fact, it should look exactly the same as in Radarr settings.
Meanly used when you use a reverse proxy, if you don't use a reverse proxy or don't know what it is leave this empty !!!

#### SSL enabled:
Enable this if your Radarr instance is exposed trough SSL.
Not needed if you reach it with a local address.

#### API key:
Enter your Radarr API key here.

#### Download Only Monitored:
Automatic download of Subtitles will only happen for monitored episodes in Radarr.

## Synchronization
#### Full sync frequency:
Choose the frequency used for full refresh of subtitles available on disk.
