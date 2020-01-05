<!-- TOC -->autoauto- [1. FAQ & Common Problems](#1-faq--common-problems)auto    - [1.1. Where can I find the logs or database](#11-where-can-i-find-the-logs-or-database)auto    - [1.2. This path doesn't seems to be valid](#12-this-path-doesnt-seems-to-be-valid)auto    - [1.3. Why (or) do I need the Anti-Captcha](#13-why-or-do-i-need-the-anti-captcha)auto    - [1.4. Why doesn't it find any subtitles](#14-why-doesnt-it-find-any-subtitles)autoauto<!-- /TOC -->

# 1. FAQ & Common Problems

## 1.1. Where can I find the logs or database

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

## 1.2. This path doesn't seems to be valid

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

## 1.3. Why (or) do I need the Anti-Captcha

>***Some providers require a Anti-Captcha when using their API.***
>
>![image-20191224233022948](images/image-20191224233022948.png)
>
>Choose the Anti-Captcha provider you want to use. and add the needed credentials.
>We recommend [Anti-Captcha.com](https://anti-captcha.com/).

------

## 1.4. Why doesn't it find any subtitles

> Please check if you've done the following settings.
> [First time installation configuration](/morpheus65535/bazarr/wiki/First-time-installation-configuration)

------
