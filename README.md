# desire, i want to turn into you

A private desire journal. Type a desire and it drops into the lotus; each one opens a petal, from a closed bud to full bloom at 23. Seal a lotus to keep that period of desires, and it floats on the lake with its name, theme tags, note and any notes added in hindsight.

Three tabs: **lotus** (write), **lake** (sealed lotuses) and **log** (every desire, newest first, grouped by day, each linked to the lotus it's sealed in).

Everything lives in one file: `index.html`. Open it in a browser to run it.

## Privacy

Desires are saved only in the visitor's own browser (localStorage). Nothing is sent to a server, so no one else, including the site owner, can see them. Clearing browser data or switching devices starts fresh.

### Save to a folder (Chrome or Edge on a computer)

"save to a folder" under the lotus lets you pick a folder once (an Obsidian vault works well). From then on:
- `daily desires/YYYY-MM-DD.md`: every desire from that day, with the time, linked to the lotus it was sealed in
- `sealed lotuses/YYYY-MM-DD name.md`: one file per sealed lotus with tags, note, hindsight notes and its desires

Safari and phones don't let web pages write to folders, so the button doesn't show there. Inside the Claude viewer the browser may block it; open the page on its own (or from your computer) instead.

Saved keys:
- `desire-journal-v1`: desires in the current lotus
- `desire-lake-v1`: sealed lotuses
- `desire-tags-v1`: theme tags and their colors
- `desire-draft-v1`: half-typed desire and unfinished sealing window
- IndexedDB `desire-folder`: the chosen folder, so it reconnects next time

## Picking it back up

- **Swap in your own lotus and lake drawings:** the drawn lotus comes from `lotusMarkup()` (petals per bloom stage) and the lake from `drawLake()`. Replace these with your images when they're ready.
- **Theme filtering on the lake:** built but switched off. Remove the early `return;` at the top of `renderLegend()` and put `<div class="legend" id="legend"></div>` back above the lake to bring it back.
- **Theme editor:** `openColors()` still works if you want an "edit themes" entry point again.
