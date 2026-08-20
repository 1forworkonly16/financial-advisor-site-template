# 07 — Financial advisors

**Donor:** `architecture/` — HousePlan (an AI floor-plan SaaS product site), cool recolour
**Register:** unhurried, plain-spoken, institutional. The opposite of a bank's
marketing site.

Shares the donor with **02 custom home builders**. They are genuine opposites,
and the split is driven by the niches rather than by a distinctness rule:

| | 02 builders | 07 advisors |
|---|---|---|
| Led by | Photography — a builder's pitch *is* photographs of finished houses | Type — there is no honest photograph of financial advice |
| Homepage photographs | Four, all large | **One**, plus the CTA card |
| Dominant moment | Full-bleed brown band carrying a very large photograph | Full-bleed slate band carrying one **statement** and the advice list |
| Numbered sequence | 01–04 build stages, a real sequence | **None.** There is no real order to how advice works |
| Ground / ink / accent | Cream `#f4f1ec` / brown `#2e2a27` / gold | Ivory `#f7f6f3` / slate `#23282e` / bronze |
| Display / body | Bitter / Schibsted Grotesk | IBM Plex Serif / IBM Plex Sans |
| Buttons | The donor's pill, with a layered shadow | **Squared, no shadow** |
| Opening hours | Not rendered at all | **Rendered**, with a conditional disclosure |

## What was taken from the donor

| Element | Donor | Here |
|---|---|---|
| Ground | Neutral `#f4f4f4`, white surfaces | Ivory `#f7f6f3`, no white surfaces, very light grain |
| Dark band | Two full-bleed brown bands over a darkened botanical photograph | One full-bleed slate band, **no photograph in it at all** |
| Type | Bitter + Schibsted Grotesk | IBM Plex Serif + IBM Plex Sans — one superfamily |
| FAQ | Accordion | Same, native `details`/`summary`: no JS, keyboard and screen-reader behaviour for free |
| Footer | Multi-column | Same, four columns, the fourth carrying office hours |
| Pill button | Brown fully-round pill, soft shadow | **Rejected.** Precision reads better than friendliness here, and 02 already owns the pill |
| Icon tiles, star carousel, alternating rows | — | All rejected, same reasons as 02 |

**On the type pairing.** IBM Plex Serif and Plex Sans are one superfamily rather
than two unrelated faces, which is a soft breach of "pair a display face with a
separate body face". It is kept deliberately: for this niche the coherence reads
as institutional precision rather than as a shortcut, and Plex Serif is austere
enough that it does not read as a serif version of the body text. If the client
disagrees, the fix is to keep Plex Serif and warm the body face; the two are
referenced only through `--ff-display` and `--ff-body`.

## The accent needed the opposite correction to 02

Both niches take a metallic accent off the same donor, and both needed the
accent split into two tokens — but the correction runs in opposite directions,
which is the useful part:

| | Mid value | On the light ground | On the dark band |
|---|---|---|---|
| 02 gold | `#bfa06d` | **2.1:1 — fails** | 5.7:1 ok |
| 07 bronze | `#8c6f4a` | 4.3:1 — marginal | **3.2:1 — fails** |

So 02 darkens its accent for cream, and 07 *lightens* its accent for slate:

| Token | 07 value | Used on | Ratio |
|---|---|---|---|
| `--c-accent` | `#b08d5f` | slate band, CTA card, footer, wordmark stripe | 4.8:1 on ink |
| `--c-accent-ink` | `#7a5f3e` | every link, arrow and mark on ivory | 5.5:1 on paper |

`_system/contrast.mjs` was written during this build and measures exactly this.
`verify.mjs` claims to check "sane contrast" in its header comment and does not
check contrast at all.

## Section list

Five content sections, sketched before any markup:

| # | Section | Shape |
|---|---|---|
| 1 | Hero | **Type only.** No photograph, so no crop to get wrong and no scrim to defend. The only eyebrow on the page. Facts folded into one line beneath |
| 2 | **The point of advice is that you understand it** | Full-bleed slate band: one statement, then the advice areas as two-column ruled rows in inverted type. The dominant moment, and it is typographic |
| 3 | How we work | Heading hanging left, three ruled rows stacked right. Not a three-across grid, and **not numbered** |
| 4 | Independent, and small enough to stay that way | Heading and prose in one column, then the homepage's single photograph |
| 5 | What people ask before the first meeting | Native `details` accordion, five questions |
| — | Reviews | Ruled strip, labelled |
| — | CTA | Slate card, copy left, photograph of a period building right |

