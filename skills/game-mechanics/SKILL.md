---
name: game-mechanics
description: >
  Twenty time-tested game mechanics and how to build each one. Use when
  designing or building a game, a game-like experience, or a gamified
  product surface, or when a build needs a specific engagement mechanic:
  risk and reward, press-your-luck banking, combo meters, perfect timing,
  pick-one-of-three upgrades, synergy, hard counters, shared resources,
  telegraphed danger, power spikes, comeback help, shrinking arenas,
  near-miss feedback, instant retry, surprise rewards, racing your ghost,
  hidden shortcuts, tension and release, world-opening tools, and systems
  that collide. Each entry covers what the mechanic does, how to build it,
  a well-known game that uses it, the mistake that ruins it, and a short
  instruction you can hand straight to a builder. Choose mechanics by the
  feeling the moment needs, combine two or three per core loop, and keep
  every feedback number honest.
metadata:
  version: "1.1.0"
---

# Game Mechanics That Make Games Fun

A working library of twenty mechanics that reliably make games engaging.
Every entry follows the same shape: what the mechanic is, a recipe for
building it, a famous example, the error that breaks it, and a ready-made
instruction for whoever is doing the building.

Working notes:
- Begin with the emotion you want the player to feel: suspense, pride,
  greed, relief, momentum. Then pick the mechanic that produces it.
- One mechanic rarely carries a whole game. Layer two or three into the
  core loop and let them interact.
- The common mistake in each entry is the fastest way to kill that
  mechanic. Treat it as a hard rule.
- Never fudge feedback. The moment a player catches a rigged near miss or
  an inflated reward, every other number in the game becomes suspect.

## 1. Risk and Reward
Players love a gamble they chose themselves. Put a safe path and a
dangerous path side by side, and pay the dangerous one far better.
- Recipe: the safe route always works, just slowly. The risky route sits
  in plain sight next to it, with the danger obvious before anyone commits.
- Example: Burnout, where driving into oncoming traffic is how you fill
  your boost meter.
- Ruins it: paying the risky route so much more that the safe route is
  never a real option.
- Build instruction: Beside every safe route, place a faster route worth
  roughly triple the reward. Show the hazard clearly before the player
  enters it.

## 2. Press Your Luck
Give the player a growing pile of winnings and a standing choice: walk
away with it, or risk the whole pile on the next attempt.
- Recipe: each success adds more than the one before. Banking is always
  one press away. One failure before banking wipes the pile out.
- Example: Tony Hawk's Pro Skater, where a combo only counts if you land
  it; bail and the points vanish.
- Ruins it: banking automatically for the player. That deletes the
  decision, and the decision is the entire mechanic.
- Build instruction: Track an unbanked score that accelerates with each
  success. Let the player bank it at any moment. Getting hit before
  banking loses all of it.

## 3. The Combo Meter
String actions together without a pause and the game pays you more for
each link in the chain.
- Recipe: a short countdown starts on the first hit. Every further hit
  resets the countdown and steps the multiplier up. Sell the streak with
  escalating numbers, color, and sound.
- Example: Devil May Cry, where your style rank climbs as you vary your
  attacks and drops when you take a hit.
- Ruins it: allowing a single spammed move to keep the chain alive
  indefinitely.
- Build instruction: Add a combo meter with a two-second decay timer.
  Each hit raises the multiplier and refills the timer; when the timer
  empties, the combo ends. Raise the pitch of the hit sound as the
  multiplier climbs.

## 4. Perfect Timing
An action performed at the exact right instant pays out far beyond the
same action performed a beat early or late.
- Recipe: ordinary timing must still produce a decent result. Layer a
  narrow perfection window on top, roughly 80 to 120 milliseconds, and
  mark a perfect hit with an unmistakable flash, sound, and bonus.
- Example: Sekiro, where deflecting at the moment a blade lands breaks
  the enemy's posture.
- Ruins it: no readable cue. Players cannot time a window they cannot
  see or hear coming.
- Build instruction: Add a 100-millisecond perfect window to the primary
  action. A perfect hit deals triple effect with its own flash and sound.
  Normal timing keeps working at normal value.

## 5. Pick One of Three
At a natural break, present three appealing upgrades and let the player
keep exactly one. The run becomes theirs.
- Recipe: three choices, no more, or the pause drags. Prefer upgrades
  that change how the game plays over upgrades that only nudge a number.
  Freeze the action while they decide.
- Example: Slay the Spire, where most victories end with a choice among
  three cards.
- Ruins it: one choice that is correct every time. A solved choice is not
  a choice.
- Build instruction: After each stage, pause and offer three random
  upgrades; the player keeps one. Each upgrade changes play style. Never
  offer three of the same category.

## 6. Synergy
Individually modest items become absurd in combination, and the player
feels like they outsmarted the designer.
- Recipe: tag everything (fire, oil, currency, speed). Write rules that
  make tags interact, such as fire effects growing against oily targets.
  Let a handful of combinations run genuinely wild; those become the
  stories players tell.
