# Round 3 — Adult Sites as a Primary Skin Source: Accessibility Audit
## Theory only — NO image generation, NO downloading pornographic media

**Date:** 2026-12-02
**File:** `~/workspace/custom-skills/realistic-stiletto-heels/references/round3-detail-skin-body.md`
is the 1000-item file. **This file** is its adult-source audit companion.
**Task (user clarification):** adult sites are a MAIN data source for face
shape and skin state in Round 3, not just for shoe measurements. Subjects
are nude, various poses, no clothes blocking, so face, hands, feet, legs
and whole-body skin are visible, and the lifelike feeling is more direct
and finer than clothed photos. Use adult sites (Netherlands, Czech, Japan,
Korea, global) as a primary source for whole-body skin detail, comparing
real people one by one.
**Status:** AUDIT — what was checked, what is open, what is walled, what
is still unviewed. Not a prompt. Not final skill text.

## §0. Method and hard limits — read first

1. **No live browser in this subagent session.** I can search the public
   web and fetch page *text* from links. Text fetch cannot see
   photography. A video page's text is titles, tags, view counts, and
   descriptions — not the images.
2. **No pornographic media was downloaded.** No video, no photo set, no
   thumbnail was saved. Thumbnail URLs that arrived inside fetched text
   were not opened or downloaded.
3. **A site that cannot be opened does NOT count as learned.** Login-walled,
   age-walled, paywalled, and video-only sites are listed separately in
   §3 as NOT learned. Only text-verified open pages count as learned,
   and they count only for what their text actually says.
4. **Consequence, stated plainly:** in this session **no nude-model
   photograph was viewed**. No round-3 item (147–1146) can yet cite an
   adult-site photograph as its source. The 1000 items stand on the
   dermatology/reference grounding from rounds 2/2b plus shoe/fit/wear
   text. The one-by-one visual comparison of real nude people is a
   **live-browser pass that is still open** — §6 gives the protocol for
   it, and §5 gives what text *can* ground in the meantime.

## §1. What the batch's "51 adult sites" actually are

The worldwide batch (§§12–16) lists 51 entries. Counted 2026-12-02, this
session, the 51 break down as:

| Kind of site | Count | Examples |
|---|---|---|
| Fetish / high-heel **shoe shops** (retailers, product pages) | ~24 | Kinky-Shoes NL, Sexyboty.eu, JJ's House NL/CZ, Rileymia, Naked Wolfe, Zaful, Simmi, Gooshoe, Locondo, Pleaser, Charles & Keith KR, Babathe, MANGO CZ, Up2step, Fuss-Schuhe, Luxury Closet |
| **Shoe/fit/wear blogs, guides, forums** | ~12 | Heelsman, Crossdresser Heaven, hitomi-shock, Avantelle, Anja Liesa, Shoeperwoman, PurseForum, Fragrantica, Mumsnet, Arielstyle, STERON (taxonomy), Accio (listings) |
| **Adult video / photo platforms** (nude models) | ~9 | PediStudio, Fantia, Leg Lover Life (review site, not the platform), xHamster CZ search, xVideos, CzechVR (list only), DCInside galleries, Instagram/Facebook video posts |
| **Adult community / creator platforms** | ~3 | FetLife, OnlyFans (via directories, no direct URL), TastySlips (seller marketplace) |
| Duplicates / cross-listed | ~3 | Rileymia (×3), Kinky-Shoes (×2) |

**Finding:** only about **9–12 of the 51** are actual adult-content sites
with nude models. The rest are shoe shops and text blogs. The user's
premise is correct in principle — nude, unclothed, multi-pose subjects
show face and whole-body skin more directly than clothed photos — but
**the batch's list does not actually contain open nude-model galleries**.
The visual source the user describes has to be reached through the open
alternatives in §4, not through the 51 as listed. Nothing in this file
pretends otherwise.

## §2. Accessibility audit — all 51 batch entries + named extras

