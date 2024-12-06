Access to spotlight is managed via a table `roles` (`Spotlight::Role`) in the database. 

You can elevate a user to a site-wide super admin by granting this role:

```
user = User.first
user.superadmin?
# => false

user.roles.create(role: 'admin', resource: Spotlight::Site.instance)
user.superadmin?
# => true
```