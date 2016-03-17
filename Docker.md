## Images

* `operable/cog` - cog + cogctl
* `operable/relay` - relay + relayctl
* `postgres:9.5` - database image used by cog and relay

## docker-compose

A simple docker-compose configuration is in the operable/cog repository. This composition includes Postgres, Cog, and Relay containers. Links are used to enable communication between Postgres and Cog as well as Cog and Relay.

First, set a few environment variables and launch the containers.

* `POSTGRES_USER` - Set the user that should be used to contact PostgreSQL
* `POSTGRES_PASSWORD` - Set the user that should be used to contact PostgreSQL
* `TAG` - Set a tag to be fetched for the cog and relay instances. Leaving this unset will pull in the latest tag.
* `COG_ADAPTER` - This identifies the adapter you want to use. Currently `slack` or `hipchat`
* `SLACK_API_TOKEN` - Exactly what you think 
(Or if you are using the HipChat adapter, set the corresponding environment variables listed in the [Installation page](https://github.com/operable/cog/wiki/Installation-Guide#adapter-specific-environment-variables))

```
$ export SLACK_API_TOKEN="..." POSTGRES_USER="..." \
         POSTGRES_PASSWORD="..." TAG="..."
$ docker-compose up
```

Next, you can use `cogctl` to configure your isntallation.

```
 $ docker exec $(docker-compose ps -q cog) /home/operable/cogctl/cogctl bootstrap
Bootstrapped

$ docker exec $(docker-compose ps -q cog) \
    /home/operable/cogctl/cogctl users create \
      --username imbriaco --first-name Mark --last-name Imbriaco --email mark@operable.io --password mypass
Created imbriaco

ID          ff352c07-b701-4b81-a3a3-de8841cba23b
Username    imbriaco
First Name  Mark
Last Name   Imbriaco
Email       mark@operable.io

$ docker exec $(docker-compose ps -q cog) \
    /home/operable/cogctl/cogctl chat-handles create
      --user imbriaco --chat-provider slack --handle imbriaco
Created imbriaco for slack chat provider

ID             687a1a7a-8723-4ade-9bc3-fb21150e61a5
User           imbriaco
Chat Provider  slack
Handle         imbriaco
```

You can also install bundles. Here's an example of what installing the cog-bundles/mist bundle might look like:

```
$ cat mist.env
---
AWS_ACCESS_KEY_ID: ...
AWS_SECRET_ACCESS_KEY: ...

$ docker cp mist.env \
    $(docker-compose ps -q relay):/home/operable/relay/data/command_config/mist/config.yaml
$ docker cp mist.cog \
    $(docker-compose ps -q relay):/home/operable/relay/data/pending/

```
Note: Prior to version 0.3.0 configs were in json. If you are using an earlier version just convert the yaml to json.
