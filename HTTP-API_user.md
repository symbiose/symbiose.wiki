The module `user` manages registered users.

# Actions

## `canRegister`
## `canResetPassword`
## `getList`
## `getAttributes`
## `getAttributesByUsername`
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