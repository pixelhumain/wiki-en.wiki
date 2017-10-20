log as ubuntu
```
sudo su
git clone https://github.com/ForumDebats/dialoguea.git
npm install -g bower
apt-get install -y libvips-dev libgsf-1-dev
cd dialoguea
nvm install 4.2.3
npm install
chown -R ubuntu.ubuntu .
exit
npm install
bower install
```
chose option 2 for tinyMCE (4.0.0)
```
./scripts/install-tinyup.sh
cd ./public/dist/tinymce/plugins;  ln -sf ../../../../public/plugins/tinymce-plugin/upimage; cd ../../../..;
nano settings.js
```
configure SITE and SMTP
```
sudo ufw allow 2015
node server/adduser
node server start
npm install -g pm2
pm2 startup
```
pm2 will generate a command for you to execute. Copy the command and execute it.
```
pm2 save
```

or
```
npm install -g nodemon
nodemon server start
``