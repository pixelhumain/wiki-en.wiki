_French translation: [List of videoconferences](https://github.com/pixelhumain/wiki-fr/wiki/Importer-des-données)_

# Presentation
The data import module allows to create dozens of elements (organization, event, ...) in an automated way. This is an effective tool if you have, for example, a list of associations that you want to reference in Communecter.
> To perform all these actions you will need the status of a Public Admin. Ask for it [the chat channel #co_dev_open](https://chat.lescommuns.org/channel/co_dev_open).

# Summary
1. Download the [file type](https://cloud.communecter.org/index.php/s/jDlap5Qx7grdZdn)
1. Fill and save your table
1. Use the [converter](https://www.communecter.org/#adminpublic.createfile) to get your json
2. Let yourself be guided :smile:

# Detailed Methodology
## 1 - Aggregate data
The first step is to organize the data in your possession (eg the list of associations in your municipality) so that they can be interpreted by the import module.

To do this, you can put them in a table or fill a json file. In any case, only one type of element can be imported at a time (Organizations, Citizens, Events, or Projects).

For the organizations it will be necessary to minimize the name, the type (eg company), the city, postal code and country of each organization.

### Method 1: Table
1. Choose and download one of these files depending on what you want to import : [organization](https://cloud.communecter.org/index.php/s/jDlap5Qx7grdZdn/download), citizen, event, project
1. Fill in the table : a line = an element
2. Save

#### Remarks
* We advise you to use LibreOffice
* Always back up your .csv file
* Prefer semicolons and quotes as separators
* Check that you have not put the line break into the cells

### Method 2: json file
1. Choose and download one of these files depending on what you want to import : organization, citizen, event, project

## 2 - Convert
1. Go to the "Public Admin" interface of Communecter in the upper right corner.
![](/uploads/upload_8bc0090d564ed1ed1a99c3cb08295361.png)
2. Click "Converter"
3. Choose the type of * element * you want to import
![](/uploads/upload_5150ab8b2ad4e86c20d639d4ca636a27.png)
4. Choose * source *
![](/uploads/upload_67f7ec3519798fa358365f0533b8c135.png)
* `URL` : link to a JSON file which is available online
* `FILE` : CSV or JSON file on your computer
> 5. [OPTIONAL] Choose the right * link * (mapping)
> _Useful if the file is already formatted appropriately with the columns in the correct order, corresponding to the types of elements present in the file._
![](/uploads/upload_509211d4e624370cc7c0161b61bd7ddb.png)
6. Click "Next Step"

### Remarks
For JSON files, the "Path to Elements" field indicates where the relevant data is located.

For the following JSON code, the relevant data is in the "features" table. In order to do that, you must put "features" in the "Path to Element" field.
```json
{
	"type": "FeatureCollection",
	"features": [{
		"type": "Feature",
		"geometry": {
			"type": "Point",
			"coordinates": [55.433699, -21.259772]
		},
		"properties": {
			"name": "Damien Grondin",
			"username": "Femu",
			"img": "http:\/\/127.0.0.1\/ph\/upload\/communecter\/citoyens\/5880b24a8fe7a1a65b8b456b\/1489667898_linkpkm.jpg"
		}
	}]
}
```

## 3 - Creating the mapping
_In this step, we will carry out what is called a mapping. That is to say, to which field of the [onthology PH] (ontology) corresponds to this or that field of data in the source file._

1. In the left column (Source) : select all branches of the source file.
2. In the right column (Communecter) : select the field of the PH onthology to which you want to associate the branch of the source file of the left column.

Before proceeding to the next stage, there is the need to :
* make at least one assignment in the mapping
* have entered the `key` in the appropriate field

### Required fields by item type

| Organizations |  Citizens |  Events |   Projects   |
|:-------------:|:---------:|:-----------:|:-----------:|
|      name     |    name   |     name    |     name    |
|     type*     |  username | Code Postal | Code Postal |
|  Code Postal  | birthdate |    Ville    |    Ville    |
|     Ville     |           |  Code Pays  |  Code Pays  |
|   Code Pays   |           |             |             |

_*NGO = Association , Group  = informal group , LocalBusiness = Entreprise , GovernmentOrganization = public service_


### Remarks
* A line is simply added by clicking the "Add" button in the third column.
* A line is deleted by clicking on the red cross that appears in the third column when adding a line.
* You can save the current mapping at any time by clicking the "Save Mapping" button. (if during step 1, a registered mapping was selected, the "Update Mapping" and "Delete Mapping" buttons appear. Button that allow you to modify or delete an existing mapping).
* If you click on the previous step button, the mapping remains saved until the page is refreshed.
* The `Test` checkbox is used to test the conversion and thus to view the data that is well converted as well as the data that is rejected with the error message that describes the reason for the rejection.

## 4 - Injecting data 
The import module is used to inject its data (previously converted to the PH format using the data converter of the import module) in Communecter. Only the JSON format is allowed.

### Remarks
* An organization should only appear once in the file
* Before setting up an organization, check that it does not exist on communecter.org
* DO NOT put trainings / projects / that can be grouped in a single organization.
* For phones
    * We can add as much as we want
    * Recommended format : "+33 6 00 00 00 00"*
    * If multiple numbers, put one number per column
    * Different types of phone: Mobile, Fixed and Fax
* For contacts
    * Name and first name of the contact
    * Role of contact within the organization
    * Contact Phone ( If multiple numbers, put one number per column)
    * Contact Email


### Mandatory and optional information
|     Obligatoire    |         Optionnel        |
|:------------------:|:------------------------:|
| Nom de l'organisme |       Téléphones         |
|     Code Postal    |            URL           |
|     Code Pays*     |        Description       |
|        Ville       | Numéro et nom de la voie |
|       Type**       |           Email          |
|                    |         Tags***          |
|                    |         Site Web         |
|                    |   Latitude / Longitude   |
|                    |       Contact            |

\* _Examples : FR, EN, RE

** NGO, Group, LocalBusiness or GovernmentOrganization (See Appendix for concordance)

*** If multiple tags, put only one tags per column_


# Appendix
## Types
### Organizations
* NGO = Association
* Group = Informal group
* LocalBusiness = Business
* GovernmentOrganization = Public service

## Format of addresses
For an address in France, Communecter will check the existence of the address in the following order : [DataGouv](https://adresse.data.gouv.fr/), [Nominatim](https://nominatim.openstreetmap.org/), then [Googlemaps](https://maps.google.fr).

If with the combination street+postcode+city+country, the address does not give a result via the 3 geocoder, we redo a search with only postcode+city+country, if still no result the import returns an error.

## Ontologie PH <a id="ontologie"></a>
```json
{
    "\_id" : ObjectId("STRING"),
    "name" : "STRING",
    "email" : "STRING",
    "type" : "STRING",
    "address" : {
        "@type": "PostalAddress",
        "postalCode" : "STRING",
        "addressLocality" : "STRING",
        "codeInsee" : "STRING",
        "streetAddress" : "STRING",
        "addressCountry" : "STRING",
    "regionName": "Nord-Pas-de-Calais-Picardie",
    "depName": "NORD"
    },
    "addresses" : [
        "address"
        ],
    "geo" : {
        "latitude" : "FLOAT",
        "longitude" : "FLOAT",
        "@type": "GeoCoordinates",
    },
    "geoPosition": {
        "type": "Point",
        "coordinates": [ 
           "latitude -> FLOAT",
           "longitude -> FLOAT"
            ]
},
    "description" : "STRING",
    "shortDescription" : "STRING",
    "url" : "STRING",
    "image" : "STRING",
    "urlFacebook" : "STRING",
    "urlTwitter" : "STRING",
    "source" : {
        "id" : "STRING",
        "url" : "STRING",
        "key" : "STRING",
        "keys": [ 
            "STRING"
    ],
"insertOrign": "STRING",
        "update" : "DATETIME"
    },
    "tags" : [ 
        "STRING"
    ],
    "telephone" : {
        "fixe" : [ 
            "STRING"
        ],
        "mobile" : [ 
            "STRING"
        ],
        "fax" : [ 
            "STRING"
        ]
    },
    "contacts" : [ 
        {
            "name" : "STRING",
            "role" : "STRING",
            "telephone" : [ 
                "STRING"
            ],
            "email" : "STRING"
        }
    ],
     "preferences" : {
        "isOpenData" : "BOOLEAN",
        "isOpenEdition" : "BOOLEAN",
    },
    "state" : "STRING",
    "profilImageUrl" : "STRING",
    "profilThumbImageUrl" : "STRING",
    "profilMarkerImageUrl" : "STRING",
    "profilMediumImageUrl" : "STRING",
    "modified" : "ISODate",
    "updated" :"INT",
    "links" : {
        "members" : {
            },
        "events" : {
            },
        "projects" : {
            },
         "memberOf" : {
            },
            "needs" : {
            }, 
            "follows" : {
            },
    },
    "modifiedByBatch" : [ 
        {
            "NameBatch" : "ISODate"
        }
    ],
    "creator" : "STRING",
    "created" : "INT"
}
```

## Error codes
```php
"001" => "L'entité n'a pas de nom",
	// Partie concernant l'adresse
	"100" => "L'entité n'a aucune informations l'adresse.",
	"101" => "L'entité n'a pas de code postal.",
	"102" => "L'entité n'a pas de code INSEE.",
	"103" => "L'entité n'a pas de commune.",
	"104" => "L'entité n'a pas de pays.",
	"105" => "L'entité n'a pas de nom rue.",
	"106" => "Ce code postal n'existe pas dans notre base de données.",
	"110" => "Nous n'avons pas trouver la commune : Vérifier si le code postal et le nom de la commune soient bonnes",
	"111" => "Nous n'avons pas réussi a récupérer le nom de la commune car l'INSEE et le code postal ne sont pas compatibles. Vérifier l'adresse.",
	"112" => "Nous n'avons pas réussi récupérer le code INSEE. Vérifier l'adresse.",

	// Partie concernant la géolocalisation
	"150" => "L'entité n'a pas de géolocalisation.",
	"151" => "L'entité n'a pas de latitude.",
	"152" => "L'entité n'a pas de longitude.",
	"153" => "L'entité n'a pu être géolocalisé précisément : Repositionner le.",
	"154" => "Nous n'avons pas réussi à géolocaliser l'entité: Vérifier l'adresse et Repositionner le.",

	// Partie concernant la géolocalisation et l'adresse.
	"170" => "Incohérence entre la géolocalisation et le code postal. Vérifier l'adresse et la géolocalisation",
	"171" => "L'INSEE du fichier et celui retourné par la géolocalisation n'est pas le même.",
	"172" => "Le code postal du fichier et celui retourné par la géolocalisation n'est pas le même.",


	"201" => "Le nom est obligatoire.",
	"202" => "Le surnom est obligatoire.",
	"203" => "L'email est obligatoire.",
	"204" => "Le mot de passe est obligatoire.",
	"205" => "L'email n'est pas bien formaté.",
	"206" => "Une personne avec ce mail existe déjà sur la plateforme.",
	"207" => "Une personne avec ce username existe déjà sur la plateforme.",
	"208" => "Cette organisme n'a pas de type.",
	"209" => "Vous devez remplir un email valide pour le contactPoint.",
	"210" => "Cette personne n'a pas de username.",
	"211" => "Cette username a été généré automatique à partir du nom de l'utilisateur.",
	"212" => "Le Type \"Groupe\"  a été attribué a cette organisation. Veuilliez changer le type de l'organisation s'il ne correspond pas à ce type.",
	"250" => "L'entité a été mis a jour.", 
```