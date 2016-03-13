This document details how to install bundles, how to enable and disable them, and how to fully delete them from a Cog system.

# Installing Bundles

## TL;DR
Installing a new command is very simple. We'll discuss the details in a bit, but for the impatient among you, here are the instructions.
> 1. To install a bundle, place the bundle file inside a Relay's `data/pending` directory.
> 1. Once the bundle is installed make it available to chat users by enabling the bundle using cogctl:`cogctl bundles enable <bundle_name>`.

If you'd like to know more, read on!

## Installation Details

All command bundles (with the exception of the embedded `operable` bundle) run under one or more [Relay](https://github.com/operable/relay) processes, which can be on the same machine as the Cog bot or on different machines.

When a new bundle is first installed, Relay will unpack it and register it with its Cog bot. Registration includes the creation of the permissions declared by the bundle, as well as any default rules specified in the bundle's metadata. Once this registration has been successfully acknowledged, the bundle installation is complete, and the bundle's commands are available for use.

It should be noted that any commands that are guarded by authorization rules (i.e., "enforcing" commands) will be available, but nobody will be able to use them yet! This is because the default rules that have been installed can only mention permissions from the bundle (by design), and since these permissions have just been created, no users, groups, or roles will have them yet. At this point, Cog administrators can grant these permissions as they see fit, adjust or add rules that leverage any custom `site` permissions they may have created, or a combination of both. This can be done via the REST API, via chat commands, or through the use of [cogctl](https://github.com/operable/cogctl).

Non-enforcing commands, however, are immediately available for use once a bundle is installed.

As mentioned above, installation requires placing a bundle file into Relay's `data/pending` directory. There are actually a handful of directories that Relay uses to manage its bundles, of which `data/pending` is just one, and it's useful to become acquainted with them. By default, these directories are located within the Relay project directory, but can be customized via configuration changes. The discussion that follows will speak in terms of the defaults.

* `data/pending`
  Relay checks the contents of this directory periodically and installs any new bundle files that it finds. If you want to install a bundle, simply place the bundle file (a `.cog` file for a standard bundle, or a `.yaml` file for a simple bundle) in this directory and within a few seconds (this period is configurable as well), Relay will install it!
Note: prior to version 0.3 configs were in `.json`. If you are using one of those earlier versions replace `.yaml` with `.json`.

* `data/bundles`
  Bundles in this directory are active bundles that have been successfully installed and are actively being served. In the case of standard `.cog` bundles, the decompressed archive are stored here.

  If you want to install a bundle, **do not** place it in `data/bundles` yourself. It will not be recognized by Relay! Place it into `data/pending` and allow Relay to process it appropriately.

* `data/failed`
  If the installation of a bundle failed for whatever reason, every attempt is made to "roll back" the installation completely. Failing bundles are moved into the `data/failed` directory for further triage by operators.

# Enabling and Disabling Bundles

Currently, bundles are installed in an **disabled** state, meaning that the bot won't route invocations of a bundle's commands until an administrator has explicitly enabled the bundle. Enabling a bundle tells Cog to route invocations of a bundle's commands to Relays where the bundle has been installed.

Bundles may be explicitly disabled as well. In this state, they still exist in the database, any authorization rules pertaining to the bundle's commands are retained, and any Relays that happen to be serving the bundle will continue to do so, but the bot will not route any invocations. The bundle and its commands still exist, but they've effectively been "unplugged" from chat. Bundles can be disabled quickly and non-destructively, and can just as quickly be re-enabled.

You might disable a bundle to quickly shut off a problematic bundle; perhaps you discovered a security hole or performance problems in a custom bundle. More commonly, though, you'll disable a bundle as a prelude to deleting it. In this way, you ensure that there will be no Relays servicing invocations from the bundle's commands when you ultimately delete it.

It's a bit analogous to disengaging the clutch before shifting gears when driving a car with a manual transmission. If you don't, you're liable to break things :smile:

The easiest way to disable a bundle is via the built-in `bundle` chat command:

```
!operable:bundle disable my_bundle
```

It can be enabled just as easily:

```
!operable:bundle enable my_bundle
```

Alternatively, you can use [cogctl](https://github.com/operable/cogctl):

```
cogctl bundles disable my_bundle
```
and to re-enable:
```
cogctl bundles enable my_bundle
```

Note that you cannot disable the embedded `operable` bundle.

# Deleting Bundles

Deleting a bundle _completely_ involves removal of all authorization rules governing its commands as well as deletion of all the bundle's permissions. Any custom rules you may have written concerning the commands in the bundle will also be deleted. In this regard, bundle deletion is not reversible. You can re-install to get back the bundle permissions and default rules, but your custom ones will be gone forever. If you only wish to disable a bundle, see above instead.

Deleting a bundle from Cog is currently a multi-step process. In overview:

* Disable the bundle centrally
* Delete the bundle _code_ from each Relay running the bundle
* Delete the bundle _metadata_ from Cog

We have already seen above how to disable a bundle.

To delete the bundle code from each Relay, we turn to [relayctl](https://github.com/operable/relayctl). Unlike `cogctl` which uses Cog's REST API, and can thus be used from any machine that can access Cog, `relayctl` relies on a different communication protocol (distributed Erlang, for the curious) and currently _must_ be run on the same machine running the Relay instance it is to interact with.

From each Relay machine running the bundle, issue the following:

```
relayctl bundles delete my_bundle
```

Once the bundle is deleted on all Relays, we may safely delete the bundle metadata from Cog using `cogctl`:

```
cogctl bundles delete my_bundle
```

In the future, we plan to offer a centralized, single-operation way to achieve this.

# Detailed Details

Just for completeness, be aware that you can safely delete a bundle from any (or all) _Relays_ without first disabling the bundle centrally. In fact, deleting a bundle from a Relay is functionally identical to a network partition occurring between that Relay and the bot (at least as far as that one bundle is concerned; in the case of a real partition, Cog considers _all_ bundles served by the now-disconnected Relay to be unavailable). Taking it one step further, deleting the bundle from all _Relays_ is identical to disabling that bundle centrally. All metadata is retained in Cog's database, and the bundle can effectively be re-enabled by dropping it into the `data/pending` directory of one or more Relays.

One more detail; when you formally disable or enable a bundle, that state is recorded in Cog's database. This means that if you were to disable a bundle, delete it from all Relays, and then re-install it on the Relays, _without first deleting the metadata from Cog_, it would _still_ be disabled. 

On the other hand, if you were to go through the complete deletion process, including metadata deletion from Cog, and _then_ reinstall the bundle on the Relays, the bundle metadata would be re-installed in Cog and, as an effectively new entry in the database, would default to *enabled*.
