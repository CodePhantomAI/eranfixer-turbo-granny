# Turbo Granny · סבתא טורבו

An original side-scrolling shooter: Granny Pixie flies a turbo rocking chair and throws balls of yarn at angry clouds and drones. Endless.

**▶ Play it free in your browser:** https://eranfixer.co.il/games/granny/
Part of [Eran Fixer's Arcade](https://eranfixer.co.il/) — 17 original retro games, no download, no sign-up.

![Turbo Granny screenshot](screenshot.png)

## Quick start (30 seconds)

The whole game is one HTML file: plain JavaScript and `<canvas>`, no build step, no dependencies.

```bash
git clone https://github.com/CodePhantomAI/eranfixer-turbo-granny.git
cd eranfixer-turbo-granny
# open index.html in any modern browser, or serve it locally:
python3 -m http.server 8000   # then visit http://localhost:8000
```

On Windows you can just double-click `index.html`.

## How to play

Arrows fly the chair, Space throws yarn. Hit clouds, drones and pigeons, collect cookies. Lightning or a crash costs a heart. On a phone, drag: Granny follows and throws by herself.

Press **P** or **Esc** to pause. Sound can be turned off from the top bar. Your best score is stored only in your own browser (localStorage).
The in-game text is in Hebrew.

## How it works

- `index.html` holds everything: the page, the CSS and the game script.
- Pixel-art sprites are drawn from small text grids (each character is a color), so there are no image files to load.
- A fixed 60 FPS update loop with keyboard, on-screen buttons and touch support.
- Sounds are short beeps made live with the Web Audio API.

Want to learn the idea behind it? Read [How retro games work in the browser](https://eranfixer.co.il/how-games-work/) (Hebrew).

## Made with AI, honestly

This game was created by **Eran Fixer** together with **Claude**, an AI model by Anthropic.
The code and the pixel art were generated with AI; Eran set the ideas, the characters (Pixie, Fixer and friends) and the direction, and played and reviewed it.
We always mark AI-made work as AI.

## More from Eran Fixer

- [eran-fixer.com](https://eran-fixer.com/) — AI guides, tools and the AI brain process
- [eranfixer.co.il](https://eranfixer.co.il/) — the arcade (all 17 games)
- [eranfixer.com](https://eranfixer.com/) — LAYERLOOP, 3D prints and toys
- [itch.io](https://eranfixer.itch.io/hamischakiya) — the whole arcade, also on itch.io
- [MakerWorld](https://makerworld.com/en/@Eran_fixer) — LAYERLOOP 3D models to print at home

### More games in this series

- [Bouncing Jellyfish](https://github.com/CodePhantomAI/eranfixer-bouncing-jellyfish) · המדוזה הקופצת
- [Robot Vacuum Maze](https://github.com/CodePhantomAI/eranfixer-robot-vacuum-maze) · השואב הרובוטי
- [Layer Tower](https://github.com/CodePhantomAI/eranfixer-layer-tower) · מגדל שכבות
- [Pearl Rain](https://github.com/CodePhantomAI/eranfixer-pearl-rain) · גשם פנינים
- [Filament Snake](https://github.com/CodePhantomAI/eranfixer-filament-snake) · חוט פילמנט
- [Magic Spiral](https://github.com/CodePhantomAI/eranfixer-magic-spiral) · ספירלת הקסם
- [Keyboard Switch Clicker](https://github.com/CodePhantomAI/eranfixer-keyboard-switch-clicker) · הקליקר
- [Bug Corridor](https://github.com/CodePhantomAI/eranfixer-bug-corridor) · מסדרון הבאגים
- [Diaper Brawl](https://github.com/CodePhantomAI/eranfixer-diaper-brawl) · קרב הטיטולים
- [Pixie Rope Swing](https://github.com/CodePhantomAI/eranfixer-pixie-rope-swing) · פיקסי החבל
- [Babysitter Panic](https://github.com/CodePhantomAI/eranfixer-babysitter-panic) · בייביסיטר בלחץ
- [Mushroom Home](https://github.com/CodePhantomAI/eranfixer-mushroom-home) · הביתה לפטריות
- [Tile Lab](https://github.com/CodePhantomAI/eranfixer-tile-lab-brick-breaker) · מעבדת האריחים
- [Scooter Race](https://github.com/CodePhantomAI/eranfixer-scooter-race) · מרוץ הקורקינט
- [Squid Invasion](https://github.com/CodePhantomAI/eranfixer-squid-invasion) · פלישת הדיונונים
- [Mine Cart Runner](https://github.com/CodePhantomAI/eranfixer-mine-cart-runner) · קרונית במכרה

---

## בעברית

**סבתא טורבו** · משחק יריות עם גלילה צדדית מקורי בפיקסלים, של ערן פיקסר.

סבתא פיקסי טסה על כיסא נדנדה עם טורבו וזורקת כדורי צמר על עננים כועסים ורחפנים.

**▶ משחקים בחינם בדפדפן:** https://eranfixer.co.il/games/granny/

**איך משכפלים ומריצים מהר:**

```bash
git clone https://github.com/CodePhantomAI/eranfixer-turbo-granny.git
cd eranfixer-turbo-granny
python3 -m http.server 8000
```

ואז פותחים בדפדפן את http://localhost:8000 . אפשר גם פשוט לפתוח את הקובץ `index.html` בלחיצה כפולה.

**עוד:** המשחקייה כולה גם ב-[itch.io](https://eranfixer.itch.io/hamischakiya), ודגמים להדפסה ב-[MakerWorld](https://makerworld.com/en/@Eran_fixer).

**שקיפות:** המשחק נבנה בעזרת בינה מלאכותית (Claude של Anthropic). הקוד והגרפיקה נוצרו עם AI, והרעיון, הדמויות והבדיקה של ערן פיקסר.

## License

MIT — see [LICENSE](LICENSE). Code and art © 2026 Eran Fixer.
