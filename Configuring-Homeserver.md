# Homeserver Setup

## Install Debian

### First steps

- Download a Debian image from [here](https://www.debian.org/CD/http-ftp/#stable)
- Copy the iso to a USB stick with [win32 disk imager](https://sourceforge.net/projects/win32diskimager/)
- During the installation check ssh and uncheck desktop libraries
- Use defaults for anything else (partitions)
- Take note of the hostname (HOSTNAME), user (USERNAME) and password

### Setup additional libraries

- Install `sudo`, `avahi-daemon` and `ufw`
  ```bash
  su
  apt-get install sudo ufw avahi-daemon
  ```
- Add the user to the list of sudoers
  ```bash
  su
  sudo adduser USERNAME sudo
  sudo usermod -a -G sudo USERNAME
  ```
- Allow ssh to pass through the firewall
  ```bash
  sudo ufw allow ssh
  sudo ufw allow http
  sudo ufw allow https
  sudo ufw enable
  ```
- The `avahi-daemon` does not require further config, this service will allow the discovery of the server inside the LAN using the specified HOSTNAME
- If everything goes well you can now connect to the server from other systems in the same network (If those systems use Windows 7 or older maybe they need [bonjour](https://support.apple.com/es-us/106380))
- From another machine in the same network and with an SSH client run:
  ```bash
  ssh USERNAME@HOSTNAME.local
  ```

### Enable autologin (optional)
- Edit your `/etc/systemd/logind.conf`, change `#NAutoVTs=6` to `NAutoVTs=1`
  ```bash
  sudo nano /etc/systemd/logind.conf
  ```
- Create a `/etc/systemd/system/getty@tty1.service.d/override.conf` with
  ```bash
  sudo systemctl edit getty@tty1
  ```
- Paste the following lines
  ```bash
  [Service]
  ExecStart=
  ExecStart=-/sbin/agetty --autologin USERNAME --noclear %I 38400 linux
  ```
- enable the `getty@tty1.service` then reboot
  ```bash
  sudo systemctl enable getty@tty1.service
  sudo reboot
  ```
  
### Passwordless login with SSH (optional)
- First, we should create the .ssh directory in our server:
  ```bash
  cd
  mkdir .ssh
  touch .ssh/authorized_keys
  sudo chmod 700 .ssh
  sudo chmod 600 .ssh/authorized_keys
  ```
The next commands should be run in the client machine:
- Check if you have an SSH key in your client machine
  ```bash
  ls ~/.ssh/id_*.pub
  ```
- If you do not have one you need to create it and save it to the default location, so press enter until the key is created
  ```bash
  ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"
  ```
- Copy the public key to the server
  - Windows, with PowerShell: 
    ```bash
    type $env:USERPROFILE\.ssh\id_rsa.pub | ssh USERNAME@HOSTNAME.local "cat >> .ssh/authorized_keys"
    ```
  - Linux or macOS
    ```bash
    ssh-copy-id USERNAME@HOSTNAME.local
    ```
- Now we can test our SSH connection with:
  ```bash
  ssh USERNAME@HOSTNAME.local
  ```

## Setting up Docker, Dokku and Shokku

### Install Docker
- Add Docker's official GPG key:
  ```bash
  sudo apt-get update
  sudo apt-get install ca-certificates curl
  sudo install -m 0755 -d /etc/apt/keyrings
  sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
  sudo chmod a+r /etc/apt/keyrings/docker.asc
  ```
- Add the repository to Apt sources:
  ```bash
  echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
    $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  sudo apt-get update
  ```
- Install latest version
  ```bash
  sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  ```
- Test it with hello-world image
  ```bash
  sudo docker run hello-world
  ```
### Install and configure Dokku
- Install dokku
  ```bash
  wget https://dokku.com/install/v0.34.2/bootstrap.sh -O dokku-bootstrap.sh
  sudo DOKKU_TAG=v0.34.2 bash dokku-bootstrap.sh
  ```
- Configure ssh
  ```bash
  cat ~/.ssh/authorized_keys | sudo dokku ssh-keys:add admin
  ```
- Configure domain if you have one
  ```bash
  dokku domains:set-global DOMAIN.COM
  ```
- Else, configure the public IP of your server (we can do it later after getting a public ip from OCI)
  ```bash
  dokku domains:set-global 10.0.0.2
  ```
- Configure let's encrypt
  ```bash
  sudo dokku plugin:install https://github.com/dokku/dokku-letsencrypt.git
  dokku letsencrypt:set --global email your_email@domain.com
  dokku letsencrypt:cron-job --add
  ```
### Install and configure Shokku (Web UI for Dokku)
- Just run
  ```bash
  wget "https://shokku.dev/bootstrap.sh" -O shokku-bootstrap.sh
  export SHOKKU_LETSENCRYPT_EMAIL="your_email@domain.com"
  sudo bash shokku-bootstrap.sh
  ```
