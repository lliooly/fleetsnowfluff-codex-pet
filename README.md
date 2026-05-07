# FleetSnowfluff

FleetSnowfluff is a custom Codex animated pet.

## Files

- `pet.json` - Codex pet manifest.
- `spritesheet.webp` - 1536x1872 animated pet atlas, 8 columns by 9 rows.
- `qa/contact-sheet.png` - Contact sheet for visual review.
- `qa/videos/*.mp4` - Per-state animation previews.
- `qa/reports/review.json` - Frame extraction and row QA report.
- `qa/reports/validation.json` - Final atlas validation report.

## Install

Copy this folder into:

```text
~/.codex/pets/fleetsnowfluff
```

Then restart Codex.

## Pet Metadata

- ID: `fleetsnowfluff`
- Display name: `FleetSnowfluff`
- Description: A tiny pink-haired chibi coder sprite with oversized sunglasses, white-blue outfit, and small attached wings.

## Animation Rows

The atlas uses 192x208 cells with 8 columns and 9 rows:

1. `idle`
2. `running-right`
3. `running-left`
4. `waving`
5. `jumping`
6. `failed`
7. `waiting`
8. `running`
9. `review`
