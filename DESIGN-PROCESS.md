# DESIGN-PROCESS.md

How each hotel gets a site that looks like its own, not like an AI default
or the last Codero build. It runs after the SEO baseline and before any
tokens are set. Agents: if the design direction (§3) isn't chosen, stop and
ask; don't pick one yourself.

## 1. What's fixed and what varies

- **Fixed:** page structure, booking flow, CRO and SEO (AGENTS.md §4a, §5),
  and each look's fonts and components (§3a).
- **Varies per hotel:** the look, its nine colour tokens, the photography
  and its order, the words, and motion settings where the look uses them.

So two hotels on the same look are told apart by colour, photography and
words. Those three have to do real work on every build.

## 2. Collect from the property

Record in `CLIENT-BRIEF.md` §7a, from the hotel's own photos, a visit or
the owner. Never invent any of it.

- **Colours:** 3 to 5 taken from real things there (stone, tartan, tiles,
  the view), each with its source.
- **Facts only this hotel can claim:** at least 3 (history, people, objects,
  setting).
- **One reference from outside web design:** a railway poster, a whisky
  label, an old guest ledger. "Luxury and modern" is not a reference.
- **The lead photo:** a real one that couldn't belong to another hotel.

## 3. Three directions, then choose one

Before touching code, put three directions side by side. Each has a look,
a palette by token role, a lead photo, a homepage headline and one line on
why it suits this hotel. They must differ in more than colour, and at least
two must use different looks. Graeme picks one with the client, and the
choice goes in `CLIENT-BRIEF.md` §7a.

## 4. Defaults to avoid

Use one only when something from §2 justifies it, and write down what.

- Cream background, elegant serif headline, terracotta or brass accent
- Near-black background with one bright accent
- Purple gradients
- A small uppercase label above every heading
- Rows of three identical icon cards
- Everything fading in on scroll
- Copy that fits any hotel: "nestled in", "hidden gem", "where luxury
  meets comfort", "escape the ordinary"

The looks' demo palettes sit close to the first two, Heritage and Urban
especially. **Never ship a look's demo tokens unchanged.** Every new palette
still has to clear WCAG AA for each role (AGENTS.md §3).

If a default is built into a look's components, don't patch it in a client
repo. Raise it as a template change.

## 5. Check before launch

- [ ] **Name swap:** cover the hotel's name on the homepage. Could it be
      another hotel? If so, go back to §2.
- [ ] **Side by side:** compare with the last three Codero sites, on a phone
      and a desktop. None should be mistaken for this one.
- [ ] Every colour traces to a source in §2, and no demo tokens remain
- [ ] At least 3 of the hotel's own facts appear on the homepage
- [ ] The lead photo is the hotel's own, not stock
- [ ] Anything used from §4 has its reason written down
