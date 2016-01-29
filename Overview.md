Every Cog install comes with an HTTP API, which powers `cogctl` and other
services that don't interact with a chat provider directly. We've followed some
basic [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
principals in designing the API so HTTP verbs and resource URIs should be used
as expected.

# Requests and Responses

The API expects all request and response bodies to be in JSON, meaning you
should always use the `Content-Type: application/json` and `Accepts:
application/json` when making requests.

We also follow a convention for the format of resources in requests and
responses. Each resource will be namespaced by a top-level key, which will be
singular for a single object resource or plural for a list of resources. For
example, when retriving a list of users the response body will look like:

```
GET /v1/users

{
  "users": [
    {
      "email_address": "cog@localhost",
      "first_name": "Cog",
      "id": "e82cfec9-0a56-4162-8793-34fbc43a91d1",
      "last_name": "Administrator",
      "username": "admin"
    }
  ]
}
```

While a single resource will look like:

```
GET /v1/users/e82cfec9-0a56-4162-8793-34fbc43a91d1

{
  "user": {
    "email_address": "cog@localhost",
    "first_name": "Cog",
    "id": "e82cfec9-0a56-4162-8793-34fbc43a91d1",
    "last_name": "Administrator",
    "username": "admin"
  }
}
```

Also when sending a resource in a request body, you'll always want to
namespace the resource.

Errors are also sent like a resource. If the request resulted in a error,
you'll receive a response like the following:

```
{
  "error": "Something went wrong"
}
```

# Authentication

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
