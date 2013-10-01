Hello World !
===

```js
//Création d'une nouvelle fenêtre principale
var mainWindow = $.w.window.main({
   title: 'Hello World!',
   width: 300 //Largeur de 300 pixels
});

//Récupération du contenu de la fenêtre
var windowContent = mainWindow.window('content');

windowContent.html('Hello World!'); //On définit le contenu de la fenêtre

mainWindow.window('open'); //Ouverture de la fenêtre
```

Chronomètre
===

`ui.html`
```html
<x-window title="Chronomètre" resizable="false">
   <div class="timer"></div>
   <x-buttonContainer>
      <x-button class="startStopTimer">Lancer</x-button>
      <x-button class="resetTimer" disabled>Réinitialiser</x-button>
   </x-buttonContainer>
</x-window>
```

`main.js`
```js
W.require('/usr/lib/xtag/webos.js', function() { //Chargement de X-Tags
	W.xtag.loadUI('ui.html', function(mainWindow) { //Chargement du fichier HTML
		var timerDisplay = $(mainWindow).find('.timer'),
			startStopTimer = $(mainWindow).find('.startStopTimer'),
			resetTimer = $(mainWindow).find('.resetTimer');

		var isTimerStarted = false, timer = null, start = 0, elapsedTime = 0;

		startStopTimer.click(function() {
		  if (isTimerStarted) {
		    start = Date.now();
            resetTimer.button('option', 'disabled', false);
            timer = setInterval(function() {
              elapsedTime += Math.floor(Date.now() - start);
              timerDisplay.html();
            }, 500);
          } else {
            resetTimer.button('option', 'disabled', true);
          }
          
          isTimerStarted = (!isTimerStarted);
		});

		$(myWindow).window('open'); //Ouverture de la fenêtre
	});
});
```