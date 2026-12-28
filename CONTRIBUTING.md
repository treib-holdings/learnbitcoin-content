# Contributing to LearnBitcoin

Thanks for considering it. This repo holds every word that shows up on
[learnbitcoin.com](https://learnbitcoin.com): the glossary, the journey
chapters, the rabbit holes, the downloadable PDFs.

The content is licensed [CC-BY-SA-4.0](LICENSE). Use it, remix it, build
your own Bitcoin school on top of it. The site itself (Astro, Svelte,
the rendering pipeline) lives in a separate private repo.

## What we welcome

- **Typos and grammar fixes.** Send a PR. We will merge fast.
- **Factual corrections.** Cite a primary source. We update on-chain
  numbers periodically but it is impossible to keep every figure live
  in static content.
- **Clarifications.** If a paragraph is confusing or could be sharper,
  open an issue or a PR. Show us the before and after.
- **New glossary entries.** If a term is missing, propose it via the
  "Propose a new entry" issue template.
- **New rabbit holes.** These are bigger commitments. Open an issue
  first so we can talk about scope and angle before you write 8,000
  words.
- **Better cross-links.** The rehype plugin auto-links exact title
  matches, but manual links still beat auto-links for prose flow.
- **sameAs links on glossary entries.** External references that go
  in the content `sameAs:` array. See below.
- **Translations.** The site carries any number of languages. Spanish
  is live and Hindi is being prepared; see "Adding or extending a
  language" below, and write to us before starting a new one.

## What we will not merge

- Anything about altcoins, tokens, or "crypto generally."
- Price predictions, "this could moon" content, anything that ages
  like milk.
- Affiliate links of any kind.
- Tracking pixels, analytics beacons, or "just one small JS snippet."
- Content that names specific custodial Lightning wallets as
  long-term recommendations. The landscape moves too fast.
- Edgelord politics. Bitcoin-only does not mean Bitcoin-tribal.

## How to submit

1. **For small fixes (typos, broken links, factual corrections):** open
   a pull request directly. We will merge if it is correct.
2. **For new content or substantive changes:** open an issue first
   using the relevant template. Brief alignment beats wasted hours.
3. **For anything else:** open a discussion or just email us. See the
   contact link on the [manifesto page](https://learnbitcoin.com/manifesto).

## Style and voice

The site has a consistent voice. The short version:

- **Plain language.** Write so a curious normie can follow without
  feeling talked down to.
- **Sourced.** Every factual claim should cite a primary source: BIPs,
  source code, papers, reputable references. Not blog posts that link
  to blog posts.
- **Opinionated, not preachy.** Take positions where they are earned.
  Skip the moralizing.
- **ASCII straight punctuation, in every language.** Use straight
  quotes (`'` and `"`), the hyphen-minus (`-`, spaced ` - ` where a
  dash is wanted) and three periods (`...`). No curly quotes, no en or
  em dashes, no ellipsis character, no guillemets (« »), in any
  language. Curly quotes break YAML frontmatter, and the web build's
  `check-charset` step refuses the file.
- **Letters are not punctuation.** English content is pure ASCII,
  except µ (U+00B5) for unit prefixes. A language's folder may also use
  the letters its writing needs, and no others. Spanish (`es/`): exactly
  á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ (U+00E1, U+00E9, U+00ED, U+00F3, U+00FA,
  U+00FC, U+00F1, U+00C1, U+00C9, U+00CD, U+00D3, U+00DA, U+00DC, U+00D1)
  and the inverted marks ¿ ¡ (U+00BF, U+00A1). Hindi (`hi/`): the
  Devanagari block (U+0900 to U+097F, the danda included) and the rupee
  sign (U+20B9). Files are UTF-8 in Unicode NFC. Nothing else outside
  ASCII. The rule covers the content files in this repo (`glossary/`,
  `rabbit-holes/`, `journey/`, `pages/` and every language's folder);
  the two `interface.json` marks the site's own words use (the middle
  dot and the arrow) are allowed in those files only.
- **No control characters.** Below U+0020 a content file holds tabs and
  line endings and nothing else. Text pasted from a block explorer or a
  terminal can carry others: an editor does not show them, and a browser
  draws them as boxes or gaps. `check-charset` refuses them, and U+007F
  too.
- **Slugs and filenames stay ASCII in every language** (`mineria`, not
  `minería`).
- **Use U+00B5 (µ) for unit prefixes, not U+03BC (μ).** They look
  identical but the OG card font subset includes only the Latin block,
  so Greek mu renders as a missing-glyph box on social previews. The
  Unicode standard recommends U+00B5 (Micro Sign) for unit prefixes
  like µBTC, µs, µm anyway. On macOS, Option+M types µ.
- **No price predictions.** Ever.
- **Real numbers, current era.** If you cite supply, fees, hash rate,
  or similar, use figures consistent with the current era and
  cross-checked against the chain.

If you are unsure whether something fits the voice, look at a few
existing entries and match the cadence.

## "Do it" lines in Journey chapters and rabbit holes

A Journey chapter can send the reader to a step of the practice wallet
at practice.learnbitcoin.com, and so can a rabbit hole that the practice
wallet lists for the step. The line is a paragraph of its own, with a
blank line before it and after it, not indented, and not inside a list,
a quote or a table:

```
**Do it:** [Hold some](https://practice.learnbitcoin.com/do/hold-some). A few plain sentences.
```

- **The label** is `**Do it:**` in an English page and `**Hazlo:**`
  in a Spanish one: bold written with asterisks, with the colon inside
  the bold. The practice wallet speaks those two languages. In a page
  of any other language the line stays an ordinary paragraph, with a
  label in that language and the English step's address, and no card is
  made.
- **The link** is the step's own address and nothing more:
  `https://practice.learnbitcoin.com/do/<id>` in English and
  `https://practice.learnbitcoin.com/es/do/<id>` in Spanish. Its text
  is the step's title as the practice wallet shows it, in plain words.
- **The description** follows the link's full stop: plain text, with
  italics or bold where needed. No second link, no code, no image.
- **One line for a step in its chapter**, and only in a chapter saved
  as `.md`: `hold-some` in `what-bitcoin-actually-is`; `pass-it-on`,
  `no-balances` and `waiting-room` in `how-bitcoin-works`; `the-seed`
  and `prove-the-backup` in `be-your-own-bank`. The Spanish twin
  carries the same steps.
- **In a rabbit hole, only where the practice wallet lists the page.**
  The wallet brings a reader back only to a page in its own list, and
  sends everybody else to the step's Journey chapter. Today it lists
  four rabbit holes: `bitcoin-faucet-2010` for `hold-some`, `utxos` for
  `no-balances`, `mempool` for `waiting-room`, and
  `seed-backup-strategies` for `the-seed` and `prove-the-backup`. The
  first two are listed in Spanish as well. A line in any other rabbit
  hole, or for another step, fails the build. So does a line in the
  Spanish twin of a rabbit hole the wallet lists in English only: until
  the wallet lists the Spanish page, write that line as an ordinary
  paragraph that sends the reader to the step's Journey chapter. A new
  page gets its card in three pushes, in this order: the practice
  wallet, the website's list, then the line here. The website's deploy
  asks the wallet that is live, and holds the line back until the
  wallet lists its page.
- A card in a rabbit hole stands outside the boxed paragraphs: those
  are quotes, and a line inside one makes no card. Where the step asks
  more of a newcomer than the page's reader may expect (a wallet with
  coins, a payment sent first), the description says so in a sentence.
- In a Journey chapter and in a rabbit hole the two bold labels stand
  for a card and nothing else, and a step is linked from its line only.
  Anywhere else they are ordinary labels, and a paragraph there that
  holds one together with a link to a step fails the build (a paragraph
  is every line up to the next blank line).
- To take a line out for a while, put it inside a comment: an HTML
  comment in a chapter, and `{/* ... */}` in a rabbit hole, which is a
  `.mdx` file.
- A page that holds a line keeps its slug, unless the practice
  wallet's list of pages and the website's change with it.
- While any page holds a line, the privacy page, its Spanish twin
  and the security page must go on saying what the cards do. The
  website's build looks for it. They say what a card does, not which
  pages hold one, so a new card needs no new sentence there.
- The words every card adds by itself (where the link leads, how to
  come back) are the website's interface words. A language's own are
  in its `interface.json`; the one for rabbit holes is
  `doItBackRabbitHole`, and it quotes the practice wallet's label for
  its link back ("Back to the rabbit hole", "Volver al tema").
- A line that asks the reader to type the words of a practice wallet
  says that this is safe with practice words only. The rule in chapter
  5 ("Keys: What You Actually Hold"), never type a seed into a website,
  names the practice wallet as its one exception, and the two must go on
  agreeing.
- A line that names the parts of a step, or says how long a step takes,
  follows the practice wallet. If the wallet's steps or its block time
  (about 30 seconds today) change, the lines change with them.

The website turns a well-formed line into a card. Its build refuses a
malformed one and says why.

## sameAs values

Glossary entries can list external URLs to authoritative references
in their content `sameAs:` array.

Good sources, in rough order of priority:

- Wikipedia
- Wikidata
- Bitcoin Wiki (en.bitcoin.it)
- The BIP source on GitHub (for BIP entries)
- Bitcoin Optech topic pages

2-5 URLs per entry is plenty. Skip blog posts and marketing pages.

Example:

```yaml
sameAs:
  - "https://en.wikipedia.org/wiki/Unspent_transaction_output"
  - "https://www.wikidata.org/wiki/Q55636735"
  - "https://en.bitcoin.it/wiki/UTXO"
```

## OG cards and the `ogImage` override

Every glossary entry, rabbit hole, and journey chapter gets a social
preview card (`og:image`). The site auto-renders one at
`/og/<collection>/<slug>.png` from the entry's `title` and short text,
so you do not need to do anything for a stock card.

You can override the auto-resolved URL with an `ogImage` field in
frontmatter:

```yaml
ogImage: "/og/glossary/bip-361.png?v=2"     # cache-bust after editing
ogImage: "/diagrams/og/halvings.png"        # static diagram image
ogImageAlt: "Description of the image."     # optional alt text
```

Common use cases:

- **Cache-bust after editing.** Twitter caches OG cards for ~7 days
  and the Cloudflare CDN caches for 24h. Append `?v=2` (then `?v=3`,
  etc.) to force a re-fetch when you change a `shortDefinition` or
  `tagline` that affects the card.
- **Custom diagram.** Point at a checked-in static image when the
  entry deserves a richer visual than the text-only template can do.
  Every journey chapter does this today.

The Worker routes off URL path, so the `?v=N` query string is purely
a cache-busting facade — the rendered card content is unchanged.

## Where things live

```
glossary/             # One markdown file per term
journey/              # Seven narrative chapters
rabbit-holes/         # Deep dives, mostly MDX (interactive widgets)
pages/                # Editorial copy of the fixed pages (home, manifesto, policies)
es/                   # Spanish: the same four directories and its interface.json, see below
hi/                   # Hindi, in preparation: the same shape
interface.json        # The site's own words in English, for translators (written by the web repo; do not edit by hand)
interface.journey.json  # The part of them the Journey's pages show: where a new language starts
data/                 # Shelf list for the rabbit holes (rabbit-hole-shelves.json)
downloads/            # PDFs distributed at /downloads/
```

Each file has YAML frontmatter that the site renderer reads. Look at
neighboring files for the exact schema; do not invent new fields
without coordinating first.

## MDX is code

A `.mdx` file is compiled and run on the build server, where the
deploy token lives, so the rules are strict. The web build's
`check-mdx-imports` step enforces the first two and refuses the file
otherwise:

- The only import allowed is a first-party Svelte component from the
  web repo: `import Name from '@components/<dir>/<Name>.svelte'`. No
  packages, URLs, absolute or relative paths, nothing with `..`.
- No `export` of any kind, no dynamic `import()`, no `import.meta`,
  anywhere in the file. Fenced code samples are not exempt: a sample
  that needs those words goes in a `.md` file.
- `{expressions}` run at build too. The only expressions we merge are
  component props such as `<SupplyChart height={320} />`; a pull
  request that adds any other expression is refused by the reviewer,
  whatever it appears to do.

If a chapter needs something interactive, propose a component in the
web repo instead.

## Adding or extending a language

The site is written in English. Every other language is a folder here,
named by the language's code, that mirrors the English folders:

```
journey/why-money-is-broken.md       the English page
hi/journey/why-money-is-broken.md    the same page in Hindi
interface.json                       the site's own words (menus, buttons, notices), in English
hi/interface.json                    the same words in Hindi
```

Spanish (`es/`) is live. Hindi (`hi/`) is being prepared. For any other
language, write to us first: the website shows a language only once we
have added it to its list, which is one entry on our side.

### What to translate first

The Journey: seven short chapters, about 17,600 words, the path for
someone starting from nothing.

1. The seven files in `journey/`.
2. `pages/journey.md`, the Journey's front page.
3. `interface.journey.json`, the site's own words that those pages show:
   about ninety short entries. Your translation of it is your language's
   `interface.json`. (The root `interface.json` holds every word the site
   has; the rest can wait until the pages that show them are translated.)

The glossary and the rabbit holes come after that, a page at a time.

### How

1. **Make your copies.** Each file goes into your language's folder under
   the same name. With Node and a clone of this repository, one command
   makes all nine and writes their header lines:

   ```
   node scripts/start-translation.mjs hi --journey
   ```

   No Node? Ask us and we send you the nine files ready to fill in.

2. **Translate.** In a chapter that is everything under the second `---`
   line, and above it only the text of `title` and `tagline` (in a page of
   `pages/`: `title`, `heading` and `description`). Leave every other
   line above it as it is, `slug` and `sources` included. Two exceptions.
   The list of sources changes where you changed what the page says for
   your country (see "Say what is true where your readers live" below).
   And a line that begins `searchTitle` or `searchDescription` is the
   English page's line for search results: take it out, or write it in
   your language. The command above leaves both out. In your
   `interface.json`, translate the text between the quotes on the right.
   Leave the names on the left alone, and keep anything in `{braces}`,
   moving it where your grammar wants it: `"Chapter {n} of {total}"` is
   `"Capítulo {n} de {total}"` in Spanish.

3. **Put your name on it.** At the top of each file:

   ```yaml
   translation:
     method: "human"
     translatedBy: "Your Name (Your Organization)"   # shown at the top of the page
     translatedByUrl: "https://example.org"          # optional: makes the name a link
   ```

   When a second reader of your language has checked a page, add
   `reviewedBy: "Their Name"` and `reviewedAt: "2026-12-01"` under it.
   Until then the page says it has not been checked by a second reader.
   We do not read every language ourselves, so the page tells its reader
   who translated it and who checked it.

4. **Send it.** A pull request to this repository, one chapter at a time
   or all together. If you do not use GitHub, send us the files.

### A few rules

- **Your language's letters, plain punctuation.** Straight quotes (`'`
  and `"`), the hyphen (`-`) and three periods (`...`), as on the English
  pages. Your script's own marks are fine: the Hindi danda, the Spanish ¿
  and ¡. The website's build refuses curly quotes, long dashes and
  invisible characters, and names the line.
- **Addresses stay in Latin letters.** File names and `slug` are never
  written in another script. A new language keeps the English names
  (`/hi/journey/why-money-is-broken`), so there is nothing to invent.
  Spanish, the first translation, has names of its own (`/es/recorrido/...`).
- **Links.** A link to another page of the site (`/journey/how-bitcoin-works`)
  points to your language's page when there is one
  (`/hi/journey/how-bitcoin-works`) and stays as it is when there is not.
- **"Do it" lines.** Translate the label and the sentences, keep the
  link. The practice wallet speaks English and Spanish today, so from any
  other language the link opens the English step: say "(in English)", in
  your language, after it. This holds for a line in a rabbit hole as for
  one in a Journey chapter.
- **Pictures.** The Journey's five drawings have English words inside
  them. Leave each `<img>` line as it is and translate only its `alt`
  text and the caption under it. To make the drawings in your language,
  ask us for the files: each is a small text file (SVG) in which you
  replace the words. Save yours under the same name with your language's
  code at the end (`journey-seed-words-hi.svg`), name that file in the
  chapter's `<img>` line, and send the drawings to us: they are kept
  with the website's code, not in this repository. Or send us the words
  alone and we set them into the drawings.
- **Say what is true where your readers live.** Chapter 6 names companies
  for a first purchase in the United States, and sends its reader to
  offices of the United States and the United Kingdom to check a company
  and for tax. Change that for your country, and tell us what you
  changed. Begin a line that holds for one country only with that
  country's name ("In India:"). Give every such line a source: add it at
  the end of the chapter's `sources`, written like the lines already
  there, with its `label` in English (who published it, a hyphen, what
  it shows). We check every source ourselves, in a language we read.
  Where you took a sentence out, take its source out too, so that the
  list matches the page.
- **Write for someone starting from nothing.** Plain words and short
  sentences, in the tone of the English page. Where a Bitcoin term has no
  settled word in your language, keep the English word and explain it
  once.

### What happens next

We build your pages and look at them with you. A language's Journey goes
live whole: all seven chapters and its front page together, so that no
reader meets English halfway through. Until then your files wait here,
unpublished (`draft: true`: leave that line, we change it on the day).
You are free to publish your translation anywhere else at once: it is
yours to use under CC-BY-SA-4.0, like everything in this repository.

When the English page changes later, the page in your language says so
at the top until the translation is brought up to date.

### For maintainers: the fields and the checks

A translated file follows the English schema of its type and adds these
fields (`scripts/start-translation.mjs` writes them;
`scripts/translation-source.mjs <english file>` prints the three source
lines again when a translation is brought up to date):

```yaml
slug: mineria                 # entries only. Its own word in a language with addresses of its own (Spanish); the English slug everywhere else
translationOf: mining         # the English slug; for pages/, the English file's name without .md (home, journey, privacy)
sourceHash: "3f9a1c2b7d4e"    # first 12 hex of sha256 over the English file's bytes at translation time
sourceCommit: "a705ffa"       # optional: the English file's last commit, for diffing later
sourceUpdated: "2026-10-05"   # optional: the English updated (or published) date at translation time
translation:
  method: "human"                    # or "llm-draft", then "llm-draft+human-review"
  translatedBy: "Name (Organization)"   # required in a language nobody on the team reads
  translatedByUrl: "https://..."     # optional, https only
  reviewedBy: "<name or handle>"     # optional: a second reader; shown on the page once named
  reviewedAt: "2026-10-20"           # optional
```

`translationOf` is the one key every cross-language feature reads
(alternate links, the language menu, reading progress, share cards, the
"the English version was updated" notice), so it must be exact. Write the
`translation:` block in block form, one key per line; the check does not
read the one-line `{ ... }` form.

`scripts/start-translation.mjs` leaves three kinds of line out of the
copy it makes: the English page's dates (`published`, `updated`), which a
translation gets on its own day, and its two search lines (`searchTitle`,
`searchDescription`, see "Search titles"), which would put English into
the translated page's `<title>` and description. Without them the page
shows its own title and tagline there.

Which languages there are, and everything technical about each (its
addresses, the letters its files may hold, its fonts, whether it is
switched on), is one list in the website's repository:
`src/lib/i18n/languages.mjs`. A folder here that the list does not name
is ignored, with a note in the build.

The website's build checks every language's folder (`check-charset`,
`check-translations`, `check-levels`, `check-published-dates`,
`check-mdx-imports`). `check-translations` refuses a file that

- is missing `translationOf` or `sourceHash`;
- names an English page that does not exist, is a draft, or is a chapter
  that is not live;
- claims an English page another file of the same language already
  claims, or reuses another file's `slug`;
- has a `slug` that differs from its `translationOf`, in a language that
  keeps the English addresses;
- names no `translatedBy`, in a language nobody on the team reads.

It also refuses a language that is switched on while its Journey is not
whole (a chapter English had on the language's launch day is missing, or
the front page is), or while its `interface.json` is missing, broken, or
lacks a word its published pages show. A page nobody has checked is
allowed: it says so on the page, and the build prints an UNREVIEWED line
for it. The check warns STALE, without failing, when the English file
has changed since `sourceHash` was taken: port the change, take the
source lines again, bump the translation's `updated`.

A language that is not switched on yet can never fail the build: its
pages are not built, and whatever the checks find in its folder is
printed as a warning. So translated files can be merged as they arrive.

**The glossary is the terminology.** A translated glossary entry's
`title` is the word every page of that language uses for the concept, in
every chapter, page and interface word: in Spanish "billetera", not
"cartera" or "monedero". There is no separate word list; the glossary is
it, and a language's style guide covers the rest (`es/GUIA-DE-ESTILO.md`:
register, numbers, dates, punctuation, the words that are not glossary
terms). Two optional fields on a translated glossary entry carry the
decision:

    aliases: ["wallet", "billetera digital"]   # other phrasings and loanwords that mean the same thing; the auto-linker links them to this entry
    avoid: ["cartera", "monedero"]             # rejected alternatives: words a page of this language must not use for the concept

