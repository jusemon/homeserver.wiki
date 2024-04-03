# Configuring home server and bypassing a CGNAT with wireguard
## Overview
I'm behind a CGNAT, found a useful guide from [mochman](https://github.com/mochman/Bypass_CGNAT/wiki) and decided to created a fork with my own changes

The main things I wanted to do with my setup were:
* Create a self-hosted PaaS with Docker, Dokku, and Shokku
* Forward only specific traffic from the internet to my services
* Provide my PaaS Server with clients real IPs and 
* Use a domain with subdomains to redirect traffic to the appropiated services in my PaaS

I use the next VPS
1. [Oracle Cloud](https://www.oracle.com/cloud/) - The cheapest is free (as of Apr 2023)
   * [Creating the VM](Oracle-Cloud-(Creating))
   * [Opening up Oracle Cloud Ports](Oracle-Cloud--(Opening-Up-Ports))
   * [Installing Wireguard](Oracle-Cloud-(Automatic-Installer-Script))
   * [Updating Wireguard](Oracle-Cloud--(Updating-Configuration-w-Script))

Select "Creating the VM" above for the VPS you would like to use and follow the guide.
