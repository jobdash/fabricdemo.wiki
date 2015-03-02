### Set up your server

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