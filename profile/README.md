## Tofu Worldview

A private World of Warcraft server where most of the players are bots.

I run it at home for a handful of friends. It is built on [AzerothCore](https://www.azerothcore.org), an open-source server for the 2008 expansion Wrath of the Lich King, and on the [mod-playerbots](https://github.com/mod-playerbots/mod-playerbots) project, which adds computer-controlled players. I use it as a testbed for agent design: hundreds of agents with their own roles, goals, and temperaments share one persistent world with real people.

### What the work involves

- Agents: a fixed population of 750 bots, about half online at a time, that level, fight, trade, group up, and take orders from players.
- Game systems in C++: new modules and reworked forks for quests, character progression, professions, battlegrounds, and an in-game economy.
- Data: custom SQL and binary client tables, generated from one source so the server and every player's game client agree.
- Client: Lua addons, plus a launcher for Windows and Mac that keeps each player's game up to date.
- Operations: builds that compile while the server stays up, crash recovery, and encrypted nightly backups with a restore test.

### How it fits together

```mermaid
flowchart LR
  P[Friend's PC: launcher, game client, Lua addons] --> A[Login server]
  P --> W[World server, C++]
  A --> D[(MySQL)]
  W --> D
  B[Bot engine and agent modules] --> W
  M[Gameplay modules] --> W
  G[GitHub] -->|source, builds| W
  G -->|client patches| P
```

### Where to start

- [A world that never drifts](https://github.com/Tofu-Worldview-AzerothCore/.github/blob/main/docs/bot-population.md): keeping 750 bots spread evenly over 80 levels.
- [Teaching a team to play as one](https://github.com/Tofu-Worldview-AzerothCore/.github/blob/main/docs/battleground-director.md): a shared plan for bots in a capture-the-flag battleground.
- [Changing a large codebase without owning it](https://github.com/Tofu-Worldview-AzerothCore/.github/blob/main/docs/staying-upstream.md): how the forks and core changes keep up with their originals.
- [All repositories](https://github.com/Tofu-Worldview-AzerothCore/.github/blob/main/docs/repositories.md), grouped by what they do.

The modules, forks, and client patches are public. A few repositories, such as the server's own scripts and backups, are private.

This is a personal side project for one small server. It is not built for wide deployment and comes with no support. Not affiliated with AzerothCore or Blizzard Entertainment.
