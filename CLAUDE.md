# presentations

Talk decks. `building-webapps-with-ai/` is a [Marp](https://marp.app) deck authored in
`building-webapps-with-ai.md`; the `.html`, `.pdf` and `.pptx` beside it are generated
outputs, not sources — never edit them by hand.

## Building the deck

While iterating, build **only the HTML**:

```sh
npx --yes @marp-team/marp-cli@latest building-webapps-with-ai.md \
  -o building-webapps-with-ai.html --html
```

Do **not** build the PDF or PPTX unless asked. Each spins up headless Chrome and takes
far longer, and they aren't looked at until the deck is finished. When they are wanted:

```sh
npx --yes @marp-team/marp-cli@latest building-webapps-with-ai.md \
  -o building-webapps-with-ai.pdf --html --allow-local-files
npx --yes @marp-team/marp-cli@latest building-webapps-with-ai.md \
  -o building-webapps-with-ai.pptx --html --allow-local-files
```

`--allow-local-files` is required for those two so the local images resolve.

After changing the markdown, say plainly that the PDF/PPTX are now stale.

## Slide conventions

- Slides are separated by `---`. Each ends with a `<div class="nav">` giving prev/next
  anchors as absolute slide numbers, e.g.
  `<a href="#7">&lsaquo;</a><a href="#9">&rsaquo;</a>`.
- **Inserting or removing a slide means renumbering every nav below it.** Renumber
  bottom-up so intermediate edits never collide with a number still in use, then grep
  `class="nav"` and check the chain reads 1..n with no gaps or repeats.
- Images: `![w:NNN center](assets/…)`. Pick the width from the source dimensions so the
  rendered height clears the blue footer bar — roughly 490px of content height is
  available under a heading on a 1280×720 slide.
- Filenames containing spaces must be percent-encoded in the image path (`%20`).
- Theme CSS lives in a `<style>` block at the top of the markdown; `assets/` holds
  images and hand-authored SVGs in the Esparter palette (`--esp-blue #397BB8`,
  `--esp-bright #278FD8`, `--esp-red #c0392b`, `--esp-ink #23303a`).
