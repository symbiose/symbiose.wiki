Pour créer une application pour Symbiose, vous devez seulement savoir coder en **Javascript** (et éventuellement maîtriser [jQuery](http://jquery.com/)). Si ce n'est pas le cas, vous pouvez [apprendre sur le Site du Zéro](http://www.siteduzero.com/tutoriel-3-309961-dynamisez-vos-sites-web-avec-javascript.html).

La bibliothèque de Symbiose
===========================

Pour vous aider a créer des applications pour Symbiose, une **bibliothèque** est disponible. Elle vous permettra de créer des fenêtres, menus, boutons... Cette bibliothèque repose sur [jQuery](http://jquery.com/), qui simplifie le développement en Javascript. Il est également possible d'utiliser [X-Tags](http://x-tags.org/), une initiative de Mozilla pour créer simplement des éléments HTML personnalisés.

Chaque élément d'une application (fenêtres, boutons, menus, listes...) est appelé **widget**. Leur manipulation est simple grâce à jQuery et X-Tags.

* [Accéder à la liste complète des widgets et leur utilisation](Widget.fr_FR)
* [Utiliser X-Tags pour créer une application Symbiose en HTML](X-Tags.fr_FR)

Lancez-vous !
=============

Commencez par créer un fichier Javascript dans votre dossier personnel à l'aide de l’éditeur de fichiers. Pour voir le résultat, il vous suffit de l'ouvrir via l'explorateur de fichiers.

Apprenez la syntaxe a utiliser pour [gérer les widgets](How to use widgets.fr_FR).

Vous devrez [apprendre à utiliser les widgets](How to use widgets.fr_FR). Ensuite, vous pourrez [manipuler les fenêtres](Widget_window.fr_FR) et vous familiariser avec les [widgets de Symbiose](Widget.fr_FR). Vous pouvez aussi jeter un coup d’œil au [reste de la bibliothèque](Library.fr_FR) servant à gérer les interactions avec le serveur, manipuler les fichiers et utilisateurs, etc...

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