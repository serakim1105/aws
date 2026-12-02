# AWS Study Decks

Flashcards for the AWS Solutions Architect Professional exam (SAP-C03), in one deck.

- **Professional Cards** — the one deck to review, in four parts: notes at professional depth, added section by section while studying; contrast sets organised by deciding axis; a one-line recall pass for every service; and lookup tables for where each AWS managed log goes and which storage services survive an AZ or Region. (SAP-C03)
- **Quick Cards**, **Concept Cards**, **Logs and Multi-AZ Cards** — the earlier separate decks. Their content now lives in Professional Cards; the pages are kept as they were and are no longer updated.

A day picker at the top of the deck shows one of seven study days at a time, and can run every earlier day together as a blank-mode speedrun. Each section names its day in the deck's data, so days always reflect the current deck; there are no separate day files to keep in sync.

**Flashcards** (`aws-flashcards.html`) shows the same cards one at a time: guess, tap to check, then mark Missed or Got it. It holds no cards of its own. Each time it opens it reads the deck's data out of `aws-professional-cards.html`, so it always matches the deck, days included, and it needs to be opened from the site (or any web server) rather than from disk. Long professional notes are revealed a line at a time. A note whose name is a topic rather than a service carries a one-line description and a question in the deck's data, which only the flashcards show. The cards you missed are remembered in the browser, per device.

The deck works offline after one online visit: a small service worker (`sw.js`) saves the page and its fonts in the browser, and refreshes that copy whenever you open it online.

Static HTML, no build step. Served by GitHub Pages directly from the `main` branch — every push to `main` goes live at <https://serakim1105.github.io/aws/>.
