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
responses. When retrieving a resource the response body will be formatted as a
JSON object with a top-level key matching the name of the resource. A singular
noun is used when returning a single object a plural noun for an array of
objects. For example, when retriving a list of users the response body will
look like:

```
GET /v1/users

Response Body:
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

Response Body:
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
include the top-level key matching the resource name, like so:

```
POST /v1/users

Request Body:
{
  "user": {
    "email_address": "patrick@operable.io",
    "first_name": "Patrick",
    "last_name": "Van Stee",
    "username": "vanstee",
    "password": "ilikecats"
  }
}

Response Body:
{
  "user": {
    "email_address": "patrick@operable.io",
    "first_name": "Patrick",
    "id": "750be0da-938d-4a45-abce-57aaae3e70e5",
    "last_name": "Van Stee",
    "username": "vanstee",
  }
}
```

Errors are also sent like a resource. If the request resulted in a error,
you'll receive a response like the following:

```
POST /v1/users

Request Body:
{
  "user": {
    "email_address": "patrick@operable.io",
    "first_name": "Patrick",
    "last_name": "Van Stee",
    "username": "vanstee",
  }
}

Response Body:
{
  "errors": {
    "password": ["can't be blank"],
  }
}
```

# Authentication

Almost all API requests require an Authorization token. To get one make the
following request with your username and password:

```
curl -X POST \
  --data-urlencode "username=admin" \
  --data-urlencode "password=password" \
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
