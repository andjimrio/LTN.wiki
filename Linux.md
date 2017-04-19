## Instalar Python 3
`sudo apt-get dist-upgrade`

`sudo apt-get install git`

`sudo apt-get -y upgrade`

`sudo apt-get install -y python3-pip`

`alias python=python3`


## Instalar componentes de Python
`sudo apt -y install python-pip`

`sudo pip3 install -U setuptools`

`sudo pip3 install --upgrade Distribute`

`sudo apt-get install libpq-dev python-dev`

`sudo pip3 install psycopg2`

`sudo pip3 install -r  requirements.txt`

`sudo apt-get install postgresql postgresql-contrib`



## Base de datos de Django
`sudo su - postgres`

`psql`

`CREATE DATABASE django_psql_db;`

`CREATE USER django_psql WITH PASSWORD 'password';`

`ALTER ROLE django_psql SET client_encoding TO 'utf8';`

`ALTER ROLE django_psql SET default_transaction_isolation TO 'read committed';`

`ALTER ROLE django_psql SET timezone TO 'UTC';`

`GRANT ALL PRIVILEGES ON DATABASE django_psql_db TO django_psql;`

