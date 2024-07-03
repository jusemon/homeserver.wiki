# Homeserver Setup

## Install Debian

### First steps

- Download a Debian image from [here](https://www.debian.org/CD/http-ftp/#stable)
- Copy the iso to a USB stick with [win32 disk imager](https://sourceforge.net/projects/win32diskimager/)
- During the installation check ssh and uncheck desktop libraries
- Use defaults for anything else (partitions)
- Take note of the hostname (HOSTNAME), user (USERNAME) and password

### Setup additional libraries

- Install `sudo`, `avahi-daemon`, `ufw` and `systemd-resolved`
  ```bash
  su
  apt-get install sudo ufw avahi-daemon systemd-resolved
  ```
- Setup DNS updating /etc/systemd/resolved.conf
  ```config
  [Resolve]
  DNS=8.8.8.8
  FallbackDNS=8.8.4.4
  ```
- Add the user to the list of sudoers
  ```bash
  su
  sudo adduser $USER sudo
  sudo usermod -a -G sudo $USER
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

## Setting up Docker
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
- Add current user to docker group
  ```bash
  sudo groupadd docker
  sudo usermod -aG docker $USER
  newgrp docker
  ```
- Test it with hello-world image
  ```bash
  docker run hello-world
  ```
- To make the changes permanent, you should restart your session here
  ```bash
  sudo reboot
  ```
### Update Network Manager (Optional, do it if facing internet disconnections after starting docker see [issue](https://unix.stackexchange.com/a/648239))
- Add the next configuration to `/etc/NetworkManager/NetworkManager.conf`
  ```
  [keyfile]
  unmanaged-devices=interface-name:veth*
  ```
## Setting up gotop
This is an useful top like dashboard for monitoring the system
### Downloading and installing
- Download with curl and unpack it with dpkg
  ```bash
  cd
  curl -O -L https://github.com/xxxserxxx/gotop/releases/download/v4.2.0/gotop_v4.2.0_linux_amd64.deb
  curl -O -L https://raw.githubusercontent.com/xxxserxxx/gotop/master/fonts/Lat15-VGA16-braille.psf
  setfont Lat15-VGA16-braille.psf
  sudo dpkg -i gotop_v4.2.0_linux_amd64.deb
  ```
- Run it
  ```bash
  gotop
  ```