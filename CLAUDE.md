# Working on this site

Plain HTML, CSS and JavaScript. No build step, no framework, no dependencies.
`assets/js/site.js` fetches `data/site.json`, `data/events.json` and
`data/roles.json` at runtime and writes the content into the page. Pushing to
`main` publishes to passengercinema.com through GitHub Pages.

## House rules for copy

Passenger Cinema is a volunteer-led London community cinema founded by Zülal
Erdoğan and Nilüfer Kır. It shows films from around the world in different
venues and builds an event around each one.

- No em dashes anywhere, in site copy or in chat. Use commas, colons or full stops.
- Say **events**, not evenings. Plenty of them are afternoons.
- Never frame any venue as ours or permanent. Each event is somewhere different.
- Keep Turkish spellings right: İ with the dot, ı without, and ş ğ ç ö ü.
- Verified facts only. Never invent attendance, money raised, ticket prices,
  running orders or how an event went. If something is unknown, leave it out and
  put it in the entry's `confirm` field instead.
- Never mention payment processing fees.

## Editing data/events.json

The file is written in PowerShell `ConvertTo-Json` style and must stay that way.

- Two spaces after every colon: `"film":  "The Contest"`.
- An `upcoming` entry opens with `{` at 21 spaces and its keys at 25.
- A `past` entry opens with `{` at 17 spaces and its keys at 21.
- Edit it as text, by hand. Never round-trip it through a JSON serializer: that
  reformats all of it into one unreadable diff, and PowerShell also escapes
  every non-ASCII character to `\uXXXX`.
- After any edit, check it parses, for example
  `python3 -c "import json; json.load(open('data/events.json'))"`.

`past` runs in reverse date order, newest first. `photos[0]` is the card image
in the archive and the hero at the top of the event page, so it has to crop well
to 4:3. Photographs go in `assets/img/events/` as `<slug>-01.jpg` upward, the
long edge no more than 1400px except a cover, which may go to 1600.

## Archiving an event that has happened

When an entry in `upcoming` has a `date` in the past, move it to the front of
`past` and rewrite it:

1. **Drop** `ends`, `ticketUrl`, `ticketLabel`, `price`, `destination` and
   `destinationCountry`. Keep `start`.
2. **Add** `"soldOut": false` and `"first": false` after `start`, unless the
   event genuinely sold out, and `"credits": [ ]` after `partners`.
3. **Rename** `body` to `story` and put every paragraph into the past tense,
   changing as few words as possible. Do the same to `standfirst`. Do not add
   anything that was not already there.
4. **Rewrite** each `partners[].about` into the past tense.
5. **Empty** `photos` to `[ ]` until the photographs arrive.
6. **Add** a `confirm` field listing what is still unverified, for example how
   many people came. It is never rendered on the site. The CMS shows it.
7. Reindent every line of the moved entry from the `upcoming` depth to the
   `past` depth, and check the file parses.

A past event with an empty `photos` array falls back to its `poster` for the
archive card, so the card is never blank.

## Previewing

`.claude/launch.json` runs a static server on port 8391. Check any change at
1280 wide and at 375 wide, and confirm `scrollWidth` equals `clientWidth` at
375 so nothing overflows on a phone.
