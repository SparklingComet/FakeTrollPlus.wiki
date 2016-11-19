#### Legend:
* Additions are marked with a plus sign (+).
* Bug fixes and tweaks are marked with an asterisk (*).
* Removal is marked with a minus sign (-).
<p>
## Commands
### + Added /freeze
<p>Permission: _faketroll.freeze_
<p>Description: Freeze a player.
<p>Aliases: _none_
<p></p>
<p></p>
### + Added /fakepay
<p>Permission: _faketroll.fakepay_
<p>Description: Fake a transaction.
<p>Aliases: /fpay
<p>
<p>
### * Updated /ftp message
<p>Permission: _none_
<p>Description: Display plugin help.
<p>Aliases: /ftp help
<p>
<p>
### * Fixed critical bug on /hurt
<p>Description: The plugin threw a _NullPointerException_ when a player's health went under 0.
<p>
<p>
### * Added aliases to /fakebroadcast
<p>Permission: _faketroll.fakebroadcast_
<p>Description: Send an Essentials broadcast message to a single player, making them believe it is a server-wide broadcast.
<p>Aliases: /fbc, /fbroad, /fbroadcast
<p>
<p>
### * Added aliases to /fakealert
<p>Permission: _faketroll.fakealert_
<p>Description: Send a BungeeCord alert message to a single player, making them believe it is a server-wide broadcast.
<p>Aliases: /falert, /fbungeealert, /fbalert, /fakebungeealert
<p>
<P>
<p>
## Configuration
### + Config version 2.0
<p>Description: The configuration has been completely redesigned to allow lots and lots of more settings to customize the plugin, which were absent in previous versions. A few of the changes include:
* Added option to change the /fakebroadcast message;
* Added option to change the /fakealertmessage;
* Added option to change the /fakeafk message;
* Added option to enable/disable the plugin MOTD, for both ops and normal players;
* Added option to change the /fakeban message;
* Added option to change the /fakemsg message;
* Added option to change the /tprandom teleportation bounds (max x and z);
* Added option to enable/disable unexisting names when using /fchat;
* Added option to enable/disable the message on /tpr;
<p>
<P>
<p>
## General Additions & Fixes
### * Huge code cleanup
<p>Description: Changed the whole code structure and made a general cleanup. There will be another cleanup to remove more garbage in further versions.
<p>
<P>
### * Fixed critical bug on /hurt
<p>Description: Description: The plugin threw a _NullPointerException_ when a player's health went under 0.
<p>
<P>
Description: The plugin threw a _NullPointerException_ when a player's health went under 0.