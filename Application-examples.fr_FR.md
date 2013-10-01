Hello World !
===

```js
//Création d'une nouvelle fenêtre principale
var mainWindow = $.w.window.main({
   title: 'Hello World!'
});

//Récupération du contenu de la fenêtre
var windowContent = mainWindow.window('content');

windowContent.html('Hello World!'); //On définit le contenu de la fenêtre

mainWindow.window('open'); //Ouverture de la fenêtre
```

