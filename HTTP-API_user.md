The module `user` manages registered users.

# Actions

## `canRegister`

Check if the user can register.

Returned data: an object containing these values:
* _boolean_ **register**: true if the user is able to register
* _boolean_ **autoEnable**: true if the user will be able to use his account right after registration (an admin verification isn't required)

## `canResetPassword`

Check if the user is able to reset his password, if lost.

Returned data: an object containing these values:
* _boolean_ **enabled**: true if the user is able to reset his password
* _number_ **delay**: delay between two attempts
* _string_ **emailFrom**: the e-mail sender adress

## `getList`

Get a list of all users.

Permission required: `user.read`

Returned data: an object containing user ids associated with [their data](#wiki-user).

## `getAttributes`

Get data about a specific user, providing his id.

Permission required: `user.read`

Arguments:
* _number_ `userId`: the user id

Returns the [user's data](#wiki-user).

## `getAttributesByUsername`

Get data about a specific user, providing his username.

Permission required: `user.read`

Arguments:
* _string_ `username`: the username

Returns the [user's data](#wiki-user).

## `getAttribute`

Get a user's attribute.

> This action is deprecated.

## `getLogged`

Get data about the logged in user.

Returns the logged in [user's data](#wiki-user).

## `getAuthorizations`

Get a user's permissions.

Permission required: `user.read`

Arguments:
* _number_ `userId`: the user id

Returns a list of permissions.

## `getStats`

Get global stats about users.

Permission required: `user.read`

Returned data: an object containing these values:
* _number_ **nbr_users**: the number of registered users

## `connect`

Login a user.

Arguments:
* _string_ `username`: the username
* _string_ `password`: the password

Returns the logged in [user's data](#wiki-user) if the username and the password are correct.

Errors:
* **401**: bad username or password. The request is paused during a few seconds to avoid bruteforce attacks.
* **403**: user is disabled

## `disconnect`

Logout the user.

## `setAttribute`

Set a user's attribute.

> This action is deprecated.

## `setMultipleAttributes`

Update a user's attributes. To change the user's password, please use [`setPassword`](#wiki-setPassword).

> This action will be renamed to `setAttributes` in a future release and will be deprecated.

Permission required: `user.write`

Arguments:
* _object_ `data`: the new [user's data](#wiki-user), excluding the user id and the password.
* _number_ `userId`: the user id

Errors:
* **400**: bad request, e.g. updating an incorrect attribute

## `setPassword`

Update the logged in user's password. Only the logged in user password can be changed (admins cannot change other users password).

Permission required: `user.self.write`

Arguments:
* _string_ `currentPassword`: the current password.
* _string_ `newPassword`: the new password.

Errors: same as [`connect`](#wiki-connect).

## `setAuthorizations`

Set a user's permissions. All existing permissions will be removed.

Permission required: `user.manage`

Arguments:
* _array_ `authsList`: a list of permissions.
* _number_ `userId`: the user id.

## `setEnabled`

Enable/disable a user.

Permission required: `user.manage`

Arguments:
* _boolean_ `value`: true to enable the user, false to disable.
* _number_ `userId`: the user id.

## `remove`

Remove a user.

Permission required: `user.edit`

Arguments:
* _number_ `userId`: the user id.

## `create`

Creates a new user.

Permission required: `user.manage`

Arguments:
* _Object_ `data`: the new [user's data](#wiki-user), excluding the user id.
* _Array_ `authsList`: a list of [permissions](Permissions) to grant to the new user.

Returns the new [user's data](#wiki-user).

## `register`

Register a new user. The difference between this action and `create` is that this action doesn't require any permission.

Arguments:
* _Object_ `data`: the new [user's data](#wiki-user), excluding `id` and `disabled`.
* _Object_ `captchaData`: an object containing captcha data.

Returns the new [user's data](#wiki-user).

## `sendResetPasswordRequest`
## `getTokenByEmail`
## `resetPassword`

# Data models

## `user`

Public attributes:
* `id`: the user id
* `username`: the username
* `realname`: the user's real name
* `email`: the user's email
* `disabled`: true if the user is disabled

Other attributes:
* `password` (write-only): the user's password