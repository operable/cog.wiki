There are two types of command bundles: **skinny** and **full-figured**

## Skinny
These types of command bundles consist only of a config.json file and must contain a required minimum of data.

Here is what the ping config.json file would look like:
```
{
  "bundle": {
    "name": "ping",
    "type": "foreign",
    "install": "/usr/bin/touch /tmp/ping.installed"
  },
  "templates": [],
  "permissions": [],
  "rules": [],
  "commands": [
    {
      "name": "ping",
      "version": "0.1",
      "executable": "/sbin/ping",
      "enforcing": false,
      "calling_convention": "bound",
      "env_vars": {
        "COG_ARGV_0": "host"
      },
      "documentation": "ping [--count] <host>",
      "options": [
        {
          "type": "int",
          "required": true,
          "name": "count"
        }
      ]
    }
  ]
} 
```

## Full-figured