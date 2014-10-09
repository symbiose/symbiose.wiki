A terminal command.

Since [1.0alpha1](../releases/tag/1.0alpha1).

# Methods

* **getTerminal**() : Get this command's terminal.
  Returns: _[Webos.Terminal](JS library_terminal)_ 
* **run**(callback) : Run this command.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.

# Static methods

* Webos.Cmd.**execute**(cmd, callback) : Run a command.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **cmd** The command to execute.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ undefined.**getId**() : Recuperer l'identifiant du terminal.
* _Toutes_ undefined.**data**() : Recuperer toutes les donnees du terminal.
* _La_ undefined.**get**(key) : Recuperer une donnee du terminal.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **key** La clef de la donnee.
* undefined.**setLocation**(path) : Set this terminal's location.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** The new location.
* undefined.**relativePath**(path, callback) : Recuperer un chemin absolu depuis un chemin relatif par rapport au dossier courant.
  Deprecated: Use absolutePath()..
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** Le chemin relatif par rapport au dossier courant.
 * _[Webos.Callback](JS library_callback)_ **callback** La fonction de rappel qui sera appelee une fois que le chemin sera converti.
* undefined.**absolutePath**(path) : Recuperer un chemin absolu depuis un chemin relatif par rapport au dossier courant.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** Le chemin relatif par rapport au dossier courant.
* undefined.**echo**(output) : Output some content.
 * _string_ **output** The content.
* undefined.**prompt**(callback, options) : Prompt some question.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **callback** The callback.
 * _object_ **options** Options, which are mainly "label" and "type".
* _[Webos.Cmd](JS library_cmd)_ undefined.**enterCmd**(cmd, callback) : Executer une commande dans le terminal.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **cmd** La commande a executer, ou les options a passer au constructeur de `Webos.Cmd`.
 * _[Webos.Callback](JS library_callback)_ **callback** La fonction de rappel qui sera appelee une fois que la commande aura ete executee.
* undefined.**refreshData**(callback) : Rafraichir les donnees sur le terminal.
 * _[Webos.Callback](JS library_callback)_ **callback** La fonction de rappel qui sera appelee une fois que les donnees auront ete rafraichies.
* undefined.**init**(callback) : Initialiser le terminal.
 * _[Webos.Callback](JS library_callback)_ **callback** La fonction de rappel qui sera appelee une fois que le terminal aura ete initialise.
