# Install and configuration of Weblate

## Docker install

Following steps in:

https://docs.weblate.org/en/latest/admin/deployments.html#docker

Steps done:

```sudo adduser weblate --home /var/www/weblate.co.tools
sudo su weblate
sudo mkdir /var/www/weblate.co.tools
cd /var/www/weblate.co.tools
git clone https://github.com/WeblateOrg/docker-compose.git weblate-docker
cd weblate-docker

echo "version: '2'
services:
  weblate:
    environment:
      - WEBLATE_EMAIL_HOST=smtp.co.tools
      - WEBLATE_EMAIL_HOST_USER=wave
      - WEBLATE_EMAIL_HOST_PASSWORD=pass
      - WEBLATE_SERVER_EMAIL=wave@communecter.org
      - WEBLATE_DEFAULT_FROM_EMAIL=wave@communecter.org
      - WEBLATE_ALLOWED_HOSTS=weblate.co.tools,localhost
      - WEBLATE_SITE_TITLE=Plateforme de traduction de Communecter
      - WEBLATE_ADMIN_PASSWORD=pass
      - WEBLATE_ADMIN_EMAIL=wave@communecter.org
      - WEBLATE_ADMIN_NAME="Administrateur"
      - WEBLATE_IP_PROXY_HEADER=HTTP_X_FORWARDED_FOR
      - WEBLATE_REGISTRATION_OPEN=1
      - WEBLATE_ENABLE_HTTPS=1
      - WEBLATE_SOCIAL_AUTH_GITLAB_KEY=application id
      - WEBLATE_SOCIAL_AUTH_GITLAB_SECRET=secret
      - WEBLATE_SOCIAL_AUTH_GITLAB_API_URL=https://weblate.co.tools/accounts/complete/gitlab/
" > docker-compose.override.yml
```

With values according to mail server.

And finally:

```sudo docker-compose up```

Configure apache : `/etc/apache2/sites-enabled/weblate.co.tools.conf` : 

```
<VirtualHost *:80>
        ServerName weblate.co.tools
        ServerAdmin webmaster@make.social
        ServerAlias md.co.tools

        ProxyPass / http://localhost:10080/
        ProxyPassReverse / http://localhost:10080/
        ProxyRequests Off
        ProxyPreserveHost Off

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
``` 

Configure lets encrypt : 
``` 
certbot --apache -d weblate.co.tools
```