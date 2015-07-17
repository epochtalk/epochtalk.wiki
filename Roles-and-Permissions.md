##Roles and Permissions Design for Epochtalk (WIP)

### Table of Contents
* [Permissions Grid](#permissions-grid)
* [Default Roles w/ Permissions Grid](#default-roles-w-permissions-grid)
	* [Super Administrator](#super-administrator)
	* [Administrator](#administrator)
	* [Global Moderator](#global-moderator)
	* [Moderator](#moderator)
	* [User](#user)
	* [Vistor (No Role)](#vistor-no-role)
* [Special Considerations](#special-considerations)
	* [How to Restrict Access to Boards Based on Role](#how-to-restrict-access-to-boards-based-on-role)
	* [How to Restrict Actions Performed on Users with Higher Roles](#how-to-restrict-actions-performed-on-users-with-higher-roles)
	* [How to Implement Customizeable Roles in the Future](#how-to-implement-customizeable-roles-in-the-future)
	* [How to Implement User Groups in the Future](#how-to-implement-user-groups-in-the-future)
	
##Permissions Grid

|                  |Read|Create|Edit|Edit Others|Delete|
|------------------|:--:|:----:|:--:|:---------:|:----:|
|**Categories**    |    |      |    |    N/A    |      |
|**Boards**        |    |      |    |    N/A    |      |
|**Threads**       |    |      |    |           |      |
|**Posts**         |    |      |    |           |      |
|**Reports**       |    |      |    |           | N/A  |
|**Report Notes**  |    |      |    |    N/A    | N/A  |
|**Forum Settings**|    |      |    |    N/A    | N/A  |


##Default Roles w/ Permissions Grid

###Super Administrator

###Administrator

###Global Moderator

###Moderator

###User

###Visitor (No Role)


##Special Considerations

###How to Restrict Access to Boards Based on Role
This section discusses how we plan to handle restricting access to boards based on a user's role.


###How to Restrict Actions Performed on Users with Higher Roles
This section discusses how we plan on restricting users of the same/higher roles from modifying content created by each other.

###How to Implement Customizeable Roles in the Future
This section discusses how we plan to implement customizeable roles which can be assigned to users. This includes plans for how to set custom permissions on a newly created role.


###How to Implement User Groups in the Future
Currently Epochtalk only provides users with five set roles and one implied role:

1. Super Administrator
2. Administrator
3. Global Moderator
4. Moderator
5. User
6. Visitor (**Implied**)

This section discusses how we plan to handle implementing custom groups which have permissions capabilities much like roles do. Groups will allow for the grouping many users into a permission set without having to manage each user's permissions individually. 