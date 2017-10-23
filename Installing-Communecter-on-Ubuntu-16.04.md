# Installation of Communecter on an Ubuntu server 16.04

## Prerequisite

As Communecter is written in PHP (using Yii framework), you need to [install LAMP](https://wiki.communecter.org/en/ubuntu-server---configuration.html#lamp).

Communecter uses MongoDB database. Add the repository in apt to /etc/sources.list.d/ and install :
```
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
echo "deb http://repo.mongodb.org/apt/debian jessie/mongodb-org/3.4 main" | tee /etc/apt/sources.list.d/mongodb-org-3.4.list
```

## Install (to be updated)

```
mkdir /var/www/web && mkdir /var/www/web/modules && cd /var/www/web
git clone https://github.com/pixelhumain/pixelhumain
cd modules/
git clone https://github.com/pixelhumain/citizenToolKit
git clone https://github.com/pixelhumain/co2
git clone https://github.com/pixelhumain/network
git clone https://github.com/pixelhumain/api
git clone https://github.com/pixelhumain/opendata
git clone https://github.com/pixelhumain/cityData
cd ../

# Updating components
cd pixelhumain/ph/
# Downloading Composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
php composer.phar update
php composer.phar install
cd ../../

# Rename the dbconfig file
mv pixelhumain/ph/protected/config/dbconfig.example.php pixelhumain/ph/protected/config/dbconfig.php
```

## Configure

Edit `pixelhumain/ph/protected/config/dbconfig.php` and `pixelhumain/ph/protected/config/paramsconfig.php`

And configure Apache vhost : edit `/etc/apache2/sites-available/communecter.conf` :
```
<VirtualHost *:80>
        ServerName domain.ext
        ServerAdmin webmaster@domain.ext
        DocumentRoot /var/www/domain.ext/pixelhumain/ph
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        Alias "/ph" "/var/www/domain.ext/pixelhumain/ph"

        <Directory "/var/www/domain.ext/pixelhumain/ph">
                Options FollowSymLinks Indexes
                AllowOverride all
                Order deny,allow
                Allow from 127.0.0.1
                #deny from all

                <IfModule mod_rewrite.c>
                        Options +FollowSymLinks
                        IndexIgnore */*
                        RewriteEngine on
                        RewriteCond %{REQUEST_FILENAME} !-f
                        RewriteCond %{REQUEST_FILENAME} !-d
                        RewriteCond \$1 !^(index\.php|assets|robots\.txt)
                        RewriteRule ^(.*)\$ /ph/index.php/\$1 [L]
                </IfModule>
        </Directory>
</VirtualHost>
```

Activate the new vhost :
```
a2ensite communecter && a2enmod rewrite && service apache2 reload
```

## Configure MongoDB (to be updated)

```
#Making the Data folder for MongoDB
mkdir data/
mkdir data/db

#Starting mongod (communecter Database Engine)
mongod --fork --dbpath "/var/www/web/data/db" --logpath /var/log/mongod.log

#Making user adding script of pixelhumain user
echo "db.createUser({     user: "pixelhumain",     pwd: "pixelhumain",     roles: [{role:"readWrite", db:"pixelhumain"}]})" > adduserpixelhumaindb.js                                                   
mongo pixelhumain adduserpixelhumaindb.js

#Deleting script after use
rm adduserpixelhumaindb.js

#Uncompressing file who contain the town data
cd /var/www/web/modules/communecter/data
unzip cities.json.zip

#Importation des données dans la base pixelhumain
mongoimport --db pixelhumain --collection cities cities.json --jsonArray;
mongoimport --db pixelhumain --collection lists lists.json --jsonArray ;
cd ../

#Adding mongodb at startup and making the using script

echo "#!/bin/sh" > /etc/init.d/communecterdb
echo "mongod --fork --dbpath "/var/www/web/data/db" --logpath /var/log/mongod.log" >> /etc/init.d/communecterdb
chmod +x /etc/init.d/communecterdb
chown root:root /etc/init.d/communecterdb
update-rc.d communecterdb defaults
update-rc.d communecterdb enable
```

## Add email service to cron

`crontab -e` :
```
cron="*/10 * * * * curl http://127.0.0.1/communecter/test/docron"
(crontab -u root -l; echo "$cron" ) | crontab -u root -
```

```
service cron restart
```

## Use

Communecte is now available : http://127.0.0.1/ph/
To try the email service, go to http://127.0.0.1/communecter/test/docron

## Update

Create `update.sh` containing (update `/home/user/domain.ext/` with your path) :

```
red=`tput setaf 1`
green=`tput setaf 2`
blue=`tput setaf 0`
bgWhite=`tput setab 7`
reset=`tput sgr0`

cd /home/user/domain.ext/

cp pixelhumain/ph/protected/config/dbconfig.php .
cp pixelhumain/ph/protected/config/paramsconfig.php .

echo ""
echo "${green}${bgWhite}---------------------------------------------"
echo "------------ CO2  --------------------"
echo "---------------------------------------------${reset}"
echo ""
cd modules/co2
echo "${blue}${bgWhite}GIT STATS${reset}"
git status -sb
echo "${blue}${bgWhite}GIT LOGS${reset}"
git --no-pager log --pretty=format:"%h - %an, %ar : %s" --max-count=5
echo ""
echo "${blue}${bgWhite}GIT PULL${reset}"
git pull

echo ""
echo "${green}${bgWhite}---------------------------------------------"
echo "------------ CITIZEN TOOLKIT-----------------"
echo "---------------------------------------------${reset}"
echo ""
cd ../citizenToolKit
echo "${blue}${bgWhite}GIT STATS${reset}"
git status -sb
echo "${blue}${bgWhite}GIT LOGS${reset}"
git --no-pager log --pretty=format:"%h - %an, %ar : %s" --max-count=5
echo ""
echo "${blue}${bgWhite}GIT PULL${reset}"
git pull

echo ""
echo "${green}${bgWhite}---------------------------------------------"
echo "------------ NETWORK -----------------"
echo "---------------------------------------------${reset}"
echo ""
cd ../network
echo "${blue}${bgWhite}GIT STATS${reset}"
git status -sb
echo "${blue}${bgWhite}GIT LOGS${reset}"
git --no-pager log --pretty=format:"%h - %an, %ar : %s" --max-count=5
echo ""
echo "${blue}${bgWhite}GIT PULL${reset}"
git pull

echo ""
echo "${green}${bgWhite}---------------------------------------------"
echo "------------ API -----------------"
echo "---------------------------------------------${reset}"
echo ""
cd ../api
echo "${blue}${bgWhite}GIT STATS${reset}"
git status -sb
echo "${blue}${bgWhite}GIT LOGS${reset}"
git --no-pager log --pretty=format:"%h - %an, %ar : %s" --max-count=5
echo ""
echo "${blue}${bgWhite}GIT PULL${reset}"
git pull

echo ""
echo "${green}${bgWhite}---------------------------------------------"
echo "------------ PIXELHUMAIN --------------------"
echo "---------------------------------------------${reset}"
echo ""
cd ../../pixelhumain
rm -f ph/protected/runtime/application.log
rm -Rf ph/assets/*

echo "${blue}${bgWhite}GIT STATS${reset}"
git status -sb
echo "${blue}${bgWhite}GIT LOGS${reset}"
git --no-pager log --pretty=format:"%h - %an, %ar : %s" --max-count=5
echo ""
echo "${blue}${bgWhite}GIT PULL${reset}"
git reset --hard HEAD
git pull origin development

cp ../dbconfig.php ph/protected/config
cp ../paramsconfig.php ph/protected/config

#echo "${red}---------------------------------------------"
#echo "------------ GLOBAL STATS --------------------"
#echo "---------------------------------------------${reset}"
#git shortlog -s -n
```