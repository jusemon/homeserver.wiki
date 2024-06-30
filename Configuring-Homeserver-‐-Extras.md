# Configuring Homeserver ‐ Extras

## Composes Setup

### First Steps

- First, let's create a network to connect all our containers
  ```bash
  docker network create default-network
  ```

- Then, create a folder named composes in the user's home folder
  ```bash
  mkdir ~/composes
  cd ~/composes
  ```

- From here, all the next yaml files should be created inside the composes folder

### Setting up secrets 

- If we would like to save the composes files in a git repository, we should'nt be writting secrets directly in our yaml files, so we will need to write the secrets somewhere else:
  ```
  mkdir .secrets
  ```
- Now we could create secret files, example:
  ```
  echo "my super secret password" > .secrets/SECRET_1
  ```

## MariaDB/MySQL User

### Setting up yaml

- Create `db.yml` inside composes with the following content, don't forget to change `DB_USER` by your own default user:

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
        MARIADB_USER: DB_USER
        MARIADB_ROOT_PASSWORD_FILE: /run/secrets/MYSQL_ROOT_PASSWORD
        MARIADB_PASSWORD_FILE: /run/secrets/MYSQL_USER_PASSWORD

  networks:
    default:
      external: true
      name: default-network
  ```
- As we could see, this yaml file uses two secrets `MYSQL_USER_PASSWORD` and `MYSQL_ROOT_PASSWORD`, both should be defined inside our `.secrets` folder:

  ```bash
  echo "This is an example, please change" > .secrets/MYSQL_USER_PASSWORD
  echo "This is an example, please change" > .secrets/MYSQL_ROOT_PASSWORD
  ```
### Starting MariaDB
- Let's start the containers:
  ```bash
  docker compose -f db.yml up -d
  ```
- Creating an alias for easier mariadb commands
  ```bash
  echo "alias mariadb=\"docker exec -it db-mariadb-1 mariadb\"" >> ~/.bash_aliases
  source ~/.bashrc
  ```
- We should now be able to enter our database using mariadb cli or with a frontend in the browser at http://HOSTNAME:8080
### Adding users
- We can connect to mariadb now using:
  ```bash
  mariadb -p
  # Your .secrets/MYSQL_ROOT_PASSWORD
  ```
- Inside, we could run mariadb operations, an example to add an user should be as follows:
  ```sql
  CREATE USER 'username'@'%' IDENTIFIED BY 'password'; 

  CREATE DATABASE dbname;

  GRANT ALL PRIVILEGES ON dbname.\* TO 'username'@'%';
  ```