`avoid` words are never auto-linked. `check-translations` prints an
`AVOIDED <file>:<line>` warning (it does not fail) for every occurrence
of one in another file of the same language, accent- and
case-insensitive, whole word; list the plural too if it should be caught
("carteras"). Introducing the rejected word once in a parenthesis right
after the chosen term is fine and not flagged: "tu billetera (cartera)".
Frontmatter, code and link targets are not scanned, and the entry that
lists a word may discuss it freely. To see a language's table (title,
slug, English title, aliases, avoid, reviewed), run `pnpm terminology`
in the web repo (`--lang <code>`; Spanish when left out); it is made from
the language's `glossary/*.md`, so to change a term, change the entry.

## Pinning and hiding cards

Pages on the site show a few cards that lead to related pages: a
person, a moment on the timeline, a term, the mailing list. The build
picks them from the links a page already has. You can overrule it for
one page at a time in `data/thread-overrides.json`.

```json
{
  "rabbit-hole:block-size-war": {
    "pin": ["person:mike-hearn"],
    "hide": ["term:bitcoin-core"]
  }
}
```

- The key is the page you are changing. The lists hold the cards you pin
  or hide there.
- A pinned card comes first, in the order you list them. A hidden card
  never shows on that page. A hide does not change the lists under the
  cards (the related terms, the pages and the people a page names) or a
  profile's own two lists: those are the page's record of what it names.
