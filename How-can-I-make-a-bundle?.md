Now that you know what a Cog bundle is, how do you build one? There are two different types of command bundles: **skinny** and **full-figured**. Bundles can be written using any language of choice. Languages that have been tested so far: Python and Ruby. Bundles all have access to the Cog acceptable environment variables. 

## What is a Cog acceptable environment variable?

I'm glad that you asked. The following is a list of protected environment variables that Cog uses when executing commands. Cog sets any arguments passed to commands as environment variables. For example, the following variables will be set as the result of a command with 3 arguments as input `mycommand foo bar baz`.
  * COG_ARGC=3
  * COG_ARGV_0="foo"
  * COG_ARGV_1="bar"
  * COG_ARGV_2="baz"

Options work in a similar manner. Note with options, you must set the options in the config.json file accordingly. (We'll get to that in a moment.) So if you have the following command, these will be the options set in the Cog environment variable: `mycommand --verbose --force --id=123`.
  * COG_OPTS="verbose,force,id"
  * COG_OPT_VERBOSE="true"
  * COG_OPT_FORCE="true"
  * COG_OPT_ID="123"

There are other Cog specific variables that are available for use within any commands. The following can be accessed from the Cog environment.
  * HOME: A string containing the home location on the system executing the commands. Example, "/home/relay".
  * USER: A string containing the user name logged in for executing Cog. Example, "sysadmin".
  * LANG: A string containing the default language being used on the system. Example, "en_US.UTF-8"
  * COG_BUNDLE: A string containing the bundle name of the command being executed. Example: "operable".
  * COG_COMMAND: A string containing the command name being executed. Example: "mycommand".
  * COG_CHAT_HANDLE: A string containing the chat handle of the user attempting to execute the command. Example: "imbriaco".
  * COG_PIPELINE_ID: A string containing the UUID of the pipeline that the command communication is transporting over. Example: "374643c4-3f48-4e60-8c4f-671e3a11c06b".

## Skinny Bundles
These are the simplest type of command bundles consisting only of a config.json file and must contain a minimum set of data. Skinny bundles consist of commands that can be executed via an executable that is able to access Cog acceptable environment variables. The executables are not apart of the skinny bundle, but are managed separately by the system administrator. When executing skinny commands, the system administrator should take care to ensure that the executable is where the json file expects it to be and that it uses the Cog environment variables for accessing arguments and options.

For example, here is an example of what a secured_ping.json file would look like. The `sping.sh` script is placed in `/home/relay/bin` so that the script can be executed by Cog. The script also contains code that accesses the `COG_ARGV_0` environment variable in order to execute pinging to the given host. Remember the script is not apart of the bundle, so an administrator can change the script as much as they need to as long as they don't change the inputs that are expected in the command.
```
{
  "commands": [
    {
      "version": "0.0.1",
      "options": [],
      "name": "sping",
      "env_vars": {},
      "executable": "/home/relay/bin/sping.sh",
      "enforcing": false,
      "rules": [],
      "permissions": [],
      "documentation": "ping <host> - send ICMP ECHO_REQUEST packets to network hosts 3 times",
      "calling_convention": "bound"
    }
  ],
  "bundle": {
    "name": "secured_ping",
    "type": "foreign",
    "install": "/usr/bin/touch /tmp/sping.installed"
  }
}
```

## Full-figured Bundles
**Full-figured** bundles are much like **skinny** bundles, but they are packaged as an archive that can include scripts, libraries, ... whatever you need in order to execute the desired commands. So it's a bit more than just a JSON file. The working directory for the commands in this type of bundle is set to bundle directory set in the JSON configuration file (`bundle_dir`). An example, of this type of bundle is the AWS bundle located here: <link to mist github repo>.

## Description of JSON fields
* "bundle": The general bundle information
  - "name": The name of the bundle
  - "type": The type of bundle
  - "install": This is the command that should be executed in order to install the command for use.
  - "uninstall": This is the command that should be executed in order to uninstall the command.
* "rules": the set of rules that allow a user must have in order to execute this command
* "permissions": the set of permissions that a user must have in order to execute this command
* "templates": A list of template locations for accessing when displaying results in Cog.
* "commands": list of commands that come in the bundle. It is possible to have a group of commands under the same bundle. Each command in the list must contain the following:
  - "name": The command name
  - "version"
  - "documentation": A short help description
  - "env_vars": Any additional environment variables that are necessary for execution
  - "options"
     - "type": Possible commands types: "int", "bool", "string"
     - "required": true or false. This is whether or not this option is a required input for execution
     - "name": the option name
     - "short_flag": the single character equivalent for this option
  - "executable": Where on the system the executable is located
  - "enforcing": true or false. This is set to true if you must have permissions in order to execute this command, if set to true, you must have rules and permissions populated
  - "calling_convention": "bound" or "all". This comes into play when pipelining commands together. If "all" is selected all the output is available to the next calling command, otherwise it is bound to only a small subset of data

