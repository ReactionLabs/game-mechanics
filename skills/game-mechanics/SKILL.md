---
name: game-mechanics
description: >
  A pattern library of 20 game mechanics that make games fun, converted from
  "Game Mechanics That Make Games Fun" by @gognaa (shared by Dip, 2026-12-29).
  Use when designing or building a game, a game-like experience, a gamified
  product surface, or when a build needs a specific engagement mechanic:
  risk/reward routing, press-your-luck banking, combos, perfect timing,
  pick-one-of-three upgrades, synergy, hard counters, shared resources,
  telegraphed danger, power spikes, comeback help, closing space, near-miss
  feedback, instant retry, surprise rewards, racing your ghost, hidden
  shortcuts, tension and release, world-opening tools, colliding systems.
  Each mechanic has a build recipe, an example game, the common mistake, and
  a ready instruction. Pick mechanics by the feeling the moment needs, stack
  two or three per loop, and never fake the feedback numbers.
metadata:
  source: "@gognaa, Game Mechanics That Make Games Fun (20 pp., shared 2026-12-29)"
  version: "1.0.0"
---

# Game Mechanics That Make Games Fun

Twenty proven mechanics. Each entry: what it is, how to build it, where it
was seen working, the common mistake, and a ready-to-use build instruction.

How to use this skill:
- Start from the feeling you need (tension, mastery, greed, hope, flow) and
  pick the mechanic that manufactures it.
- Stack two or three per game loop; one mechanic alone rarely carries a game.
- Every mechanic has a stated common mistake. Treat it as a fence, not advice.
- Feedback numbers are always real. The moment a near miss or a reward is
  faked, players stop trusting everything else.

## 1. Risk and Reward
Make the dangerous choice pay more than the safe one. Players scare
themselves, and they enjoy it.
- Build: give a safe option anyone can finish the slow way; put the prize
  next to the danger, in the same place; show both routes before the choice.
- Seen in: Burnout. Driving into oncoming traffic fills your boost.
- Mistake: paying so much for the risk that the safe route is never worth it.
- Instruction: Add a risky route beside every safe one. Faster, about three
  times the reward. Make the danger visible before the player commits.

## 2. Press Your Luck
Let players keep what they have, or bet all of it on one more step.
- Build: grow the pot, each step worth more than the last; let them bank at
  any time with one always-available button; a slip takes everything.
- Seen in: Tony Hawk's Pro Skater. Land the combo and it counts; bail and it
  is gone.
- Mistake: banking automatically. You just removed the decision.
- Instruction: Add an unbanked score that grows faster with every success.
  The player can bank it at any moment. If they get hit first, they lose all
  of it.

## 3. The Combo Meter
Reward players for not stopping. A timer runs down, every hit fills it back
up and raises the multiplier.
- Build: start a short timer (begin with 2 seconds, tune from there); refill
  it on every hit and raise the multiplier at the same time; make the streak
  loud: bigger numbers, brighter colors, higher notes.
- Seen in: Devil May Cry. Style rank climbs with variety, falls when hit.
- Mistake: letting one repeated move keep the combo alive forever.
- Instruction: Add a combo meter. Each hit raises the multiplier and refills
  a 2 second timer. When it runs out, the combo ends. Raise the pitch of the
  hit sound with each step.

## 4. Perfect Timing
Give a much bigger reward for pressing at exactly the right moment.
- Build: make normal timing work (beginners still need a good result); add a
  small perfect window, 80 to 120 ms, then playtest; celebrate it with a
  flash, a sound, and a clear bonus.
- Seen in: Sekiro. Deflect just as the blade lands and the enemy loses
  balance.
- Mistake: hiding the cue. Players cannot time what they cannot see or hear.
- Instruction: Add a perfect window of 100 ms to the main action. Hitting it
  gives triple the effect, a flash, and its own sound. Normal timing still
  works.

## 5. Pick One of Three
Offer three good upgrades and let players take one. Every run becomes their
own.
- Build: offer three, keep one (more than three slows the game); make them
  change the play, prefer new behavior over small number bumps; pause the
  action so they can think.
- Seen in: Slay the Spire. Most fights end with a choice of three cards.
- Mistake: one option that is always the best. Then it is not a choice.
- Instruction: After each level, pause and show three random upgrades. The
  player keeps one. Each changes how they play. Never show three of the same
  type.

