This is an object representing each registered user. Users register so
they can interact with the bot through associated Chat Handles. When Cog
is initally bootstrapped an admin user is created for you. You can list,
show, create, update, and delete users.

# The User object

Here's an example of a user object:

```
{
  "username": "admin",
  "last_name": "Administrator",
  "id": "a09abf6f-79b6-43fe-8a58-1681b2bb618c",
  "first_name": "Cog",
  "email_address": "cog@localhost"
}
```

When returned in a response the user object will be namespaced by `"user"` or
`"users"` depending on whether or not a collection of user objects are
returned.

# Listing users

Displays all current users.

```
curl http://localhost:4000/v1/users                                          

{
  "users": [
    {
      "username": "admin",
      "last_name": "Administrator",
      "id": "a09abf6f-79b6-43fe-8a58-1681b2bb618c",
      "first_name": "Cog",
      "email_address": "cog@localhost"
    }
  ]
}
```

# Showing a user

Shows a specific user by id.

```
curl http://localhost:4000/v1/users/a09abf6f-79b6-43fe-8a58-1681b2bb618c

{
  "user": {
    "username": "admin",
    "last_name": "Administrator",
    "id": "a09abf6f-79b6-43fe-8a58-1681b2bb618c",
    "first_name": "Cog",
    "email_address": "cog@localhost"
  }
}
```

# Creating a user

Creates a new user. The following attributes can be set:

```
ATTRIBUTE      TYPE    REQUIRED
first_name     string  true
last_name      string  true
email_address  string  true
username       string  true
password       string  true
```

```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
        "user": {
          "first_name": "John",
          "last_name": "Jingleheimer Schmidt",
          "email_address": "jonh@jingleheimer.com",
          "username": "jingleheimer",
          "password": "s3rcet"
        }
      }' \
  http://localhost:4000/v1/users

{
  "user": {
    "email_address": "jonh@jingleheimer.com",
    "first_name": "John",
    "id": "821beaa7-144c-4aca-8caa-ed9913d16013",
    "last_name": "Jingleheimer Schmidt",
    "username": "jingleheimer"
  }
}
```

# Updating a user

Updates an existing user. The following attributes can be set:

```
ATTRIBUTE      TYPE    REQUIRED
first_name     string  false
last_name      string  false
email_address  string  false
username       string  false
```

```
curl -X PATCH \
  -H "Content-Type: application/json" \
  -d '{
        "user": {
          "first_name": "Jacob"
        }
      }' \
  http://localhost:4000/v1/users/821beaa7-144c-4aca-8caa-ed9913d16013

{
  "user": {
    "email_address": "jonh@jingleheimer.com",
    "first_name": "Jacob",
    "id": "821beaa7-144c-4aca-8caa-ed9913d16013",
    "last_name": "Jingleheimer Schmidt",
    "username": "jingleheimer"
  }
}
```

# Deleting a user

Deletes an existing user.

```
curl -X DELETE http://localhost:4000/v1/users/821beaa7-144c-4aca-8caa-ed9913d16013
```
