Now that you know what a Cog bundle is. How do you build one? There are two different types of command bundles: **skinny** and **full-figured**. Both command types are able to access Cog acceptable environment variables.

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
  * COG_BUNDLE: A string containing the bundle name of the command being executed. Example: "operable".
  * COG_COMMAND: A string containing the command name being executed. Example: "mycommand".
  * COG_CHAT_HANDLE: A string containing the chat handle of the user attempting to execute the command. Example: "imbriaco".
  * COG_PIPELINE_ID: A string containing the UUID of the pipeline that the command communication is transporting over. Example: "374643c4-3f48-4e60-8c4f-671e3a11c06b".
  * HOME: A string containing the home location on the system executing the commands. Example, "/home/relay".
  * USER: A string containing the user name logged in for executing Cog. Example, "sysadmin".
  * LANG: A string containing the default language being used on the system. Example, "en_US.UTF-8"

## Skinny
These are the simplest type of command bundles consisting only of a config.json file and must contain a minimum set of data. Skinny bundles and commands do not accept any options or arguments. The only exception are environment variables. Skinny commands are able to access Cog acceptable environment variables. 
For example, here is what the date.json file would look like:
```
{
  "commands": [
    {
      "version": "0.0.1",
      "options": [
        {
          "type": "string",
          "required": false,
          "name": "format"
        }
      ],
      "name": "date",
      "env_vars": {},
      "executable": "/bin/date",
      "enforcing": false,
      "rules": [],
      "permissions": [],
      "documentation": "date - Returns current system date",
      "calling_convention": "bound"
    }
  ],
  "bundle": {
    "name": "date",
    "type": "foreign",
    "install": "/usr/bin/touch /tmp/date.installed"
  }
}
```

### Description of fields
* "commands": list of commands that come in the bundle. It is possible to have a group of commands under the same bundle. Each command in the list must contain the following:
  - "version"
  - "options"
     - "type": Possible commands types: "int", "bool", "string"
     - "required": true or false. This is whether or not this option is a required input for execution
     - "name": the option name
  - "name": The command name
  - "env_vars": Any necessary environment variables that should be set
  - "executable": Where on the system the executable is located
  - "enforcing": true or false. This is set to true if you must have permissions in order to execute this command, if set to true, you must have rules and permissions populated
  - "rules": the set of rules that allow a user must have in order to execute this command
  - "permissions": the set of permissions that a user must have in order to execute this command
  - "documentation": A short help description
  - "calling_convention": "bound" or "all". This comes into play when pipelining commands together. If "all" is selected all the output is available to the next calling command, otherwise it is bound to only a small subset of data
* "bundle": The general bundle information
  - "name": The name of the bundle
  - "type": The type of bundle
  - "install": This is the command that should be executed in order to install the command for use.


## Full-figured
**Full-figured** commands are commands that can be written using any language of choice. Languages that have been tested so far: Python, Ruby, and bash.

## Variables

Cog provides a pristine environment to the executable that is called, with only `USER`, `HOME`, and `LANG`
  allowed to leak from Cog's environment. Additional environment variables may also be set in the Cog
  configuration file for inclusion in the execution environment. If any of the pass-through variables are set
  in the configuration file, those values override the inherited values from Cog's environment.

  In addition, there are a number of Cog-specific variables that are provided for all commands:

  ### Arguments

  * COG_ARGC=3
  * COG_ARGV_0="foo"
  * COG_ARGV_1="bar"
  * COG_ARGV_2="baz"

  ### Options

  * COG_OPTS="verbose,force,id"
  * COG_OPT_VERBOSE="true"
  * COG_OPT_FORCE="true"
  * COG_OPT_ID="123"

  ### Other Variables

  * COG_BUNDLE="operable"
  * COG_COMMAND="my_script"
  * COG_CHAT_HANDLE="imbriaco"
  * COG_PIPELINE_ID="374643c4-3f48-4e60-8c4f-671e3a11c06b"