

bazarr require Python 3.7 or greater and can be run from source. This will use *git* as updater, so make sure that it's installed.

## Windows:

* Install [GIT](http://git-scm.com/)
* Install Python 3.7 or greater (latest is good) from [this link](https://www.python.org/downloads/release/python-381/) and make sure to check the box to have Python directory added to the system path variable.
* Open up CMD and go to the folder you want to install bazarr. Do not use `C:\Program Files` or `C:\Program Files (x86)` as you could run into strange issues. Something like `C:\bazarr` is a better choice.
* Run `git clone https://github.com/morpheus65535/bazarr.git`.
* Go to bazarr folder `cd bazarr`.
* Install Python requirements using `pip install -r requirements.txt`.
* You can now start bazarr via `python bazarr.py` to start bazarr.
* Open your browser and go to `http://localhost:6767/`

## OS X:

* See https://github.com/morpheus65535/bazarr/wiki/Installation-MacOS

## Linux:

* (Ubuntu / Debian) Install [GIT](http://git-scm.com/) with `apt-get install git-core python3-pip python3-distutils`
* (Fedora / CentOS) Install [GIT](http://git-scm.com/) with `yum install git python3-pip python3-distutils`
* (Raspbian and maybe other ARM based distro) Install `python3-dev` with `apt-get install libxml2-dev libxslt1-dev python3-libxml2 python3-lxml unrar-free ffmpeg libatlas-base-dev`
* Upgrade Python to version 3.7 or greater.
* 'cd' to the folder of your choosing.
* Run `git clone https://github.com/morpheus65535/bazarr.git`.
* Install Python requirements using `pip install -r requirements.txt`.
  * (Raspbian) Don't worry about `lxml` not being installed at this step, you have installed the module through `apt-get` anyway.
* You can now start bazarr via `python bazarr.py` to start bazarr.
* Open your browser and go to `http://localhost:6767/`