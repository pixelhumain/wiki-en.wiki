> server IdP ( identity provider) for the SSO (single sign-on)

[official website](http://www.keycloak.org)

> Application written in Java, runs on a WildFly server.
> So no config apache here to do, it is the WildFly server that does the work !

# Installation

Fetch the software :
```batchfile
sudo su
cd /var/www
wget https://downloads.jboss.org/keycloak/xxx.Final/keycloak-xxx.Final.zip
unzip keycloak-xxx.Final.zip -d .
cd keycloak-xxx.Final
wget https://downloads.jboss.org/keycloak/xxx.Final/adapters/keycloak-oidc/keycloak-wildfly-adapter-dist-xxx.Final.zip
unzip keycloak-wildfly-adapter-dist-xxx.Final.zip -d .
wget https://downloads.jboss.org/keycloak/xxx.Final/keycloak-proxy-xxx.Final.zip
unzip keycloak-proxy-xxxFinal.zip -d .
rm *.zip
```

Add the user admin :

	bin/add-user-keycloak.sh -u marc

Start the server :

	bin/standalone.sh
 
When you experience an error at startup, check if it is not a port which is already taken, like port 8080
In tat case change the config file (at the end) :

	nano standalone/configuration/standalone.xml


# Access server from outside

Open the ports (adapt the numbers) :

	ufw allow 8081
	uff allow 9991

Launch the server on the IP of the network card of the machine :

	ifconfig

note the IP of the network card (network adapter)

	nano standalone/configuration/standalone.xml

search this phrase : jboss.bind.address.management:
and change 127.0.0.1 with the IP address of the network card.

Start the server and go to the address x.x.x.x:8081

# Configure the SSL (Secure Sockets Layer) to access the server with https
1- Create the SSL cerficat with Lets'Encrypt and go to the folder where the files are stored :

	certbot certonly --standalone -d domaine.ext
	cd /etc/letsencrypt/live/domaine.ext

2- Merge the public keys, intermediate and private in a file pkcs12 (set the password « secret » when requested) :

	openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out cert_and_key.pkcs12 -name domaine.ext -CAfile chain.pem -caname root
	
3- Generate the file jks (for java) from the pkcs12 and assign the passwords :

	keytool -importkeystore -srckeystore cert_and_key.pkcs12 -srcstoretype PKCS12 -srcstorepass secret -destkeystore keycloak.jks -deststorepass {MOT-DE-PASSE-1} -destkeypass {MOT-DE-PASSE-2}

4- Copy this file into the Keycloak config folder :

	cp keycloak.jks /var/www/keycloak/keycloak-xxx.Final/standalone/configuration

5- Configure the standalone.conf file :
http://hudhaifa.com/blog/install-keycloak-on-ubuntu-server/ but do not add :
`<https-listener name="https" socket-binding="https" security-realm="UndertowRealm"/>`
and not replace the port 8443 with 443
then do this : https://keycloak.gitbooks.io/documentation/server_installation/topics/network/https.html

6- Start the server go to this address : https://domaine.ext:8443

# Configure the MySQL database
[official documentation](https://keycloak.gitbooks.io/documentation/content/server_installation/topics/database.html)

```
sudo su
mkdir /{DOSSIER-KEYCLOAK}/modules/system/layers/keycloak/org/mysql
mkdir /{DOSSIER-KEYCLOAK}/modules/system/layers/keycloak/org/mysql/main
```

Download [the Java module of MySQL](https://dev.mysql.com/downloads/connector/j/)
Unzip and copy the file `mysql-connector-java-x.x.x-bin.jar` to `/{DOSSIER-KEYCLOAK}/modules/system/layers/keycloak/org/mysql/main` then rename it to `mysql-connector-java-bin.jar`

Create the file `/{DOSSIER-KEYCLOAK}/modules/system/layers/keycloak/org/mysql/main/module.xml` and put :
```
<?xml version="1.0" ?>
<module xmlns="urn:jboss:module:1.3" name="org.mysql">

    <resources>
        <resource-root path="mysql-connector-java-bin.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>
```

Edit the file `standalone/configuration/standalone.xml`, replace what is between  `<subsystem xmlns="urn:jboss:domain:datasources:4.0">` and `</subsystem>` with  :
```
            <datasources>
                <datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true" use-java-context="true">
                   <connection-url>jdbc:mysql://localhost/keycloak</connection-url>
                   <driver>mysql</driver>
                   <pool>
                       <max-pool-size>20</max-pool-size>
                   </pool>
                   <security>
                       <user-name>keycloak</user-name>
                       <password>{MOT-DE-PASSE-UTILISATEUR-MYSQL}</password>
                   </security>
                </datasource>
                <datasource jndi-name="java:jboss/datasources/ExampleDS" pool-name="ExampleDS" enabled="true" use-java-context="true">
                    <connection-url>jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE</connection-url>
                    <driver>h2</driver>
                    <security>
                        <user-name>sa</user-name>
                        <password>sa</password>
                    </security>
                </datasource>
                <drivers>
                    <driver name="mysql" module="org.mysql">
                        <xa-datasource-class>org.mysql.xa.PGXADataSource</xa-datasource-class>
                    </driver>
                    <driver name="h2" module="com.h2database.h2">
                        <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
                    </driver>
                </drivers>
            </datasources>
```

Créer la base de données `keycloak` en `utf8_general_ci`, créer l'utilisateur `keycloak` et lui ajouter le droits à cette base.

Puis, avant de relancer le serveur, rajouter à nouveau un utilisateur admin (car il était enregistré dans l'ancienne BDD) :

	bin/add-user-keycloak.sh -u marc
# Lancer le serveur Widfly au démarrage de la machine
```
sudo nano /etc/rc.local
```
et rajouter :
`/var/www/keycloak/keycloak-server/bin/standalone.sh &`

# En cours de rédaction
https://keycloak.gitbooks.io/documentation/getting_started/topics/secure-jboss-app/install-client-adapter.html
	cd /var/www/keycloak
	wget https://downloads.jboss.org/keycloak/3.2.1.Final/adapters/keycloak-oidc/keycloak-wildfly-adapter-dist-3.2.1.Final.zip
	unzip keycloak-wildfly-adapter-dist-3.2.1.Final.zip -d .
	rm keycloak-wildfly-adapter-dist-3.2.1.Final.zip
	cd bin
	./jboss-cli.sh --file=adapter-install-offline.cli

# Liens à explorer

* http://blog.keycloak.org/2015/04/running-keycloak-cluster-with-docker.html
* http://rhelblog.redhat.com/2016/03/22/red-hat-federation-story-ipsilon-keycloak-a-clash-of-the-titans/
* http://rhelblog.redhat.com/2016/04/26/why-use-sssd-instead-of-a-direct-ldap-configuration-for-applications/
* https://keycloak.gitbooks.io/server-adminstration-guide/content/topics/user-federation/sssd.html
* https://keycloak.gitbooks.io/securing-client-applications-guide/content/topics/oidc/javascript-adapter.html
* https://github.com/keycloak/keycloak-js-bower
* https://keycloak.gitbooks.io/securing-client-applications-guide/content/topics/oidc/nodejs-adapter.html
* https://github.com/keycloak/keycloak-nodejs-connect
* https://github.com/keycloak/keycloak-nodejs-auth-utils
* http://blog.keycloak.org/2015/08/improved-ldap-integration-with-keycloak.html
* http://keycloak-user.88327.x6.nabble.com/keycloak-user-Create-user-from-keycloak-UI-with-FreeIPA-backend-td1653.html