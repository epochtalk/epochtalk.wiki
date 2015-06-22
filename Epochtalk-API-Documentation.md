# epochtalk v0.3.0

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
  - [Register (w/o account verification)](#register-(w/o-account-verification))
  - [Register (w/ account verification)](#register-(w/-account-verification))
  - [Username Availability](#username-availability)
  
- [Boards](#boards)
  - [All](#all)
  - [Create](#create)
  - [Delete](#delete)
  - [Find](#find)
  - [Import](#import)
  - [Update](#update)
  
- [Breadcrumbs](#breadcrumbs)
  - [Find](#find)
  
- [Categories](#categories)
  - [All Categories](#all-categories)
  - [Update Categories](#update-categories)
  
- [Posts](#posts)
  - [Create](#create)
  - [Delete](#delete)
  - [Find](#find)
  - [Import](#import)
  - [Page By Thread](#page-by-thread)
  - [Page By User](#page-by-user)
  - [User Post Count](#user-post-count)
  - [Update](#update)
  
- [Reports](#reports)
  - [(Admin) Count Post Report Notes](#(admin)-count-post-report-notes)
  - [(Admin) Count Post Reports](#(admin)-count-post-reports)
  - [(Admin) Count User Report Notes](#(admin)-count-user-report-notes)
  - [(Admin) Count User Reports](#(admin)-count-user-reports)
  - [Create Post Report](#create-post-report)
  - [(Admin) Create Post Report Note](#(admin)-create-post-report-note)
  - [Create User Report](#create-user-report)
  - [(Admin) Create User Report Note](#(admin)-create-user-report-note)
  - [(Admin) Page Post Report](#(admin)-page-post-report)
  - [(Admin) Page Post Report Notes](#(admin)-page-post-report-notes)
  - [(Admin) Page User Report](#(admin)-page-user-report)
  - [(Admin) Page User Report Notes](#(admin)-page-user-report-notes)
  - [(Admin) Update Post Report](#(admin)-update-post-report)
  - [(Admin) Update Post Report Note](#(admin)-update-post-report-note)
  - [(Admin) Update User Report](#(admin)-update-user-report)
  - [(Admin) Update User Report Note](#(admin)-update-user-report-note)
  
- [Settings](#settings)
  - [(Admin) Find](#(admin)-find)
  - [(Admin) Update](#(admin)-update)
  - [Website Configurations](#website-configurations)
  
- [Threads](#threads)
  - [Create](#create)
  - [Find](#find)
  - [Import](#import)
  - [Lock](#lock)
  - [Move](#move)
  - [Page By Board](#page-by-board)
  - [Sticky](#sticky)
  
- [Users](#users)
  - [(Admin) Add Roles](#(admin)-add-roles)
  - [(Admin) Ban](#(admin)-ban)
  - [(Admin) Count Administrators](#(admin)-count-administrators)
  - [(Admin) Count Moderators](#(admin)-count-moderators)
  - [(Admin) Count Users](#(admin)-count-users)
  - [Find](#find)
  - [(Admin) Find](#(admin)-find)
  - [Import](#import)
  - [(Admin) Page Admins](#(admin)-page-admins)
  - [(Admin) Page Mods](#(admin)-page-mods)
  - [(Admin) Page Users](#(admin)-page-users)
  - [(Admin) Remove Roles](#(admin)-remove-roles)
  - [(Admin) Search Usernames](#(admin)-search-usernames)
  - [(Admin) Unban](#(admin)-unban)
  - [Update](#update)
  - [(Admin) Update](#(admin)-update)
  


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

## All

<p>Used to find all boards.</p> 

```  GET ``` ``` /boards/all ```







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
## Import

<p>Used to import a board. Currently only SMF is supported for import.</p> 

```  POST ``` ``` /boards/import ```


Permissions: Super Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| smf      | <p>object</p>      |  <p>Object containing SMF metadata</p>               |
| smf.ID_BOARD      | <p>number</p>      |  <p>Legacy smf board id</p>               |
| id      | <p>string</p>      |  <p>The board's unique id</p>               |
| name      | <p>string</p>      |  <p>The board's name</p>               |
| description      | <p>string</p>      |  <p>The boards description</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the board was imported</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| smf      | <p>object</p>      |  <p>Object containing SMF metadata</p>               |
| smf.ID_BOARD      | <p>number</p>      |  <p>Legacy smf board id</p>               |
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
| url      | <p>string</p>      |  <p>URL for backing the label</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the breadcrumbs</p>               |
# Categories

## All Categories

<p>Used to retrieve all boards within their respective categories.</p> 

```  GET ``` ``` /boards ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| categories      | <p>array</p>      |  <p>Array containing all of the forums boards in their respective categories</p>               |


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


Permissions: User (Post's Author)





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the post being updated</p>               |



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
## Import

<p>Used to import a post. Currently only SMF is supported.</p> 

```  POST ``` ``` /posts/import ```


Permissions: Super Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| smf      | <p>object</p>      |  <p>Object containing SMF metadata</p>               |
| smf.ID_MEMBER      | <p>number</p>      |  <p>Legacy smf user id</p>               |
| smf.ID_TOPIC      | <p>number</p>      |  <p>Legacy smf thread id</p>               |
| smf.ID_MSG      | <p>number</p>      |  <p>Legacy smf post id</p>               |
| smf.posterName      | <p>string</p>      |  <p>Legacy smf username</p>               |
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
| InternalServerError      | <p>There was an issue importing the post</p>               |
## Page By Thread

<p>Used to page through posts by thread.</p> 

```  GET ``` ``` /posts ```






### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| thread_id      | <p>string</p>      |  <p>The unique id of the thread to retrieve posts from</p>               |
| page      | <p>number</p>      |  <p>Which page of posts to retrieve</p>               |
| limit      | <p>mixed</p>      |  <p>Number indicating how many posts to retrieve per page. Also accepts string 'all' to retrieve all posts</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| posts      | <p>array</p>      |  <p>Array containing posts for particular page and thread</p>               |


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
## User Post Count

<p>Retrieves the number of posts created by a particular user.</p> 

```  GET ``` ``` /posts/user/:username/count ```






### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The username of the user's post count to retrieve</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>Number of posts created by this user</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an issue retrieving the post count</p>               |
## Update

<p>Used to update a post.</p> 

```  POST ``` ``` /posts/:id ```


Permissions: User (Post's Author)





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

## (Admin) Count Post Report Notes

<p>Used to count how many post moderation report notes there are for a particular report. This is used to determine how many pages to show for paginating through report notes.</p> 

```  GET ``` ``` /admin/reports/postnotes/:postReportId/count ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| postReportId      | <p>string</p>      |  <p>The unique id of the post report to retrieve notes for</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of post report notes for the provided post report id</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the post report notes count.</p>               |
## (Admin) Count Post Reports

<p>Used to count how many post moderation reports there are. This is used to determine how many pages to show for paginating through reports.</p> 

```  GET ``` ``` /admin/reports/posts/count ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| status      | <p>string</p>      | **optional** <p>The status of the post reports you want a count for</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of post reports</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the post report count.</p>               |
## (Admin) Count User Report Notes

<p>Used to count how many user moderation report notes there are for a particular report. This is used to determine how many pages to show for paginating through report notes.</p> 

```  GET ``` ``` /admin/reports/usernotes/:userReportId/count ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userReportId      | <p>string</p>      |  <p>The unique id of the user report to retrieve notes for</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of user report notes for the provided user report id</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the user report notes count.</p>               |
## (Admin) Count User Reports

<p>Used to count how many user moderation reports there are. This is used to determine how many pages to show for paginating through reports.</p> 

```  GET ``` ``` /admin/reports/users/count ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| status      | <p>string</p>      | **optional** <p>The status of the user reports you want a count for</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of user reports</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the user report count.</p>               |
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



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| postReports      | <p>object[]</p>      |  <p>An array of post reports. Sort order varies depending on the query parameters passed in.</p>               |
| postReports.id      | <p>string</p>      |  <p>The unique id of the post report</p>               |
| postReports.status      | <p>string</p>      |  <p>The status of the post report</p>               |
| postReports.reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user who reviewed the post report</p>               |
| postReports.offender_ban_expiration      | <p>timestamp</p>      |  <p>If the user is banned, the expiration of their ban</p>               |
| postReports.offender_post_id      | <p>string</p>      |  <p>The unique id of the offending post</p>               |
| postReports.offender_thread_id      | <p>string</p>      |  <p>The unique id of the offending post's thread</p>               |
| postReports.offender_title      | <p>string</p>      |  <p>The title of the offending post</p>               |
| postReports.offender_created_at      | <p>timestamp</p>      |  <p>Timestamp of the offending post was created</p>               |
| postReports.offender_author_created_at      | <p>timestamp</p>      |  <p>Timestamp of the offending post's author created date</p>               |
| postReports.offender_author_username      | <p>string</p>      |  <p>The username of the offending post's author</p>               |
| postReports.offender_author_email      | <p>string</p>      |  <p>The email of the user who created the offending post</p>               |
| postReports.offender_author_id      | <p>string</p>      |  <p>The unique id of the offending post's author</p>               |
| postReports.reporter_reason      | <p>string</p>      |  <p>The reason for the report</p>               |
| postReports.reporter_user_id      | <p>string</p>      |  <p>The unique id of the reporting user</p>               |
| postReports.reporter_username      | <p>string</p>      |  <p>The username of the reporting user</p>               |
| postReports.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was created</p>               |
| postReports.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the post report was last updated</p>               |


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
| limit      | <p>mixed</p>      |  <p>The number of post report notes to retrieve per page</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| postReportNotes      | <p>object[]</p>      |  <p>An array of post report note objects.</p>               |
| postReportNotes.id      | <p>string</p>      |  <p>The unique id of the post report note</p>               |
| postReportNotes.report_id      | <p>string</p>      |  <p>The unique id of the post report this note is for</p>               |
| postReportNotes.user_id      | <p>string</p>      |  <p>The unique id of the user who left the note</p>               |
| postReportNotes.avatar      | <p>string</p>      |  <p>The URL to the avatar of the user who left the note</p>               |
| postReportNotes.note      | <p>string</p>      |  <p>The note message that was left on the report</p>               |
| postReportNotes.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was created</p>               |
| postReportNotes.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was last updated</p>               |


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



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userReports      | <p>object[]</p>      |  <p>An array of user reports. Sort order varies depending on the query parameters passed in.</p>               |
| userReports.id      | <p>string</p>      |  <p>The unique id of the user report</p>               |
| userReports.status      | <p>string</p>      |  <p>The status of the user report</p>               |
| userReports.reviewer_user_id      | <p>string</p>      |  <p>The unique id of the user who reviewed the user report</p>               |
| userReports.offender_ban_expiration      | <p>timestamp</p>      |  <p>If the user is banned, the expiration of their ban</p>               |
| userReports.offender_created_at      | <p>timestamp</p>      |  <p>When the offending user created their account</p>               |
| userReports.offender_email      | <p>string</p>      |  <p>The email of the offending user</p>               |
| userReports.offender_user_id      | <p>string</p>      |  <p>The unique id of the offending user</p>               |
| userReports.offender_username      | <p>string</p>      |  <p>The username of the offending user</p>               |
| userReports.reporter_reason      | <p>string</p>      |  <p>The reason for the report</p>               |
| userReports.reporter_user_id      | <p>string</p>      |  <p>The unique id of the reporting user</p>               |
| userReports.reporter_username      | <p>string</p>      |  <p>The username of the reporting user</p>               |
| userReports.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was created</p>               |
| userReports.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user report was last updated</p>               |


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
| limit      | <p>mixed</p>      |  <p>The number of user report notes to retrieve per page</p>               |
| desc      | <p>boolean</p>      |  <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| userReportNotes      | <p>object[]</p>      |  <p>An array of user report note objects.</p>               |
| userReportNotes.id      | <p>string</p>      |  <p>The unique id of the user report note</p>               |
| userReportNotes.report_id      | <p>string</p>      |  <p>The unique id of the user report this note is for</p>               |
| userReportNotes.user_id      | <p>string</p>      |  <p>The unique id of the user who left the note</p>               |
| userReportNotes.avatar      | <p>string</p>      |  <p>The URL to the avatar of the user who left the note</p>               |
| userReportNotes.note      | <p>string</p>      |  <p>The note message that was left on the report</p>               |
| userReportNotes.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was created</p>               |
| userReportNotes.updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the report note was last updated</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was an error retrieving the user report notes</p>               |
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
# Settings

## (Admin) Find

<p>Used to fetch all web app settings. Allows admins to grab settings defined in config.js</p> 

```  GET ``` ``` /admin/settings ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| config      | <p>object</p>      |  <p>See config.js in the root of the project</p>               |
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
## Website Configurations

<p>Used to fetch website settings such as the logo, favicon, website description/title and keywords</p> 

```  GET ``` ``` /settings/web ```







### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| title      | <p>string</p>      |  <p>The title of the website</p>               |
| description      | <p>string</p>      |  <p>The description text for the website</p>               |
| keywords      | <p>string</p>      |  <p>Keywords to be used in the metatags of the website</p>               |
| favicon      | <p>string</p>      |  <p>URL for the favicon image</p>               |
| logo      | <p>string</p>      |  <p>URL for the forums logo image</p>               |
# Threads

## Create

<p>Used to create a new thread.</p> 

```  POST ``` ``` /threads ```


Permissions: User





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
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
## Find

<p>Used to find an existing thread.</p> 

```  GET ``` ``` /threads/:id ```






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
## Import

<p>Used to import an existing thread. Currently only SMF is supported.</p> 

```  POST ``` ``` /threads/import ```


Permissions: Super Administrator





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
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was updated</p>               |
| imported_at      | <p>timestamp</p>      |  <p>Timestamp of when the thread was imported</p>               |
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
| InternalServerError      | <p>There was an issue importing the thread</p>               |
## Lock

<p>Used to lock a thread and prevent any additional posts.</p> 

```  GET ``` ``` /threads/:id/lock ```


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

```  GET ``` ``` /threads/:id/move ```


Permissions: Super Administrator, Administrator, Global Moderator, Moderator





### Parameter

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The unique id of the thread to sticky</p>               |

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
## Sticky

<p>Used to sticky a thread. This will cause the thread to show up at the top of the board it's posted within.</p> 

```  GET ``` ``` /threads/:id/sticky ```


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
# Users

## (Admin) Add Roles

<p>Used to add a role or roles to a user. This allows Administrators to add new (Super) Administrators and (Global) Moderators.</p> 

```  PUT ``` ``` /admin/users/roles/add ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The unique id of the user to grant the role to</p>               |
| roles      | <p>string[]</p>      |  <p>An array of the roles you would like to add to the user</p>               |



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
## (Admin) Count Administrators

<p>This allows Administrators to get a count of how many admin users are registered. This is used in the admin panel for paginating through admin users.</p> 

```  GET ``` ``` /admin/users/admins/count ```


Permissions: Super Administrator, Administrator






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of admin users registered</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error calculating the admin user count</p>               |
## (Admin) Count Moderators

<p>This allows Administrators to get a count of how many mod users are registered. This is used in the admin panel for paginating through mod users.</p> 

```  GET ``` ``` /admin/users/moderators/count ```


Permissions: Super Administrator, Administrator






### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of mod users registered</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error calculating the mod user count</p>               |
## (Admin) Count Users

<p>This allows Administrators to get a count of how many users are registered. This is used in the admin panel for paginating through users.</p> 

```  GET ``` ``` /admin/users/count ```


Permissions: Super Administrator, Administrator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| filter      | <p>string</p>      | **optional** <p>If banned is passed in, route will return count of banned users.</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| count      | <p>number</p>      |  <p>The number of users registered given the passed in parameters</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error calculating the user count</p>               |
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
## Import

<p>Import a user from an existing forum. Currently only SMF is supported</p> 

```  POST ``` ``` /users/import ```


Permissions: Super Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username      | <p>string</p>      |  <p>The user's username</p>               |
| email      | <p>string</p>      | **optional** <p>The user's email</p>               |
| name      | <p>string</p>      | **optional** <p>The user's name</p>               |
| website      | <p>string</p>      | **optional** <p>URL to user's website</p>               |
| btcAddress      | <p>string</p>      | **optional** <p>User's bitcoin wallet address</p>               |
| gender      | <p>string</p>      | **optional** <p>The user's gender</p>               |
| dob      | <p>string</p>      | **optional** <p>String version of the user's dob</p>               |
| location      | <p>string</p>      | **optional** <p>The user's geographical location</p>               |
| language      | <p>string</p>      | **optional** <p>The user's native language</p>               |
| position      | <p>string</p>      | **optional** <p>The user's position title</p>               |
| raw_signature      | <p>string</p>      | **optional** <p>The user's signature as it was entered in the editor by the user</p>               |
| avatar      | <p>string</p>      | **optional** <p>URL to the user's avatar</p>               |
| created_at      | <p>date</p>      |  <p>Date that the user's account was created</p>               |
| updated_at      | <p>date</p>      |  <p>Date that the user's account was last updated</p>               |
| smf      | <p>object</p>      |  <p>Object containing the user's legacy SMF data</p>               |
| smf.ID_MEMBER      | <p>number</p>      |  <p>The user's legacy smf id</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| id      | <p>string</p>      |  <p>The user's unique id</p>               |
| username      | <p>string</p>      |  <p>The user's username</p>               |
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
| avatar      | <p>string</p>      | **optional** <p>URL to the user's avatar</p>               |
| created_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was created</p>               |
| updated_at      | <p>timestamp</p>      |  <p>Timestamp of when the user's account was last updated</p>               |
| smf      | <p>object</p>      |  <p>Object containing the user's legacy SMF data</p>               |
| smf.ID_MEMBER      | <p>number</p>      |  <p>The user's legacy smf id</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error importing the user</p>               |
## (Admin) Page Admins

<p>This allows Administrators to page through all registered admins.</p> 

```  GET ``` ``` /admin/users/admins ```


Permissions: Super Administrator, Administrator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      | **optional** <p>The page of registered admin users to retrieve</p>               |
| limit      | <p>number</p>      | **optional** <p>The number of admin users to retrieve per page</p>               |
| field      | <p>string</p>      | **optional** <p>The db field to sort the results by</p>               |
| desc      | <p>boolean</p>      | **optional** <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| admins      | <p>object[]</p>      |  <p>An array of admin user objects</p>               |
| admins.user_id      | <p>string</p>      |  <p>The unique id of the user</p>               |
| admins.username      | <p>string</p>      |  <p>The username of the user</p>               |
| admins.email      | <p>string</p>      |  <p>The email of the user</p>               |
| admins.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the admin user was created</p>               |
| admins.roles      | <p>string[]</p>      |  <p>An array containing the admin roles the user has</p>               |
| admins.roles.name      | <p>string</p>      |  <p>The string name of the role</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error retrieving the admins</p>               |
## (Admin) Page Mods

<p>This allows Administrators to page through all registered mods.</p> 

```  GET ``` ``` /admin/users/moderators ```


Permissions: Super Administrator, Administrator





### Query

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| page      | <p>number</p>      | **optional** <p>The page of registered mod users to retrieve</p>               |
| limit      | <p>number</p>      | **optional** <p>The number of mod users to retrieve per page</p>               |
| field      | <p>string</p>      | **optional** <p>The db field to sort the results by</p>               |
| desc      | <p>boolean</p>      | **optional** <p>Boolean indicating whether or not to sort the results in descending order</p>               |



### Success 200

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| mods      | <p>object[]</p>      |  <p>An array of mod user objects</p>               |
| mods.user_id      | <p>string</p>      |  <p>The unique id of the user</p>               |
| mods.username      | <p>string</p>      |  <p>The username of the user</p>               |
| mods.email      | <p>string</p>      |  <p>The email of the user</p>               |
| mods.created_at      | <p>timestamp</p>      |  <p>Timestamp of when the mod user was created</p>               |
| mods.roles      | <p>string[]</p>      |  <p>An array containing the mod roles the user has</p>               |
| mods.roles.name      | <p>string</p>      |  <p>The string name of the role</p>               |


### Error 500

| Name    | Description                          |
|---------|--------------------------------------|
| InternalServerError      | <p>There was error retrieving the mods</p>               |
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
## (Admin) Remove Roles

<p>Used to remove a role or roles to a user. This allows Administrators to remove roles from an account.</p> 

```  PUT ``` ``` /admin/users/roles/remove ```


Permissions: Super Administrator, Administrator





### Payload

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| user_id      | <p>string</p>      |  <p>The unique id of the user to grant the role to</p>               |
| roles      | <p>string[]</p>      |  <p>An array of the roles you would like to remove from the user</p>               |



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
