```
namespace Jans {
entity id_token = {"aud": String,"iss": String, "sub": String};
entity Role = { permissions: set<Permission> };
entity User in [Role] = { roles: set<Role> };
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