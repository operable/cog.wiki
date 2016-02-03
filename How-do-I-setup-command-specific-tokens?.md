# Command Configuration Injection

Some commands need specific tokens or settings for execution, such as AWS or Github. These tokens need to be set before accessing the your accounts. This is where command configuration injection comes into play. If you have a bundle or command that needs a key set before use, there are a couple of steps that you need to take and Cog will access that information for each execution of the command.

First, you will need to set the `$COG_COMMAND_CONFIG_ROOT` environment variable. (Remember, environment variables in the `COG_` namespace are reserved for Cog's use.) This variable should be set to any location on your Relay server where you can keep your command configuration files. Keep in mind that these files will possibly contain passwords and other potentially sensitive information. In this directory, you can setup directories that are the equivalent name as bundles. 

For example, for the `github` bundle, you will have a `github` directory under the $COG_COMMAND_CONFIG_ROOT directory. In this directory, place a config.json file containing all key-value pairs of the necessary information needed for execution. The config.json file is only necessary if you need to access additional information for a command or group of commands. Otherwise, you may omit it. If the file is empty, again, no problem, no configuration will be inject just as if it didn't exist in the first place.

```
my_command_config_root_dir
  |__ github
      |__ config.json
  |__ mist
      |__ config.json
```

When setting permissions on the directory and files, please be sure the permissions are set such that the configurations files are readable by the user executing Cog's Relay servers.

Example contents of the config.json file:
```
{"AWS_ACCESS_KEY_ID": "ABCDEFGHIJKLMNOPQRST",
 "AWS_SECRET_ACCESS_KEY": "U/nV0+l/WaXbYcZd0e1f2g3h4i5j6k7l8m9n0pqr"}
```

Need to update the config.json file between command executions? No problem. Just update the file and execute your command. The command pulls from the file directly and uses that information in the execution of the command. The information set in the command execution configuration files takes precedence over other environment variables.