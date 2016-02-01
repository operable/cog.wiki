## Overview

Cog installation consists of three main components: 

* **Cog:** The core of Cog, this is where most of the magic happens. Everything except command execution is handled in the main Cog application. The Cog host must be reachable on two TCP ports, both of which are configurable: 
  * _Web/API_: Must be reachable from the host(s) where you will run the command line `cogctl` administration utility. (Default port 4000, configured with `$COG_WEB_PORT`)
  * _MQTT_: Internal message queue used to communicate between Cog and Relays. (Default port 1833, configured with `$COG_MQTT_PORT`)
* **Relay:** Relays are the execution engine of Cog. They communicate with the main Cog application over a message bus and execute commands. Relay does not typically require any inbound network access. It is possible to configure Relay so that the `relayctl` command can access a remote Relay host, but this is an advanced configuration option that is only recommended for experienced Erlang users.
* **PostgreSQL:** Cog uses a Postgres database to store all of its persistent state like users, groups, permissions, and so on. Must be reachable from the Cog host on the port that Postgres is listening on. 

## System Requirements

* Cog and Relay are Elixir applications, and have the following dependencies:
  * Elixir 1.2
  * Erlang 18
    * Note: Erlang _must_ be compiled with the `--enable-dirty-schedulers` flag.
  * libsodium 1.0.8
* Postgres 9.4 or later. While earlier versions of Postgres may work, all of our development and testing is currently against 9.4 and 9.5.

