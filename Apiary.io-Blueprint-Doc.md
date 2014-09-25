```
FORMAT: 1A

# RestFest2014 Todo
Todo API for Hack Day at Rest Fest 2014

# Group Home
Root page for API

## Home [/]
### signup-form [GET]
+ Response 200 (application/vnd.verbose+json)

        {
            "verbose": {
                "actions": [
                    {
                        "title": "Signup Form",
                        "rels": ["userCreate"],
                        "method": "POST",
                        "requestTypes": ["application/json"],
                        "href": "/users",
                        "bodyParams": [
                            { "name": "username" },
                            { "name": "password" },
                            { "name": "givenName" },
                            { "name": "familyName" },
                            { "name": "avatarUrl" }
                        ]
                    }
                ]
            }
        }
        
## Group Users
All resources related to users
        
## Users [/users]
Users Resource

### create [POST]
+ Request Create a User (application/json)

        {
            "giveName": "John",
            "familyName": "Doe",
            "avatarUrl": "http://example.com/avatar.jpg"
        }
        
+ Response 201 (application/vnd.verbose+json)

        {
            "verbose": {
                "links": [
                    { "rels": ["self"], "href": "/users/1" },
                    { "rels": ["todos"], "href": "/todos" },
                    { "rels": ["categories"], "href": "/categories" }
                ],
                "actions": [
                    {
                        "rels": ["edit"],
                        "method": "PUT",
                        "href": "/users/1",
                        "bodyParams": [
                            { "name": "givenName", "value": "John" },
                            { "name": "familyName", "value": "Doe" },
                            { "name": "avatarUrl", "value": "http://example.com/avatar.jpg" }
                        ]
                    },
                    {
                        "rels": ["delete"],
                        "method": "DELETE",
                        "href": "/users/1"
                    },
                    {
                        "rels": ["changePassword"],
                        "method": "POST",
                        "href": "/users/1/change_password",
                        "bodyParams": [
                            { "name": "password" }
                        ]
                    }
                ]
            }
        }
        
## User [/users/{id}]
A user page

+ Parameters
    + id (required, number, `1`) ... The unique `id` of the user

### show [GET]
+ Response 200 (application/vnd.verbose+json)

        {
            "verbose": {
                "links": [
                    { "rels": ["self"], "href": "/users/1" },
                    { "rels": ["todos"], "href": "/todos" },
                    { "rels": ["categories"], "href": "/categories" }
                ],
                "actions": [
                    {
                        "rels": ["edit"],
                        "method": "PUT",
                        "href": "/users/1",
                        "bodyParams": [
                            { "name": "givenName", "value": "John" },
                            { "name": "familyName", "value": "Doe" },
                            { "name": "avatarUrl", "value": "http://example.com/avatar.jpg" }
                        ]
                    },
                    {
                        "rels": ["delete"],
                        "method": "DELETE",
                        "href": "/users/1"
                    },
                    {
                        "rels": ["changePassword"],
                        "method": "POST",
                        "href": "/users/1/change_password",
                        "bodyParams": [
                            { "name": "password" }
                        ]
                    }
                ]
            }
        }

### edit [PUT]
+ Request Update a User (application/json)

        {
            "giveName": "Jane",
            "familyName": "Doe",
            "avatarUrl": "http://example.com/avatar.jpg"
        }

+ Response 200 (application/vnd.verbose+json)

        {
            "verbose": {
                "links": [
                    { "rels": ["self"], "href": "/users/1" },
                    { "rels": ["todos"], "href": "/todos" },
                    { "rels": ["categories"], "href": "/categories" }
                ],
                "actions": [
                    {
                        "rels": ["edit"],
                        "method": "PUT",
                        "href": "/users/1",
                        "bodyParams": [
                            { "name": "givenName", "value": "Jane" },
                            { "name": "familyName", "value": "Doe" },
                            { "name": "avatarUrl", "value": "http://example.com/avatar.jpg" }
                        ]
                    },
                    {
                        "rels": ["delete"],
                        "method": "DELETE"
                        "href": "/users/1"
                    },
                    {
                        "rels": ["changePassword"],
                        "method": "POST",
                        "href": "/users/1/change_password",
                        "bodyParams": [
                            { "name": "password" }
                        ]
                    }
                ]
            }
        }

### remove [DELETE]
+ Response 204

## Change Password [/users/{id}/change_password]
+ Parameters
    + id (required, number, `1`) ... The unique `id` of the user

### change-password [POST]
+ Request New Password (application/json)

        { "password": "newpassword" }

+ Response 200 (application/vnd.verbose+json)

        {
            "verbose": {
                "links": [
                    { "rels": ["user"], "href": "/users/1" },
                    { "rels": ["todos"], "href": "/todos" },
                    { "rels": ["categories"], "href": "/categories" }
                ]
            }
        }
        
## Group Todos

## Categories [/categories]
A list of categories

### list [GET]
+ Response 200 (application/vnd.verbose+json)

### append [POST]
+ Response 201 (application/vnd.verbose+json)

## Category [/categories/{id}]
A category for todos

+ Parameters
    + id (required, number, `1`) ... The unique `id` of the category

### show [GET]
+ Response 200 (application/vnd.verbose+json)

### edit [PUT]
+ Response 200 (application/vnd.verbose+json)

### remove [DELETE]
+ Response 204

## Todos [/todos]
A list of todos for a user

### list [GET]
+ Response 200 (application/vnd.verbose+json)

### append [POST]
+ Response 201 (application/vnd.verbose+json)

## Todo [/todo/{id}]
A todos

+ Parameters
    + id (required, number, `1`) ... The unique `id` of the todo

### show [GET]
+ Response 200 (application/vnd.verbose+json)

### edit [PUT]
+ Response 200 (application/vnd.verbose+json)

### remove [DELETE]
+ Response 204
```