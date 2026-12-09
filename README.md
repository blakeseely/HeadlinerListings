# HeadlinerListings — show-data feed for the Headliners iOS app

One `shows.json` per venue + a `manifest.json` the app fetches
first. Every file is regenerated nightly by the headliners pipeline
(`~/.hermes/projects/headliners`) from each venue's scraped calendar.
The venue list grows over time — **trust `manifest.json`** for the live venue list and counts.

**Current schema: `8`.** Every venue file carries a `schema` integer
(incremented on any shape/contract change) and a `field_hints` map. Gate
your parsing on `schema`, and on `field_hints` for per-field semantics.
`7`→`8`: **added `artist_bio`** — the MAIN artist's own description as
published on the venue's site (nullable free string, ≤2000 chars; show
records are 19 keys now). `description` stays the SHOW's own blurb; where
a venue's page text is really the artist bio (bgc, foxoakland, greek,
brickandmortar, frost, regency, paramount, moore, neptune) it now lives in
`artist_bio` and `description` is null there.
`6`→`7`: **added `address`** — the venue's street address, confirmed once
when the venue was added and stable forever (top-level, 14 keys now).
`5`→`6`: **`multi_artist` is now derived centrally at build** —
true when the show record itself bills 2+ artists
(`headline_artists` + `support_artists` count ≥ 2), or the venue's source
explicitly flags a compound bill (a "&"/"and" co-headline billed as one
name, or a "(Multiple Artists)" pseudo-bill). Shape unchanged (show 18
keys, artist 8 keys); the change is value-consistency: venue-local rules
had drifted apart, values only gained `true`, none removed. Since `4`→`5`
the feed is upcoming-only and `field_hints` covers all 26 fields.

## Layout

```
manifest.json          venues: venue_id, file, city, metro, address, lat, lon,
                       updated_at, fetched_at, oldest_show_date, show_count,
                       sha256_16
<venue>/shows.json     venue, venue_id, venue_url, source_url, city, metro,
                       neighborhood, address, schema, field_hints,
                       scraped_at, count, shows[], stats
```