- Example: Balatro, where some jokers add to your score and others
  multiply it, and stacking the two kinds explodes the total.
- Ruins it: tuning every combination down to fairness. A synergy system
  with no spikes is just arithmetic.
- Build instruction: Give every upgrade one or two tags. Make at least a
  third of upgrades react to other tags. Include multipliers, not only
  flat additions.

## 7. Hard Counters
Every powerful option has something it cannot handle, so no single
strategy stays correct forever.
- Recipe: begin with a triangle of three types, each strong against one
  and weak against another. Signal type through silhouette and color so
  recognition is instant. Field mixed groups, because a single-type
  encounter is already solved.
- Example: Pokemon, where Water beats Fire, Fire beats Grass, and Grass
  beats Water.
- Ruins it: counters so dominant that the outcome is settled before the
  encounter begins.
- Build instruction: Create three enemy types in a counter loop, each
  with a distinct shape and color. Spawn them in mixed groups so no one
  weapon clears every fight.

## 8. One Resource, Two Uses
Force a choice by making one scarce resource feed two things the player
desperately wants.
- Recipe: fuse two meters into one; healing and special attacks are a
  classic pairing. Keep supply tight enough that both is rarely
  affordable. Replenish through skilled play, never through waiting.
- Example: Hollow Knight, where Soul powers both healing and spells and
  is earned by striking enemies.
- Ruins it: passive regeneration. Players will retreat and idle until the
  meter refills.
- Build instruction: Run healing and special attacks off a single energy
  bar refilled by landing hits. Tune supply so the player can typically
  afford one use, not both.

## 9. Telegraphed Danger
Every dangerous attack announces itself first. When players get hit, they
blame their own reaction, and they retry instead of quitting.
- Recipe: a readable wind-up, about half a second, with a distinct pose.
  The strike itself may be fast. Then a recovery window, which is the
  player's opening to answer.
- Example: Punch-Out!!, where every opponent's body language gives the
  punch away before it comes.
- Ruins it: reusing one wind-up animation for two different attacks early
  in the game, before players have learned to trust the tells.
- Build instruction: Build every enemy attack in three beats: a wind-up
  near 0.6 seconds with its own pose and sound, a fast strike, and a
  recovery during which the enemy is vulnerable.

## 10. The Power Spike
Let the player feel hunted and outmatched, then briefly hand them total
dominance.
- Recipe: apply real pressure first, with enemies actively pursuing.
  Then reverse the roles so the hunters flee. Signal the ending with a
  countdown or warning before power runs out.
- Example: Pac-Man, where one power pellet turns the ghosts into prey.
- Ruins it: making the spike routine. If unstoppable is the default,
  nothing feels powerful.
- Build instruction: Add a rare pickup granting ten seconds of
  invincibility and offense. Enemies flee while it lasts. Change the
  music, and warn during the final three seconds.

## 11. The Comeback
Quietly tilt fortune toward whoever is losing, so a race or match stays
alive until the end.
- Recipe: measure the deficit in score, distance, or lives. Award a
  genuine chance, never a guaranteed result; the trailing player still
  has to execute. Withdraw the help as the gap closes.
- Example: Mario Kart, where last place draws the strongest items while
  the leader draws a banana peel.
- Ruins it: visibly punishing the leader. Help for the back of the pack
  reads as fairness; a penalty on the front reads as theft.
- Build instruction: Scale item quality to distance behind the leader.
  Taper the assistance as a player catches up. Never let the system hand
  anyone a win outright.

## 12. The Closing Space
Contract the playable area on a schedule. The field forces encounters,
and every match converges on a climax.
- Recipe: open wide and let players roam early. Shrink in announced
  stages, showing each new boundary before it moves. Finish tiny, so the
  last minute is crowded and loud.
- Example: Fortnite, where the storm squeezes a whole island down to a
  single final fight.
- Ruins it: shrinking so quickly that the zone, not other players, does
  most of the killing.
- Build instruction: Add a safe zone that contracts in five stages.
  Display the next boundary thirty seconds before it takes effect.
  Outside damage rises with each stage.

## 13. So Close
When a player fails, show them precisely how close they came. Almost is
the strongest reason to press retry.
- Recipe: track progress as distance, boss health, or time. On failure,
  display it as one clean bar or marker, nothing more. Mark their
  personal best on the same scale so there is a line to chase.
- Example: Cuphead, where the defeat screen charts how far into the boss
  fight you got.
- Ruins it: fabricating the near miss. Players detect it, and the trust
  loss spreads to everything else the game reports.
- Build instruction: On the failure screen, show one progress bar with
  the point of failure, the player's best attempt, and the goal. Place
  the retry button directly beneath it.

## 14. Instant Retry
Failure should cost less than a second. Punishing games stay enjoyable
when restarting is painless.
- Recipe: no menus, no loading screens, no confirmation dialogs between
  death and the next attempt. Restart near the challenge, not at the end
  of a long easy stretch. Reset to an identical starting state every
  time.
