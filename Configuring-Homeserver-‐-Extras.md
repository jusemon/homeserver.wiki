# Configuring Homeserver ‐ Extras
## MariaDB/MySQL User Setup

### First Steps

We need to install MariaDB or MySQL using docker, for this example, we will use the former:

```yaml
name: db

secrets:
  MYSQL_ROOT_PASSWORD:
    file: .secrets/MYSQL_ROOT_PASSWORD
  MYSQL_USER_PASSWORD:
    file: .secrets/MYSQL_USER_PASSWORD

services:
  adminer:
    image: adminer
    restart: always
    ports:
      - 8080:8080
    environment:
      ADMINER_DEFAULT_SERVER: db-mariadb-1
  mariadb:
    image: mariadb
    restart: always
    secrets:
      - MYSQL_ROOT_PASSWORD
      - MYSQL_USER_PASSWORD
    environment:
      MARIADB_USER: jusemon
      MARIADB_ROOT_PASSWORD_FILE: /run/secrets/MYSQL_ROOT_PASSWORD
      MARIADB_PASSWORD_FILE: /run/secrets/MYSQL_USER_PASSWORD

networks:
  default:
    external: true
    name: avalancha
```

### Creating User

```
CREATE USER 'username'@'%' IDENTIFIED BY 'password'; 
```

GRANT ALL PRIVILEGES ON cash_register_dbl.\* TO 'dabaloa'@'%';
GRANT ALL PRIVILEGES ON cash_register_llf.\* TO 'lafoman'@'%';
GRANT ALL PRIVILEGES ON cash_register_jdc.\* TO 'judacru'@'%';
GRANT ALL PRIVILEGES ON cash_register_jsm.\* TO 'jusemon'@'%';

CREATE DATABASE cash_register_dbl;

server=[mysql.jusemon.com](http://mysql.jusemon.com/);database=sedaya_jsm;user=jusemon;password=6aXeQL7jx25mnuER;port=3306
server=[mysql.jusemon.com](http://mysql.jusemon.com/);database=tests_jdc;user=judacru;password=mzSB92LnmS7ADRHY;port=3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_jsm
User      jusemon
Password  6aXeQL7jx25mnuER
Port      3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_jdc
User      judacru
Password  mzSB92LnmS7ADRHY
Port      3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_llf
User      lafoman
Password  6wQ4QR5Wjtg3mRBs
Port      3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_dbl
User      dabaloa
Password  d8fmjN4GAf8LR4Ys
Port      3306# MariaDB/MySQL User Setup

## Initial Setup

We need to install MariaDB or MySQL using docker, for this example, we will use the former:

```yaml
name: db

secrets:
  MYSQL_ROOT_PASSWORD:
    file: .secrets/MYSQL_ROOT_PASSWORD
  MYSQL_USER_PASSWORD:
    file: .secrets/MYSQL_USER_PASSWORD

services:
  adminer:
    image: adminer
    restart: always
    ports:
      - 8080:8080
    environment:
      ADMINER_DEFAULT_SERVER: db-mariadb-1
  mariadb:
    image: mariadb
    restart: always
    secrets:
      - MYSQL_ROOT_PASSWORD
      - MYSQL_USER_PASSWORD
    environment:
      MARIADB_USER: jusemon
      MARIADB_ROOT_PASSWORD_FILE: /run/secrets/MYSQL_ROOT_PASSWORD
      MARIADB_PASSWORD_FILE: /run/secrets/MYSQL_USER_PASSWORD

networks:
  default:
    external: true
    name: avalancha
```

## Creating User

```
CREATE USER 'username'@'%' IDENTIFIED BY 'password'; 
```

GRANT ALL PRIVILEGES ON cash_register_dbl.\* TO 'dabaloa'@'%';
GRANT ALL PRIVILEGES ON cash_register_llf.\* TO 'lafoman'@'%';
GRANT ALL PRIVILEGES ON cash_register_jdc.\* TO 'judacru'@'%';
GRANT ALL PRIVILEGES ON cash_register_jsm.\* TO 'jusemon'@'%';

CREATE DATABASE cash_register_dbl;

server=[mysql.jusemon.com](http://mysql.jusemon.com/);database=sedaya_jsm;user=jusemon;password=6aXeQL7jx25mnuER;port=3306
server=[mysql.jusemon.com](http://mysql.jusemon.com/);database=tests_jdc;user=judacru;password=mzSB92LnmS7ADRHY;port=3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_jsm
User      jusemon
Password  6aXeQL7jx25mnuER
Port      3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_jdc
User      judacru
Password  mzSB92LnmS7ADRHY
Port      3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_llf
User      lafoman
Password  6wQ4QR5Wjtg3mRBs
Port      3306

Server    [mysql.jusemon.com](http://mysql.jusemon.com/)
Database  cash_register_dbl
User      dabaloa
Password  d8fmjN4GAf8LR4Ys
Port      3306