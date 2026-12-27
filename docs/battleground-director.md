# Teaching a team to play as one

Code: `mod-tofu-battle-director`, private while the licensing of the modules it started from is sorted out.

## Problem

Warsong Gulch is capture the flag, ten against ten. When each bot picks its own goal, several chase the same target, nobody guards, and the bot carrying the flag runs home alone.

## Approach

A director looks at the whole match once a second and gives every bot a job: guard, escort, chase, fetch a dropped flag, attack in a group, or hold midfield. The existing bot code still does the walking and fighting, so the director only decides who does what.

- Each team rolls a style per match: offensive, balanced, or defensive.
- The number of guards depends on the score, the time left, and the style.
- Attackers gather and go in together instead of trickling in one by one.
- Real players are never given orders. The plan is built around them: a player standing in the flag room counts as a guard.

## Details that mattered

- Jobs are sticky. A bot keeps its job unless the situation really changes, because replanning from zero every second makes a team dither.
- Both teams follow the same rules, so neither side gets a hidden advantage.
- The planner has no game code in it. It takes a description of the match and returns jobs, so it can be tested without running a server.

## Status

Built for Warsong Gulch. The planner passes its offline tests, and testing in live matches is still to come.