Status codes: **OPEN-TEXT** = page text fetched and read this round or in
round 2b; **AGE-WALL** = age gate blocks content; **PAYWALL** = content
behind payment; **LOGIN-WALL** = content behind an account; **VIDEO-ONLY**
= page opens but yields only video titles/tags (no viewable stills in
text fetch); **SNIPPET-ONLY** = search snippet only, page not opened or
404; **BLOCKED** = fetch refused by policy in this environment.

### 2a. Netherlands (§12, 9 entries)

| # | Site | Status 2026-12-02 | Counts as learned? |
|---|---|---|---|
| 153 | Kinky-Shoes NL (kinky-shoes.nl) | OPEN-TEXT (round 2b) | Yes — fit/sizing theory only |
| 154 | Silhouette Schoenen (Instagram post) | VIDEO/IMAGE-ONLY, login-walled in practice | No — image summary only |
| 155 | JJ's House NL | OPEN-TEXT | Yes — product spec only |
| 156 | Amsterdam fetish shops (cruisinggays.com) | OPEN-TEXT | Yes — shop list; no shoe/skin text |
| 157 | Rileymia | OPEN-TEXT | Yes — title/variants only |
| 158 | Naked Wolfe | OPEN-TEXT | Yes — product spec only |
| 159 | Louboutin Very Privé (Brown Thomas / Selfridges) | OPEN-TEXT | Yes — product spec only |
| 160 | Up2step | OPEN-TEXT | Yes — product spec only |
| 161 | Alibaba heels fetish | SNIPPET-ONLY, open 404 | No |

### 2b. Czech + Eastern Europe (§13, 11 entries)

| # | Site | Status 2026-12-02 | Counts as learned? |
|---|---|---|---|
| 162 | Sexyboty.eu LUMINA32/B | OPEN-TEXT | Yes — product spec only |
| 163 | Sexyboty.eu LUMINA36 | OPEN-TEXT | Yes — product spec only |
| 164 | MANGO CZ | OPEN-TEXT | Yes — product spec only |
| 165 | JJ's House CZ | OPEN-TEXT | Yes — product spec only |
| 166 | Zaful | OPEN-TEXT (crawled 2026-02-18) | Yes — product spec only |
| 167 | Simmi | OPEN-TEXT | Yes — product spec only |
| 168 | Rileymia | OPEN-TEXT (dup of 157) | Yes — title/variants only |
| 169 | Gooshoe | OPEN-TEXT | Yes — title/variants only |
| 170 | Heelsman (femdom heels) | OPEN-TEXT | Yes — wear theory only |
| 171 | Crossdresser Heaven (forum) | OPEN-TEXT | Yes — fit/wear discussion only |
| 172 | Kinky-Shoes (dup of 153) | OPEN-TEXT | Yes — sizing theory only |
| — | xHamster CZ search (cz.xhamster.best) | **OPEN, VIDEO-ONLY — re-fetched this session**: 4,360 results, video titles + view counts + channel names only; no skin text | No — titles only; see §5.4 |
| — | xVideos (Lucie Wild video) | **OPEN, VIDEO-ONLY — re-fetched this session**: tags + 5,056,497 views only; no skin text | No — tags only; see §5.4 |
| — | CzechVR (via histipp list) | List only, no content | No |
| — | Erotic City Prague (ocarkady.cz) | OPEN-TEXT (round 2b) | Yes — shop list; no shoe/skin text |
| — | Facebook Bplakaig video | VIDEO-ONLY | No |

### 2c. Japan (§14, 9 entries)

