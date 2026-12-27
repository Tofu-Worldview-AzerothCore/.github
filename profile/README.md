## Tofu Worldview

Imagine a small online world that runs on one computer at home: a persistent map with towns, wildlife, quests, an economy, and a few hundred computer-controlled characters who quest, trade, group up, and fight alongside the handful of real people who log in. That's Tofu Worldview.

Under the hood it's a private server for World of Warcraft: Wrath of the Lich King (the 2010 version), built on [AzerothCore](https://www.azerothcore.org/), an open-source C++ reimplementation of the game's server, and the [mod-playerbots](https://github.com/mod-playerbots/mod-playerbots) project for the computer-controlled players.

Why build it? Partly for fun, and partly because it's a great sandbox for things I care about as a CS researcher: lots of autonomous agents sharing one world, behavior you can watch and tune live, and a large, long-lived open-source codebase to work in.

The server itself is just for me and a few friends. The code is all here and open source: my own modules, forks of community modules with fixes and new features, and the tools and client patches that tie it together. Where a fix or feature is useful beyond this server, the goal is to send it back to AzerothCore and the module authors.

Not affiliated with AzerothCore or Blizzard Entertainment.
