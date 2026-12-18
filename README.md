# Planet Crafter Equipment, Chips & Fuses Finder

Static page. Unofficial fan tool, not affiliated with the developers.

## What it does

Lets a player search and filter Planet Crafter's 104 equipment, microchip
and fuse items (backpacks, jetpacks, oxygen tanks, exoskeletons, boots,
filters, toxin filters, spacesuits, tool microchips, vehicle chips, fuses)
by name, effect or recipe text, section, content pack (Base Game / DLC) and
world, with effect, unlock condition and recipe shown per row.

## Source

Data parsed from `../source_p1.html` and `../source_p2.html`, snapshots of
https://bloxodes.com/wiki/planet-crafter/equipment-fuses (page 1: 78 items,
page 2: 26 more) fetched 2026-12-18. Single source; verify in game before
relying on it.

24 items (all Spacesuits, which are cosmetic skins) carry no Recipe field
in the source at all. 3 Fuses (Plant, Pressure, Production multiplier) also
carry no Recipe field. 2 more Fuses (Heat, Oxygen multiplier) carry the
Recipe field but the source shows a dash ("-") instead of a value, meaning
none is listed. All 29 are recorded as `recipe: null` rather than guessed.

Several "How to Unlock / Get" and "Recipe" descriptions are truncated by
the source behind a "Read more" control; these are kept verbatim and
flagged in the UI and data (`howToUnlockTruncated` / `recipeTruncated`)
rather than invented or completed.

## Files

- `index.html` - the page
- `data.js` - parsed data + fetch metadata (`PC_EQUIPMENT_DATA`, `PC_EQUIPMENT_META`)
- `test.js` - known-answer tests, run with `node test.js`

## Running

Serve the directory with any static file server, e.g.:

```
python3 -I -m http.server 8000
```

Then open `http://localhost:8000/index.html`.
