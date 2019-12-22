# Wizzard - General (General Settings)

------

## Start-Up

![](images/image-20191221150220886.png)

### 1 - Listening IP address:

Should be the local IPv4 address of the computer running Bazarr. **Leave it as `0.0.0.0` if you want to listen on every available IP address (recommended). If you are running inside a docker container, that's the recommended value.**
### 2 - Listening port:

Should be an available TCP port on the computer running Bazarr. Default is 6767 and is the recommended value.
### 3 - Base URL:

This option give your the opportunity to serve Bazarr in a sub-directory. Ex.: `http://127.0.0.1:6767/bazarr/` instead of the default `http://127.0.0.1:6767/`
Meanly used when you use a reverse proxy, if you don't use a reverse proxy or don't know what it is leave this empty !!!

## Path Mappings for shows:

![](images/image-20191221151155713.png)

**You should only use this section if Sonarr and Bazarr use a different path to access the same episode file (.mkv).**
**(for example if you run Sonarr on a different device then Bazarr or have a Synology and mix packages with dockers.)**

Ex.:
* Sonarr path to an episode: `/media/tv_shows/seriesX/seasonX/episodeX.mkv`
* Bazarr path for the same episode: `\\nas\tv\seriesX\seasonX\episodeX.mkv`

The common part of both path can be discarded and you should use those values:
* Path for Sonarr: `/media/tv_shows/`
* Path for Bazarr: `\\nas\tv\`

## Path Mappings for movies:

![image-20191221151339958](images/image-20191221151339958.png)

Same as previous one but for Radarr vs Bazarr.

