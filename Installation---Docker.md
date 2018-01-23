## Docker:
* You can use [this image](https://hub.docker.com/r/morpheus65535/bazarr) to quickly build your own isolated app container. It's based on the Linux instructions above. For more info about Docker check out the [official website](https://www.docker.com).

```
docker create \
    --name=bazarr \
    -v /etc/localtime:/etc/localtime:ro \
    -v /etc/timezone:/etc/timezone:ro \
    -v /path/to/series/directory:/tv \
    -v /path/to/config/directory/on/host:/bazarr/data \
    -p 6767:6767 \
    --restart=always \
    morpheus65535/bazarr:latest
```

-p 6767 - the port(s)
-v /bazarr/data - Bazarr Application Data
-v /tv - Your Series Folder
-e PGID for for GroupID - see below for explanation
-e PUID for for UserID - see below for explanation
-e TZ for timezone information, eg America/Toronto

## User / Group Identifiers:
Sometimes when using data volumes (-v flags) permissions issues can arise between the host OS and the container. We avoid this issue by allowing you to specify the user PUID and group PGID. Ensure the data volume directory on the host is owned by the same user you specify and it will "just work".