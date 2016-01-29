
Piping the output of one command into another is a staple of the Unix command-line experience. It enables the "Unix Philosophy" of having simple tools that do one thing and do it well, allowing users to construct processing pipelines to do complex tasks using simple building blocks.

What if you could do the same thing with your chat ops tools? With Cog, you can.

# Pipelines

```
!ec2:list | filter --field="zone" --matches "us-east-1a" | ec2:terminate $instance-id
```
TODO: More about this.

# Redirection

Related to piping output from one command into another is the concept of redirection. On the command line, this can be used to do things like capturing output to a file, e.g., `echo "hello world" > hello.txt`. In the chat domain, we can use redirection to send output to one (or more!) separate chat rooms or users. This can be great for ensuring that everyone that needs to know what's going on is clued in:

```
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
