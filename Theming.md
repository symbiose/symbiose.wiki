Themes are stored in `/usr/share/css/themes/` and `/usr/share/images/themes/`.

Creating a theme
===

> The easiest way to make a new theme is probably to copy another one from `/usr/share/css/themes/`, and edit `theme.xml` to change its properties.
> If you still want to make a new theme from scratch, keep reading. ;-)

Add your own directory in `/usr/share/css/themes/`. It must contain a file named `theme.xml` like this :
```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
	<attribute name="name" value="My super theme"/>
	<attribute name="description" value="My super theme is really super"/>
</config>
```

If the theme is enabled by a user, all CSS files within the directory will be included (note: URLs in these CSS files are relative to the webos root path, not to the CSS file, so don't be surprised when linking images or fonts).

The folder can contain a directory which has the name of an interface, if so CSS files in this directory are only loaded if the user is using this interface. For example files in a directory named `gnome-shell` are only loaded if the user is using GNOME Shell. See [User interfaces](User interfaces).