# CryptPad - Installation & configuration

Source : https://github.com/xwiki-labs/cryptpad

## Install with docker

Source : https://hub.docker.com/r/arno0x0x/docker-cryptpad/

```
sudo su
ufw allow 2016
docker pull arno0x0x/docker-cryptpad
docker run -d -p 2016:3000 -v /var/www/cryptpad.co.tools/datastore/ arno0x0x/docker-cryptpad
```

## Apache

Source : https://github.com/xwiki-labs/cryptpad/wiki/Apache

```
        ServerName pad.co.tools
        ServerAlias cryptopad.co.tools
        ServerAdmin webmaster@co.tools

        ProxyPass / http://83.166.144.90:2016/
        ProxyPassReverse / http://83.166.144.90:2016/
        ProxyRequests Off
        ProxyPreserveHost Off

        RewriteEngine on
        RewriteCond %{HTTP:UPGRADE} ^WebSocket$ [NC]
        RewriteCond %{HTTP:CONNECTION} Upgrade$ [NC]
        RewriteRule .* ws://83.166.144.90:2016%{REQUEST_URI} [P]
```