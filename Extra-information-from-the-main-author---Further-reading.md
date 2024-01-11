# Extra information about this project

## Code Updates and Information


**The latest version works on both Bedrock and Java Edition**, and uses [Gole](https://github.com/shawwwn/Gole) to translate packets between TCP and UDP when needed.

Gole has a number of benefits compared to other systems:

- Can be used to transport UDP or TCP packets over tunnels
- Tunnels come in 3 forms: TCP, UDP, and KCP
- Hole punching is performed without any third party servers such as STUN
- Works on Symmetric NATs without brute-forcing to guess the port numbers
- Minimal code for developers- you just run a terminal command
- Harder to mess up using it accidentally

However, it is a non-Java solution, and like any Go program, it has individual downloads for each operating system/CPU architecture.

Right now it is slightly inconvenient for users as they have to download the right version of Gole, and I've received criticism from some developers over how Gole gets ran.

However, I think it was the better decision to switch to Gole for now- as code that only works on some users' setups is worse for users *and* developers.

Both of the issues people have mentioned with the latest version are fixable, by adding an auto-download system and a SHA3 hash check.



The original version of Multiplayer-Possible did not use Gole, and was 300 lines of pure Java with 0 dependencies, using `java.net.Socket`. Like hinted at earlier, it only supported some percentage of users, and only Minecraft: Java Edition.

For other users, it unfortunately did not work at all as their particular wifi networks don't support TCP NAT traversal (only UDP).

I made the switch to Gole after I confirmed UDP NAT traversal was working while TCP wasn't, from trial and error with some very generous testers.

The latest version has fixed connection issues for most users.

To be clear though: TCP connections still work for games, they just don't work for hole punching. The current version hole punches over UDP, and uses that to relay the TCP packets.



## Notes in regards to myself (Deflecto) and this project

I have been working on coding this idea for 3 months now. This is not the first repository- it's probably the 6th-8th iteration I've done of this idea, and the third public repository. 

Before publishing this I was met with some unfriendly responses you tend to get on the internet, after I asked some individuals privately if they wanted to help test or develop.

So before going public, I had to rent a virtual desktop and do testing all by myself.

The truth of the matter is though, due to the nature of this involving multiple computers, and a variety of possible wifi networks:

In order to make a good mod that works 100% of the time, I first need to go public, get testers, then find every case where it does and doesn't work for them, and fix it in the cases where it doesn't work.

Please do be respectful in your criticisms, and understand that I do care and I'm attempting to bring these major benefits to everyone; not to gatekeep the knowledge to myself.

In sharing my knowledge, I'm hoping I can enable others like you to create something similar, without having to go through as much time, effort, or trial-and-error development as I did.


## My Previous Related Projects

These projects have more features, some of which I plan to add to Multiplayer-Possible.

However, they rely on STUN, and may break on some wifi networks that are using Symmetric NATs.



- [GameBridge](https://github.com/DeflectoMC/GameBridge/blob/main/README.md)
- [friendjoin](https://github.com/DeflectoMC/friendjoin/)




Feel free to chat about any of my projects here, or share your own!

[Deflecto's Projects Discord Server](http://discord.gg/exJ3zTjUQU)

## Further reading

[Wikipedia: A list of every NAT traversal method](https://en.wikipedia.org/wiki/NAT_traversal)
- There are a few options I don't personally recommend, such as TCP hole punching or UPnP, due to the former not working for some and the latter being not safe + requiring special setup, essentially as much setup as port forwarding requires. However this page summarizes things very well, and lists a lot of other options you can try.

YouTube:

[Multiplayer without a server using UDP holepunching](https://www.youtube.com/watch?v=T9wn1z4FlnA)
- A decent video from an indie game dev

[How NAT Saved the Internet (from IPV4 saturation)](https://www.youtube.com/watch?v=GLrfqtf4txw)
- General NAT explanation

[Simultaneous open - TCP without a server](https://www.youtube.com/watch?v=cNcWe1ZFtGc)
- Awesome video, fine on the security front- however **I recommend not using this anymore** as it didn't work for some users, due to `System.currentTimeMillis()` being out of sync between some users, and some other users' wifi networks not supporting TCP hole punching.

- **However it's a cool technique for learning purposes only**, and it's what I to get the original demo in pure Java to work. The deleted file named `SimplerExample.java` in the repository history contains two examples in 300 and 50 lines.

## Other Resources

Check if you're on a Symmetric NAT, Normal NAT or otherwise in 0.5 seconds using this link:
- https://tomchen.github.io/symmetric-nat-test/

Third party libraries
- [node-datachannel (For Node.js servers/clients)](https://www.npmjs.com/package/node-datachannel)
- [libdatachannel (C/C++ bindings)](https://libdatachannel.org)
- [Ice4J (Pure Java solution)](https://ice4j.org)

All of these libraries iirc require the use of STUN, so they won't fully work on Symmetric NAT setups. They work fine on normal NATs though.

Some of these libraries do allow the use of TURN servers, which if you make a subscription for, can let you host from home without any issues.
