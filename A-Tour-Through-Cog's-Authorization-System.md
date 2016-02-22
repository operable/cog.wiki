The Cog chatbot system comes equipped with a comprehensive and flexible authorization system which allows operators fine-grained control over who is able to execute chat commands, extending even to control over particular _invocations_ of chat commands.

In this document, we will discuss the individual pieces of the authorization system and take a look at how it is used in practice.

# Authorization Rules

At the core of Cog's authorization system are **rules**. Each time a user issues a chat command to Cog, rules governing the execution of that command are looked up and applied to the current invocation. If a match is found, the list of permissions the invoking user has is consulted to see if it includes the permission(s) required in the matching rule. If it does, the command is executed; if not, command processing immediately stops.

To make things concrete, we'll start with a simple authorization rule. (There is actually a separate rule language that can be used to make rather complex rules, but for now we'll start simple. Feel free to read more [detailed explanations](https://github.com/operable/cog/wiki/Detailed-Explanation-of-Authorization-Rules) of how rules are formed. In any event, the details of the language are orthogonal to the authorization system itself.)

```
when command is operable:bundle must have operable:manage_commands
```

This is the simplest form of rule, and gives us all we need to discuss the authorization system. This rule states, in English, that for a user to execute the `operable:bundles` chat command (which allows users to enable or disable entire bundles of commands at once), they must have the `operable:manage_commands` permission granted to them.

With that rule in place, let's say I type the following command invocation in my chat application:

```
!operable:bundle disable github
```
I'm telling Cog to disable all the commands in the `github` bundle. In order for that command to be executed, Cog must verify, according to the rule above, that I have the `operable:manage_commands` permission. It just so happens that I do, so the command succeeds; now nobody can check how many pull requests are open on their favorite repository.

Perhaps you want to restrict the ability to disable a particularly important bundle; perhaps you've written one called `prod` to help manage your organization's production environment. We can add this with a new rule that matches the invocation

```
!operable:bundle disable prod
```
That rule might look like this:

```
when command is operable:bundle
     with arg[0] == "disable"
      and arg[1] == "prod"
must have
   site:manage_prod and operable:manage_commands
```

Here we can see a rule that applies to a very specific invocation of a command. If you have the `operable:manage_commands` permission, you can manipulate bundles in general, but in order to disable the `prod` bundle, you must have the additional `site:manage_prod` permission.

As you can imagine, the ability to define rules like this offers a lot of power. We'll talk more in depth about rules later; the remainder of this document will delve into the specifics of the authorization system itself, explaining the its components and how they all work together.

Rules can be viewed, created, and deleted using the `operable:rules` command. In particular, simple rules of the form `when command is <COMMAND> must have <PERMISSION>` can be created thusly:

```
!operable rules --add --for-command=<COMMAND> --permission=<PERMISSION>
```
Note that both `<COMMAND>` and `<PERMISSION>` must exist, and be typed as fully-qualified names.

# Permissions

As shown in the example rules above, a Cog **permission** can be thought of as a kind of token; if you possess it, you are allowed to carry out certain actions. Permissions may be granted to and revoked from **users** and **groups**, and can themselves be grouped together to form **roles** (more on all these later).

You will notice that permissions have a structure: `operable:manage_commands`, `site:manage_prod`, etc. Permissions are _namespaced_; here we have a `manage_commands` permission in the `operable` namespace, and a `manage_prod` permission in the `site` namespace. In general, every bundle of commands defines its own permission namespace. This allows bundle authors the flexibility to define permissions that are used by commands in the bundle without worrying about conflicting with permissions from any other bundles that happen to be installed on a Cog system. We can have an `operable:manage_commands` permission as well as a `site:manage_commands` permission without any problems.

There are two ways that permissions can be created. The first is through bundle installation. All command bundles have the option to define  permissions and authorization rules to help bootstrap the bundle in a Cog system. The operator is not under any obligation to use these rules or permissions, and is free to define their own, but they are always installed with the bundle.

The second way that permissions can be created is directly by the Cog operator. This is where the special `site` namespace comes into play. `site` is unique; it is the only permission namespace that is _not_ associated with a corresponding command bundle. All permissions created by operators are part of the `site` namespace. It is the mechanism by which the permission scheme may be customized to the needs of the operator's unique environment and use cases.

Permissions can be granted and revoked using the `operable:permissions` command.

## Users

In order for permissions to be useful, we have to have a way to associate them with people invoking commands. The Cog **user** is the unique identity to which **permissions** are ultimately attached.

Each person that can interact with Cog has an associated **user** account. This is also the identity with which a person will interact with Cog's REST API.

It is important to understand that this "Cog User" is _not the same_ as a person's "handle" in a particular chat system. In fact, a Cog user can be associated with multiple handles from different chat systems. For instance, I may be `@cm` in HipChat and `@chris` in Slack, but `cmaier` in Cog. Cog can recognize this and map these various chat handles back to the same Cog user, allowing authorization to be managed centrally and independently of which chat system is in use.

Users are scoped to the entire Cog installation; that is, there is no higher-level namespace (e.g., "organization") into which users are grouped.

## Groups

The simplest way for a particular user to have a permission is for the permission to be directly granted to them. While this is possible, it does not scale well as more users and permissions are added to the system.  If this were the only way to manage permissions, the resulting system would be difficult to manage, and particularly difficult to reason about.

To address this, Cog's authorization system has a few other organizational components, the first of which are **groups**. A group is simply a collection of **users**. Groups allow you to impose some organization to your users, letting you create a scheme that makes sense for your organization.

For instance, you may have a `developers` group that contains the users `alice` and `bob`.

```
developers
  |__ alice
  |__ bob
```

In addition to users, groups may also contain other groups, allowing you to create hierarchies. Perhaps, in addition to your `developers` group, you have an `operations` group, as well as an `engineering` group which contains both `developers` and `operations`.

```
engineering
  |__ developers
  |     |__ alice
  |     |__ bob
  |__ operations
  |     |__ carol
  |     |__ dave
  |__ eve
```
Note that a group may contain both groups and users as direct members.

Permissions can be applied to groups, and cascade automatically (and recursively) to all users and groups contained therein. In the hierarchy above, if a `site:deploy` permission were granted to the `engineering` group, each of `alice`, `bob`, `carol`, `dave`, and `eve` would immediately have that permission. Afterwards, if `frank` joined the `developers` group, he would also have the `site:deploy` permission by virtue of this inheritance. On the other hand, if `dave` left the `operations` group, he would immediately _lose_ this permission (unless, of course, he happened to also have it by virtue of some other route).

On the other hand, if the `developers` group were granted the permission `code:merge` (governing a hypothetical command that could merge pull requests from chat), only members of `developers` would get this permission; the members of `operations` would not have it, and neither would `eve` the sole direct member of the top-level `engineering` group.

Grouping users and assigning permissions in terms of those groups instead of individuals makes administration of a Cog installation much more flexible and easier to reason about.

Groups can be manipulated using the `operable:group` command.

## Roles

Groups help to simplify permission management, but we can do better. The second organizational component of the authorization system is the **role**. Just as **groups** allow you to (ahem) group **users** together, **roles** allow you to group **permissions** together. However, _unlike_ groups, roles are _not_ recursive; they can only contain permissions, never other roles.

Roles provide a shorthand for referring to and granting (or revoking) collections of permissions at once.

As an example, say you had a series of commands for interacting with Amazon's [S3 service](https://aws.amazon.com/s3). There might be an `s3:create` permission for creating buckets, an `s3:list` permission for listing the contents of buckets, an `s3:delete` permission for deleting files, and so on; I'm sure you can come up with several more.

Granting and revoking each of these permissions to users that you would like to serve as "S3 administrators" could become tedious, as administrators should have _all_ of these permissions.

By creating a role called `s3_administrator` and assigning all these S3-related permissions to it, you can now mint new S3 administrators simply by granting them this `s3_administrator` role.

Roles are like permissions, in that they can be granted to users and to groups. If our `s3_administrator` role contains permissions `s3:create`, `s3:list`, and `s3:delete`, then a user assigned role `s3_administrator` behaves exactly as though it had been granted `s3:create`, `s3:list`, and `s3:delete` individually. Similarly, all users that are members of a group that has been granted `s3_administrator` effectively inherit each of `s3:create`, `s3:list`, and `s3:delete`. (This applies also to users that are within a group that is in a group that has been granted a role, etc.)

Changes to the composition of a role take effect immediately. If `alice` has the role `admin` and the permission `site:deploy` is added to that role, `alice` immediately inherits the permission. Likewise, as soon as `site:deploy` is removed from the `admin` role, `alice` loses that permission (unless she also has it via some other route).

Unlike permissions, roles are _not_ namespaced; they are global to a Cog installation. However, we do not have the same concerns as with permissions, because bundles cannot define roles. Rules are also all written exclusively in terms of primitive permissions; in fact, the rule language does not even know that roles exist! Roles are purely an organizational tool for the Cog operator.

Roles can be manipulated using the `operable:role` command.