- Both act on that one page. A pin puts no card on the pinned page in
  return.
- A Spanish page with three cards of its own borrows one English card
  from its English page. So what you pin or hide on the English page can
  change that one card on the Spanish page. To keep a card off the
  Spanish page, hide it there too.
- An id is the type, a colon, and the page's own slug:
  `rabbit-hole:<slug>`, `journey:<slug>`, `term:<slug>`,
  `person:<slug>`, `bip:<number>`, `archive-topic:<slug>`,
  `guide:<slug>`. A moment on the timeline is `event:` and the id it has
  in `data/events.json`. A Spanish page puts `es/` before its slug:
  `term:es/<slug>`.
- A thread of the mailing list is `archive-thread:<list>/<year>/<slug>`,
  with the year and the slug of its address. The list is `bitcoin-dev`
  when the address starts with `/archive/t/`, and the name in the
  address when it starts with `/archive/lists/`. So the thread at
  `/archive/t/2015/<slug>` is `archive-thread:bitcoin-dev/2015/<slug>`,
  and the one at `/archive/lists/lightning-dev/t/2016/<slug>` is
  `archive-thread:lightning-dev/2016/<slug>`. A thread shows on a page
  only when you pin it there.
- The practice wallet is `practice-wallet:wallet`. It becomes a card
  only by a pin, and its card opens in a new tab.
