### Set up your server and user
* Go to your IAAS, PAAS, host of choice
* Setup the server

### Set up your credentials on the server
    ssh-copy-id root@<ip.address>

### Login to the server
    ssh root@107.170.250.36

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
    echo "export DJANGO_SETTINGS_MODULE='jobdash.settings.dev_server'" >>      ~/.virtualenvs/jobdash_env/bin/postactivate
    touch ~/.virtualenvs/jobdash_env/.project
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
    service supervisor stop
    service supervisor start

## Run django
    ./manage.py runserver --settings=fabdemo.settings.dev