A Cog installation consists of three main components: 

* **Cog:** The core of Cog, this is where most of the magic happens. Everything except command execution is handled in the main Cog application. The Cog host must be reachable 
* **Relay:** Relays are the execution engine of Cog. They communicate with the main Cog application over a message bus and execute commands.
* **PostgreSQL:** Cog uses a Postgres database to store all of its persistent state like users, groups, permissions, and so on.

## Cog

## Relay