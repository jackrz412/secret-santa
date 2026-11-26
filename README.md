# Secret Santa

A single-page Secret Santa draw with no server and no accounts.

1. Open the live page, enter everyone's names (plus optional budget, date, note), and tap **Draw names**.
2. Everyone is shuffled into one random circle: each person gives to the next. Everyone gives once and receives once, nobody draws themselves, and no two people draw each other.
3. The organizer gets one personal link per person. Each link carries only its owner's match (scrambled in the URL hash, so it never reaches a server) and reveals it when opened.

The organizer never sees the matches, so they can play too.

**Note:** the matches are scrambled, not encrypted. That stops accidental peeking, not someone determined to decode a link.

## Hosting

Served with GitHub Pages from the `main` branch root. Run the draw on the live URL, because personal links point to the address the page was drawn on.