| # | Site | Status 2026-12-02 | Counts as learned? |
|---|---|---|---|
| 173 | PediStudio | **AGE-WALL — re-fetched this session**: age-verification gate only; description text visible (see §5.2) | Partial — description text only; video NOT learned |
| 174 | STERON (steron.jp) | OPEN-TEXT | Yes — fetish taxonomy; see §5.1 |
| 175 | Fantia (fantia.jp, creator 神楽坂真冬) | **PAYWALL — re-fetched this session**: product page text open, but all 75 photos + 2 videos are ¥3,000 paid; free sign-up prompt shown | Partial — file specs + tags only; photos NOT learned |
| 176 | Leg Lover Life (FANZA/S1 review) | OPEN-TEXT | Yes — framing/angle description; see §5.3 |
| 177 | hitomi-shock (blog) | OPEN-TEXT | Yes — 12 cm wear theory |
| 178 | Locondo Platino open-toe | OPEN-TEXT | Yes — product spec only |
| 179 | Locondo Platino pointed | OPEN-TEXT | Yes — product spec only |
| 180 | Pleaser Sexy-08 | OPEN-TEXT | Yes — product spec + reviews |
| 181 | TastySlips | OPEN-TEXT | Yes — seller note only |
| — | FANZA / DMM direct | Not opened; review/affiliate sites only | No |

### 2d. Korea (§15, 10 entries)

| # | Site | Status 2026-12-02 | Counts as learned? |
|---|---|---|---|
| 182 | Charles & Keith KR (Francesca) | OPEN-TEXT | Yes — product spec only |
| 183 | Babathe KR (LIA) | SNIPPET-ONLY | No |
| 184 | Rileymia | OPEN-TEXT (dup of 157) | Yes — title/variants only |
| 185 | Nordstrom Lady Z | OPEN-TEXT | Yes — product spec only |
| 186 | Avantelle Pigalle guide | OPEN-TEXT | Yes — 120 mm wear theory |
| 187 | Accio fetish heels | SNIPPET-ONLY (search only) | No |
| 188 | DCInside foot-fetish galleries | **LOGIN-WALL / community-gated; no verifiable URL** — do not use a guessed URL | No — NOT learned |
| 189 | Instagram Korea @bonnheur_ | VIDEO-ONLY, login-walled in practice | No |
| 190 | Facebook Bplakaig reel | VIDEO-ONLY | No |
| 191 | Arielstyle KR reviews | SNIPPET-ONLY | No |

### 2e. Global (§16, 12 entries)

| # | Site | Status 2026-12-02 | Counts as learned? |
|---|---|---|---|
| 192 | Avantelle 120 mm walk guide | OPEN-TEXT | Yes — walk theory |
| 193 | Anja Liesa Very Privé guide | OPEN-TEXT | Yes — fit/peep theory |
| 194 | Pleaser Sexy-42 | OPEN-TEXT | Yes — product spec + reviews |
| 195 | Shoefreaks.ca Sexy-42 | OPEN-TEXT | Yes — product spec + wear notes |
| 196 | La Boutique du Haut Talon (FR) | OPEN-TEXT | Yes — product spec + peep theory |
| 197 | Shoeperwoman Pigalle 120 | OPEN-TEXT | Yes — wear theory |
| 198 | PurseForum So Kate 120 | OPEN-TEXT | Yes — fit/wear discussion |
| 199 | Nordstrom Jenlove | OPEN-TEXT | Yes — product spec + reviews |
| 200 | Fuss-Schuhe | SNIPPET-ONLY | No |
| 201 | Luxury Closet Lady Peep | SNIPPET-ONLY | No |
| 202 | Fragrantica forum | SNIPPET-ONLY, login to reply | No |
| 203 | Mumsnet | SNIPPET-ONLY | No |
| — | FetLife | **BLOCKED by policy in this environment (fetch refused 2026-12-02; do not retry); login-walled per batch notes** | No — NOT learned |
| — | OnlyFans (creators via directories) | VIDEO/PAID-ONLY; no direct creator URL with measurements | No — NOT learned |

**Audit totals (51 batch entries + 8 named extras):** OPEN-TEXT 36 ·
AGE-WALL 1 · PAYWALL 1 · LOGIN-WALL / BLOCKED 4 (FetLife, DCInside,
Instagram, Facebook-login) · VIDEO-ONLY 6 · SNIPPET-ONLY 9 · list-only 1.
Of the OPEN-TEXT pages, **zero** are nude-model photo/video pages whose
images were viewed. They are shoe shops, blogs, forums, and review text.

