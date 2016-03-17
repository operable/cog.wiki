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
    * Note: If using Cog prior to version 0.3.0, erlang _must_ be compiled with the `--enable-dirty-schedulers` flag.
  * libsodium 1.0.8
    * Note: libsodium is only required if using a Cog version prior to 0.3.0.
* Postgres 9.4 or later. While earlier versions of Postgres may work, all of our development and testing is currently against 9.4 and 9.5.
* Recommended Extensions:
  * [Goon](https://github.com/alco/goon/releases) - Not strictly a requirement, but Relay will make use of Goon if it is available, and will have improved support for handling error conditions when commands don't behave correctly.

## Configuration

Cog is primarily configured with environment variables. The variables below are required and must be set in order for Cog to operate correctly. There are a number of variables that can be set that you can find in `config/config.exs`, but these can usually be left with the defaults. 

All of our instructions assume that the necessary environment variables are set in the shell where the commands are being run.

* `DATABASE_URL`: Points to the Postgres database you plan to use with Cog. Example: `ecto://user:password@host/database_name`
* `ERL_FLAGS="-smp enable"`: If you are running Cog on a server with a single core, you'll need to force Erlang to run in SMP mode in order for some of the features we rely on to work correctly. Setting this environment variable does that.
  * Note: The SMP mode requirement is only applicable to Cog versions prior to 0.3.0.

### Adapter specific environment variables
**Slack:**
* `SLACK_API_TOKEN`: The API token that Cog should use when communicating with Slack. Additional directions for creating this token are included below.

**HipChat:**
* `COG_ADAPTER`: Set this value to `hipchat` (The default is `slack`.)
* `HIPCHAT_API_TOKEN`: The API tokem that Cog should use when communicating with HipChat.
* `HIPCHAT_MENTION_NAME`: The short-name for the bot-user that you will use to execute Cog in HipChat
* `HIPCHAT_XMPP_NICKNAME`: The nickname given to the HipChat bot-user
* `HIPCHAT_XMPP_SERVER`: The XMPP server that your bot-user should use when connecting with HipChat
* `HIPCHAT_XMPP_ROOMS`: The fully qualified room where the bot-user will be used. (Example: 123456_cog-bot@conf.hipchat.com)
* `HIPCHAT_XMPP_PORT`: The XMPP port (Defaults to 5222, if not specified)
* `HIPCHAT_XMPP_JID`: The XMPP Jabber ID
* `HIPCHAT_XMPP_PASSWORD`: The bot-user's password.

The XMPP values used for these variables can be found at your HipChat bot-user's account settings page under "XMPP/Jabber Info".

## Getting up and running

We have a few recommended ways to get up and running with your own Cog instance.

* [Docker](#docker)
* [EC2 AMI](#ec2-ami)
* [Scripted Installation](#scripted-installation)
* [Manual Installation](#manual-installation)


### [Docker](https://github.com/operable/cog/wiki/Docker)

Docker images are available on DockerHub for Cog and Relay. In addition, there's a [docker-compose configuration file](https://github.com/operable/cog/blob/master/docker-compose.yml) in the Cog repository that can launch a complete environment.

More information can be found on the [Docker Page](https://github.com/operable/cog/wiki/Docker).

### EC2 AMI

We have everything you need to run Cog packaged up as an AMI. You'll need the [AWS Command Line Interface](https://aws.amazon.com/cli/) installed. The current AMIs that are available are:

* us-east-1: `ami-41c0fe2b`
* us-west-1: `ami-99f181f9`
* us-west-2: `ami-048c6064`

The examples below use the AMI ID for the us-east-1 region. 

1. Boot a new EC2 instance and save the instance id:

   The arguments to `run-instances` in the example below assume a very simple 
   configuration where you are launching Cog in a public subnet. If your environment 
   is different you will need to adjust the arguments accordingly.

   ```
   AMI_ID="ami-41c0fe2b"
   KEYPAIR="my-keypair"
   SECURITY_GROUP="sg-XXXXXXX"

   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id $AMI_ID \
     --count 1 \
     --instance-type t2.medium \
     --key-name $KEYPAIR \
     --security-groups $SECURITY_GROUP \
     --region us-east-1 \
     --query "Instances[0].InstanceId" \
     --output text)
   ```

2. Query for and save the public dns name for the `$INSTANCE_ID` from the
   previous step.

   ```
   PUBLIC_DNS_NAME=$(aws ec2 describe-instances \
     --instance-ids $INSTANCE_ID \
     --query "Reservations[0].Instances[0].PublicDnsName" \
     --output text)
   ```

3. SSH into the new Cog instance with the `$PUBLIC_DNS_NAME` from the previous
   step.

   ```
   ssh admin@$PUBLIC_DNS_NAME
   ```

   **Notes:** 
   
   * If you're using this AMI, you should always use the `operable` user for running, configuring, and managing cog. You can become the operable user by running `sudo su - operable`.
   * We've saved a default set of configuration to `~operable/cog.vars` including the database credentials for the Postgres database that we configured within the instance. All of our remaining instructions assume that these variables are set in the shell where you run the commands. You can load them by running `source ~/cog.vars` as the operable user.

4. Now that you have Cog running, skip ahead to
   [creating a user for yourself](https://github.com/operable/cog/wiki/Installation-Guide#tell-the-bot-to-listen-to-you)
   and
   [installing a bundle](https://github.com/operable/cog/wiki/Installation-Guide#launch-a-relay-instance-and-install-a-bundle). If you haven't already setup Slack access, you can find [instructions below](https://github.com/operable/cog/wiki/Installation-Guide#connect-the-bot-to-your-chat-room).

### Scripted Installation

We've built a script that can help you verify dependencies and configure Cog on your own server. It's available in the Cog repository as [scripts/setup.sh](https://github.com/operable/cog/blob/master/scripts/setup.sh). If you download the raw version of the script to your machine and execute it, it will verify that you have the necessary dependencies installed, clone the cog-related repositories from GitHub, and build them for you.

### Manual Installation

#### Double check that you have all the System Requirements above.

1. Pull down the cog repo:

   ```
   ~> git clone git@github.com:operable/cog.git
   ~> cd cog
   ```

2. Download the deps and get the database setup:

   ```
   ~/cog> make setup
   ```

If you're seeing an error about dirty schedulers, you'll have to recompile
erlang with the `--with-dirty-schedulers` flag.
Note: dirty schedulers were required in Cog versions prior to 0.3.0

#### Connect the bot to your chat room

1. [Create a new bot user](https://my.slack.com/services/new/bot)

   ![screen shot 2016-02-02 at 5 05 27 pm](https://cloud.githubusercontent.com/assets/228734/12770672/62872e14-c9f0-11e5-93d6-c62e5b3209ad.png)

   ![screen shot 2016-02-02 at 5 07 50 pm](https://cloud.githubusercontent.com/assets/228734/12770675/6c25357e-c9f0-11e5-8f2f-94f8f4363af8.png)

   Grab that api token above (starting with "xoxb") for the next step.

2. Run the bot with the new token you just created:

   ```
   ~/cog> SLACK_API_TOKEN=xoxb-20147516691-OP7YOHgoc3D7PXEjyNHLB2p7 make
   ```

   The bot should show up as a member but they wont be present in any rooms
   until you invite them by mentioning them in a chat message or adding them to
   the room from their bot page on Slack.

#### Tell the bot to listen to you

Cog only allows users it knows about to perform commands. Let's tell the bot
who you are and run a command. 

1. Pull down and build `cogctl`.

   ```
   ~> git clone git@github.com:operable/cogctl.git
   ~> cd cogctl
   ~/cogctl> mix deps.get
   ~/cogctl> mix escript
   ```

   The remaining instructions assume you're running Cog using the default ports and that `cogctl` is running on the same server as Cog. If that's not the case, you can check `cogctl --help` to learn how to manage an external Cog server.

2. Create all the base permissions and an admin user (Note: An instance of Cog must be running for cogctl commands to work):

   ```
   ~/cogctl> ./cogctl bootstrap
   ```

3. Create a user and a chat handle for yourself:

   ```
   ~/cogctl> ./cogctl users create \
     --first-name "Patrick" \
     --last-name "Van Stee" \
     --email "patrick@operable.io" \
     --username "vanstee" \
     --password "ilikecats"
   ```

   ```
   ~/cogctl> ./cogctl chat-handles create \
     --user "vanstee" \
     --chat-provider "slack" \
     --handle "vanslack"
   ```

#### Launch a Relay instance and install a bundle

So we've setup Cog and connected it to our chat room, but to run some commands we need to setup Relay, the execution engine of Cog. These steps assume Cog is running on the same host as Relay with the default ports configured. If that's not the case, you should set the `COG_MQTT_HOST` (and potentially  `COG_MQTT_PORT`) environment variables to tell Relay where Cog is running.

1. Pull down and build relay.

   ```
   ~> git clone git@github.com:operable/relay.git
   ~> cd relay
   ~/relay> mix deps.get
   ~/relay> scripts/relay start
   ```

2. Build the mist bundle (AWS related commands)

   ```
   ~> git clone git@github.com:operable/mist.git
   ~> cd mist
   ~/mist> make
   ```

3. Install the mist bundle.

   To install a bundle, drop the `.cog` file in Relay's `data/pending/` directory.
   Relay will check this directory for new bundles every 10 seconds and install
   them automatically.

   Mist requires Python and the pip package manager to be installed in order to
   run.

   ```
   ~> cp mist/mist.cog relay/data/pending/.
   ~> cd relay
   ~/relay> scripts/relay start
   ```

   You should see the following in Relay's logs, which will be found in `data/relay.log` by default:

   ```
   Bundle file relay/data/pending/mist.cog has been successfully deployed to relay/data/bundles/mist
   ```

   If you see an error like the following:

   ```
   Install script relay/data/bundles/mist/bin/install.sh exited with status 1: sudo: no tty present and no askpass program specified
   ```

   Run `sudo visudo` and include the following before exiting:

   ```
   %admin  ALL=(ALL) NOPASSWD: ALL
   ```

   For a more detailed description of how bundle installation works checkout
   the docs on [[Managing Bundles|Managing-Bundles]].

4. Give yourself permission to run mist commands.

   We need to use `cogctl` to create permissions.

   ```
   ~/cogctl> ./cogctl permissions grant mist:view --user=vanstee
   ```

5. Give your AWS permissions to mist:

   First we need to create a config file for the mist bundle.

   ```
   ~> mkdir -p relay/data/command_config/mist
   ```

   Create a file at `command_config/mist/config.yaml` that looks like this:
   Note: Prior to version 0.3.0 configs were in json

   ```
   ---
   AWS_ACCESS_KEY_ID: ABCDEFGHIJKLMNOPQRST
   AWS_SECRET_ACCESS_KEY: U/nV0+l/Some0Obvious1Fake2Key3For4AWS5
   ```

   To learn more about command config read our page on [[Dynamic Command Configuration|Dynamic-Command-Configuration]].

4. Test our your new command by running this in your chat window:

   ```
   @cog mist:ec2-find --region us-east-1a
   ```

Yay! Now you know all the basics of installing, configuring and running
commands from bundles. To read more about what's going on behind the scenes and
learn how to build your own commands and bundles, checkout our guide on
[[Commands and Bundles|Commands-and-Bundles]].