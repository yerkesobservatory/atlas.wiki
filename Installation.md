This document details the complete installation process for getting this software up and running on a server of your choosing. This process has been tested on Arch Linux 4.10 however this process will work on any Linux/MacOS with the substitution of the appropriate system package manager (Homebrew, apt-get etc.) Please create an issue of Github if you have problems with this document on any operating system, and we will endeavour to fix/help you through the issues.

## Dependencies
This project is tested exclusively with Python 3.6, but it should work on Python > 3.4; you will need to install Python3.6 from your system package manager or compile it from source. There are also a number of other dependencies that will need to be installed (instructions are given below for Arch Linux)

    pacman -S postgresql mosquitto python
    pacaur -S git-lfs cfitsio
    git lfs install

We then clone the project into a suitable directory

    git clone http://github.com/yerkesobservatory/seo
	
Change into the directory and create a new Python virtual environment `.env`

    cd seo
    python3.6 -m venv .env
    source .env/bin/activate
	
Once this has been created, install numpy and the other python dependencies using the requirements file in the repo

    pip install numpy
    pip install -r requirements/*.txt

We then download and install a local copy of `astrometry-net`, and get an appropriate set of index files

    cd astrometry
    sh install.sh
    sh download.sh
	
Once astrometry has finished downloading the index files, you should have all the necessary software.


## Setting up PostgreSQL

We use PostgreSQL to manage users and observation tracking; the following instructions represent the most minimal installation guide. Please see a more detailed instruction guide, such as [this one](https://wiki.archlinux.org/index.php/PostgreSQL). 

Switch to the `postgres` user

    sudo -u postgres -i
	
Initialize the database system

    initdb --locale $LANG -E UTF8 -D '/var/lib/postgres/data'
	
Create a user for the account that you will be running `seo` under. For example, if my username is `john`, and I will be running the `seo` software under this name, run the following commands as the `postgres` user

    createuser --interactive john # answer yes when asked to be superuser
	
You can then leave the `postgres` user and return to your normal user

    exit
	
Create a db called `seo`

    createdb seo
	
You have successfully created the PostgreSQL database! We now need to populate it with our information. 


## Setting up the web app

Change into the `web` directory and initializae the database

    cd web/
    ./manage.py db init
	
We then create a shell and create all the appropriate tables

    ./manage.py shell
    db.create_all()
    db.session.commit()
    
You are now ready to create a SEO user for yourself to sign into the web app. 

[TODO: Creating user tokens, starting SEO services]