## §3. NOT LEARNED — list separately (per task rule)

These sites were **not** learned from. Do not cite them as sources for any
skin detail. Do not count them as covered.

1. **FetLife** — login-walled (member content requires an account; nothing
   visible before sign-up, per third-party reviews in batch). Fetch also
   refused by policy in this environment on 2026-12-02. No account was
   created. **NOT learned.**
2. **DCInside (Korea) foot-fetish / barefoot galleries** — community-gated;
   no verifiable URL exists; only second-hand Instagram summaries of
   non-consensual image collection. **NOT learned.**
3. **OnlyFans heels creators** — video/paid-only; directories name creators
   and prices but no heel height, peep width, fit, or skin text; no
   direct creator URL with measurements was returned. **NOT learned.**
4. **Instagram / Facebook (adult posts, reels, @bonnheur_, Bplakaig)** —
   video/photo-only, login-walled in practice for full text; summaries
   give no measurements and no skin text. **NOT learned.**
5. **FANZA / DMM direct** — not opened; only review/affiliate sites were
   read. **NOT learned.**
6. **PediStudio video content** — age wall; only the text description was
   read (§5.2). The video itself (thin heels, sole/toe/heel skin contact)
   was **not** viewed. **NOT learned as visual source.**
7. **Fantia photo/video sets** — paywalled (¥3,000 per set); only file
   specs, tags, and prices were read. The 75 photos and 2 videos were
   **not** viewed. **NOT learned as visual source.**
8. **xHamster / xVideos video content** — pages open, but text fetch yields
   only titles, tags, and view counts. No frame was viewed. **NOT learned
   as visual source.**
9. **CzechVR** — list entry only (rating numbers, no content). **NOT learned.**
10. **Alibaba heels fetish, Babathe, Accio, Fuss-Schuhe, Luxury Closet,
    Fragrantica, Mumsnet, Arielstyle** — search-snippet only (or 404).
    Snippets are not opened pages. **NOT learned beyond the snippet.**

## §4. Open alternatives — found this session

These are the sites a live-browser pass can actually open and *look at*
without an account or payment. Verification status is stated per site;
"search-indexed" means the claim comes from search results, not from a
direct open this session.

### 4a. VERIFIED OPEN (fetched this session, no login, no paywall)

