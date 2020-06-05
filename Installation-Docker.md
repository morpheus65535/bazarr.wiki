You CANNOT store your config directory over an NFS share as it is unsupported by SQLITE. You'll face a locked database error.

Feel free to use any of the following well maintained images, in no particular order:

## [linuxserver/bazarr](https://hub.docker.com/r/linuxserver/bazarr)

Maintained by: [linuxserver](https://github.com/linuxserver)  
Available tags: `latest` and `development`  
Versioned tags: `v0.8.3.4-ls59` and `600ef3ab-ls62`  
Updates: `regular and timely application updates`

Configuration files for Bazarr are stored in `/config`.

## [hotio/bazarr](https://hub.docker.com/r/hotio/bazarr)

Maintained by: [hotio](https://github.com/hotio)  
Available tags: `latest` (=`stable`), `unstable`, `stable-ffsubsync` and `unstable-ffsubsync`  
Versioned tags: `stable-0.8.3.4`, `unstable-8d9023af80974ff09fef3fb8b5f2c51a4923de1f`, `stable-ffsubsync-0.8.4.4` and `unstable-ffsubsync-cd2538656735a3ebc8357bbba33ab47128ff9ce2`  
Updates: `every 30 minutes for apps and every hour for upstream image updates`

Configuration files for Bazarr are stored in `/config/app`. 
The tags `stable-ffsubsync` and `unstable-ffsubsync` come bundled with [ffsubsync](https://github.com/smacke/ffsubsync). Add the below post-processing command to your Bazarr settings to execute `ffsubsync` on subtitle download, adjust for your own personal needs according the subsync docs.

```shell
ffsubsync "{{episode}}" -i "{{subtitles}}" -o "{{subtitles}}" >>/config/ffsubsync.log 2>&1
```

>For more info on how to configure the images, info about their used tags and their correlation to bazarr branches, visit their respective Docker Hub pages.

