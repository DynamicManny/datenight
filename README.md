# Date Night

Small games for two people who live far apart. Static pages on GitHub Pages, with a free Supabase project keeping both phones in sync.

## Games

| Folder | Game |
| --- | --- |
| `bingo/` | Date Night Bingo |
| `wavelength/` | Same Wavelength |
| `fight/` | Fight Night |
| `lighthouse/` | Keep the Light (built from `lighthouse-src/`) |
| `rainbow-hop/` | Rainbow Hop: a move-along rhythm game for the TV. One phone, its camera tracks the player, cast the screen. Five worlds with their own songs (jump, hands up, karate punches and kicks, dodging), a cartoon character that copies her moves, and a Dress Up room she controls with her hands. Stars unlock worlds, stickers and princess outfits. Progress lives on the phone; no Supabase. |

## Setup

1. In Supabase, open SQL Editor, paste `sql/setup.sql`, and run it.
2. In this repo, open Settings, Pages, and set the source to the `main` branch, root folder.
3. Open `https://<your-github-username>.github.io/datenight/` on both phones and tap who you are.

`config.js` holds the project URL and the publishable key. That key is meant to be public. Never commit a secret or `service_role` key.

## How syncing works

The game keeps an ordered list of events (claim, approve, new cards) in the `events` table. Both phones rebuild the whole game from that list, so they always agree. Phones get updates live over Supabase Realtime and also check every few seconds as a backup.
