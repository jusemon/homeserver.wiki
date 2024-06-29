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

### Adding users
```
CREATE USER 'username'@'%' IDENTIFIED BY 'password'; 

CREATE DATABASE dbname;

GRANT ALL PRIVILEGES ON dbname.\* TO 'username'@'%';
```


