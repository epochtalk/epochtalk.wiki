# Permission and ACLs System

The Permission and ACLs System consists of three parts:
* Permissions
* User roles
* Route ACL

### Permissions ###

A permission is a either a boolean or a JavaScript object that defines whether an action to a model is allowed. If the permission is a boolean, it represents the user's ability to perform that action. A shortcut to a _false_ boolean would be to not include it at all since this is equivalent to a falsy value in JavaScript. If the permission is a JavaScript object, it could be any of 4 different properties: some, all, lowerPriority, and samePriority. There could be more than one property as well.

**Some** will defer further processing of the action until more information is gather from the system. A good example of this is the ```posts.privilegedUpdate``` permission, a some property on this permission signals the system to ask if the user can edit the post or not. In this situation, it'll see if the actionable user is a moderator of the board in which this post resides before allowing the user to update the post. Some is needed for this permission because if it was set to _true_, the actionable user could update any post.

**All** will allow any user with this permission to unilaterally access the action of a model regardless of any outside information. This is synonymous to the _true_ boolean. The **all** property was included as a counterpart to the **some** property for the situation where an actionable user could update any post. 

**LowerPriority** will also defer further processing of the action but will specifically ask the system to check if the actionable user's role has a higher priority than the user the actionable user is pressing upon. A good example of this is the ```adminUsers.privilegedUpdate``` permission, a lowerPriority on this permission will check if the priority of the actionable user is more privileged than that of the user it's trying to update. This allows moderators to update the profile of regular users but not admins or other moderators. 

**SamePriority** is the same as it's counterpart, **lowerPriority** but allows the action to be carried out against users with the same level of privilege. 

Example Permission:

```
users: {
  privilegedDeactivate: {
    lowerPriority: true
  },
  privilegedReactivate: {
    lowerPriority: true
  },
  privilegedDelete: {
    lowerPriority: true
  },
  viewDeleted: true,
  update: true,
  find: true,
  deactivate: true,
  reactivate: true,
  delete: true
}
```

### User Roles ###

A user role is basically a collection of permissions tied together under a specific name or lookup value. It also includes other properties like id, description, hightlightColor, and priority. This allows the role to be searched for efficiently and to be ranked as needed. The highlightColor specifically designates which color a user's post should be highlighted with. This allows for posts from admins and others to be highly visible throughout the forum.  

One thing to note is that although this document and other refer to one priority having a higher or more privileged than another role's priority, role priorities are actually zero based with zero having the "highest" value. Thus ```priority: 0``` is the highest priority and ```priority: (1 - inifinity)``` are all lower than ```priority: 0```.

Example role:
```
roles.user = {
  id: 'edcd8f77-ce34-4433-ba85-17f9b17a3b60',
  name: 'User',
  description: 'Standard account with access to create threads and post',
  lookup: 'user',
  priority: 4,
  // ACLs
  boards: {
    find: true,
    allCategories: true
  },
  posts: {
    create: true,
    find: true,
    byThread: true,
    update: true,
    delete: true,
    undelete: true,
    pageByUser: true
  },
  threads: {
    create: true,
    byBoard: true,
    viewed: true,
    title: true,
    lock: true
  },
  users: {
    update: true,
    find: true,
    deactivate: true,
    reactivate: true
  }
};
```

### Route ACL ###

A route ACL is a JavaScript object that links a permission to a route. For example: 

Example route ACL:

```
// - /api/boards route
exports.allCategories = {
  auth: { mode: 'try', strategy: 'jwt' },
  plugins: { acls: 'boards.allCategories' },
  handler: function(request, reply) {
    return reply(db.boards.allCategories());
  }
};
```

In the example above, the plugins property holds an acl property. The acl property is the permission lookup the system uses to find the permission on the user. ```boards.allCategories``` is short-hand for the allCategories property on the boards permission object in the sample below:

```
boards: {
  find: true,
  allCategories: true
},
```

### How the system works: ###

The permission system in Epochtalk is unique because the permission itself is a first class citizen. What this means is that although a permission can belong to a user role, the permission is what ultimately decided whether a user can access that endpoint or not. The user's role itself is just a specific grouping of these permissions. 

The system was designed with this in mind and thus each API endpoint, or route, will have a specific permission linked to it. This permission is then checked against the user to see if the given action is allowed. The significances of this is that permissions can be added to or removed from roles with very little effort. This essentially allows the administrator to build a role with as much or as little functionality as needed. Roles themselves can be stacked on users so a user could be a user, a moderator, and an administrator all at once. In the end, all the permissions will be compared against each other and all those that return _true_ will be assigned to the user. 

Given a user with a user role and an administrator role attached to it, this user will have all the abilities of an administrator because the administrator role has all the roles of a user plus more. Inversely, if there was a role that took away a permission and another role that added that same permission back, the user will end up having that permission because at least one of the roles enables that permission. 

### End to End example ###

Given the route: 
```
// - /api/boards route
exports.allCategories = {
  auth: { mode: 'try', strategy: 'jwt' },
  plugins: { acls: 'boards.allCategories' },
  handler: function(request, reply) {
    return reply(db.boards.allCategories());
  }
};
```

And a user with a user role with the following permission sets:
```
// users role
boards: {
  find: true,
  allCategories: true
},
```

```
// custom role 
boards: {
  find: true,
  allCategories: true
},
```

The ```boards.allCategories``` permission is retrieved from the route during the 'onPostAuth' event which occurs after the user is authenticated but before the route logic is executed. At the same time, a composition of all the roles for this user is made in array format. 

```
// the roles composition
['users', 'custom']
```

For each role, the ```boards.allCategories``` permission is pulled from each role. 

```
// the boards.allCategories value from each role
[true, undefined]
```

Then, all values in the array is checked for truthiness, which resolves to _true_. Because the final value is true, the route will continue to process the route logic. If the value had resolved to _false_, then an error would have been thrown and all further processing would be halted. The error is then returned to the user. 


## Moderation ##

The Moderation system is a separate system but functionally tied to the Permission system. The moderation system is essentially a table that keeps track of which users are moderators for specific boards. Under the 'Management' tab in the admin view, each board has a icon that allows the administrator to add a user to the board as a moderator. 

Although this adds the user to the list of moderators for a particular board, it **does not** assign the moderator permission set to the user. This must be done manually for now. The main reason for this is because the permission system no longer relies on a specific "moderator" role name. Thus it is difficult for the system to figure out which role to assign to new moderators, especially if there are multiple "moderator" type roles in the system. 

The shining light out of all of this is that if an administrator does add a user to the list of moderators to a board but that user doesn't not have any moderation like permissions, the user is informed and a link to the permission page is also shown. 