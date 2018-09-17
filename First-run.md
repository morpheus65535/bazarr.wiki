>*Bazarr is not intended to be use on a temporary download folder like you could do with a post-processing script. It need to have read/write access to your media library (the same way Sonarr and Radarr do). Don't try to use it another way, you're going to fail and end up asking why.*

## 1 - Go to "Settings" page.
### In "General" tab:
*	Configure Bazarr settings (listening ip and port, base url and log level).
*	Enable the required integration (Sonarr and/or Radarr).
*	Configure Path Mappings only if you need it. Typical use case: Sonarr/Radarr access episode files trough local path (D:\episodes\file.mkv) but Bazarr access those same episode/movie files trough a network share (\\server\episodes\file.mkv). In this case, you would be configuring Path Substitutions like this: D:\episodes --> \\server\episodes. If you don't set this correctly, you'll get http error 500 later down the road.
*	Configure updates. Recommended values are "master" and automatic enabled.
### In "Sonarr" tab:
*	Configure Sonarr ip, port, base url, SSL and API key.
*       Test your Sonarr configuration.
### In "Radarr" tab:
*	Configure Radarr ip, port, base url, SSL and API key.
*       Test your Radarr configuration.
### In "Subliminal" tab:
*	Configure enabled providers and enabled languages. Enabled languages are those that you are going to be able to assign to a series later. Choose if you want Bazarr to manage only one language per series (you wont be able to have multiple subtitles files with language code in filename).
### Save those settings and restart Bazarr if required.

## 2 - Wait 2 minutes

## 3 - On the "Series" and/or "Movies" page:
*	You should now see all your series/movies listed with a wrench icon on yellow background. Those are the series/movies that need to be configured. Configure those you want to get subtitles for and select desired languages (you can use batch editor). You don't have to do this for every series/movies but it will looks cleaner without all this yellow ;-). If you don't want any substitles for a series/movies, just click on the wrench icon and then on "Save" without selecting anything.

## 4a - On each series page:
*	You should see episode files available on disk (this could take time), existing subtitles (this will definitely took time) and missing subtitles (in case you requested some and they aren't already existing).
*	If you don't see your episodes right now, wait some more time. It take time to do the initial synchronization between Sonarr and Bazarr. Scanning from disk to analyze existing subtitles is a long process (from 1 to 20 episodes by second depending on hardware).

## 4b - On each movies page:
*	You should see movie file available on disk (this could take time), existing subtitles (this will definitely took time) and missing subtitles (in case you requested some and they aren't already existing).

## 5 - On "Wanted" page, you should see all the episodes who have missing subtitles.

## 6 - Have fun!
*	Keep in mind that providers may temporary refuse connection due to connection limit exceeded or problem on the provider web service.