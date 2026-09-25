# Questions and answers

## I changed the language or the date format in Paperless, and PaperTree still shows the old one

Three things sit between the two, and each takes a moment.

**The open tab.** PaperTree works out the language once, when the page loads.
You change the setting in Paperless — that is, in another tab, while PaperTree
stays open — so the page you are looking at still holds what was true when it
loaded. Since 0.3.0 PaperTree asks again whenever its tab becomes visible, and
redraws if the language or the date locale changed. Switching to the PaperTree
tab is therefore enough; reloading is not necessary.

**The server's memory.** PaperTree remembers who is signed in for **60
seconds**, so that every click does not turn into another request to Paperless.
Your language and date locale come from that same answer. Switch back within
those 60 seconds and you may still get the previous value — the next switch
back will have it.

**The browser cache.** The files themselves are served with `no-cache`, so a
normal reload is enough; there is no need for a hard reload.

So: change it in Paperless, switch to PaperTree, and if it still looks the same,
switch away and back once more.

## Which settings does PaperTree take from Paperless?

Two, and they are independent of each other:

| In Paperless | What it decides in PaperTree |
| --- | --- |
| Display language | the language of the interface |
| Date display | the language the dates are written in |
| Date format (short / medium / long) | nothing — see below |

PaperTree has no settings of its own for this. Two settings for the same thing
drift apart, and nobody looks for them in two places.

## Why does PaperTree ignore the date format I picked?

It always writes the **medium** form. The short form shortens the year to two
digits, which no archive wants, and the long form spells the month out, which
makes every row in a list a different width.

## The medium form looks different from what I expected

Medium is a step, not a fixed pattern, and every language writes it its own way:

| Date display | Medium |
| --- | --- |
| German | 24.09.2026 |
| English (UK) | 24 Sept 2026 |
| English (US) | Sep 24, 2026 |
| French | 24 sept. 2026 |
| Italian | 24 set 2026 |
| Spanish | 24 sept 2026 |
| ISO 8601 | 2026-09-24 |

German writes it numerically, English and French with a shortened month name.
Paperless reads these patterns from CLDR through Angular, PaperTree through the
browser's `Intl` — same source, same result. If the two ever disagree, that is a
bug worth reporting.

## Where did the sorting in the column headers go?

Into a field above the list, next to the search. On a phone the headers are
hidden, so sorting was unreachable there; and some columns — tags, for one —
Paperless cannot sort by at all, so a header that looked clickable was a
promise the program could not keep. The field offers exactly what the visible
columns allow: switch a column off under **Spalten** and its sorting goes with
it.

## My interface language is not among the five

PaperTree ships German, English, French, Italian and Spanish. Anything else
gets English. The catalogues are plain JSON in `web/sprachen/`; the README
describes what it takes to add one, and it is mostly translation work.

## Nothing can be edited — is that broken?

No, that is the point. PaperTree only ever reads: one single function reaches
Paperless, it sends nothing but GET, and it checks every path against a
whitelist. Changes are made in Paperless, and every document view has a button
that takes you straight there.

## Do I have to give PaperTree a token?

No, and there is nowhere to put one. PaperTree passes your Paperless session
cookie through and holds no credentials of its own. That is also why it has to
be served under the same address as Paperless — a cookie does not travel
between domains.

## Somebody else's folders do not show up in my tree

Each user has their own tree. Permissions on the documents stay with Paperless:
a folder whose filter matches documents you may not see simply shows fewer of
them. Tag icons and correspondent logos are the exception — an administrator
maintains them, and they look the same for everyone.
