### Table of Contents
* [Permissions Grid](#permissions-grid)
* [Default Roles w/ Permissions Grid](#default-roles-w-permissions-grid)
  * [Super Administrator](#super-administrator)
  * [Administrator](#administrator)
  * [Global Moderator](#global-moderator)
  * [Moderator](#moderator)
  * [User](#user)
  * [Visitor (No Role)](#visitor-no-role)
* [Special Considerations](#special-considerations)
  * [How to Restrict Access to Boards Based on Role](#how-to-restrict-access-to-boards-based-on-role)
  * [How to Restrict Actions Performed on Users with Higher Roles](#how-to-restrict-actions-performed-on-users-with-higher-roles)
  * [How to Implement Customizable Roles in the Future](#how-to-implement-customizable-roles-in-the-future)
  * [How to Implement User Groups in the Future](#how-to-implement-user-groups-in-the-future)
  
##Permissions Grid

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    |    |      |    |      |    `N/A`    |
|**Boards**        |    |      |    |      |    `N/A`    |
|**Threads**       |    |      |    |      |             |
|**Posts**         |    |      |    |      |             |
|**Users**         |    |      |    |      |             |
|**User's Roles**  |    |`N/A` |    |`N/A` |             |
|**Reports**       |    |      |    |`N/A` |             |
|**Report Notes**  |    |      |    |`N/A` |    `N/A`    |
|**Forum Settings**|    |`N/A` |    |`N/A` |    `N/A`    |


##Default Roles w/ Permissions Grid
Overview of default user roles provided with a stock installation of Epochtalk.

###Super Administrator
Allows Full Access, can manipulate all features of the forum, modify any model.

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    | 𐄂  |  𐄂   | 𐄂  | 𐄂    |   `N/A`     |
|**Boards**        | 𐄂  |  𐄂   | 𐄂  | 𐄂    |   `N/A`     |
|**Threads**       | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Posts**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Users**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**User's Roles**  | 𐄂  |`N/A` | 𐄂  |`N/A` |    𐄂        |
|**Reports**       | 𐄂  |  𐄂   | 𐄂  |`N/A` |    𐄂        |
|**Report Notes**  | 𐄂  |  𐄂   | 𐄂  |`N/A` |   `N/A`     |
|**Forum Settings**| 𐄂  |`N/A` | 𐄂  |`N/A` |   `N/A`     |

###Administrator
Similar to Super Admininistrator, but restricts access to Forum Settings. Cannot modify Super Administrators or Website/Forum configurations.

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    | 𐄂  |  𐄂   | 𐄂  | 𐄂    |   `N/A`     |
|**Boards**        | 𐄂  |  𐄂   | 𐄂  | 𐄂    |   `N/A`     |
|**Threads**       | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Posts**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Users**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**User's Roles**  | 𐄂  |`N/A` | 𐄂  |`N/A` |    𐄂        |
|**Reports**       | 𐄂  |  𐄂   | 𐄂  |`N/A` |    𐄂        |
|**Report Notes**  | 𐄂  |  𐄂   | 𐄂  |`N/A` |   `N/A`     |
|**Forum Settings**|    |`N/A` |    |`N/A` |   `N/A`     |

###Global Moderator
Allows moderation of all boards on forum. 

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    | 𐄂  |      |    |      |   `N/A`     |
|**Boards**        | 𐄂  |      |    |      |   `N/A`     |
|**Threads**       | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Posts**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Users**         | 𐄂  |  𐄂   | 𐄂  |      |             |
|**User's Roles**  | 𐄂  |`N/A` |    |`N/A` |             |
|**Reports**       | 𐄂  |  𐄂   | 𐄂  |`N/A` |    𐄂        |
|**Report Notes**  | 𐄂  |  𐄂   | 𐄂  |`N/A` |   `N/A`     |
|**Forum Settings**|    |`N/A` |    |`N/A` |   `N/A`     |


###Moderator
Allows moderation of specific boards of the forum.

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    | 𐄂  |      |    |      |   `N/A`     |
|**Boards**        | 𐄂  |      |    |      |   `N/A`     |
|**Threads**       | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Posts**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |    𐄂        |
|**Users**         | 𐄂  |  𐄂   | 𐄂  |      |             |
|**User's Roles**  | 𐄂  |`N/A` |    |`N/A` |             |
|**Reports**       | 𐄂  |  𐄂   | 𐄂  |`N/A` |    𐄂        |
|**Report Notes**  | 𐄂  |  𐄂   | 𐄂  |`N/A` |   `N/A`     |
|**Forum Settings**|    |`N/A` |    |`N/A` |   `N/A`     |

###User
Allows for content creation on the forum.

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    | 𐄂  |      |    |      |   `N/A`     |
|**Boards**        | 𐄂  |      |    |      |   `N/A`     |
|**Threads**       | 𐄂  |  𐄂   | 𐄂  | 𐄂    |             |
|**Posts**         | 𐄂  |  𐄂   | 𐄂  | 𐄂    |             |
|**Users**         | 𐄂  |  𐄂   | 𐄂  |      |             |
|**User's Roles**  | 𐄂  |`N/A` |    |`N/A` |             |
|**Reports**       |    |  𐄂   |    |`N/A` |             |
|**Report Notes**  |    |      |    |`N/A` |   `N/A`     |
|**Forum Settings**|    |`N/A` |    |`N/A` |   `N/A`     |

###Visitor (No Role)
Read only access to the forum.

|                  |Read|Create|Edit|Delete|Modify Others|
|------------------|:--:|:----:|:--:|:----:|:-----------:|
|**Categories**    | 𐄂  |      |    |      |   `N/A`     |
|**Boards**        | 𐄂  |      |    |      |   `N/A`     |
|**Threads**       | 𐄂  |      |    |      |             |
|**Posts**         | 𐄂  |      |    |      |             |
|**Users**         | 𐄂  |  𐄂   |    |      |             |
|**User's Roles**  | 𐄂  |`N/A` |    |`N/A` |             |
|**Reports**       |    |      |    |`N/A` |             |
|**Report Notes**  |    |      |    |`N/A` |   `N/A`     |
|**Forum Settings**|    |`N/A` |    |`N/A` |   `N/A`     |

##Special Considerations

###How to Restrict Access to Boards Based on Role
This section discusses how we plan to handle restricting access to boards based on a user's role.


###How to Restrict Actions Performed on Users with Higher Roles
This section discusses how we plan on restricting users of the same/higher roles from modifying content created by each other.

###How to Implement Customizable Roles in the Future
This section discusses how we plan to implement customizable roles which can be assigned to users. This includes plans for how to set custom permissions on a newly created role.


###How to Implement User Groups in the Future
Currently Epochtalk only provides users with five set roles and one implied role:

1. Super Administrator
2. Administrator
3. Global Moderator
4. Moderator
5. User
6. Visitor (**Implied**)

This section discusses how we plan to handle implementing custom groups which have permissions capabilities much like roles do. Groups will allow for the grouping many users into a permission set without having to manage each user's permissions individually. 