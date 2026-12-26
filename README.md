# Night Parade: Blade Guardian of Chang'an

**百鬼夜行 · 斩妖守长安** — a 60-second light-blade arcade game built for expo booths.

Lantern Festival night in ancient Chang'an. The city glows, the parade peaks — and a hundred yokai slip in with the crowd. You are the lone night watchman. For 60 seconds, your light blade is the only thing between the yokai and the city's lanterns.

## Play

Open `index.html` in any modern browser. That's it — no install, no build step, no internet needed. Mouse or touch.

## How to play

- **Slash, don't click.** Press and drag to swing your light blade through yokai. A clean center cut scores double.
- **Enemies:** green-faced imps (+100), golden fox spirits (+300, fleeting), drifting tengu (+150), armored bull demons (+250, two slashes), splitting frog yokai (+120).
- **Spare the lanterns!** Slashing a citizen's festival lantern costs −200 points and city defense.
- **Chain slashes:** cut 3 yokai in one swing for +300, 5 for +800. Combos raise your multiplier.
- **Talismans:** double score, freeze time, combo shield, and Ten Thousand Swords (screen clear).
- **Three waves** — the yokai test the walls, the tide floods the city, the Demon King presses in. Survive to dawn. Escaped yokai damage city defense; your ending depends on rank (S–E) and how much of Chang'an is still lit.
- Local top-10 leaderboard (localStorage), synthesized sound effects, animated expo backdrop with crowd and spotlights.

## Tech

Single-file vanilla HTML/CSS/JavaScript. Zero dependencies, zero external assets — all visuals drawn with CSS/SVG, all sound synthesized with Web Audio. Under 100 KB, runs offline on any booth laptop.

## Development

Open this folder in your IDE (developed and previewed with JetBrains tooling), edit `index.html`, and refresh the browser. No build pipeline.

## License

MIT — see [LICENSE](LICENSE).
