# Dialoguea configuration

> [Source](https://github.com/ForumDebats/dialoguea)

## Install 

log as ubuntu
```
// sudo su
git clone https://github.com/ForumDebats/dialoguea.git
npm install -g bower
sudo apt-get install -y libvips-dev libgsf-1-dev
cd dialoguea
// nvm install 6.9.4
// npm install
// chown -R ubuntu.ubuntu .
// exit
nvm install 6.9.4
npm install
// Si bug : npm install --no-optional
bower install
```
chose option 1 for ckeditor
```
cd scripts; ./install-tinyup.sh; cd..;
cd ./public/dist/tinymce/plugins;  ln -sf ../../../../public/plugins/tinymce-plugin/upimage; cd ../../../..;
npm install -g nodemon
nano settings.js
```
configure SITE and SMTP
```
sudo ufw allow 2015
node server/adduser
npm run dev
```

## Make the node.js server start when Ubuntu server starts :
```
npm install -g pm2
pm2 startup
```
pm2 will generate a command for you to execute. Copy the command and execute it.
```
pm2 save
```