## 6. Synergy
Let two weak things become something ridiculous together. Players feel like
they broke the game.
- Build: give every item a tag (fire, oil, coins, speed); make items react
  to tags ("fire does more to anything oily"); let a few combos go wild, the
  best stories come from these.
- Seen in: Balatro. Some jokers add to your score, others multiply it.
- Mistake: balancing until nothing is ever overpowered.
- Instruction: Give every upgrade one or two tags. Make at least a third of
  the upgrades react to other tags. Multiply some effects instead of only
  adding them.

## 7. Hard Counters
Make every strong thing weak to something else, so players keep adapting.
- Build: start with three types, each beats one and loses to one; make the
  counter obvious, shape and color should say it instantly; mix them
  together, one type alone is solved, two is a puzzle.
- Seen in: Pokemon. Water beats Fire, Fire beats Grass, Grass beats Water.
- Mistake: counters so strong the fight is decided before it starts.
- Instruction: Create three enemy types that counter each other in a loop,
  each with a clear shape. Spawn mixed groups so no single weapon solves
  every fight.

## 8. One Resource, Two Uses
Make players spend the same resource on two things they badly need.
- Build: merge two resources (healing and special attacks work well); keep
  it scarce, they should rarely afford both; earn it by playing well, not by
  waiting.
- Seen in: Hollow Knight. Soul heals you or casts spells, earned by
  attacking.
- Mistake: refilling it for free over time. Players will just hide and wait.
- Instruction: Use one energy bar for both healing and special attacks.
  Hitting enemies refills it. Tune it so the player can usually afford only
  one of the two.

## 9. Telegraphed Danger
Warn players before every attack. When they get hit, they blame themselves
and try again.
- Build: wind up with a clear pose for about half a second; strike fast, the
  attack itself can be quick; leave an opening, the recovery is the player's
  turn.
- Seen in: Punch-Out!! Every opponent gives away the punch before throwing
  it.
- Mistake: using the same wind-up for two different attacks too early.
- Instruction: Give every enemy attack three parts: a wind-up of about 0.6 s
  with its own pose and sound, a fast strike, then a recovery where the
  enemy is open to attack.

## 10. The Power Spike
Make players feel weak, then let them be unstoppable for a few seconds.
- Build: build pressure first, let enemies chase the player; flip the roles,
  what hunted them should now run away; end it on a countdown, warn them
  before it runs out.
- Seen in: Pac-Man. One pellet, and the ghosts start running from you.
- Mistake: handing it out so often that strong becomes normal.
- Instruction: Add a rare power-up that makes the player unstoppable for 10
  seconds. Enemies turn and run. Change the music, and flash a warning in
  the last 3 seconds.

## 11. The Comeback
Help whoever is losing, so everyone believes they can still win.
- Build: measure the gap (distance, score, or lives); hand out a chance, not
  a win, the player still has to use it well; fade the help as they catch
  up, no help once the race is close.
- Seen in: Mario Kart. Last place gets the best items, first place gets a
  banana.
- Mistake: slowing the leader for no visible reason. It feels like cheating.
- Instruction: Give better items to players who are further behind, based on
  distance to the leader. Reduce the help as they catch up. Never let it
  guarantee a win.

## 12. The Closing Space
Shrink the safe area over time. Players are pushed together and every match
builds to a finish.
- Build: start wide, give players time to explore; shrink in steps and
  announce each one before it moves; end in a tiny space, the last minute
  should be chaos.
- Seen in: Fortnite. The storm turns a huge island into one small fight.
- Mistake: closing so fast that players die to the zone and not to each
  other.
- Instruction: Add a safe zone that shrinks in five steps. Show the next zone
  on the map 30 seconds early. Damage anyone outside, increasing with each
  step.

## 13. So Close
Show players how near they were when they lost. "Almost" is why they press
retry.
- Build: track the progress (distance, boss health, or time); show it when
  they lose, one bar, one marker, no clutter; mark their best, give them a
  line to beat.
- Seen in: Cuphead. When a boss beats you, you see how far you got.
- Mistake: faking the near miss. Players notice, and they stop trusting you.
- Instruction: On the lose screen, show one progress bar with where the
  player died, their best attempt, and the goal. Put the retry button
  directly under it.

## 14. Instant Retry
Put players back in the game in under a second. Hard games stay fun when
failing is quick.
- Build: cut every screen, no menu, no loading, no confirm; restart close
  by, do not make them replay the easy part; reset everything cleanly, same
  level, same start, every time.
