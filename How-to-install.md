[![Group 4 Copy.png](https://s21.postimg.org/ltt9ojb0n/Group_4_Copy.png)](https://postimg.org/image/6l3carhc3/)

You should install PostgreSQL server prior to project deployment (see https://www.postgresql.org/).
Then create the working Database and the User with access by running the following SQL commands:

* CREATE DATABASE instdb;
* CREATE USER insto WITH PASSWORD 'qwerty';
* ALTER ROLE insto SET client_encoding TO 'utf8';
* ALTER ROLE insto SET default_transaction_isolation TO 'read committed';
* ALTER ROLE insto SET timezone TO 'UTC';
* GRANT ALL PRIVILEGES ON DATABASE instdb TO insto;

Then, execute the following:

```
pip install -r requirements.txt
```
After PostgreSQL has been installed, open your django application.
In the settings.py add the following settings:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'instdb',
            'USER': 'insto',
            'HOST': 'localhost',
            'PASSWORD': 'qwerty',
            'PORT': '5433', #check the port your PostgreSQL server is running on
        }
    }

After the settings were added, run the following commands in your command line:
     $ python manage.py makemigrations
     $ python manage.py migrate

In order to enter the admin page for the first time, you need to create a superuser:
     $ python manage.py createsuperuser

Use your credentials to enter the admin page.