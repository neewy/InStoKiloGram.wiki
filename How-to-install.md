[![Group 4 Copy.png](https://s21.postimg.org/ltt9ojb0n/Group_4_Copy.png)](https://postimg.org/image/6l3carhc3/)

You should install PostgreSQL server prior to project deployment.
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