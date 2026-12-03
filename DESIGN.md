# Social discovery pack — design

## Scope
Four currently live, locally sourced Noor Arts Studio books: Cute Animals (B0HTBQXQYT), Merry Christmas (B0HT7XLY14), Squishy Dumplings (B0HT7W2N4N), and Ramadan Quran Journal (B0HT52HPBS). The live Dumpling title says 34 pictures, so its source is the 76-page q3/out-v2 edition; the older 24-picture package is not used. Each ASIN was verified by opening its Amazon product page and checking the exact title and Noor Arts Studio byline; the earlier search-result-only IDs were rejected.

## Concept
A cheerful paper sampler: every book gets one Pinterest pin containing its real cover and three real interior pages, one US-Letter printable PDF with a clickable Amazon credit, and one vertical flip-through MP4. A responsive download board ties the set together and makes every Amazon destination visible.

## Palette
Paper #FBF7EF, ink #16211C, Lawhina green #1F5C4A, marigold #F0A23A. Book-specific washes come from the approved brand tokens: mint for animals, blush for Christmas/dumplings, night blue for the journal.

## Type
Fredoka Bold for titles, Fredoka Medium for body and buttons; local OFL files only.

## Motion
Full motion at 24 fps. Each held page has a gentle slow push; each change uses a right-to-left page-turn with a moving shaded curl edge. The end card keeps drifting. No flashes, motion toggle, or reduced-motion branch. Website videos are controls-only and never autoplay.

## Signature moment
The printed page visibly turns to reveal the next real interior, with the book cover returning beside the Amazon ASIN on the end card.

## Avoid
No fake coloured artwork, no generic mockup covers, no stock-child photography, no audio autoplay, no guessed Amazon URLs.

## Deliverables and checks
- `pins/`: four 1000×1500 Pinterest PNGs.
- `printables/`: four one-page US-Letter PDFs with live Amazon link annotations.
- `videos/`: four 1080×1920 H.264/AAC MP4s.
- `index.html`: desktop/phone download board with sample pages, PDFs, videos and direct Amazon links.
- `tests.json`: dimensions, PDF geometry, page counts, hashes, video streams and link checks.
- `captures/`: 1920×1080 desktop and 390×844 phone evidence plus video contact sheets.

Music: Twelvety9 — Playful (CC0), from the house music library. The Free Music Archive source and licence are copied into `MUSIC-LICENSE.txt`.
