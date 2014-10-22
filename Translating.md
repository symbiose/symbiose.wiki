Translate strings
===

Translating with Transifex
---

Just go to https://www.transifex.com/projects/p/symbiose-webos/ and start translating. ;-)

![Some stats](https://www.transifex.com/projects/p/symbiose-webos/chart/image_png)

Then, you can update the webos's translations files by running `grunt transifex`.

Translating directly files
---

Alternatively, you can edit directly files to translate.

Firstly, you will have to translate strings in [`/usr/share/locale`](https://github.com/symbiose/symbiose/tree/master/usr/share/locale).

Files must be copied from an existing translation (`/usr/share/locale/fr_FR`) to a new directory **/usr/share/locale/_localeName_**. The locale name is the same as on POSIX platforms (see https://en.wikipedia.org/wiki/Locale). For example, <em>en_AU</em> is for Australian English.

Translate apps titles and description
===

Then, you can translate apps titles and descriptions here : [`/usr/share/applications`](https://github.com/symbiose/symbiose/tree/master/usr/share/applications). Categories are here : [`/usr/share/categories`](https://github.com/symbiose/symbiose/tree/master/usr/share/categories).

Other translations
===

Some strings cannot be translated in a few number of apps. Please report these apps on the bug tracker.