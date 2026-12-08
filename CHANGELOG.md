# Changelog

## 1.4.3
- Smaller firmware: the list is sorted with a small sort of its own instead of std::stable_sort, which saves a few KB
  of flash, so the plugin fits better on 4 MB screens (CYD).

## 1.4.2
- Fix: the map for Lower Saxony and Bremen still did not load, because the screen only fetched maps of the regions
  it knew and still expected the old code.

## 1.4.1
- Fix: the warning map for Lower Saxony and Bremen showed nothing, because the DWD names that map `nib`, not
  `nds`. If you had chosen this region, choose it once more in the tile's settings.

## 1.4.0
- Without a warning the tile shows a green shield, so "all clear" reads at a glance; while no sensor is chosen it
  stays grey.
- From two rows, and on the card, "No warnings" stands centred with a larger shield instead of a line in the corner.
- An advance warning alone no longer fills a larger tile: it shows as a muted line under "No warnings". On the card it
  stays listed below.
- New option **Map without a warning too** (on by default): switched off, the DWD's map shows only while a warning is
  in force, and the tile and the card use the whole width otherwise.
- The map on the tile runs over its whole height to its right edge, its proportions kept, and a warning tints only
  the part beside the map, not the map too.

## 1.3.1
- On a small screen, a tile of two rows with two warnings no longer leaves an empty line below its edge.

## 1.3.0
- The tile grows up to 4 x 3. From two rows it shows every warning with its headline in its level's colour, its time
  and its text, as the card does; one row high it stays as before.
- New option **Warning map**: the DWD's map of your region (Germany or a federal state) beside the warnings, on the
  tile from 2 x 1 and on the card. The app fetches the picture from www.dwd.de; boards without pictures (CYD) show none.
- The headlines on the card take their level's colour.

## 1.2.0
- NINA is gone: the plugin shows the DWD's warnings only. Its two NINA fields were required by the app, so the plugin
  could not be added without them (#1), and newer Home Assistant versions give NINA's sensors no text anyway.
- A warning that has ended leaves the tile and the card: the plugin reads the DWD's `warning_count` and shows only the
  slots it counts, because Home Assistant sends nothing for an attribute that is gone; a warning past its end is
  dropped too (#2).

## 1.1.2
- The icon sits inside its circle as one part, and an idle circle is lighter, so the grey icon reads in the light look too.
- Amber and yellow words and icons take the ink on the light look, where they were too faint to read; the dark look keeps its colours.

## 1.1.1
- Opacities are written only when they change, so the tile is not redrawn every second.

## 1.1.0
- The tint covers the whole tile with its own corners; the circle is light and the icon takes the level's colour.
- A DWD level without the details of its warnings shows as "Warning level 1", the advance warning too.
- NINA's severity is read whatever its case, for a template sensor fed by `nina.get_details` (README).
- Without a time, the tile names the source of the warning.

## 1.0.0
- First version: the strongest DWD or NINA warning on a tile in the colour of its level, and a card with every
  warning, its time, source and text.