### manifest.json fields
| field | meaning |
|---|---|
| `generated_at` | when this manifest was written (ISO 8601, UTC) |
| `venues[].city` / `venues[].metro` | geo tags (also inside the venue file) |
| `venues[].address` | **the venue's street address** — confirmed once when the venue was added and stable forever (safe to cache). `null` means not yet set |
| `venues[].lat` / `venues[].lon` | **flat decimal WGS84 coordinates** of the venue building — geocoded once when the venue was added and stable forever (safe to cache). `null` means the venue has no geo yet — treat as unknown, never as `(0, 0)` |
| `venues[].updated_at` | **when this venue's data was last refreshed** (= the file's `scraped_at`) |
| `venues[].fetched_at` | **exact instant the venue site was last crawled** (ISO, local tz; newer of the fetch stamp and the capture file's mtime; `null` if no capture metadata) |
| `venues[].oldest_show_date` | oldest show date in the file (the pre-rename meaning of `updated_at`; kept for old clients) |
| `venues[].sha256_16` | first 16 hex of the file's SHA-256 — verify before use |
| `venues[].value_domains` | the controlled vocabulary actually present in this file (see below) |

## Venue file: top level
| field | hint | notes |
|---|---|---|
| `venue` / `venue_id` / `venue_url` / `source_url` | string | identity. The six Belly Up Presents San Diego venues intentionally share `venue_url: https://bellyup.com` (group calendar) |
| `city` / `metro` / `neighborhood` | string \| null | geo tags; `metro` is one market value ("San Francisco" / "San Diego" / "Los Angeles" / "Portland" / "Seattle") |
| `address` | string \| null | **the venue's street address** — confirmed once when the venue was added; stable forever (safe to cache). `null` = not yet set |
| `schema` | int | **8** — the contract version this file speaks |
| `field_hints` | object | per-field controlled-vs-raw contract (below) |
| `scraped_at` | date | **the date the venue site was actually fetched** (not the build date; falls back to build date only when no capture metadata exists) |
| `count` | int | `len(shows)` |
| `shows` | array | sorted ascending by date; no duplicates within a file |

## Venue file: show record (19 keys, every show)
| field | hint | vocabulary |
|---|---|---|
| `event_type` | **controlled** | `music` \| `comedy` \| `film` \| `other` \| null |
| `needs_review` | bool | bill-level flag (e.g. 3+ co-headliners); **independent** of artist `flagged` in stats |
| `headline_artists` / `support_artists` | artist[] | see below |
| `multi_artist` | bool | derived at build: `headline_artists + support_artists >= 2` OR venue compound-bill flag ("&"/"and" co-headline as one name); never a venue-local guess |
| `show_title` | free string \| null | tour/show name when billed separately |
| `presenters` | string[] | "X Presents" |
| `set_format` | free string \| null | "Live + DJ" style |
| `date` | date \| null | `YYYY-MM-DD` |
| `doors` / `show_time` | **free string** \| null | canonicalized to `H:MM pm` **when parseable** (e.g. the venue's `7 PM` and `8:00PM` both become `8:00 pm`); unparseable text passes through verbatim |
| `ticket_link` | free string \| null | usually a URL, but some venues publish button text ("Buy Tickets"); sniff `http` if you need URLs only |
| `ticket_status` | **free string** \| null | case/separator duplicates are folded (`On Sale`→`on sale`, `on-sale-soon`→`on sale soon`); all other wording is the venue's raw text. Observed: `on sale`, `sold out`, `not on sale`, `on sale soon`, `coming soon`, `waitlist`, `moved`, `cancelled`, `off sale`, `LEARN MORE`, `postponed`, `presale`, `Get Tickets` |
| `event_page` | string \| null | the venue's own page for this event; **null** for calendar placeholder rows (a promoter listing with no detail page — e.g. bellyup "Private Event"). Never dereference without a null check. |
| `room` | free string \| null | multi-room venues |
| `age_rating` | **free string** \| null | the venue's own text, verbatim (15+ spellings of the same concept exist: `all ages` / `All Ages` / `All ages` / `5 and Over` …) — normalize client-side if you need a fixed set |
| `note` / `description` | free string \| null | `description` = the show's own blurb, verbatim |
| `artist_bio` | free string \| null | **the MAIN artist's own description** from the venue's site (≤2000 chars); null when the site doesn't publish one. Distinct from `description` — don't coalesce the two |

## Artist record (8 keys, **always all present** — one shape)
| field | hint | meaning |
|---|---|---|
| `name` | string | as billed |
| `apple_music` | url \| null | Apple Music artist link — **present iff a confident match was found** (this is the found/not-found signal) |
| `spotify` | url \| null | Spotify artist link |
| `confidence` | number \| null | Apple match confidence: `null` = match not attempted (film/director names, censored acts), `0.0` = attempted, no match, else `0–1` |
| `matched` | string \| null | the catalog artist name the link resolves to (retained for below-floor near-misses too) |
| `apple_label` | free string \| null | Apple review label (`close match: X`, `compound bill — links to A only`, `no confident match …`) |
| `spotify_label` | free string \| null | Spotify review label, same styles |
| `spotify_source` | **controlled** \| null | `venue` (venue page published it) \| `api` (Spotify Web API lookup) \| `feed` (venue's structured feed) \| null (no link) |

## stats (uniform in every file: `event_types`, `apple_music`, `spotify`)
| block | identity clients may rely on |
|---|---|
| `event_types` | `{music, comedy, film, other}` — **all four keys always present**, zeros included. Un-typed shows count in none |
| `apple_music` | per **unique** artist (deduped case-insensitive on name): `found == exact + close + flagged`; `unique_artists == found + not_found`. `exact` = conf 1.0; `close` = conf < 1.0, no label; `flagged` = carries an `apple_label` (human should eyeball). `flagged` is match-quality only — NOT the same thing as show `needs_review` |
| `spotify` | per unique artist: `linked == venue + api + feed`; `shows_with_link` = shows where **any** billed artist has a link |

## Semantics worth knowing (deliberate decisions, not accidents)
- **Link presence IS the match signal.** An artist has an Apple Music link
  iff a confident catalog match was found (below the 0.80 link floor it is
  honest null + an `apple_label`). An artist with no Apple link may still
  carry a Spotify link — for "does this act have *any* link", test
  `apple_music != null || spotify != null`. (Counts are
  approximate — the nightly feed keeps growing; `manifest.json` + each file's
  `stats` block are the authoritative totals.)
- **No derivable convenience fields.** The feed carries no `date_label` (was
  a pre-formatted date — derive `"Www YYYY-MM-DD"` from `date`) and no
  `match_label` (was the `apple_label`/`spotify_label` join — join
  client-side if you want one display string). Everything in the file is a
  *source* of truth, not a projection of another field.
- **Upcoming-only retention (schema 5).** Shows whose `date` is strictly
  before the build date are **dropped** at build time; the feed is a
  "what's coming up" listing, not a history. A show dated today counts as
  current; a show with no date is kept. `stats` is always recomputed from
  the shows actually in the file, so `stats.*` never counts artists that a
  client cannot see.
- **Free strings stay raw.** `description`/`note`/`artist_bio` keep the venue's
  own wording (including its interior punctuation style); we only strip
  capture artifacts (trailing whitespace, stray nbsp); `description` is
  hard-capped at 1000–1600 chars per venue and `artist_bio` at 2000 centrally
  (mid-word tails are intentional — don't treat them as truncation bugs).
- **Controlled vs raw.** The `field_hints` map says which fields are
  controlled (safe to `switch` on) and which are raw venue strings
  (normalize client-side). The manifest's `value_domains` lists the controlled
  values actually present in each file.
- **A show can appear under two venues.** E.g. strongboi 2027-03-09 is listed
  by both Castro and The Independent: the Independent's page is a
  TicketMaster embed for the Castro show (`MOVED TO CASTRO THEATRE`), so both
  files legitimately carry it — same ticketing event, two calendars.
- **Off-season venues are valid at zero.** `frost` (Stanford) has no winter
  calendar: `count: 0`, zeroed stats.
- **Music-only venues drop non-music rows.** The Castro books film, comedy,
  and spoken-word alongside concerts; its build skips non-music rows, so its
  `shows.json` carries `event_type: music` only (the `stats.event_types`
  block still carries all four keys, zeros included). A client reading the
  feed as a music listing gets the right rows from this venue.

## Value domains (schema 5+)
Controlled vocabularies actually in the feed right now (the manifest carries
a per-file `value_domains`; these are the union):

| field | domain |
|---|---|
| `event_type` | `music`, `comedy`, `film`, `other`, null |
| `ticket_status` | `on sale`, `sold out`, `not on sale`, `on sale soon`, `coming soon`, `waitlist`, `moved`, `cancelled`, `off sale`, `LEARN MORE`, `postponed`, `presale`, `Get Tickets` (free string — new venue wording passes through) |
| `doors` / `show_time` | `H:MM pm` when parseable; other venue text verbatim |
| `age_rating` | free string (raw venue text) |
| `artist.confidence` | null / 0.0 / fractional 0–1 |
| `artist.spotify_source` | `venue`, `api`, `feed`, null |
| `metro` | `San Francisco`, `San Diego`, `Los Angeles`, `Portland`, `Seattle` |

## Schema history
- **1** — original 19-venue shape; 8/7-key artist split.
- **2** (2026-10-23) — uniform 10-key artist; stats `needs_review` → `flagged`;
  manifest `updated_at` = refresh date (`oldest_show_date` kept); `field_hints`
  added.
- **3** (2026-10-23) — removed the per-artist `found` key (redundant with
  `apple_music`).
- **4** (2026-10-23) — removed `date_label` (show) and `match_label` (artist);
  both are pure projections of other fields. Shows are now 18 keys, artists
  8 keys.
- **5** (2026-10-24) — **upcoming-only retention**: shows whose date is
  strictly before the build date are dropped at build time (the feed is a
  "what's coming up" listing, not a history; a show dated today is kept, a
  no-date show is kept). `stats` is now always recomputed from the file's
  actual shows, so every `stats` number describes exactly what the client
  can see. Also: `field_hints` now covers all 26 fields (was 20; added
  `event_page`, `headline_artists`, `support_artists`, `multi_artist`,
  `presenters`, `artist.name`), and `event_page` is documented nullable.
  Show records remain 18 keys, artists 8.
- **6** (2026-11-05) — **`multi_artist` derived centrally**: 14 venue-local
  rules had drifted apart semantically. Now uniform — true when a show bills
  two or more distinct artists (headline + support, after dedupe) or the
  venue flagged a compound bill — computed once in `common/build.normalize()`.
  Value-consistency change only: shape unchanged (13/18/8), no show lost a
  flag. `cancelled` also joined the observed `ticket_status` values (live
  status buttons carry it).
- **7** (2026-11-11) — **added `address`** (top-level): the venue's street
  address, confirmed once when the venue was added (from the venue's own
  site footer/contact or the geocoding source). Stamped from the registry
  at build; stable forever. Feed files are now 14 keys (was 13). Also
  exposed in `manifest.json` as `venues[].address`.
- **8** (2026-12-09) — **added `artist_bio`** (show record): the main
  artist's own description, as published on the venue's site, null when the
  site has none. Kept SEPARATE from `description` (the show's own blurb):
  venues whose page text was really an artist bio had its `description`
  value MOVED to `artist_bio` (bgc, foxoakland, greek, brickandmortar,
  frost) and the rest of the fleet fills it from fresh sources (regency,
  paramount, moore, neptune). Show records 19 keys (was 18); `field_hints`
  27 keys (was 26); top level stays 14 keys.
