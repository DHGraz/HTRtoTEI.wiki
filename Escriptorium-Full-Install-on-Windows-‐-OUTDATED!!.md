## Prerequisites

###  WSL on Windows 

**!!WSL Version 2!!** <br/>

Check version: 	         `wsl -v` <br/>
Update version: 	`wsl -–set-default-version 2` <br/>

### Git

### Optional: Windows Terminal

Get the Windows Terminal from the Windows Store if not yet installed. 

## Full Install Process


### Step 1: Get Ubuntu (v24.04)

In terminal: `wsl --install Ubuntu-24.04` <br/>

* Set a Username 
* Set a **memorizable** password 

**Optional:** Set Ubuntu-24.04 as default in Windows terminal 

***

***

### Step 2: Set up necessities in Ubuntu

* Open Ubuntu 24.04 in terminal // Open the terminal if you set Ubuntu as default 

In Ubuntu Terminal: 
1. Set Up Postgres		

`sudo apt install postgresql postgresql-contrib` <br/>
`sudo apt install postgresql postgresql-contrib –fix-missing` <br/>
`sudo apt install postgresql-client-16` <br/>
`sudo apt --fix-broken install` <br/>
`sudo apt-get update` <br/>	
`sudo -i -u postgres`				                    _switches to postgres user_ <br/>
`createuser --interactive` <br/>
`Enter name of role to add:`     					_enter **UNIX username you chose before**!_                                                               
`Shall the new role be a superuser? (y/n) y` <br/>
`exit`                                      					_logout from postgres user_

***

2. Set up Database and install other necessities:

In Ubuntu Terminal: 
`createdb escriptorium` <br/>
`sudo apt-get update`<br/>
`sudo apt install redis-server`<br/>
`sudo add-apt-repository ppa:deadsnakes/ppa `  	_for python > 3.7_<br/>
`sudo apt update`<br/>
`sudo apt install netcat-traditional jpegoptim pngcrush`<br/>
`sudo apt install -y libvips`<br/>

***
***

### Step 3: Set up escriptorium

1. Clone escriptorium

In Ubuntu Terminal:

`git clone https://gitlab.com/scripta/escriptorium.git ~/escriptorium` <br/>
`cd escriptorium` <br/>

***

2. Install environment + missing python packages

`sudo apt install build-essential python3.8 python3.8-dev python3.8-dev python3-venv python3-pip` 	_installs all python specifics_ <br/>
`sudo apt install virtualenv` <br/>
`virtualenv env -p python3.8` <br/>
`sudo apt install python3.8-distutils` <br/>


***

3. Activate environment and install escriptorium specifics 

`source env/bin/activate`   				_activates environment_ <br/>
`pip install -U pip setuptools wheel ` <br/>
`pip install -r app/requirements.txt` <br/>
`pip install -r app/requirements-dev.txt ` <br/>
`cp app/escriptorium/local_settings.py.example app/escriptorium/local_settings.py` <br/>

***

4. Get npm and run productionserver

`sudo apt install npm` <br/>
`cd front` <br/>
`npm install` <br/>
`npm run production ` <br/>

***

5. Start escriptorium

`cd ../app` <br/>
`python manage.py migrate --settings escriptorium.local_settings DJANGO_SETTINGS_MODULE=escriptorium.local_settings celery -A escriptorium worker -l INFO & python manage.py runserver --settings escriptorium.local_settings`

* Open escriptorium
escriptorium is available at localhost:8000
Username: admin
PW: admin

***

***

### Step 4: Run eScriptorium after installation 

Open Ubuntu 24 shell:

`cd escriptorium` <br/>
`source env/bin/activate` <br/>
`cd app` <br/>
`sudo service postgresql start` <br/>
`sudo service redis-server start` <br/>
`DJANGO_SETTINGS_MODULE=escriptorium.local_settings celery -A escriptorium worker -l INFO & python manage.py runserver --settings escriptorium.local_settings` <br/>

**Alternative:**

* Download the sh file from the repe --> https://github.com/DHGraz/HTRtoTEI/blob/main/Full%20Installation%20Escriptorium/start.sh
* Copy the file in your Ubuntu User directory
* In the Ubuntu Terminal: 
`chmod u+x ./start.sh` _to give  permissions_ <br/>
`sed -i 's/\r$//' start.sh`			_if /r errors _ <br/>

Now you can start escriptorium by typing in `./start.sh` in the terminal. 