- Example: Super Meat Boy, where you are moving again before frustration
  has time to form.
- Ruins it: an unskippable death animation standing between the player
  and the retry.
- Build instruction: Restart the attempt within one second of death on a
  single input. Reset positions and state in memory instead of reloading
  the scene.

## 15. The Surprise Reward
Most rewards are modest; a small share are enormous. The uncertainty
itself is the entertainment.
- Recipe: never award nothing; an empty reward feels like an insult.
  Keep the jackpot rare, around one in twenty. Stretch the reveal with a
  couple of seconds of buildup.
- Example: Vampire Survivors, where a chest might contain one upgrade,
  three, or five.
- Ruins it: attaching the surprise to real-money purchases. That crosses
  from game design into gambling.
- Build instruction: Chests pay a small reward most of the time and a
  large one about five percent of the time, with a guaranteed large one
  by the thirtieth chest. Add a brief reveal sequence.

## 16. Race Your Ghost
The fairest rival is the player's own best performance, replayed beside
them.
- Recipe: record the best run as positions and rotations over time.
  Render the replay translucent, with no collision and no visual clutter.
  Show the live time gap; a number like four-tenths ahead is motivation
  enough.
- Example: Trackmania, where players restart endlessly to shave a hair
  off their own ghost.
- Ruins it: defaulting to the world record. An unreachable ghost teaches
  nothing and motivates no one.
- Build instruction: Record the player's best run at twenty samples per
  second. Replay it as a non-colliding translucent ghost and display the
  live time difference.

## 17. The Hidden Shortcut
Conceal a faster route. The player who finds it feels cleverer than the
game, and tells other people.
- Recipe: plant a whisper of a clue: an odd gap, a stray coin trail, a
  cracked wall. Require skill twice, once to discover it and once to use
  it. Make the time saved real.
- Example: Super Mario Bros., where running along the top of the screen
  leads to the warp zone.
- Ruins it: burying it so deep that effectively nobody ever finds it.
- Build instruction: Hide one shortcut per level and hint at it with a
  subtle visual cue. It should demand skill to use and cut ten to fifteen
  percent off the level time.

## 18. Tension and Release
Alternate intensity with calm. Peaks only register as peaks when valleys
exist between them.
- Recipe: sketch the intensity curve before building the level. Make
  rests genuine: no threats, gentler music, something worth looking at.
  Escalate across the level so the final peak tops every earlier one.
- Example: Left 4 Dead, whose AI director deliberately builds pressure
  and then grants breathing room.
- Ruins it: unbroken action. Five minutes of maximum intensity flattens
  into background noise.
- Build instruction: Pace each level as alternating peaks and rests.
  After a major fight, allow twenty to thirty seconds free of enemies
  with calmer music. Each peak should exceed the previous one.

## 19. Tools That Open the World
Early on, show the player somewhere they cannot reach. Much later, hand
them the tool that gets them in.
- Recipe: make the locked area visible and memorable from the start.
  The reward should be a tool, not a key, and the tool should be fun
  everywhere, not only at that door. Route the player back past the old
  spot soon after the tool arrives.
- Example: Metroid, where the Morph Ball turns narrow gaps into new
  routes across the whole map.
- Ruins it: a single-purpose tool used at one door and never again.
- Build instruction: Place three areas the player can see but not enter.
  Later grant a movement tool that opens all three, and make that tool
  valuable in ordinary play as well.

## 20. Systems That Collide
Write a few simple universal rules and let them interact. Players will
discover combinations you never designed.
- Recipe: state rules globally and apply them everywhere, always: fire
  burns grass, no exceptions by location. Every new element should
  interact with at least two existing ones. When players find an exploit
  that is fun and fair, keep it.
- Example: Breath of the Wild, where burning grass creates an updraft
  that lifts your glider.
- Ruins it: patching out every clever solution until only the intended
  one survives.
- Build instruction: Define global elemental rules: fire ignites grass,
  wind spreads fire, water extinguishes it. Apply them uniformly to
  scenery, enemies, and the player.

## Using these outside games
Most of these mechanics are really principles about motivation and
feedback, and they transfer to products, dashboards, and workflows:
- Risk and Reward is a choice-architecture rule: present a safe default
  route and a visibly riskier route worth about three times more, with
  both on screen before the user commits.
- Press Your Luck is a lesson about banking decisions. In a game, never
  bank for the player. Where real money is involved, invert it:
  pre-commit the exit so a hot streak cannot talk anyone out of it.
- Telegraphed Danger is an alerting rule: warn before the event, leave a
  clear opening to act after it, and users will blame their own timing
  rather than the system.
- So Close is an honesty rule: on any failure screen, show genuine
  progress toward the goal. A manufactured near miss destroys trust in
  every other number you report.
- Race Your Ghost is a benchmarking rule: a person's own previous best,
  shown transparently, is the fairest comparison that exists.
- Systems That Collide is a platform rule: a handful of simple rules that
  interact will outperform a thicket of special cases, and the uses
  people invent on top are features when they are fun and fair.
