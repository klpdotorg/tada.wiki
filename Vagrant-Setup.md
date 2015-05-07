## Setup Vagrant and Virtualbox 

* Download [Virtualbox](https://www.virtualbox.org/) for your platform.
* Download [Vagrant](https://www.vagrantup.com/downloads.html) for your platform.
* Initialize the box using vagrant init
*      $ vagrant init ubuntu/trusty64 --provider virtualbox.
This will take some time to download the box as it is a large download and then install it on your system. So be patient.
* Also it is a good idea to quickly read through the vagrant getting documentation to customize the box. It is concise and well written. Docs at http://docs.vagrantup.com/v2/getting-started/index.html

---

## Setup Postgresql and Django

### Postgresql
* $ sudo apt-get install postgresql-9.3-postgis-2.1
* $ sudo apt-get install postgresql-server-dev-9.3

### Python
* $ apt-get install python-setuptools
* $ sudo easy_install pip
* $ sudo -H pip install virtualenv
* $ sudo -H pip install virtualenvwrapper
* Also please read [Virtualenvwrapper docs](http://virtualenvwrapper.readthedocs.org/en/latest/command_ref.html)

---

### Setup the project
* $ mkdir klp
* $ cd klp
* $ git clone https://github.com/klpdotorg/tada.git
* $ cd tada
* $ mkvirtualenv tada [EDIT: virtualenv <virtualenvname> worked for me]
* $ workon 
* $ pip install -r requirements/base.txt