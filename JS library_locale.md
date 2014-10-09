# Methods

_This class hasn't any method._

# Static methods

* _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ Webos.Locale.**_check**(locale) : Check if a string represents a locale.
A locale is a string containing the language code followed by the region code, separated by an underscore (e.g. fr_FR, en_US...).
Language and region codes respects ISO 3166-1 alpha-2 (two lowercase letters).
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **locale** The string.
* _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ Webos.Locale.**getAll**() : Get a list of all available locales.
* _[Webos.Locale](JS library_locale)_ Webos.Locale.**get**(name) : Get a locale.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **name** The locale's name.
* _[Webos.Locale](JS library_locale)_ Webos.Locale.**getDefault**() : Get the default locale.
* _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ Webos.Locale.**exists**(name) : Check if a locale exists.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **name** The locale's name.
* _[Webos.Locale](JS library_locale)_ Webos.Locale.**current**() : Get the current locale.
* Webos.Locale.**load**(callback) : Load the user's locale.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ Webos.Locale.**detect**() : Detect the user's locale.
If the locale can't be detected, nothing won't be returned.
* _string_ Webos.Locale.**toPosix**(originalTag) : Convert a locale tag to POSIX format.
POSIX format is : [language[_territory][.codeset][@modifier]]
 * _string_ **originalTag** The original tag.
* _boolean_ Webos.Locale.**compareTags**(a, b, strict) : Compare two locale tags.
 * _string_ **a** The first one.
 * _string_ **b** The second one.
 * _boolean_ **strict** True if territories must match too.
* Webos.Locale.**set**(locale, callback) : Set the user's locale.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **locale** The locale's name.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* undefined.**_loadTranslations**() : Load this library's translations.
The event "translationsloaded" will be triggered after that.
