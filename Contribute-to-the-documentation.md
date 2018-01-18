_French translation: [Contribuer à la documentation](https://github.com/pixelhumain/wiki-fr/wiki/Contribuer-à-la-documentation)_

**This page has to be adapted to an English wiki.**

## Introduction
Documentation is an essential pillar of any open source project. 
> You have identified an English mistake ? One page is missing in the wiki ? We invite you to take part in this magnificent construction site.

> Discussion Board : [#co_doc_wiki](https://chat.lescommuns.org/channel/co_doc_wiki).

## Read the documentation
Two different links provide access to the documentation :
* [github.com/pixelhumain/wiki/wiki](https://github.com/pixelhumain/wiki/wiki/)
* [wiki.communecter.org](https://wiki.communecter.org/)

> Even if the sites are different, the content is the same.

## Create an account github (required)
If you want to edit the documentation you have to register on github. It's fast and free :smile:.
1. [click here](https://github.com/join) and fill out the small form
2. At the 2nd step choose "Unlimited public repositories for free"
3. Skip the 3rd step by clicking "skip this step" next to the "Submit" button
4. Open your e-mails to validate your address

## Edit a page
1. Click the "Edit" button
2. Click "Save Page"

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1920&y=617&a=true&file=Capture%2520d%25E2%2580%2599%25C3%25A9cran_2017-10-09_16-13-32.png&t=TmAChAkDzsiz4Bc&scalingup=0)



Your change will be posted on wiki.communecter.org after the automatic update that takes place each night.
> For a manual update [wiki.communecter.org](https://wiki.communecter.org/) you must run the script on [this page](https://wiki.communecter.org/en/update-gitbook.php) (the load will take about ten seconds).

## Create a page
1. Access the [wiki via Github](https://github.com/pixelhumain/wiki/wiki/)
2. Click "New Page" next to the "Edit" button.
> The wiki page names should not contain any special characters like "?" or "(" or ":" for example.

## Markdown ?
Markdown is the language used by github (and Communecter) to format text. Examples : **\*\*Bold text\*\*** _\_Text in italics\__.

There are many guides to begin with. Here is one : [reminder markdown](https://github.com/jamstatic/jamstatic-fr/wiki/Pense-b%C3%AAte-Markdown).

> If its use is frightening, there are visual editors like [StackEdit](https://stackedit.io/).

## Edit Summary
The summary in the right sidebar should contain wiki pages as `[[internal link]]`. [It can not contain external links](https://github.com/GitbookIO/gitbook/issues/300).

## Internal links
Throughout the wiki, internal links should always be marked `[Page name]]` and never `[Page name](https://github.com/pixelhumain/wiki/wiki/Nom-de-la-page)`.

## Images
Images must be loaded on [the cloud to communicate](https://cloud.communecter.org/index.php/apps/files/?dir=/Communecter/Guides%20and%20methods%20to%20rule%20the%20common/Ressources%20wiki&fileid=881).

Then share them publicly by clicking on the 3 small dots on the right -> "details":

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1880&y=604&a=true&file=1.png&t=gyabO5FzAOEdkab&scalingup=0)

Then "share" and check "share by public link" :

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1880&y=604&a=true&file=2.png&t=4CgnrUyoxYOeOIC&scalingup=0)

Finally copy the URL, paste it into the browser address bar and right click on the image -> "copy image location" :

![](https://cloud.communecter.org/index.php/apps/files_sharing/ajax/publicpreview.php?x=1880&y=604&a=true&file=3.png&t=f96ZjViMsV5jX4z&scalingup=0)

It remains to paste this URL in the page of the Wiki of Github in code markdown :
```
![alternative text] (paste here the URL you just have copied)
```

## Technical Operations
An automatic script converts the wiki from Github to a format interpreted by [Gitbook](https://github.com/GitbookIO/gitbook). Learn More : [[Gitbook - configuration]].

## To do
Topics to document :
* Who are we ?
* User guide
* FAQ
* Install Communecter at home
* Docker Communecter (https://github.com/pixelhumain/docker)