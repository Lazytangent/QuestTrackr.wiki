The QuestTrackr API is organized around ReST. Our API has predicatable resource oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

<!-- Resources:
   * Users
   * Quests
   * SubQuests

   --- -->

# `PUT /api/quests/:id`

### Returns
Returns the details of a given quest after a change has been made

### AJAX
* Fetch call from front-end will update the `completedDate` property of the quest.
* Back-end will response with completed quest so that front-end can update current XP on page.

# `GET /api/quests/:category`

### Returns
Returns a collection of all the quests of a category

### AJAX
* Front-end sends category to filter quests.
* Back-end sends quests in requested category.

# `GET /api/quests/:id`

### Returns
Returns the details of a given quest

### AJAX
* Front-end sends a `next` or `prev` from a specific quest
* Back-end sends quest with that relation to the current one

<!-- # Users

Endpoints for the `Users` resource:

* Log in - `POST /api/session`
* Sign Up - `POST /api/users`
* Log Out - `DELETE /api/session`
* Retrieve Single User - `GET /api/users/:id`

---

## Log In

Logs in an existing user

**`POST /api/session`**

**Body Parameters**

| Parameter | Type | Description | Notes |
|-----------|------|-------------|-------|
|`credential`|`string`|`username` of the user logging in |required|
|`password`|`string`|`password` of the user logging in|required|

**Returns**

Returns a `current user object` if successful on the create a quest page and sets an HTTP-only auth cookie, and returns an error otherwise.

---

## Sign Up

Creates a new user

**`POST /api/users`**

**Body Parameters**

| Parameter | Type | Description | Notes |
|-----------|------|-------------|-------|
|`username`|`string`|Desired `username` of the new user|required|
|`email`|`string`|Desired `email` of the new user|optional|
|`password`|`string`|Desired `password` of the new user|required|
|`confirmPassoword`|`string`|Repeated `password` of the new user|required, same as `password`|

**Returns**

Returns a `current user object` if successful on the create a quest page and sets an HTTP-only auth cookie, and returns an error otherwise.

---

## Log Out

Logs out the current user, **requires authentication with a cookie**

**`DELETE /api/session`**

**Returns**

Returns a `success message` and removes the HTTP-only auth cookie if successful, and returns an error otherwise.

---

## Retrieve Single User

**`GET /api/users/:id`**

**Path Parameters**

| Parameter | Type | Description | Notes |
|-----------|------|-------------|-------|
|`id`|`ID`|`id ` of the user|required|

**Returns**

Returns a `user object` if successful, and returns an error otherwise.
<!--this is how a user sees all their quests and the profile of other users-->

---


<!-- # Categories

Endpoints for the `Quests` resource:

* Retrieve All Quests - `GET /api/quests`
* Retrieve a Single Quest - `GET /api/quests/:id`
* Create a Quest - `POST /api/quests`
* Edit a Quest - `PUT /api/quests/:id`
* Delete a Quest - `DELETE /api/quests/:id`

---

## Retrieve All Quests

Retrieves all the quests

**`GET /api/quests`**

**Query Parameters**

Filters
| Parameter | Type | Description | Notes |
|-----------|------|-------------|-------|
|
 -->
