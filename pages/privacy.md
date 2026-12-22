---
title: "Privacy"
heading: "Here is everything we know about you."
description: "What data LearnBitcoin collects, who sees it, how long it lives. Short version: almost nothing, unless you subscribe to the newsletter."
published: "2026-05-14"
updated: "2026-12-22"
---

**Changed November 17, 2026:** some pages now have "Do it"
cards that open a step of our practice wallet at
practice.learnbitcoin.com. Your browser's record of reading progress
now also notes which of those steps are marked done. The practice
wallet is a separate site with its own privacy statement. Both are
under "Cookies and local storage" below. We also now say, under
Plausible, what else its script reports: each click on a link that
leaves this site, the page or site you came from, and how long a page
was open and how far it was scrolled. And we say that our server
passes each report on with your IP address and your browser's details.
The clicks and the IP address have gone to Plausible since May 2026,
and this page did not say so.

**Changed November 15, 2026:** our server log is kept for 7 days, not 3.
It has been 7 since late October, when we moved to a paid Cloudflare
plan that keeps the log longer, and we did not update this page then.
What the log holds is the same as before; it is under "Your IP address,
briefly" below.

Short version: almost nothing. If you subscribe to the newsletter, we
also have your email address, and Buttondown, the company that sends
the newsletter for us, keeps a record of which emails you open and
which links you click.

