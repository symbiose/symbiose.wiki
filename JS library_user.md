A registered user.

Since [1.0alpha1](../releases/tag/1.0alpha1).

Child of _[Webos.Model](JS library_model)_.

# Methods

_This class hasn't any method._

# Static methods

* Webos.User.**get**(callback, [userId]) : Get a user.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ **[userId]** The user ID. If not provided, this will be set to the currently logged in user.
* Webos.User.**getLogged**(callback) : Get the currently logged in user.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**getByUsername**(callback, [user]) : Get a user, given his username.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[user]** The username.
* Webos.User.**login**(username, password, callback) : Login a user.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **username** The username.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **password** The password.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**logout**(callback) : Logout the user.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**_stopPingTimer**() : Stop sending "ping" requests.
* Webos.User.**list**(callback) : Get a list of all registered users.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**create**(data, auth, callback) : Create a new user.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **data** The user's data.
 * _[Webos.Authorizations](JS library_authorizations)_ **auth** The user's authorizations.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**register**(data, captchaData, callback) : Register a new user.
Registering a user is not the same as creating a user : everyone can register, if this feature is enabled, but only administrators can create new users.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **data** The user's data.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **captchaData** The captcha data.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**canRegister**(callback) : Check if registration is enabled.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.User.**canResetPassword**(callback) : Check if resetting password by e-mail is enabled.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Webos.Operation](JS library_operation)_ Webos.User.**sendResetPasswordRequest**(email, callback) : Send a request to reset password by e-mail.
 * _string_ **email** The user's e-mail.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Webos.Operation](JS library_operation)_ Webos.User.**getTokenByEmail**(email, callback) : Get a token by e-mail.
 * _string_ **email** The e-mail.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Webos.Operation](JS library_operation)_ Webos.User.**resetPassword**(tokenId, key, callback) : Reset the user's password.
 * _number_ **tokenId** The token id.
 * _string_ **key** The key which was sent to the user by e-mail.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ Webos.User.**evalPasswordPower**(s) : Evaluate a password's power.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **s** The password.
* Webos.User.**stats**(callback) : Get statistics about users.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
