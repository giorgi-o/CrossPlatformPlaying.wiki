## Preface

Implementing EA support was... an adventure.

An adventure that took much longer than expected. I learned so much stuff, but by the same token I hit many roadblocks and dead ends. But by the end of it, I'm very much glad that it's over, and that I managed to accomplish what I set out to do.

The thing is, for the other platforms, they are either very simple (Steam, Twitch, Hypixel), or already have an amazing and brilliant dev community surrounding them that has done all the hard work, and whom I can ask questions if ever I don't understand something.

EA was different. In comparison, the third-party dev community looked more like a desert, with only a few GitHub projects dating back to 2019. I looked for ages for some sort of Discord server or forum for devs like me, like the ones Riot and Epic have, but there doesn't seem to be any. *(If there is and I missed it, or if you want to create one, please don't hesitate to invite me!)*

The reason I chose EA next was because, supposedly, Origin uses XMPP, [according](https://xmpp.org/uses/gaming/) [to](https://en.wikipedia.org/wiki/Origin_(service)#Security_weaknesses) [many](https://news.ycombinator.com/item?id=11160633), [many](http://web.archive.org/web/20190506231849/https://blog.joelj.org/connect-to-ea-origin-chat-using-xmpp-jabber-and-pidgin/) [different](https://www.ctrl.blog/entry/ea-origin-chat-unencrypted.html) [sources](https://answers.ea.com/t5/Origin-Client-Web-Technical/Those-with-Persistent-Friends-List-or-Chat-Issues-Do-y-all-Have/m-p/7481014#M29555), and there was even [a Java implementation](https://github.com/Vrekt/OriginXMPP) I could use to help me figure things out.

Turns out, although EA used XMPP a few years ago, they completely switched to some sort of proprietary protocol. I will probably write some sort of blog post or something detailing all the steps it took to first read the data, then make sense of what it was sending.

But enough about the process, let's get to the result. How does the Origin Friends network... work?

## Authentication

As usual, the first step is to prove that you are who you claim you are, and that is usually done using authentication.

For the legacy authentication used by Origin, take a look [here](https://github.com/Alexis-Bize/ea-origin-auth). For my plugin however, I chose to implement the newer and simpler auth flow used by the new [EA App](https://www.ea.com/ea-app-beta), using the RemID Cookie.

It involves doing two HTTP requests, the first to get an auth code, and the second to turn the auth code into an access token.

### Getting the auth code

Here is the request:

```
GET https://accounts.ea.com/connect/auth?
      
      