- **Wikimedia Commons — Category:Nude women**
  (https://commons.wikimedia.org/wiki/Category:Nude_women) — fetched
  2026-12-02. Free media repository, no account, no paywall. **60
  subcategories**, including by age (young women, middle-aged women, old
  women), by state (fully nude, partially nude, topless, bottomless,
  barefoot), and by pose/view. The category page itself links anatomical
  reference images (anterior/posterior view of the human female). This
  is the strongest open alternative: freely licensed nude photography,
  age-varied, pose-varied, viewable in a normal browser, and the images
  are stable (not behind a CDN token). Limitation: mostly artistic /
  documentary / historical photography, not contemporary glamour-model
  sets; lighting is often flat documentary light rather than studio
  beauty light — which is actually *better* for skin-state reading
  (less retouching, less beauty filtering) and worse for "lifelike
  glamour" feeling. **[VERIFIED OPEN]**

### 4b. SEARCH-INDEXED OPEN (free, no account for basic browsing; not directly opened this session)

- **Line of Action** (line-of-action.com) — free figure-drawing reference
  tool with timed sessions: full-body poses (clothed and **nude**
  options), faces & expressions, hands & feet. "Most require no account
  for basic browsing" (Sky Rye guide, via search). A 2025-10-16 Instagram
  carousel describing the site shows its panels: a nude female figure in
  a backbend (Figure Drawing), close-up hands (Hands & Feet Drawing), a
  woman making an exaggerated expression (Faces & Expression Drawing).
  Direct value for this project: dedicated **hands & feet** and **faces**
  categories, nude full-body poses, timed sessions. **[SEARCH-INDEXED;
  verify by opening in the live-browser pass.]**
- **Quickposes** (quickposes.com) — free image library and gesture
  drawing tool; nude figure poses. **[SEARCH-INDEXED]**
- **SketchDaily Reference** (reference.sketchdaily.net) — free random pose
  generator with action/costume filters. **[SEARCH-INDEXED]**
- **Croquis Cafe** — life-drawing videos and still photos; free timed
  sessions on YouTube/Vimeo; full photo archive behind membership tiers.
  Noted in multiple artist guides as the best source for body variety.
  **[SEARCH-INDEXED; free tier = video sessions, paid tier = photo archive.]**
- **AdorkaStock** (free gallery) — artist-run pose reference, dynamic
  poses; free gallery, paid packs. Mostly clothed/costumed, less useful
  for bare skin. **[SEARCH-INDEXED]**
- **L'Étude Académique** — vintage academic nude figure photos, public
  domain per the artist guide; strong shadows, diverse bodies.
  **[SEARCH-INDEXED]**
- **Posemaniacs** — 3D anatomical models, rotatable; no real skin, but
  useful for pose/anatomy cross-checks. **[SEARCH-INDEXED]**

### 4c. SEARCH-INDEXED FREE GALLERIES (adult photo indexes, no signup for basic viewing)

From the JuicyBlock / Adultora directories (fetched via search
2026-12-02):

- **EroticBeauties** (eroticbeauties.net) — "free no signup"; nude model
  photography galleries organised by performer and publishing source,
  glamour + artistic nude collections. **[SEARCH-INDEXED; verify by opening.]**
- **PornPics** (pornpics.com) — "free no signup"; large photo gallery,
  grid browsing, model/studio indexes. **[SEARCH-INDEXED; verify by opening.]**
- **Erome** (erome.com) — "free no signup"; user-uploaded albums.
  Amateur, variable quality/consent documentation — use with care, and
  prefer studio-credited sets. **[SEARCH-INDEXED; verify by opening.]**
- **Gallery of Nudes** (gallery-of-nudes.com) — free fine-art nude
  photography, couples, classic nudes, maternity, previews from
  specialist publishers. **[SEARCH-INDEXED; verify by opening.]**
- **PicHunter** (pichunter.com) — "free no signup"; gallery search engine
  with model indexes and ratings. **[SEARCH-INDEXED; verify by opening.]**

### 4d. NOT open alternatives (paid — do not list as open)

- **MetArt, Hegre, Femjoy, SexArt, Playboy Plus, SuicideGirls, Zishy,
  GirlFolio, Watch4Beauty, Domai, The Life Erotic, Errotica Archives,
  X-Art, RylskyArt** — all premium/subscription. A Hegre-alternatives
  ranking states flatly: "0 of the 9 alternatives on this list are free
  or have a free tier." Free previews/tours may show a few images, but
  full sets are paid. Do **not** count these as learned unless a
  subscription is used in a later pass. **[PAID — NOT open.]**

## §5. What adult-site-adjacent TEXT can ground (without seeing photos)

This is the honest yield of the adult sites as *text* sources. Each item
names its source and maps to round-3 item numbers it supports. None of
these is a visual skin observation.

### 5.1 STERON fetish taxonomy (Japan, OPEN-TEXT, steron.jp)

- **Foot fetish (§1):** focus is ankle-down; "toe shape and foot shape"
  are the objects of attention, and a **Greek-type foot (long toes)** is
  singled out as prized. → Supports round-3 C6 (dorsal toes, per toe)
  and C7 (toe pads/toenails): toe length/shape is a *person-level* trait
  worth recording per model, not a generic. [SINGLE-SOURCE — one Japanese
  fetish encyclopaedia; do not treat as anatomy.]
- **Toe fetish (§2):** toes are normally covered by socks/shoes, so the
  trigger is the **off-mode toe** — sitting, heels removed, toes
  revealed. → Supports the round-3 rule that toe state must be judged
  in the *unshod* state, and that toe skin (C6/C7) is most legible when
  the shoe is off. Also supports F3 (ball/toe box): the reveal of the
  toes is itself a distinct viewing state.
- **High-heel fetish (§42):** the object is the **curve flowing from the
  high heel**, plus being stepped on by heels, plus heel + pantyhose
  pairing; it often derives from foot fetish. → Supports round-3 §7/F2–F3:
  the heel-to-arch curve is the primary visual line, and the shoe/skin
  boundary (heel cup, strap, toe box) is where attention falls — which
  is exactly where pressure items 1047–1092 live.
- **Retifism / shoe fetish (§47):** the shoe itself as fetish object. →
  Supports keeping shoe-measurement detail (platform, pitch, peep) in
  the same file as skin detail: the shoe and the skin are one visual
  object in this genre.

### 5.2 PediStudio description (Japan, AGE-WALL — description text only)

Published 2026-05-22: "thin high heels… sole pressed to face, toes
teasing, heel tracing skin." Three skin-contact scenarios, stated in
text, that map directly onto round-3 pressure items:
- **Sole pressed to a face** → plantar sole texture/pressure (C2 items
  527–546) is *visible in contact*: the sole is not a hidden surface
  in this genre; its ridges, callus, and tone are on display. Supports
  treating sole detail as primary, not secondary.
- **Toes teasing** → toe-tip/toe-pad contact (C6/C7 items 605–646):
  toe pads, toenails, and toe-tip pinkness are foreground, not background.
- **Heel tracing skin** → the heel edge as a *tracing* instrument:
  the stiletto heel tip (steel core, <10 mm) contacting skin is a
  pressure event (F1 items 1027–1046) with a very small contact area.
  [UNMEASURED — no force/area numbers; do not invent them.]
The video itself was NOT viewed. These are scenario mappings from a
description, not observations.

### 5.3 Leg Lover Life review (Japan, OPEN-TEXT — FANZA/S1 work review)

Work: 楓ふうあ, 117 min, 2024-08-23. Review text (2026-11-28) describes:
- "fishnet tights and heels push the leg line" in the middle section;
  angles that "impress the length of the leg and the ankle line";
  close-ups with crossed legs on a chair and low shots on a bed
  "from thigh to ankle, heel arch all together";
  "black unified foot" — black fishnet, sheer pantyhose, heels, "thin
  heel line", "to the toes, cleanly remaining in the eye".
→ What this grounds: **framing** — in this genre the leg is read as one
continuous line (thigh → ankle → heel arch → toes), which is why
round-3 items are organised per part but must be *checked* as a
continuum (D8/E-cross-checks, F9 continuity test, item 1143). It also
grounds that **fishnet/sheer hosiery + heel** is a standard presentation,
and hosiery changes skin reading (texture and tone are seen *through*
mesh — a variable round 3 does not yet cover; see §7).
No heel mm, no peep, no fit, no skin measurement in the text.

### 5.4 xHamster / xVideos — volume and tags only (OPEN, VIDEO-ONLY)

- **xHamster CZ search** ("stehna vysoké kožené boty" — thighs, high
  leather boots): **4,360 results**. Channels visible in the fetched
  text: "Czech Soles" (1.6M views), "Higher The Heels" (603.6K views),
  "Sheer and Lace" (134.7K views). → Grounds only *existence and volume*:
  Czech foot/sole and high-heel content is a large, named, high-view
  category. No skin detail. The three thumbnail image URLs returned in
  the fetched text were **not** opened or downloaded.
- **xVideos** (Lucie Wild, Czech, black stockings + high heel, outdoors):
  **5,056,497 views**, tags include heels, high-heels-stockings,
  stockings, black. → Grounds only that a Czech black-stocking +
  high-heel video is a multi-million-view item. No skin detail.
- Both pages confirm the *category structure* (foot/sole channels,
  heel+stocking tags) that a live-browser pass can navigate by — but
  they contribute zero skin observations as text.

### 5.5 Fantia file specs (Japan, PAYWALL — specs only)

Creator 神楽坂真冬, 6,942 fans; product "5-23束縛の水着" ¥3,000:
**75 photos, 3000×2000, 300 dpi; 2 videos, 1920×1080**. Tags:
#足フェチ #靴フェチ #ハイヒール #タイツ. A companion set "5-69金のハイヒール"
(gold heels — not black). → Grounds only: (a) the *resolution* at which
contemporary Japanese creator foot/shoe-fetish photography is shot
(3000×2000 stills — high enough for pore/texture reading in a
live-browser pass); (b) the tag taxonomy (foot/shoe/heel/tights) that
organises the content; (c) the price/ownership model (per-set purchase).
The photos themselves were NOT viewed. **[SINGLE-SOURCE — one creator page.]**

### 5.6 What the shoe-shop adult sites ground (already in round 2b — recap)

The ~24 fetish shoe shops and ~12 fit/wear blogs in §§12–16 ground
**shoe** detail (120 mm pitch, platform vs true pitch, peep opening,
fit rules, walk theory) and, indirectly, **skin-contact** detail:
- Anja Liesa: "the peep toe opening decides the size"; toes pushing out
  of a too-short opening; foot sliding forward on a platform. → Round-3
  items 1063–1078 (ball/toe box), 567–586 (ball).
- Pleaser reviews: "flash of red on the insoles"; tight fit; practice
  needed to walk. → Round-3 items 1079–1092 (straps), 1027–1046 (pressure).
- hitomi-shock: 12 cm pin-heel only; open-toe essential against
  stuffiness; double-belt hold; toes gripping the ground; 20–30 min
  continuous walking hard/slow/wobbly. → Round-3 items 622–623 (toe curl),
  1070 (toe straightness), F3.
- Charles & Keith KR: ball width 8.3 cm (size 38). → Round-3 item 568
  (ball widening) context. [SINGLE-SOURCE]

## §6. What still needs a live-browser pass — the one-by-one protocol

The user's instruction — compare real people one by one — cannot be
executed by text fetch. It needs a live browser that can *see* the
photographs. This section is the work order for that pass, so the parent
agent can delegate it to an agent with a browser.

### 6.1 Where to look first (open-first order)

1. **Wikimedia Commons** (Category:Nude women + subcategories by age and
   pose) — no login, stable, age-varied. Start here; it is the only
   source verified open this session.
2. **Line of Action / Quickposes / SketchDaily** — free nude figure
   reference, hands & feet categories, faces & expressions. Verify
   free access on arrival.
3. **Croquis Cafe free video sessions** (YouTube/Vimeo) — timed
   life-drawing, body variety.
4. **EroticBeauties / PornPics / Erome / Gallery of Nudes** — free
   no-signup galleries per directories; verify on arrival (do not assume
   the directory is current).
5. **MetArt / Hegre / Femjoy / Zishy** — paid; only if a subscription or
   trial is explicitly authorised (involves money — ask the user first
   per the money rule).
6. **PediStudio / Fantia / FANZA** — age wall / paywall; only with the
   user's explicit go-ahead and, for Fantia, a purchase decision (money
   rule applies).
