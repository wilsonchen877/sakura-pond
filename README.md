# Sakura Pond — A Cozy Cat Fishing Day 🌸🐱🎣

[![make.fun competition](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200) [![rank](https://make.fun/badge/best-fishing-game-20261213-1200/wilsonchen877/sakura-pond/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200) [![reward](https://make.fun/badge/best-fishing-game-20261213-1200/wilsonchen877/sakura-pond/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

A complete, original, hand-drawn storybook fishing game in **one self-contained HTML file**.
Mochi the cat has three minutes of daylight on a wooden dock under the cherry blossoms.
Cast into the pond, hook what bites, fight it in, fill the basket, sell it at the dock
shop, and upgrade your gear before sunset.

![Reeling in a Sakura Koi](screenshots/02-reeling.png)

## How to play

Open `game/index.html` in any desktop browser (Chrome recommended). It plays fully
offline — no network requests, no external assets, fonts, or sound files. Everything
(the cat, fish, pond, UI, and music-box sound effects) is drawn and synthesized in code.

1. **Aim & cast** — Move the mouse over the water; a dotted arc previews your cast and a
   label shows the depth zone (Shallows / Mid-water / The Deep). **Click** to cast.
   Deeper water hides rarer, more valuable fish.
2. **Wait for the bite** — A fish shadow circles your bobber. When it dips and a big
   **!** pops, **click or press Space** fast to hook it. Miss twice and it swims off.
3. **Reel it in** — **Hold** mouse/Space to reel, **release** when the fish surges.
   Keep the tension needle in the **green zone** for the fastest retrieve; pin it in
   the red and the line snaps. Rarer fish fight much harder.
4. **Catch card** — Every landed fish shows its species, rarity, weight, and coin value,
   and goes into your basket.
5. **Log & shop** — Press **L** (or the "Log & Shop" button) any time between casts to
   see today's catch log and what the day is worth so far, **sell the whole basket**,
   and buy upgrades: better **rod** (reels faster), **bait** (quicker bites, rarer
   fish), and **line** (tension builds slower). Each has 4 tiers.
6. **Beat the sunset** — The day lasts **3 minutes** (timer top-right; it pauses while
   you shop or admire a catch). At sunset your remaining basket sells automatically and
   you get a summary: coins earned, fish caught, best streak, and best catch.

Chain catches without a miss or a snapped line to build a **streak bonus** (+10% value
per streak level, up to +50%).

## Controls

| Input | Action |
|---|---|
| Mouse move | Aim the cast |
| Click / Space | Cast · hook the bite |
| Hold mouse / Space | Reel in (release to ease tension) |
| L or B | Open/close Catch Log & Shop |
| M | Sound on/off |
| Esc | Close shop |
| Enter | Start / confirm / restart |
| Touch | Tap to cast/hook, hold to reel (basic support) |

## Features

- **10 fish species** across 5 rarity tiers (Common → Legendary): Pond Minnow, Bluegill,
  Sunny Perch, Rosy Barb, Rainbow Trout, Moon Catfish, Sakura Koi, Golden Koi,
  Crystal Eel, and the legendary Pond Dragon — each hand-drawn on canvas with its own
  pattern, weight range, depth preference, and fight strength.
- **Three mini-games in one loop**: arc-preview casting with depth zones, a reaction
  bite-timing moment, and a hold/release tension reeling fight with surges.
- **Economy**: basket of unsold fish, sell-all shop, 3 upgrade tracks × 4 tiers,
  streak bonus, coins/basket/catches/rod/bait/day-timer HUD always visible.
- **Storybook scene**: pastel sky, snow-capped lavender mountains, torii gate, cherry
  trees with falling petals, layered sparkling water with swimming fish shadows, lily
  pads, reeds, a glowing paper lantern, and Mochi the scarf-wearing cat fisher.
- **Juice**: splashes, ripples, sparkle bursts, hearts, screen shake on big fish,
  strain marks on an over-tight line, toasts, and WebAudio oscillator sound effects
  (cast whoosh, bite ding, reel clicks, coin chime, catch fanfare).
- **Start screen** with how-to-play and an **end-of-day summary** with restart.
- **Demo staging for screenshots**: `?demo=1` fish hooked mid-reel with tension meter,
  `?demo=2` catch log & shop with the day's earnings, `?demo=3` the bite moment.

## Files

- `game/index.html` — the entire game (inline CSS + JS, canvas, ~67 KB)
- `screenshots/` — 1280×800 renders: title, reeling, log & shop, bite moment
- `README.md` — this file
