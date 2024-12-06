Access to spotlight is managed via a table `roles` (`Spotlight::Role`) in the database. 

You can elevate a user to a site-wide super admin by granting this role:

```ruby
user = User.first
user.superadmin?
# => false

user.roles.create(role: 'admin', resource: Spotlight::Site.instance)
user.superadmin?
# => true
```

Other access is granted per-exhibit.

```ruby
exhibit = Spotlight::Exhibit.first
user.roles.create(role: 'admin', resource: exhibit)
```

The available roles are in `Spotlight::Engine.config.exhibit_roles`
```ruby
Spotlight::Engine.config.exhibit_roles
# => ["admin", "curator", "viewer"]
```