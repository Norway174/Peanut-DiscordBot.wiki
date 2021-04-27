Peanut doesn't feature any "hardcoded" ranks or permissions like Admin, Moderator, Developer, Senior Mod, Junior Mod, and ect...
I find those systems to be cumbersome and unnecessarily complicated.

But we can't just let everyone run any command. Commands like Eval can be really dangerous for the host computer running Peanut if anyone could just execute arbitrary Javascript code on it.

Peanut uses a 4 level permission system. Every command has been assigned at least one of those values in their command file. And the command will not be executed if the user doesn't reach the required levels.

Each level has their own set requirement to get.

# The permissions

By default, everyone starts at level 0.  
DM channels always get level 0. For everyone but the bot owner.

Nothing is defined for level 1. This is slot is reserved for later use.

Channel Moderators get level 2. Requires perm: `MANAGE_MESSAGES`  
Which can vary from channel to channel. Or it can be set server wide.

Server Admins get perm 3. Requires server perm: `ADMINISTRATOR`  
This will always be server wide.

Bot Owner get perm 4. Requires ownerID in config.  
Only one bot owner is defined at a time. And it should be the person responsible for hosting Peanut.