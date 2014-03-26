**Brodway** enables you to use your GTK apps right in the web desktop.

Broadway doesn't virtualize apps, it's a GTK backend (thus, it's faster). Instead of rendering apps on the screen (with the X server/Wayland/...), it's streaming it via WebSockets (compressed, and only updated regions are refreshed).

> This is an experimental technology! Use it carefuly!

# Installing Broadway

You'll have to install Broadway on your server:
* In Ubuntu: https://launchpad.net/~malizor/+archive/gtk-broadway
* In Archlinux: https://aur.archlinux.org/packages/gtk3-broadway/

# Enabling Broadway support in the webos

Once installed, enable Broadway support 