7. **Do not use:** FetLife (login-walled; fetch blocked here), DCInside
   (community-gated, no URL), OnlyFans (paid, no measurements),
   xHamster/xVideos (video-only; frames are not stills and cannot be
   compared one by one as photographs without playing video).

### 6.2 Per-person comparison protocol (one person at a time)

For each person (model), in one sitting, record:

1. **Identity anchor:** source site, set/model name, date of set, pose
   family (standing / seated / reclining / close-up), light (studio hard
   / studio soft / daylight / flash), hosiery (bare / sheer / fishnet /
   opaque — hosiery changes skin reading; record it).
2. **Face:** face shape (round 2 face files already cover eyes/nose/
   mouth/brows in detail); skin state per A1–A10 (forehead, temples,
   periorbital, nose, cheeks, perioral, chin/jaw, ears, neck, hairline).
   Note: adult-site lighting is often hard/flash — expect stronger
   specular and deeper shadow than in clothed fashion photos; do not
   mistake flash sheen for sebum.
3. **Hands:** dorsal/palm per B1–B9; note grip/contact (holding, pressing,
   touching another body — contact changes pressure items 1027–1046).
4. **Feet:** dorsum/sole/heel/ball/arch/toes per C1–C9; note shod vs
   unshod state, and heel height in the set (≥120 mm or not — record it,
   do not assume).
