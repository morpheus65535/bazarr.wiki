## Docker:
You can use [this image](https://hub.docker.com/r/morpheus65535/bazarr) to quickly build your own isolated app container. It's based on the Linux instructions above. For more info about Docker check out the [official website](https://www.docker.com).

## Compatibility:
Thanks to [etheld](https://github.com/etheld), you can run Bazarr multi architecture image on the following architecture:
* amd64 - morpheus65535/bazarr:latest
* armhf - morpheus65535/bazarr:armhf-latest
* arm64 - morpheus65535/bazarr:arm64-latest

## Container creation:

```
docker create \
    --name=bazarr \
    -p 6767:6767 \
    -v /path/to/series/directory:/tv \
    -v /path/to/movies/directory:/movies \
    -v /path/to/config/directory/on/host:/bazarr/data \
    -e TZ=America/Toronto \
    --restart=always \
    morpheus65535/bazarr:latest
```

* `-p 6767` - the port(s)
* `-v /bazarr/data` - Bazarr Application Data
* `-v /tv` - Your Series Folder
* `-v /movies` - Your Movies Folder
* `-e PGID` for for GroupID - see below for explanation
* `-e PUID` for for UserID - see below for explanation
* `-e TZ` for timezone information, eg America/Toronto

## Localtime
It is important that you set the TZ variable.

## User / Group Identifiers:
Sometimes when using data volumes (-v flags) permissions issues can arise between the host OS and the container. We avoid this issue by allowing you to specify the user PUID and group PGID. Ensure the data volume directory on the host is owned by the same user you specify and it will "just work".

In this instance PUID=1001 and PGID=1001. To find yours use id user as below:

```
  $ id <dockeruser>
    uid=1001(dockeruser) gid=1001(dockergroup) groups=1001(dockergroup)
```