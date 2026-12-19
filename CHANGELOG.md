# Changelog

## 0.2.3.12

- **Rescan fix on the empty-library Home** — tapping **Rescan** now rescans the current Games folder in place and always answers on the card ("Scanning…", then "Last scan: no games found" or how many games were found), the card no longer jumps while scanning, the buttons have larger tap targets, and controller focus starts on Rescan so a confirm press never opens the folder picker by accident. **Choose Games Folder** is the only button that opens the picker. Settings scrolling no longer shows ghost text at the top edge


## v2 updated (0.2.3.12)
- Title logos at a consistent size for all 200 games: transparent padding trimmed and visible logo sized evenly, fixing 27 tiny logos (Demon Slayer 2 about 2.4x larger)
- Stronger PS5 left dim: deeper, smoother dark gradient on the left, clearly visible even on bright artwork; centre and right stay sharp and vibrant
- PS5 hub background art for all 200 games: full art with no square edges or hard lines, smooth PS5-style dark gradient on the left, sharp and vibrant centre and right with no filter film
- All 200 background artworks and 200 title logos re-encoded ultra HD from their original sources and decoded at full size; APK is about 40 MB larger because of the bundled art
- Hold a game icon on the Home row for Game settings and Rearrange: jiggle, live reflow (every icon in between slides aside), edge auto-scroll, saved order across restarts; controller Y opens the menu, D-pad left/right moves the focused icon

## v0.2.2.38 (0.2.2.38)
- PS5 browsing fixed: the icon row now scrolls full-width under the home margins with clipping off, so previous games stay visible on the left, only dimmed, instead of disappearing or being cut; after scrolling settles, the row snaps cleanly to the nearest game at the fixed anchor and selects it, like the PS5 home
- Selected game stays pinned at its inset anchor while the row slides under it (touch swipe, tap, controller); Games label position, hero art full-bleed to the left edge, ultra HD game logo auto-download on Wi-Fi, battery 100% display and Philippine sun settings icon are unchanged
- Fresh start: previous releases were removed and only this release is kept
