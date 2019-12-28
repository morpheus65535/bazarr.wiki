## Installing Bazarr as a Windows Service

Prior to doing those step, you first need to install Bazarr: https://github.com/morpheus65535/bazarr/wiki/Installation-Running-from-Source

1. Download the latest NSSM from [https://nssm.cc/download](https://nssm.cc/download). It is recommended to grab the prerelease due to a slight issue with the Windows 10 Creators Update.
2. Either place the downloaded NSSM binary in `C:\Windows\System32`, or add it to your `PATH`. This is to allow you to use NSSM from any location.
3. Run `cmd` as an Administrator and use the command `nssm install bazarr`
4. A GUI should pop up. Use the following configuration
    * Path: Should be the location to your Python 3.8 executable. Example: `C:\Python38\python.exe`
    * Startup Directory: Should be the location of your `Python38` folder. Example: `C:\Python38`
    * Arguments: Should be the location of your `bazarr.py` file. Example: `C:\bazarr\bazarr.py`
        * Please note that running Bazarr from the `Program Files` or `Program Files (x86)` directories may cause issues.
5. Under `Process Tab`, make sure to uncheck `Console Windows`.
6. Click the `Install Service` button
7. Use the command `nssm start bazarr` to initiate bazarr. It should autostart going forward.

`nssm edit bazarr` will open up the GUI for further edits.  
`nssm restart bazarr` will restart bazarr.  
`nssm stop bazarr` will stop bazarr.  
`nssm remove bazarr` will remove the Windows Service.  

* Note that this guide will work in essence for any Python script, and you can use NSSM to run most things as Windows Services through some tweaking of this overall config.