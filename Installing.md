This page is a guide to install Symbiose on your own web server.

Requirements
============

See the [README file](../blob/master/README.md#software-requirements) for requirements.

Downloading
===========

Symbiose can be downloaded on Github. You can :
* Download a precise version, by selecting it [in tags](../tags).
* [Download the last revision in a _.zip_ archive](../archive/master.zip) or [in a _.tar.gz_ archive](../archive/master.tar.gz), which will include last features but will be less stable.

The second method is recommended because the webos is currently in beta.

If you have a SSH access on your server, you can clone the git repo :
```bash
git clone git://github.com/symbiose/symbiose.git
cd symbiose
```

Building (optionnal)
========

> This step is optionnal, if you're hurried, you can skip it. ;-)

The web desktop can be built using [Grunt](http://gruntjs.com). You will need Grunt in order to build Symbiose. You will also need to install dependencies (see http://gruntjs.com/getting-started#working-with-an-existing-grunt-project for more information):
```shell
npm install
```

You can build Symbiose in two modes:
* **Dynamic**: default mode, enables all features available. You will need PHP in order to run the web desktop. To use this mode, run `grunt build`.
* **Standalone**: output is just static HTML, CSS and JS files. You don't need any backend, but many features aren't available. To use this mode, run `grunt standalone`.

Generated files are in `build/`.
```shell
cd build
```

Copying files to the server
===========================

You can unzip the downloaded archive and send all files to the server, e.g. with [FTP](http://en.wikipedia.org/wiki/fr:File_Transfer_Protocol) using [_Filezilla_](https://filezilla-project.org/).

> **Warning !** For **non-Apache users** (e.g. Nginx, Lighttp...), you **must** adapt the configuration in the _.htaccess_ file for security reasons (in particular, URL rewrite rules). You'll find some configuration examples in the root directory. You can use **http://winginx.com/htaccess** to convert `.htaccess` rules to nginx configuration. ;)

Then, you need to give read and write permissions on files to your web server user.
For Apache, it's usually `www-data`, but some Linux distributions uses `apache`, `www` or `http` (to find out what user Apache is running as, execute `ps aux | egrep '(apache|httpd)'`).

You can do it either by using ACL :

```bash
setfacl -R -m d:u:www-data:rwX,u:www-data:rwX .
```

> If not available, you can install ACL: `sudo apt-get install acl`

or by defining apache as the owner of the files:

```bash
chown -R www-data .
```

> **Note:** Although set a 0777 file permission mode will resolve all your permissions problems,
it's generally considered as a bad practice and can potentially lead to security vulnerability.

Now, you should be able to load the webos with your favorite web browser.

Configuration
=============

Users
-----

By default, Symbiose includes two users :
* **demo** (password : _demo_) - can update his files but can't do anything else.
* **admin** (password : _admin_) - system administrator, he can do everything. 

> **Warning, you must change the _admin_ password!**

You can add/remove users with the _System preferences_ app.

Quotas, limits
--------------

By default, registration is opened to everyone and there is no quota for disk usage. You can edit these settings in the _System preferences_ app.

E-mails
-------

By default, Symbiose cannot send e-mails. If you want to enable this feature (e.g. to allow password resetting by e-mail), edit `/etc/email.json` and set `enable` to `true`:
```json
{
	"enabled":true,
	"delay":60,
	"from":"Symbiose <no-reply@symbiose.fr.cr>"
}
```

`delay` is the minimal delay between two e-mails for each e-mail address, `from` is the e-mail sender.

WebSocket server
----------------

Symbiose can be configured to use a WebSocket server, which is faster than a classic Web server. Moreover, with a WebSocket server, you will be able to create/use an instant messaging app/Skype-like app/screencasting app (these apps are planned but not developed for the moment).

If you use a shared server, maybe you won't be able to start the WebSocket server. But if you have installed Symbiose on your own server (or your computer) or on a dedicated server, you can enable the WebSocket server in _System preferences > WebSocket server > Configuration_.

You will have also to change PHP sessions settings to store data on a Memcache server in order to let users have their own session. Edit the file `/etc/sessions.json` and change `"handler":"native"` to `"handler":"memcache"`.


How To Install and Use Memcache 
-------------------------------

`sudo apt-get install php5-memcache memcached php-pear netcat build-essential`

`sudo pecl install memcache`

Say yes by pressing enter during the installation when you are asked if you would like to “Enable memcache session handler support? [yes] :”

Once you have completed the installation of memcache with PECL, add memcached to memcache.ini:

`echo "extension=memcache.so" | sudo tee /etc/php5/conf.d/memcache.ini`

And for php fpm server 

`echo "extension=memcache.so" | sudo tee /etc/php5/fpm/conf.d/memcache.ini`

After Memcache is downloaded, you can check that it has been installed by searching for it:

`ps aux | grep memcache`

Additionally, you can see the memcache stats by typing:

`echo "stats settings" | nc localhost 11211`

More info about Memcached : http://memcached.org/

> A [PeerJS](http://peerjs.com/) server will be included soon in Symbiose by default. It will allow users to use real-time communication apps. For more information about the PeerJS server, please [read this article](PeerJS server).

And then ?
----------

After that, you can :
* [Add Google Drive support](Adding Google Drive support)
* [Configure LDAP authentication](LDAP authentication)
* [Configure user interfaces](User interfaces)
* [Add Broadway support](Broadway) (to use your GTK apps right in the web desktop)