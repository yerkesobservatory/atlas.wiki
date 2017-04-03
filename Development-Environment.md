This document details the creation of a minimal development environment to allow for the development of your own modules and components that can interface with the Stone Edge Observatory infrastructure; it _is not_ an installation guide and will not allow you to access the web app or database functionality. If you wish to develop the web app, or want to install the complete software environment, please see the [installation](https://github.com/yerkesobservatory/seo/wiki/Installation) guide. 

**macOS Users:** This guide assumes that you have Homebrew installed; installing this software will be extremely difficult without Homebrew so we _strongly suggest_ that you install it (see instructions [here](https://brew.sh/))  

***

While this system has been implemented using Python, the use of a platform and language independent messaging interface allows for developers to build new modules in almost [_any_](https://github.com/mqtt/mqtt.github.io/wiki/libraries) language. 

This infrastructure has been developed with Python 3, specifically Python 3.6, and will **not work** with Python 2* or Python 3 < 3.5. The majority of the testing and development has been completed on Linux 4.10, but it has been tested on macOS 10.10/10.11 and appears to work successfully. The official _live_ deployment of the software and web server runs on Linux 4.10 (Arch Linux).

If you do not have Python 3.6 installed, (check with `python3 --version`), either upgrade your existing Python 3 installation, or install Python 3.6 as below (instructions given for Arch Linux and macOS)

    # ARCH LINUX
    pacman -S python

    # macOS
    brew install python3
    curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py
    python3 get-pip.py
    rm get-pip.py

Change to the directory where you wish to store the code, and then clone the project

    git clone http://github.com/yerkesobservatory/seo
	
Change into the directory and create a new Python virtual environment `.env`

    cd seo
    python3.6 -m venv .env
    source .env/bin/activate
	
Once this has been created, install `numpy` and the other python dependencies using the requirements file in the repository

    pip install numpy
    pip install -r requirements/server.txt

You are now all set to develop your own modules; all you need is a `config.yaml` that specifies the appropriate connection settings. When you are finished developing for the day, run `deactivate` to deactivate the virtual environment. When you are ready to resume working, change to the `seo` directory, and rerun `source .env/bin/activate`. 