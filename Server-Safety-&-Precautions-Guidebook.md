# A note:

### The risks of hosting your own server, or of renting a server, are talked about on this page. The majority of people never deal with these risks, so you don't have to worry that much, but it's worth mentioning for some people.

### This also isn't any legal advice, it's simply my best knowledge.

## Safety when Downloading Mods and Plugins

If you only run vanilla Minecraft, then you won't get malware from that.

If you're using Paper or Spigot, make sure to only download safe plugins from widely trusted sources.

Modrinth, SpigotMC, and Bukkit.org are all places where they check for viruses, however it can't be a guarantee.

## A safer alternative to having many plugins

If you want just one plugin that can do the most things with the least amount of risks, I recommend [Skript](https://github.com/SkriptLang/Skript) and then downloading some scripts for /spawn, /tpa, etc. Almost anything that can be done with a plugin can be done using a "skript".

By default, Skript files (.sk) can't access any files on your computer or the Java Virtual Machine (JVM), so if you use Skript without addons, you are keeping your server safer from danger, and making sure custom code that runs can only change the gameplay experience, not your PC.

You can also run a Docker instance, VirtualBox, or another virtual machine if Skript isn't your choice and you'd like to be extra safe with plugins.

## Alternative methods of self hosting

UPnP is a commonly talked about alternative, however it has been covered by experts as being a major security risk, and I don't recommend it at all. The protocol itself is broken, and it is disabled by default on most wifis for a reason. Don't use it (it's probably disabled for you too).

Port forwarding allows any bot on the internet to join your server's network, which could potentially leave your wifi open to temporary denial of service attacks. However, that's about the only main risk to port forwarding, and it works without users needing to run programs to join. Port forwarding is more secure than UPnP, however you would need to get the network admin to port forward.

Connection wise, using Multiplayer-Possible is safer than port forwarding as only the people you allow to join can connect. Multiplayer-Possible also does not require any special access or network admin privileges; it works based off of internet fundamentals that let you connect to places outside your home in the first place.


## Alternatives to self hosting

If hosting at home doesn't work for you, you are fine to use another service such as Aternos.org.

Any hosting company has to find a way to make up for the costs, and can't run an infinite amount of servers at once.

Aternos is free forever and runs via ads, however the server closes after 5 minutes of nobody being online the server. You also get 1GB of RAM.

It has the most people playing on it currently with 41,000 players online according to their website as of writing this.

**If you are using an external hosting service, make sure not to give out your server's console password to strangers.**