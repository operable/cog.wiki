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

## Getting up and running

We have a few recommended ways to get up and running with your own Cog instance.

### Installing on EC2 with an AMI

We have everything you need to run Cog packaged up as an AMI. You'll need the
[AWS Command Line Interface](https://aws.amazon.com/cli/) installed.

1. Boot a new EC2 instance and save the instance id:

   To get access to this AMI (ami-b3426bd9), please contact @imbriaco in the
   [\#alpha](https://operable.slack.com/messages/alpha/) channel of our Slack team.


   **We currently only support instances with more than one logical processor for Erlang's SMP support.**

   ```
   ~> INSTANCE_ID=$(aws ec2 run-instances \
   >  --image-id ami-b3426bd9 \
   >  --count 1 \
   >  --instance-type t2.medium \
   >  --key-name my-key \
   >  --security-groups my-security-group \
   >  --region us-east-1 \
   >  --query "Instances[0].InstanceId" \
   >  --output text)
   ```

2. Query for and save the public dns name for the `$INSTANCE_ID` from the
   previous step.

   ```
   ~> PUBLIC_DNS_NAME=$(aws ec2 describe-instances \
   >  --instance-ids $INSTANCE_ID \
   >  --query "Reservations[0].Instances[0].PublicDnsName" \
   >  --output text)
   ```

3. SSH into the new Cog instance with the `$PUBLIC_DNS_NAME` from the previous
   step.

   ```
   ~> ssh admin@$PUBLIC_DNS_NAME
   ```

4. Now that you have Cog running, skip ahead to
   [creating a user for yourself](https://github.com/operable/cog/wiki/Installation-Guide#tell-the-bot-to-listen-to-you)
   and
   [installing a bundle](https://github.com/operable/cog/wiki/Installation-Guide#launch-a-relay-instance-and-install-a-bundle).

### Installing with Docker

TODO

### Automated build from source install script
[Download](https://raw.githubusercontent.com/operable/cog/master/scripts/setup.sh?token=AAA09gXe603xRFXH74F_flvjsEIosEZXks5WvKz8wA%3D%3D)

### Installing everything manually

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

2. Create all the base permissions and an admin user (Note: An instance of Cog must be running for cogctl commands to work):

   ```
   ~/cogctl> ./cogctl bootstrap
   ```

3. Create a user and a chat handle for yourself:

   ```
   ~/cogctl> ./cogctl users create \
   >  --first-name "Patrick" \
   >  --last-name "Van Stee" \
   >  --email "patrick@operable.io" \
   >  --username "vanstee" \
   >  --password "ilikecats"
   ```

   ```
   ~/cogctl> ./cogctl chat-handles create \
   >  --user "vanstee" \
   >  --chat-provider "Slack" \
   >  --handle "vanslack"
   ```

#### Launch a Relay instance and install a bundle

So we've setup Cog and connected it to our chat room, but to run some commands
we need to setup Relay, the execution engine of Cog.

1. Pull down and build relay.

   ```
   ~> git clone git@github.com:operable/relay.git
   ~> cd relay
   ~/relay> mix deps.get
   ~/relay> scripts/start.sh
   ```

2. Bundle up the mist bundle (AWS related commands)

   ```
   ~> git clone git@github.com:operable/mist.git
   ~> cd mist
   ~/mist> make
   ```

3. Install the mist bundle.

   To install a bundle, drop the `.cog` file in Relay's `pending/` directory.
   Relay will check this directory for new bundles every 10 seconds and install
   them automatically.

   ```
   ~> cp mist/mist.cog relay/pending/.
   ~> cd relay
   ~/relay> scripts/start.sh
   ```

   You should see the following in Relay's logs:

   ```
   Bundle file relay/pending/mist.cog has been successfully deployed to relay/bundles/mist
   ```

   If you see an error like the following:

   ```
   Install script relay/bundles/mist/bin/install.sh exited with status 1: sudo: no tty present and no askpass program specified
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
   ~> mkdir -p relay/command_config/mist
   ```

   Create a file at `command_config/mist/config.json` that looks like this:

   ```
   {"AWS_ACCESS_KEY_ID": "ABCDEFGHIJKLMNOPQRST",
    "AWS_SECRET_ACCESS_KEY": "U/nV0+l/Some0Obvious1Fake2Key3For4AWS5"}
   ```

   Then restart relay with the `COG_COMMAND_CONFIG_ROOT` env var set:

   ```
   ~/relay> COG_COMMAND_CONFIG_ROOT=command_config scripts/start.sh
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
