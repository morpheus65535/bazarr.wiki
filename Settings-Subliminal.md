![Settings - Subliminal](https://github.com/morpheus65535/bazarr/blob/master/screenshot/5-settings/settings-4-subliminal.png?raw=true)
## Subtitles options
### Use scene name when available:
Enable this if Sonarr or Radarr are renaming files for you. Scene name is the original filename before renaming. This is going to result in more accurate subtitles.
### Minimum score for episodes:
Select the minimal score (in percentage) required for a subtitles file to be downloaded.
### Minimum score for movies:
Select the minimal score (in percentage) required for a subtitles file to be downloaded.
### Use embedded subtitles:
When disabled, this option force Bazarr to not take care of embedded subtitles when deciding if a language is missing.
### Download only monitored:
If enabled, subtitles are searched only for episodes or movies monitored in Sonarr/Radarr.
### Adaptive searching:
When enabled, this option enable search on a weekly basis for episodes or movies that are unsuccessful after 4 weeks.
## Subtitles providers
### Enabled providers:
Select the subtitles providers you would like to enable.
## Providers authentication (optional)
### Username:
Enter here the username for providers requiring authentication.
### Password:
Enter here the password for providers requiring authentication.
## Subtitles languages
### Single language:
Enable this if your want to use only one language. Be aware the language code (ex.: en) is not going to be included in the subtitles file name when enabling this.
### Enabled languages:
Select the languages you want to be able to use in Bazarr. This doesn't add any required languages to series or movies, it just filter out the language list everywhere in the UI to have a more readable drop-down.
## Series default settings
### Default enabled:
Enable the automatic selection of desired languages for new series added after the activation of this option.
### Languages:
Select the languages to be added to required languages for new series.
### Hearing-impaired:
Enable this to require hearing-impaired subtitles instead of standard one.
## Movies default settings
Same as the one for series.