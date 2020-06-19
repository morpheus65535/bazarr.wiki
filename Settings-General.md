## Start-Up
![image-20191224215909111](images/image-20191224215909111.png)

#### Listening IP address:
Should be the local IPv4 address of the computer running Bazarr.
>**Leave it as `0.0.0.0` if you want to listen on every available IP address (recommended). If you are running inside a docker container, that's the recommended value.**

#### Listening port:
Should be an available TCP port on the computer running Bazarr. Default is 6767 and is the recommended value.

#### Base URL:
This option give your the opportunity to serve Bazarr in a sub-directory. Ex.: `http://127.0.0.1:6767/bazarr/` instead of the default `http://127.0.0.1:6767/`
>Meanly used when you use a reverse proxy, if you don't use a reverse proxy or don't know what it is leave this empty !!!

#### Enable debug logging:
This option enable debug logging and should be enabled for a short period to facilitate debugging process.

#### Enable chmod:
This option, only available on *nix based operating system, give the possibility to set permission on subtitles file created by Bazarr.

#### Set subtitle file permissions to:
This field is used to specify the desired permission to be applied on subtitles file. You can take a look at Plex [Linux Permissions Guide](https://support.plex.tv/articles/200288596-linux-permissions-guide/) for reference or you can use the [Unix Permissions Calculator](http://permissions-calculator.org/).

#### Page size:
Give the opportunity to select how many items are showed on each page.

## Proxy settings
![image-20191224221102238](images/image-20191224221102238.png)

#### Proxy type:
Select the desired proxy type from HTTP(S), Socks4 or Socks5.

#### Hostname:
Enter here the hostname of your proxy.

#### Port:
Enter here the TCP port of your proxy.

#### Username:
Enter here the username (if required) to authenticate to your proxy.

#### Password:
Enter here the password (if required) to authenticate to your proxy.

#### Ignored addresses:
Enter here (if required), a list of comma separated hostname or IPv4 addresses to be excluded from going through the proxy.

## Security settings
![image-20191224221317419](images/image-20191224221317419.png)

#### Authentication:
Select the type of authentication process desired from basic (browser popup) or forms login. Be aware that basic auth is not secure if not used in conjonction with SSL (using a reverse proxy).

#### Username:
Enter here the username to access Bazarr.

#### Password:
Enter here the password to access Bazarr.

#### API Key:
Your API Key.

## Integration settings
![image-20191224221436309](images/image-20191224221436309.png)

#### Use Sonarr:
Enable this option to synchronize series and episodes from Sonarr.

#### Use Radarr:
Enable this option to synchronize movies from Radarr.

## Path Mappings for shows:
![](images/image-20191221151155713.png)

>**You should only use this section if Sonarr and Bazarr use a different path to access the same episode file (.mkv).**
>**(for example if you run Sonarr on a different device then Bazarr or have a Synology and mix packages with dockers.)**
>
>![animated-exclamation-mark-image-0006](images/animated-exclamation-mark-image-0006.gif)**IF YOU GOT THE SAME VALUES ON BOTH SIDES THEN YOU DON'T NEED IT !!!**
>
>**IT SHOULD ALSO BE REMOVED OR ELSE YOU WILL GET A ERROR.![animated-exclamation-mark-image-0006](images/animated-exclamation-mark-image-0006.gif)**

Examples:
* Sonarr path to an episode: `/media/tv_shows/seriesX/seasonX/episodeX.mkv`
* Bazarr path for the same episode: `\\nas\tv\seriesX\seasonX\episodeX.mkv`

The common part of both path can be discarded and you should use those values:
* Path for Sonarr: `/media/tv_shows/`
* Path for Bazarr: `\\nas\tv\`

## Path Mappings for movies:

![image-20191221151339958](images/image-20191221151339958.png)

Same as previous one but for Radarr vs Bazarr.

## Post-processing
![image-20191224221856242](images/image-20191224221856242.png)

#### Use post-processing:
Enable the execution of a script or binary with arguments after the successful download of a subtitles file.

#### Post-processing command:
Enter in this field the script or binary path to execute with the desired arguments. Please be aware that double-quote could be necessary around arguments.

## Updates
> **NOT VISIBLE IN DOCKERS**

![image-20191224222206202](images/image-20191224222206202.png)

#### Branch (only when running from source):
Select the desired branch from master or development. Be aware that running development branch could result in instabilities.

#### Automatic:
Install automatically new update when available and display a restart required banner under the menu bar.

## Analytics
![image-20191224222423074](images/image-20191224222423074.png)

#### Analytics
Send anonymous usage information, nothing that can identify you. This includes information on which providers you use, what languages you search for, Bazarr, Python, Sonarr, Radarr and what OS version you are using. We will use this information to prioritize features and bug fixes. Please, keep this enabled as this is the only way we have to better understand how you use Bazarr.
