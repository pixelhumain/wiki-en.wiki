
# Dialoguea : installation

> [GitHub repository](https://github.com/ForumDebats/dialoguea)

## requirements
### system
```
sudo apt-get install -y libvips-dev libgsf-1-dev
wget http://dl.google.com/closure-compiler/compiler-latest.tar.gz
```
### node.js
```
nvm install 6.9.4
```
### extra npm packages
```
npm install -g bower nodemon grunt-cli grunt-closure-compiler
npm install grunt --save-dev
npm install babel fs-extra grunt-contrib-concat
```

```
wget http://dl.google.com/closure-compiler/compiler-latest.tar.gz
tar zxvf compiler-latest.tar.gz
mv closure-compiler-v20170910.jar /usr/share/java/build/compiler.jar
```

## Install 
```
git clone https://github.com/ForumDebats/dialoguea.git
cd dialoguea
npm install
bower install
```


```
echo "my53CR3Tkey" > key.pub
cd scripts; ./install-tinyup.sh; cd -;
cd tinymce/plugins/upimage
mv plugin.min.js.off plugin.min.js
cd -

grunt
```

Create the minimified files in public/css (https://www.minifier.org/) :

   - content.min.css
   - dialoguea.min.css
   - skin.min.css


configure SITE and SMTP in settings.js

Allow 2015 port in firewall, add an admin user and launch the server :

```
sudo ufw allow 2015
node server/adduser
npm run dev
```

Create a **public** group

## Update
```
git pull && grunt
```

# bug or feature requests ? 
https://github.com/ForumDebats/dialoguea/issues

## Make the node.js server start when Ubuntu server starts:

npm install -g pm2
pm2 startup

pm2 will generate a command for you to execute. Copy the command and execute it.

pm2 save