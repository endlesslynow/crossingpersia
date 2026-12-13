# Handoff

## 6 December 2026: looked into the maps page (nothing changed yet)

- Took pictures of maps.html at four screen sizes and of the live site. The phone layout is fine.
- On computer screens 1280 to 1400 wide, the word JOURNEY in the title runs into the "Arion's Journal" button, because the title and the two link buttons share the bottom line of the red card and the title's letters are sized by window width (css/maps.css, the .home-bottom and .home-title rules).
- The left red card has a big empty space between the round back button and the title, because the title is pushed to the very bottom of the card.
- The map shows as a blank cream box for several seconds before the old Greece map appears, because it waits for the map style from tiles.openfreemap.org and a 650 KB layer file.
- Day 19 and Arion standing at stop 12 near Delphi are correct for 5 December. The stops up to day 35 are written ahead and appear on their days.
- No files were edited, so nothing needs uploading.

## 6 December 2026: fixed the Greece map going dead when opened from the cover

- The bug: clicking the Maps card on the cover within about four seconds of the cover appearing left the Greece map visible but impossible to click or scroll. The cover loads the Journal, About and Links pages in invisible frames four seconds after it appears; a late frame was placed on top of the open Greece map and caught every click. Its faint text ("Day 3", "Day 19") was the ghost lettering visible over the map.
- Changed js/cover.js only: those waiting frames now go under the open page instead of on top and stay hidden while a page is open, and the journey map frame is hidden while the Greece map is open. Going back to the cover shows them again.
- Checked in Edge with a test script: early click, normal click, back to the cover, opening the journey map from the round tablet, and opening the Greece map again all leave the right page on top. Nobody has tried it yet on a phone or in Firefox or Safari.
- The two layout problems on maps.html from the earlier note (the title running into the Journal button, the empty red space) are still not fixed.
- Ready to upload: js/cover.js (and this HANDOFF.md).

## 13 December 2026: map circles show days
- The numbered circles on the Greece route map now show the day Arion arrived at each place (Athens 1, Eleusis 1, Oinoe 3, Hysiai 5, Plataea 6, Thebes 8 and so on) instead of counting the places 1, 2, 3. Changed one line in js/maps.js, where the circles are made.
- Checked that the script still loads without errors. Nobody has looked at the map in a browser since the change.
- Ready to upload: js/maps.js (and this HANDOFF.md).
