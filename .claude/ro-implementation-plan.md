# ROTA — Rally Obedience Training App — implementation plan

A free, open-source, installable web app (PWA) for rally obedience training. The handler
always picks **one class — RO-Z, RO1, RO2, RO3, RO-V or FCI-ROB** — and the app deals
that class's exercise cards in random order, full screen, one at a time — no printing,
no shuffling a paper deck on the training field. Anyone can use it; there are no
accounts. Anything the app remembers is stored locally in the browser.

**The way it is used** (and what drives the UX): glance at the card on the phone, put
the phone into a vest pocket, perform the exercise with the dog, take the phone out,
next card. So every dealt sequence must be **performable in that order with a real
dog** (§5), and every card must be readable in one glance.

**Which cards a class contains:**

- **RO-Z, RO1, RO2, RO3** are cumulative — each higher class contains the cards of all
  lower classes plus its own (RO2 = RO-Z + RO1 + RO2 cards).
- **RO-V** (veterans) has its own explicit list drawn from all national classes.
- **FCI-ROB** contains only its own cards and never mixes with the national ones.

Source material: `podklady/` (downloaded from the author's Google Drive, **not
committed** — ~120 MB of PDFs; the Drive folder stays the source of truth).

| #   | Phase                                                          | Status        |
| --- | -------------------------------------------------------------- | ------------- |
| R0  | Scaffold (monorepo, tooling, CLAUDE.md)                        | ✅ 2026-09-27 |
| R1  | Content pipeline + national ruleset (CZ 2026)                  | ✅ 2026-09-27 |
| R2  | FCI ruleset                                                    | ✅ 2026-09-27 |
| R3  | Random cards mode (rule-aware dealing)                         | ✅ 2026-09-27 |
| R4  | Card catalogue                                                 | ✅ 2026-09-27 |
| R5  | PWA: offline + install                                         | ✅ 2026-09-27 |
| R6  | Deploy + open-source release                                   | ✅ 2026-09-27 |
| R7  | Competition-course generator                                   | ✅ 2026-09-27 |
| R8  | Quiz                                                           | ✅ 2026-09-27 |
| R9  | Voice: cards read aloud                                        | ✅ 2026-09-27 |
| R10 | FCI decks laid out on the field                                | ✅ 2026-10-19 |
| R11 | Hand-made course                                               | ✅ 2026-10-19 |
| R12 | Exercise animations                                            | ✅ 2026-10-22 |
| R13 | Animations: dog on the right, side steps, …                    | ✅ 2026-10-27 |
| R14 | National course plan on the field                              | ✅ 2026-10-27 |
| R15 | Animations: the dog on the right                               | ✅ 2026-10-28 |
| R16 | Course walked through in animation (RO-Z, RO1)                 | ✅ 2026-10-29 |
| R17 | Animations: leave, recall, jumps + walkthroughs RO2, RO3, RO-V | ✅ 2026-10-30 |
| R18 | CNDC (several cards at one station)                            | ⏳            |
| R19 | FCI animations + walkthrough                                   | ⏳            |
| R20 | Card details offline from one page                             | ✅ 2026-11-04 |
| R21 | Regulations as data (edition, card identity, languages)        | ✅ 2026-11-04 |
| R22 | Regulation 2027 (shared by CZ and VDH)                         | ⏳            |
| R23 | National 2026 / 2027 switch                                    | ✅ 2026-11-06 |
| R24 | German UI                                                      | ⏳ VDH        |
| R25 | VDH content (+ FCI in German)                                  | ⏳ VDH        |
| R26 | Offline packs per regulation                                   | ⏳ if needed  |
| R27 | Launch in Germany                                              | ⏳            |

> **Order:** R3 is built before R2 so the national classes are usable end to end first;
> FCI plugs into the same dealer afterwards.
>
> **Keeping this current:** tick the checklist items as they land and the phase to ✅
> with a date when it ships. A phase or item that turns out to be a bad idea gets ⏭️ plus
> the reason — the record of why we didn't is worth as much as the record of what we did.

## 1. Decisions

**D1 — Same stack as Malibo and Zkofno, minus the backend.** Bun workspaces monorepo,
Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui v4 on
`@base-ui/react`, Zod 4, lucide icons, Prettier + ESLint + lefthook, `bun test`. **No**
database, tRPC, auth or e-mail — the content is static. The monorepo layout leaves room
to add `packages/db` + tRPC later exactly as in Malibo if something ever needs a server.

**D2 — No accounts; local storage only.** Last used settings, and later anything like
"cards I struggle with", live in `localStorage` behind one small typed module
(`lib/storage.ts`, Zod-validated, versioned key, falls back to defaults on bad data).
Nothing personal is sent anywhere. ~~No analytics.~~ **Changed 2026-09-28:** the author
wants to know how many people use ROTA, so a cookieless counter (GoatCounter,
`lib/analytics.ts`) sends the visited page — a deck or course by class only — the
referrer, the screen width and once per launch whether it runs from the home screen.
Nothing is stored on the device, hence no consent banner; the About page says so.
**Changed 2026-10-20:** script errors are reported to the same counter (`lib/error-report.ts`)
— the error, where it happened and the **full** page address, a deck's seed and position
included, so the error can be repeated (an installed app "opened but did nothing" for a
handler and could not be reproduced). The address holds no personal data; the About page
says so. **Changed 2026-10-21:** feedback goes to a Google Form, sent only when the user
submits it — the page address, version and device prefilled in plain sight (R6).

**D3 — Static output.** With no server features the app builds with `output: 'export'`
and is served as static files (small nginx/Caddy image, or any static host).

**D4 — Content is data in TypeScript, images are generated from the PDFs.** Card
definitions — including the sequencing metadata of §5 — live in `packages/content` as
typed, Zod-validated TS modules; card images are cut out of the official card PDFs by a
reproducible script (§4) and committed as webp. The PDFs themselves are not committed.

**D5 — Open source, non-commercial, official card graphics.** The code is published
under an open-source licence (MIT unless decided otherwise). The app shows the official
cards — the ones a handler sees at a competition — and its About page credits the
regulations and card sources and states it is an unofficial training aid. Laminated
decks of the same cards are sold commercially, so a free training app is not a concern.

**D6 — Czech UI, informal address (tykání)**, genderless phrasing where the reader is
unknown. Code, comments and docs in English. Strings in `apps/web/src/i18n/cs.json`
(i18next, as in Malibo) so a second language stays possible for FCI-ROB.

**D7 — Mobile first, glanceable.** Phone in one hand on a training field: huge card, big
tap targets, swipe, screen kept awake (Wake Lock API), portrait and landscape, readable
in sunlight (the cards are white — no dark card background).

**D8 — A dealt deck is always performable.** Dealing is a constrained random process,
not a plain shuffle: the rules of §5 are encoded as card metadata, the dealer only
produces sequences that satisfy them, and an **independent validator** checks every
sequence in tests.

## 2. Content model (`packages/content`)

```ts
type RulesetId = 'CZ' | 'FCI'
type ClassId = 'RO-Z' | 'RO1' | 'RO2' | 'RO3' | 'RO-V' | 'FCI-ROB'

type Ruleset = {
  id: RulesetId
  name: string // "Zkušební řád RO v ČR", "FCI Rally Obedience"
  validFrom: string // ISO date of the regulation version
  source: { title: string; url?: string }
}

type RoClass = {
  id: ClassId
  ruleset: RulesetId
  name: string
  course: {
    // composition rules — R3 defaults, R7 generator
    minCards: number
    maxCards: number
    leash: 'allowed' | 'off-leash'
    supplementary: string[] // allowed D0 cards: D0a–d, RO-V only D0a + D0c
    notes?: string[]
  }
  cardCodes: string[] // full, explicit list (cumulative lists expanded at build time
  // by a tested helper, never derived from code ranges at runtime)
  newCardCodes: string[] // the cards this class adds (for "only new cards")
}

type Card = {
  code: string // 'Z-001', '1-101', 'D0a', FCI '101'
  ruleset: RulesetId
  kind: 'exercise' | 'start' | 'finish' | 'supplementary'
  exerciseType?: 'A' | 'B' | 'AB' // A = static, B = dynamic, AB = decided by the D0 card
  points?: 1 | 2 | 3 | 4 // FCI only
  nameCs: string
  nameEn?: string // FCI only
  descriptionCs: string
  subParts?: { text: string; mainExercise: boolean }[] // national "Dílčí část / Hlavní cvik"
  sequencing: CardSequencing // §5
  image: { full: string; thumb: string }
}
```

### National ruleset — `2026nzr-ro-cz-final.pdf` (Zkušební řád RO v ČR, 2026)

- RO-Z = cards 001–032; RO1 = 001–125; RO2 = 001–232; RO3 = 001–327 (§5.4). Course
  sizes: RO-Z 15–18, RO1 18–20, RO2 20–22, RO3 22–24, plus start, finish and D0a–d.
  RO-Z/RO1 on or off leash, RO2/RO3 off leash. RO-Z contains no multi-part exercises
  (CNDC).
- **RO-V** (veterans, 8+ years, §5.4.5 + §8.1.2): 12 cards + start, finish, D0a, D0c,
  from an explicit list across all classes; Z-016 and 1-110 are "pouze jako poslední
  karta".
- Descriptions and sub-part tables: Příloha 1 (§8.1.1.1–8.1.1.5); types A / B / "A nebo
  B" (§8.1.1).
- Images: `RO-Z.pdf` (40 pages: start, finish, D0a–d, Z-001…Z-032 + execution diagrams of the spirals Z-018 and Z-019, shown in the card detail),
  `RO1.pdf` (25 = 1-101…1-125), `RO2.pdf` (32 = 2-201…2-232), `RO3.pdf` (27 = 3-301…3-327).
  One card per landscape A4 page, raster ~3500 × 2500 px, the code printed top right.

### FCI ruleset — `ouk-cz-fci_ro_regulations_and_guidelines_01-02-2025.pdf`

- Czech translation of the FCI international rules (valid from 1 Feb 2025); **one
  class**. Cards 1xx–4xx grouped by point value (1–4), Czech descriptions in §5, English
  names on the cards.
- Course (§3.5): 18–20 cards + start and finish; ≥ 7 four-point and ≥ 5 three-point
  cards; one card at most twice; the plan states the dog's starting side.
- Images: `RO-FCI.pdf` (96 pages, vector; includes an overview page and "N POINT(S)"
  divider pages to skip). The text layer carries the card number, so page → code mapping
  is read, not assumed.

### Out of scope

`cz-25-09-2024-obe-reg-cob-cz-2025-ok-opr_2.pdf` is the FCI **Obedience** (not rally
obedience) regulation — not used.

## 3. Class selection and options

A single choice of class — RO-Z, RO1, RO2, RO3, RO-V, FCI-ROB (the ruleset follows from
the class) — then:

- **which cards:** the whole class (default) or **only the cards new in this class**
  (RO1–RO3; for learning a new level);