- Seen in: Super Meat Boy. You are running again before you can get annoyed.
- Mistake: a slow death animation that nobody can skip.
- Instruction: When the player dies, restart the attempt in under one second
  with a single button. Do not reload the scene. Reset positions and state
  in memory.

## 15. The Surprise Reward
Keep most rewards small and make a few of them huge. Not knowing is the fun
part.
- Build: always give something, an empty chest just feels bad; make the big
  one rare, start around 1 in 20; build up the reveal, two seconds of
  suspense before the prize.
- Seen in: Vampire Survivors. A chest can hold one, three, or five upgrades.
- Mistake: selling the surprise for real money. That is gambling, not fun.
- Instruction: Make chests drop a small reward most of the time and a huge
  one about 5 percent of the time. Guarantee a huge one after 30 chests. Add
  a short reveal.

## 16. Race Your Ghost
Let players compete with their own best run. The opponent is always exactly
good enough.
- Build: record the best run, save position and rotation over time; play it
  back see-through, it must never block or distract; show the gap live,
  "0.4 s ahead" is all they need.
- Seen in: Trackmania. You restart again and again to beat a ghost by a
  hair.
- Mistake: only offering the world record. Most players will never get near
  it.
- Instruction: Record the player's best run as position and rotation 20
  times per second. Replay it as a see-through ghost with no collision. Show
  the time gap live.

## 17. The Hidden Shortcut
Hide a faster way. Finding it makes players feel smarter than the game.
- Build: leave a small clue, a gap, a coin, a crack in the wall; make it
  take skill, finding it is step one, using it is step two; let it save real
  time, it has to be worth telling a friend.
- Seen in: Super Mario Bros. Run along the ceiling and you find the warp
  zone.
- Mistake: hiding it so well that nobody ever finds it.
- Instruction: Add one hidden shortcut to each level. Hint at it with a
  small visual clue. It should take skill to use and save 10 to 15 percent
  of the level time.

## 18. Tension and Release
Follow every intense moment with a quiet one. Without rest, nothing feels
intense.
- Build: plan the peaks, draw the curve before you build the level; give
  real rest, no enemies, softer music, a nice view; save the highest for
  last, each peak should beat the one before.
- Seen in: Left 4 Dead. A hidden director builds the pressure, then lets you
  breathe.
- Mistake: constant action. After five minutes it is only noise.
- Instruction: Pace each level as peaks and rests. After a big fight, give
  20 to 30 seconds with no enemies and calmer music. Make every new peak
  harder than the last.

## 19. Tools That Open the World
Show players a place they cannot reach yet. Later, give them the tool that
gets them there.
- Build: show the locked place early, they need to remember it; give a tool,
  not a key, it should also be fun everywhere else; lead them back, pass the
  old spot soon after they get it.
- Seen in: Metroid. The Morph Ball turns tiny gaps into new paths.
- Mistake: a tool that works on one door and is never used again.
- Instruction: Place three areas the player can see but not reach. Later,
  give them a movement tool that opens all three. The tool must also be
  useful in normal play.

## 20. Systems That Collide
Make simple rules that affect each other. Players will invent things you
never planned.
- Build: write rules, not scripts ("fire burns grass," everywhere, always);
  connect every new thing, each should touch at least two others; leave the
  exploits in, if it is fun and fair, it is a feature.
- Seen in: Breath of the Wild. Burn the grass, and the rising air lifts your
  glider.
- Mistake: blocking every clever solution so only yours works.
- Instruction: Define global rules between elements: fire burns grass, wind
  spreads fire, water puts it out. Apply them to every object, the player,
  and enemies too.

## Using these outside games
Several mechanics are general engagement design, and Dip's notes from the
night this was captured:
- Risk and Reward is an options design rule: a safe default route, a risky
  route worth about 3x beside it, both visible before the user commits.
- Press Your Luck is a banking decision. In games, never auto-bank; with
  real money on the line, the lesson inverts: pre-commit the bank so the
  feeling cannot override it.
- Telegraphed Danger is an alert rule: warn before the event, leave an
  opening after, and the user blames their own timing instead of the system.
- So Close is an honesty rule: show real progress on a loss, never a
  manufactured near miss.
- Race Your Ghost is a benchmarking rule: yesterday's best run, replayed
  transparently, is the fairest opponent there is.
- Systems That Collide is a platform rule: simple rules that interact beat
  special cases, and emergent uses are features when they are fun and fair.
