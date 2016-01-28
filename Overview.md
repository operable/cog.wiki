Every Cog install comes with an HTTP API, which powers `cogctl` and other
services that don't interact with a chat provider directly. We've followed some
basic [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
principals in designing the API so HTTP verbs and resource URIs should be used
as expected.

## Authentication

Almost all API requests require an Authorization token. To get one make the
following request with your username and password:

```
curl -X POST \
  --data "username=admin&password=password" \
  http://localhost:4000/v1/token

{
  "token": {
    "value": "kHTqgbr5N01coRlTegN2I/qPIBLzt3D0ylUitU2FN0U="
  }
}
```

Now you can use that token value in an Authorization header to make
authenticated requests. Here's an example of listing all the users.

```
curl -H "Authorization: token kHTqgbr5N01coRlTegN2I/qPIBLzt3D0ylUitU2FN0U=" \
  http://localhost:4000/v1/users                                          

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

If your token is invalid or has expired you'll receive a 401 status code as the
response.
