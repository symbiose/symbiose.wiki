To create an application for Symbiose, you just have to know how to code in **Javascript** (and additionally to know how to use [jQuery](http://jquery.com/)).

Symbiose's library
====

To help you to create apps for Symbiose, a **library** is available. It will enable you to create windows, menus, buttons and so on. This library is based on jQuery, which simplifies development with Javascript. You can use [X-Tags](http://x-tags.org/) which is more easier to use to create a user interface.

Every element in an application (windows, buttons, menus, lists) is called **widget**. Their manipulation is simple thanks to jQuery and X-Tags.

* [Complete list of all available widgets and their usage](Widget)
* [How to use X-Tags to create an HTML-based app](X-Tags)

Get started!
===

To start, you can create a Javascript file in your private folder with a text editor. To execute your script, you can just open the file with the file explorer.

Next, you will have to [learn how to use widgets](How to use widgets). Then, try to [manipulate windows](Widget_window) and meet [Symbiose's widgets](Widget). You can also throw a glance to the [rest of the library](JS Library) which allows to manage communication with the server, files & users management and so on.

You can [check out basic apps examples](Application examples).

To easily create interfaces you can [use X-Tags](X-Tags) which is useful to separate the interface and the app's logic.

For a command-line interface usage, please see [the dedicated page](Create a CLI application).

Now, you can begin to create your app.

Create your application
===

An admin access to Symbiose is recommended (to test your app), the best is locally (to edit your app's code using your favorite text editor!).

Here are the main files of you app :
* _/usr/bin/myapp.js_ : the file which will be called to run your app
* _/usr/lib/myapp/myapp.js_ : if your app is big, it will contain its library (optionnal)
* _/usr/share/applications/myapp.xml_ : your app's [launcher](Create a launcher)
* _/usr/share/css/myapp/main.css_ : if your app needs a stylesheet, put it here (optionnal)
* _/usr/share/icons/applications/48/myapp.png_ : your app's icon, which must be 48*48 pixels. You can add your icon in other sizes in the proper directory (e.g. _/usr/share/icons/applications/24/myapp.png_ for 24*24)
* _/usr/share/images/myapp/_ : directory where your app's images must be stored (optionnal)

Deploy your application
===

To deploy your app, you can easily package it.

> Warning: Symbiose is currently migrating to a new package control system, called  [Confiture](/simonser/confiture). For more information : see [#85](../issues/85).

Once your package created you'll have to upload it to a server called repository. You can :
* Ask to a repository owner to add your package (e.g. add it to official repositories)
* [Create your own repository](Create a repository)