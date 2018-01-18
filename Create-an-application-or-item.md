_French translation: [Créer une application ou un élément](https://github.com/pixelhumain/wiki-fr/wiki/Créer-une-application-ou-un-élément)_

# Definition

CO2 is the name of the module corresponding to the 2nd version of the Communecter module (www.communecter.org).
The CO2 module is part of the PixelHumain project, in the same way as other modules developed within PixelHumain ([what is a module ?](http://www.yiiframework.com/doc/guide/1.1/en/basics.module)).

CO2 has been built in such a way that it can easily integrate new applications, and enable / disable them very easily, via 1 configuration file : https://github.com/pixelhumain/co2/blob/master/config/CO2/params.json

The currently activated applications for the communecter.org site are : welcome, search, agenda, classifieds, live, page, and info.
This file is used to configure a number of parameters for each application, allowing you to configure a new app very quickly, without touching the common code that handles all applications. 

This also allows the setting up of different instances of communecter.org (example : autrerezo.org, makietjichel.com, or other...), on which instance administrators can enable and disable the applications they want to use, without having to delete or modify code.

Developers can also create new applications at will.

# Create a new application in CO2

## 1- Add the application to the filer /modules/co2/config/CO2/params.json, following the following example : 

It is of course necessary to replace "#nomdelapplication" with the name of your application, the titles etc ...
For the icon, choose a name from this list : http://fontawesome.io/icons/

```
"#nomdelapplication": {
            "inMenu" : true, 
            "useHeader" : true, 
            "open" : true, 
            "subdomain" : "nomdelapplication", 
            "subdomainName" : "Nomdelapplication",
            "hash" : "#app.nomdelapplication",
            "icon" : "nomDeLIconeFontawesome", 
            "mainTitle" : "Nom de l'application",
            "placeholderMainSearch" : "Rechercher dans ..."
        }, 
```
(it is advisable to indicate all parameters, but it is possible to remove or add to your needs.)


## 2- Add a new function to the CO2 module's AppController.php file

Open file /modules/co2/controllers/AppController.php and add for example : 

``` 
  public function actionNomdelapplication(){
    CO2Stat::incNbLoad("co2-nomdelapplication");
    echo $this->renderPartial("nomdelapplication", array(), true);
  }
```

## 3- Creating links to actions

In /modules/co2/components/CommunecterController.php, add your link in the "app" array : 
(the app array is located approximately at line 460 of the file)

```
"app" => array(
      "nomdelapplication" => array('href' => "/ph/communecter/app/nomdelapplication", "public" => true),
), 
```

## 4- Create view 

It is called by the controller to manage the display (code HTML, CSS, JS).

Create File /modules/co2/views/app/nomdelapplication.php

You can include code from another view using $this->renderPartial


## 5- Access your app 

Congratulations! Now you only have to access your application thanks to the following url : 

` http://127.0.0.1/ph/co2#nomdelapplication `

----------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------

# Create a new item in CO2
Communecter already allows to manage several elements : citizens, organizations, projects, events, news, points of interest, ads, etc....)

Here's how to add and manage a new item : 
(if you create a new application, you will probably need to manage one or more new types of items)

## 1- Create a new controller in the CitizenToolKit module

Create folder /modules/citizenToolKit/controllers/nomdelelement 

This folder will contain all the business logic.

Inside this file, create the actions you need. IndexAction is the default action.
To create an action, create a file as "/modules/citizenToolKit/controllers/nomdelelement/IndexAction.php" which will contain for example :

```
<?php
class IndexAction extends CAction
{
    public function run( $type=null, $id= null )
    {
      $controller=$this->getController();
      $params = array();
      $params["itemId"] = $id;
      $params['itemType'] = $type;

      if(Yii::app()->request->isAjaxRequest)
        echo $controller->renderPartial("index", $params,true);
      else
        $controller->render( "index" , $params );
    }
}
```
And the file "/modules/citizenToolKit/controllers/nomdelelement/AutreAction.php"
```
class AutreAction extends CAction
{
    public function run()
    {
      ...
    }
}
```
Create other actions in the same way : 
"/modules/citizenToolKit/controllers/nomdelelement/searchAction.php"
"/modules/citizenToolKit/controllers/nomdelelement/saveAction.php"
etc

## 2- Create a new template in the CitizenToolKit module (if needed)

Create File /modules/citizenToolKit/models/nomdelelement.php

```
<?php 
class Nomdelelement {

  const COLLECTION = "nomdelelement";
  const CONTROLLER = "nomdelelement";
  const ICON = "fa-rss";
  const COLOR = "#F9B21A";

  public static function nomdelafonction() {
  }

}
```


## 3- Create a new controller in the CO2 module 

It will be called first and will be redirected to the controller of the CitizenToolKit module.
Create the file /modules/co2/controllers/Name oflelementController.php and fill it as in the following example : 

``` 
<?php
/**
 * NomdelelementController.php
 * 
 * description
 *
 * @author: Prénom Nom <email@email.ext>
 * Date: dd/mm/yyyy
 */

class NomdelelementController extends CommunecterController {
  protected function beforeAction($action) {
      parent::initPage();
      return parent::beforeAction($action);
  }

  public function actions()
  {
    return array(
      'index'       => 'citizenToolKit.controllers.nomdelelement.IndexAction',
      'autre'       => 'citizenToolKit.controllers.nomdelelement.AutreAction'
    );
  }
}
```

The array returned by the actions () function contains all the pages that will be processed by the classes previously created in the CitizenToolKit module.



## 4- Creating links to actions

In /modules/co2/components/CommunecterController.php, create the links to the actions (which will display the subpages) in the $ pages array :

```
"nomdelelement" => array(
  "index"   => array("href" => "/ph/communecter/nomdelelement/index", "public" => true),
  "autre"   => array("href" => "/ph/communecter/nomdelelement/autre", "public" => true)
),
```



## 5- Create view 

It is called by the controller to manage the display (code HTML, CSS, JS).

Create the folder /modules/co2/views/nomdelelement then files named after the function of the actions names :
- /modules/co2/views/nomdelelement/index.php
- /modules/co2/views/nomdelelement/autre.php

## 6- Go to item

` http://127.0.0.1/co2/nomdelelement/index ` or ` http://127.0.0.1/co2/nomdelelement/autre `