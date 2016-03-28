Cog v0.3.1

Updates for [0.4.0](https://github.com/operable/cog/wiki/Command-Pipelines-0.4)

Piping the output of one command into another is a staple of the Unix command-line experience. It enables the "Unix Philosophy" of having simple tools that do one thing and do it well, allowing users to construct processing pipelines to do complex tasks using simple building blocks.

What if you could do the same thing with your chat ops tools? With Cog, you can.

# Pipelines

```sh
!ec2:list | filter --field="zone" --matches="us-east-1a" | ec2:terminate $instance-id
```

Pipelines allow you to pass the output of one command into a subsequent invocation, allowing you to achieve things like the above invocation. In English: "List all my EC2 nodes, keep only those in the `us-east-1a` availability zone, and terminate just those instances". It's much easier to compose simple commands in this way, versus writing one command that incorporates listing, filtering, and termination into one operation.

## Command Execution Parameters
Each command in Cog has a number of parameters that affect how it behaves in a pipeline. These are `enforcing`, `execution`, and `calling_convention`, which we detail below.

### `enforcing`
The first, and simplest, execution parameter is `enforcing`. Simply put, this Boolean flag determines whether or not permissions should be checked at all for invocations of this command.

By default, all commands enforce permission checks (`enforcing = true`). This means that an authorization rule must match an invocation and the invoking user must have the specified permission(s) before the command will be executed. In most cases, this is what you want; for instance, terminating machines in EC2 would definitely be an operation you'd want to have permission checks set up for!

There is a class of commands for which this not desirable, however: commands which are simple transformation-style operations which don't call any outside services or have broader side effects in the "real world". Such commands do not need to enforce permissions (i.e., `enforcing = false`). The `operable:echo` command is an example of this, as is the `operable:filter` command, shown below. Needing to assign users permissions to echo or filter data is overkill, as is having to manage authorization rules for the same.

This parameter is set by the command author, and is part of how the command is configured at installation time.

### `execution`

Commands may return a single result, or may return multiple results. In each case, an individual result is a map of key-value pairs; multiple results are simply a list of such maps. When commands are receiving input from a pipeline, the value of their `execution` parameter determines how they process this input.

A command with a `multiple` execution behavior will operate on each input map individually and independently of any others (that is, the command is run _multiple times_). On the other hand, a command with a `once` behavior will receive the list of _all_ results and operate on them in bulk (that is, the command will run only _once_). The default behavior is `multiple`.

A useful analogy to consider is that of SQL resultsets. If you need to operate on each row of a resultset in isolation, you might use a cursor to deal with each row one-at-a-time. This is analogous to the `multiple` scenario. Alternatively, if you need to perform some set-oriented operation on the resultset (perhaps `COUNT`, or `AVG`, which require access to multiple rows at once), you would instead use appropriate queries to operate on the entire set _as a set_. This would roughly correspond to the `once` calling convention.

Some examples will be illustrative. In each case, we'll pipe the output through the `operable:raw` command, which exposes the raw structure of these response maps. (Incidentally, the `operable:raw` command is a non-enforcing command, with a `multiple` execution semantic, and an `all` calling convention (discussed below). As you read, see if you can understand why it _must_ be this way.)

To show all the rules currently in effect for the `operable:permissions` command, I can execute the following command:

```sh
rules --list --for-command=operable:permissions | raw
```

The response is actually a list of maps, one for each rule. Here, we can see there are three:
```json
[
  {
    "rule": "when command is operable:permissions with option[user] == /.*/ must have operable:manage_users",
    "id": "f96ec769-dc85-4c95-a7f0-d87c330510bf",
    "command": "operable:permissions"
  },
  {
    "rule": "when command is operable:permissions with option[role] == /.*/ must have operable:manage_roles",
    "id": "32938757-6e75-48d4-ad6f-6a4012ff0b15",
    "command": "operable:permissions"
  },
  {
    "rule": "when command is operable:permissions with option[group] == /.*/ must have operable:manage_groups",
    "id": "9c75a1e5-8591-4577-97a9-3bfeeaf4317c",
    "command": "operable:permissions"
  }
]
```

The `echo` command happens to have a `multiple` execution setting. If we were to add it to our pipeline, we would expect it to be executed 3 times (once for each input).

```sh
rules --list --for-command=operable:permissions | echo $rule | raw
```

This is exactly what we get:
```json
[
  {
    "body": [
      "when command is operable:permissions with option[user] == /.*/ must have operable:manage_users"
    ]
  },
  {
    "body": [
      "when command is operable:permissions with option[role] == /.*/ must have operable:manage_roles"
    ]
  },
  {
    "body": [
      "when command is operable:permissions with option[group] == /.*/ must have operable:manage_groups"
    ]
  }
]
```

(Note that the output of an `echo` invocation is a map, even though we are echoing a simple string: the rule text. The pipeline execution logic ensures that such data is wrapped in a map to ensure a consistent interface for all commands.)

On the other hand, a command like `operable:unique` has a `once` execution setting. As such, we would expect it to be run a single time using all previous results as a single input set.

First, let's just echo the command a rule applies to:
```sh
rules --list --for-command=operable:permissions | echo $command | raw
```

Since all rules are from the same command, we simply get the command name repeated for as many times as there are rules:
```json
[
  {
    "body": [
      "operable:permissions"
    ]
  },
  {
    "body": [
      "operable:permissions"
    ]
  },
  {
    "body": [
      "operable:permissions"
    ]
  }
]
```

Now, we add `operable:unique` to the pipeline.

```sh
rules --list --for-command=operable:permissions | echo $command | unique | raw
```

```json
{
  "body": [
    "operable:permissions"
  ]
}
```

As expected, our collection of three results is reduced down to a single result; `operable:unique` runs a single time on the entire result set. It must be this way, because executing `unique` multiple times on each individual item in the resultset would essentially be a no-op, as each one-element collection will always have one unique element, by definition.

### `calling_convention`

The `calling_convention` parameter governs the visibility of data for the command; that is, whether or not it has access to all the fields of a result map, or whether it is restricted to only the subset of data that is explicitly exposed to the command via options and arguments.

The latter behavior is the default, and is referred to as `bound`. An example of a command with a `bound` calling convention would be `operable:echo`; it only has access to whatever is passed as its argument. We saw this above when we selectively echoed the rule text returned from the `operable:rules` command.

By contrast, a command with an `all` calling convention will be able to access all the fields of each result map. The `operable:filter` command is a prime example.

For instance, as we saw above, the `rules --list` command returns a list of maps with the keys `id`, `rule`, and `command`. Say we want to exclude the `command` key, since we know that all the rules will be from the same command anyway. For this we can use the `filter` command
```sh
rules --list --for-command="operable:permissions" | filter --return="id,rule" --matches=".*" | raw
```

```json
[
  {
    "rule": "when command is operable:permissions with option[user] == /.*/ must have operable:manage_users",
    "id": "f96ec769-dc85-4c95-a7f0-d87c330510bf"
  },
  {
    "rule": "when command is operable:permissions with option[role] == /.*/ must have operable:manage_roles",
    "id": "32938757-6e75-48d4-ad6f-6a4012ff0b15"
  },
  {
    "rule": "when command is operable:permissions with option[group] == /.*/ must have operable:manage_groups",
    "id": "9c75a1e5-8591-4577-97a9-3bfeeaf4317c"
  }
]
```

The `filter` command requires access to all the keys of the input maps in order to carry out its operation.

It should be noted that `all` commands should be used sparingly, as it can create difficult-to-debug errors if misused. It could make it difficult to meaningfully lock down permissions, so there is an additional restriction that commands with the `all` calling convention must also _not_ be `enforcing` commands.

Continuing with the SQL analogy set up in the discussion of the `execution` parameter above, the difference between the `bound` and `all` calling conventions would be similar to the difference between performing a projection of a relation (e.g., `SELECT first_name, last_name FROM users`) and returning all columns of the relation (e.g., `SELECT * FROM users`).

## Variable Substitution
Recall that the `calling_convention` of a command can either be `all` or `bound`. In the latter case, we select which fields of an incoming result map are available to the command by using variable substitution to bind values from a result to either an option or argument of the command. This technique was used without discussion earlier, but here we take a closer look.

To illustrate, we'll use the `operable:seed` command, which can be used to create arbitrary result maps to feed into a pipeline. Simply pass `seed` a valid JSON string, and the resulting data structure will be passed on to downstream commands.

```sh
seed '{"thing":"stuff"}'
```

```json
{
  "thing": "stuff"
}
```

Using this simple seed data, we can start to experiment with variable binding. Let's use `echo` to return the value of the `thing` key:

```sh
seed '{"thing":"stuff"}' | echo $thing
```
```sh
stuff
```

Cog has taken the _value_ found at the `thing` key in the result map and binds it to argument 0 of the `echo` command. The result is the same as if you typed `echo stuff` directly.

Cog can bind variables in several positions. We have already seen binding arguments. We can also bind option values:

```sh
seed '{"command":"operable:permissions"}' | rules --list --for-command=$command | raw
```
```json
[
  {
    "rule": "when command is operable:permissions with option[user] == /.*/ must have operable:manage_users",
    "id": "b0877b77-5c56-4514-bf33-3a1f5d5d8ae8",
    "command": "operable:permissions"
  },
  {
    "rule": "when command is operable:permissions with option[role] == /.*/ must have operable:manage_roles",
    "id": "7da40026-aaed-41fb-9e5e-f0148e48444c",
    "command": "operable:permissions"
  },
  {
    "rule": "when command is operable:permissions with option[group] == /.*/ must have operable:manage_groups",
    "id": "da83eb97-8d44-4af0-b8a7-bc7abde63622",
    "command": "operable:permissions"
  }
]
```

Option names themselves can also be bound:
```sh
seed '{"flag":"words"}' | wc --$flag "hello world"
```
```json
{
  "words": 2
}
```

Note that commands only have access to the results emitted by the command immediately preceeding them in the pipeline. This command succeeds:

```sh
seed '{"flag":"words"}' | wc --$flag "hello world" | echo $words
```
```sh
2
```

But this command fails because `wc` does not produce a result map with a `flag` key:

```sh
seed '{"flag":"words"}' | wc --$flag "hello world" | echo $flag
```
```
I can't find the variable '$flag'.
```

You can bind multiple values in an invocation, too:

```sh
seed '{"flag":"words","input":"hello world"}' | wc --$flag $input
```
```json
{
  "words": 2
}
```

# Redirection

Related to piping output from one command into another is the concept of redirection. On the command line, this can be used to do things like capturing output to a file, e.g., `echo "hello world" > hello.txt`. In the chat domain, we can use redirection to send output to one (or more!) separate chat rooms or users. This can be great for ensuring that everyone that needs to know what's going on is clued in:

```sh
!tweet "Currently experiencing slow API response times; investigating" > #support
```

It turns out, it's also great for trolling your coworkers, as we'll see :smile:

## Redirection Targets

You can redirect output to chat rooms, individual users, or a combination of both. In the example above, we redirected to our `#support` channel. We could have specified a specific person, as well:

```
!echo "Hi, boss!" > @imbriaco
```

We also expose two alias targets: `me`, which resolves to the user invoking the command, and `here`, which resolves to the channel in which the command was issued. It should be noted that redirecting to `me` behaves identically to interacting with the bot in a 1-on-1 private chat, and redirecting to `here` is identical to the normal behavior of interacting with the bot in a public channel. If that's the case, then why even have these aliases? That brings us to multiple redirects.

## Multiple Redirection Targets

By altering our syntax slightly, we can redirect to any number of destinations; useful for keeping multiple people in the loop.

```
!tweet "Currently experiencing slow API response times; investigating" *> here #support #operations @brent
```

Instead of `>`, we use `*>`. Now the utility of aliases comes into play; we would also probably like a record of what's happening in the current channel, as well as bringing others into the situation.

## Easter Egg: Trolling Your Coworkers
As we stumbled upon here at Operable, redirection can also be used to troll your coworkers. Simply type commands in a private chat with the bot (where nobody can see what you're doing) and redirect the output to the destination(s) of your choice.

```
!echo "Life? Don't talk to me about life!" > #general
```
Remember: with great power comes great responsibility!
