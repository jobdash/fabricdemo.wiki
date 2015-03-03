### Set up your server and user
* Go to your IAAS, PAAS, host of choice
* Setup the server
* Setup the users

### Set up your credentials on the server
    ssh-copy-id root@<ip-address>

### Install packages on server
    apt get install build-essential git libncurses5-dev nginx python-dev python-pip supervisor

### Copy server files

### Start the server
* Fire up gunicorn

   GUNICORN COMMAND HERE

### Clone your repo
    git clone git@github.com:jobdash/fabricdemo.git

### Virtualenv
    mkvirtualenv fabdemo

### Install Pip requirements
    pip install -r requirements.txt

## Run django
    ./manage.py runserver --settings=fabdemo.settings.dev