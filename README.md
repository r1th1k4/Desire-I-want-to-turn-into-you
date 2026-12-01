# desire, i want to turn into you

A private desire journal. Type a desire and it drops into the lotus; each one opens a petal, from a closed bud to full bloom at 23. Seal a lotus to keep that period of desires, and it floats on the lake with its name, theme tags, note and any notes added in hindsight.

Everything lives in one file: `index.html`. Open it in a browser to run it.

## Privacy

Desires are saved only in the visitor's own browser (localStorage). Nothing is sent to a server, so no one else, including the site owner, can see them. Clearing browser data or switching devices starts fresh.

Saved keys:
- `desire-journal-v1`: desires in the current lotus
- `desire-lake-v1`: sealed lotuses
- `desire-tags-v1`: theme tags and their colors
- `desire-draft-v1`: half-typed desire and unfinished sealing window

## Picking it back up

- **Swap in your own lotus and lake drawings:** the drawn lotus comes from `lotusMarkup()` (petals per bloom stage) and the lake from `drawLake()`. Replace these with your images when they're ready.
- **Theme filtering on the lake:** built but switched off. Remove the early `return;` at the top of `renderLegend()` and put `<div class="legend" id="legend"></div>` back above the lake to bring it back.
- **Theme editor:** `openColors()` still works if you want an "edit themes" entry point again.
