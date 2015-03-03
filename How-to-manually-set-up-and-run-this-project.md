### Set up your server and user
* Go to your IAAS, PAAS, host of choice
* Setup the server
* Setup the users

### Set up your credentials on the server
    ssh-copy-id root@<ip-address>

### Login to the server
    ssh root@107.170.250.36

### Create the user and 
    adduser root
    visudo

### Give root privileges

### User privilege specification
    root    ALL=(ALL:ALL) ALL

### Update the OS
    sudo apt-get update
    sudo apt-get dist-upgrade
    sudo apt-get autoremove
    sudo reboot

### Install packages on server
    sudo apt-get install build-essential git libncurses5-dev nginx python-dev python-pip supervisor

### Virtualenv
    sudo pip install virtualenv virtualenvwrapper
    echo "" >> .bashrc
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> .bashrc
    exit

### Clone your repo
    git clone git@github.com:jobdash/fabricdemo.git

### Install Pip requirements
    pip install -r requirements.txt

### Copy server files

### Start the server
    service nginx restart

### Gunicorn
    service supervisor stop
    service supervisor start

## Run django
    ./manage.py runserver --settings=fabdemo.settings.dev