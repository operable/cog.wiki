Now that you know what a Cog bundle is, how do you build one? There are two different types of command bundles: **simple** and **standard**. Bundles can be written using any language of choice. Languages that have been tested so far: Python and Ruby, but feel free to explore with others. Bundles all have access to the Cog acceptable environment variables. 

## What is a Cog acceptable environment variable?

I'm glad that you asked. Environment variables using the prefix `COG_` are reserved for Cog's use. 
The `COG_` protected environment variables are used when executing commands. For arguments, Cog sets any arguments passed to commands as environment variables starting with `COG_ARGV_`. For example, the following variables will be set as the result of a command with 3 arguments as input `mycommand foo bar baz`.
```
  * COG_ARGC=3
  * COG_ARGV_0="foo"
  * COG_ARGV_1="bar"
  * COG_ARGV_2="baz"
```

Options work in a similar manner.  For options Cog sets any options passed to commands as environment variables starting with `COG_OPT_`. Note with options, you must set the options in the `config.yaml` file accordingly and the environment variable will use the option name when defining the environment variable. (We'll get to that in a moment.) So if you have the following command, these will be the options set in the Cog environment variable: `mycommand --verbose --force --id=123`.
```
  * COG_OPTS="verbose,force,id"
  * COG_OPT_VERBOSE="true"
  * COG_OPT_FORCE="true"
  * COG_OPT_ID="123"
```

There are other Cog specific variables that are available for use within any commands. The following can be accessed from the Cog environment.
  * `HOME`: A string containing the home location on the system executing the commands. Example, "/home/relay".
  * `USER`: A string containing the user name logged in for executing Cog. Example, "sysadmin".
  * `LANG`: A string containing the default language being used on the system. Example, "en_US.UTF-8"
  * `COG_BUNDLE`: A string containing the bundle name of the command being executed. Example: "operable".
  * `COG_COMMAND`: A string containing the command name being executed. Example: "mycommand".
  * `COG_CHAT_HANDLE`: A string containing the chat handle of the user attempting to execute the command. Example: "imbriaco".
  * `COG_PIPELINE_ID`: A string containing the UUID of the pipeline that the command communication is transporting over. Example: "374643c4-3f48-4e60-8c4f-671e3a11c06b".

## Simple Bundles
Note: Prior to version 0.3 Cog used json as it's configuration format. If you are using an earlier version just replace yaml config file with json.

These are the simplest type of command bundles consisting only of a YAML file. The YAML file has variables that refer to commands that can be executed via an executable that is able to access Cog acceptable environment variables. The executables are not a part of the managed simple bundle, but are managed separately by the system administrator. When executing simple commands, the system administrator should take care to ensure that the executables are where the YAML file expects them to be and that they use the Cog environment variables for accessing arguments and options.

For **simple** bundles, the bundle file used within Cog's Relay is the `config.yaml` file. That's it. Very simple. See the bottom section for details of the fields that are included in the file.

For example, here is an example of what a secured_ping.yaml file would look like. The `secured_ping.sh` script is placed in `/path/to/` so that the script can be executed by Cog. The script also contains code that accesses the `COG_ARGV_0` environment variable in order to execute pinging to the given host. Remember the script is not a part of the bundle, so an administrator can change the script as much as they need without restarting any Cog process, given that they don't change the inputs that are expected in the command.
```
---
commands:
- version: 0.0.1
  options: []
  name: ping
  env_vars:
    VPN_USER: Leia
    VPN_PASSWD: Hans
  executable: "/path/to/secured_ping.sh"
  enforcing: false
  documentation: ping <host> - send ICMP ECHO_REQUEST packets to network hosts
  calling_convention: bound
bundle:
  name: ping
  install: "/usr/bin/touch /tmp/ping.installed"
rules: []
permissions: []
```
There are more [sample simple command bundles](https://github.com/operable/sample_simple_bundle) located in a separate repository.

## Standard Bundles
Note: Prior to version 0.3 Cog's config file format was json. If you are using one of the earlier versions just replace `config.yaml` with `config.json`.

**Standard** bundles are much like **simple** bundles, but they are packaged as an archive that can include scripts, libraries, ... whatever you need in order to execute the desired commands - so it's a bit more than just a YAML file. Standard bundles do include a `config.yaml` file that describes the bundle (just like the Simple bundle) as well as a `manifest.json` that describes what files are in the bundle. Remember these commands are managed under Relay and as a result, the working directory for the commands in this type of bundle is set within Relay. 

The basic directory structure may looking something like the following after generating the `.cog` file:
```
my_cog_bundle
  ├── bin
  │   │── my_install.sh
  │   └── my_uninstall.sh
  ├── commands
  │   │── my_cog_command1.rb
  │   └── my_cog_command2.rb
  ├── lib
  │   └── my_cog_bundle.rb
  │── scripts
  │   └── my_cog_bundle_script.sh
  ├── Makefile
  ├── my_cog_bundle.cog
  ├── config.yaml
  └── manifest.json
```

### Generating a `.cog` Bundle File

For **standard** bundles, the bundle file must be generated and have the `.cog` extension. The .cog bundle file is a zip file containing the commands scripts, libraries, install scripts, `manifest.json` and `config.yaml` files. This `.cog` file is the bundle file that is placed in Relay in order to install bundles.

The files in the commands, scripts, and bin directories are all at the discretion of the command writer.

The `manifest.json` file consists of the list of file paths and their sha256 checksum values. Here is an example of what a `manifest.json` should look like. We recommend generating this file using a script and/or makefile.
```
{
  "files": [
    {
      "path": "commands/my_command_1.sh", 
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }, 
    {
      "path": "commands/my_command_2.sh", 
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }, 
    {
      "path": "bin/my_command_install.sh", 
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }, 
    {
      "path": "bin/my_command_uninstall.sh", 
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }, 
    {
      "path": "lib/my_command_lib.sh", 
      "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
    }
  ]
}
```

The `config.yaml` is of the same format for standard commands as they are for simple commands. See the following section for details of the fields that are included in the file.

Both files should be validated to ensure that they are correctly formatted JSON and YAML before zipping all the files into a `.cog` bundle file.

The [Mist](https://github.com/operable/mist) repository is an example of a standard type of bundle. It executes AWS EC2 and S3 commands.

## Description of `config.yaml` fields

Here is a layout of the possible fields in the required YAML file and how you use them.
* "bundle": string; The general bundle information
  - "name": string; The name of the bundle
  - "install": string; This is the command that should be executed in order to install the command for use.
  - "uninstall": string; This is the command that should be executed in order to uninstall the command.
* "rules": array of strings; the set of rules that allow a user must have in order to execute this command; Format should be as follows: "when command is \<bundle name\>:\<command name\> \[with option[\<some option\>] == \<some regular expression\>\] must have \<bundle name\>:\<permission name\>"
* "permissions": array of strings; the set of permissions that a user must have in order to execute this command. Format should be as follows: "\<bundle name\>:\<permission name\>"
* "templates": key-value pairs; The keys are the command names and the values are the filenames and locations of the templates used for displaying results.
* "commands": array of objects; list of commands that come in the bundle. It is possible to have a single command or a group of commands under the same bundle. Each command in the list must contain the following:
  - "name": The command name
  - "version"
  - "documentation": array; Each string in the array is a layout of how you would like the help description to look
  - "env_vars": key-value pairs; Any additional environment variables that are necessary for execution
  - "options": list of objects;
     - "type": Possible commands types: "int", "bool", "string"
     - "required": true or false. This is whether or not this option is a required input for execution
     - "name": the option name
     - "short_flag": the single character equivalent for this option
  - "executable": string; Where on the system the executable is located
  - "enforcing": true or false. This is set to true if you must have permissions in order to execute this command, if set to true, you **must** have rules and permissions populated
  - "calling_convention": "bound" or "all". This comes into play when pipelining commands together. If "all" is selected all the output is available to the next calling command, otherwise it is bound to only a small subset of data