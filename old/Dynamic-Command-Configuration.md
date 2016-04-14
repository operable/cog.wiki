Some commands need specific tokens, secrets or basic configuration settings for execution. There are variables that need to be set before accessing your accounts at, for example, AWS or Github. This is where command configuration injection comes into play. If you have a bundle or command that needs a key set before use, there are a couple of steps that you need to take and Cog will access that information for each execution of the command.

## Environment Variable `$RELAY_DATA_DIR`

First, you will need to set the `$RELAY_DATA_DIR` environment variable. This variable should be set to any location on your Relay server where you can keep your command configuration files. Relay uses this variable to determine where to look in order to find data for Relay's use. This directory will contain the following directories:
* `bundles` - location where bundles are placed after successful installation
* `carrier_credentials`
* `command_config` - location of potential command execution configurations
* `failed` - location where failed bundles are placed
* `pending` - location where bundles are placed when installing them inside Relay


## Directory Structure of Command Configuration

Note: Prior to version `0.3.0` config files were in json. If you are using an earlier version make sure to convert your yaml configs to json.

The directory structure for `$RELAY_DATA_DIR/command_config`, should be setup such that you can add directory names that are the equivalent to the names of any bundles that you have installed that require a command configuration file. In this directory, place a `config.yaml` file containing all key-value pairs of the necessary information needed for execution. The directory and `config.yaml` file are only necessary if you need to access additional information for a command or group of commands. Otherwise, you may omit the entire structure.

For example, for a hypothetical `github` bundle, you will have a `github` directory under the `$RELAY_DATA_DIR` directory. Remember, there's no need for the bundle directory or file if there is no need for any command execution configuration. Notice how there is no `operable` directory listed in this example.
```
my_command_config_dir
  ├── github
  │   └── config.yaml
  └── mist
      └── config.yaml
```

When setting permissions on the directory and files, please be sure the permissions are set such that the configuration files are readable by the user executing Cog's Relay servers.

Keep in mind that these configuration files will possibly contain passwords and other potentially sensitive information. If the environment variable is not set, the default location of configuration files will be stored at `/path/to/relay/data/command_config`.

## Contents

The contents of the `config.yaml` file should contain all key-value pairs of any necessary information required for command execution. Any configuration items that start with the prefix `COG_` will be filtered out and not used. `COG_` is a protected namespace. All configuration items placed in the configuration file will be injected into and made available in **every** command of the bundle. This means that if there is a command configuration file for a bundle, every command in that bundle, whether or not the data is needed for the command, will have access to that data.

If you have a `config.yaml` file that is empty, no problem, no configuration will be injected just as if it didn't exist in the first place.

The information stored in the command configuration files are accessed by the bundled commands using environment variables. The command pulls from the file directly and uses that information in the execution of the command. All data set in the command execution configuration files takes precedence over other environment variables. For example, if the AWS keys listed in the example below were also environment variables, the keys used in the `config.yaml` file would take precedence over the set environment variables.

Example contents of a `config.yaml` file:
```
---
AWS_ACCESS_KEY_ID: ABCDEFGHIJKLMNOPQRST
AWS_SECRET_ACCESS_KEY: U/nV0+l/Some0Obvious1Fake2Key3For4AWS5
```

Need to update the `config.yaml` file between command executions? No problem. Just update the file and execute your command again. There is no need for a restart of any service or process.