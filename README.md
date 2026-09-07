# Apprenons le français !

A browser-based French vocabulary flashcard trainer (A2–B1 level) with a Turkish-language interface, built for Turkish speakers learning French.

🇩🇪 German version: [README.de.md](README.de.md)

## What it does

- Flashcards through A2–B1 French vocabulary, with a progress bar and a favourites list for words to revisit.
- Dark-themed UI with a settings modal.
- Runs entirely client-side: no login, no server, no data leaves the browser.

## Tech stack

Plain HTML, CSS and vanilla JavaScript — no build step, no framework.

## Running it

Open `index.html` in a browser, or serve the folder statically:

```bash
npx serve .
```

## Notes for maintenance

`index1.html` in this repository is a near-identical, older copy of `index.html` (the first ~60 lines are byte-for-byte the same) — it looks like a backup left over from editing, not a separate page that's linked to from anywhere. Safe to remove once you've confirmed nothing external links to it.
