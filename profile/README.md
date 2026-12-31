# Tofu Worldview

Autonomous agents in a persistent multiplayer world, built on open-source MMO server code.

## Project

Tofu Worldview is a World of Warcraft 3.3.5a private server, forked from AzerothCore and inspired by mod-playerbots. It is a testbed for agent design: computer-controlled players that quest, trade, form groups, and fight in a shared world alongside human players.

- **Agents:** computer-controlled players with roles, group behavior, and commands, extended through the playerbots modules here.
- **Testbed:** a full game world with combat, economy, quests, and social systems, where agent behavior can be observed and changed live.
- **Open source:** every module, fork, tool, and client patch is public, so the work is transparent and reusable.

**Disclosure:** this is a personal side project, maintained for one small private server. It is not built for deployment, scale, or production use, and it comes with no support. This is also not intended for any serious whitepaper research. Maybe a blog or YT video.

Not affiliated with AzerothCore or Blizzard Entertainment.

## Repositories

The active public repositories, by what they do. "Fork" means the module builds on someone else's work, which its README credits.

#### Agents and bots

- [mod-tofu-playerbots](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-playerbots): The bot engine (fork): fixed population, roles, temperament, formations, and gear.
- [mod-tofubots-adjustments](https://github.com/Tofu-Worldview-AzerothCore/mod-tofubots-adjustments): How the bots in a player's own group follow, fight, quest, and report.
- [mod-tofu-autonomous-altbots](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-autonomous-altbots): A player's offline characters play on their own (fork).
- [mod-tofu-dungeon-clear](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-dungeon-clear): Bot parties that clear whole dungeons (fork).
- [mod-tofu-llm-chatter](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-llm-chatter): In-character chat for bots, written by a language model (fork).
- [addon-tofu-bot](https://github.com/Tofu-Worldview-AzerothCore/addon-tofu-bot): The in-game control bar for commanding bots.

#### Progression and challenges

- [mod-tofu-individual-progression](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-individual-progression): Play the original game and its two expansions in order, per character (fork).
- [mod-tofu-individual-progression-announce](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-individual-progression-announce): Tells players what to clear next (fork).
- [mod-tofu-challenge-modes](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-challenge-modes): Optional rule sets such as one life or low-quality gear only (fork).
- [mod-tofu-realm-first-titles](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-realm-first-titles): One-time titles, kept fair on a server with bots (fork).
- [mod-tofu-individual-xp](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-individual-xp): Each player sets their own experience rate (fork).
- [mod-tofu-group-xp](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-group-xp): Friends of different levels group without losing experience.
- [mod-tofu-skip-dk-starting-area](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-skip-dk-starting-area): Skip the Death Knight starting zone (fork).
- [mod-tofu-racial-trait-swap](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-racial-trait-swap): Trade a race's traits for another's (fork).
- [mod-tofu-uac](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-uac): Every race can play every class (fork).

#### Players and characters

- [mod-tofu-forever-journal](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-forever-journal): One window for every dungeon, quest, and collectible, with progress (fork).
- [mod-tofu-character-services](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-character-services): Name, race, and faction changes, and restoring characters, without an admin.
- [mod-tofu-starting-setup](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-starting-setup): A starter kit and first-login setup.
- [mod-tofu-quest-shelf](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-quest-shelf): Holds quests beyond the 25 the game client allows.
- [mod-tofu-quest-tweaks](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-quest-tweaks): Switches for tedious stock quests.
- [mod-tofu-pocket-portal](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-pocket-portal): A teleport menu driven by a text file (fork).
- [mod-tofu-innkeeper](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-innkeeper): An innkeeper whose menu is a YAML file, reloaded live.
- [mod-tofu-instance-reset](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-instance-reset): Clears dungeon and raid lockouts (fork).
- [mod-tofu-cast-at](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-cast-at): Cast area spells without aiming by mouse.
- [addon-tofu-mail-next](https://github.com/Tofu-Worldview-AzerothCore/addon-tofu-mail-next): A mailbox addon.

#### Economy and professions

- [mod-tofu-ah-bot-plus](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-ah-bot-plus): Bots that stock the auction house and buy from it (fork).
- [mod-tofu-exchange](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-exchange): A goblin banker with bonds and other financial products.
- [mod-tofu-npc-gambler](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-npc-gambler): Three dice and betting games (fork).
- [mod-tofu-no-crafting-cd](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-no-crafting-cd): Removes multi-day crafting waits.
- [mod-tofu-profession-tomes](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-profession-tomes): Tomes that teach a profession at a high skill.
- [mod-tofu-skill-unlearn](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-skill-unlearn): Fixes the Unlearn button for professions.
- [mod-tofu-auto-gather](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-auto-gather): Per-character minimap tracking of herbs, ore, and fish (fork).
- [mod-tofu-node-glow](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-node-glow): Makes herbs and ore visible in the world.
- [mod-tofu-autofish](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-autofish): Fishing that repeats until stopped (fork).
- [mod-tofu-aoe-loot](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-aoe-loot): Loot every nearby corpse at once, fairly in groups (fork).

#### Combat, travel, and collections

- [mod-tofu-dynamic-scaling](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-dynamic-scaling): Scales dungeons and raids to the group (fork).
- [mod-tofu-raid-buffs](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-raid-buffs): Keeps group spells balanced when they reach a whole raid.
- [mod-tofu-spell-fixes](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-spell-fixes): Makes class spells do what their tooltips say.
- [mod-tofu-battlegrounds](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-battlegrounds): Separate daily rewards for two battleground bonuses.
- [mod-tofu-buff-vendor](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-buff-vendor): Shops for level 19 battleground characters.
- [mod-tofu-fly-in-old-world](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-fly-in-old-world): Flying on the two original continents (fork).
- [mod-tofu-random-mount](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-random-mount): Summons a fitting mount for where you stand.
- [mod-tofu-retail-collection](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-retail-collection): Mounts and pets from later expansions (fork).

#### Infrastructure

- [patches](https://github.com/Tofu-Worldview-AzerothCore/patches): The launcher and the client patches it installs.
- [signup](https://github.com/Tofu-Worldview-AzerothCore/signup): The page where friends create an account.
