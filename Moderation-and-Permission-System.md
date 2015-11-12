# Permission and ACLs System

The Permission and ACLs System consists of three parts:
* Permissions
* User roles
* Route ACL

A permission is a either a boolean or a JavaScript object that defines whether or not this role 
```
boards: {
  viewUncategorized: {
some: true },
  find: true,
  all: true,
  allCategories: true
},
```


A user role is basically a collection of permissions tied together under a specific name or lookup value. It also includes other properties like id, description, and priority. This allows the role to be searched for efficiently and to be ranked as needed.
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
  conversations: {
    create: true,
    messages: true
  },
  messages: {
    create: true,
    latest: true,
    findUser: true,
    delete: true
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
  reports: {
    createUserReport: true,
    createPostReport: true,
    createMessageReport: true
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

A route ACL is a JavaScript object that links a permission to a route. 

```
exports.allCategories = {
  auth: { mode: 'try', strategy: 'jwt' },
  plugins: { acls: 'boards.allCategories' },
  handler: function(request, reply) {
    return reply(db.boards.allCategories());
  }
};
```

The permission system in Epochtalk is unique because the permission itself is a first class citizen. What this means is that although a permission can belong to a user role, the permission is what ultimately decided whether a user can access that endpoint or not. Each route on the Epochtalk server has it's own designation that tells the ACL system which permission to use.

For example given the following route and a user with the 'users' role:

```
exports.allCategories = {
  auth: { mode: 'try', strategy: 'jwt' },
  plugins: { acls: 'boards.allCategories' },
  handler: function(request, reply) {
    return reply(db.boards.allCategories());
  }
};
```

On the line that starts with ```plugins:``` there's a acls: property that tells the ACL system to use the 'boards.allCategories' permission to figure out whether a user can access this particular route or not. The user that's accessing this route will have anywhere from one to all roles attached to it. 



 