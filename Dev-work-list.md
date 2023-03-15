By Jib.

A review of ongoing programming work of the Zeusops community, and how each
"worksite" helps us.


## Operationbot refactor

The [zeusops operationbot](https://github.com/zeusops/operationbot) is a
venerable beast, but it needs a few upgrades.

Specifically...

### Testing the operationbot

We don't really know how to validate that the bot works okay right now, unless
we just run it and "shake it" until we're happy.

This makes all sorts of internal rework next to impossible, as it takes too much
effort testing the system.

We should try to add some integration tests to both validate the system works as
it is, helping future internal work by making regressions in feature visible as
test failures.

These tests will also serve as documentation of the features of the bot, helping
further anybody working on the bot in the future.

### Discordlib v2 upgrade

We're using quite an old version of the `discordpy` library, version 1, when the
v2 has been out for a while and is better in just about every way.

But upgrading the bot is hard because the internal data of attendance is very
tightly coupled with the discord bot API.


### Data model decoupling

Part of refactoring the bot to make it easier to work with, would be to separate
the bot's internal data model (how it tracks operations both past and future,
signups, etc) from the rest of the code such as the discord API.

This separation would enable testing individually features of the bot, such as
validating the basic signup features without having to fully launch the discord
components.

This separation would also simplify future migrations from discord to
potentially other platforms, which is valuable in itself, as decoupling data
from communications is always a good idea, engineering-wise.

It could also be useful to abstract away the specifics of this community's ranks
and signups, making it generic, so other organisations could play with the same
software.

Note that this work was started, but not merged in, due to complications in
testing. TODO: Add link to that branch.

### New "Calendar invite" feature

A new feature that would be valuable, is to have signups turned into calendar
invites, such as by email. A user would then get his personal calendar to block
the time for them to play the op, reminding them in a convenient fashion.

The feature was experimented on, to generate "ical events", that can be saved in
your personal calendar. We never completed it, as it needs more integration and
testing.

TODO link that branch.

### Automatically archiving events

Events right now don't actually get archived until a human marks them as archived.

Let's automate that, by having a timer (cronjob?) setting events in the past as archived.

## Documenting hestia, the ArmA server

We should write down common runbooks around operating the ArmA server (named
`hestia`).

Specifically, we'd want to have simple runbooks around the following common
operations:
- updating the server-side mods when a new version of a mod was released
- restarting the server when it's being cagey
- How to connect over `ssh` and run a few routine commands (which ones?)

