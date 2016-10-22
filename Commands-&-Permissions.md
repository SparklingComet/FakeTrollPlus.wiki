# Commands and Permissions

## Commands description
Please notice that <arg> represents a required argument, while [arg] represents an optional parameter.
Example: /command <arg1> [arg2]

### /faketrollplus
<p>Description: Show plugin help and version. If the first argument is reload, this will reload the plugin's configuration  file.</p>
<p>Usage: /faketrollplus [reload]</p>
<p>aliases: /faketroll, /ftroll, /troll, /ftp
<p>permission: faketrollplus.reload (Only for _/ftp reload_)

### /fakeop
<p>Description: Make a player believe that they just got opped!
<p>Usage: /fakeop <target>
<p>aliases: _none_
<p>permission: faketrollplus.fakeop

### /fakedeop
Description: Make a player believe that they just got de-opped!
Usage: /fakedeop <target>
aliases: _none_
permission: faketrollplus.fakedeop

### /fakealert
Description: Send a BungeeCord alert message to a single player, making them believe it is a server-wide broadcast.
Usage: /fakealert <target> <message>
aliases: _none_
permission: faketrollplus.fakealert

### /fakebroadcast
Description: Send an Essentials broadcast message to a single player, making them believe it is a server-wide broadcast.
Usage: /fakebroadcast <target> <message>
aliases: _none_
permission: faketrollplus.fakebroadcast

### /fakejoin
Description: Pretend that a certain player joined the game.
Usage: /fakejoin <target>
aliases: /fj
permission: faketrollplus.fakejoin

### /fakeleave
Description: Pretend that a certain player left the game.
Usage: /fakeleave <target>
aliases: /fl
permission: faketrollplus.fakeleave

### /hurt
Description: Hurt a player by applying a certain damage.
Usage: /hurt <target> <HP>
aliases: _none_
permission: faketrollplus.hurt

### /tprandom
Description: Teleport a player to a random location.
Usage: /tprandom <target>
aliases: /tpr
permission: faketrollplus.tprandom

### /portal
Description: Banish the player by sending them very far away. (In the End Dimension)
Usage: /portal <target>
aliases: _none_
permission: faketrollplus.portal

### /spam
Description: Annoy a player.
Usage: /spam <target> <times> <message>
aliases: _none_
permission: faketrollplus.spam

### /clearinv
Description: Clear someone's inventory.
Usage: /clearinv <target>
aliases: _none_
permission: faketrollplus.clearinv

### /fakecrash
Description: Kick a player and show them a Java error message.
Usage: /fakecrash <target>
aliases: /crash, /fcrash
permission: faketrollplus.fakecrash

### /murder
Description: Kill a player.
Usage: /murder <target>
aliases: /assassinate
permission: faketrollplus.murder

### /fakegod
Description: Make your target believe that they just got free god mode!
Usage: /fakegod <target> <on|off>
aliases: /fgod, /fg
permission: faketrollplus.fakegod

### /fakechat
Description: Send a chat message pretending to be someone else.
Usage: /fakechat <target> <message>
aliases: /fchat, /fc
permission: faketrollplus.fakechat

### /fakemsg
Description: Send a private message to someone pretending to be someone else.
Usage: /fakemsg <who-receives-the-msg> <fake-name> <message>
aliases: /fmsg, /fpm
permission: faketrollplus.fakemsg

### /fakeafk
Description: Pretend to be afk or set another player afk.
Usage: /fakeafk <target>
aliases: /fafk
permission: faketrollplus.fakeafk

### /burn
Description: Set the target on fire.
Usage: /burn <target> <time>
aliases: _none_
permission: faketrollplus.burn

### /poison
Description: Apply poison effect on a player for <time> seconds.
Usage: /poison <target> <time>
aliases: _none_
permission: faketrollplus.poison

### /fakeban
Description: Make a player believe they just got banned.
Usage: /fakeban <target> <reason>
aliases: /fban, /fb
permission: faketrollplus.fakeban

### /anvil
Description: Spawn an anvil on the target's head
Usage: /anvil <target>
aliases: _none_
permission: faketrollplus.anvil

### /forcecmd
Description: Force a player to run a command. Keep in mind that the target can only perform commands they are permitted to execute.
Usage: /forcecmd <target> <command> [args]
aliases: /fcmd
permission: faketrollplus.forcecmd