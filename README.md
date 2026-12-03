# Menu study: radial marking menu vs. dropdown menu

HCI course project prototype. A laptop web dashboard where a right-click opens either a
radial marking menu or an identical dropdown context menu. The page logs task time,
errors and learning across repeated blocks, and exports every trial as a CSV.

**Live demo:** open `index.html` in a desktop browser (mouse or trackpad), or visit the GitHub Pages URL for this repository.

## How a session works
1. Enter a participant ID, pick a condition, set blocks (default 6) and repeats per item (default 2).
2. Each trial: click **Start trial**, read the prompt (e.g. "Sort › By Name"), right-click on the dashboard and select it.
3. At the end, the results screen charts mean time per block. **Download CSV** exports all trials.

## Menus
- 8 menus (Sort, Filter, Group, Chart, Export, View, Color, Share), 4 sub-items each, same order in both conditions.
- **Radial, novice:** hold the right button still for 0.3 s to show the menu, drag to an item, pause or cross the ring for the submenu, release on the sub-item.
- **Radial, expert:** flick the two-part mark without waiting. Sub-items sit between the parent directions, so every mark has a bend.
- **Dropdown:** right-click, hover a menu, click the sub-item.

## Logged columns
`participant, condition, block, practice, trial, target, selected, correct, time_ms, first_open_ms, menu_opens, cancels, mode, timestamp`

Time runs from the Start trial click to the selection. A wrong selection ends the trial and counts as an error.
`mode` is `expert` (no menu shown), `novice` (menu shown) or `dropdown`.

Data is stored only in the browser's localStorage, so download the CSV after each session.
No backend, no dependencies: one HTML file.