We are a content site. We do not sell ads. The site runs no trackers.
We do not have a marketing funnel. There is nothing to monetize about
your visit, so there is no reason for us to build a profile on you.
The newsletter is the one exception: its emails record opens and
clicks for each subscriber, and
[the newsletter section](#the-newsletter) below says exactly what.

## What we actually collect

**Your IP address, briefly.** Every web server sees the IP of every
visitor. Ours does too. Most requests never reach our own code: the
pages are static files, served by Cloudflare. The ones that do (the
analytics script and its ping, the share-preview images, the
newsletter form) are logged for 7 days. The entry holds your IP
address, your browser's user-agent string, the page the request came
from, and the location Cloudflare works out from the IP, down to city
and postal code. It never holds what you typed into the form. We keep
that log to keep the site working and to spot abuse, which in EU terms
is our legitimate interest.
[Cloudflare](https://www.cloudflare.com/cloudflare-customer-dpa/)
also sits in front of the whole site and uses your IP to block abuse,
rate-limit bots, and serve cached pages. They keep their own logs per
their own retention policy. When a search looks inside mailing-list
messages, developer meetings or Bitcoin Optech newsletters, or among the
questions of Bitcoin Stack Exchange, your browser fetches small numbered
files that go with your words, with any year or writer you picked and
with the messages, newsletter items or questions it shows, so those logs
could show much of what you looked for.

**Aggregate page views via Plausible.** We use [Plausible Analytics](https://plausible.io/data-policy),
which is cookieless, does not fingerprint you, and does not build a
profile. It tells us "this page got N views this week" without knowing
which views were yours. The same script also reports each click on a
link that leaves this site, with the address the link leads to. A
"Do it" card is such a link, so a click on one is reported with the
step and the page it stands on in its address. The script also
reports each click on a card that leads to a related page: the page
the card is on, the page it leads to, and the card's place on the
page. It also reports each use of a share button: which of the three
it was, and the page it is on. The site's search runs in your browser.
The script does report
each search: the words you searched for once you pause on them or open
a result, how many results they found, which group of results was on
show, and which result you opened and its place in the list.
It also reports that search was opened from a page, and whether by the
keyboard, the search button or a search box.
Before the words are sent they are put in lower case and cut to 100
characters, and anything that looks like an email address, a web
address or a run of six or more digits is taken out. If you type or
paste a whole Bitcoin address, transaction ID or block hash, the report
names its kind, not which one it was. A part of one, or one with spaces
in it, is sent like any other words.
With each page view and each
click the script also sends the page or site you came from, if your
browser gives one, with one exception: when the practice wallet's link
brings you back, the page view that is counted names the page and
the step, at times with the steps you have done, and never where you
came from. When you leave a page or switch away from it, the script
reports how long the page was in front of you and how far down you
scrolled. Our server passes each of these reports on to Plausible with
your IP address and what your browser sends with every request: its
name, version, system and languages. Plausible says it uses them to
count a visitor once a day and to work out a country, region and city,
and that it stores neither.

**A few small requests to ChainQuery for the live numbers.** The home
page, the [node page](/node), and any chapter or glossary entry with a
live widget (today the Mining, Mempool, Supply Schedule, Halvings and
Bitcoin Units chapters and the glossary entry for Block) fetch the
figures they show, such as block height, supply, fees, difficulty and
price, from [ChainQuery.com](https://chainquery.com), a service we
also run; most of them repeat the request every 30 to 60 seconds while
the page stays open. Each request reaches ChainQuery's server the way
any web request reaches ours: it sees your IP address, your browser's
user-agent string and that the request came from this site, and no
cookies travel with it. ChainQuery keeps ordinary web-server logs,
sits behind Cloudflare as we do, and has its own
[privacy policy](https://chainquery.com/privacy-policy).

**Looking something up on ChainQuery.** If you type a Bitcoin address,
a transaction ID or a block hash into search, it offers a link that
looks it up on ChainQuery. What you typed goes there only when you
press that link, as part of the web address it opens, and ChainQuery
then sees what it sees of the requests above. The report of that press
names only the kind of thing you typed, not which one it was.

**Whatever you choose to send us.** If you email
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com), we have your
email and whatever you wrote. We read it. We delete what we no longer
need.

**Your email address, if you subscribe to the newsletter.** Plus what
Buttondown keeps around it, the open and click records included, all
described under [The newsletter](#the-newsletter) below.

That is the full list.

## What the site does not collect

- No advertising cookies, ever.
- No third-party trackers.
- No social-network pixels (Facebook, X, LinkedIn, etc.).
- No fingerprinting scripts.
- No session recording.
- No "anonymous" identifiers that turn out to be not anonymous.

The newsletter is the one exception, in two places. Its emails carry
Buttondown's open and click tracking. And its signup form, once you
click into it, loads a bot check from Cloudflare that examines your
browser to tell a person from a script. Nothing else on the site does
either. [The newsletter](#the-newsletter) below says what both record.

We do not sell or rent anything about you. If you subscribe to the
newsletter, Buttondown and the companies it runs on handle your
address and your open and click records so the email can reach you.
We give them to nobody else.

## Cookies and local storage

This site uses two kinds of browser storage, both strictly necessary,
neither of which needs your consent:

- **Cloudflare cookies** (`cf_clearance`, `__cf_bm`, similar) - set
  by Cloudflare to keep the site online and block bad traffic. We do
  not read them. We could not turn them off without breaking the
  site.
- **localStorage** (key: `lb_progress_v1`) - your browser remembers
  which rabbit holes and Journey chapters you have read, which
  checklist items you have ticked, and when, so the site can show
  check marks and the home page can point you to the next Journey
  chapter. It also notes which "Do it" steps are
  marked done, and when. The data lives only on your device. It is never sent to
  our server. If the home page shows a "Pick up where you left off"
  line, its "Clear my reading progress" button erases it. Clearing your
  browser's storage for this site erases it too. That can also erase a
  practice wallet kept in the same browser. Its passkey or its 12 words
  on paper bring it back.

That is why there is no cookie banner. Reading the site asks nothing
of you. The newsletter asks for your consent once, when you sign up
and click the confirm link. The manifesto promised no dark patterns;
this is what that looks like in practice.

**"Do it" cards.** A "Do it" card opens our
practice wallet at practice.learnbitcoin.com, in the same tab. That is
a separate site with
[its own privacy statement](https://practice.learnbitcoin.com/about).
The card's link tells it which page you came from, so that it can
send you back. The wallet's link back names the step and says whether
it is done, and once it is done it also names the other steps on that
page that you have done. That is how this site knows which cards to
mark. A step is marked once: its card shows as done on every page
that has it. The practice wallet keeps the wallet itself and its own note of
your steps in your browser, and counts a few things people do there,
such as the screens they open and the steps they finish; its statement
lists every one, and says how to erase the note. The "Clear my reading
progress" button does not touch it.

**The reading trail.** The site can keep a list of the latest entries,
rabbit holes, chapters, profiles and archive pages you opened here, 20
at most, so that you can go back to one or pass the list on. It is off
until you turn it on. The list holds each page's title and address,
and no times. It stays in your browser (localStorage, key:
`lb_trail_v1`) and is never sent to our server or to Plausible. While
the trail is on, your browser fetches one small extra script with each
page. Cloudflare, which serves this site and sees every request for a
page, could tell from that script that a browser keeps a trail. One
press empties it. Turning the trail
off erases it, and so does
clearing your browser's storage for this site. The "Clear my reading
progress" button does not touch it. If you copy a link to your trail,
the link holds the pages you picked, after a # sign. Opening it does
not send us the list. Anyone who has the link can read it.

## The newsletter

The newsletter is optional. If you never sign up, none of this applies
to you.

**Who runs it.** Treib Holdings, LLC, the company behind LearnBitcoin
and ChainQuery, runs the list and answers for it at
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com).
[Buttondown](https://buttondown.com/legal/privacy) stores the list and
sends the email for us, under a
[data processing agreement](https://buttondown.com/legal/data-processing-agreement),
on services run by other companies
([its list](https://buttondown.com/legal/subprocessors)).

**What we ask for.** Your email address. Nothing else.

**What happens to it.** The form posts your address to our own server,
which passes it to Buttondown and keeps no copy. Nothing about you
travels with it: not your IP address, not your browser, not the page
you came from. Our server logs the request for 7 days, as it logs
every request that reaches it (see "Your IP address, briefly" above).

**The bot check.** The form will not send until Cloudflare's
[Turnstile](https://www.cloudflare.com/turnstile-privacy-policy/) has
judged that a person, not a script, is filling it in. To decide, it
looks at your browser and your connection, and now and then asks you
to tick a box. It loads when you click into the form and not before,
it never sees the address you type, and Cloudflare says it uses what
it learns for telling bots from people and nothing else. The form
needs JavaScript for this. If you would rather not run the check,
write to [hello@learnbitcoin.com](mailto:hello@learnbitcoin.com) and
we will add you by hand.

**What Buttondown keeps.** Your address; when you signed up and
confirmed; that you came through our server; the address our server
called from, which is Cloudflare's, not yours, and a country guessed
from it, which need not be yours; a spam score it computes for every
new subscriber; the old address if you ever change it; and, for each
email it sends you, whether it arrived, whether you opened it, and
which links you clicked. Buttondown also keeps a log of every request
our server makes to it. That log holds your address, and we cannot
delete it.

**Opens and clicks are counted.** Each email carries a tiny image and
tracked links hosted on buttondown.com, so every open and click is
recorded against your address. We use the counts to see what gets
read, and we pass them to nobody. To stay mostly uncounted, set your
mail app not to load remote images, and find the pages on the site
yourself instead of clicking the links. The email that asks you to confirm
carries no tracking.

**Buttondown's pages.** The confirm, unsubscribe and manage links open
pages on buttondown.com, which set Buttondown's own cookies
([its cookie policy](https://buttondown.com/legal/cookies)). After you
confirm, you come back to a page on this site that loads no analytics.

**Where, and on what basis.** The list is kept in the United States.
If you are in the EU, the UK or Switzerland, the legal basis is your
consent, which you give by sending the form and confirming the email,
and Buttondown's agreement with us includes the EU standard
contractual clauses. The unsubscribe link in every email withdraws it.

**How long.** An unconfirmed address is removed after 30 days; an
unsubscribed one, 7 days after you leave. Buttondown's default is to
hide a removed record rather than erase it, and it turns full erasure
on per newsletter on request, so assume a hidden copy exists until
this page says otherwise. The request log above outlives all of it.
If we ever stop the newsletter, we delete the list.

**Age.** 16 and over. If you are younger, the [RSS feed](/rss.xml)
gives you every new chapter with no email at all.

**Your data.** Every email has a link to change your address or leave.
For a copy of everything Buttondown holds on you, or to have it
deleted (all but the request log), email
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com) from the
address you subscribed with. You can also complain to the
data-protection authority where you live.

**No email at all.** The [RSS feed](/rss.xml) lists every new chapter
and rabbit hole and needs nothing from you. It does not carry glossary
entries, corrections or news.

## Your rights

If you live in the EU, UK, California, or anywhere with comparable
laws, you have the right to know what we have about you, correct it,
delete it, or take your business elsewhere. Email
[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com) and we will
respond.

Realistically: unless you subscribe to the newsletter, we have nothing
meaningful to give back, because we collect almost nothing. If you do
subscribe, we can send you everything Buttondown holds on you,
including the open and click records, and delete it when you ask, all
but the request log described in the newsletter section. The right is
yours either way, and we will tell you honestly what we found.

## Children

The site is suitable for any age but is not directed at children
under 13. The newsletter is for people 16 and over. Apart from
newsletter addresses, what people choose to email us, and the short
server log described above, which any visitor's browser can leave, we
do not knowingly collect anything from anyone, of any age.

## Changes

This page lives in our [public content repo](https://github.com/treib-holdings/learnbitcoin-content/blob/main/pages/privacy.md).
Every change is in git history. We will not silently rewrite our
privacy posture.

## Contact

[hello@learnbitcoin.com](mailto:hello@learnbitcoin.com).
