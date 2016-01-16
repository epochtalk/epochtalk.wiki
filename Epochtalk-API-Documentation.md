# epochtalk v0.4.0

Overview of Epochtalk API

- [Auth](#auth)
  - [Recover Account](#recover-account)
  - [Reset Account Password](#reset-account-password)
  - [Validate Account Reset Token](#validate-account-reset-token)
  - [Authenticate User](#authenticate-user)
  - [Confirm Account](#confirm-account)
  - [Email Availability](#email-availability)
  - [Login](#login)
  - [Logout](#logout)
  - [Register (w/o account verification)](#register-wo-account-verification)
  - [Register (w/ account verification)](#register-w-account-verification)
  - [Username Availability](#username-availability)

- [Boards](#boards)
  - [All Boards](#all-boards)
  - [Create](#create)
  - [Delete](#delete)
  - [Find](#find)
  - [Move Boards](#move-boards)
  - [Update](#update)

- [Breadcrumbs](#breadcrumbs)
  - [Find](#find)

- [Categories](#categories)
  - [All Categories (Includes Private)](#all-categories-includes-private)
  - [All Categories (Filters Private)](#all-categories-filters-private)
  - [Update Categories](#update-categories)

- [Conversations](#conversations)
  - [Create](#create)
  - [Delete](#delete)
  - [Messages in Conversation](#messages-in-conversation)

- [Messages](#messages)
  - [Create](#create)
  - [Delete](#delete)
  - [Get ID for username](#get-id-for-username)
  - [Get Recent Messages](#get-recent-messages)

- [Moderators](#moderators)
  - [Add Moderator](#add-moderator)
  - [Remove Moderator](#remove-moderator)

- [Posts](#posts)
  - [Create](#create)
  - [Delete](#delete)
  - [Find](#find)
  - [Page By Thread](#page-by-thread)
  - [Page By User](#page-by-user)
  - [Purge](#purge)
  - [Undelete](#undelete)
  - [Update](#update)

- [Reports](#reports)
  - [Create Message Report](#create-message-report)
  - [(Admin) Create Message Report Note](#admin-create-message-report-note)
  - [Create Post Report](#create-post-report)
  - [(Admin) Create Post Report Note](#admin-create-post-report-note)
  - [Create User Report](#create-user-report)
  - [(Admin) Create User Report Note](#admin-create-user-report-note)
  - [(Admin) Page Message Report](#admin-page-message-report)
  - [(Admin) Page Message Report Notes](#admin-page-message-report-notes)
  - [(Admin) Page Post Report](#admin-page-post-report)
  - [(Admin) Page Post Report Notes](#admin-page-post-report-notes)
  - [(Admin) Page User Report](#admin-page-user-report)
  - [(Admin) Page User Report Notes](#admin-page-user-report-notes)
  - [(Admin) Update Message Report](#admin-update-message-report)
  - [(Admin) Update Message Report Note](#admin-update-message-report-note)
  - [(Admin) Update Post Report](#admin-update-post-report)
  - [(Admin) Update Post Report Note](#admin-update-post-report-note)
  - [(Admin) Update User Report](#admin-update-user-report)
  - [(Admin) Update User Report Note](#admin-update-user-report-note)

- [Roles](#roles)
  - [Add Roles](#add-roles)
  - [All Roles](#all-roles)
  - [Page Users with Role](#page-users-with-role)
  - [Remove Roles](#remove-roles)
  - [Reprioritize Roles](#reprioritize-roles)
  - [Add Roles](#add-roles)

- [Settings](#settings)
  - [(Admin) Add IP Rule to Blacklist](#admin-add-ip-rule-to-blacklist)
  - [(Admin) Delete existing IP Rule from Blacklist](#admin-delete-existing-ip-rule-from-blacklist)
  - [(Admin) Find](#admin-find)
  - [(Admin) Get Blacklist](#admin-get-blacklist)
  - [(Admin) Get Theme](#admin-get-theme)
  - [(Admin) Preview Theme](#admin-preview-theme)
  - [(Admin) Reset Theme](#admin-reset-theme)
  - [(Admin) Set Theme](#admin-set-theme)
  - [(Admin) Update existing IP Rule in Blacklist](#admin-update-existing-ip-rule-in-blacklist)
  - [(Admin) Update](#admin-update)

- [Threads](#threads)
  - [Create Poll](#create-poll)
  - [Create](#create)
  - [Edit Poll](#edit-poll)
  - [Find](#find)
  - [Lock Poll](#lock-poll)
  - [Lock](#lock)
  - [Move](#move)
  - [Page By Board](#page-by-board)
  - [Purge](#purge)
  - [Page Recently Posted In Threads](#page-recently-posted-in-threads)
  - [Remove Vote](#remove-vote)
  - [Sticky](#sticky)
  - [Title](#title)
  - [Vote](#vote)

- [Users](#users)
  - [(Admin) Add Roles](#admin-add-roles)
  - [(Admin) Ban](#admin-ban)
  - [(Admin) Count Users](#admin-count-users)
  - [Deactivate](#deactivate)
  - [Delete](#delete)
  - [Find](#find)
  - [(Admin) Find](#admin-find)
  - [(Admin) Page Users](#admin-page-users)
  - [Reactivate](#reactivate)
  - [(Admin) Remove Roles](#admin-remove-roles)
  - [(Admin) Search Usernames](#admin-search-usernames)
  - [(Admin) Unban](#admin-unban)
  - [Update](#update)
  - [(Admin) Update](#admin-update)

- [Watchlist](#watchlist)
  - [Edit Watchlist](#edit-watchlist)
  - [Page Watchlist Threads](#page-watchlist-threads)
  - [Page Watchlist Boards](#page-watchlist-boards)
  - [Page Watchlist Unread](#page-watchlist-unread)
  - [Unwatch Board](#unwatch-board)
  - [Unwatch Thread](#unwatch-thread)
  - [Watch Board](#watch-board)
  - [Watch Thread](#watch-thread)



# Auth

## Recover Account

<p>Used to recover an account by username or email. Sends an email with a URL to visit to reset the user's account password.</p>

```  GET ``` ``` /recover/:query ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| query      | <p>string</p>      |  <p>The email or username to attempt to recover</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| success      | <p>boolean</p>      |  <p>true if recovery email is sent</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>The username or email is not found</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the user account's reset token information</p>               |
## Reset Account Password

<p>Used to reset an account password after recovering an account.</p>

```  POST ``` ``` /reset ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username of the user whose password is being reset</p>               |
| password      | <p>string</p>      |  <p>The new account password</p>               |
| query      | <p>string</p>      |  <p>The new account password confirmation</p>               |
| token      | <p>string</p>      |  <p>The token for resetting the account password</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| message      | <p>string</p>      |  <p>Password Successfully Reset</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>The user account could not be found or the reset token is invalid</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the user account's reset token information</p>               |
## Validate Account Reset Token

<p>Used to check the validity of the reset token. Verifys that the reset token is for the correct user and that it is not expired.</p>

```  GET ``` ``` /reset/:username/:token/validate ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username of the user whose reset token is to be checked</p>               |
| token      | <p>string</p>      |  <p>The token for resetting the account password</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| token_valid      | <p>boolean</p>      |  <p>true if the token is valid false if it is not</p>               |
| token_expired      | <p>boolean</p>      |  <p>true if token is expired false if not. Undefined if token is invalid</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>The user account could not be found</p>               |
## Authenticate User

<p>Used to check the logged in user's authentication.</p>

```  GET ``` ``` /authenticate ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>User's unique id</p>               |
| username      | <p>string</p>      |  <p>User's username</p>               |
| avatar      | <p>string</p>      |  <p>User's avatar url</p>               |
| roles      | <p>array</p>      |  <p>Array of user's roles</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>returned when user is not authenticated</p>               |
## Confirm Account

<p>Used to confirm a newly registered account when account verification is enabled in the admin panel.</p>

```  POST ``` ``` /confirm ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>User's unique username.</p>               |
| token      | <p>string</p>      |  <p>User's confirmation token.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| token      | <p>string</p>      |  <p>User's authentication token</p>               |
| id      | <p>string</p>      |  <p>User's unique id</p>               |
| avatar      | <p>string</p>      |  <p>User's avatar url</p>               |
| roles      | <p>array</p>      |  <p>Array of user's roles</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Account was not found or confirmation token doesn't match</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue looking up the user in the db</p>               |
## Email Availability

<p>Used to check if an email is available when registering a new account.</p>

```  GET ``` ``` /register/email/:email ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| email      | <p>string</p>      |  <p>The email to check</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| found      | <p>boolean</p>      |  <p>true if email exists false if not</p>               |
## Login

<p>Used to log a user into their account.</p>

```  POST ``` ``` /login ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>User's unique username</p>               |
| password      | <p>string</p>      |  <p>User's password</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| token      | <p>string</p>      |  <p>User's authentication token</p>               |
| username      | <p>string</p>      |  <p>User's unique username</p>               |
| userId      | <p>string</p>      |  <p>User's unique id</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Invalid credentials were provided or the account hasn't been confirmed</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue looking up the user in the db</p>               |
## Logout

<p>Used to log a user out of their account.</p>

```  DELETE ``` ``` /logout ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| success      | <p>boolean</p>      |  <p>true if user is successfully logged out</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>No user is currently logged in</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue deleteing user's web token</p>               |
## Register (w/o account verification)

<p>Used to register a new account with account verification disabled in admin settings.</p>

```  POST ``` ``` /register ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>User's unique username.</p>               |
| email      | <p>string</p>      |  <p>User's email address.</p>               |
| password      | <p>string</p>      |  <p>User's password</p>               |
| confirmation      | <p>string</p>      |  <p>User's confirmed password</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| token      | <p>string</p>      |  <p>User's authentication token</p>               |
| id      | <p>string</p>      |  <p>User's unique id</p>               |
| avatar      | <p>string</p>      |  <p>User's avatar url</p>               |
| roles      | <p>array</p>      |  <p>Array of user's roles</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>There was an error creating the user</p>               |
## Register (w/ account verification)

<p>Used to register a new account with account verification enabled in admin settings. This will send an email to the user with the account verification link.</p>

```  POST ``` ``` /register ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>User's unique username.</p>               |
| email      | <p>string</p>      |  <p>User's email address.</p>               |
| password      | <p>string</p>      |  <p>User's password</p>               |
| confirmation      | <p>string</p>      |  <p>User's confirmed password</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| message      | <p>string</p>      |  <p>Account creation success message</p>               |
| username      | <p>string</p>      |  <p>Created user's username</p>               |
| confirm_token      | <p>string</p>      |  <p>Created user's account confirmation token</p>               |
| confirm_url      | <p>string</p>      |  <p>URL to visit to confirm user's account</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>There was an error creating the user</p>               |
## Username Availability

<p>Used to check if a username is available when registering a new account.</p>

```  GET ``` ``` /register/username/:username ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username to check</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| found      | <p>boolean</p>      |  <p>true if username exists false if not</p>               |
# Boards

## All Boards

<p>Used to find all boards.</p>

```  GET ``` ``` /admin/boards ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| boards      | <p>array</p>      |  <p>Array containing all of the forums boards</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue finding all boards</p>               |
## Create

<p>Used to create a new board</p>

```  POST ``` ``` /boards ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| name      | <p>string</p>      |  <p>The name of the board to be created</p>               |
| description      | <p>string</p>      |  <p>The description text for the board</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The board's unique id</p>               |
| name      | <p>string</p>      |  <p>The board's name</p>               |
| description      | <p>string</p>      |  <p>The boards description</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the board</p>               |
## Delete

<p>Used to delete an existing board from the forum.</p>

```  DELETE ``` ``` /boards/:id ```


Permissions: Super Administrator, Administrator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the board being deleted</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The board's unique id</p>               |
| name      | <p>string</p>      |  <p>The board's name</p>               |
| description      | <p>string</p>      |  <p>The boards description</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue deleting the board</p>               |
## Find

<p>Used to find a board.</p>

```  POST ``` ``` /boards/:id ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the board to lookup</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| thread_count      | <p>number</p>      |  <p>Number of threads this board contains</p>               |
| post_count      | <p>number</p>      |  <p>Number of posts this board contains</p>               |
| moderators      | <p>array</p>      |  <p>Moderators of this board</p>               |
| id      | <p>string</p>      |  <p>The board's unique id</p>               |
| name      | <p>string</p>      |  <p>The board's name</p>               |
| description      | <p>string</p>      |  <p>The boards description</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue finding the board</p>               |
## Move Boards

<p>Used to find all possible boards to move a thread to.</p>

```  GET ``` ``` /admin/boards/move ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| boards      | <p>array</p>      |  <p>Array containing all of the forums boards</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue finding all boards</p>               |
## Update

<p>Used to update an existing boards information.</p>

```  POST ``` ``` /boards/:id ```


Permissions: Super Administrator, Administrator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the board being updated</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| name      | <p>string</p>      |  <p>The name of the board to be created</p>               |
| description      | <p>string</p>      |  <p>The description text for the board</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The board's unique id</p>               |
| name      | <p>string</p>      |  <p>The board's name</p>               |
| description      | <p>string</p>      |  <p>The boards description</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue updating the board</p>               |
# Breadcrumbs

## Find

<p>Used to get the breadcrumbs from board, thread, category or post id</p>

```  GET ``` ``` /breadcrumbs ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the board, thread, category or post to retrieve breadcrumbs for</p>               |
| type      | <p>string</p>      |  <p>The type of the id being provided (board, category, thread, or post)</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| breadcrumbs      | <p>array</p>      |  <p>Array containing breadcrumb objects</p>               |

### Breadcrumb Object

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| label      | <p>string</p>      |  <p>Label for the breadcrumb link</p>               |
| state      | <p>string</p>      |  <p>State for backing the label</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the breadcrumbs</p>               |
# Categories

## All Categories (Includes Private)

<p>Used to retrieve all boards within their respective categories not filtering private boards.</p>

```  GET ``` ``` /admin/categories ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| categories      | <p>array</p>      |  <p>Array containing all of the forums boards in their respective categories</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving categories</p>               |
## All Categories (Filters Private)

<p>Used to retrieve all boards within their respective categories.</p>

```  GET ``` ``` /boards ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of threads to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| containing      | <p>object</p>      |  <p>boards: [categories Array containing all of the forums boards in their respective categories], threads: [recent threads Array]</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving categories</p>               |
## Update Categories

<p>Used to update boards within their categories.</p>

```  POST ``` ``` /boards/categories ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| boardMapping      | <p>object[]</p>      |  <p>Array containing mapping of boards and categories</p>               |
| boardMapping.id      | <p>string</p>      |  <p>The id of the category or board</p>               |
| boardMapping.name      | <p>string</p>      |  <p>The name of the category or board</p>               |
| boardMapping.type      | <p>string</p>      |  <p>The type of the mapping object</p>               |
| boardMapping.view_order      | <p>number</p>      |  <p>The view order of the board or category</p>               |
| boardMapping.category_id      | <p>string</p>      | **optional** <p>If type is &quot;board&quot; the id of the category the board belongs to</p>               |
| boardMapping.parent_id      | <p>string</p>      | **optional** <p>If type is &quot;board&quot; and the board is a child board, the id of the parent board</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| operations      | <p>array</p>      |  <p>Array containing all of the operations performed while updating categories</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue updating categories/boards</p>               |
# Conversations

## Create

<p>Used to create a new conversation.</p>

```  POST ``` ``` /conversations ```


Permissions: User






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the conversation</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the conversation</p>               |
## Delete

<p>Used to delete a conversation.</p>

```  DELETE ``` ``` /conversations/:id ```


Permissions: Admin





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The Id of the conversation to delete</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the conversation</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 400

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Conversation Already Deleted</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue deleting the conversation</p>               |
## Messages in Conversation

<p>Used to get messages for this conversation.</p>

```  GET ``` ``` /conversations ```


Permissions: User






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the conversation</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue getting messages for this conversation</p>               |
# Messages

## Create

<p>Used to create a new message.</p>

```  POST ``` ``` /messages ```


Permissions: User






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the message</p>               |
| conversation_id      | <p>string</p>      |  <p>The unique id of the conversation this message belongs to</p>               |
| sender_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| receiver_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| copied_ids      | <p>array</p>      |  <p>The unique id of the users that were copied on this message</p>               |
| body      | <p>string</p>      |  <p>The contents of this message</p>               |
| viewed      | <p>boolean</p>      |  <p>The flag showing if the receiver viewed this message</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the message</p>               |
## Delete

<p>Used to delete a message.</p>

```  DELETE ``` ``` /messages/:id ```


Permissions: User (Message's Author) or Admin





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The Id of the message to delete</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the message</p>               |
| conversation_id      | <p>string</p>      |  <p>The unique id of the conversation this message belongs to</p>               |
| sender_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| receiver_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| copied_ids      | <p>array</p>      |  <p>The unique id of the users that were copied on this message</p>               |
| body      | <p>string</p>      |  <p>The contents of this message</p>               |
| viewed      | <p>boolean</p>      |  <p>The flag showing if the receiver viewed this message</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 400

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Message Already Deleted</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue deleting the message</p>               |
## Get ID for username

<p>Get the id for the given username</p>

```  GET ``` ``` /messages/users/{username} ```


Permissions: User






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the message</p>               |
| conversation_id      | <p>string</p>      |  <p>The unique id of the conversation this message belongs to</p>               |
| sender_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| receiver_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| copied_ids      | <p>array</p>      |  <p>The unique id of the users that were copied on this message</p>               |
| body      | <p>string</p>      |  <p>The contents of this message</p>               |
| viewed      | <p>boolean</p>      |  <p>The flag showing if the receiver viewed this message</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue getting the messages</p>               |
## Get Recent Messages

<p>Get the latest messages for this user.</p>

```  GET ``` ``` /messages ```


Permissions: User






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the message</p>               |
| conversation_id      | <p>string</p>      |  <p>The unique id of the conversation this message belongs to</p>               |
| sender_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| receiver_id      | <p>string</p>      |  <p>The unique id of the user that sent this message</p>               |
| copied_ids      | <p>array</p>      |  <p>The unique id of the users that were copied on this message</p>               |
| body      | <p>string</p>      |  <p>The contents of this message</p>               |
| viewed      | <p>boolean</p>      |  <p>The flag showing if the receiver viewed this message</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the conversation was created</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue getting the messages</p>               |
# Moderators

## Add Moderator

<p>Add a moderator to a board.</p>

```  POST ``` ``` /admin/moderators ```


Permissions: Super Administrator, Administrator,





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The id of the user to add as a moderator.</p>               |
| board_id      | <p>string</p>      |  <p>The id of the board to add the moderator to.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| STATUS      | <p>object</p>      |  <p>200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue adding the moderator.</p>               |
## Remove Moderator

<p>Remove a moderator from a board.</p>

```  POST ``` ``` /admin/moderators/remove ```


Permissions: Super Administrator, Administrator,





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The id of the user to remove from being a moderator.</p>               |
| board_id      | <p>string</p>      |  <p>The id of the board to remove the moderator from.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| STATUS      | <p>object</p>      |  <p>200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue removing the moderator.</p>               |
# Posts

## Create

<p>Used to create a new post.</p>

```  POST ``` ``` /posts ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the post</p>               |
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the post</p>               |
## Delete

<p>Used to delete a post.</p>

```  DELETE ``` ``` /posts/:id ```


Permissions: User (Post's Author) or Admin





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The Id of the post to delete</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the post</p>               |
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was imported</p>               |


### Error 400

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Post Already Deleted</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue deleting the post</p>               |
## Find

<p>Used to find a post.</p>

```  GET ``` ``` /posts/:id ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post to retrieve</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the post</p>               |
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue finding the post</p>               |
## Page By Thread

<p>Used to page through posts by thread.</p>

```  GET ``` ``` /posts ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| thread_id      | <p>string</p>      |  <p>Id of the thread to retrieve posts from</p>               |
| page      | <p>number</p>      |  <p>Specific page of posts to retrieve. Do not use with start.</p>               |
| limit      | <p>mixed</p>      |  <p>Number of posts to retrieve per page.</p>               |
| start      | <p>number</p>      |  <p>Specific post within the thread. Do not use with page.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| posts      | <p>array</p>      |  <p>Object containing posts for particular page, the thread these Posts belong to, and the calculated page and limit constraints.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue finding the posts for thread</p>               |
## Page By User

<p>Used to page through posts made by a particular user</p>

```  GET ``` ``` /posts/user/:username ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username of the user's whose posts to page through</p>               |

### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>Which page of the user's posts to retrieve</p>               |
| limit      | <p>number</p>      |  <p>How many posts to return per page</p>               |
| field      | <p>string</p>      |  <p>The field to sort the posts by</p>               |
| desc      | <p>boolean</p>      |  <p>True to sort descending, false to sort ascending</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| posts      | <p>array</p>      |  <p>Array containing posts for a particular user</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue finding posts for the user</p>               |
## Purge

<p>Used to purge a post.</p>

```  DELETE ``` ``` /posts/:id/purge ```


Permissions: Admin





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The Id of the post to purge</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the post</p>               |
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue purging the post</p>               |
## Undelete

<p>Used to undo a deleted post.</p>

```  POST ``` ``` /posts/:id ```


Permissions: User (Post's Author) or Admin





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The Id of the post to undo deletion on</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the post</p>               |
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was imported</p>               |


### Error 400

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Post Not Deleted</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue undeleting the post</p>               |
## Update

<p>Used to update a post.</p>

```  POST ``` ``` /posts/:id ```


Permissions: User (Post's Author) or Admin





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post being updated</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post</p>               |
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the post belongs to</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the post</p>               |
| title      | <p>string</p>      |  <p>The title of the post</p>               |
| body      | <p>string</p>      |  <p>The post's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The post's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the post was imported</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue updating the post</p>               |
# Reports

## Create Message Report

<p>Used to report a private message for moderators/administrators to review.</p>

```  POST ``` ``` /reports/messages ```


Permissions: Users





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending private message</p>               |
| offender_message_id      | <p>string</p>      |  <p>The unique id of the private message being reported</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the private message report which was created</p>               |
| status      | <p>string</p>      |  <p>The status of the report</p>               |
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending message</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user reviewing the report</p>               |
| offender_message_id      | <p>string</p>      |  <p>The unique id of the private message being reported</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the private message report was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the private message report was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the private message report</p>               |
## (Admin) Create Message Report Note

<p>Used to leave a note on message moderation reports.</p>

```  POST ``` ``` /admin/reports/messagenotes ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| report_id      | <p>string</p>      |  <p>The id of the message report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the message leaving the message report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the message report</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id for the message report note</p>               |
| report_id      | <p>string</p>      |  <p>The id of the message report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the message report note</p>               |
| username      | <p>string</p>      |  <p>The username of the user who left the message report note</p>               |
| avatar      | <p>string</p>      |  <p>The url to the avatar of the user who left the message report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the message report</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report note was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error creating the message report note</p>               |
## Create Post Report

<p>Used to report a post for moderators/administrators to review.</p>

```  POST ``` ``` /reports/users ```


Permissions: Users





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending post</p>               |
| offender_post_id      | <p>string</p>      |  <p>The unique id of the post being reported</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post report which was created</p>               |
| status      | <p>string</p>      |  <p>The status of the report</p>               |
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending post</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user reviewing the report</p>               |
| offender_post_id      | <p>string</p>      |  <p>The unique id of the post being reported</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the post report</p>               |
## (Admin) Create Post Report Note

<p>Used to leave a note on post moderation reports.</p>

```  POST ``` ``` /admin/reports/postnotes ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| report_id      | <p>string</p>      |  <p>The id of the post report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the post leaving the post report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the post report</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id for the post report note</p>               |
| report_id      | <p>string</p>      |  <p>The id of the post report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the post report note</p>               |
| username      | <p>string</p>      |  <p>The username of the user who left the post report note</p>               |
| avatar      | <p>string</p>      |  <p>The url to the avatar of the user who left the post report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the post report</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report note was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error creating the post report note</p>               |
## Create User Report

<p>Used to report a user for moderators/administrators to review.</p>

```  POST ``` ``` /reports/users ```


Permissions: Users





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending user</p>               |
| offender_user_id      | <p>string</p>      |  <p>The unique id of the user being reported</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the user report which was created</p>               |
| status      | <p>string</p>      |  <p>The status of the report</p>               |
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending user</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user reviewing the report</p>               |
| offender_user_id      | <p>string</p>      |  <p>The unique id of the user being reported</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the user report</p>               |
## (Admin) Create User Report Note

<p>Used to leave a note on user moderation reports.</p>

```  POST ``` ``` /admin/reports/usernotes ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| report_id      | <p>string</p>      |  <p>The id of the user report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the user report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the user report</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id for the user report note</p>               |
| report_id      | <p>string</p>      |  <p>The id of the user report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the user report note</p>               |
| username      | <p>string</p>      |  <p>The username of the user who left the user report note</p>               |
| avatar      | <p>string</p>      |  <p>The url to the avatar of the user who left the user report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the user report</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report note was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error creating the user report note</p>               |
## (Admin) Page Message Report

<p>Used to page through message moderation reports.</p>

```  GET ``` ``` /admin/reports/messages ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of message reports to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of message reports to retrieve per page</p>               |
| filter      | <p>string</p>      |  <p>Used to filter reports by their status</p>               |
| field      | <p>string</p>      |  <p>Indicates which column to sort by, used for table sorting</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |
| search      | <p>string</p>      | **optional** <p>String used to search for a report by username</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| messageReports      | <p>object</p>      |  <p>An object containing message reports and page data</p>               |
| messageReports.count      | <p>number</p>      |  <p>The total number of reports</p>               |
| messageReports.limit      | <p>number</p>      |  <p>The number of reports to bring back per page</p>               |
| messageReports.page      | <p>number</p>      |  <p>The current page of reports brought back</p>               |
| messageReports.page_count      | <p>number</p>      |  <p>The total number of pages</p>               |
| messageReports.filter      | <p>string</p>      |  <p>Indicates the status type of the report being brought back</p>               |
| messageReports.field      | <p>string</p>      |  <p>Indicates the field the reports are sorted by</p>               |
| messageReports.search      | <p>string</p>      |  <p>Indicates the search string</p>               |
| messageReports.desc      | <p>boolean</p>      |  <p>Boolean indicating if the results are in descending order</p>               |
| messageReports.data      | <p>object[]</p>      |  <p>An array of message reports. Sort order varies depending on the query parameters passed in.</p>               |
| messageReports.data.id      | <p>string</p>      |  <p>The unique id of the message report</p>               |
| messageReports.data.status      | <p>string</p>      |  <p>The status of the message report</p>               |
| messageReports.data.reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user who reviewed the message report</p>               |
| messageReports.data.offender_ban_expiration      | <p>timestamp</p>      |  <p>If the user is banned, the expiration of their ban</p>               |
| messageReports.data.offender_message_id      | <p>string</p>      |  <p>The unique id of the offending message</p>               |
| messageReports.data.offender_message      | <p>string</p>      |  <p>The body of the offending message</p>               |
| messageReports.data.offender_created_at      | <p>timestamp</p>      |  <p>Timestamp of the offending message was created</p>               |
| messageReports.data.offender_author_created_at      | <p>timestamp</p>      |  <p>Timestamp of the offending message's author created date</p>               |
| messageReports.data.offender_author_username      | <p>string</p>      |  <p>The username of the offending message's author</p>               |
| messageReports.data.offender_author_email      | <p>string</p>      |  <p>The email of the user who created the offending message</p>               |
| messageReports.data.offender_author_id      | <p>string</p>      |  <p>The unique id of the offending message's author</p>               |
| messageReports.data.reporter_reason      | <p>string</p>      |  <p>The reason for the report</p>               |
| messageReports.data.reporter_user_id      | <p>string</p>      |  <p>The unique id of the reporting user</p>               |
| messageReports.data.reporter_username      | <p>string</p>      |  <p>The username of the reporting user</p>               |
| messageReports.data.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report was created</p>               |
| messageReports.data.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the message reports</p>               |
## (Admin) Page Message Report Notes

<p>Used to page through message moderation report notes.</p>

```  GET ``` ``` /admin/reports/messagenotes/:messageReportId ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| messageReportId      | <p>string</p>      |  <p>The unique id of the message report to retrieve notes for</p>               |

### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of message report notes to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of message report notes to retrieve per page</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| messageReportNotes      | <p>object</p>      |  <p>An object containing message report notes and page data</p>               |
| messageReportNotes.count      | <p>number</p>      |  <p>The total number of report notes</p>               |
| messageReportNotes.limit      | <p>number</p>      |  <p>The number of report notes to bring back per page</p>               |
| messageReportNotes.page      | <p>number</p>      |  <p>The current page of report notes brought back</p>               |
| messageReportNotes.page_count      | <p>number</p>      |  <p>The total number of pages</p>               |
| messageReportNotes.desc      | <p>boolean</p>      |  <p>Boolean indicating if the results are in descending order</p>               |
| messageReportNotes.data      | <p>object[]</p>      |  <p>An array of message report note objects.</p>               |
| messageReportNotes.data.id      | <p>string</p>      |  <p>The unique id of the message report note</p>               |
| messageReportNotes.data.report_id      | <p>string</p>      |  <p>The unique id of the message report this note is for</p>               |
| messageReportNotes.data.user_id      | <p>string</p>      |  <p>The unique id of the user who left the note</p>               |
| messageReportNotes.data.avatar      | <p>string</p>      |  <p>The URL to the avatar of the user who left the note</p>               |
| messageReportNotes.data.note      | <p>string</p>      |  <p>The note message that was left on the report</p>               |
| messageReportNotes.data.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was created</p>               |
| messageReportNotes.data.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the message report notes</p>               |
## (Admin) Page Post Report

<p>Used to page through post moderation reports.</p>

```  GET ``` ``` /admin/reports/posts ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of post reports to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of post reports to retrieve per page</p>               |
| filter      | <p>string</p>      |  <p>Used to filter reports by their status</p>               |
| field      | <p>string</p>      |  <p>Indicates which column to sort by, used for table sorting</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |
| search      | <p>string</p>      | **optional** <p>String used to search for a report by username</p>               |
| mod_id      | <p>string</p>      | **optional** <p>If moderators user id is passed in, only returns reports made in boards this user moderates</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| postReports      | <p>object</p>      |  <p>An object containing post reports and page data</p>               |
| postReports.count      | <p>number</p>      |  <p>The total number of reports</p>               |
| postReports.limit      | <p>number</p>      |  <p>The number of reports to bring back per page</p>               |
| postReports.page      | <p>number</p>      |  <p>The current page of reports brought back</p>               |
| postReports.page_count      | <p>number</p>      |  <p>The total number of pages</p>               |
| postReports.filter      | <p>string</p>      |  <p>Indicates the status type of the report being brought back</p>               |
| postReports.field      | <p>string</p>      |  <p>Indicates the field the reports are sorted by</p>               |
| postReports.search      | <p>string</p>      |  <p>Indicates the search string</p>               |
| postReports.desc      | <p>boolean</p>      |  <p>Boolean indicating if the results are in descending order</p>               |
| postReports.data      | <p>object[]</p>      |  <p>An array of post reports. Sort order varies depending on the query parameters passed in.</p>               |
| postReports.data.id      | <p>string</p>      |  <p>The unique id of the post report</p>               |
| postReports.data.status      | <p>string</p>      |  <p>The status of the post report</p>               |
| postReports.data.reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user who reviewed the post report</p>               |
| postReports.data.offender_ban_expiration      | <p>timestamp</p>      |  <p>If the user is banned, the expiration of their ban</p>               |
| postReports.data.offender_post_id      | <p>string</p>      |  <p>The unique id of the offending post</p>               |
| postReports.data.offender_thread_id      | <p>string</p>      |  <p>The unique id of the offending post's thread</p>               |
| postReports.data.offender_title      | <p>string</p>      |  <p>The title of the offending post</p>               |
| postReports.data.offender_created_at      | <p>timestamp</p>      |  <p>Timestamp of the offending post was created</p>               |
| postReports.data.offender_author_created_at      | <p>timestamp</p>      |  <p>Timestamp of the offending post's author created date</p>               |
| postReports.data.offender_author_username      | <p>string</p>      |  <p>The username of the offending post's author</p>               |
| postReports.data.offender_author_email      | <p>string</p>      |  <p>The email of the user who created the offending post</p>               |
| postReports.data.offender_author_id      | <p>string</p>      |  <p>The unique id of the offending post's author</p>               |
| postReports.data.reporter_reason      | <p>string</p>      |  <p>The reason for the report</p>               |
| postReports.data.reporter_user_id      | <p>string</p>      |  <p>The unique id of the reporting user</p>               |
| postReports.data.reporter_username      | <p>string</p>      |  <p>The username of the reporting user</p>               |
| postReports.data.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was created</p>               |
| postReports.data.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the post reports</p>               |
## (Admin) Page Post Report Notes

<p>Used to page through post moderation report notes.</p>

```  GET ``` ``` /admin/reports/postnotes/:postReportId ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| postReportId      | <p>string</p>      |  <p>The unique id of the post report to retrieve notes for</p>               |

### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of post report notes to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of post report notes to retrieve per page</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| postReportNotes      | <p>object</p>      |  <p>An object containing post report notes and page data</p>               |
| postReportNotes.count      | <p>number</p>      |  <p>The total number of report notes</p>               |
| postReportNotes.limit      | <p>number</p>      |  <p>The number of report notes to bring back per page</p>               |
| postReportNotes.page      | <p>number</p>      |  <p>The current page of report notes brought back</p>               |
| postReportNotes.page_count      | <p>number</p>      |  <p>The total number of pages</p>               |
| postReportNotes.desc      | <p>boolean</p>      |  <p>Boolean indicating if the results are in descending order</p>               |
| postReportNotes.data      | <p>object[]</p>      |  <p>An array of post report note objects</p>               |
| postReportNotes.data.id      | <p>string</p>      |  <p>The unique id of the post report note</p>               |
| postReportNotes.data.report_id      | <p>string</p>      |  <p>The unique id of the post report this note is for</p>               |
| postReportNotes.data.user_id      | <p>string</p>      |  <p>The unique id of the user who left the note</p>               |
| postReportNotes.data.avatar      | <p>string</p>      |  <p>The URL to the avatar of the user who left the note</p>               |
| postReportNotes.data.note      | <p>string</p>      |  <p>The note message that was left on the report</p>               |
| postReportNotes.data.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was created</p>               |
| postReportNotes.data.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the post report notes</p>               |
## (Admin) Page User Report

<p>Used to page through user moderation reports.</p>

```  GET ``` ``` /admin/reports/users ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of user reports to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of user reports to retrieve per page</p>               |
| filter      | <p>string</p>      |  <p>Used to filter reports by their status</p>               |
| field      | <p>string</p>      |  <p>Indicates which column to sort by, used for table sorting</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |
| search      | <p>string</p>      | **optional** <p>String used to search for a report by username</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userReports      | <p>object</p>      |  <p>An object containing user reports and page data</p>               |
| userReports.count      | <p>number</p>      |  <p>The total number of reports</p>               |
| userReports.limit      | <p>number</p>      |  <p>The number of reports to bring back per page</p>               |
| userReports.page      | <p>number</p>      |  <p>The current page of reports brought back</p>               |
| userReports.page_count      | <p>number</p>      |  <p>The total number of pages</p>               |
| userReports.filter      | <p>string</p>      |  <p>Indicates the status type of the report being brought back</p>               |
| userReports.field      | <p>string</p>      |  <p>Indicates the field the reports are sorted by</p>               |
| userReports.search      | <p>string</p>      |  <p>Indicates the search string</p>               |
| userReports.desc      | <p>boolean</p>      |  <p>Boolean indicating if the results are in descending order</p>               |
| userReports.data      | <p>object[]</p>      |  <p>An array of user reports. Sort order varies depending on the query parameters passed in.</p>               |
| userReports.data.id      | <p>string</p>      |  <p>The unique id of the user report</p>               |
| userReports.data.status      | <p>string</p>      |  <p>The status of the user report</p>               |
| userReports.data.reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user who reviewed the user report</p>               |
| userReports.data.offender_ban_expiration      | <p>timestamp</p>      |  <p>If the user is banned, the expiration of their ban</p>               |
| userReports.data.offender_created_at      | <p>timestamp</p>      |  <p>When the offending user created their account</p>               |
| userReports.data.offender_email      | <p>string</p>      |  <p>The email of the offending user</p>               |
| userReports.data.offender_user_id      | <p>string</p>      |  <p>The unique id of the offending user</p>               |
| userReports.data.offender_username      | <p>string</p>      |  <p>The username of the offending user</p>               |
| userReports.data.reporter_reason      | <p>string</p>      |  <p>The reason for the report</p>               |
| userReports.data.reporter_user_id      | <p>string</p>      |  <p>The unique id of the reporting user</p>               |
| userReports.data.reporter_username      | <p>string</p>      |  <p>The username of the reporting user</p>               |
| userReports.data.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was created</p>               |
| userReports.data.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the user reports</p>               |
## (Admin) Page User Report Notes

<p>Used to page through user moderation report notes.</p>

```  GET ``` ``` /admin/reports/usernotes/:userReportId ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userReportId      | <p>string</p>      |  <p>The unique id of the user report to retrieve notes for</p>               |

### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of user report notes to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of user report notes to retrieve per page</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userReportNotes      | <p>object</p>      |  <p>An object containing user report notes and page data</p>               |
| userReportNotes.count      | <p>number</p>      |  <p>The total number of report notes</p>               |
| userReportNotes.limit      | <p>number</p>      |  <p>The number of report notes to bring back per page</p>               |
| userReportNotes.page      | <p>number</p>      |  <p>The current page of report notes brought back</p>               |
| userReportNotes.page_count      | <p>number</p>      |  <p>The total number of pages</p>               |
| userReportNotes.desc      | <p>boolean</p>      |  <p>Boolean indicating if the results are in descending order</p>               |
| userReportNotes.data      | <p>object[]</p>      |  <p>An array of user report note objects.</p>               |
| userReportNotes.data.id      | <p>string</p>      |  <p>The unique id of the user report note</p>               |
| userReportNotes.data.report_id      | <p>string</p>      |  <p>The unique id of the user report this note is for</p>               |
| userReportNotes.data.user_id      | <p>string</p>      |  <p>The unique id of the user who left the note</p>               |
| userReportNotes.data.avatar      | <p>string</p>      |  <p>The URL to the avatar of the user who left the note</p>               |
| userReportNotes.data.note      | <p>string</p>      |  <p>The note message that was left on the report</p>               |
| userReportNotes.data.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was created</p>               |
| userReportNotes.data.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the user report notes</p>               |
## (Admin) Update Message Report

<p>Used to update the status of a message moderation report.</p>

```  PUT ``` ``` /admin/reports/messages ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the message report note</p>               |
| status      | <p>string</p>      |  <p>The updated note status</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The id of the user updating the message report</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the message report which was created</p>               |
| status      | <p>string</p>      |  <p>The status of the report</p>               |
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending message</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user reviewing the report</p>               |
| offender_message_id      | <p>string</p>      |  <p>The unique id of the message being reported</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the message report</p>               |
## (Admin) Update Message Report Note

<p>Used to update an existing note on message moderation reports.</p>

```  PUT ``` ``` /admin/reports/messagenotes ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the message report note</p>               |
| note      | <p>string</p>      |  <p>The updated note</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id for the message report note</p>               |
| report_id      | <p>string</p>      |  <p>The id of the message report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the message report note</p>               |
| username      | <p>string</p>      |  <p>The username of the user who left the message report note</p>               |
| avatar      | <p>string</p>      |  <p>The url to the avatar of the user who left the message report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the message report</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report note was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the message report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the message report note</p>               |
## (Admin) Update Post Report

<p>Used to update the status of a post moderation report.</p>

```  PUT ``` ``` /admin/reports/posts ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the post report note</p>               |
| status      | <p>string</p>      |  <p>The updated note status</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The id of the user updating the post report</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post report which was created</p>               |
| status      | <p>string</p>      |  <p>The status of the report</p>               |
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending post</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user reviewing the report</p>               |
| offender_post_id      | <p>string</p>      |  <p>The unique id of the post being reported</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the post report</p>               |
## (Admin) Update Post Report Note

<p>Used to update an existing note on post moderation reports.</p>

```  PUT ``` ``` /admin/reports/usernotes ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the post report note</p>               |
| note      | <p>string</p>      |  <p>The updated note</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id for the post report note</p>               |
| report_id      | <p>string</p>      |  <p>The id of the post report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the post report note</p>               |
| username      | <p>string</p>      |  <p>The username of the user who left the post report note</p>               |
| avatar      | <p>string</p>      |  <p>The url to the avatar of the user who left the post report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the post report</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report note was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the post report note</p>               |
## (Admin) Update User Report

<p>Used to update the status of a user moderation report.</p>

```  PUT ``` ``` /admin/reports/users ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the user report note</p>               |
| status      | <p>string</p>      |  <p>The updated note status</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The id of the user updating the user report</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the user report which was created</p>               |
| status      | <p>string</p>      |  <p>The status of the report</p>               |
| reporter_user_id      | <p>string</p>      |  <p>The unique id of the user initiating the report</p>               |
| reporter_reason      | <p>string</p>      |  <p>The reporter's reason for reporting the offending user</p>               |
| reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user reviewing the report</p>               |
| offender_user_id      | <p>string</p>      |  <p>The unique id of the user being reported</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the user report</p>               |
## (Admin) Update User Report Note

<p>Used to update an existing note on user moderation reports.</p>

```  PUT ``` ``` /admin/reports/usernotes ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the user report note</p>               |
| note      | <p>string</p>      |  <p>The updated note</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id for the user report note</p>               |
| report_id      | <p>string</p>      |  <p>The id of the user report to leave the note on</p>               |
| user_id      | <p>string</p>      |  <p>The id of the user leaving the user report note</p>               |
| username      | <p>string</p>      |  <p>The username of the user who left the user report note</p>               |
| avatar      | <p>string</p>      |  <p>The url to the avatar of the user who left the user report note</p>               |
| note      | <p>string</p>      |  <p>The note being left on the user report</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report note was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error updating the user report note</p>               |
# Roles

## Add Roles

<p>Add a new role.</p>

```  POST ``` ``` /admin/roles/add ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      | **optional** <p>The id of the role to add, for hardcoded ids.</p>               |
| name      | <p>string</p>      |  <p>The name of the role to add.</p>               |
| description      | <p>string</p>      |  <p>The description of the role to add.</p>               |
| priority      | <p>string</p>      |  <p>The priorty of the role to add.</p>               |
| highlightColor      | <p>string</p>      |  <p>The highlight color of the role to add.</p>               |
| permissions      | <p>Object</p>      |  <p>The permission set for this role.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the added role.</p>               |


### Error 400

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>There name of the role must be unique.</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue adding the role.</p>               |
## All Roles

<p>Retrieve all role.</p>

```  GET ``` ``` /admin/roles/all ```


Permissions: Super Administrator, Administrator






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| roles      | <p>array</p>      |  <p>An array of all the roles.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the roles.</p>               |
## Page Users with Role

<p>Page all users with a particular role.</p>

```  GET ``` ``` /admin/roles/:id/users ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the role to find users for</p>               |

### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of users to retrieve</p>               |
| limit      | <p>number</p>      |  <p>The number of users to retrieve per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userData      | <p>object</p>      |  <p>An object containing user data.</p>               |
| userData.users      | <p>object[]</p>      |  <p>An array holding users with this role</p>               |
| userData.users.id      | <p>string</p>      |  <p>The id of the user</p>               |
| userData.users.user      | <p>string</p>      |  <p>The The username of the user</p>               |
| userData.users.email      | <p>string</p>      |  <p>The email of the user</p>               |
| userData.count      | <p>number</p>      |  <p>The total number of users within this role. Used for paging</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the user data.</p>               |
## Remove Roles

<p>Remove a role.</p>

```  DELETE ``` ``` /admin/roles/remove/:id ```


Permissions: Super Administrator, Administrator





### Params

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| role_id      | <p>string</p>      |  <p>The id of the role to remove.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the removed role.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue removing the role.</p>               |
## Reprioritize Roles

<p>Reprioritizes all roles.</p>

```  UPDATE ``` ``` /admin/roles/reprioritize ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| roles      | <p>Array</p>      |  <p>with new priorities.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| STATUS      | <p>object</p>      |  <p>200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue reprioritizing the roles.</p>               |
## Add Roles

<p>Add a new role.</p>

```  PUT ``` ``` /admin/roles/update ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the role to update.</p>               |
| name      | <p>string</p>      |  <p>The updated name of the role.</p>               |
| description      | <p>string</p>      |  <p>The updated description of the role.</p>               |
| priority      | <p>string</p>      |  <p>The updated priorty of the role.</p>               |
| highlightColor      | <p>string</p>      | **optional** <p>The updated highlight color.</p>               |
| permissions      | <p>Object</p>      |  <p>The updated permission set.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the updated role.</p>               |


### Error 400

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>There name of the role must be unique.</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue adding the role.</p>               |
# Settings

## (Admin) Add IP Rule to Blacklist

<p>Used to add an IP Rule to the blacklist</p>

```  POST ``` ``` /admin/settings/blacklist ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| blacklist      | <p>object[]</p>      |  <p>Array containing blacklisted IPs and info</p>               |
| blacklist.note      | <p>string</p>      |  <p>A note/name for the Blacklisted IP rule.</p>               |
| blacklist.ip_data      | <p>string</p>      |  <p>A single ip, ip range or wildcard ip.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue adding to the blacklist.</p>               |
## (Admin) Delete existing IP Rule from Blacklist

<p>Used to update an existing IP Rule in the blacklist</p>

```  DELETE ``` ``` /admin/settings/blacklist/:id ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the blacklist rule to delete</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| blacklist      | <p>object[]</p>      |  <p>Array containing blacklisted IPs and info</p>               |
| blacklist.note      | <p>string</p>      |  <p>A note/name for the Blacklisted IP rule.</p>               |
| blacklist.ip_data      | <p>string</p>      |  <p>A single ip, ip range or wildcard ip.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue deleting from the blacklist.</p>               |
## (Admin) Find

<p>Used to fetch all web app settings. Allows admins to grab settings defined in config.js</p>

```  GET ``` ``` /admin/settings ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| config      | <p>object</p>      |  <p>See config.js in the root of the project</p>               |
## (Admin) Get Blacklist

<p>Used to fetch the IP blacklist</p>

```  GET ``` ``` /admin/settings/blacklist ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| blacklist      | <p>object[]</p>      |  <p>Array containing blacklisted IPs and info</p>               |
| blacklist.note      | <p>string</p>      |  <p>A note/name for the Blacklisted IP rule.</p>               |
| blacklist.ip_data      | <p>string</p>      |  <p>A single ip, ip range or wildcard ip.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the blacklist.</p>               |
## (Admin) Get Theme

<p>Used to fetch theme vars in _custom-variables.scss</p>

```  GET ``` ``` /admin/settings/theme ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| theme      | <p>object</p>      |  <p>Object containing theme vars and values</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the theme.</p>               |
## (Admin) Preview Theme

<p>Used preview theme vars are compiled from _preview-variables.scss</p>

```  PUT ``` ``` /admin/settings/theme/preview ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| base-line-height      | <p>string</p>      |  <p>Base line height for entire forum</p>               |
| base-background-color      | <p>string</p>      |  <p>The background color for the entire forum</p>               |
| color-primary      | <p>string</p>      |  <p>The primary color for the forum, used for buttons, etc...</p>               |
| base-font-sans      | <p>string</p>      |  <p>Font family for the entire forum</p>               |
| base-font-color      | <p>string</p>      |  <p>Base font color for entire forum</p>               |
| base-font-size      | <p>string</p>      |  <p>Base font size for entire forum</p>               |
| secondary-font-color      | <p>string</p>      |  <p>Secondary font color, used for description text</p>               |
| input-font-color      | <p>string</p>      |  <p>Font color for input fields</p>               |
| input-background-color      | <p>string</p>      |  <p>Background color for all input fields</p>               |
| border-color      | <p>string</p>      |  <p>Color for all borders used in the forum</p>               |
| header-bg-color      | <p>string</p>      |  <p>Color for the forum header background</p>               |
| header-font-color      | <p>string</p>      |  <p>Font color for the forum header</p>               |
| sub-header-color      | <p>string</p>      |  <p>Color for sub headers and footers</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| theme      | <p>object</p>      |  <p>Object containing theme vars and values</p>               |
| theme.base-line-height      | <p>string</p>      |  <p>Base line height for entire forum</p>               |
| theme.base-background-color      | <p>string</p>      |  <p>The background color for the entire forum</p>               |
| theme.color-primary      | <p>string</p>      |  <p>The primary color for the forum, used for buttons, etc...</p>               |
| theme.base-font-sans      | <p>string</p>      |  <p>Font family for the entire forum</p>               |
| theme.base-font-color      | <p>string</p>      |  <p>Base font color for entire forum</p>               |
| theme.base-font-size      | <p>string</p>      |  <p>Base font size for entire forum</p>               |
| theme.secondary-font-color      | <p>string</p>      |  <p>Secondary font color, used for description text</p>               |
| theme.input-font-color      | <p>string</p>      |  <p>Font color for input fields</p>               |
| theme.input-background-color      | <p>string</p>      |  <p>Background color for all input fields</p>               |
| theme.border-color      | <p>string</p>      |  <p>Color for all borders used in the forum</p>               |
| theme.header-bg-color      | <p>string</p>      |  <p>Color for the forum header background</p>               |
| theme.header-font-color      | <p>string</p>      |  <p>Font color for the forum header</p>               |
| theme.sub-header-color      | <p>string</p>      |  <p>Color for sub headers and footers</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue previewing the theme.</p>               |
## (Admin) Reset Theme

<p>Used reset custom variables to fall back to _default-variables.scss</p>

```  POST ``` ``` /admin/settings/theme ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| theme      | <p>object</p>      |  <p>Object containing theme vars and values</p>               |
| theme.base-line-height      | <p>string</p>      |  <p>Base line height for entire forum</p>               |
| theme.base-background-color      | <p>string</p>      |  <p>The background color for the entire forum</p>               |
| theme.color-primary      | <p>string</p>      |  <p>The primary color for the forum, used for buttons, etc...</p>               |
| theme.base-font-sans      | <p>string</p>      |  <p>Font family for the entire forum</p>               |
| theme.base-font-color      | <p>string</p>      |  <p>Base font color for entire forum</p>               |
| theme.base-font-size      | <p>string</p>      |  <p>Base font size for entire forum</p>               |
| theme.secondary-font-color      | <p>string</p>      |  <p>Secondary font color, used for description text</p>               |
| theme.input-font-color      | <p>string</p>      |  <p>Font color for input fields</p>               |
| theme.input-background-color      | <p>string</p>      |  <p>Background color for all input fields</p>               |
| theme.border-color      | <p>string</p>      |  <p>Color for all borders used in the forum</p>               |
| theme.header-bg-color      | <p>string</p>      |  <p>Color for the forum header background</p>               |
| theme.header-font-color      | <p>string</p>      |  <p>Font color for the forum header</p>               |
| theme.sub-header-color      | <p>string</p>      |  <p>Color for sub headers and footers</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue resetting the theme.</p>               |
## (Admin) Set Theme

<p>Used to set theme vars in _custom-variables.scss</p>

```  PUT ``` ``` /admin/settings/theme ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| base-line-height      | <p>string</p>      |  <p>Base line height for entire forum</p>               |
| base-background-color      | <p>string</p>      |  <p>The background color for the entire forum</p>               |
| color-primary      | <p>string</p>      |  <p>The primary color for the forum, used for buttons, etc...</p>               |
| base-font-sans      | <p>string</p>      |  <p>Font family for the entire forum</p>               |
| base-font-color      | <p>string</p>      |  <p>Base font color for entire forum</p>               |
| base-font-size      | <p>string</p>      |  <p>Base font size for entire forum</p>               |
| secondary-font-color      | <p>string</p>      |  <p>Secondary font color, used for description text</p>               |
| input-font-color      | <p>string</p>      |  <p>Font color for input fields</p>               |
| input-background-color      | <p>string</p>      |  <p>Background color for all input fields</p>               |
| border-color      | <p>string</p>      |  <p>Color for all borders used in the forum</p>               |
| header-bg-color      | <p>string</p>      |  <p>Color for the forum header background</p>               |
| header-font-color      | <p>string</p>      |  <p>Font color for the forum header</p>               |
| sub-header-color      | <p>string</p>      |  <p>Color for sub headers and footers</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| theme      | <p>object</p>      |  <p>Object containing theme vars and values</p>               |
| theme.base-line-height      | <p>string</p>      |  <p>Base line height for entire forum</p>               |
| theme.base-background-color      | <p>string</p>      |  <p>The background color for the entire forum</p>               |
| theme.color-primary      | <p>string</p>      |  <p>The primary color for the forum, used for buttons, etc...</p>               |
| theme.base-font-sans      | <p>string</p>      |  <p>Font family for the entire forum</p>               |
| theme.base-font-color      | <p>string</p>      |  <p>Base font color for entire forum</p>               |
| theme.base-font-size      | <p>string</p>      |  <p>Base font size for entire forum</p>               |
| theme.secondary-font-color      | <p>string</p>      |  <p>Secondary font color, used for description text</p>               |
| theme.input-font-color      | <p>string</p>      |  <p>Font color for input fields</p>               |
| theme.input-background-color      | <p>string</p>      |  <p>Background color for all input fields</p>               |
| theme.border-color      | <p>string</p>      |  <p>Color for all borders used in the forum</p>               |
| theme.header-bg-color      | <p>string</p>      |  <p>Color for the forum header background</p>               |
| theme.header-font-color      | <p>string</p>      |  <p>Font color for the forum header</p>               |
| theme.sub-header-color      | <p>string</p>      |  <p>Color for sub headers and footers</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue setting the theme.</p>               |
## (Admin) Update existing IP Rule in Blacklist

<p>Used to update an existing IP Rule in the blacklist</p>

```  PUT ``` ``` /admin/settings/blacklist ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| blacklist      | <p>object[]</p>      |  <p>Array containing blacklisted IPs and info</p>               |
| blacklist.note      | <p>string</p>      |  <p>A note/name for the Blacklisted IP rule.</p>               |
| blacklist.ip_data      | <p>string</p>      |  <p>A single ip, ip range or wildcard ip.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue updating the blacklist.</p>               |
## (Admin) Update

<p>Used to update web app settings. Used in the admin panel.</p>

```  POST ``` ``` /admin/settings ```






### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| root      | <p>string</p>      | **optional** <p>Path to the root directory of the project</p>               |
| host      | <p>string</p>      | **optional** <p>The host address that the web app is running on</p>               |
| port      | <p>number</p>      | **optional** <p>The port the web app is running on</p>               |
| log_enabled      | <p>boolean</p>      | **optional** <p>Boolean indicating if the server should log to /logs</p>               |
| public_url      | <p>string</p>      | **optional** <p>The public facing URL to access the web app</p>               |
| private_key      | <p>string</p>      | **optional** <p>The private key for the web app</p>               |
| verify_registration      | <p>boolean</p>      | **optional** <p>Boolean indicating if users need verify their accounts via email</p>               |
| login_required      | <p>boolean</p>      | **optional** <p>Boolean indicating if users need to login to view posts</p>               |
| website      | <p>object</p>      | **optional** <p>Object containing website configs</p>               |
| website.title      | <p>string</p>      | **optional** <p>The title of the website</p>               |
| website.description      | <p>string</p>      | **optional** <p>Website description text</p>               |
| website.keywords      | <p>string</p>      | **optional** <p>Website keywords</p>               |
| website.logo      | <p>string</p>      | **optional** <p>The logo for the website</p>               |
| website.favicon      | <p>string</p>      | **optional** <p>The favicon for the website</p>               |
| emailer      | <p>object</p>      | **optional** <p>Object containing configurations for the email server</p>               |
| emailer.sender      | <p>string</p>      | **optional** <p>Email address that emails will be sent from</p>               |
| emailer.host      | <p>string</p>      | **optional** <p>The SMTP host</p>               |
| emailer.port      | <p>number</p>      | **optional** <p>The SMTP port</p>               |
| emailer.user      | <p>string</p>      | **optional** <p>The SMTP username</p>               |
| emailer.pass      | <p>string</p>      | **optional** <p>The SMTP password</p>               |
| emailer.secure      | <p>boolean</p>      | **optional** <p>Boolean indicating whether or not to use SSL</p>               |
| images      | <p>object</p>      | **optional** <p>Object containing image server configurations</p>               |
| images.storage      | <p>string</p>      | **optional** <p>Where to store images</p>               |
| images.max_size      | <p>number</p>      | **optional** <p>Max image file size</p>               |
| images.expiration      | <p>number</p>      | **optional** <p>Expiration time for unused images</p>               |
| images.interval      | <p>number</p>      | **optional** <p>Interval for checking for unused images</p>               |
| images.local      | <p>object</p>      | **optional** <p>Object containing local image server configurations</p>               |
| images.local.dir      | <p>string</p>      | **optional** <p>Path to directory to store uploaded images</p>               |
| images.local.path      | <p>string</p>      | **optional** <p>Path to relative to host of where to serve images</p>               |
| images.s3      | <p>object</p>      | **optional** <p>Object containing s3 image server configurations</p>               |
| images.s3.root      | <p>string</p>      | **optional** <p>The s3 root url</p>               |
| images.s3.dir      | <p>string</p>      | **optional** <p>The s3 directory</p>               |
| images.s3.bucket      | <p>string</p>      | **optional** <p>The s3 bucket</p>               |
| images.s3.region      | <p>string</p>      | **optional** <p>The s3 region</p>               |
| images.s3.access_key      | <p>string</p>      | **optional** <p>The s3 access key</p>               |
| images.s3.secret_key      | <p>string</p>      | **optional** <p>The s3 secret key</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| config      | <p>object</p>      |  <p>Same object that was passed in is returned upon success</p>               |
# Threads

## Create Poll

<p>Used to create a poll.</p>

```  POST ``` ``` /threads/:threadId/polls ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User (that created the thread)





### Param

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the poll is in.</p>               |
| question      | <p>string</p>      |  <p>The question asked in the poll.</p>               |
| answers      | <p>array</p>      |  <p>The list of the answers to the question of this poll.</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| max_answers      | <p>number</p>      |  <p>The max number of answers per vote.</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date of the poll.</p>               |
| change_vote      | <p>boolean</p>      |  <p>Boolean indicating whether users can change their vote.</p>               |
| display_mode      | <p>string</p>      |  <p>String indicating how the results are shown to users.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the poll</p>               |
| question      | <p>string</p>      |  <p>The question asked in the poll</p>               |
| answers      | <p>array</p>      |  <p>The list of the answers to the question of this poll</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether the poll is locked</p>               |
| max_answers      | <p>number</p>      |  <p>The max number of answer per vote</p>               |
| change_vote      | <p>boolean</p>      |  <p>Boolean indicating whether users can change their vote</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date of the poll</p>               |
| display_mode      | <p>string</p>      |  <p>String indicating how the results are shown to users</p>               |
| hasVoted      | <p>boolean</p>      |  <p>Boolean indicating whether this user has voted</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to create the poll</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the thread</p>               |
## Create

<p>Used to create a new thread.</p>

```  POST ``` ``` /threads ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| smf      | <p>object</p>      |  <p>Object containing SMF metadata</p>               |
| smf.ID_BOARD      | <p>number</p>      |  <p>Legacy smf board id</p>               |
| smf.ID_TOPIC      | <p>number</p>      |  <p>Legacy smf thread id</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| body      | <p>string</p>      |  <p>The thread's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The thread's body as it was entered in the editor by the user</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board this thread is being created within</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether the thread is locked or unlocked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether the thread is stickied or not</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unqiue id of the post the thread is wrapping</p>               |
| thread_id      | <p>string</p>      |  <p>The unqiue id of the thread</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| body      | <p>string</p>      |  <p>The thread's body with any markup tags converted and parsed into html elements</p>               |
| raw_body      | <p>string</p>      |  <p>The thread's body as it was entered in the editor by the user</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue creating the thread</p>               |
## Edit Poll

<p>Used to edit a poll.</p>

```  PUT ``` ``` /threads/:threadId/polls/:pollId ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User (that created the poll)





### Param

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| thread_id      | <p>string</p>      |  <p>The unique id of the thread the poll is in.</p>               |
| poll_id      | <p>string</p>      |  <p>The unique id of the poll to vote in.</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| max_answers      | <p>number</p>      |  <p>The max number of answers per vote.</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date of the poll.</p>               |
| change_vote      | <p>boolean</p>      |  <p>Boolean indicating whether users can change their vote.</p>               |
| display_mode      | <p>string</p>      |  <p>String indicating how the results are shown to users.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the poll</p>               |
| question      | <p>string</p>      |  <p>The question asked in the poll</p>               |
| answers      | <p>array</p>      |  <p>The list of the answers to the question of this poll</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether the poll is locked</p>               |
| max_answers      | <p>number</p>      |  <p>The max number of answer per vote</p>               |
| change_vote      | <p>boolean</p>      |  <p>Boolean indicating whether users can change their vote</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date of the poll</p>               |
| display_mode      | <p>string</p>      |  <p>String indicating how the results are shown to users</p>               |
| hasVoted      | <p>boolean</p>      |  <p>Boolean indicating whether this user has voted</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to edit the poll</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue editing the thread</p>               |
## Find

<p>Used to find an existing thread.</p>

```  POST ``` ``` /threads/:id ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to find</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board the thread belongs to</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is locked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is stickied</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts this thread contains</p>               |
| user      | <p>object</p>      |  <p>Object containing info about user who created the thread</p>               |
| user.id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| user.username      | <p>string</p>      |  <p>The username of the user who created the thread</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue looking up the thread</p>               |
## Lock Poll

<p>Used to lock a poll.</p>

```  POST ``` ``` /threads/:threadId/polls/:pollId/lock ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User





### Param

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread the poll is in.</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| ids      | <p>boolean</p>      |  <p>The value to set the poll's lock to.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The id of the poll</p>               |
| lockValue      | <p>boolean</p>      |  <p>The value the poll's lock</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to lock the poll</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue locking in the poll</p>               |
## Lock

<p>Used to lock a thread and prevent any additional posts.</p>

```  POST ``` ``` /threads/:id/lock ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User (Thread Author Only)





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to lock</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| status      | <p>boolean</p>      |  <p>Boolean indicating lock status, true if locked false if unlocked.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board the thread belongs to</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is locked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is stickied</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts this thread contains</p>               |
| user      | <p>object</p>      |  <p>Object containing info about user who created the thread</p>               |
| user.id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| user.username      | <p>string</p>      |  <p>The username of the user who created the thread</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to lock the thread</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue locking the thread</p>               |
## Move

<p>Used to move a thread to a different board.</p>

```  POST ``` ``` /threads/:id/move ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to move</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| newBoardId      | <p>string</p>      |  <p>The unique id of the board to move this thread into.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board the thread belongs to</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is locked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is stickied</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts this thread contains</p>               |
| user      | <p>object</p>      |  <p>Object containing info about user who created the thread</p>               |
| user.id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| user.username      | <p>string</p>      |  <p>The username of the user who created the thread</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>User attempted to move the thread to the same board it is already in</p>               |
| Unauthorized      | <p>User doesn't have permissions to move the thread</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue moving the thread</p>               |
## Page By Board

<p>Used to page through a board's threads.</p>

```  GET ``` ``` /threads ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| board_id      | <p>string</p>      |  <p>The board whose threads to page through</p>               |
| page      | <p>number</p>      |  <p>The page of threads to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| threads      | <p>array</p>      |  <p>An array containing threads for the requested board, page and limit</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the threads</p>               |
## Purge

<p>Used to purge a thread.</p>

```  DELETE ``` ``` /threads/:id/purge ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to purge</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board the thread belongs to</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is locked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is stickied</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts this thread contains</p>               |
| user      | <p>object</p>      |  <p>Object containing info about user who created the thread</p>               |
| user.id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| user.username      | <p>string</p>      |  <p>The username of the user who created the thread</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to purge the thread</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue purging the thread</p>               |
## Page Recently Posted In Threads

<p>Used to page through recent threads posted in by the user.</p>

```  GET ``` ``` /threads/posted ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of threads to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| threads      | <p>array</p>      |  <p>An array containing recently posted in threads.</p>               |
| page      | <p>number</p>      |  <p>The currently viewing page.</p>               |
| limit      | <p>number</p>      |  <p>The limit of threads for this page.</p>               |
| count      | <p>number</p>      |  <p>The total number of threads for this user.</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the threads</p>               |
## Remove Vote

<p>Used to remove a vote in a poll.</p>

```  DELETE ``` ``` /threads/:threadId/polls/:pollId/vote ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User





### Param

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread the poll is in.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the poll</p>               |
| question      | <p>string</p>      |  <p>The question asked in the poll</p>               |
| answers      | <p>array</p>      |  <p>The list of the answers to the question of this poll</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether the poll is locked</p>               |
| max_answers      | <p>number</p>      |  <p>The max number of answer per vote</p>               |
| change_vote      | <p>boolean</p>      |  <p>Boolean indicating whether users can change their vote</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date of the poll</p>               |
| display_mode      | <p>string</p>      |  <p>String indicating how the results are shown to users</p>               |
| hasVoted      | <p>boolean</p>      |  <p>Boolean indicating whether this user has voted</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to vote in the poll</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue removing a vote in the poll</p>               |
## Sticky

<p>Used to sticky a thread. This will cause the thread to show up at the top of the board it's posted within.</p>

```  POST ``` ``` /threads/:id/sticky ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to sticky</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| status      | <p>boolean</p>      |  <p>Boolean indicating sticky status, true if stickied false if not.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board the thread belongs to</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is locked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is stickied</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts this thread contains</p>               |
| user      | <p>object</p>      |  <p>Object containing info about user who created the thread</p>               |
| user.id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| user.username      | <p>string</p>      |  <p>The username of the user who created the thread</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to sticky the thread</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue stickying the thread</p>               |
## Title

<p>Used to update the title of a thread.</p>

```  POST ``` ``` /threads/:id ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User (Thread Author Only)





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to lock</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| The      | <p>string</p>      |  <p>new title for this thread.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread</p>               |
| board_id      | <p>string</p>      |  <p>The unique id of the board the thread belongs to</p>               |
| title      | <p>string</p>      |  <p>The title of the thread</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is locked</p>               |
| sticky      | <p>boolean</p>      |  <p>Boolean indicating whether or not the thread is stickied</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts this thread contains</p>               |
| user      | <p>object</p>      |  <p>Object containing info about user who created the thread</p>               |
| user.id      | <p>string</p>      |  <p>The unique id of the user who created the thread</p>               |
| user.username      | <p>string</p>      |  <p>The username of the user who created the thread</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to update the thread title.</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue updating the thread title.</p>               |
## Vote

<p>Used to vote in a poll.</p>

```  POST ``` ``` /threads/:threadId/polls/:pollId/vote ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator, User





### Param

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread the poll is in.</p>               |

### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| ids      | <p>array</p>      |  <p>The ids of the answer tied to the vote.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the poll</p>               |
| question      | <p>string</p>      |  <p>The question asked in the poll</p>               |
| answers      | <p>array</p>      |  <p>The list of the answers to the question of this poll</p>               |
| locked      | <p>boolean</p>      |  <p>Boolean indicating whether the poll is locked</p>               |
| max_answers      | <p>number</p>      |  <p>The max number of answer per vote</p>               |
| change_vote      | <p>boolean</p>      |  <p>Boolean indicating whether users can change their vote</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date of the poll</p>               |
| display_mode      | <p>string</p>      |  <p>String indicating how the results are shown to users</p>               |
| hasVoted      | <p>boolean</p>      |  <p>Boolean indicating whether this user has voted</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| Unauthorized      | <p>User doesn't have permissions to vote in the poll</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue voting in the poll</p>               |
# Users

## (Admin) Add Roles

<p>Used to add a role or roles to a user. This allows Administrators to add new (Super) Administrators and (Global) Moderators.</p>

```  PUT ``` ``` /admin/users/roles/add ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| usernames      | <p>string[]</p>      |  <p>A unique array of usernames to grant the role to</p>               |
| role_id      | <p>string</p>      |  <p>The unique id of the role to grant the user</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| users      | <p>object[]</p>      |  <p>An array containing the users with added roles</p>               |
| users.id      | <p>string</p>      |  <p>The user's unique id</p>               |
| users.username      | <p>string</p>      |  <p>The user's username</p>               |
| users.email      | <p>string</p>      |  <p>The user's email address</p>               |
| users.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was created</p>               |
| users.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was last updated</p>               |
| users.roles      | <p>object[]</p>      |  <p>An array containing the users role objects</p>               |
| users.roles.id      | <p>string</p>      |  <p>The unique id of the role</p>               |
| users.roles.name      | <p>string</p>      |  <p>The name of the role</p>               |
| users.roles.description      | <p>string</p>      |  <p>The description of the role</p>               |
| users.roles.permissions      | <p>object</p>      |  <p>The permissions that this role has</p>               |
| users.roles.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was created</p>               |
| users.roles.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error adding roles to the user</p>               |
## (Admin) Ban

<p>This allows Administrators and Moderators to ban users.</p>

```  PUT ``` ``` /admin/users/ban ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The unique id of the user to ban</p>               |
| expiration      | <p>date</p>      |  <p>The expiration date for the ban, when not defined ban is considered permanent</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the row in users.bans</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user being banned</p>               |
| expiration      | <p>timestamp</p>      |  <p>Timestamp of when the user's ban expires</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the ban was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the ban was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error banning the user</p>               |
## (Admin) Count Users

<p>This allows Administrators to get a count of how many users are registered. This is used in the admin panel for paginating through users.</p>

```  GET ``` ``` /admin/users/count ```


Permissions: Super Administrator, Administrator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| filter      | <p>string</p>      | **optional** <p>If banned is passed in, route will return count of banned users.</p>               |
| search      | <p>string</p>      | **optional** <p>Used to filter count by search string</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of users registered given the passed in parameters</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error calculating the user count</p>               |
## Deactivate

<p>Deactivate a user by userId</p>

```  POST ``` ``` /users/:userId/deactivate ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The userId of the user to deactivate</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| STATUS      | <p>object</p>      |  <p>200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error deactivating the user</p>               |
## Delete

<p>Delete a user by userId</p>

```  DELETE ``` ``` /users/:userId ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The userId of the user to delete</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| STATUS      | <p>object</p>      |  <p>200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error deleteing the user</p>               |
## Find

<p>Find a user by their username.</p>

```  GET ``` ``` /users/:username ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username of the user to find</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      |  <p>The user's username</p>               |
| avatar      | <p>string</p>      |  <p>URL to the user's avatar image</p>               |
| signature      | <p>string</p>      |  <p>The user's signature with any markup tags converted and parsed into html elements</p>               |
| raw_signature      | <p>string</p>      |  <p>The user's signature as it was entered in the editor by the user</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts made by this user</p>               |
| name      | <p>string</p>      |  <p>The user's actual name (e.g. John Doe)</p>               |
| website      | <p>string</p>      |  <p>URL to the user's website</p>               |
| gender      | <p>string</p>      |  <p>The user's gender</p>               |
| dob      | <p>timestamp</p>      |  <p>The user's date of birth</p>               |
| location      | <p>string</p>      |  <p>The user's location</p>               |
| language      | <p>string</p>      |  <p>The user's native language (e.g. English)</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was last updated</p>               |
| roles      | <p>object[]</p>      |  <p>An array containing the users role objects</p>               |
| roles.id      | <p>string</p>      |  <p>The unique id of the role</p>               |
| roles.name      | <p>string</p>      |  <p>The name of the role</p>               |
| roles.description      | <p>string</p>      |  <p>The description of the role</p>               |
| roles.permissions      | <p>object</p>      |  <p>The permissions that this role has</p>               |
| roles.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was created</p>               |
| roles.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was last updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>The user doesn't exist</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error looking up the user</p>               |
## (Admin) Find

<p>Find a user by their username. (Includes user's email)</p>

```  GET ``` ``` /admin/users/:username ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username of the user to find</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      |  <p>The user's username</p>               |
| avatar      | <p>string</p>      |  <p>URL to the user's avatar image</p>               |
| signature      | <p>string</p>      |  <p>The user's signature with any markup tags converted and parsed into html elements</p>               |
| raw_signature      | <p>string</p>      |  <p>The user's signature as it was entered in the editor by the user</p>               |
| post_count      | <p>number</p>      |  <p>The number of posts made by this user</p>               |
| name      | <p>string</p>      |  <p>The user's actual name (e.g. John Doe)</p>               |
| email      | <p>string</p>      |  <p>The user's email address</p>               |
| website      | <p>string</p>      |  <p>URL to the user's website</p>               |
| gender      | <p>string</p>      |  <p>The user's gender</p>               |
| dob      | <p>timestamp</p>      |  <p>The user's date of birth</p>               |
| location      | <p>string</p>      |  <p>The user's location</p>               |
| language      | <p>string</p>      |  <p>The user's native language (e.g. English)</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was last updated</p>               |
| roles      | <p>object[]</p>      |  <p>An array containing the users role objects</p>               |
| roles.id      | <p>string</p>      |  <p>The unique id of the role</p>               |
| roles.name      | <p>string</p>      |  <p>The name of the role</p>               |
| roles.description      | <p>string</p>      |  <p>The description of the role</p>               |
| roles.permissions      | <p>object</p>      |  <p>The permissions that this role has</p>               |
| roles.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was created</p>               |
| roles.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was last updated</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>The user doesn't exist</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error looking up the user</p>               |
## (Admin) Page Users

<p>This allows Administrators to page through all registered users.</p>

```  GET ``` ``` /admin/users ```


Permissions: Super Administrator, Administrator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      | **optional** <p>The page of registered users to retrieve</p>               |
| limit      | <p>number</p>      | **optional** <p>The number of users to retrieve per page</p>               |
| field      | <p>string</p>      | **optional** <p>The db field to sort the results by</p>               |
| desc      | <p>boolean</p>      | **optional** <p>Boolean indicating whether or not to sort the results in descending order</p>               |
| filter      | <p>string</p>      | **optional** <p>If banned is passed in only banned users are returned</p>               |
| search      | <p>string</p>      | **optional** <p>Username to search for</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| users      | <p>object[]</p>      |  <p>An array of user objects</p>               |
| users.id      | <p>string</p>      |  <p>The unique id of the user</p>               |
| users.username      | <p>string</p>      |  <p>The username of the user</p>               |
| users.email      | <p>string</p>      |  <p>The email of the user</p>               |
| users.ban_expiration      | <p>timestamp</p>      |  <p>Timestamp of when the user's ban expires</p>               |
| users.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user was created</p>               |
| users.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error retrieving the users</p>               |
## Reactivate

<p>Reactivate a user by userId</p>

```  POST ``` ``` /users/:userId/reactivate ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The userId of the user to reactivate</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| STATUS      | <p>object</p>      |  <p>200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error reactivating the user</p>               |
## (Admin) Remove Roles

<p>Used to remove a role or roles to a user. This allows Administrators to remove roles from an account.</p>

```  PUT ``` ``` /admin/users/roles/remove ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The unique id of the user to remove the role from</p>               |
| role_id      | <p>string</p>      |  <p>The unique id of the role to remove from the user</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      |  <p>The user's username</p>               |
| email      | <p>string</p>      |  <p>The user's email address</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was last updated</p>               |
| roles      | <p>object[]</p>      |  <p>An array containing the users role objects</p>               |
| roles.id      | <p>string</p>      |  <p>The unique id of the role</p>               |
| roles.name      | <p>string</p>      |  <p>The name of the role</p>               |
| roles.description      | <p>string</p>      |  <p>The description of the role</p>               |
| roles.permissions      | <p>object</p>      |  <p>The permissions that this role has</p>               |
| roles.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was created</p>               |
| roles.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the role was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error removing roles from the user</p>               |
## (Admin) Search Usernames

<p>This allows Administrators to search usernames. This is used in the admin panel to autocomplete usernames when trying to quickly find a user.</p>

```  GET ``` ``` /admin/users/search ```


Permissions: Super Administrator, Administrator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>Username to search for, doesn't have to be a full username</p>               |
| limit      | <p>number</p>      | **optional** <p>The number of usernames to return while searching</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| usernames      | <p>string[]</p>      |  <p>An array containing usernames with accounts on the forum</p>               |
| usernames.username      | <p>string</p>      |  <p>Unique username of a user</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error searching for usernames</p>               |
## (Admin) Unban

<p>This allows Administrators and Moderators to unban users. Ban expiration is set to current timestamp, expiring it immediately</p>

```  PUT ``` ``` /admin/users/unban ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The unique id of the user to unban</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the row in users.bans</p>               |
| user_id      | <p>string</p>      |  <p>The unique id of the user being unbanned</p>               |
| expiration      | <p>timestamp</p>      |  <p>Timestamp of when the user's ban expires (current timestamp)</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the ban was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the ban was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error unbanning the user</p>               |
## Update

<p>Used to update user information such as profile fields, or passwords.</p>

```  PUT ``` ``` /users ```


Permissions: User (Users may update their own account)





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      | **optional** <p>The user's username</p>               |
| email      | <p>string</p>      | **optional** <p>The user's email</p>               |
| old_password      | <p>string</p>      | **optional** <p>The user's old password (used for changing password)</p>               |
| password      | <p>string</p>      | **optional** <p>The user's new passowrd (used for changing password)</p>               |
| confirmation      | <p>string</p>      | **optional** <p>The user's new password confirmation (used for changing password)</p>               |
| name      | <p>string</p>      | **optional** <p>The user's name</p>               |
| website      | <p>string</p>      | **optional** <p>URL to user's website</p>               |
| btcAddress      | <p>string</p>      | **optional** <p>User's bitcoin wallet address</p>               |
| gender      | <p>string</p>      | **optional** <p>The user's gender</p>               |
| dob      | <p>date</p>      | **optional** <p>Date version of the user's dob</p>               |
| location      | <p>string</p>      | **optional** <p>The user's geographical location</p>               |
| language      | <p>string</p>      | **optional** <p>The user's native language</p>               |
| position      | <p>string</p>      | **optional** <p>The user's position title</p>               |
| raw_signature      | <p>string</p>      | **optional** <p>The user's signature as it was entered in the editor by the user</p>               |
| signature      | <p>string</p>      | **optional** <p>The user's signature with any markup tags converted and parsed into html elements</p>               |
| avatar      | <p>string</p>      | **optional** <p>URL to the user's avatar</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      | **optional** <p>The user's username</p>               |
| email      | <p>string</p>      | **optional** <p>The user's email</p>               |
| name      | <p>string</p>      | **optional** <p>The user's name</p>               |
| website      | <p>string</p>      | **optional** <p>URL to user's website</p>               |
| btcAddress      | <p>string</p>      | **optional** <p>User's bitcoin wallet address</p>               |
| gender      | <p>string</p>      | **optional** <p>The user's gender</p>               |
| dob      | <p>timestamp</p>      | **optional** <p>Timestamp of the user's dob</p>               |
| location      | <p>string</p>      | **optional** <p>The user's geographical location</p>               |
| language      | <p>string</p>      | **optional** <p>The user's native language</p>               |
| position      | <p>string</p>      | **optional** <p>The user's position title</p>               |
| raw_signature      | <p>string</p>      | **optional** <p>The user's signature as it was entered in the editor by the user</p>               |
| signature      | <p>string</p>      | **optional** <p>The user's signature with any markup tags converted and parsed into html elements</p>               |
| avatar      | <p>string</p>      | **optional** <p>URL to the user's avatar</p>               |


### Error 4xx

| Name    | Description                          |
|---------|--------------------------------------|
| BadRequest      | <p>Occurs when resetting password and an invalid old password is provided</p>               |

### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error updating the user</p>               |
## (Admin) Update

<p>Used to update user information such as profile fields, or passwords. Allows admins and mods to update user's account if neccessary.</p>

```  PUT ``` ``` /admin/users ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      | **optional** <p>The user's username</p>               |
| email      | <p>string</p>      | **optional** <p>The user's email</p>               |
| password      | <p>string</p>      | **optional** <p>The user's new passowrd (used for changing password)</p>               |
| confirmation      | <p>string</p>      | **optional** <p>The user's new password confirmation (used for changing password)</p>               |
| name      | <p>string</p>      | **optional** <p>The user's name</p>               |
| website      | <p>string</p>      | **optional** <p>URL to user's website</p>               |
| btcAddress      | <p>string</p>      | **optional** <p>User's bitcoin wallet address</p>               |
| gender      | <p>string</p>      | **optional** <p>The user's gender</p>               |
| dob      | <p>date</p>      | **optional** <p>Date version of the user's dob</p>               |
| location      | <p>string</p>      | **optional** <p>The user's geographical location</p>               |
| language      | <p>string</p>      | **optional** <p>The user's native language</p>               |
| position      | <p>string</p>      | **optional** <p>The user's position title</p>               |
| raw_signature      | <p>string</p>      | **optional** <p>The user's signature as it was entered in the editor by the user</p>               |
| signature      | <p>string</p>      | **optional** <p>The user's signature with any markup tags converted and parsed into html elements</p>               |
| avatar      | <p>string</p>      | **optional** <p>URL to the user's avatar</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      | **optional** <p>The user's username</p>               |
| email      | <p>string</p>      | **optional** <p>The user's email</p>               |
| name      | <p>string</p>      | **optional** <p>The user's name</p>               |
| website      | <p>string</p>      | **optional** <p>URL to user's website</p>               |
| btcAddress      | <p>string</p>      | **optional** <p>User's bitcoin wallet address</p>               |
| gender      | <p>string</p>      | **optional** <p>The user's gender</p>               |
| dob      | <p>timestamp</p>      | **optional** <p>Timestamp of the user's dob</p>               |
| location      | <p>string</p>      | **optional** <p>The user's geographical location</p>               |
| language      | <p>string</p>      | **optional** <p>The user's native language</p>               |
| position      | <p>string</p>      | **optional** <p>The user's position title</p>               |
| raw_signature      | <p>string</p>      | **optional** <p>The user's signature as it was entered in the editor by the user</p>               |
| signature      | <p>string</p>      | **optional** <p>The user's signature with any markup tags converted and parsed into html elements</p>               |
| avatar      | <p>string</p>      | **optional** <p>URL to the user's avatar</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error updating the user</p>               |
# Watchlist

## Edit Watchlist

<p>Used to edit a user's watchlist.</p>

```  GET ``` ``` /watchlist ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of watchlist to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| threads      | <p>array</p>      |  <p>Two arrays of watchlist threads and boards</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the watchlist threads.</p>               |
## Page Watchlist Threads

<p>Page though a user's watched threads</p>

```  GET ``` ``` /watchlist ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of watchlist to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| threads      | <p>array</p>      |  <p>An array of threads being watched</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the watchlist threads.</p>               |
## Page Watchlist Boards

<p>Page though a user's watched boards</p>

```  GET ``` ``` /watchlist ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of watchlist to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| threads      | <p>array</p>      |  <p>An array of boards being watched</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the watchlist threads.</p>               |
## Page Watchlist Unread

<p>Used to page through a user's watchlist filtered by threads with unread posts.</p>

```  GET ``` ``` /watchlist/unread ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      |  <p>The page of watchlist to bring back</p>               |
| limit      | <p>number</p>      |  <p>The number of threads to bring back per page</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| threads      | <p>array</p>      |  <p>An array of watchlist threads, page and limit</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the watchlist threads.</p>               |
## Unwatch Board

<p>Used to unmark a user as watching a board.</p>

```  DELETE ``` ``` /watchlist/boards/:id ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the model being watched</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| HTTP      | <p>Object</p>      |  <p>Code STATUS 200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue unwatching the board</p>               |
## Unwatch Thread

<p>Used to unmark a user as watching a thread.</p>

```  DELETE ``` ``` /watchlist/threads/:id ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the model being watched</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| HTTP      | <p>Object</p>      |  <p>Code STATUS 200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue unwatching the thread</p>               |
## Watch Board

<p>Used to mark a user as watching a board.</p>

```  POST ``` ``` /watchlist/boards/:id ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the model being watched</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| HTTP      | <p>Object</p>      |  <p>Code STATUS 200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue watching the board</p>               |
## Watch Thread

<p>Used to mark a user as watching a thread.</p>

```  POST ``` ``` /watchlist/threads/:id ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the model being watched</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| HTTP      | <p>Object</p>      |  <p>Code STATUS 200 OK</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue watching the thread</p>               |
