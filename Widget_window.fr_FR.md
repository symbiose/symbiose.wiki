Le widget **window** représente une fenêtre.

Description
===

> _jQuery_ $.w.<strong>window</strong>( _object_ <strong>options</strong> )

Crée une fenêtre.

Paramètres
===

* _object_ **options** : les options de la fenêtre.

Valeur de retour
===

Un objet _jQuery_ correspondant a la fenêtre.

Options
===

* _string_ **title** : le titre de la fenêtre
* _string|Webos.Icon_ **icon** : le chemin vers l’icône. Peut être un objet _Webos.Icon_
* _number_ **width** : hauteur de la fenêtre
* _number_ **height** : largeur de la fenêtre
* _boolean_ **closeable** : vrai si la fenêtre ne peut pas être fermée par l'utilisateur
* _boolean_ **maximizable** : vrai si la fenêtre ne peut pas être maximisée par l'utilisateur
* _boolean_ **hideable** : vrai si la fenêtre ne peut pas être cachée par l'utilisateur
* _boolean_ **maximized** : vrai si la fenêtre doit être maximisée a son ouverture
* _jQuery_ **parentWindow** : la fenêtre parente
* **workspace** : l'espace de travail de la fenêtre
* _string_ **stylesheet** : la feuille de style de la fenêtre

Méthodes
===

* **open**() : ouvrir la fenêtre
* **close**() : fermer la fenêtre
* **maximize**() : maximiser la fenêtre
* **minimize**() : minimiser la fenêtre
* **minimizeOrMaximize**() : maximiser/minimiser la fenêtre, en fonction de son état actuel
* **hide**() : réduire la fenêtre
* **show**() : restaurer la fenêtre
* **hideOrShow**() : réduire/restaurer la fenêtre, en fonction de son état actuel
* **toForeground**() : mettre la fenêtre en avant-plan
* **toBackground**() : mettre la fenêtre en arrière-plan
* **hideOrShowOrToForeground**() : réduire/restaurer/mettre en avant-plan la fenêtre, en fonction de son état actuel
* _array_ **states**() : récupérer les états actuels de la fenêtre
* **is**( _string_ **state** ) : déterminer si la fenêtre est dans un état donné
* _object_ **dimentions**() : récupérer les dimensions de la fenêtre
* _object_ **contentDimentions**() : récupérer les dimensions du contenu de la fenêtre
* _object_ **position**() : récupérer la position de la fenêtre
* _jQuery_ **header**() : récupérer l’en-tête de la fenêtre
* **center**() : placer la fenêtre au milieu de l’écran
* **loading**( _boolean_ **value** [, _object_ **options** ] ) : définir la fenêtre comme étant en cours de chargement

Événements
===

* **beforeopen** : avant l'ouverture de la fenêtre
* **open** : lors de l'ouverture de la fenêtre
* **afteropen** : après l'ouverture de la fenêtre
* **beforeclose** : avant la fermeture de la fenêtre
* **close** : lors de la fermeture de la fenêtre
* **afterclose** : après la fermeture de la fenêtre
* **maximize** : lors de la maximisation de la fenêtre
* **resize** : lors du redimensionnement de la fenêtre
* **minimize** : lors de la minimisation de la fenêtre
* **hide** : lors de la réduction de la fenêtre
* **show** : lors de la restauration de la fenêtre
* **toforeground** : lors de la mise en avant-plan de la fenêtre
* **tobackground** : lors de la mise en arrière-plan de la fenêtre
* **loadingstart** : lors du début du chargement de la fenêtre
* **loadingstop** : lors de la fin du chargement de la fenêtre
* **stylesheetload** : lors du chargement de la feuille de style de la fenêtre
* **changetitle** : lors du changement du titre de la fenêtre

Exemples
===

Ouverture d'une fenêtre basique
---

```js
var myWindow = $.w.window({
   title: 'Test' //Titre
});

//Contenu de la fenêtre
var windowContent = myWindow.window('content');
windowContent.html('Hello World !');

myWindow.window('open'); //Ouverture de la fenêtre
```

Voir aussi...
===

* [window.main](Widget_window.main.fr_FR) - Une fenêtre principale d'application
* [window.about](Widget_window.about.fr_FR) - Une fenêtre "A propos"
* [window.dialog](Widget_window.dialog.fr_FR) - Une boite de dialogue
* [window.confirm](Widget_window.confirm.fr_FR) - Une boite de dialogue de confirmation
* [window.messageDialog](Widget_window.messageDialog.fr_FR) - Une boite de dialogue informative