# Cut the Country

**The world in two, with a single line.**

A daily browser game: every day, one country to cut into two pieces of equal area, with a single straight line.

**Play:** https://tomttk.github.io/cut-the-country/

## How it works

Today's country appears on an old explorer's chart. You place a first point, then a second one on the other side: the line runs from edge to edge, a small plane flies the route across the map, and the map tears in two along it. The goal is to get as close as possible to a 50 / 50 split.

Only one cut counts per day. Every player gets the same country, and a new one arrives every day at midnight.

| Medal | Rating | Gap from 50 / 50 |
|-------|--------|------------------|
| 🏆 Trophy | Perfect | less than 0.25 points |
| 🥇 Gold | Excellent | less than 1 point |
| 🥈 Silver | Well done | less than 2.5 points |
| 🥉 Bronze | Not bad | less than 5 points |
| 🫠 No medal | Missed | 5 points or more |

## Features

- **Today's country**: one cut per day, with a result you can share without revealing the country (the medal emoji and the two shares).
- **Practice**: random countries, as many as you like. After a cut, a click or tap on an empty part of the map moves on to another country.
- **Medals**: the medal drops in next to the verdict with a small metallic clink. The statistics show your medal count, and the help shows the scale.
- **Missed cuts**: no medal, but something to learn from. The line parallel to yours that would have split the country 50 / 50 is drawn on the map, the result says how many points short of bronze you were, and you get a consolation prize in the style of the version (a plaster, a broken pixel heart, a cracked compass).
- **Statistics**: days played, average gap, best gap, current streak, and the medal count.
- **Throwing the pieces**: once the result is shown, grab either half of the country with the mouse or a finger and throw it anywhere in the window. Pieces fall, spin, bounce off the window edges and off each other.
  - A hard knock tears a piece in two along a ragged line, with a few paper crumbs; a very hard one breaks it again. A piece simply dropped lands whole.
  - Nothing breaks over the map, and a piece that has left the map cannot come back in, so the playing area stays clear.
  - Broken bits disappear 2.5 seconds after breaking, fading and shrinking in the last 0.6 seconds. Picking one up pauses its countdown, which restarts when you let go. Whole pieces fade after 6 seconds without moving.
- **Mouse**: two clicks, or a drag from one side to the other. Esc or right-click cancels before the second click.
- **Touch**: tap two points (or swipe across). The line then waits: drag a point to adjust it, drag elsewhere on the map to move the whole line, or use two fingers to move both points at once. The cut only happens when you tap "Cut here". This button only appears on phones and tablets.
- **Seasons and holidays**: the page changes through the year. Each season has its own drifting particles and a small ornament on the map (snow and a snow cap in winter, blossom in spring, butterflies and a corner sun in summer, falling leaves in autumn), and holidays take over on their dates (see below). The round badge next to the title shows the current decoration and turns it on or off.
- **Country flag** next to the country name, drawn in the page so it also shows on Windows.
- **Sound**, generated in the browser: a propeller plane crossing the map and paper tearing on every cut, a short tune that depends on your rating (brass and timpani for a perfect cut, a rolling boulder for a miss), and thuds, whooshes and cracks when you throw the pieces. The speaker button or the M key mutes it.
- **Accessibility**: menus work with the keyboard, medals are told apart by shape and name as well as colour, and animations are reduced when the system asks for it.

## Visual styles

The game exists in three visual styles that share the same code:

- **Adventure** (this repository): an antique chart taped to a leather desk, with compass roses, rhumb lines, the real meridians and parallels of the day's country, engraved water lines along the coast, a red dashed route, luggage tags for the results and a field notebook for the help.
- **Workshop**: paper cut-outs on a green cutting mat.
- **Pixel**: pixel art in the colours of the day's country, with small crowds waving its flag.

## Seasons and holidays

| Decoration | When | What you see |
|------------|------|--------------|
| Winter | December to February | Snowflakes, snow on top of the map |
| Spring | March to May | Falling petals, a blossom branch |
| Summer | June to August | Butterflies, warm motes, a sun in the corner |
| Autumn | September to November | Falling leaves, a few on the map |
| Holiday season | 18 to 30 December | Snow, sparkles, a string of lights |
| New Year | 31 December to 2 January | Confetti, fireworks, streamers |
| Lunar New Year | 7 days from the date of the year | Blossom, gold sparkles, red lanterns |
| Valentine's Day | 13 and 14 February | Rising hearts, a heart-shaped wax seal |
| April Fools' Day | 1 April | Paper fish swimming by, one taped to the map |
| World Music Day | 21 June | Rising notes, a stave across the map |
| Halloween | 24 to 31 October | Bats, embers, pumpkins, a cobweb |

Seasons are reversed in the southern hemisphere, guessed from the time zone. Decorations follow each visual style: pixelated in Pixel, aged ink colours in Adventure. They stay still when the system asks for reduced motion. To preview one, add `?decor=` and its name to the address, for example `?decor=halloween` (names: winter, spring, summer, autumn, winterfest, newyear, lunar, valentine, aprilfools, musicday, halloween), or `?decor=off` to hide them.

## Languages

The game is available in 13 languages, with English as the default: English, Français, Español, Deutsch, Italiano, Português, Nederlands, Polski, Türkçe, Русский, 日本語, 한국어 and 简体中文. The flag button next to the sound button opens the list. The choice is saved in the browser, and country names, numbers and the share text follow the selected language.

## How areas are measured

Each country is drawn with a Lambert azimuthal equal-area projection centred on the country. This projection preserves areas: the proportions on screen match the real surfaces, even for large countries such as Russia or Canada.

Small, remote territories (overseas islands, distant archipelagos) are left out to keep the shape playable.

## Technical notes

- A single `index.html` file, with no dependencies and no build step. Icons are embedded in the page.
- Drawing on `<canvas>`, sounds generated with the Web Audio API.
- Thrown pieces are rigid bodies simulated in the page: their simplified outlines collide with the window edges, the map and each other.
- Country outlines loaded at startup from jsDelivr, with several fallback sources: amCharts geodata, Natural Earth (world-atlas), Apache ECharts.
- Country names in the selected language via `Intl.DisplayNames`, numbers in the local format via `Intl.NumberFormat`.
- Statistics and preferences stored in the browser (`localStorage`), with no account and no server.

## Running locally

Open `index.html` in a recent browser. An internet connection is needed to load the country outlines and the fonts.

## Publishing

The repository is served by GitHub Pages from the `main` branch, root folder. To update the game, replace `index.html`.

## Made with AI

This game was vibe coded: I described what I wanted, played each version and asked for changes, and an AI assistant ([Claude](https://claude.ai), by Anthropic) wrote the code, the visuals, the sounds and the translations. The ideas, the choices and the testing are mine; the code is the AI's.

## Credits

- Country outlines: [amCharts geodata](https://github.com/amcharts/amcharts5-geodata) (freeware licence with attribution), [Natural Earth](https://www.naturalearthdata.com/) via [world-atlas](https://github.com/topojson/world-atlas), [Apache ECharts](https://echarts.apache.org/).
- Fonts, via Google Fonts: [Bevan](https://fonts.google.com/specimen/Bevan) and [Special Elite](https://fonts.google.com/specimen/Special+Elite) (Adventure), [Archivo](https://fonts.google.com/specimen/Archivo) (Workshop and Pixel figures), [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) (Pixel).
- Inspired by daily games such as Cutle, Worldle and Globle.
