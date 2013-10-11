The widget **window** represents a window.

Description
===

> _jQuery_ $.w.<strong>window</strong>( _object_ <strong>options</strong> )

Creates a window.

Parameters
===

* _object_ **options** : window's options.

Return value
===

A _jQuery_ object corresponding to the created window.

Options
===

* _string_ **title** : the window's title
* _string|[Webos.Icon](Library_icon)_ **icon** : the window's icon
* _number_ **width** : the window's width
* _number_ **height** : teh window's height
* _boolean_ **closeable** : true if the window cannot be closed by the user
* _boolean_ **maximizable** : true if the window cannot be maximizedby the user
* _boolean_ **hideable** : true if the window cannot be hidden by the user
* _boolean_ **maximized** : true if the window is maximized when opened
* _jQuery_ **parentWindow** : the parent window
* **workspace** : the window's workspace
* _string_ **stylesheet** : the window's stylesheet

Methods
===

* **open**() : open the window
* **close**() : close the window
* **maximize**() : maximize the window
* **minimize**() : minimize the window
* **minimizeOrMaximize**() : maximize/minimize the window, depending on its current status
* **hide**() : hide the window
* **show**() : show the window
* **hideOrShow**() : hide/show the window, depending on its current status
* **toForeground**() : send the window to foreground
* **toBackground**() : send the window to background
* **hideOrShowOrToForeground**() : hide/show/send to foreground the window, depending on its current status
* _array_ **states**() : get current window's statuses
* **is**( _string_ **state** ) : check if the window is in a given status
* _object_ **dimentions**() : get the window's dimentions
* _object_ **contentDimentions**() : get the window's content dimentions
* _object_ **position**() : get the window's position
* _jQuery_ **header**() : get the window's headers
* **center**() : move the window in the center of the screen
* **loading**( _boolean_ **value** [, _object_ **options** ] ) : define if the window is loading or not. 

* * * 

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