- **how many:** all, or N (default = the class's max course size);
- **equipment I have with me:** cones / bowls / jump — cards needing missing equipment
  are left out (default: none checked, i.e. field practice with nothing but the dog);
- **starting side of the dog:** left (default) / right / random — a national start can be "na pravou ruku", FCI states it on every course plan;
- **show description under the card** — default off.

Last used options are remembered (D2).

## 4. Card image pipeline (`scripts/cards/`)

Reproducible, re-run whenever a PDF is updated:

1. Render/extract each page (`pdftoppm` / `pdfimages`, poppler) from `podklady/`.
2. Trim the white margin, normalise to the card's aspect ratio.
3. Map page → card code: national from the known page order, **checked** against the code
   printed on the card (OCR of the top-right corner or a manual review sheet); FCI from the
   PDF text layer.
4. Write `apps/web/public/cards/<ruleset>/<code>.webp` (full, ~1600 px wide) and
   `…/thumb/<code>.webp` (~400 px). Size budget ≤ 25 MB total — everything is cached
   offline (R5).
5. Emit a contact sheet (HTML) of all cards with their codes for a human review pass.

Descriptions and sequencing metadata are extracted from the regulations' text
(`pdftotext -layout`) by a helper script into draft TS, then **proofread by hand** —
PDF extraction mangles line breaks and tables, and a wrong rule is worse than none.

## 5. Performable sequences (D8)

A random shuffle can produce orders that cannot be performed as written. From the
regulations:

**National (CZ 2026)**

- **Supplementary cards.** 14 exercises end with the dog in front of the handler and
  "K tomuto cviku je třeba přidat doplňkovou kartu D0a–d" (e.g. Z-014 Předsednutí). They
  are always dealt **together with one D0 card**, shown on the same screen (as on a real
  course, where D0 sits right next to the main card). D0a/b end static (type A), D0c/d
  dynamic (type B); RO-V only D0a and D0c. D0 cards are never dealt on their own.
- **Pace.** Slow (Z-015) and fast (Z-016, and 1-110 "rychlé tempo ze sedu") pace hold
  "until another exercise changes it (static exercise, pace change, finish)". Normal pace
  (Z-017) only makes sense after slow or fast pace; the same pace twice in a row is
  meaningless.
- **Leave → follow-up.** Cards where the dog is left behind and the handler walks on
  (2-211, 2-212, 2-218, 3-301, 3-307, 3-310–3-312, 3-314, 3-324) say "Další cvik v
  parkuru musí být vybrán z těchto karet: …". The next card must come from that list
  (`nextOneOf`), and the listed recall / return cards (2-213–2-216, 3-302, 3-308, 3-309,
  3-319–3-322) are **never dealt on their own** (`onlyAfterLeave`). Codes outside the
  dealt class are ignored (RO2 decks never contain 3-3xx follow-ups).
- **After a static exercise.** 2-218 and 3-314 ("z poslední pozice") must follow a card
  that ends static (`afterStatic`).
- **Dog's side.** §4.2: "Psovod vede psa standardně po své levé straně, pokud není řádem
  nebo rozhodčím stanoveno jinak" — so only a card or the judge (a start "na pravou
  ruku", marked "R") sets it. The side-change cards 1-123–1-125, 2-232, 3-325–3-327 switch
  it ("Strana vedení je změněna", 1-125), and příloha 2 penalises "Pes svévolně změní
  stranu u nohy" and "Provedení cviku na špatné straně u nohy" — so a change **holds
  until another card changes it**. Nothing requires ending on the left; the team goes to
  the finish on its current side (also confirmed by the author, 2026-09-27). The dealer
  tracks the side (`sideChange`) and shows it, the finish included.
- **D0 ends on the left.** All D0a–d bring the dog "u levé nohy" (p. 17, `endSide:
'left'`); the dealer ignored it, so a deck from a start "R" showed "pes vpravo" even
  after a předsednutí with D0a (handler feedback, 2026-10-19).
- **Right-hand stretches on a course** — not in the regulation (which even writes Z-010,
  1-116, 3-319, 3-320, 3-322 for either side) but in the judges' guidelines,
  `ro-smernice-pro-posuzovani-2025.pdf` (Klub Obedience CZ, in `podklady/`, from
  obedience.cz), §1.2.3–1.2.5 (p. 6–7):
  - RO1: one of 1-123–1-125, "povolena pouze JEDNA změna strany" — a start "R" to the
    first card (which changes the side), or the last card to the finish.
  - RO2: that, plus one change mid-course whose next exercise changes straight back; or a
    start "R" to the first card and the last card to the finish. Nothing else.
  - RO3: the same with a start "R" up to card 2, the change to the finish on the
    second-to-last card at the earliest, and at most one exercise on the right mid-course
    (return-to-dog cards excepted — the dealer simply never puts a leave card there).
  - RO-Z, RO-V: no side-change cards; the guidelines say nothing. A start "R" is fine in
    RO-Z (author, 2026-10-19): the dog stays on the right until a D0 card brings it to
    the left leg — no pattern applies, `course.rightHand` stays unset.

  Only **competition courses** follow them (`course.rightHand`; the dealer plans the
  change positions up front in `deal/side-plan.ts`, the validator re-reads them off the
  sequence). On the right a course deals no D0 exercise — the D0 would take the dog back
  to the left, a change the patterns do not allow. Training decks keep only the
  regulation: a whole class does not fit these patterns (RO1 has three side-change cards).

- **More course rules from the same guidelines** (competition courses only, tracked while
  dealing by `deal/course.ts`, re-checked by `validateDeck`):
  - **Repeats** (§1.2.1, p. 5): every card once, follow-ups and D0 cards included —
    except D0a–d twice, Z-001/006/007/008/009/011/012/017/028/029 three times, Z-014 four
    times in RO-Z (`course.repeats`). The "třikrát" list repeats D0a–d, a leftover: the
    regulation's minimum card set (§5.4, p. 11) has two of each D0, three of the ten.
  - **Required exercises** (§1.2.2–1.2.6, p. 6–8, `course.required`), e.g. RO2 a recall
    2-213–2-216 (so a leave card before it), a jump, a turn, a stand and two more RO2
    cards. Each requirement takes a different card (the validator matches them
    bipartitely — 2-225 is a turn and a stand but counts once). The dealer prefers cards
    that fill a missing one and only deals those once the remaining positions just cover
    them, like the FCI point mix. RO-V's list names 1-114/1-115, which are not RO-V cards.
  - **RO-Z about 50/50 static and dynamic** (§1.1.1, p. 2, "v podstatě"): within one of
    half (`course.staticShare`); for "A nebo B" cards the D0 card is chosen to keep it.
  - **CNDC limits** (§1.1.1, §1.1.6): only with the setup's switch (R18) — then the class's
    limits, a group with a change of direction starting with one; otherwise every card is
    its own station.

- **Last card only.** RO-V: Z-016 and 1-110 only as the last card.
- **Tracked changes in the PDF.** The 2026 regulation was published with struck-through
  text still in it; `pdftotext` returns deleted and new wording side by side. Found with
  `scripts/content/strikethrough.py` and removed during proofreading — among them two
  follow-ups of 3-311 (p. 55).

**FCI-ROB** (Czech translation, valid from 1 Feb 2025 — it also has tracked changes)

- **Placement letters.** The (A)/(B)/(C)/(D) after an FCI card name is _where_ the
  exercise is done (§4.3: left of the card, in front of it, at the recall cone, jumps),
  not the national static/dynamic type — stored as `placement`.
- **Pace.** "Pouze plynulé jednobodové cviky (cviky 105-113) mohou být prováděny v
  pomalém nebo rychlém tempu" (p. 19); the pace "musí být dodrženo, dokud jej nezmění
  karta s novým tempem nebo dokud tým nedosáhne karty Cíl" (p. 15). The sentence that
  _always_ required 118 after slow/fast pace is struck through, so another pace card may
  follow directly. Class flag `paceCompatibleOnly`, card flag `paceCompatible`.
- **Dog's side.** 310–316, 405, 406 change it ("Tímto cvikem se mění strana vedení
  psa"); ten cards end with "Návrat k vedení po levé straně" (`endSide: 'left'`); 417
  only with the dog left and ends right, 418 the mirror (`sideOnly` + `endSide`).
- **Leave → optional recall.** 319, 408, 409 leave the dog; a recall card 321–323,
  421, 422 _may_ follow ("Tato karta může být použita pouze po kartách 319, 408 a 409"),
  otherwise the recall at a cone is part of the exercise (`mayBeFollowedBy`); recall
  cards are never dealt on their own.
- **Repetition.** "Jednu kartu lze v jednom parkuru použít maximálně dvakrát"
  (`maxRepeats: 2`; main cards are dealt at most once anyway, recall cards can repeat).
- **Point mix** (≥ 7 four-point, ≥ 5 three-point) is a competition-course rule — R7.

**FCI field layout (R10).** A sequence can be valid card by card and still walk the team
off the field — five "straight on" cards in a row (user feedback, 2026-10-19). FCI decks
are therefore laid out on the field while they are dealt:

- Field 20 × 20 m (§3.3, "minimálně"), or 20 × 30 m chosen in the setup (`course.fields`,
  `pole=20x30` in the URL; upright for a phone screen) — judges often have more room, and
  the FCI Rally Obedience HUB's course planner starts at 30 × 20 m (author, 2026-10-22).
  The start anywhere on an edge, facing in. The course — where the team walks and works,
  steps back, its equipment — keeps 0.5 m inside the edge; **a card may stand over it**
  (author, 2026-10-22: "popisky mohou přečnívat přes okraj prostoru, samotná dráha parkuru
  ale nesmí"). Until then everything kept 1 m clear, the cards' stands included, which
  made 20 × 20 m much tighter than it is (and dealing ~2× slower).
- Cards "přibližně 3-5 m" apart (§3.5), measured from where the previous exercise ends;
  the recall cone 5 m ahead of the card and the next card 5 m past it (§3.5, §4.8);
  recall cards at their stated distance straight ahead of the leave card (3–5 m, 421: 8 m).
- Each card's `geometry`: its turn (107/108: 180–270°), where the team leaves it, and its
  cones, bowls and jumps; jumps on the dog's side, at most two per field (§3.5).
- **The direction changes only on the cards** (author, 2026-10-21; §3.5: "Cviky musí být
  umístěny přirozeně ve směru postupu týmu"): between two cards the team walks straight on
  the way the exercise ends. ~~Free 90°/45° corners between cards~~ — first at the card,
  then 1–3 m on (2026-10-20) — still read as wrong turns on the plan ("pokaždé to netrefilo
  směr", a handler, 2026-10-20/21). After a turn about on the spot (307, 308, the recall
  cards, …) the team walks back 1–3 m beside its way in, on the side it turned, drawn as a
  hairpin; the recall cards turn about either way (the regulation does not say).
- Without free corners a course fits a 20 × 20 m field only with some search: the dealer
  takes cards back on a dead end (`BACKTRACKS`), prefers cards that change direction when
  the way ahead is short (`FieldPlanner.runway`) and a place with room to go on — ~25 ms
  a course, none of 3 000 short. Only decks up to one course (20 cards) are laid out: a
  second field dealt from what the first one left ran out of cards that change direction
  (rounds of 3–5 cards), so longer decks go without a plan (author, 2026-10-21) — as
  does a training deck that fits on no field (not seen in tests).
- Steps back (305, 306, 412, 413) keep 1.5 m clear of the other exercises, their cards and
  equipment — a deck stepped back through the previous card — and the team walks on from
  the card, so the next one is measured from there. Cards stand where
  §4.3 puts them (A: right of the team, B: ahead) and stay ≥ 3 m apart; equipment ≥ 1.5 m
  from other exercises (§3.5: not "nepřiměřeně" close to other cards).
- After the recall cards 321–323, 421, 422 ("Psovod se otáčí čelem vzad … tým pokračuje
  vpřed") the team carries on in the reversed direction — **confirmed** on four judges'
  course plans (2024–2025, incl. the 2025 World Championship), which also follow nearly
  every leave card with a recall card; the dealer now does so three times in four
  (`FOLLOW_UP_SHARE`, as on the catalogue's courses below).
- The field plan is drawn like those plans: 1 m grid labelled every 5 m, card images
  turned to face the team, numbers in circles, cones as red dots. Two of the four plans
  use a 30 × 20 m field.
- ~~National classes are not laid out: one station can hold several exercises there.~~
  Since R14 they are, each card its own station (below).

**National course plan (R14, 2026-10-27).** The same planner lays national decks and courses
out (`course.fields`), each card its own station — the regulation and the guidelines allow
it; CNDC (R18) joins later. The author's choices: the field 20 × 30 m as the regulation
recommends ("cca 20 x 30 m", p. 7) and 20 × 20 m on request; straight on between the cards
as for FCI (the regulation lets the handler adjust the way, "Parkur nemusí být postaven v
přímých osách", but the guidelines want it "plynule v přímém směru", §1.1.3); training decks
up to a course laid out too.

- Each card's `placement` (§5.3.1: left before the card, or before it for a change of
  direction or a side step) and `geometry` — its turn, where the team leaves, its cones and
  bowls, the card beside a line of cones — **read off its animation**; a web test
  (`figures-geometry.test.ts`) keeps the two in step. National geometry is not mirrored with
  the dog on the right: the card's turns and paths are its own.
- By hand from the regulation and Směrnice §1.1.2–1.1.4 for the cards not animated yet:
  follow-ups 4 m on from the leave card (3-308, 3-320, 3-321: 6 m), 3-301 and 3-302 180 cm
  to the side, the return to the dog (2-213, 3-320, 3-322) back to the leave card; jumps 5 m
  past the card and the next card 5 m past the jump (2-218, 3-314: the recall card 10 m on,
  3-314's 180 cm to the side); 1-107, 2-227 6 m and 3-323 8 m to the next exercise; the
  3-324 cone 5 m off at 60° with 3 m clear round it (at 45° the follow-up's stand was always
  too close to it); at most three jumps (an organiser must have "min. 3x", p. 10).
- The ways walked — between two cards and inside an exercise (a slalom, a figure eight,
  steps forward) — keep 0.75 m from other exercises, cards and equipment: "Dráha v uličce s
  kartami musí být široká nejméně 1,5 m" (§1.1.3). FCI layouts did not check it, so FCI
  decks stayed as they were (compared seed by seed with `main`) — until R19's walkthrough.
- RO2 and RO3 only on 20 × 30 m: their required jump did not fit 20 × 20 m often enough
  (RO3: one course in twelve without it).
- National courses now backtrack on the field like FCI (`NationalCourse.save/restore`), and
  the emptiest point of the field is kept up to date instead of recomputed (2.7× faster
  for RO3, FCI unchanged). An RO3 course takes ~60 ms (one in ten over 0.2 s), RO1 ~5 ms.
- Simplified: the spirals always leave turned the way animated (the regulation lets the
  next card decide). ~~The dog's way at a recall or a jump is not checked for obstacles~~ —
  checked since 2026-11-01 (R17): a dog called past another station's card in a walkthrough.
- **Walked through (R16, 2026-10-29)**, the plan had to hold for a team that really walks it:
  a D0 card now takes room of its own beside its main card (`d0StandOf`); the ways walked
  keep 1 m from card stands, D0 stands and equipment (`STAND_SPACING`; 0.75 m stays between
  stations) — at 0.75 m the dog brushed past them; exits are measured from where the
  exercise starts (side steps, steps back, the pace cards, 90° turns ending ahead and
  aside); spirals, slaloms and figure eights record their way round the equipment (`via`);
  after a turn about the way on first joins the line beside the way in (`wayTo`,
  `HAIRPIN_JOIN`), as the team walks it. FCI layouts unchanged (compared seed by seed with
  `main`) — until R19, when FCI courses got walked through too. The cost: RO3 courses ~1.6× slower to deal (median ~110 ms, one in ten over
  0.4 s, the slowest ~0.9 s), RO2 ~20 ms, RO-Z and RO1 ~5 ms.

**FCI courses like judges set them (2026-10-22).** The FCI Rally Obedience HUB's course
catalogue (https://rallyobedience.online/courses/, a public Google Sheet) lists ~200 real
FCI courses with their cards in order — 149 competition ones. Replayed through
`customDeckIssues`, 184 of 199 pass; most of the rest are transcription slips, but seven
set **the same card twice in a row** (308 308, 312 312, 406 406 on the Czech championship
2024): neither regulation forbids it (the national guidelines only limit how often, §1.2.1),
so a hand-made course no longer warns — national ones neither (author: "nemusíme být
přísnější").
Against them, ROTA's competition courses had a third of the leave cards (0.4 vs 1.34 a
course), half the jumps, rarely a slalom, never a repeat (judges: 0.38 a course), and far
too many turns (108, 415) — the 20 × 20 m field without free corners favours cards that
change direction.

- `scripts/content/fci-usage.ts` counts the cards (`course.judgesUsage`, only the counts are
  kept) and calibrates the dealer's weights per field (`course.dealWeights`): deal 300
  courses, compare each card's share with the judges', adjust, eight rounds — 0.20 → 0.08
  off on 20 × 20 m, 0.19 → 0.05 on 20 × 30 m (half the summed difference of the shares).
  A test fails when the planner drifts; then re-run the script.
- **Not a copy** (author, 2026-10-22: "trocha náhody"): each card's weight is drawn per
  course between an even deal and its calibrated weight (`USAGE_LEAN`).
- A competition course may repeat a card (at most twice, never twice in a row,
  `REPEAT_WEIGHT`) — about 0.4 a course. Training decks stay even, every card once.
- **Spread over the field** (author, 2026-10-22: "snaží se generátor vyplnit oblast?"): it
  did not — each card went 3–5 m on from the last, and a course wandered, leaving a corner
  empty (the biggest empty spot ~10.6 m in radius on 20 × 30 m, 6.3 m on 20 × 20 m). Now
  each card is weighted by how well its turn heads the team towards the emptiest point of
  the field (`FieldPlanner.towardsEmpty`, `SPREAD`): 7.9 m and 5.5 m. Courses only — in a
  training deck every card should come about as often, and a short deck would rarely
  start with a turn about.
- **No regressions** (author, 2026-10-22: the dealer was confirmed to work well): compared
  with `main` on the same seeds, national decks and courses are identical; FCI training
  decks are as even or more (fewer cards rarely dealt), all complete, laid out and valid,
  and ~5× faster. Looking only
  straight ahead for open way did less (9.5 m). A start near a corner or on a short edge
  would take it to ~7.2 m, but the start stays anywhere on any edge until decided.
- Where it stands (20 × 20 / 20 × 30 m; judges in brackets): leave cards 1.35 / 1.33
  (1.34), jumps 0.8 / 0.9 (1.0), slalom or spiral 0.35 / 0.49 (0.48); a recall card after
  only every other leave card (judges: three in four) — it needs a long way straight on.
  ~10–20 ms a course.

**Both:** no card twice in a row when dealt (variety; not a rule — a hand-made course may
have it); equipment filter (§3).

**Implementation.**

The metadata lives on each card as `sequencing` (`packages/content/src/schema.ts` is the
source of truth): `requiresSupplementary`, `pace`, `nextOneOf`, `onlyAfterLeave`,
`afterStatic`, `sideChange`, `lastOnly`, `equipment`; FCI adds `mayBeFollowedBy`,
`endSide`, `sideOnly`, `paceCompatible`, and the class flags `paceCompatibleOnly` and
`maxRepeats`.

- `dealDeck(class, options, seed)` — pure function, seeded PRNG, builds the sequence
  step by step over a small state (current pace, current side, used counts), drawing only
  from cards valid in that state, with bounded retry/backtracking. If the card pool is
  too small for the requested count, it returns fewer cards and says so.
- `validateDeck(class, deck)` — independent validator returning the list of broken rules.
- Tests: every rule has a unit test; a property test deals thousands of decks per class
  and option combination and asserts `validateDeck` finds nothing.
- Each metadata field is filled in during R1/R2 proofreading, citing the regulation
  paragraph in a comment where the rule comes from.

## 6. Random cards mode (R3) — the core of the MVP

- **Setup screen:** §3.
- **Deck screen:** one card full screen (main card + D0 side by side when paired); next /
  previous by swipe, tap zones and buttons; "3 / 20" progress; current pace and (FCI)
  dog's side shown as small badges; reshuffle; description toggle; wake lock on while the
  deck is open. Start and finish are not dealt as cards.
- The deck lives in the URL (class + options + seed), so a reload or a shared link
  reproduces the same order.

## 7. Card catalogue (R4)

All cards of a class with thumbnails; filter by class, "new in this class", type A/B,
FCI points, equipment; search by code or name. Detail = full image, description,
sub-parts, sequencing notes in plain Czech, classes that use it.

## 8. PWA (R5)

Web app manifest (name "ROTA", icons, `display: standalone`, theme colour), service
worker precaching the app shell, content and **all card images** so the app works fully
offline on a field. Tool: Serwist — verified in R0: bundle `sw.ts` with
`bun build`, then `@serwist/build` `injectManifest` over `out/` after `next build`.
Bundler-independent, no Next/Turbopack plugin. iOS has no install prompt: a one-time "Přidej si ROTA na
plochu" hint with the share-sheet steps (any iOS browser since iOS 16.4 — all are WebKit).

## 9. After the MVP (R7–R9)

**R7 — Competition-course generator** (`/trida/<class>/parkur`). A full course the way a
judge would build one: the class's course size (min–max, default max), all equipment,
start side stated, start → numbered cards (with their D0 cards) → finish. FCI adds the
point mix of §3.5 — **≥ 7 four-point and ≥ 5 three-point cards**. Only ~4 % of random
decks meet it by chance, so the dealer gets a `competition` option: candidates whose
points still have an unmet quota are drawn with more weight, and once the remaining
slots only just cover the missing cards, only those are allowed. `validateDeck` checks
the mix independently. The course lives in the URL like a deck (`parkur=1` marks the
competition rules), is printable (print stylesheet), shareable, and can be walked
through as a deck.

**R8 — Quiz** (`/trida/<class>/kviz`), two modes over a class's exercises:

- **Recall** — the card is shown; think what exactly to do; reveal name, description
  and sub-parts; answer "Vím" / "Nevím".
- **Pick** — the card is shown with three descriptions (the right one + two from the
  same class, preferably the same type or points); tap one, see if it was right.

Answers are counted per card in local storage (D2). The next card is drawn weighted:
unseen and often-missed cards come more often, mastered ones less. A short summary
("umíš X z Y") and a reset. Pure logic in `lib/quiz.ts`, tested.

**R9 — Voice.** With "Číst nahlas" on (setup option, remembered, and a toggle on the
deck screen), each new card's Czech name is spoken with the Web Speech API
(`speechSynthesis`, a `cs-CZ` voice when available): "Karta 3, Obrat vpravo za chůze." (a comma, not a full stop, after the number: "Karta 2." was read as an ordinal of the wrong gender, "karta druhý" — a handler, 2026-11-05),
with its D0 card, the pace and a side change announced when they change. The phone can
stay in the pocket for the name; the card is there when needed. The announcement text is
a pure, tested function; speaking only happens on a user's tap/swipe (iOS requires a
gesture for audio).

## 10. Open items

- ~~Own domain — not now~~ **`rotapp.cz`** since 2026-09-28 (rota.cz and rota.app were taken). Open: what to do with `rota.rock8cloud.app` — it keeps serving the app, because home-screen apps installed from it would stop updating behind a redirect (and local storage does not move to a new origin).
- English UI for FCI-ROB — later, i18n is ready (D6).

## 11. Checklist

### R0 — Scaffold

- [x] `git init`, `.gitignore` (incl. `podklady/`), Bun workspaces: `apps/web`, `packages/content`, `packages/eslint-config`
- [x] Next.js 16 + React 19 + TS, `output: 'export'`, Tailwind 4, shadcn/ui (base-ui), lucide, i18next with `cs.json`
- [x] Prettier (+ tailwind plugin), ESLint, lefthook, `bun test` wiring — same config as Malibo
- [x] Verify Serwist with Next 16 + static export (decides R5 approach) — works: `serwist` + `@serwist/build` `injectManifest` over `out/` after `next build`, no bundler plugin
- [x] `CLAUDE.md` with conventions (language policy, tykání, verification policy) pointing at this plan
- [x] README (what ROTA is, how to run, credits), LICENSE
- [x] CI workflow (format, typecheck, lint, test, build)
- [x] GitHub repository `konopi79/rota` — **private** until R6

### R1 — Content pipeline + national ruleset

- [x] Card image script: render, trim, webp full + thumb, contact sheet — `bun run cards:extract` (`scripts/cards/`); needs poppler + tesseract
- [x] National images extracted; page → code mapping verified against printed codes (OCR, 2-202 by eye) — 124 images, 3.5 MB
- [x] Content types + Zod schemas in `packages/content`
- [x] National classes RO-Z, RO1, RO2, RO3 (cumulative lists + new-card lists), RO-V (explicit list) with course rules
- [x] National cards: start, finish, D0a–d, Z-001…032, 1-101…125, 2-201…232, 3-301…327 — descriptions and sub-parts proofread (draft: `scripts/content/parse-cz.ts`; struck text: `strikethrough.py`)
- [x] National sequencing metadata (D0 pairing, pace, leave → follow-up, after-static, side change, last-only, equipment) with regulation references
- [x] Data-integrity tests (counts, images, codes, class lists, cumulative inclusion, rule consistency)

### R2 — FCI ruleset

- [x] FCI images extracted — rendered with **MuPDF** (the PDF does not embed its fonts; poppler draws empty boxes), page → code from the text layer; 91 images, 2.4 MB
- [x] FCI cards: code, points, placement, English name, Czech name + description (proofread; draft `scripts/content/parse-fci.ts`; this PDF has tracked changes too)
- [x] FCI-ROB class with course rules (18–20, off leash, max twice; point mix left to R7)
- [x] FCI sequencing metadata (pace + flowing 105–113, side changes, end sides, 417/418, optional recall cards after 319/408/409, max twice, equipment)
- [x] Data-integrity tests + validator unit tests for every FCI rule

### R3 — Random cards mode

- [x] `dealDeck` + `validateDeck` with seeded PRNG; unit tests per rule + property tests per class (`packages/content/src/deal/`)
- [x] Setup screen (class, whole / new-only, count, equipment, start side, description)
- [x] Deck screen: full-screen card, main + D0 pairing, swipe + tap + buttons, progress, pace/side badges, reshuffle
- [x] Description toggle, wake lock
- [x] Deck state in the URL (class + options + seed)
- [x] Last setup remembered in local storage (`lib/storage.ts`, tested)

### R4 — Card catalogue

- [x] List with thumbnails, filters (new-in-class, type A/B/D0 or FCI points, without equipment), diacritics-insensitive search — `/trida/<class>/karty`
- [x] Card detail (image, execution diagram, description, sub-parts, sequencing rules in words, equipment, classes, source page) — `/karta/<ruleset>/<card>`, all 215 prerendered
- [x] Main and minor parts (handler feedback, 2026-10-19): every sub-part labelled "hlavní" / "vedlejší" with what a missing one costs — main 10 points, minor 5 (Směrnice §3.3–3.4, p. 10), a repeat 5 (řád p. 16), so a repeat pays off only for a main part (`components/sub-parts.tsx`); also in the deck's description panel. 14 tables have no main part marked in the 2026 regulation (Z-003, Z-024, Z-032, 1-102, 1-107, 1-108, 2-210, 2-213, 2-221, 2-222, 2-227, 2-228, 3-304, 3-305 — checked on the rendered pages); the app says so instead of guessing, and a data test pins the list

### R5 — PWA

- [x] Manifest + icons (`app/manifest.ts`, icon drawn in `app/icon.svg`, PNGs by `apps/web/scripts/icons.ts`; square variants for iOS and maskable)
- [x] Service worker precaching shell, content and all card images (1 611 files, 17.6 MB) — tested offline on the production image by stopping the server: fresh page loads, a deck from its URL and card images all work. Tried on an iPhone by the author after the deploy (2026-09-27): works.
- [x] Favicon (2026-12-18, the author: "appka nemá svou favicon"): `app/icon.svg` was never linked — `metadata.icons` (set for the Apple icon) replaces the file convention, so no page had a `<link rel="icon">` and `/favicon.ico` was a 404. Now both listed in `layout.tsx`: the SVG and a `favicon.ico` (16 + 32 px, written by `scripts/icons.ts`) for browsers without SVG favicons; the author kept the app icon as it is over a simplified arrow
- [x] Install hint on the home screen until dismissed: iOS share-sheet steps (Safari, Chrome and the rest — all WebKit), Chrome/Android install button (`beforeinstallprompt`)
- [x] Installed app updates itself: iOS resumed the home-screen app from memory and kept an old version (found by the author, 2026-09-27) — now a check on every return to the screen, reload once hidden (`lib/sw-update.ts`, tested); build time at the bottom of `/o-aplikaci`
- [x] No blank page after an update (2026-10-22): a new version took over an open installed app, and the next navigation inside it ("Sestavit tréninkový parkur" on the author's iPhone) loaded the new build into the old scripts — a blank screen until the app was restarted; reproduced locally by swapping builds under an open page. Now the page is marked stale on takeover and every navigation loads a whole page: links (click capture), code (`navigate`), back/forward (popstate before the router's) — `lib/stale-page.ts`, tested; verified the same way
- [x] A plain reload shows a new version (2026-11-03, the author: "musím cmd+shift+r"): pages and their RSC payloads come from the network first, the precache only without signal or after 3 s (`sw.ts`); scripts, styles, card images stay precache-first. Tested on the production image: the new build on the first reload; with the server stopped, a deck from its URL, its card images and a link inside the app still load

### R6 — Deploy + open-source release

- [x] Dockerfile: Bun build → `nginx-unprivileged` serving `out/` on **port 3030**, security headers, `/healthz`, verified in CI
- [x] rock8.cloud service, HTTPS — live at https://rota.rock8cloud.app (2026-09-27; the first deploys failed on a rock8 registry outage, fixed by rock8 support)
- [x] About page (`/o-aplikaci`): unofficial training aid, sources and regulation versions, credits, privacy, offline, link to the repo
- [x] Ready for public: history checked (no PDFs, secrets or service IDs ever committed), README (live link, how to report a card error, MIT covers the code only — not the card graphics), CI `permissions: contents: read`, issue form "Chyba v kartě nebo pravidle"; GitHub: homepage + topics, `main` ruleset (no force push / deletion), Dependabot alerts, secret scanning + push protection, private vulnerability reporting (2026-09-27; the last three need a public repo — done right after the switch)
- [x] `konopi79/rota` made public (2026-09-27); the ruleset, secret scanning and private vulnerability reporting could only be switched on after that
- [x] Visit counter (2026-09-28): GoatCounter `rotapp`, cookieless, own `/count` requests instead of count.js (client-side navigation, decks counted by class only, launches from the home screen vs. browser), CSP allows `rotapp.goatcounter.com`, privacy texts and D2 updated (`lib/analytics.ts`, tested)
- [x] Error reports (2026-10-20): uncaught errors, rejected promises and a failed service worker install as GoatCounter events `chyba: <error> (<source>) @ <full page address>`, listeners installed before hydration, each error once and at most 5 per page load (`lib/error-report.ts`, tested); privacy texts and D2 updated
- [x] Feedback form (2026-10-21): no backend and no mail, so a public Google Form of the author's (no sign-in; Google mails a notice of each answer) opened with the page address, version and device prefilled (`lib/feedback.ts`, tested) — links on the home page, `/o-aplikaci#chyba`, the class setup, the catalogue and every card detail (kind "chyba v kartě" preselected), the editor (its course as a course link), the end of a deck and a course; the last page other than home and About is kept in `sessionStorage` and sent along ("předtím: …"), so a deck reported from the home page after training is still there; replaces the GitHub issue as the way to report a card error; privacy text updated
- [x] Own domain `rotapp.cz` (2026-09-28): Blueboard DNS (A + AAAA per rock8, DNSSEC), rock8 custom domains `rotapp.cz` + `www.rotapp.cz` with Let's Encrypt; `www` → 301 to the apex in nginx (an explicit `www` A/AAAA was needed — the rock8 challenge TXT under `www` stops the `*` wildcard from answering for it); guide, README, GitHub homepage point to `rotapp.cz`
- [x] Dependency updates (2026-11-18): `next build` stopped on a Next.js advisory (16.4.3; `SecurityFatalError`, exit 1 — a push to `main` would not have deployed), nothing had said so — Dependabot only raised alerts. Next.js 16.4.6, zod 4.6.7, sharp 0.35.5; updates by **Renovate** (`renovate.json`, since 2026-10-13): it had made no PR on any Monday since — every update sat in the Dependency Dashboard as "Awaiting Schedule", so the window `before 6am on monday` is most likely missed by the hosted app's runs; now `on monday` (lock file maintenance the whole first day of the month). Added from Zkofno: security PRs at once with a `security` label and OSV advisories, TypeScript held below 7, a three.js group. A Dependabot config tried the same day (it made a PR without `bun.lock`) was dropped and its security updates switched off; the alerts stay. Advisories left in dev tooling only (shadcn CLI, eslint, @serwist/build), not in the shipped app

### R7 — Competition-course generator

- [x] Dealer `competition` option: class course size, FCI point-mix quota (weighted + forced), validator check; tests
- [x] Course page: numbered list start → cards (+ D0, side and pace notes) → finish, FCI points total
- [x] Course in the URL (seed + options), new course, print stylesheet, share, "projít jako balíček"
- [x] Entry point on the setup screen
- [x] Whole course on one screen (user request, 2026-10-19): the phone stands a few metres away, so "Na jednu obrazovku" shows all cards numbered in a grid as big as the screen allows (`lib/grid.ts` picks the column count — two columns do not fit 20 cards on a phone), screen kept awake
- [x] Dog's side on national courses (2026-10-19): D0a–d end on the left; right-hand stretches per the judges' guidelines §1.2.3–1.2.5 (RO1 one change, RO2/RO3 start/finish + one mid-course, `deal/side-plan.ts`, validator, property test); finish side shown and spoken; guidelines credited on `/o-aplikaci`
- [x] National courses per the guidelines (2026-10-19): card repeats (§1.2.1), required exercises per class (§1.2.2–1.2.6, matched in the validator), RO-Z static/dynamic balance (§1.1.1) — `deal/course.ts`; feature item `national-course`

### R8 — Quiz

- [x] `lib/quiz.ts`: weighted next card, distractor descriptions, answer stats (local storage); tests
- [x] Recall mode (reveal, "Vím / Nevím")
- [x] Pick mode (three descriptions)
- [x] Progress summary + reset; entry point on the setup screen

### R9 — Voice

- [x] Announcement text (card, D0, pace, side change) as a pure function; tests (`lib/announce.ts`)
- [x] Speech on the deck screen: setup option (remembered) + toggle in the deck header, `cs-CZ` voice (`lib/speech.ts`; `hlas=1` in the URL)
- [x] Tried on an iPhone (home-screen app, speech included) by the author, 2026-09-27
- [x] In the course walkthrough too (a handler's feedback, 2026-11-05): each station read as the team sets off to it — once the exercise before is done, so it never talks over it (the author: "Další karta 3, …", the first "Start. Karta 1, …"), a CNDC station whole, "Cíl. Hotovo." on arrival; a speaker toggle in the bottom bar, on with the course's `hlas`, kept in the URL (`walkthroughAnnouncement`, `deckScreen` shared with the deck). The walkthrough speaks without a tap, which iOS allows only after a page has spoken from one: the "Projít v animaci" tap speaks a silent utterance (`unlockSpeech`)
- [x] Walkthrough voice tried on an iPhone by the author after the deploy (2026-11-05): switched on in the course's setup or with the speaker button, it reads the cards on its own

### R10 — FCI field layout

- [x] Card `geometry` for every FCI exercise with a turn, a reach or equipment, with regulation pages; class `course.field` 20 × 20 m
- [x] `FieldPlanner` lays the deck out while dealing (start on the edge, 3–5 m, recall cone / recall cards, ≤ 90° between cards, clearances, ≤ 2 jumps, room kept for the finish); ~~decks longer than a course split into even rounds~~ — since 2026-10-21 only decks up to a course are laid out
- [x] `validateDeck` checks the layout independently; property test over 600 FCI decks
- [x] SVG field plan on the course page and behind a map button in the deck (current card highlighted, round badge, "Nové kolo" hint)
- [x] Feedback from the same thread: the course is a "tréninkový parkur" (it cannot meet every judging rule) and shows no points total (points are difficulty, not a score)
- [x] Recall-card direction confirmed on judges' course plans (author, 2026-10-19); recall card after a leave card about half the time; plan drawn in the judges' style (card images, 1 m grid), bends on a 90°/45° lattice, card spacing measured where the cards stand
- [x] Steps back kept clear of other cards, the next card measured from the card (handler feedback, 2026-10-20); ~~corner between two cards 1–3 m on~~ (replaced next day)
- [x] Direction changed only by the cards (author, 2026-10-21): straight walks, a hairpin back beside the way in after a turn about (`HAIRPIN_WIDTHS`), recall cards turn either way; dealer backtracking + runway weighting; layout only up to a course; validator + tests
- [x] Courses like judges set them (2026-10-22, §5): card usage from the FCI Rally Obedience HUB's catalogue, weights calibrated per field with a random lean, recall card after three leave cards in four, a card now and then twice; no "twice in a row" warning for a hand-made course; field 20 × 20 m or 20 × 30 m in the setup (`pole=20x30`); source credited on `/o-aplikaci`; feature item `fci-judges-course`
- [x] Plan zoom and print (author, 2026-10-22): tap the course plan (or "Zvětšit plánek") for a full-screen view — + / − and two-finger zoom, one finger moves it, screen kept awake (`components/plan-viewer.tsx`); printed course: the plan as big as the page on page 1, the cards in two columns from page 2, colours kept (`print-color-adjust`), 12 mm margins

### R11 — Hand-made course

- [x] Validator returns structured issues (`CardIssue`: rule, card index, what would fix it); `validateDeck` keeps its English messages on top of them
- [x] `customDeck` (order → deck with side and pace) + `customDeckIssues` (regulation rules only, no "dealt twice", no layout); tests incl. every dealt deck replayed by hand
- [x] Editor `/trida/<class>/vlastni`: search by code or name, D0 choice, move / remove, start side, follow-up chips after a leave card, warnings in Czech at each card; kept in local storage per class
- [x] Course in the URL (`poradi=`): walk as a deck (edit instead of reshuffle), course page with the warnings, print, share; "Upravit" on a dealt course or a shared link opens it in the editor (asks before replacing a course in progress)
- [x] Switch "Kontrolovat dle směrnic" for national classes (author, 2026-10-19): the guidelines' checks as structured issues with Czech messages (required exercises labelled in `cz/classes.ts`), course-wide warnings above the cards; test: every dealt national course replayed by hand passes
- [x] Sharing from the editor ("Sdílet" → the course page) and "Kontrolovat pořadí" to switch the checks off for a short sequence (author, 2026-10-19; `kontrola=0`, `lib/share.ts`)
- [x] Tried on a phone by the author after the deploy (2026-10-19)

### R12 — Exercise animations (POC)

- [x] Box figures built in code (`lib/figures/`): dog postures stand / sit / down, walk and trot; handler walking heel to toe (two-joint IK, the planted heel then toes keep pace with the ground, hips nearly level, arms swinging); tests keep feet on the ground
- [x] Exercise scripts played on the field (`ExercisePlayer`): walk, stop, dog position, wait, the handler around the dog (`lib/figures/paths.ts`); card in a stand on the ground right in front of the team (§5.3.1)
- [x] Z-001–Z-004 scripted from the regulation, timing from the Psí škola ABS video
- [x] Page `/animace`, not linked, `noindex`: exercise choice, captions, tap / space to pause, camera views and orbit, slow motion, shadows switch
- [x] Ask the community whether it is wanted (author, 2026-10-21): yes — beginners say each card would be quicker to understand ("každou kartu bych rychleji pochopila"); continue with more cards
- [x] The author's physiology rules (2026-10-21): every move of a body is made by its legs — planted feet and paws never slide, joints within human and dog ranges, nothing jumps between frames, the handler's legs never cross (`locomotion.ts`: a reactive biped stepper and a paw stepper; the dog's body waits for its paws; tests check every frame of every exercise)
- [x] Turns Z-005–Z-009, Z-011–Z-013: small arcs per the regulation (90° 35 cm, 180° 20 cm as in the video), on the spot after braking; the card 120 cm ahead for a change of direction (§5.3.1)
- [x] Switch showing where the exercise starts — the 120 cm square of §5.3.1 (a handler's suggestion, 2026-10-21); eyes and hair for the handler; camera kept above the ground
- [x] Z-014 Předsednutí with D0a–d (2026-10-21): the dog goes along paths of its own round the standing handler (`paths.ts`); to the front and straight to heel it leads with its front and swings its rear round (the author: "dotočit to zadkem"), round the handler on an ellipse; it gets up before it turns, trots when spinning, its body waits for its paws. The handler stops in the middle of the square instead of stepping back (the regulation allows up to four steps back; the author's suggestion). The D0 card stands next to the main card, chosen under the exercise
- [x] The paces Z-015–Z-017 (2026-10-21): slow a slow walk with the dog walking, fast a jog (the video) — the handler runs: feet down a third of the time, both in the air between steps, heel kick with the foot square to the shin, knees and elbows bent; Z-017 after slow or fast (a choice under the exercise). A change of pace blends speed, arms, lean and stride over about a second; arms and trunk never jump (tested), nor the ankle beyond human range (tested)
- [x] Z-023, Z-024, Z-028–Z-031 (2026-10-21): the dog round the handler from the front; one step forward and the other foot closing up; 225° on the spot; Z-030/Z-031 in three steps set by hand as the author does them (inner foot ahead turned 45°, outer foot round it into the new direction, inner foot closing up) — `footwork` steps, the body following its feet
- [x] Cones (2026-10-22): spirals Z-018/Z-019 (the card's execution diagram; the last turn round the first cone 270°, out between the first and second cone — the video, the author), slaloms Z-020/Z-021, circle spirals Z-026/Z-027 — `courses.ts`: the whole team along a course round the cones, the dog outside the bends turning right and inside them (the handler further off) turning left; headings along a path turn smoothly; a test keeps everyone clear of the cones
- [x] Bowls (2026-10-22): figure eight Z-022 — a rhombus of covered bowls by the regulation (3 m × 1.5 m), the short diagonal along the way in with the card on its line (the author), in right of it, three times through the middle, out on the far side; small dark bowls so the figure reads on grass
- [x] A step back (2026-10-22): Z-025, Z-032 with D0a–d — the right foot back, the left closing up, the dog following and sitting / lying in front again; a foot stepping back lands toes first. The dog flows on from heel into the front while the handler stops (the author), here and in Z-014
- [x] Z-010 (2026-10-22): the handler turns about to the left in a small arc while the dog runs once round them in the turning team's frame — in front, past the right side, behind — so over the ground it turns right behind the handler's back (the card: "psovod vlevo, pes vpravo"). With it every RO-Z card, Z-001–Z-032, is animated. Captions no longer say "1,2 m": where an exercise starts is the exercise-space switch's job
- [x] In the card detail (2026-10-22): "Jak cvik vypadá" under the card's text for every RO-Z card (and D0a–d, shown finishing Z-014) — a tap loads the player (three.js only then), the same controls as `/animace` with the variant choice; a note that the regulation and the judge decide; an "animace" badge in the catalogue; feature item `animations`. `/animace` stays as the overview of all of them, unlinked (`lib/figures/animated.ts` lists the animated cards, a test keeps it in step with the scripts)
- [x] RO1–RO3 from the RO-Z building blocks (2026-10-22): 40 cards made only of stops, positions (stand, sit, down), turns on the spot, exact steps forward and back set by hand, the dog in front, slaloms with bowls between the cones and the figure eight — 1-101, 1-103–1-113 (not 1-102), 1-116–1-122, 2-201–2-206, 2-209, 2-210, 2-220, 2-221, 2-223–2-227, 3-303–3-305, 3-316–3-318 (`ro123-exercises.ts`); `/animace` picks the class first
- [x] The author's review of RO1–RO3 (2026-10-26), fixes reaching back into RO-Z: the handler and the dog never pass through each other — the handler's feet keep clear of the dog's footprint (step early, land and swing clear, `team.ts` / `locomotion.ts`), deeper path behind the dog (Z-004, Z-005, 3-303), the direct finish D0b/D0d wider, the dog in front 4 cm further off and up only once the handler has stepped back; a dog in front follows the handler's forward foot smoothly and lies down keeping its front paws where they are (folding back over them); the dog's last steps land where the team stops (no step back); "pokračuje v chůzi" walks straight on from the turn (1-103, 1-104, 1-119, 1-120); shoes and paws clear of cones and bowls (wider slalom weave and turns round the cones); no figure through the card stand (1-116, 1-121, 1-122, 3-318 stop further from it). Tests check every frame for each of these
- [x] The rest of the national cards moved to R13 (one new skill each) and R17 (leave, recall, jumps) — see §14

### R13 — Animations: one new skill each (18 cards)

- [x] The dog on the right / side changes: 1-123–1-125, 2-232, 3-325–3-327 — the dog's own paths round the handler, standing or walking (`paths.ts`, `dogChanges` on a walk, `dogTurns` on a turn: behind the handler's back straight across, 1-124 as in the video; the base position on the right after it)
- [x] Side steps: 1-102, 1-114, 1-115, 2-207, 2-222, 2-229 — a 90° step aside (1-102 the same on the move: last step with the left foot, the right steps aside, the left closes up, walk on), the dog keeping its distance from the near foot, not moving with the handler when in front; the card passed on the right only for a step to the right (§5.3.1)
- [x] The dog backing up at heel: 2-228, 3-306
- [x] The dog round a walking handler / spins: 2-208, 2-219 (a short run ahead, a spin almost on the spot, back to heel), 3-315 (both round once, finishing together)
- [x] The exercise space of §5.3.1 the same for every card — left in front of the card, directly in front of it for a change of direction or a side step (`exerciseSpace`); shown by default; a test keeps the handler's shoes inside it at the start; the D0 card right next to the main card (p. 8)
- [x] RO1 complete (25/25); RO-V 50/54

### R14 — National course plan on the field

- [x] Each card's geometry (how the team comes in, turns, where it leaves, cones and bowls) read off its animation script, by hand for the cards not animated yet — 85 cards with geometry, the rest done on the spot; `figures-geometry.test.ts` keeps it in step with the animations
- [x] Layout for every national class like R10: each card its own station (no CNDC), distances and card placement per the guidelines §1.1.2–1.1.4; the ways walked kept clear (§1.1.3); 20 × 30 m, RO-Z/RO1/RO-V also 20 × 20 m
- [x] Plan on the course page and behind the map button in the deck (D0 card beside its main card); validator + tests; feature item `national-field-plan`

### R15 — Animations: the dog on the right

Every animation starts with the dog on the left; R13 changes sides only left to right. A
course may go right (§5 "Dog's side"): RO-Z from a start "R" until a D0 card brings the dog
back — any RO-Z card on the right; RO1 from a start "R" whose first card changes the side
back; RO2/RO3 a stretch mid-course, RO3 up to one exercise there; a training deck any card
after a start "R". Not a mirror image: a turn to the right stays one, with the dog on the
inside instead of the outside — each card needs its own script, mostly from the existing
building blocks (the author, 2026-10-27).

How it is built: an exercise may start with the dog at the right leg (`dogStarts`); the
player then runs the same script with the dog's own ways round the handler mirrored — its
paths, its turns about, the handler's way round it — until the dog comes into heel from in
front (a D0 card brings it to the left leg, as in the script). The handler's turns stay as the
card says, except where the card turns by the dog's side (`bySide`: Z-010 "do té strany, na
které se nachází pes", 2-232 "směrem k sobě", 3-315 "od psa"). Captions that name a side read
mirrored while the dog is (`figures.captionRight`).

- [x] The side-change cards the other way too, right to left: 1-123–1-125, 2-232, 3-325–3-327 — 3-325 / 3-326 keep the card's direction, so from the right each is the mirror image of the other from the left (`turnAboutChange(…, dogRight)`)
- [x] Every RO-Z card with the dog on the right — Z-014, Z-025, Z-032 too: the dog comes into the front from the right, the D0 card takes it to the left leg. Round cones and bowls the handler keeps the distance the dog's side of each bend needs (`spiral`, `circleSpiral`, `slalom`, `figureEight` with `dogRight`); the slalom still entered "zprava", the figure eight with the card "vlevo od psa"
- [x] Room by the card: with a card right of the team the dog stands between it and the handler, so the handler stops 25 cm further left in the square (Z-004 / Z-005, walking round the dog: 55 cm left, 40 cm back); a card ahead 5 cm further off. The handler always steps off with the same foot, so from the right the feet fall differently: 1-123, 3-327 (7 cm into a foot) and Z-018, Z-026 walk up a step longer (`exercises.ts`, `RIGHT_EXERCISES`)
- [x] "Pes jde u nohy: levé / pravé" in the card detail and on `/animace` (`RIGHT_SIDE_CARDS`); every frame test runs on both sides. Reviewed card by card by the author (2026-10-28)
- [x] The exercise space always as far from the card (author, 2026-10-28): round cones and bowls it was drawn where the handler starts, not by the card — now before the card on the side the team passes it ("Není-li v popisu cviku uvedeno jinak", §5.3.1: Z-019, Z-027, the slaloms and the figure eights pass it on the left), left and right, RO-Z to RO3 (`passesCard`)
- [x] ~~RO1–RO3 cards on the right where courses need them (RO3's one exercise)~~ ⏭️ moved to R17: the RO-Z and RO1 walkthroughs (R16) need none — an RO1 course from a start "R" changes the side on its first card

### R16 — Course walked through in animation (RO-Z, RO1)

- [x] A course player chaining the exercise scripts along the plan: start → walk to each card → its exercise → finish, the dog's side and pace carried on (`lib/figures/walkthrough.ts`, the `walkTo` step of `ExercisePlayer`). Each card plays its own animation without its way up and its way on; between cards the team joins the plan's line in a short bend, walks straight and lines up with the card, its step adjusted (±18 % pace) to reach it on the foot the exercise starts with
- [x] Whole-field view, camera following the team (turned and zoomed by hand, keeping its angle as the team turns; "Za týmem" again puts it back), pause, speed ½–2×, back and on by a card; card numbers over the stands, the start's mark "R", start and finish passed on the left; "Projít v animaci" on the course page (`components/figures/course-walkthrough.tsx`)
- [x] Only for classes whose cards are all animated (RO-Z, RO1 after R13), on either side (R15) — `canWalkThrough`; test: courses walked to the finish, each station reached within 15 cm, nobody through a card, a cone or a bowl
- [x] Reviewed on courses by the author (2026-10-28/29); feature item `course-walkthrough`

### R17 — Leave, recall, jumps + walkthroughs RO2, RO3, RO-V

- [x] RO2 leave and recall (2026-10-29, first of R17's PRs): 2-211, 2-212 leave the dog where it is (`dogStays`: it keeps its place on the field and its position, whatever the handler does); 2-213 takes the handler back to where they left it, turned about beside it to the right (`backToDog`, the author; 4 cm further out than at heel, clear of a dog lying down); 2-214–2-216 call it (`recall`) — it gets up and runs in at a gallop, slowing in time for each bend and for where it stops (`slowingFor`); from a step or two away (2-230, 2-231) it walks over (the author: a gallop there makes no sense). The gallop (`gallop.ts`) follows a drawn study of a dog's gaits the author picked: forefeet landing one after the other, a gathered flight with the back arched and the legs folded under, the hind feet landing far forward under the belly, a stretched-out flight; a paw down stays where it landed, a paw in the air follows a curve set relative to its leg, and the stride, the legs' reach and the arch of the back grow with the speed — short strides setting off and slowing down, 1.3 m at full speed (the author). The dog got a joint in the loin for it (`loin`; straight in every other exercise, which stay exactly as on `main`, compared frame by frame); to the left leg of a handler facing it, past their left side and about behind them into heel, never stopping (2-216, "způsob přiřazení není daný"). A leave card and its follow-up play as a pair (`parts`, the two cards standing 4 m apart as on the plan): the leave card offers a choice of follow-up, each follow-up comes after 2-211; the parts on their own stay for course walkthroughs, which do not take these cards yet (`canWalkThrough`). 2-230 / 2-231 stay, turn 90° in the three steps of Z-030 / Z-031, take a step and call the dog into heel — turning left the handler turns and steps in front of the dog's head (the video); their plan geometry measured off the animation. Feature item `animations-leave`
- [x] RO3 leave and recall (2026-10-29, second PR): 3-307 leaves the dog standing; 3-310–3-312 leave it on the move — it stops within a body length and takes the position while the handler walks on (`dropsDog`), lying down back over its front paws as in front (the author: the paws stay in the exercise space); 3-301 sends the handler off at a slant all the way (the author; `walkTo.slant`) to a card 1.8 m to the side (right, away from the dog; the card itself not turned), arriving square to it whether they turn about there or not, from which 3-302 calls the dog in at an angle. 3-308, 3-320, 3-321 stop the dog on its way in (`recall: 'halfway'`, before the two-thirds mark drawn on the ground) and lie it down — then into the front, back to it (the handler lines up the way the dog was left, the course's way) or to heel; 3-309, 3-322 down and sit from afar; 3-319 calls the dog without turning — up the handler's left side and round into the front. Running in, the dog's last strides land where it will stand, not past it at the handler. Each leave card offers the follow-ups its card allows (a test checks them against `nextOneOf`); each follow-up plays after 3-307 (3-302 after 3-301)
- [x] Jumps, running off, sending to a cone (2026-10-29, third PR) — with them every national card is animated. The bar jump of the regulation (p. 10: 1–1.5 m wide, no wings, the bar loose; 40 cm for a dog of 50 cm and more) drawn where the plan has it. The leap (`leap.ts`) is driven by where the body is along the way over the bar: the hind paws set together under the hips and push off, the forelegs fold under the chest, the body flies in an arc (its middle 0.8 m up over the bar), the loin rounds as the hips pass over, the forefeet land one after the other, then the hind feet; a test keeps every part of the dog 2 cm over the bar and everyone off the uprights. 2-217 / 3-313 send the dog over while the handler walks on (`dogJumps`), the dog quickening at the bar and back into heel as the handler comes up (3-313 with the 1.8 m line drawn); 2-218 / 3-314 leave the dog in the last card's position, the handler goes on past the jump (3-314 on along it, then at a slant to the card 1.8 m aside) and the follow-up calls the dog over (`barBetween`). 3-323: the handler runs off, the dog — called on the run — gallops after them (`dogChases`), comes level and swings into the front; the plan's `exit` for it now 9.4 m, measured off the animation (the 8 m to the next card still kept). 3-324: the team faces the cone, the dog is sent (`sendTo`), runs round it and is stopped standing within 1 m of it (`roundCone`, the author, 2026-10-30: "pes kužel oběhne … porad 1 m od kuželu"; first it stopped 0.6 m short of it) and is left there; the cone now on the dog's side (left) — on the right the dog ran over its own card. Feature item `animations-jumps`
- [x] Walkthroughs for RO2 and RO-V, RO3 where its course keeps the dog on the left (2026-10-29, fourth PR): each card of a leave pair plays its own part at its own station, the dog left at the first while the handler walks on to the next (`LEAVE_PARTS`, `FOLLOW_UP_PARTS`); after 3-301 and 3-314 at a slant (3-314 past its jump first); starting at a follow-up starts at its leave card. Jumps (turned as their station), the ⅔ marks and the 3-324 cone stand on the field; the dog is sent over the jump beside the team's way, not another card's (`barAheadOf`). The player reports the script's step (`scriptStep`), a way back to the dog being several. The plan now keeps the ways walked 1 m clear of a jump's uprights, not only its middle (`propPoints`), and 2-217 / 3-313 keep the dog's way out over the jump and back into heel clear (`via`, read off the animation) — a later card stood on it; RO3 courses deal about as fast as on `main` (60 courses compared under the same load), none short of a required exercise. After a turn about the way to the finish joins its line 1.5 m before it, as walked (`FINISH_STRAIGHT`; before every card RO3 courses fitted less often), and past the finish the team stops short of anything standing there. Between the cards the team bends over once (the author, 2026-10-30: "plynule, bez náhlých otočení", "měl jít pořád dál rovně"): a little aside (an exercise ending off the line, the next one starting beside it, `stopAt`) it drifts over the whole way, all but straight; far aside (after a turn about) it joins the plan's line or the one through the start, whichever is nearer, at a slant — not to the plan's line and back 0.3 m before the card — its walk-in on a short way only as long as it needs to stop. The national plan draws the way back beside the way in as walked, a slant from the card instead of a hairpin (the author's choice of three). The card's animation now shows the cone of a leave pair (`conesOf`; 3-324's was missing), and its camera takes in a dog away from the handler — aimed between them and further off (`focusOn`). Feature item `course-walkthrough-leave`
- [x] Every national card with the dog on the right but 3-324 (2026-10-30, fifth PR) — RO3 courses go right mid-course with any of ~40 RO1–RO3 cards (60 % of them could not be walked through), RO-V from a start "R" with its leave card 3-307 and 2-215. The R15 way (`fromTheRight`: the dog's own ways mirrored, the card side given room) holds for most; on their own: 1-116 turns about to the dog's side like Z-010 (`bySide`); 2-230 / 2-231 step in front of the dog's head turning towards it on the right; 2-219 (the dog spins out towards the card) and 2-229 (past the card on the dog's side) start further from the card, 3-319's dog comes up between the handler and the card (`PAST_THE_CARD`; with the handler moved off instead they stood outside the space at the second card, the author — a test now checks a follow-up's space too); called into heel from a step or two (2-230 / 2-231) the dog turns on the spot and steps over, no longer away and back (the author); the slaloms and the figure eight with bowls as RO-Z's (`dogRight`). A jump stands on the dog's side, in the animation and on the plan (`toDogOf`: national geometry is otherwise the card's own); 3-313 sends the dog only past its card (`jumpsAfter`; "povel … může psovod dát i za místem pro vykonání cviku"). Leave pairs from the right parts (`pairFromTheRight`); a recall into heel from the right ends at the right leg, from behind up the right side. The dog goes over the jump nearest the team's way, not another card's 3 m off. 3-324 stays left only: called back from its cone into the right heel the dog's paws slipped, and with the cone on its side it ran through the card — dealt on the right only in a training deck. Every RO-Z…RO-V course walked through (60 of 60). With this the RO3 walkthrough is complete; feature item `animations-right`

- [x] The dog's way at a recall (2026-11-01, the author: "oprav to přivolání"): walking courses through, a dog called by 3-302 ran past another station's card — the plan checked only the handler's way. Now the dog's way — from where it was left (the leave card's place), over the leave card's jump (2-218, 3-314), straight to the handler at the follow-up (`dogWayOf`) — is kept clear like a way walked, in the planner and the validator; after 3-314 the handler's way to a follow-up set aside goes on past the jump first, then at a slant, as walked (`wayTo`, drawn so on the plan; a card stood on it). Two more found on the way: the dog sent over a jump (3-313, 2-217) went over a later station's jump on the same line, now only one before it is back at heel (`barAheadOf`); with the dog on the right Z-004, Z-005, 2-219 and 3-303 need room before their card at a CNDC too (`ROOM_BEFORE.right`, from the right-side `stopAt`). Plain national courses change where a dog's way was in the way (RO3: 37 of 60 compared with `main`, RO2: 4 of 40); RO3 deals slower — median ~1.5×, one in ten ~1.2×, the slowest about as before

### R18 — CNDC

- [x] Grouping over a dealt deck, stricter than the rules (2026-11-01, the author: "lepší mít přísnější verzi než žádnou … povolit můžeme vždycky"): what is still open is answered the safe way, so a group dealt is always allowed and some allowed ones are never dealt (`deal/cndc.ts`). From the regulation and the guidelines: up to three cards (řád p. 16), RO1 and RO-V at most three of two (Směrnice §1.1.1), RO-Z none; a group with a change of direction starts with one (§1.1.6 — as on every real plan seen, 302 + D0c + 031, 120 + 317). From real RO3 plans (2024–2025, ROPLAN and walked by the author): a D0 exercise anywhere in a group, a leave card only last, a follow-up only first, every card counted. Safe-side choices: no equipment, pace or long exercises (1-107, 2-227, 3-323) in a group; pairs that "představují cvik z vyšší třídy" derived from the cards — a static exercise and a turn while walking ("Stop / Stůj – obrat – vpřed", 105/112 ≙ 205 the guidelines' example), two turns from a stop, a position after a static exercise (`forbiddenPair`), to be confirmed; RO2 two to four groups, RO3 three to six (real plans: 4–8). The same deck with or without (groups drawn from a stream of their own), validated (`cndcIssues`); the setup's switch (`cndc=1`), a screen per station in the deck ("7–8 / 24", the cards under one another or side by side), the course's groups marked, read aloud ("Na stejném stanovišti karta …"); after a dynamic exercise the next card of a station comes "po kroku vpřed", one more step at most (řád p. 16 — the author read CNDC as static first, the regulation allows both). Not laid out yet; feature item `cndc`
- [ ] The answers still open (which cards never stand in a CNDC, the higher-class pairs) — then allow what the safe side leaves out
- [x] CNDC on the field plan (2026-11-01): a laid-out deck groups its cards as it is dealt (`FieldPlanner.join`; a deck without a layout is still grouped afterwards, the same deck as without). The next card of a station is done where the exercise before ends, a step on after a dynamic one (`CNDC_STEP`, řád p. 16; the optional step between left out); its card stands beside the one before on the station's stand, its D0 card between (`standsOf`, "přímo vedle sebe", as 302 + D0c + 031 on a real plan), so a group with a turn has its cards in the team's way, as the first card's placement puts them. After a CNDC with a dynamic exercise the next station is 4–6 m on instead of 3–5 (`CNDC_EXTRA`, Směrnice §1.1.2). The validator checks a station's cards where they are done and keeps one station's things from being checked against each other; decks without CNDC are the same as before (compared seed by seed with `main`). RO3 courses deal in about the same time (~95 ms), with ~3.7 groups of the 3–6 wanted; the plan draws a station's cards side by side, numbered past them, its caption saying so; feature item `cndc-plan`
- [x] CNDC walked through in animation (2026-11-01): a card at the station of the one before plays its own exercise right where that one really ends — a step on after a dynamic one, no way to it (`dogSide` sets the dog's leg the script is written for) — its card on the station's stand beside the one before. Walking courses through showed what the plan had to keep clear, so the groups got stricter: a side step only first (its card stands before it), a card ending behind where it starts (steps back, 1-121/1-122/1-116) only last; the station's cards either along the line from where the exercise's own card would stand, or 1.5 m from where it is done (`clearOfStation`, `CNDC_ROOM`) — not along the line for the cards whose dog works between handler and card (`ROOM_BEFORE`, the animations' `stopAt`, kept in step by a test); a group turned about twice walks on back past its stand, so the way on keeps clear of the station's cards not along the last card's line (`alongOwnCard`). Groups are tried for twice as often (`JOIN_EAGERNESS`) to make up for it: RO3 ~3.2 a course, RO2 ~2.2, RO1 ~1.6, RO-V ~1.3; RO3 ~110 ms a course. 120 CNDC courses walked through (30 a class), nobody into a card's stand at a CNDC; a card at a station starts within 0.7 m of the plan (its geometry is that near the animation). The dog's way at a recall is checked since, see R17. Decks without CNDC unchanged (compared seed by seed with `main`); feature item `cndc-walkthrough`
- [x] CNDC in the hand-made course editor (2026-11-01): a switch on each card "Na stejném stanovišti jako předchozí karta" (RO1–RO3, RO-V), the stations kept in the URL (`poradi=2-216_2-201_2-206,…`) and in local storage, a dealt course taken into the editor with its groups; moving a card keeps the stations where they are, removing a station's first card makes the next one first. The check is one choice of four (the author, 2026-11-01, instead of the two switches): off (`kontrola=0`), the regulation (default), the guidelines (`smernice=1`), strict (`kontrola=prisne`) — the CNDC rules split the same way (`stationProblems`: the regulation's three cards and no CNDC in RO-Z; the guidelines' two cards and three stations in RO1/RO-V, a change of direction first, 105/112; strict: everything else the dealer keeps to), each warning at its card in Czech; old links and stored courses keep their checks; feature item `cndc-editor`
- [x] Steps between the cards of a station (2026-11-24, a handler's feedback: 2-210 + 2-212 on one station, "mezi kartami není uvedeno kolik kroků udělat"): řád p. 16 lets the next card follow "bezprostředně za sebou nebo s mezikrokem", after a dynamic exercise a step forward and then at most one mezikrok, more steps counting as the next exercise. The app said only "nejdřív krok vpřed" after a dynamic one — and 2-212 ("rovnou velí psa do pozice lehni") cannot start from a standing team with the dog sitting. Cards that start on the move are marked (`startsWalking`, 22 in 2026, 33 in 2027: "za chůze", "aniž by se zastavil", "rovnou lehá", "aniž by si předtím sedl", …); `stationStep` says how the team gets to the next card — `step` (after B), `interstep` (after A, before a card on the move: the one mezikrok), `free` (after A: at once or one mezikrok). Shown at every card of a station in the deck, under each card of the course list, read aloud ("po jednom mezikroku"), in the setup hint; the plan and the validator place a card after a mezikrok a step on (`CNDC_STEP`), the walkthrough walks it (the author: "upravit to vcetne animace, at to odpovida realite v parkurech"). Found on the way: 2027's Z-036 (the double about turn, 1-116 in 2026) was not a turn for "a change of direction first", and 2027's 1-116 was. Decks without CNDC unchanged, FCI too (compared seed by seed with `main`); CNDC decks and courses change wherever such a join was tried — unchanged RO1 87 %, RO-V 53 %, RO2 30 %, RO3 9 % (2027 alike), so most shared CNDC links deal another deck, the handler's too. Feature item `cndc` (new point)

### R19 — FCI animations + walkthrough

Three batches (2026-11-01): the FCI cards the national animations already play, then the rest
with the dog on the right too, then the walkthrough on the FCI plan.

- [x] 52 FCI cards from the national animations (2026-11-01, `fci-exercises.ts`): those FCI describes as a national card does — positions, turns, paces, slaloms, the dog in front, side steps, side changes, steps back — mapped card by card with the FCI text (101 = 1-109 "pes ulehá přímo", 209/210 = Z-014 with D0a/D0b, 306/416 finishing straight to the left leg, …); put together where FCI differs: 201–203 walk "1 - 2 m" between the two turns, 208 sits before the stand, 112 turns on the spot as 111 does (1-101 walks round the dog — the author), 209 / 210 sit at heel before the front, 416 (letter A, beside its card) stops close by the card and walks away straight on instead of 2-222's bend round the cards ahead (the author). Checked card by card against the official FCI video "Demo of Signs" (the author found it, 2026-11-02): all the rest as shown. The FCI card and space (`ruleset`, §4.3 and its pictures A/B): a 1 × 1 m square, the card right of it at its front edge (A) or straight before it (B); the handler stops in its middle (A), turns before a card ahead as near it as the card stays clear — the FCI video's teams turn with the card right at their feet, and §4.3 has no gap between the square and the card; FCI's card drawn a fifth over A4 (`cardFootprint`, "Karty by měly mít velikost A4", stands "nezabíraly příliš mnoho místa", §3.4.1; the national one is half a metre wide), so turning left (214, 216, 308, 313, 314), 310 and the side steps come to 0.45 m before it as in the video, 115 and 218 to 0.6 m, the 270° turns and 307 to 0.8 m, 213 / 215 to 0.85 m; turning right the dog swings out round the front over where the card stands, so 105, 113, 114, 217 stay 1.05 m off (it would have to go round the card) — FCI asks only that "alespoň v jednom okamžiku musí část týmu nacházet v prostoru"; a national stop off the square's middle at most 30 cm off in FCI's (`MOST_OFF`). Every frame checked like the national ones (feet, joints, nobody through the card), part of the team in the space, the card ahead exactly for FCI's B (416's letter is A, unlike 2-222's place). In the card detail, the catalogue's badge and `/animace` (FCI-ROB); feature item `fci-animations`
- [x] 21 more FCI cards put together per the FCI video (2026-11-02, `fci-exercises.ts`): loops 107/108 (225° on the spot as Z-028 / Z-029 — the author, after the FCI video; first walked as a loop), spirals 119/120 (the national spiral's way — round all three cones, the near two, the first; out between the first and second), 221 (1-117's figure eight, cones on its long diagonal and the distractions on the short one), side steps on the move and from a stop, once or twice (302, 401–404), steps back with the dog backing at heel (305, 412, 413 — 1-107 backwards), three 90° turns on the spot with stand, sit, down (414/415; the card says so, the Czech title has "stůj" twice; 414 pivots on the spot — in Z-030's three steps it drifted out of the square, the author), left on the move and gone round from the front (317, 318, 419: `dropsDog`, then `roundLeftDog`, a new step — the way round worked out from where the dog stops), 405 turning away from each other (2-232 the other way round), 211/212 (2-230 / 2-231 with a step forward first). A dog left lying folded back over its front paws now gets up the same way (`foldingBack`, `team.ts`): walked on with, its hind paws jumped (3-311 recalls move by ≤ 0.04 rad). A side step towards the dog at heel (302, 402, 404; 2-229) made it go over in bursts, its body waiting for its paws (the author): now it goes over first, smoothly and no faster than its paws carry it sideways, and each of the handler's feet lifts once there is room for it (`sidle`); out of a walk it begins over the last 1.5 m (expecting the step), and going over its legs reach half as far again aside (`StepGait.sidling`; twice as far went past what a dog's leg does). Every other national animation unchanged, compared frame by frame with `main`. Each card before its card (B) as near it as it stays clear, measured as before; feature item `fci-animations-more`
- [x] Leave, recall and jumps (2026-11-03, `fci-leave-exercises.ts`): 319, 408, 409 leave the dog (standing; sitting / lying on the move, `dropsDog`) and are played with the recall cone — 5 m past the card, 1 m off the way, the dog called beside it while the handler walks on, "může při chůzi zpomalit" (§4.8, `dogChases`) — or with each recall card (`pair`, 4 m on): 321 = 2-216, 322 / 323 = 2-214 with D0a / D0b, 422 backing away (`dogBacks`, a new step: the dog left walks backwards a body length), then sit, down, to heel; 421 over a jump 2 m off the line halfway back (`recall.overJump`), 8 m on. The recall cards' handler stops in the square, at least partly ("alespoň částečně", §4.3 — the follow-up test asks FCI that much). Jumps 2 m past the card: 222 sent over while walking on (2-217's), 320 over two in a row 4 m apart (`dogJumps` over every jump in line, `barsAfter`), 420 left sitting and called over the jump while the handler walks on (`dogChases` runs over the bar's middle first). Feature item `fci-animations-leave`
- [x] The last five FCI cards (2026-11-03) — with them every FCI card is animated:
  - 410: the team turns to the cone 4 m to the dog's side, the dog runs out and stops by it facing the handler (3-324's `sendTo`), the handler turns back, walks to the recall cone and calls it on the move (`dogChases`).
  - 411: the dog into the front, standing, backs away three and a half body lengths (`dogBacks`); the handler walks straight on past the card, then over in a gentle bend to pass it on their right; the dog turns round towards the handler as they come — the FCI video — and into heel (`dogChases` turns round on the spot first, `TURNS_ROUND_FROM`), on without stopping.
  - 417 / 418: the dog sent round the cone (1.8 m past the card) while the handler slows and turns 90° before it — a way of its own on the field at its own trot (`dogRuns`), then after the handler into heel at the other leg; the team at its pace again as soon as the dog is back (`untilDogJoins`).
  - 312: the stop is a long stride (the author): out of the walk the left foot far forward, the right one behind, straight and up on its toes, the foot square to the shin (`handlerPose`'s `stride`, `Exercise.longStride`), the body over the front foot (`footwork.lean`); the dog falls a little behind (`dogLags`), goes across under the handler at a slant (45°) at a trot, ducking its head and crouching a little (`dogDucks`), and out round to the right leg; the handler walks straight on, the dog walking on slowly till they are level (`dogWaits`). A box dog the size of a border collie fits under the handler only so — the stride, the crossing and the crouch found by a search (`.cache` tools) — with no exception in the tests.
  - The feature list on `/o-aplikaci` regrouped as a feature list, not a changelog (the author): related items merged, details as points (`Feature.points`) — 37 items to 18.
- [x] Every FCI card with the dog on the right (2026-11-03, `FCI_RIGHT_EXERCISES`): "Všechny cviky (kromě 417 a 418) lze provádět se psem na levé nebo pravé straně psovoda" (§3.5) — 417 only from the left leg, 418 only from the right (played so already). The cards FCI shares with the national ones play the national exercise from the right (its own way round cones, its side change the other way), the rest FCI's own scripts with the national room by the card (`fromTheRight`, now exported; going round a dog left on the move, 317 / 318 / 419, takes the room of Z-004's way round). Going round the dog "zepředu" (103, 104, 208) the handler passes the card's side: past the dog only as far as at heel (`AROUND_DOG_CLOSE`, the author: "obchází velkým obloukem"), so the team stops 0.4 m left in the square and 0.1 m short of its middle — round Z-004's wide way it stood 0.55 m left and 0.4 m short, a foot outside. Measured as `INTO_THE_SQUARE`: turning left before the card the dog swings out over where it stands, as turning right from the left, so each card comes as near the card as its mirror image does from the left (`MIRROR`: 106 as 105, 214 as 213, …; 212, 302, 415 `RIGHT_STOP`). 312 the mirror image — the right foot ahead, the dog under from right to left. Jumps on the dog's side; 222 / 320 send the dog as it is level with the card, which stands on its side too (`SENT_AT_THE_CARD`, "nejdříve až vedle karty"), the team further left. Leave cards: the recall cone on the other side ("na opačné straně, než je veden pes"), back to the right leg; the recall cards 321–323, 421, 422 and 411 call the dog to the left leg ("Návrat k vedení na levé straně", §4.8 — the player no longer brings a dog from the front to the leg it came from), 421's jump left of the way (on the right it stood beyond the leave card, the dog ran over its card). 410 the mirror image, its cone on the dog's side. Captions read with the sides swapped (some national ones were missing too: 2-208's, 1-116's second turn, 2-215, 3-319). Reviewed card by card by the author (2026-11-03): where the dog on the right needs no room by the card the team stops in the middle or nearer (112, 113, 115, 209–211, 218, 301, 303, 306, 309, 315, 316, 401; `RIGHT_STOP`), 212 the mirror image of 211 from the left; 415 turns on the spot like 414 from the left (in three steps it drifted out of the square); 306 and 309 also from the left in the middle of the square (`STOP`). Side steps towards the dog out of a walk (301 / 401 right, 302 / 402 left, 1-102 right): the dog went over 1.5 m before the step, a step more where the walk took one to land on the right foot — now during the handler's last step, settled as that foot lifts, a little quicker (`SIDLE_SPEED_WALKING`; with no head start the stepping foot waited for the dog, into a lunge, and quicker its paws slipped). 411's dog turned only partly round and slid back sideways into heel ("zadriftuje"): it turns round on the spot all the way and waits facing the way till the handler comes up (`TURNED_ROUND`, `WAITS_FOR_HEEL`), from either side. A test checks every FCI card ends with the dog at the leg its card says, from either side; national animations unchanged but 1-102 from the right (compared frame by frame with `main`)
- [x] Walkthrough on the FCI field plan (2026-11-04): an FCI course is walked through like a national one (`canWalkThrough`, `animationOf` → `fciAnimationOf`: from either leg, 418 from the right only; a leave card with its recall cone, or its part when its recall card comes next). For the team to walk the plan, the plan had to be what the animations do — as R14 did nationally, the FCI geometry is now **read off the animations** and kept so by a test (`figures-geometry.test.ts`, R19 block): the card where the animation has it (`FCI_SIGN`: A 0.5 m ahead and 0.75 m right, B 1.2 m ahead), each card's turn (107 / 108 225° only), where the team walks off (`exit` / `exitSide`: the paces, side changes on the move, side steps, the turns before a card a little nearer it), cones and jumps where they stand, the figures' cards beside their cones, the recall cone 5 m past its card (`RECALL_CONE_AHEAD`). With the dog on the right an FCI card keeps its layout — its turns, cones and side steps are its own — but for a jump and props marked so (`Prop.dogSide`: 410's cone; 421's jump stays left, `dogSide: false`), from where the team stops with room by the card (`rightStop`, checked against the animations), and the figures stop so their cones come where the left's do (`asPlanned`). The ways walked are kept clear as nationally (`WALK_SPACING`, `STAND_SPACING`; FCI layouts had skipped it — walked through, the team went through other stations' cards), with the ways the dog runs on its own (`via`: round the cones as the national figures, 410's out to its cone and back, 417 / 418's round the cone; 421's over its jump, `dogWayOf`), and the finish card off them. A recall card instead of the recall cone no longer counts the way on to the cone as walked (it stood on it, 4 m on: no 321–323, 422 was dealt). In the walkthrough a dog's way of its own is set from its station (`dogRuns`, as `sendTo`), 312's long stride is a step's (`stride`), 421's dog goes over the jump off its way the least (`barToward` — another station's was nearer), and a station's dog is sent or called over its own jumps and its leave card's only (`onlyJumps` on the way to it, `liveBars` while it goes over — the author: at heel it passed 320's jump a little off and began to leap, "držet pořadí cviků bez ohledu na ostatní cviky, předměty"), and the walkthrough test measures FCI's smaller card as it is. Two more found walking courses through, both sides: 420's dog called over its jump on the run went at a slant and came within 2 cm of the bar — it heads 1.8 m past it now (`CHASE_AIM_PAST`); and the dog's tail swept through a card's stand turning or sitting by it (415 at a course's card 3, the author — also Z-013, Z-023, 3-319's finish): it is carried up over the stand and down again (`tailUp`, `TAIL_UP`; the author: "pes ocasem hýbe"), raised only where it would go into one (52 of the 592 animations, either side), and the tests now keep the tail out of every stand like the head and paws. 415 from the left turns 0.15 m further from its card (its tail lay across the stand as it sat). Out of the walk into steps a card's animation walks on till that foot lands (312: 0.37 m past where it begins): a course lines up the footfall before it and walks on as the animation does (`Phase.on`), a foot short of it stepping on first (`CATCH_UP`) — 312's long stride began up to a step short and the dog went under the handler into its card (the author, card 16); the walkthrough test now keeps the dog's head and paws off every stand too. Between the cards a team only a little aside goes over mostly once past a card beside its way (2-207 after its side step, `pastStand`), not further aside (it went the rest nearly sideways before 115 and 406, the author). National decks and courses unchanged (500 compared seed by seed with `main`). FCI courses (20 × 20 / 20 × 30 m, `main` in brackets): leave cards 1.24 / 1.32 (1.25 / 1.33), recall cards 0.81 / 0.85 (0.67 / 0.71), jumps 0.79 / 0.91 (0.83 / 0.95), figures 0.68 / 0.89 (0.86 / 0.99); weights re-calibrated, 0.10 / 0.06 off the judges (0.08 / 0.06). The cost: on 20 × 20 m they deal slower, median ~85 ms and one in ten over 0.3 s (~6 / 30 ms); 20 × 30 m about as before. 50 courses walked through without anyone near a card, cone or upright. Feature item `course-walkthrough`

### R20 — Card details offline from one page

- [x] The service worker answers a card page it has not precached with one page, `/karta/_/_`, that draws the card named in the address from the data (`lib/offline-card*.ts`, `components/offline-card.tsx`); a client navigation's page data fails offline, so the router loads the address as a whole page and gets it. The prerendered card pages stay for search engines and online visits, out of the precache (`build-sw.ts` `manifestTransforms`)
- [x] Precache 19.8 MB → 11.6 MB (1 697 → 637 files; the 213 card pages were ~44 kB each: the HTML and its page data three times). Tested offline on the built site with the server stopped (2026-11-04): a card opened by its address, from the catalogue, the next card, back, an FCI card with its animation

### R21 — Regulations as data

- [x] A ruleset registry (`rulesets.ts`: slug, name, validity, source, `national`, language of its card texts) and `isNational` instead of `ruleset === 'CZ'` (geometry, plan, setup, course, editor); the animations keep their two sets, `CZ` and `FCI` (`animationSetOf`)
- [x] `CZ-2027`, hidden: until R22 the 2026 regulation under its own ids (`cz-2027/index.ts`) — every card (images from `CZ`, `Card.imageSet`) and every class (`RO-Z-2027` … `RO-V-2027`, `lastOnly` mapped); a card is `(ruleset, code)` as before (`getCard`, `/karta/<slug>/<card>`, quiz stats `CZ-2027:1-116`)
- [x] The regulation rides on the class: a 2027 class has its own id, so its pages (`/trida/ro1-2027`), deck and course addresses (`trida=RO1-2027`), set-ups and hand-made courses in local storage are its own — no `rad=` parameter needed; every link and stored course from before is `CZ` (2026). Not on the home page until R23 (`LISTED_CLASS_IDS`)
- [x] Nothing visible changes: `cz-2027.test.ts` deals every 2027 class's decks and courses (both fields, CNDC, competition) and gets the 2026 decks and layouts seed by seed; a 2027 course plan and its walkthrough button checked in the browser
- [ ] ⏭️ Card texts per language moved to R25: a regulation's cards are in its own language (VDH's will be German cards of their own), only FCI needs both — done with the German FCI texts
- Precache 11.6 → 13.0 MB: the hidden 2027 class pages (100 files)

### R22 — Regulation 2027 (CZ and VDH)

The card-by-card comparison (2026-11-04; reports in `.cache/vdh2027/diff/`, not committed): RO-Z
with start and D0 31 same / 7 changed / 6 new, RO1 11 / 13 / 6, RO2 19 / 13 / 2, RO3 11 / 15 / 6;
Senioren 76 exercise cards + D0a, D0c, D0e. Many "changes" are places where the Czech 2026 text
had left the German original (předsednutí "až čtyři kroky vzad" — German one step; "max. 4 kroky
nohou" for 180° turns — German "auf einem DIN A4 Blatt"; 225° — German 210°; the card 5 m before
a jump — German 2 m). The author's decisions (2026-11-04):

- **The German text rules** where the Czech 2026 text differed; the Czech text, when it comes,
  is diffed again.
- **Competition courses 2027 follow the 2027 regulation and the club's slides only** — the
  Směrnice 2025 rules (required exercises, RO-Z's A/B balance, its repeat list) are dropped until
  new guidelines: their lists name codes that mean other exercises in 2027.
- **Senioren: one of 1-123, 1-124, 1-126, 2-232 first or last is required** on a competition
  course (§5.5; the club's slide writes it as a requirement).
- **R22a content first, R22b animations**: until R22b a changed or new 2027 card has no
  animation (rather than one with the 2026 footwork), and a 2027 course with one is not walked
  through.

R22a — content, rules, dealer, plan (2026-11-04):

- [x] Cards (`cz-2027/ro-z.ts` … `ro3.ts`, each change citing its VDH page; `index.ts` merges them): 80 of 139 revised — new B-033–036, 1-126–130, 2-233, 2-234, 3-328–332, D0e; 1-116 and 3-302 rewritten as their 2027 exercises; the changes (one step back into the front, 90° from a stop in one foot movement, 180° "na ploše listu A4", 210° loops, the 2-230/231 execution, D0a–e, follow-ups); no sub-parts, no last-card rule; texts of new and changed cards our translation. New cards have no image yet (R23)
- [x] Classes from §5 (`CZ_2027_CLASSES`): card lists (Senioren after Anhang 3, B-028 for its misprinted "B-027"), sizes, D0a–e (Senioren a, c, e), CNDC (Beginner none, RO1 at most four two-card groups), each card at most twice on a competition course (`maxRepeats`, D0 cards included — national courses count it in `NationalCourse.left`)
- [x] D0e: no `endSide`, so the dog keeps its side (`sideAfter` as it was); `geometry.turn: 180` — `withSupplementary` adds a D0 card's turn to its card, and where a class has such a D0 card the dealer chooses it as it places the card (`deal.ts`), so the plan turns the team about; on a stretch on the right a course deals a front exercise with D0e only (`NationalCourse.supplementaries`)
- [x] Side changes on competition courses (`course.sides`, `planSides`, `sidesBroken`; the validator's `sides` issue, Czech messages in `issues.sides`): RO1 stretch 0 and two changes to the right (one after a start "R"), at least one change; RO2 stretch 1, at least one exercise on the right; RO3 3 to a third; Senioren one change by the first or the last card
- [x] Follow-ups: 3-301 / 3-314 / 3-324 → 2-214 instead of 3-302, 3-329 like 3-301, 2-211 + 3-308 / 3-309, 2-212 − 3-302 + 3-321, 3-321 `endSide: 'left'`
- [x] Geometry by hand for the new cards (no animations yet); Z-028/029 turn 210
- [x] Revised 2027 cards have no animation (`animationOfCard`, `CZ_2027_REVISED`), a 2027 course with one is not walked through (`canWalkThrough`)
- [x] Tests (`cz-2027.test.ts`): data, the codes that changed meaning, D0e, the side rules card by card and the planner, ~250 decks and courses of every class and field valid and laid out (D0e dealt and turned), at most twice a card; 2026 and FCI decks identical to `main` (1 200 compared seed by seed)

R22b — animations:

- [x] A 2027 animation set (`AnimationSet` `CZ-2027`, `exercisesOf`, `EXERCISES_IN_2027`): its own exercises where 2027 does a card differently, the 2026 ones otherwise, captions stating a 2026 rule swapped (180° "na ploše listu A4"). The revised cards whose 2026 animation already shows the 2027 exercise keep it (`SAME_IN_2027`: no step back into the front in any animation, 180° turned on the spot, the 5 m to a jump, the 3–5 m cone, …)
- [x] 90° from a stop in one foot movement (1-103–106, 1-119/120, 2-201/202, 2-223/224, `higherExercises2027`): turning away from the dog the foot on the turning side turned on its heel, the dog given a moment to come round before the team walks on; turning towards it the other foot across in front (a T — the author, 2026-11-04), half a metre ahead so the closing foot does not sweep under it. Z-028/029 at 210°. Every frame checked from either leg (216 tests)
- [x] New cards from the building blocks (2026-11-04): cik-cak Z-033/034 (Z-006's turn, two steps — 1 m, nearer the legs came too close —, Z-007's), Z-035 (Z-024's step, down without sitting), Z-036 (2026's 1-116 with two steps between the turns — whole steps and the feet closing up, "oba kroky musí být zřetelné": walked, they ran into the turns, the author 2026-11-05), 1-116's 2027 exercise (stand, a step, stand), 2-234 (1-102 to the left), 3-330–3-332 (FCI 419 / 318 / 317 with the national card; the signal in the middle of the exercise space, 0.2 m before the usual stop — the author) — 306 frame tests for 2027
- [x] 90° in one foot movement as the regulation has it (2026-11-05, the author: "měli bychom ctít řád"): the turned foot, then one step with the other foot in the new way (2-201/202: and the turned foot closing up), no closing step between. The dog keeps to the handler's foot on its side, not to the body — "k noze" is to the leg (the author; `footwork.dogByFoot`): it sits still while that foot stays, whatever the other one does ("u pravého vedení je to pravá noha, kterou má následovat"), and goes with it as it moves, 0.2 m further out and 0.05 m further back than at heel while the handler is half way round (its head off the thigh), settling at heel by the body once the turn is done (moving to it twice, it stepped under the handler's foot). Lining up with the half-turned body, or heading straight for its place by the new way, it went into the handler. Turning away from the dog an L (the foot on the turning side turned a little ahead); towards it a T — the foot on the dog's side turned in, its heel against the other foot, out of the dog's way: "T-obrat … dá psovi prostor pro záď" (the author's note, 2026-11-05; first the other foot went across in front, which twisted the handler over crossed legs, the Løype video "Jak začít s Rally obedience II. díl – obraty", 15:30, showing the T). The step in the new way 0.18 m (the author: half of the first 0.35 m, smoother). Walking on (1-103/104, 1-119/120, a dynamic exercise) the team waits for the dog only till it is 0.2 m from its place (the author: "u dynamického cviku tam stojí"), the dog going over at 0.8 m/s: the turn takes 1.4–1.8 s (up to 4.1 s before), with a stop 1.4–1.9 s. Then the author's review on the dev server (2026-11-05): after the turn and the sit the dog slid over to the handler (1-106, 2-202) — the step ended once the dog was headed for its place, its body (waiting for its paws) still 10 cm out; now it ends once the body is at heel by the body, before it sits (≤ 1 cm left, as any sit). The dog "cuká" turning away from it (2-224 on the right): it swung round with the handler's body till its foot moved, then darted for the side of that foot and stopped and went again at heel. Now it waits where it is (giving way only as the body comes over the turned foot), and when its foot moves — that foot's step the last — goes straight for its place: in an arc round the handler (straight across, it passed close behind them, its head into a hip), at a trot (walking, one paw at a time, its body kept waiting for its legs), setting off and slowing at 2.5 m/s², its place never more than 4 cm ahead of its body, turning as it goes (1.2 rad/s at least) — its speed changing as smoothly as on 2026's turns (frame to frame ≤ 0.48 m/s, 2026: 0.43–0.63)
- [x] 1-127–1-130 (2026-11-05): the same turn out of the walk — "nur eine Fußbewegung" without "aus dem Stand" — then "mit dem anderen Fuß einen Schritt in die neue Richtung, schließt einen weiteren Schritt an und bleibt stehen", the dog lying down / standing as the handler stops (`walkTurnTwoSteps2027`). As the club's video of the new cards shows it (https://www.youtube.com/watch?v=amY4voW6xrA, 2:44 and 2:54; the author: "nejdříve dát pravou nohu na místo a pak teprve zarotovat chodidlem"): the inner foot comes down beside the other one, the handler stands a moment, turns on it — on its heel, the hips going half way round with it (`HEEL_TURN`, the body turning with its feet) — and walks the two steps at an ordinary length (0.35 m each). The same from either leg (the author: a T out of the walk towards the dog looked odd) — towards the dog it makes room by the foot as it turns (~0.2 m out) and comes back in with the steps. Steps out of the walk could not turn till now (FCI's side steps and 312's stride go straight on): turning, the body now turns with its feet, ends over them as standing and the dog is not sent over as for a side step (`turnsOutOfWalk`); a foot can turn on its heel where it stands (`BipedStepper`, a step set by hand that only turns it); turned away from it, the dog keeps level with the team going on (heading for where it would stop it swung out wide, into the card). The card in its usual place (moved 0.25 m off at first; the author: it began too far from the card). From either leg (`RIGHT_SIDE_NEW_IN_2027`, `rightSideCards`: the first new 2027 cards played from the right). Every other animation unchanged, 2026, 2027 and FCI (compared frame by frame with `main`)
- [x] 3-302, 3-328, 3-329 and the leave pairs (2026-11-05): 3-328 "voneinander weg" is FCI 405 with the national card; 3-302 two jumps is FCI 320 where the plan has them (3 m and 7.5 m on, 1 m to the dog's side), from the right the dog sent 1 m on, past the card on its side ("Das Sicht- bzw. Hörzeichen für den 1. Sprung kann auch nach dem Ende des Arbeitsbereiches gegeben werden"); the jumps only in a line for now — "in einem Winkel von bis zu 90°" to either side, the handler on the inside or the outside "podle toho, jak to rozhodčí postaví, protože řád nic takového zatím nespecifikuje" (the club's video, 8:09): an angled variant once judges have instructions. The leave pairs take their follow-ups from the 2027 rules (`pairIn2027`): 2026's 3-302 (into the front from aside) plays as 2-214 after 3-301 / 3-314 / 3-324 — the 2027 set offered "3-302", two jumps in 2027. After 3-301 the handler goes off at a slant away from the card's side, to the left (the club's video, 3-329 at 5:53, both ways round; `awayFromTheCard`; the plan's follow-up to the left too); 3-329 is 3-301 with the dog left standing (`standingFor3301`), from either leg; the adapted pairs are frame-tested (`ADAPTED_IN_2027`)
- [x] 2-233 (2026-11-05): the team stops facing the cone, the dog standing; sent round it clockwise from the left leg (anticlockwise from the right), straight back without stopping and behind the handler into heel at the leg it set off from (`sendTo.andBack`, `roundConeAndBack`: up the cone's far side from the handler, back to their other side, D0a's way round behind them). The cone where the plan has it, 2 m on straight ahead (VDH allows up to 90° to either side — not yet); the dog trots briskly (1.8 m/s: at a gallop it swung round behind the handler too fast for its paws), never breaking into a gallop (a moment's catching up took it into one it kept — the author: "obíhání cvalem není moc reálné"; only full-speed recalls gallop). Back to the handler's right side it comes between them and the card, so the handler stops 0.3 m further left in the square ("bis zu 120 cm seitlich links vor dem Schild"); the team then on past the cone on the left, the card being right. From either leg
- [x] 1-126 (2026-11-05/06): round two cones with a change of side behind, after the card's diagram (`roundTwoCones`): in left of the first cone, right through the gap, anticlockwise round the second cone (the dog inside), right through the gap again and at once down round the first cone in a 0.75 m bend, 1.05 m off it ("kolem prvního kuželu"). Both crossings on the circle round the second cone, 1.05 m from it (0.1 m wider than the spirals': at theirs the handler's foot went into the dog's hind leg), so 0.45 m from the first; at a slant, or square through the gap's middle, the dog came over the second cone; a moment straight either side of the loop (from a bend right into a loop left at once the handler's legs crossed). The change, as the author put it after two tries (a change behind as on a walk swung the dog out wide and 2 m on): at the second crossing the dog eases off between the cones (0.6 m/s), lets the handler go on round the bend, and comes on a tighter line from the far cone towards the near one, 0.6 m off it, up into the right leg — never out round the cones nor past the handler's left side; the handler slows past the cone till it is there, then on at the pace (a course step can carry the dog's own way, `course.dogRuns`, with a top speed, `DogRun.most`). The plan's geometry read off the animation. From the right leg (2026-11-06): the cones 0.3 m further off (the dog between the handler and them, as far from them as the handler is with it on the left), the loop close round the second cone (0.6 m: the dog outside it, and between the handler and the first cone in the gap; at 0.55 m a shoe came onto the cone's plate), and the change the other way: the handler turning down towards the dog, it all but stops in the gap (0.25 m/s for its first 0.6 m, `DogRun.slowFor`) till they have turned down ahead of it, then trots across behind them into the left leg, outside the bend
- [x] 2-230 / 2-231 as 2027 does them (2026-11-06): the dog left sitting, the handler one step forward and a stop (new in 2027), the feet turned 90° — on the heel of the foot on the turning side, as 1-127's — one step the new way with the other foot, the turned one closing up, then the dog called into heel (`stayStepTurnStepRecall2027`). Turning towards the dog the step is 0.5 m (at 0.35 m, called round into heel on the spot, its head swung into the handler's hip). From either leg (from the right 2026's script of its own played at first — `fromTheRight` swapped it in, `builtFromTheRight` now; found comparing every animation with `main` before the PR)
- [x] D0e (2026-11-06): as the club's video shows it (variant A, 1:55; the author: "koukni i na to video"), the dog left in front in the position it is in — sitting, standing or lying ("Nach Vollendung der Frontposition signalisiert der HF dem Hund zu bleiben"; Frontposition is Vorsitz, Vorsteh or Vorplatz) — the handler steps aside off its head, on beside it and turns about there, the dog at the leg it set off from, sitting up there into the basic position ("Das Team nimmt die Grundstellung ein"; Grundstellung, S. 16: "Der Hund setzt sich … an die Seite des HF" — the author asked: lying in front, Z-032, it sat first; then it sat while the handler's feet still closed up after the turn — now once they are still), the team then the other way (`D0E_STEPS`, `withD0e`): a step aside first — stepping on at a slant a hip went into the dog's head, turning on the spot in front of it an arm swung into it, three or four steps round it crossed the handler's legs. From either leg, with every card into the front whose finish is its own (Z-014, Z-025, Z-032, 1-108, 1-114, 1-115, 2-221, 2-222; not 3-323 nor the leave pairs' recall cards); the steps no longer wait for a dog left in front to follow. On the plan D0e turns the team about and takes it 0.44 m on and 0.45 m to the dog's side from where it stands with the dog in front — a card's `front`, read off the animations, not its `exit`, where D0a–d's finish leaves (1-114's swerve round its D0 card) — `withSupplementary(card, d0, side)`; 2026's and FCI's decks unchanged (480 compared with `main`). 2027 courses with D0e walk too: 27–30 of 30 a class (RO3 18), the walkthrough test and 30 seeds a class clear of every stand. (Seen on the way, not D0e's: RO3-2027 seed 20, the dog 0.28 m off 1-125's own card leaving it on the right — 2026's animation in a new layout.)
- [x] 2027 courses walked through (2026-11-06): `canWalkThrough` and the walkthrough's choice of animation take 2027's sets (its own animations, the right leg's `rightSideCards`, the leave parts with 3-329's and without 2026's 3-302 recall); a course with D0e (not animated yet) is not walked through — about half to two thirds of 2027 courses walk. 2027's plan geometry kept in step with its animations by the geometry test as 2026's (`figures-geometry.test.ts`, R22b block): Z-036's exit, 2-233's cone and exit with the handler 0.3 m left in the square, 3-302's exit past the second jump; Z-036 came out of its steps turned 13° on (a foot still turning as the steps began, `footworkOffset`), 1-126 from the right now stops 0.3 m left so its cones are the plan's. Walking 2027 courses through showed two more: the dog's own way on a course step (1-126) was not carried into the walkthrough's frame, so the dog never came up and the team walked on 10 m through the next card (`inWalkthrough`); and out of 1-115's side step towards a card a little to the other side the team went over at once, through its own card ahead — now straight on past a stand across the way first (`standAcross`), going over in the 0.6 m left after it. Then the author on a walked 2027 course: "u přechodů mezi kartami se tým srovnává v ostrých úhlech … už jsme to řešili" — the team went all but straight and over in a jog at the end (80–124°/s; in 2026's courses too): waiting to go over until past a stand beside its way (`pastStand`) counted the next card's own, beyond where the team goes over to, and stands that going over at once keeps 0.8 m clear of anyway. Now neither: the team drifts over the whole way (most ways between cards turn at under 30°/s, 13°/s typical; 2026's walkthroughs smoother too), a sharper bend left only round a card in the way (the author: "když tým obchází kartu … je ten ostřejší úhel v pořádku"). The walkthrough test walks 15 2027 courses, every class; 30 seeds a class checked for anyone near a stand

### R23 — National 2026 / 2027 switch

- [x] Regulation choice (2026-11-06): on the home page above the classes, "Národní zkušební řád: 2026 / 2027 – připravovaný" (a choice of its own rather than in each class's setup — the classes are the regulation's), the national classes of the chosen one listed with FCI-ROB, the other's reachable by address; remembered (`regulation` in local storage), until chosen 2026 before 1 April 2027 and 2027 from then on (`defaultRegulation`); with 2027 a note that it follows VDH 2027 and the texts and new cards are ours till the Czech text
- [x] Card images of the new cards and of 1-116 / 3-302 (2026-11-06): ROTA's own cards, not VDH's (no consent yet) nor text only (the author: "dát jen textový popis nemá žádnou hodnotu") — "něco mezi FCI a národním řádem": a navy arrow outlined in teal for the team's way, the dog's own way dashed, the steps numbered on the arrow, the position a teal badge with the word filling it (no dog drawn, no footprints — the author), a rounded coral STOP instead of the octagon, cones and jumps seen from above; the name below, the code top right, a note at the foot that it is our take until the official Czech cards or VDH's consent (also on `/o-aplikaci`). Drawn in code (`scripts/cards/rota/`, `bun run cards:draw`), 19 cards, 0.8 MB. The 80 changed cards keep their 2026 image (the author). Each card we draw links to its original VDH card, the PDF opened at its page (`cz-2027/vdh-cards.ts`; linked, not shipped)
- [x] Feature item `regulation-2027`, the guide's class step, the About page's sources (2026-11-06)

### R24 — German UI

- [ ] VDH's consent to use its cards and texts (letter 2026-11-04)
- [ ] `de.json`, language choice (default from the browser), German announcements (`announce.ts`, de-DE voice), About page, guide and feature list in German, feedback in German
- [ ] Review by a German speaker (none yet)

### R25 — VDH content

- [ ] VDH card images (`VDH_RO_RW_2027_Schilder.pdf`: vector, page → code from the text layer) and German texts proofread
- [ ] FCI descriptions in German

### R26 — Offline packs per regulation

- [ ] Only if the precache passes 25 MB: the core plus the chosen regulation's cards offline, another regulation's fetched when chosen

### R27 — Launch in Germany

- [ ] Credits to VDH, a German tester, announced where German handlers are; `rotapp.de` maybe

Each phase ends green on `bun run format && bun run typecheck && bun run lint` plus its
own tests, and is committed separately.

## 12. Hand-made course (R11)

Requested by users (2026-10-19): enter a whole course by hand — typically a course plan
from a training or a competition — and walk it like a deck.

- **The order is the user's.** The editor never refuses or reorders a card; it checks the
  order against the sequencing rules of §5 and shows each broken rule at its card in
  plain Czech, with what would fix it ("Po kartě 2-211 musí následovat 2-213, …"). The
  check is the independent validator of D8 — the same code that verifies the dealer.
- **Only regulation rules.** "Dealt twice" is the dealer's policy, not a rule: the national
  regulation (§5.4) only sets the course size and card range, so a card may come twice;
  FCI keeps its "maximálně dvakrát". Course size and the FCI point mix are not checked —
  a training course can be any length. The regulation's own side rule applies: a D0
  card brings the dog back to the left leg.
- **"Kontrolovat dle směrnic"** (national classes, off by default, remembered with the
  course, `smernice=1` in the URL; since R18 the level "Směrnice" of one four-way choice, next to
  off, the regulation and strict) adds the judges' guidelines of §5: card repeats,
  required exercises, RO-Z's balance, right-hand stretches. Course size stays out even
  then. Never "závodní" in the label — the course is a training one (see R10 feedback).
  The validator reports the guidelines as structured issues like the rest; each required
  exercise has a short Czech `label` in `cz/classes.ts` for the warning.
- **No field layout.** A hand-made course is not laid out (the planner places cards
  while dealing; a fixed order may not fit). Possible later: lay out a given order.
- **Shared by a trainer** (author, 2026-10-19): a whole course or just a sequence of a few
  exercises. "Sdílet" in the editor sends the course page (`/parkur?poradi=…`) — the
  recipient walks it, prints it or takes it into their own editor. "Kontrolovat pořadí"
  (on by default, `kontrola=0` in the URL when off) silences every warning, for the
  sender and the recipient: a five-card sequence needs no follow-up rules.
- **Where it lives.** The course being edited is in local storage per class (D2); walking,
  printing and sharing put it into the URL (`poradi=Z-003,Z-014.D0a,2-211`) like a deck.

## 13. Exercise animations (R12, proof of concept)

The idea (author, 2026-10-21): a short 3D animation per card showing how the exercise is
done — the handler and the dog, the position of the body and the legs. Built as a POC on
a hidden page; whether it grows depends on the community's interest.

- **Box figures, no models.** Downloaded dog models (Quaternius and similar, CC0) only have
  game animations — no sit, no down — and would need Blender work anyway. Figures built
  from boxes in code (90s game style, accepted by the author) cost no assets or licences
  and pose exactly as the regulation needs. Paws and shoes are coloured by side (blue left,
  orange right) so a viewer can tell the legs apart.
- **Walking that reads.** The handler's legs are driven by the feet: heel strike, flat,
  push-off over the toes, the weight-bearing point moving at exactly the walking speed;
  step cycles advance with the distance walked, so nothing slides when the team speeds up
  or stops. At heel the dog trots.
- **Exercises are data.** Each card is a short script (`lib/figures/exercise.ts`) citing
  the regulation; the team stops in the square left in front of the card (§5.3.1). Order
  of sources: regulation → judging guidelines → video. The Psí škola ABS overview videos
  (2024 rules; downloaded for private study only, never committed or shown in the app)
  settle what the text leaves open — timing, paths, footwork.
- **three.js** through `@react-three/fiber`, loaded only on `/animace` (still precached
  with the rest: the precache grew from 17.6 to ~20.3 MB, under the 25 MB budget).
- **Not linked, `noindex`.** The author shares the address to ask whether the animations
  are wanted before more cards are scripted.

## 14. Roadmap: course plan and walkthrough (R13–R19)

The author's long-term aim (2026-10-27): plan a course on the field for every class and
walk it through in animation. It had diverged — FCI has a field plan (R10) but no
animations, the national classes animations (R12) but no plan.

- **CNDC does not block the national plan.** ROTA builds every card as its own station,
  which the regulation and the guidelines allow; several cards at one station (R18) join
  later, once the answers to the questions from 2026-10-20 are in.
- **The animations give the plan its geometry.** Each animated card's script already says
  how the team comes in, turns and leaves — the per-card geometry R10 needed by hand for
  FCI. Cards not animated yet get it by hand.
- **Walkthroughs only where every card is animated** (the author, 2026-10-27): RO-Z and
  RO1 first (RO1 complete after R13); the plan for RO2, RO3 and RO-V can come without a
  walkthrough, which joins after R17 — no course with a card missing its animation.
- **The dog on the right first** (the author, 2026-10-27): a walkthrough follows the dog's
  side, and RO-Z and RO1 courses may start "R" — so R15 before the walkthroughs.
- **Order:** R13 → R14 → R15 → R16 → R17 → R18 (when the answers come) → R19.

## 15. Regulations and languages (R20–R27)

The Czech regulation from April 2027 takes over the German VDH Regelwerk Rally Obedience 2027
(announced by the Czech club on 2026-11-02; VDH valid from 2027-01-01; both PDFs in
`podklady/2027/`), and FCI is the same everywhere — so the author's idea (2026-11-04): offer
ROTA to German handlers too, with the VDH regulation and a German UI, next to a national
2026 / 2027 switch.

- **2027 is one piece of work for both.** The Czech 2027 regulation is VDH 2027 in Czech: the
  dealer's rules, the new cards, the geometry and the animations are done once; the German
  version adds texts, a translated UI, card images and VDH's consent.
- **Three separate things**, until now one: the regulation (cards and rules — CZ 2026, CZ 2027,
  VDH 2027, FCI), the language of the card texts (Czech, German; FCI both) and the language of
  the UI (by the browser by default). The user picks the regulation; its classes follow.
- **Codes are not stable across regulations**: 1-116 is "2 × čelem vzad" in CZ 2026, "Steh – 1
  Schritt vorwärts – Steh" in VDH 2027 (the double about turn moved to B-036); 3-302 is a recall
  from an angle in CZ 2026 and two jumps in VDH 2027. A card is therefore `(regulation, code)`.
- **Rights.** The VDH regulation: "Die Nutzung dieser Satzung durch die dem VDH angeschlossenen
  Mitgliedsvereine im Rahmen der Verbandsarbeit ist gestattet. Im Übrigen bleiben alle Rechte
  vorbehalten." — no VDH card or text ships before VDH agrees (letter 2026-11-04). R20–R23 do
  not wait for it: they are needed for the Czech 2027 anyway.
- **Offline size.** The last build (2026-10-29) was 23 MB: card detail pages 9.9 MB (215
  prerendered pages, ~46 kB each), card images 8 MB, JS 2.5 MB. VDH's cards are simple vector
  graphics (~3–4 MB for 141 cards, estimated); two more regulations' detail pages would add ~17
  MB — hence R20 first, and packs per regulation (R26) only if still needed.
- **Order** (author, 2026-11-04): R20 → R21 → R22 → R23 (the Czech 2027 done), then R24–R27 once
  VDH answers. No German tester yet.
