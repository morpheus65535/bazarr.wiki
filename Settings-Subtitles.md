## Subtitles options
![image-20191224230002985](images/image-20191224230002985.png)

#### Search for missing Subtitles frequency (in hours):
Search interval.
set it to a bigger interval if you got a big/huge library.

#### Use scene name when available:
Enable this if Sonarr or Radarr are renaming files for you. Scene name is the original filename before renaming. This is going to result in more accurate subtitles.

#### Minimum score for episodes:
Select the minimal score (in percentage) required for a subtitles file to be downloaded.
*Are your subs often out of sync raise the score!*

#### Minimum score for movies:
Select the minimal score (in percentage) required for a subtitles file to be downloaded.
*Are your subs often out of sync raise the score!*

#### Subtitle Folder:
Choose the location where you want that your subtitles will be stored, `Alongside Media File` is the recommended value.

#### Upgrade Previously Downloaded Subtitles:
Upgrade Previously Downloaded Subtitles.

#### Upgrade Frequency (In Hours):
Schedule a task to upgrade Subtitles previously downloaded by Bazarr.

#### Number of days to go back in history to upgrade Subtitles (up to 30):
Number of days to go back in history to upgrade Subtitles (up to 30).

#### Upgrade Manually Downloaded Subtitles:
Enable or disable upgrade of manually searched and downloaded Subtitles.

#### Use embedded subtitles:
When disabled, this option force Bazarr to not take care of embedded subtitles when deciding if a language is missing.

#### Ignore Embedded PGS Subtitles:
Ignores PGS Subtitles in Embedded Subtitles detection. Only relevant if 'Use embedded Subtitles' is enabled.

#### Adaptive searching:
When enabled, Bazarr will search less frequently to limit call to providers.
this option enables search on a weekly basis for episodes or movies that are unsuccessful after 4 weeks.

#### Search Enabled Providers Simultaneously:
Search multiple providers at once (Don't choose this on low powered devices)

#### Encode Subtitles To UTF8:
Re-encode downloaded Subtitles to UTF8. Should be left enabled in most case.

## Anti-Captcha Options
>***Some providers require a Anti-Captcha when using their API.***

![image-20191224233022948](images/image-20191224233022948.png)

Choose the Anti-Captcha provider you want to use. and add the needed credentials.
>We recommend Anti-Captcha.

## Subtitles providers
![image-20191221155333060](images/image-20191221155333060.png)

Select the subtitles providers you would like to enable.
Hover over the question mark to see which language they support. it's best to select multiple providers and create/use a account with them especially when you got allot of wanted subtitles.

If possible don't forget to support them for their free service*

#### Enabled providers:
Select the subtitles providers you would like to enable.

#### Subtitles languages
![image-20191221155809565](images/image-20191221155809565.png)

#### Single Language:
We don't recommend enabling this option unless absolutely required (ie: media player not supporting language code in subtitles filename).
Be aware the language code (ex.: en) is not going to be included in the subtitles file name when enabling this.
**Recommended value is off**

#### Enabled languages:
Select the languages you want to be able to use in Bazarr. This doesn't add any required languages to series or movies, it just filter out the language list everywhere in the UI to have a more readable drop-down.

## Series default settings
![image-20191221160456756](images/image-20191221160456756.png)

#### Default enabled:
Enable the automatic selection of desired languages for new series added **after** the activation of this option.

#### Languages:
Select the languages to be added to required languages for new series.

#### Hearing-impaired:
Enable this to require hearing-impaired subtitles instead of standard one.

#### Forced:
Forced subtitle is the subtitle appearing on screen when the characters speak a foreign or alien language, or there is a sign, location, or other text in a scene.

- Like Drakhari in Game of Thrones.
- Star Trek when some speaks Klingon.

Values:

- False: Disabled.
- True: Search for only forced subtitles. (keep in mind that forced sub isn't available in many languages and hard to find).
- Both: Search for normal subtitles and for forced subtitles. 

Both: Search for normal subtitles and for forced subtitles. 

## Movies default settings
![image-20191221160533134](images/image-20191221160533134.png)

Same as the one for series.
