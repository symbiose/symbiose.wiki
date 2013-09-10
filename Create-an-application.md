To create an application for Symbiose, you just have to know how to code in **Javascript** (and additionally to know how to use [jQuery](http://jquery.com/)).

Symbiose's library
====

To help you to create apps for Symbiose, a **library** is available. It will enable you to create windows, menus, buttons and so on. This library is based on jQuery, which simplifies development with Javascript. You can use [X-Tags](http://x-tags.org/) which is more simplier to use to create a user interface.

Every element in an application (windows, buttons, menus, lists) is called **widget**. Their manipulation is simple thanks to jQuery and X-Tags.

* [Complete list of all available widgets and their usage](Widget)
* [How to use X-Tags to create an HTML-based app](X-Tags)

Get started!
===

To start, you can create a Javascript file in your private folder with a text editor. To execute your script, you can just open the file with the file explorer.

Next, try to [manipulate windows](Widget_window) and meet [Symbiose's widgets](Widget). You can also throw a glance to the [rest of the library](Library) which allows to manage communication with the server, files & users management and so on.

* * * 

Pour simplifier le développement de vos applications, vous pouvez [utiliser X-Tags](X-Tags.fr_FR) qui permet de séparer l'interface utilisateur (widgets) de la logique de l'application.

Pour une utilisation en ligne de commande référez-vous à la [page dédiée](Create a CLI application.fr_FR). Vous pouvez aussi explorer les [exemples simples d'applications basiques](Application examples.fr_FR).

Une fois que vous avez compris le fonctionnement général, vous pouvez commencer votre application.

Créez votre application
=====================

Vous devez tout d'abord avoir accès à un **webos Symbiose avec les droits d'administrateur** (pour pouvoir tester votre programme), de préférence **en local** (pour pouvoir modifier votre application avec votre éditeur de texte préféré !).

Voici comment devra se découper votre application :
* _/usr/bin/myapp.js_ : ce fichier sera appelé lors du lancement de votre application.
* _/usr/lib/myapp/myapp.js_ : si votre application est relativement volumineuse, ce fichier contiendra la bibliothèque de votre application.
* _/usr/share/applications/myapp.xml_ : le [lanceur](Create a launcher.fr_FR) de votre application
* _/usr/share/css/myapp/main.css_ : si votre application a besoin d'une feuille de style pour mettre en forme son interface, il sera stocké ici.
* _/usr/share/icons/applications/48/myapp.png_ : l'icône de votre application, de taille 48 x 48 pixels. Vous pouvez aussi ajouter l'icône sous d'autres tailles dans le dossier approprié (ex: _/usr/share/icons/applications/24/myapp.png_ pour une icône de 24 pixels, etc...).
* _/usr/share/images/myapp/_ : dossier ou les images de votre applications seront stockées, s'il y en a.

Déployez votre application
==========================

Vous pouvez très simplement mettre votre application sous forme de paquet, c'est-a-dire d'installeur pour votre application. Il suffit pour cela d'utiliser le _Créateur de paquets Quickly_ disponible dans les dépôts officiels.

> Attention : Symbiose est sur le point de migrer vers un nouveau système de paquets, appelé [Confiture](/simonser/confiture). Pour en savoir plus sur l'évolution de ce point, voir l'[_issue_ correspondante](../issues/85).

Une fois le paquet créé il faut l'envoyer sur un serveur appelé dépôt. Vous pouvez au choix :
* Envoyer votre paquet a un geek qui possède déjà un dépôt
* [Créer votre propre dépôt](Create a repository.fr_FR)