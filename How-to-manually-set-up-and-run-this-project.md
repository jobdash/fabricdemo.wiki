### Set up your server and user
* Go to Digital Ocean or AWS.
* Setup the server
* Setup the user

### Set up your credentials on the server
    ssh-copy-id root@<ip-address>

### Set up your host in settings
* 

### Start the server

### Set up users

### Clone your repo
    git clone git@github.com:jobdash/fabricdemo.git

### Virtualenv
    mkvirtualenv fabdemo

### Install Pip requirements
    pip install -r requirements.txt

## Run django
    ./manage.py runserver --settings=fabdemo.settings.dev