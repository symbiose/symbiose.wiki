Le widget **window** représente une fenêtre.

Description
===

> _jQuery_ $.w.<strong>window</strong>( _object_ <strong>options</strong> )

Crée une fenêtre.

Paramètres
===

* **options** : les options de la fenêtre.
  * _string_ **title** : le titre de la fenêtre
  * _string|Webos.Icon_ **icon** : le chemin vers l’icône. Peut être un objet _Webos.Icon_
  * _boolean_ **closeable** : vrai si la fenêtre ne peut pas être fermée par l'utilisateur
  * _boolean_ **maximizable** : vrai si la fenêtre ne peut pas être maximisée par l'utilisateur
  * _boolean_ **hideable** : vrai si la fenêtre ne peut pas être cachée par l'utilisateur
  * _boolean_ **maximized** : vrai si la fenêtre doit être maximisée a son ouverture
  * _jQuery_ **parentWindow** : la fenêtre parente
  * _boolean_ **dialog** : vrai si la fenêtre est une fenêtre de dialogue

Valeur de retour
===

Un objet _jQuery_ correspondant a la fenêtre.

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