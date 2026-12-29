# ZIPMOUTH: Chapter One

First-person puzzle horror browser game, by Witherbloom Studios: back inside the abandoned Wigglesworth Toy Works with a twin yo-yo gadget, hunted by Barnaby, a three-metre wind-up bear. Plain JavaScript with its own WebGL 2 engine, no libraries, no build step. Live on GitHub Pages from `main`, so a push is a release.

## Rules

- Look: inked comic book. Thick black outlines, stepped light, pen scratches, grime.
- Loop: explore, solve with the gadget, learn a bit of story, get chased.
- Characters, toys, names and story are original. Do not borrow from other games.
- Must work with touch, keyboard and mouse, and controller.
- Up to 3 players online. Check that new puzzles work for guests, not only the host.
- Everything stays inside `index.html`; textures, models and sound are made in code.

## Where things are

The whole game is `index.html`, one `<script>` per part. Each starts with a label, so jump with `grep -n 'js/world.js \*/' index.html`. The `js/...` names are labels, not files.

| To change | Section and name |
|---|---|
| Drawing engine, ink lines, light | `js/gl.js` (`R`, `Shape`) |
| Textures | `js/tex.js` (`TEX`) |
| Toys, hands, night workers | `js/toys.js` (`Toys`) |
| Barnaby's body | `js/bearmodel.js` |
| Rooms, doors, levers, lights | `js/world.js` (`buildWorld`) |
| Sound | `js/audio.js` (`Snd`) |
| Controls; controller | `js/game.js` (`In`; `Gp`) |
| Hook and spark reels | `js/game.js` (`Reel`) |
| Assembly line puzzle | `js/game.js` (`Line`) |
| Barnaby's behavior | `js/game.js` (`Bear`) |
| Story moments, tapes, notes, goals | `js/game.js` (`Story`, `TAPES`, `NOTES`, `goalText`) |
| Menus and on-screen text | `js/game.js` (`UI`) |
| Online play | `js/net.js` (`Net`) |

Route: lobby, security office, showroom, power room, stuffing stores, assembly line, quality control, vents, rejects, the drop, nursery. In the world, +x is east and -z is north.

## How progress works

`W.f` holds every switch (`code`, `rig`, `shutter`, `power`, `trap`, `burst`, `crate`, `end` and so on). Throw one with `Net.do('name')`, never by setting it directly: that is what reaches the other players. Doors open from conditions on `W.f`, and `Story.name()` plays what happens at that moment.

A new puzzle usually needs: its object in `buildWorld`, a flag, a `Story` entry, a line in `goalText`, and a check that `Bear.reset` and `Line.reset` still come back right from a save.

## Easy to break

- **Saves** are in localStorage under `zipmouth.` (`save`, `settings`, `name`). A save is mostly `W.f`, so never rename a flag.
- **Online:** only the host's copy runs Barnaby and the switches. If messages between players change, raise `v` in `NC` so old and new versions refuse to mix.

## Finding your way

- Lines here are very long. Find things with `grep -n PATTERN FILE | cut -c1-200`, then read only the few lines you need. Never print a whole source file.
- Edit in place with small replacements. Do not rewrite or reformat a file to change part of it.
- Test once, at the end, on only what changed.
