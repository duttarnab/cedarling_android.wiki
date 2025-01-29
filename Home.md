```
permit(
    principal in User,
    action == Action::"Read",
    resource in MenuItem
)
when {
    principal.roles.permissions.menuItems contains resource
};
```


```
namespace Jans {
entity id_token = {"aud": String,"iss": String, "sub": String};
entity Access_token = {"aud": String,"iss": String, "jti": String, "client_id": String};
entity Userinfo_token = { "permissions": set<String>, "role": set<String>, sub: String };
entity Role = { permissions: set<Permission> };
entity User in [Role] = { roles: set<Role> };
entity Permission = { menuItems: set<MenuItem> }; // Permissions control menu items
entity MenuItem; // Represents UI menu items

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

```
{
    "cedar_version": "v4.0.0",
    "policy_stores": {
        "gICAgcHJpbmNpcGFsIGlz": {
            "name": "Jans",
            "description": "",
            "policies": {
                "840da5d85403f35ea76519ed1a18a33989f855bf1cf8": {
                    "description": "simple policy example for principal user",
                    "creation_date": "2024-09-20T17:22:39.996050",
                    "policy_content": "cGVybWl0KAogICAgcHJpbmNpcGFsIGluIFVzZXIsCiAgICBhY3Rpb24gPT0gQWN0aW9uOjoiUmVhZCIsCiAgICByZXNvdXJjZSBpbiBNZW51SXRlbQopCndoZW4gewogICAgcHJpbmNpcGFsLnJvbGVzLnBlcm1pc3Npb25zLm1lbnVJdGVtcyBjb250YWlucyByZXNvdXJjZQp9Ow=="
                }
            },
            "trusted_issuers": {
                "595426354a058891fa795ba3d5109af177c684ab5875": {
                    "name": "Jans",
                    "description": "Janssen",
                    "openid_configuration_endpoint": "https://admin-ui-test.gluu.org/.well-known/openid-configuration",
                    "access_tokens": {
                        "trusted": true,
                        "principal_identifier": "jti"
                    },
                    "id_tokens": {},
                    "userinfo_tokens": {
                        "user_id": "sub",
                        "role_mapping": "role",
                        "claim_mapping": {
                            "email": {
                                "parser": "regex",
                                "type": "Jans::email_address",
                                "regex_expression": "^(?P<UID>[^@]+)@(?P<DOMAIN>.+)$",
                                "UID": {
                                    "attr": "uid",
                                    "type": "String"
                                },
                                "DOMAIN": {
                                    "attr": "domain",
                                    "type": "String"
                                }
                            },
                            "profile": {
                                "parser": "regex",
                                "type": "Jans::Url",
                                "regex_expression": "(?x) ^(?P<SCHEME>[a-zA-Z][a-zA-Z0-9+.-]*):\\/\\/(?P<HOST>[^\\/:\\#?]+)(?::(?<PORT>\\d+))?(?P<PATH>\\/[^?\\#]*)?(?:\\?(?P<QUERY>[^\\#]*))?(?:(?P<FRAGMENT>.*))?/gm",
                                "SCHEME": {
                                    "attr": "scheme",
                                    "type": "String"
                                },
                                "HOST": {
                                    "attr": "host",
                                    "type": "String"
                                },
                                "PORT": {
                                    "attr": "port",
                                    "type": "String"
                                },
                                "PATH": {
                                    "attr": "path",
                                    "type": "String"
                                },
                                "QUERY": {
                                    "attr": "query",
                                    "type": "String"
                                },
                                "FRAGMENT": {
                                    "attr": "fragment",
                                    "type": "String"
                                }
                            }
                        }
                    },
                    "tx_tokens": {}
                }
            },
            "schema": "bmFtZXNwYWNlIEphbnMgewplbnRpdHkgaWRfdG9rZW4gPSB7ImF1ZCI6IFN0cmluZywiaXNzIjogU3RyaW5nLCAic3ViIjogU3RyaW5nfTsKZW50aXR5IFJvbGUgPSB7IHBlcm1pc3Npb25zOiBzZXQ8UGVybWlzc2lvbj4gfTsKZW50aXR5IFVzZXIgaW4gW1JvbGVdID0geyByb2xlczogc2V0PFJvbGU+IH07CmVudGl0eSBQZXJtaXNzaW9uID0geyBtZW51SXRlbXM6IHNldDxNZW51SXRlbT4gfTsgLy8gUGVybWlzc2lvbnMgY29udHJvbCBtZW51IGl0ZW1zCmVudGl0eSBNZW51SXRlbTsgLy8gUmVwcmVzZW50cyBVSSBtZW51IGl0ZW1zCgplbnRpdHkgQWNjZXNzX3Rva2VuID0geyJhdWQiOiBTdHJpbmcsImlzcyI6IFN0cmluZywgImp0aSI6IFN0cmluZywgImNsaWVudF9pZCI6IFN0cmluZ307CmVudGl0eSBXb3JrbG9hZCA9IHt9OwoKZW50aXR5IElzc3VlID0ge307CgovL2FjdGlvbnMKICAgIGFjdGlvbiBSZWFkIGFwcGxpZXNUbyB7CiAgICAgICAgcHJpbmNpcGFsOiBbV29ya2xvYWQsIFVzZXIsIFJvbGVdLAogICAgICAgIHJlc291cmNlOiBbSXNzdWVdLAogICAgICAgIGNvbnRleHQ6IHt9CiAgICB9OwogICAgYWN0aW9uIFVwZGF0ZSBhcHBsaWVzVG8gewogICAgICAgIHByaW5jaXBhbDogW1dvcmtsb2FkLCBVc2VyLCBSb2xlXSwKICAgICAgICByZXNvdXJjZTogW0lzc3VlXSwKICAgICAgICBjb250ZXh0OiB7fQogICAgfTsKICAgIGFjdGlvbiBEZWxldGUgYXBwbGllc1RvIHsKICAgICAgICBwcmluY2lwYWw6IFtXb3JrbG9hZCwgVXNlciwgUm9sZV0sCiAgICAgICAgcmVzb3VyY2U6IFtJc3N1ZV0sCiAgICAgICAgY29udGV4dDoge30KICAgIH07Cn0="
        }
    }
}
```