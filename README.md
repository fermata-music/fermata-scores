# Fermata's scores

Public-domain songs transcribed for [Fermata](https://fermatissimo.com), with
the record of who checked which bars and how. Released under
[CC0 1.0](LICENSE): use them for anything, no credit needed.

Every song here comes with its **coverage**: how much of it a person has read
against the printed edition, so a score that is not checked in every bar can
still be useful and say so. A score improves version by version, and each
version keeps its own record.

## Layout

```
snapshot.json             when this snapshot was taken, and its songs
<song>/song.json          the song: title, composer, every version, coverage, reviewers
<song>/v<N>/score.fmn     version N as written out by hand (Fermata's text format)
<song>/v<N>/score.musicxml  version N compiled to MusicXML
```

`score.fmn` is the source of truth; `score.musicxml` is compiled from it
by Fermata's `.fmn` compiler (the format:
[docs/transcribing.md](https://github.com/imedwei/fermata/blob/main/docs/transcribing.md)).

## What a bar's state means

Each version in `song.json` lists every bar with one state, and counts them:

| State | Meaning |
| --- | --- |
| `fault_reported` | a reviewer found a fault in this bar and no correction has fixed it yet |
| `corrected` | a reviewer found a fault, and this version holds the fix |
| `checked` | a trusted reviewer, or two others, read it against the print or listened |
| `community_checked` | one reviewer not yet trusted read it |
| `agreed` | a machine's reading matches the score; no person has looked |
| `disputed` | a machine read something else; no person has looked |
| `unread` | nothing yet |

A review covers the music the reviewer saw, not a bar number: when a later
version changes a bar, reviews of the old text stop counting for it, and
every unchanged bar keeps its reviews, wherever it now stands.

## Where it comes from

Nothing here is edited by hand. The record lives in Fermata's review service
(the design:
[docs/review-accounts.md](https://github.com/imedwei/fermata/blob/main/docs/review-accounts.md)),
and each commit here is a snapshot of it, written by
`node infra/reviews/tools/reviews.mjs snapshot <this folder>` in the
Fermata repository. A song kept private, such as one held back to test
music-reading models on, is never in a snapshot.

The scans the songs were read from are not here: each song's edition is
public domain, but a scan's own rights are checked one by one.