Sections 3 and 4 were deliberately given different shapes after the first
sketch put both in the `.lede` grid — two consecutive sections with a heading
hanging left is the beginning of rule 1, even if it is not yet a breach.

## Type scale

Calibrated against the donor at its 1214px capture width, normalised to 1440
(×1.186). Two rounds.

| | Here | Donor (normalised) | Δ |
|---|---|---|---|
| h1 | 76.0px | ~48px | **+58%, deliberate** |
| h2 | 57.6px | ~68.8px | **−16%, deliberate** |
| h3 | 28.1px | ~28.5px | −1% |
| body | 20.2px | ~22.5px | **−10%, deliberate** |
| nav link | 15.6px | ~22px | **−29%, deliberate** |

The h1 is the largest thing in the family because this page has nothing else to
carry it. h2 comes down relative to 02 because the quieter register wants a
bigger gap between the statement and everything under it, and because Plex
Serif is narrower than Bitter and reads larger at the same size.

The first pass capped `.hero__head` at 24ch, which set the default tagline as
two comfortable lines and left the hero looking underweight against a 1,429px
band. Narrowing to 19ch breaks it to three and gives it presence — the size
never changed.

## Deliberately empty, and stricter than elsewhere

The testimonial slot is a **visibly labelled ruled strip**, as in every niche.

On top of the standing rules, nothing in `strings.json` states **a return, a
performance figure, an amount under management, a regulatory permission, a
qualification, or a length of trading**. `verify.mjs` catches
`N years / N clients / ★ / rated N`; it would not catch "£2bn under management"
or "FCA regulated", so those simply never get written. Every FAQ answer is
procedural and none quotes a number.

The copy is also careful not to promise commercial terms. It says charges are
set out in writing before you decide — which is how regulated advice works
everywhere — rather than inventing a free first meeting or a fee level.

## Data behaviour

| Absent field | Result |
|---|---|
| `logo` | Wordmark: initials in a slate square with a bronze foot-rule, name in Plex Serif |
| `tagline` | Niche default headline from `strings.json` |
| `city` / `region` | Hero eyebrow drops its location suffix |
| `address_line` | Hero meta, footer and contact page fall back to city + region |
| `phone` | Nav button becomes "Arrange a meeting" and links to the contact page |
| `email` | Mailto rows dropped from the CTA card, footer and contact page |
| `services` | Falls back to `defaultServices` (6 common advice areas) |
| service `blurb` | Looked up in `serviceBlurbs` by name, else `serviceBlurbFallback` |
| `service_area` | "Where our clients are" omitted entirely on all pages |
| `hours` | **Rendered.** Absent → the niche's sample hours, and the footer disclosure widens to `Design sample — placeholder photography and office hours`. An explicit `[]` drops the footer column, drops the contact-page block, **and narrows the disclosure back**. This is a small improvement on 03, which hard-codes the widened string and so over-discloses when hours are suppressed |

Verified against two fills: `sample.json` (6 advice areas, full address, service
area, default hours, rotation 0) and `sample-b.json` (49-character name, 7 areas
including two with no blurb mapping, no tagline, no logo, no address, no email,
no service area, `hours: []`, rotation pinned to 1). Both at 20/20 on all four
pages, 32/32 width combinations with no horizontal overflow.

## Images

**Five slots per rotation, not six** — `hero`, `about`, `p1`, `p2`, `p3`, `cta`
minus the hero, because a type-led homepage has no hero photograph and a sixth
image would ship unused inside every prospect folder under `--standalone`.
2.5MB for the niche.

**No people, by decision.** Financial-services stock is a minefield of
handshakes, suits pointing at laptops and charts. Rotation 0 reads
contemporary-professional; rotation 1 reads quiet-period. Both close on a
restrained landscape and a period building rather than on a person.

Rejected during selection, and worth recording because they are the obvious
picks: the grey strip-lit boardroom (reads insurance call centre), every
notebook-and-biro shot (reads stock mockup), and the peach sunrise over hills —
that last one *is* the pension-brochure cliché, and the two misty valleys that
survived are the muted blue-grey versions of it.

Four candidates were dropped after looking rather than reading alt text: a
"study" that turned out to have a bed in the frame, a study so yellow it fought
the ivory ground, and two IDs that returned blank images.

All alt text is **descriptive and non-possessive** — "An office interior", not
"Our offices". Stock photography must not be captioned as the prospect's own
premises, and alt text is a caption as far as a screen reader is concerned.
It also has to be true of both rotations, which rules out anything specific.