5. **Legs / torso / arms:** per D1–D8, E1–E10; note cellulite, stretch
   marks, and tan lines as *maps* (position/direction/colour class),
   not as flaws.
6. **Whole-body:** tone gradient (F8), sweat order (F5), goosebumps
   (F6) if present, and the F9 continuity test (veins/creases across
   joints).
7. **Drift check:** compare the same person across *two different sets*
   (same site, different date) — stable traits (mole map, vein branching,
   crease course) must match; state traits (sweat, redness, freckle
   darkness) may differ. A trait that differs between two sets of the
   *same* person is a state trait, not drift — record it as such.
8. **Do not record:** any identifier beyond what the source itself
   publishes (model/stage name as published); no personal data, no
   account details, no downloads. Viewing in the browser only; no media
   saved locally (per the no-download rule for pornographic media).

### 6.3 What would change in round 3 after the visual pass

- Items that are currently **theory-only** would gain a source tag
  (e.g., "[VISUAL — Wikimedia Commons, set X, pose Y]") or be corrected.
- Highest-priority items for visual verification: **F1–F4 pressure items
  (1027–1092)** — blanching/redness/groove shape under real straps and
  heel cups; **C2 sole items (527–546)** — sole ridge/callus/tone as
  actually photographed; **C6–C7 toe items (605–646)** — toe curl, toe
  squeeze, toenail shape in heels; **F8 tone gradients (1129–1138)** —
  real tan lines on nude bodies (no clothing to hide them); **A1–A10 face
  items (147–326)** — face shape and skin state under hard/flash light.
