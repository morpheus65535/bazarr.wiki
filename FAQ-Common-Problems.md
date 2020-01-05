<a id="markdown-faq--common-problems" name="faq--common-problems"></a>
# FAQ & Common Problems
<!-- TOC -->autoauto- [FAQ & Common Problems](#faq--common-problems)auto    - [Where can I find the logs or database](#where-can-i-find-the-logs-or-database)auto    - [This path doesn't seems to be valid](#this-path-doesnt-seems-to-be-valid)auto    - [Why (or) do I need the Anti-Captcha](#why-or-do-i-need-the-anti-captcha)auto    - [Why doesn't it find any subtitles](#why-doesnt-it-find-any-subtitles)autoauto<!-- /TOC -->
<a id="markdown-where-can-i-find-the-logs-or-database" name="where-can-i-find-the-logs-or-database"></a>
## Where can I find the logs or database

>You can find the location for your database and logfile in the following location depending where and how you installed it.
**Windows Installation:**
`%programdata%\Bazarr`
 **Dockers: linuxserver/bazarr**
`/config/db` and `/config/log`
**Dockers: hotio/bazarr**
`/config/app/db` and `/config/app/log`
**Source and other Installation:**
`data directory inside bazarr root directory`

------

<a id="markdown-this-path-doesnt-seems-to-be-valid" name="this-path-doesnt-seems-to-be-valid"></a>
## This path doesn't seems to be valid

>If you're getting a error that looks like this:
>
>![image-20200105165745844.png](images/image-20200105165745844.png)
>
>This can be for various reasons, but the most common is,  Bazarr is running as a service, which causes one of two things:
>
>**Bazarr service runs under Local System account that won't be able to access network shares.**
> Run Bazarr's service as another user that has access to that share.
> You need to change the account used for Bazarr service in `services.msc` console.
>**You're using a mapped network drive (not a UNC path).**
> Change your paths to UNC paths (`\\server\share`)

------

<a id="markdown-why-or-do-i-need-the-anti-captcha" name="why-or-do-i-need-the-anti-captcha"></a>
## Why (or) do I need the Anti-Captcha

>***Some providers require a Anti-Captcha when using their API.***
>
>![image-20191224233022948](images/image-20191224233022948.png)
>
>Choose the Anti-Captcha provider you want to use. and add the needed credentials.
>We recommend [Anti-Captcha.com](https://anti-captcha.com/).

------

<a id="markdown-why-doesnt-it-find-any-subtitles" name="why-doesnt-it-find-any-subtitles"></a>
## Why doesn't it find any subtitles

> Please check if you've done the following settings.
> [First time installation configuration](/morpheus65535/bazarr/wiki/First-time-installation-configuration)

------
