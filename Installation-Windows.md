# Installation - Windows

------



To install Bazarr on Windows 7 or greater, just use our automated installer: [Bazarr installer](https://github.com/bazarr/bazarr.github.io/releases/latest/download/bazarr.zip)

**Please keep in mind that, by default, Bazarr service will run under Local System account that won't be able to access network shares. You need to change the account used for Bazarr service in `services.msc` console.**

If you install Bazarr in Program Files directory, the account under which it run **must have administrative privileges** for Bazarr to be able to update itself.

Bazarr settings, logs and db are stored in `C:\ProgramData\Bazarr`.

The start menu shortcut (that's opening the web UI) won't work anymore if you change Bazarr listening port or IP address.

Bazarr installed trough this installer won't update from any other branch than master. If you've hard coded something else in `config.ini`, you must change it back to `master`.