- A rabbit hole or a glossary entry shows three or four cards, or none.
  A pin counts toward the three. A fifth pin is left out.
- A Journey chapter shows its "Go deeper" entries and your pins, however
  many.
- The build picks no cards for a profile. A card you pin on a profile
  will show there, and a person can be pinned on any other page:
  `person:<slug>`. A rule about people can refuse a pin, on any page.
  The build then leaves it out and says so.
- The Naughty and Nice pages show no cards, and their entries cannot be
  pinned or hidden.
- An id that matches nothing is left out, and so is a pin that cannot
  show. The build says so in its log and in the deploy's summary, and it
  does not stop the deploy.
- The file must be valid JSON. If it is not, the deploy stops and the
  site stays as it was until the file is mended.
- A change takes effect with the next deploy, which a push to this repo
  starts.

To see a page's cards before you push, from the web repo:
`node scripts/content-index.mjs --show rabbit-hole:block-size-war`. It
prints the cards and why each is there, and changes nothing. Each card's
line gives its id after its title: copy the id from there when you pin
or hide that card.

## Other names for search

The site's search finds a page by its title and by the other names its
own file gives it (a glossary entry's `aliases`). Some words that people
type are no page's title: "seed" is not the title of the entry on the
seed phrase. `data/search-names.json` gives a page such a name.

```json
{
  "term:seed-phrase": ["seed", "seed words"]
}
```

- The key is the page's id, written as in "Pinning and hiding cards"
  above. The list holds the names, in lower case.
- A search for a name here is answered with that page. A glossary
  entry, a rabbit hole, a Journey chapter, a person's page, a BIP page
  or a timeline event whose own title is the words typed still answers
  before it.
- Give a name to one page only, and take the pairing from the page's
  own title and text. A name is public as soon as it is pushed.
- Do not use this file to give a person a name their profile does not
  print.
- A name with an at sign in it is left out, and so is a name that holds
  a word the search never offers. The build says so in its log.
- An id that matches no page is left out. The build says so in its log,
  and it does not stop the deploy.
- The file must be valid JSON. If it is not, the deploy stops and the
  site stays as it was until the file is mended.
- A name added here does not mark the page's Spanish translation as out
  of date, as a change to the page's own file would.
- A change takes effect with the next deploy, which a push to this repo
  starts.

## Glossary link words

On an English page the site links the first mention of a glossary term
to its entry, without a writer adding a link. The words it looks for are
one file here, `scripts/migrate/live-slug-map.tsv`: a row for each
phrase, made from the glossary's frontmatter. An entry's phrase is its
`title`, unless the entry lists the words that prose really uses in an
optional `linkText`:

    title: "Hashcash (1997)"
    linkText:
      - "Hashcash"

With `linkText` the title itself is not linked unless it is in the list,
and `linkText: []` keeps an entry out of automatic linking altogether. A
draft is never in the file.

The file is made, never edited by hand. When an entry is added,
published, renamed or given other link words, make the file again and
commit it with that change:

    node scripts/generate-slug-map.mjs

An entry that is missing from the file gets no automatic link from any
page. A file made on a branch does not hold entries that main gained
meanwhile, so make it again after bringing the branch up to date. The
other languages need no such file: their words are read from their own
`glossary/*.md` at every build (`aliases`, above).

## Rabbit-hole shelves

The rabbit holes are grouped into shelves on `/rabbit-holes`. The
shelves (id, label, one-line deck, order) live in
`data/rabbit-hole-shelves.json`. Every rabbit hole needs:

- **`category: <shelf id>`** - its primary shelf, for example
  `category: how-it-works`. **Required, drafts included.** The build
  fails if the id is missing or not in the shelf list.
- **`alsoIn: ["<shelf id>"]`** - optional, up to two more shelves the
  chapter is also listed on.
- **`featured: true`** - optional. Featured chapters are linked from
  the home page's shelf tiles. Only feature chapters that have been
  through review.

Shelf ids are the page anchors (`/rabbit-holes#money`), so never
rename one after it has shipped; change its label instead.

Journey chapters can list rabbit holes to read next with
`goDeeper: ["<rabbit-hole slug>", ...]`.

## Reader levels

Every rabbit hole says who it is for, by what the reader is assumed to
know already. Topic and length play no part.

- **`level: beginner`** - assumes nothing about Bitcoin. Every Bitcoin
  term is explained in plain words where it first comes up, including
  the most basic ones (block, node, address, wallet, transaction),
  which the glossary auto-linker skips on purpose.
- **`level: intermediate`** - assumes the basics: what a transaction, a
  block, a miner, a node, an address and a private key are. That is
  about what Journey chapters 1 to 4 teach.
- **`level: advanced`** - assumes the reader knows how Bitcoin works
  inside: inputs and outputs, scripts, signatures, fee rates, soft
  forks. The chapter makes its case in those terms, sometimes in code
  or math.

The test: can a reader at that level get from the top to the bottom
without losing the thread? A hard word the argument does not rest on
does not raise the level.

**Required on every rabbit hole that is not a draft.** The web build's
`check-levels` step fails without it. A translation carries the level
of its English source, and the same step fails if the two differ. The
three ids are permanent; the words a page shows for them are interface
words (`levels` in `interface.json` and in each language's own).

## Search titles

A page's `title` is written for a reader who is already on the site:
"Seed Phrase", "Halvings", "The Mempool". In a search engine's results
that is a label, and it does not say what the page answers. So a glossary
entry, a rabbit hole or a Journey chapter may carry two optional
frontmatter fields, in any language:

- **`searchTitle`** - the line a results page shows as the page's title.
  Say what the reader typed and what the page gives: "What Is a Seed
  Phrase? The 12 or 24 Words Behind a Wallet". 60 characters at most, so
  it is printed uncut. Do not add the site's name: the build adds
  "| LearnBitcoin" where the two still fit (45 characters or fewer).
- **`searchDescription`** - the one or two sentences under that title.
  Say what the page covers, in plain words, 70 to 160 characters. Leave
  it out where the short definition or the tagline already does that.

Nothing on the page changes. The heading stays `title`, the deck stays
the tagline or the short definition, and the share card, the site's own
search and the cards on other pages keep using those. The two fields go
into the page's `<title>`, its meta description and the matching
`og:` and `twitter:` tags.

Rules: they follow the same style rules as everything else (ASCII, no
price talk, nothing the page does not say). A title must be true of the
page: a number or a date in it has to stand in the text. Where a rabbit
hole and a glossary entry cover the same thing, give the search title to
the rabbit hole and leave the entry's label alone, so the two do not
compete for one search. Adding or changing these fields is not a
"meaningful edit": do not bump `updated` for it.

Example:

```yaml
title: "Seed Phrase"
searchTitle: "What Is a Seed Phrase? The 12 or 24 Words Behind a Wallet"
searchDescription: "A seed phrase is 12 or 24 words that back up a whole Bitcoin wallet. How it works, why it is the one thing to protect, and how to store it."
```

## Publishing dates

Journey chapters and rabbit holes carry three ISO-date frontmatter
fields. The build pipeline enforces the first; the other two are
opt-in.

- **`published: "YYYY-MM-DD"`** - when the entry first became publicly
  visible on the site. **Required on non-draft journey and rabbit-hole
  entries.** The web repo's `check-published-dates` script runs in
  every `predev` / `prebuild` / `prepreview` hook and fails the build
  if this field is missing or malformed on a non-draft entry.

  Wired into: RSS feed `pubDate` (newest-first sort) + schema.org
  Article `datePublished` + `og:article:published_time`.

- **`updated: "YYYY-MM-DD"`** - when the entry was last meaningfully
  revised. **Optional. Bump on substantive rewrites, not typo fixes.**
  Re-notifies RSS subscribers and signals freshness to search engines.

  Wired into: RSS feed `<atom:updated>` + schema.org Article
  `dateModified` (Google freshness signal) + `og:article:modified_time`.

- **`reviewedAt: "YYYY-MM-DD"`** - when the entry was last fact-checked
  end to end against its sources. **Optional.** Set it when a review
  pass finishes, and leave it alone for ordinary edits; `updated`
  tracks those. The two can differ: a chapter edited after its review
  keeps its `reviewedAt` until the next review.

  Not rendered anywhere yet. It is the record the translation gates
  read (a source page needs a `reviewedAt` before it is translated).

Glossary entries can also carry `published` and `updated` but are not
enforced (there are 440+ entries; fall back to launch day via
`DEFAULT_PUBLISHED` if absent). Set them on glossary entries when
accuracy matters for search-engine freshness on that specific entry.

Example:

```yaml
published: "2026-06-15"
updated: "2026-07-02"
reviewedAt: "2026-07-02"
```

Always quote the date string. Bare `YYYY-MM-DD` parses as a YAML date
type and fails schema validation.

## Credit

Substantive contributions get credited in the relevant commit and in
the page metadata where it makes sense. We do not maintain a
contributors page yet (the project is still young) but we will when
the contributor list is long enough to deserve one.

## License

By submitting a contribution you agree that it is licensed under
[CC-BY-SA-4.0](LICENSE) along with the rest of the repo.

## Code of conduct

Be honest. Be precise. Cite your sources. Stay on topic. That is
the whole code.
