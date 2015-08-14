https://github.com/openplans/shareabouts-api/blob/master/doc/README.md

### LINUX

sudo apt-get install postgis

sudo apt-get install binutils 

sudo apt-get install libproj-dev 

sudo apt-get install gdal-bin 

sudo apt-get install python-gdal

pip install psycopg2

> createdb shareabouts_v2
> psql -U postgres -d shareabouts_v2 
> CREATE EXTENSION postgis;    
> \q

src/manage.py syncdb --migrate

easy_install pip

pip install virtualenv

sudo easy_install pip

sudo pip install virtualenv

## virtualenv
virtualenv env

source env/bin/activate

pip install -r requirements.txt

src/manage.py runserver 8001