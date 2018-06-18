This document details the creation of a minimal development environment to allow development and testing of Atlas systems. 

There are two primary components to the Atlas system; the *backend* infrastructure has been developed with Python 3, specifically Python 3.6, and will **not work** with Python 2* or Python 3 < 3.5. The *frontend web app* is written in Javascript using [MeteorJS](https://www.meteor.com/). 

The majority of the testing and development has been completed on Linux 4.1*, but it has been tested on macOS 10.10/10.11 and appears to work successfully. The official _live_ deployment of the software and web server runs on Linux 4.14 (Arch Linux).

While this system has been implemented using Python, the use of a platform and language independent messaging interface allows for developers to build new modules in almost [_any_](https://github.com/mqtt/mqtt.github.io/wiki/libraries) language. 

***
### Setting up the Python backend
If you do not have Python 3.6 installed, (check with `python3 --version`), either upgrade your existing Python 3 installation, or install Python 3.6 (and `pip`) as below (instructions given for Arch Linux and macOS)

    # ARCH LINUX
    pacman -S python

    # macOS
    brew install python3
    curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py
    python3 get-pip.py
    rm get-pip.py

Change to the directory where you wish to store the code, and then clone the project

    git clone https://github.com/yerkesobservatory/atlas
	
Change into the directory and create a new Python virtual environment `.env`

    cd atlas
    python -m venv .env
    source .env/bin/activate
	
Once this has been created, install the other python dependencies using the requirements file in the repository

    pip install -r requirements.txt

You are now all set to develop Atlas code; all you need is a `config.toml` that specifies the appropriate connection settings for the telescope and other services. 

The `atlas` script in the root of the repository is responsible for starting the various Atlas services. 

To start the queue executor, run

    ./atlas start executor

or to start the telescope server, run

    ./atlas start telescope

You can even start both with

    ./atlas start telescope executor

The other available servers can be seen with

    ./atlas start

When you are finished developing for the day, run `deactivate` to deactivate the virtual environment. When you are ready to resume working, change to the `atlas` directory, and rerun `source .env/bin/activate`. 

### Setting up Javascript app
To setup the Javascript web app, install Meteor; on OS X/Linux this can be done with

    curl https://install.meteor.com/ | sh

or using your distro's package manager

    # ARCH LINUX
    pacaur -S meteor-js

Once installed, change to the `atlas/web` directory and run

    meteor npm install --save jquery babel-runtime
    meteor npm install --save bcrypt
    meteor npm install --save @babel/runtime

This will install the necessary packages. To start the local development server, run 

    meteor

Then open your favourite browser and go to

    http://localhost:3000

to see the Atlas site. 

In lieu of a setup walkthrough, the app creates a user with email `newaccount@admin.com`. The randomly-generated password for this account is printed to the Terminal in which you ran `meteor`. Sign in with this account, and then create another account for yourself. (This will be fixed in a future release)