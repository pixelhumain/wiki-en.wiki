Procedure to install Communecter on an empty Gnome Ubuntu 16.04.1 LTS 64 bits
and all environement needed to work on Communecter

First install gnome ubuntu :
https://ubuntugnome.org/download/


------------------------------------------------------------
INSTALL SUBLIMTEXT 
------------------------------------------------------------
http://tipsonubuntu.com/2017/05/30/install-sublime-text-3-ubuntu-16-04-official-way/

wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -

echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list

sudo apt-get update

sudo apt-get install sublime-text



------------------------------------------------------------
INSTALL PHP5.6 
------------------------------------------------------------
https://askubuntu.com/questions/756181/installing-php-5-6-on-xenial-16-04

List installed php packages with dpkg -l | grep php| awk '{print $2}' |tr "\n" " " then remove unneeded packages with sudo aptitude purge your_packages_here or if you want to directly remove them all use :

sudo apt-get purge `dpkg -l | grep php| awk '{print $2}' |tr "\n" " "`

Add the PPA

sudo add-apt-repository ppa:ondrej/php

If you get add-apt-repository: command not found run the following command first :

sudo apt-get install software-properties-common

Install your PHP Version

sudo apt-get update
sudo apt-get install php5.6

You can install php5.6 modules too for example

sudo apt-get install php5.6-mbstring php5.6-mcrypt php5.6-mysql php5.6-xml

Verify your version

If you have installed php5.6-cli

sudo php -v
>>
PHP 5.6.31-6+ubuntu16.04.1+deb.sury.org+1 (cli) 
Copyright (c) 1997-2016 The PHP Group
Zend Engine v2.6.0, Copyright (c) 1998-2016 Zend Technologies
    with Zend OPcache v7.0.6-dev, Copyright (c) 1999-2016, by Zend Technologies

------------------------------------------------------------
INSTALL Mongodb 
------------------------------------------------------------
https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6

echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list

sudo apt-get update

sudo apt-get install -y mongodb-org

sudo service mongod start

Verify that the mongod process has started successfully by checking the contents of the log file at /var/log/mongodb/mongod.log for a line reading



------------------------------------------------------------
INSTALL Mongodb PHP Driver
------------------------------------------------------------
sudo apt-get install php5.6-mongo


------------------------------------------------------------
INSTALL GIT
------------------------------------------------------------
sudo apt install git

------------------------------------------------------------
INSTALL COMPOSER
------------------------------------------------------------
sudo apt install composer

------------------------------------------------------------
INSTALL PHP EXTENSION
------------------------------------------------------------
sudo apt-get install php5.6-xml
sudo apt-get install php5.6-mbstring
sudo apt-get install php5.6-curl
sudo apt-get install php5.6-gd

------------------------------------------------------------
INSTALL PixelHumain repositories
------------------------------------------------------------
https://github.com/pixelhumain/

mkdir ~/Work
cd ~/Work
mkdir modules

git clone https://github.com/pixelhumain/pixelhumain.git

cd modules
git clone https://github.com/pixelhumain/citizenToolKit.git
git clone https://github.com/pixelhumain/co2.git


cd ../pixelhumain/ph
composer update
composer install


------------------------------------------------------------
CONFIG DB
------------------------------------------------------------
mv protected/config/dbconfig.example.php protected/config/dbconfig.php


CONFIG HOST

create file ph.conf
with :

----------
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.

ServerName 127.0.0.1
ServerAlias ph

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/ph
	
	Alias "/ph" "/var/www/ph"
	<Directory "/var/www/ph">
		Options FollowSymLinks Indexes
		AllowOverride All
		Order deny,allow
		#Allow from 127.0.0.1
		#deny from all
		<IfModule mod_rewrite.c>
		Options +FollowSymLinks
		IndexIgnore */*
		RewriteEngine on
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteCond %{REQUEST_FILENAME} !-d
		RewriteCond $1 !^(index\.php|assets|robots\.txt)
		RewriteRule ^(.*)$ /ph/index.php/$1 [L]
		</IfModule>
	</Directory>

# ---------------------------------------


	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet


-----
service apache2 restart

Activer le nouveau host :
sudo a2ensite ph && sudo a2enmod rewrite && sudo service apache2 reload

démarrer mongod :
sudo mongod --dbpath /var/lib/mongodb/data/db


--
CREER LE LIEN SYMBOLIC DEPUIS LE SERVEUR VERS WORK
--
cd /var/www
sudo ln -s ~/Work/pixelhumain/ph ph

--
Autoriser l'écriture dans le repertoire Runtime
--
cd ~/Work/pixelhumain/ph/protected
sudo chmod 777 runtime/

cd ..
sudo chmod 777 assets


access : http://127.0.0.1/