# Lumina community scene gallery

Scenes listed in [`index.json`](index.json) show up for everyone in Lumina under **Library › Scenes**, marked "Community". Lumina reads this file when you open the Library.

## Share your scene

1. In Lumina, set up the lighting you're proud of (effect, settings, layers).
2. Go to **Library › Scenes** and click **Share to the gallery**.
3. GitHub opens a new issue with your scene's code already filled in. Add a sentence about what it looks like and submit it.

Good scenes get added to the gallery. You can also send someone your scene directly with **Copy share code**; they paste it into **Library › Scenes** in their own Lumina.

## Format (for maintainers)

Each entry is either a share code:

```json
{ "name": "My Scene", "description": "What it looks like.", "author": "name", "code": "LUM1.…" }
```

or the scene written out:

```json
{
  "name": "Ember Glow",
  "description": "Low firelight with sparks drifting up through it.",
  "author": "Lumina",
  "effectId": "fire",
  "params": { "palette": "ember" },
  "layers": [{ "effectId": "fireflies", "params": { "count": 18 }, "blend": "screen", "opacity": 0.7 }]
}
```

Lumina checks every entry against its own effect list before using it. Unknown effects or settings are skipped, so an entry can never break the app.
