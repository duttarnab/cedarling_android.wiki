```
permit(
    principal in User,
    action == Action::"ViewMenu",
    resource in MenuItem
)
when {
    principal.roles.permissions.menuItems contains resource
};
```


```
namespace Jans {
entity id_token = {"aud": String,"iss": String, "sub": String};
entity Role = { permissions: set<Permission> };
entity User in [Role] = { roles: set<Role> };
entity Permission = { menuItems: set<MenuItem> }; // Permissions control menu items
entity MenuItem; // Represents UI menu items

entity Access_token = {"aud": String,"iss": String, "jti": String, "client_id": String};
entity Workload = {};

entity Issue = {};

//actions
    action Read appliesTo {
        principal: [Workload, User, Role],
        resource: [Issue],
        context: {}
    };
    action Update appliesTo {
        principal: [Workload, User, Role],
        resource: [Issue],
        context: {}
    };
    action Delete appliesTo {
        principal: [Workload, User, Role],
        resource: [Issue],
        context: {}
    };
}
```