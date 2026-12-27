# A world that never drifts

Code: [mod-tofu-playerbots](https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-playerbots), `src/Bot/TofuPopulation*`

## Problem

Bots gain levels like players do. Left alone, a bot population slowly piles up at the top level, and a new player finds the early zones empty. The usual fix, assigning random levels, keeps the numbers right but makes every bot disposable: nobody you meet today is there tomorrow in the same role.

## Approach

Every bot holds a permanent place in the world: a role, a range of five levels, and a gear tier.

- There are 750 places. A fifth are at the top level for good. The rest are spread evenly over 16 level ranges.
- Roles are ordinary players, gankers (who attack other players in the open world), assassins, elites, and top-level adventurers. Each role is spread evenly over the levels.
- A bot levels normally inside its range. At the top of the range it starts over at whichever level there has the fewest bots.
- About 375 bots are online at once. They play in sessions, and the next to log in comes from the role, level range, and faction furthest below its share.

The level and role counts stay fixed while individual bots keep moving.

## Details that mattered

- Changing the population size or a role's share moves as few bots as possible, so players keep meeting familiar names.
- A bot in a fight, a dungeon, or a player's group is never pulled out. The change waits.
- The rules are plain functions with no game code in them, so they can be compiled and tested against a copy of the real population before they go live.

## Limits

- In the lowest ranges bots level so fast that they bunch near the top until their next login.
- A bot that starts over is visible at its old level for up to about 40 seconds after it logs in.
