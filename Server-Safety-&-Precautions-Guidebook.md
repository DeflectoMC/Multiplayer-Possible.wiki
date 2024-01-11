# A note:

### The risks of hosting your own server, and of renting an external server, are talked about on this page. The majority of people never deal with these risks, so you don't have to worry that much, and thus I hope you enjoy yourself and put these risks into proper perspective.

### This also isn't any legal or "expert" advice, it's simply my best knowledge.

**I'm writing this because I know normally some people haven't ever hosted servers at home (or in general for that matter), and thus some people may need to familiarize themselves with the safety measures involved.**

### **If you run vanilla Minecraft with Multiplayer-Possible, you avoid all of the risks mentioned on this page besides someone knowing your IP address.** 

Which is normally fine, and can be obtained very easily by any website these days. However if you are concerned about someone using your IP to find your rough approximate location, you can use a safe and trusted VPN which will hide your IP address and give you a different one.

If you have a trustworthy friend such as a family member, there is no issue in telling them your IP address.

It only presents a problem if the person wants to scare you with some "extra info" which is really quite common these days and shouldn't scare you at all.

## Safety when Downloading Mods and Plugins

If you only run vanilla Minecraft, then you can't really get malware from that by itself unless you followed a phishing link and decided to install something.

**If you're using Paper or Spigot, make sure to only download safe plugins from widely trusted sources.**

Modrinth, SpigotMC, and Bukkit.org are all places where they check for viruses or otherwise bad code, however it can't be a guarantee.

## How to decompile a plugin, mod, or other jar file's source code

You can see the inner workings of most .jar files by sending them to https://decompiler.com. This will take the unreadable jar files and give you more readable source code.

You can decompile Multiplayer-Possible as well if you want, though it is safe to use.

Stuff like Runtime.getRuntime().exec(), file access, etc. are all things you may want to understand why they are there for.

Code that downloads a file onto your computer (such as using an InputStream and java.nio.Files) is something I'd highly recommend that you review why it's doing that before using said mod/plugin.

## A safer alternative to having many plugins

If you want just one plugin that can do what the almost all the rest can do with the least amount of risks, I recommend [Skript](https://github.com/SkriptLang/Skript) and then downloading some scripts for /spawn, /tpa, etc. Almost anything that can be done with a plugin can be done using a "skript".

By default, Skript files (.sk) can't access any files on your computer or the Java Virtual Machine (JVM). They are like a mini-plugin, except the language (called Skript) is intentionally limited in how much access it has.

If you use Skript **without addons**, you are keeping your server safer from danger, and making sure custom code that runs on your server can only change the gameplay experience, not your PC.

You can also run a Docker instance, VirtualBox, or another virtual machine if Skript isn't your choice, and if you'd like to be extra safe with plugins.

## Alternative methods of self hosting (in comparison to Multiplayer-Possible)

**UPnP is a commonly talked about alternative, however it has been covered by experts as being a major security risk, and I don't recommend it at all.** The protocol itself is broken, and it is disabled by default on most wifis for a reason. **Don't use it at all (it's probably disabled for you too)**.

Port forwarding:
- Port forwarding allows any bot on the internet to join your server's network, which could potentially leave your wifi open to temporary denial of service attacks. However, that's about the only main risk to port forwarding when it comes to using it for video game ports; and it works without users needing to run programs to join. 
- Port forwarding for video games only on proper ports like 25565 is much more secure than UPnP, however you would need to get the network admin in order to port forward.
- **Connection wise, using Multiplayer-Possible is safer than port forwarding** as only the players you specifically allow to join can connect. Multiplayer-Possible also does not require any special access or network admin privileges; it works based off of internet fundamentals that let you connect to places outside your home in the first place.

You can also use a tunneling service, like ngrok or pinggy.io.

However, these will be limited trials for their free plans, as their companies need to make up for their costs somehow.

A monthly subscription to a reverse proxy tunnel will let you host a server at home while giving you a fake IP that protects your real IP.

Players can still discover your IP address on the free trial version of Pinggy, however you have to put that into perspective- by itself your IP address reveals your rough location (i.e. town or city), not everything about you.


## Alternatives to self hosting

If hosting at home doesn't work for you, you are fine to use another service such as Aternos.org for Minecraft.

Any hosting company has to find a way to make up for the costs, and can't run an infinite amount of servers at once.

Aternos is free forever and runs via ads, however the server closes after 5 minutes of nobody being online, after which you'll have to start it up from console again. You also get 1GB of RAM.

It has the most people playing on it currently, with 41,000 players online according to their website as of writing this.

I recommend it for a small group of friends, but not a public server that needs to be up for longer than that.

### Note: If you are using an external hosting service, make sure not to give out your server's console password to strangers.

It's sad enough to say, but I've seen people occasionally telling me how they got locked out of a server they're renting because someone changed their password.

If that ever happens to you, make sure to report it to the hosting company, and see if you can click Reset Password using your email address.

## Good luck and I hope you enjoy running your own server!

These are risks that every server owner has to know about, however there are still thousands of Minecraft servers that are run safely and successfully, and it is possible for you to run one relatively safely too if you follow the right precautions.

Risks can vary from major to minor, and just because there is "a risk" doesn't mean it's not limited in what it can do. The majority of these risks mentioned only have certain effects and can't go any further beyond that.

The two exceptions are the risks of enabling UPnP, and the risks of downloading unsafe plugins. Those are much more serious risks that could compromise your overall security if you're not careful about it.