- Items that would *not* change: dermatology-grounded anatomy (glabrous
  vs hairy skin, gland maps, vein courses) — the visual pass confirms or
  corrects rendering, not anatomy.

## §7. Gaps and corrections to round 3 arising from this audit

1. **Hosiery is an unrecorded variable.** Round-3 items assume bare skin.
   Adult-site presentation very often includes sheer/fishnet/opaque
   hosiery, which changes texture, tone, and sheen reading. A future
   round should add hosiery-state items (bare / sheer / fishnet / opaque)
   per part. [UNMEASURED — no hosiery-effect numbers exist in this file.]
2. **Flash/hard light is under-covered.** Adult photography often uses
   hard direct flash, which raises specular and deepens shadow beyond
   studio fashion light. Round-3 luster items assume studio light. A
   future note should cover flash-light skin reading. [UNMEASURED]
3. **Face shape is not yet grounded in adult sources.** The user is right
   that nude sets show face shape directly — but no face-shape observation
   from an adult site exists in this session, because no photograph was
   viewed. Do not claim otherwise. The face-shape visual pass belongs in
   §6.2 step 2.
4. **The "51 adult sites" framing is corrected in §1.** The batch's 51 are
   mostly shoe shops; the nude-model subset is ~9–12 sites, of which the
   viewable ones are walled, paid, or video-only. The open path is §4,
   not §§12–16 as listed. This correction matters because it changes
   where the live-browser pass should spend its time.
5. **No round-3 item was changed by this audit.** The audit is a source
   audit, not a content revision. If the parent agent wants the §5
   mappings written into `round3-detail-skin-body.md` as source tags,
   that is a separate edit (the file was not modified in this task).

---

*End of audit. Theory only. No images were generated. No pornographic
media was downloaded. Login-walled sites are listed in §3 as NOT learned.
Open alternatives are listed in §4 with verification status. The
one-by-one visual comparison of real nude people still requires a
live-browser pass (§6).*
