# Install and configuration of HackMd

Based on node.js

## Installation with docker

### Pre-requisites

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04
```
sudo apt install docker-compose
```

### Installing docker

```
sudo su
mkdir /var/www/docker
cd /var/www/docker	
git clone https://github.com/hackmdio/docker-hackmd.git
cd docker-hackmd
docker-compose up
```

### Configuring reverse proxy with apache :
```
ProxyPass / http://83.166.144.90:3000/
ProxyPassReverse / http://83.166.144.90:3000/
ProxyRequests Off
ProxyPreserveHost Off
```

### Launch at machine startup
```
sudo nano /etc/rc.local
```
Add this line :
```
docker-compose -f /var/www/docker/docker-hackmd/docker-compose.yml up &
```
