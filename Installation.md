# Installing nzyme

TBD

## Installing PostgreSQL and creating a database

```
sudo apt install postgresql
```

```
sudo -u postgres psql
```

```
create database nzyme;
create user nzyme with encrypted password 'YOUR_PASSWORD_HERE';
grant all privileges on database nzyme to nzyme;
```

Exit with `Ctrl+d`. Write down the database name, username and password. 
You will need it later in the nzyme configuration file.
