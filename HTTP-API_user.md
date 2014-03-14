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
## `getLogged`
## `getAuthorizations`
## `getStats`
## `connect`
## `disconnect`
## `setAttribute`
## `setMultipleAttributes`
## `setPassword`
## `setAuthorizations`
## `setEnabled`
## `remove`

## `create`

Creates a new user.

Arguments:
* _Object_ `data`: the new [user's data](#wiki-user), excluding the user id.
* _Array_ `authsList`: a list of [permissions](Permissions) to grant to the new user.

Returns the new [user's data](#wiki-user).

## `register`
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