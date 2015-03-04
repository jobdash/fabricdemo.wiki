### Set up your server and user
* Go to your IAAS, PAAS, host of choice
* Setup the server

### Login to the server
    ssh root@<ip.address>

### Create the user and give root privileges
    adduser ubuntu
    visudo

### User privilege specification
    root    ALL=(ALL:ALL) ALL
Add the following line

    ubuntu  ALL=(ALL) NOPASSWD: ALL

#### Copy user's ssh key to server
    ssh-copy-id -i ubuntu@<ip.address>

### Update the OS
    sudo apt-get update
    sudo apt-get dist-upgrade
    sudo apt-get autoremove
    sudo reboot

### Install packages on server
    sudo apt-get install build-essential git libncurses5-dev nginx python-dev python-pip supervisor

### Install Virtualenv
    sudo pip install virtualenv virtualenvwrapper
    echo "" >> .bashrc
    echo "source /usr/local/bin/virtualenvwrapper.sh" >> .bashrc
    exit

### Make a virtualenv
    mkvirtualenv fabdemo
    echo "" >> ~/.virtualenvs/fabdemo/bin/postactive
    echo "export DJANGO_SETTINGS_MODULE='fabricdemo.settings.dev_server'" >>      ~/.virtualenvs/fabdemo/bin/postactivate
    touch ~/.virtualenvs/fabdemo/.project
    echo "/home/ubuntu/fabricdemo" >> ~/.virtualenvs/fabdemo/.project

### Add ssh key to github
    ssh-keygen -t rsa -C <your@email.com>
    $ cat ~/.ssh/id_rsa.pub

### Clone your repo
    git clone git@github.com:jobdash/fabricdemo.git

### Use virtualenv
    workon fabdemo

### Install Pip requirements
    pip install -r requirements.txt

### Setup server

    sudo rm /etc/nginx/sites-enabled/default
    sudo touch /etc/nginx/sites-available/fabricdemo.conf
    cd /etc/nginx/sites-enabled
    sudo ln -s ../sites-available/fabricdemo.conf
    sudo vim /etc/nginx/sites-available/fabricdemo.conf

### Start the server
    sudo service nginx restart

### Gunicorn
Create the gunicorn supervisor configuration

    sudo touch /etc/supervisor/conf.d/gunicorn.conf
    sudo vim /etc/supervisor/conf.d/gunicorn.conf 

Load the new configuration file
    
    sudo supervisorctl reread
    sudo supervisorctl reload

Make sure the gunicorn is started

    sudo service supervisor restart gunicorn

Test that the application is up by going to `<ip.address>/hello/`