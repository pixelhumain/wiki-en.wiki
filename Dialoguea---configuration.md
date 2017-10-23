# Dialoguea configuration

> [GitHub repository](https://github.com/ForumDebats/dialoguea)

## Install 

log as ubuntu
```
// sudo su
git clone https://github.com/ForumDebats/dialoguea.git
npm install -g bower
sudo apt-get install -y libvips-dev libgsf-1-dev
cd dialoguea
nvm install 6.9.4
npm install
// Si bug : npm install --no-optional
bower install
```
chose option 1 for ckeditor
```
bower install angular-route
cd scripts; ./install-tinyup.sh; cd..;
cd ./public/dist/tinymce/plugins;  ln -sf ../../../../public/plugins/tinymce-plugin/upimage; cd ../../../..;
echo "" >key.pub
npm install -g nodemon
npm install babel
npm install fs-extra
npm install -g grunt-cli
npm install grunt --save-dev
npm install -g grunt-closure-compiler
npm install grunt-contrib-concat
wget http://dl.google.com/closure-compiler/compiler-latest.tar.gz
tar zxvf compiler-latest.tar.gz
mv closure-compiler-v20170910.jar /usr/share/java/build/compiler.jar
grunt
mv tinymce/plugins/upimage/plugin.min.js.off tinymce/plugins/upimage/plugin.min.js
```

Create the minimified files in public/css (https://www.minifier.org/) :
- content.min.css
- dialoguea.min.css
- skin.min.css

configure SITE and SMTP in `settings.js`

Allow 2015 port in firewall, add an admin user and launch the server : 
```
sudo ufw allow 2015
node server/adduser
npm run dev
```

Create a public group

## Update
```
git pull
grunt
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