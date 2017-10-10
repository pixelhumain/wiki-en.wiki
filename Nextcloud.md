[The user manual](https://fr.wikibooks.org/wiki/Manuel_utilisateur_Nextcloud#Qu.27est-ce_que_Nextcloud_.3F) offers a more complete presentation. We haven chosen this tool because it is free, open source and is based on open standards.
> Nextcloud is exclusively intended for collaboration for the common. For personal use we invite you to host yourself an instance of this tool. We explain the process here : [[Nextcloud and Collabora online]].

## Register
To obtain an account, you only have to ask for it on the [canal #co_doc_wiki](https://chat.lescommuns.org/channel/co_doc_wiki). We will promptly provide you with an identifier and a password which you will be free to modify later.

Once logged in we invite you to complete your profile in your personal space and to add you in the group "Contributeurs"
![](/uploads/upload_89c9d0ed9d594bc6a54ea5f959df0ffe.png)

## Usage
By default you have access to a certain amount of shared information ("Communecter" folder, "Ecosystem" contact groups, etc.). However, * if you create files or contacts outside these areas nobody else will have access *.

For example, if you want to make a file that you have created outside a shared folder accessible, click here : 
![](/uploads/upload_39d6cfed23291cce09dc3d5fb4499836.png)

You can then choose to create a sharing link, or make it accessible to the group.

## Synchronization with Android (Agenda and/or Contacts)
_Inspired by this tutorial : https://wiki.zaclys.com/index.php/Synchronisation_des_agendas,_des_t%C3%A2ches_et_des_contacts_sous_Android_(DavDroid)_

The DAVdroid application will allow you to view [les agendas personnels ou partagés](https://cloud.communecter.org/index.php/apps/calendar/) on your smartphone. You can download it for free and legally on [F-Droid](https://f-droid.org/repository/browse/?fdfilter=davdroid&fdid=at.bitfire.davdroid), or for a few euros on [Google Play](https://play.google.com/store/apps/details?id=at.bitfire.davdroid&referrer=utm_source%3Dhomepage), to support its development.
> Mobile application [Nextcloud](https://play.google.com/store/apps/details?id=com.nextcloud.client&hl=fr) simplifies synchronization of contacts and calendars. Simply open the application, go to Settings and click Set up the agenda and calendar synchronization. This will open DavDroid and will automatically configure access to the server, you will only have to type your password.

### Start DAVdroid to add the account to be synchronized
* Click "Add Account"
* Select "Login with URL and username"
* Specify the WebDAV address of the Communecter Nextcloud : `https://cloud.communecter.org/remote.php/dav`

> Note: Address `https://cloud.communecter.org/remote.php/caldav` permet de ne synchroniser que les calendriers et `https://cloud.communecter.org/remote.php/carddav` que les contacts.

* Rentrer ensuite votre nom d'utilisateur et votre mot de passe. C'est les même que vous utilisez pour vous connecter à cloud.communecter.org.

![](https://cloud.communecter.org/index.php/s/SA5TG8Ty2vM8rkX/download)

* Une fois la connexion avec le serveur établie, indiquez le nom de votre choix et cliquez sur Créer un compte

> Pour synchroniser également les catégories de contacts, vous devez changer l'option "Méthode pour les contacts de type groupe" dans les paramètres du compte **avant** de synchroniser les contacts pour la première fois.

* Sélectionnez les données à synchroniser (contacts et agendas) et lancer l'opération.