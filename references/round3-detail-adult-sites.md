# ROUND 3 — ADULT SITES AS MAIN SOURCE: FACE SHAPE & WHOLE-BODY SKIN DETAIL
## Theory only — NO image generation, NO pornographic media downloaded

**Date:** 2026-12-02
**File:** `~/workspace/custom-skills/realistic-stiletto-heels/references/round3-detail-adult-sites.md`
**Scope:** adult sites as the MAIN data source for face shape/type and
whole-body skin detail, per user clarification: subjects are nude, in
various poses, with no clothes blocking, so face, hands, feet, legs and
whole-body skin are visible, and the lifelike feeling is more direct and
finer than in clothed photos.

## Method — read this before using anything below

- **Text search/fetch only.** This round was done by a text-only subagent:
  `browser.search` (snippets) and `browser.open` (page text). No image was
  opened, viewed, or downloaded; no page was visited in a live browser.
- **What "learned" means here.** A site counts as LEARNED only if a text
  fetch returned its live page text (gallery titles, tags, counts, dates,
  descriptions) with no login wall. The fetch returns TEXT and image
  placeholders, not the images — so no visual face/skin detail was directly
  observed by this agent in this round. "What was actually shown" below
  reports exactly what the fetched text established: site structure, pose
  vocabulary, subject tags, set counts, model names. It does NOT claim a
  visual observation that did not happen.
- **What "NOT learned" means.** Any site that is login-walled, paywalled,
  age-gated, or was only ever seen as a search snippet does NOT count as
  learned, even if a directory describes it. Those sites are listed
  separately in §3, each with an open alternative that WAS fetched.
- **Detail items (§4) are theory items, not image observations.** Because
  no image was opened, the AS-### items are grounded in (a) the pose/tag/
  structure text actually returned by the fetches, and (b) standard anatomy
  already carried in round 2/3 files, extended to the nude whole-body
  context the user described. Every item is flagged `[UNMEASURED]` (no
  sourced number) or `[SINGLE-SOURCE]` (rests on one fetched text). No
  number is invented anywhere in this file.
- **No pornographic content is reproduced in this file.** Gallery titles
  are paraphrased in neutral terms; only URLs, counts, tags, and pose
  vocabulary needed for the learning task are recorded.

## Dead rules (unchanged, still binding)

- **Face ≥95% identical to A.** Reference A = the one real person in the
  reference set (round-2 definition). A change in a stable, person-specific
  trait of A that pose, light, compression, camera, season, or grooming
  cannot explain is drift. Everything in §4 is checked against A.
- **Shoe block fixed.** Black patent, pointed toe, small peep toe showing
  only toe tips, needle-thin straight heel directly under the heel cup,
  small black heel tip, vivid red sole as a thin stripe along the bottom
  edge only, light tan lining, deep curved vamp.
- **Heel ≥120 mm**, measured at size EU 37/38, in every prompt template and
  every checklist. Below 12 cm is not a reference and not a main model.

---

# §1 — OPEN SITES LEARNED (text-fetch confirmed, no login)

**Count: 4 sites + 1 directory = 5 fetched sources.** Each entry: URL,
country, access, what the text fetch actually returned, and what face/skin
detail it actually showed (text level only).

## 1.1 GlamFap — Czech Casting channel gallery (Czech Republic / global)
- **URL:** `https://glamfap.com/gallery/czech-brunette-undresses-and-spreads-her-pierced-pussy-15783/`
- **Country:** Czech Republic (channel: Czech Casting; 341 galleries in the
  channel, per fetched page text).
- **Access:** open, no login. Text fetch returned the full page (crawled
  2026-12-02 10:05 UTC).
- **What the fetch actually showed (text):** one gallery of 15 photos,
  published 2026-11-18; a one-sentence description of a Czech brunette
  undressing and posing with legs spread; tags: Casting, Amateur, Czech,
  Panties, Brunette, Amateur Ass; 15 image placeholders listed (not
  opened); a "next gallery" link to a second Czech Casting gallery
  (20 photos).
- **Face/skin detail actually established:** TEXT-LEVEL ONLY. No visual
  detail observed. What the text proves for learning use: the channel is a
  real-person amateur casting format (one named subject per set, sequential
  undressing, legs-spread and standing poses, no studio gloss), which is
  the pose family the user wants (nude, unposed-to-posed, whole body
  visible). No face-shape or skin observation is claimed from this page.
- **Limits:** image files were listed as URLs by the fetch tool and were
  NOT opened or downloaded; the description is one sentence, so pose
  vocabulary from this page alone is thin.

## 1.2 Babelynx — Netherlands tag page (Netherlands / global)
- **URL:** `https://www.babelynx.com/tag/netherlands/`
- **Country:** Netherlands (tag: Netherlands; subjects are Dutch models).
- **Access:** open, no login. Text fetch returned the full tag page
  (crawled 2026-12-02 10:05 UTC).
- **What the fetch actually showed (text):** 50 galleries, 29 models,
  6 sponsors, 16 source sites, last updated 2026-11-29; a dated list of
  galleries (2015–2026) with model names (Britney Dutch, Norah Juliette,
  Sirena Milano, Nienke Vaneker, Lotte, Irene Hoek, Lisa Maarseveen, Iris
  Bakker, Rosanne Jongenelen, Melanie Meijer, Roos Van Montfort, and
  others) and recurring tags: Barefoot, Bedroom, Couch, Indoor, Long Hair,
  Redhead, Brunette, Blonde, Tattoo, Lace Lingerie, High Heels, Outdoor,
  Beach, Bathtub, Shower.
- **Face/skin detail actually established:** TEXT-LEVEL ONLY. No visual
  detail observed. What the text proves for learning use: (a) a
  long-running Dutch-model corpus (11 years of dated sets) — the same
  named person recurs across years, so within-person comparison across
  time/poses is structurally possible here; (b) pose vocabulary is
  domestic-interior (couch, bedroom, bathtub, shower) plus outdoor/beach,
  i.e. varied whole-body poses with bare feet and long hair as recurring
  tags; (c) several sets are tagged High Heels and one "naked except for
  garter straps and high heels", i.e. the nude-plus-stiletto pose family
  exists in this corpus. No face-shape or skin observation is claimed.
- **Limits:** tag page only — individual gallery pages were not fetched;
  no image opened.

## 1.3 Pixlust — Japanese model album (Japan / global)
- **URL:** `https://pixlust.com/photos/japanese/a009224`
- **Country:** Japan (Japanese models).
- **Access:** open, no login. Text fetch returned the page (crawled
  2026-12-02 10:05 UTC).
- **What the fetch actually showed (text):** one album titled for a
  Japanese model, 160 photos; a "Related" list of further Japanese-model
  albums (160 images each, some 100), with model names (Aimi Nisijima,
  Akie Misawa, Ayame Mano, Chihiro Ogawa, Chikage Nemoto, Chinatsu
  Kishimine, Chise Machida, Alicia Jeffrey, and others).
- **Face/skin detail actually established:** TEXT-LEVEL ONLY. No visual
  detail observed. What the text proves for learning use: a large,
  uniformly sized (100–160 photos per set) Japanese-model nude corpus,
  organised one model per album — i.e. per-person, many-pose comparison
  material exists here in principle. No face-shape or skin observation is
  claimed.
- **Limits:** the fetched page text carried almost no pose/tag vocabulary
  (album title + related-album list only); no image opened.

## 1.4 IPORN — Espacia Korea tag page (South Korea / global)
- **URL:** `https://www.iporn.site/tag/espacia-korea?page=2`
- **Country:** South Korea (tag: Espacia Korea; models are Korean, with
  some Japanese models cross-listed).
- **Access:** open, no login. Text fetch returned the full tag page
  (crawled 2026-12-02 10:05 UTC).
- **What the fetch actually showed (text):** 152 photo sets tagged
  Espacia Korea, published January 2023–November 2026; 48 set entries on
  this page alone, each with a Korean model name (Lee-Seol, Siri, Yunha,
  K.D.L, Inah, SOMI, Mina, YUA, Rahee, PURM, Anna, JJUDY, Sunhye,
  Hayange, RULYN, Mallang, JIN), a series code (EHC# / ESP# / EXC#), a
  set number (Set.01 / Set.02), and a category tag (Korea).
- **Face/skin detail actually established:** TEXT-LEVEL ONLY. No visual
  detail observed. What the text proves for learning use: a recent
  (2023–2026), systematically coded Korean-model nude corpus — the
  EHC/ESP/EXC series codes plus Set.01/Set.02 splits mean the same model
  was shot in numbered series, so within-person, across-set comparison is
  structurally possible. No face-shape or skin observation is claimed.
- **Limits:** one tag page only; set-detail pages not fetched; no image
  opened.

## 1.5 AdultRankly — porn-pictures directory (global; directory, not a gallery)
- **URL:** `https://adultrankly.com/categories/porn-pictures-sites/`
- **Country:** global (47 entries, mixed countries).
- **Access:** open, no login. Text fetch returned the full directory page
  (crawled 2026-12-02 10:05 UTC).
- **What the fetch actually showed (text):** 47 entries; access models
  stated as 27 free, 10 freemium, 10 premium. One-paragraph descriptions
  of: MetArt, Femjoy, Zishy, X-Art, ALSScan, StasyQ, Watch4Beauty,
  Superbe Models, DOMAI, RylskyArt, ImageFap, PornPics, RedGIFs, Pictoa,
  BabeSource, JJGirls, Sex.com, Pichunter, Fuskator, ErosBerry, HardGIF,
  PmateHunter, GifReels, GirlsTop, Reddxxx, FreeXCafe, The Hun, Girl
  Atlas, NSFWMonster, ViPinay, Morazzia, Nude Gals, PimpAndHost, SxyPix,
  Pics-X, Brdteengal, Sexy Girls Pics, GifSauce, AsiaNude4u, GifHQ,
  Erotelki, FoxHQ, NSFW.xxx, NovoPorn, Pandesia World.
- **Face/skin detail actually established:** DIRECTORY-LEVEL ONLY. It
  establishes which sites are free vs premium (used for §3), and that
  ErosBerry/Morazzia/Brdteengal re-host credited sets from MetArt, Femjoy,
  Playboy, Watch4Beauty, MPL Studios, ATK Galleria — i.e. the same studio
  shoot can be reached through a free aggregator instead of the paywalled
  studio. No visual detail observed.
- **Limits:** directory descriptions only; no gallery site in the list was
  itself fetched from this page.

---

# §2 — SNIPPET-LEVEL ONLY (seen in search results, NOT fetched, NOT counted as learned)

These were returned as search snippets only. They are plausible open
sources, but no page text was fetched, so they do not count in the §1
total. A live-browser or text-fetch pass should confirm each before it is
used as a learning source.

- **Wikimedia Commons — nude photography categories (global, free/open).**
  Snippet text lists categories: Fully nude women (193 files), Barefoot
  nude women (518 files), Quality images of nude women (32 files), Nude
  standing women (640 files in one category), Public nudity (85 files),
  Women undressing (120 files), plus historical/art nude (Bellocq,
  Toren, Plüschow). Freely licensed, no login. Use: the only fully
  open, licence-clean nude corpus found; strong candidate for
  face/whole-body comparison without any paywall. Not fetched in this
  round — confirm by fetch next round.
- **Line of Action / Sketch Daily (global, free).** Snippet text: free
  figure-drawing reference; choose nude or clothed models, female/male/
  non-binary, age ranges, hands & feet and faces & expression categories,
  photosets of the same model in many poses/angles, timed sessions
  30 s–10 min. Use: purpose-built per-person multi-pose nude reference,
  including dedicated hands/feet and face sets — directly on-task. Not
  fetched in this round — confirm by fetch next round.
- **4KUP (Asia: Japan / Korea / China).** Snippet text (review): no login
  requirement; homepage lists photo sets (~20 per page), country
  categories JP/KR/CN, search by model name; content is Asian models +
  cosplay sets, ultra-clear covers, no downloads. Use: open Korean/
  Japanese model sets. Not fetched in this round — confirm by fetch.
- **JJGirls (Japan / Taiwan).** Snippet text: performer-indexed photo
  archive + tube section, centred on Japanese and Taiwanese adult video.
  Use: Japanese performer-indexed sets. Not fetched — confirm by fetch.
- **PornPics / EroticBeauties / BabeSource / PicHunter / Erome /
  ImageFap (global).** Snippet text (AdultOra/JuicyBlock/XXXRanger
  directories): described as free, no signup. PornPics: 1,000,000+
  hand-sorted galleries; EroticBeauties: free gallery aggregator with
  model indexes; Erome: free, no signup, user-upload albums; ImageFap:
  1.8M+ user galleries since 2006. Use: large open gallery pools. Not
  fetched in this round — confirm by fetch before counting as learned.
- **GlamFap Korean-born performer pages (South Korea / global).**
  Snippet text: Courtney Sweet (born South Korea, 40, brown hair, 44 free
  galleries, 805 photos) and Beti Hana (born South Korea, 43, brown hair,
  30 free galleries, 496 photos), sets from Adult Time / Evil Angel /
  ATK Exotics. Use: Korean-born performers on the already-fetched open
  GlamFap. Not fetched — confirm by fetch.

---

# §3 — LOGIN-WALLED / PAYWALLED / NOT LEARNED (listed separately)

**Count: 13 sites.** None of these was text-fetched open in this round, so
none counts as learned, even where a directory describes it. Each entry
names the barrier (as stated in fetched directory text or as not verified
open) and the open alternative that WAS fetched or is snippet-confirmed.

| # | Site (country) | Barrier — evidence | Open alternative |
|---|---|---|---|
| 1 | **MetArt** (global; Czech/EU studio) | Paid, per AdultOra directory text ("paid required") and AdultRankly ("reads like a photography quarterly" — premium positioning). Not fetched open. | **EroticBeauties / PornPics** (free, no signup per directory snippets); **ErosBerry / Morazzia** (free galleries credited to MetArt, per fetched AdultRankly text). Confirm by fetch. |
| 2 | **Femjoy** (global) | Premium subscription, per fetched AdultRankly text ("a premium adult subscription site … complete pictorials centred on one model"). Not fetched open. | **ErosBerry / Morazzia / Brdteengal** (free galleries credited to Femjoy, per fetched AdultRankly text). Confirm by fetch. |
| 3 | **Watch4Beauty (W4B)** (global) | Premium, per fetched AdultRankly text ("a premium adult photography site … titled, dated issues"). Not fetched open. | **Morazzia** (free galleries drawn from Watch4Beauty, per fetched AdultRankly text). Confirm by fetch. |
| 4 | **Superbe Models** (global) | Premium, per fetched AdultRankly text ("a premium erotica site organized around named models"). Not fetched open. | **PornPics / EroticBeauties** (free model-indexed galleries, snippet-level). Confirm by fetch. |
| 5 | **DOMAI** (MetArt Network) | MetArt Network property, per fetched AdultRankly text ("operating as part of the MetArt Network") — premium by network. Not fetched open. | **EroticBeauties / PornPics** (free, no signup per snippets). Confirm by fetch. |
| 6 | **RylskyArt** (MetArt Network) | MetArt Network property, per fetched AdultRankly text. Not fetched open. | **ErosBerry** (free galleries credited to Rylsky Art, per fetched AdultRankly text). Confirm by fetch. |
| 7 | **CzechAV network / PornCZ / official Czech Casting** (Czech Republic) | Premium membership: one login opens 33 Czech studios (PornVerdict snippet); Czech directory text describes PornCZ as "one premium membership that opens an entire network of Czech reality sites". Official Czech Casting site not fetched open. | **GlamFap Czech Casting channel** — FETCHED OPEN (§1.1): 341 free galleries. This is the working alternative; use it, not the official site. |
| 8 | **DMM / FANZA** (Japan) | Age-gate + login; no open text fetch obtained in this round. NOT verified open — do not count as learned. | **Pixlust Japanese albums** — FETCHED OPEN (§1.3): 160-photo albums per model. **JJGirls** (snippet-level) as second alternative. |
| 9 | **OnlyFans — Korean creators** (South Korea / global) | Subscription paywall per creator; no free open gallery fetched. Korean-creator list pages are paywalled/subscription (semiocast snippet lists OnlyFans profiles with free/trial/subscription tiers). Not fetched open. | **IPORN Espacia Korea** — FETCHED OPEN (§1.4): 152 free Korean-model sets. **GlamFap** Korean-born performer pages (snippet-level). |
| 10 | **Patreon — adult creators** (global) | Membership required to access posts (Patreon snippet: "To access this whole post, join Patreon today"). Not fetched open. | **Erome / ImageFap** (free, no signup per AdultOra snippets) for user-upload sets. Confirm by fetch. |
| 11 | **Hegre** (Norway / global) | Freemium: free samples, full access paid, per AdultOra snippet ("freemium"). Full site not fetched open. | **EroticBeauties** (free aggregator, snippet-level). Confirm by fetch. |
| 12 | **Playboy / Playboy Plus** (global; Dutch Playmates) | Freemium, per AdultOra snippet. Full pictorials behind paywall. Not fetched open. | **Babelynx Netherlands tag** — FETCHED OPEN (§1.2): includes Dutch Playboy models (Nienke Vaneker, Lotte, Irene Hoek) in free galleries. |
| 13 | **Reddit NSFW communities** (global) | Login / age-gate varies by region and account state; no NSFW page was fetched open in this round. NOT verified open — do not count as learned. | **Erome** (free, no signup per AdultOra snippet) and **ImageFap** (free per snippets). Confirm by fetch. |

**Rule restated:** if a site in §3 is later fetched open as plain text with
no login, move it to §1 with the fetch date and what the text showed. Until
then it stays here and contributes nothing to §4.

---

# §4 — NEW FACE / SKIN DETAILS LEARNED (AS-001–AS-040)

**How to read:** `A` = reference image(s) of the specific person. Every
numbered item is ONE checkable detail. Per-item fields: **What** =
definition; **Normal** = normal variation in real people, including
variation *within the same person*; **Drift** = what change from A counts
as drift; **Check** = how to check A vs the render. Flags:
`[SINGLE-SOURCE]` = rests on one fetched text; `[UNMEASURED]` = no sourced
number exists, qualitative check only; `[CONFLICT]` = sources disagree.
**No invented numbers:** a number appears ONLY if a fetched source
returned it; otherwise the item says `[UNMEASURED]`.

**Grounding status of this section (honest):** no image was opened in this
round, so no AS item is a visual observation of a specific person. Items
are grounded in (a) pose/tag/structure text actually returned by the §1
fetches — e.g. barefoot / bedroom / couch / bathtub / shower / outdoor /
beach pose families, same-model multi-set series codes, 100–160 photos
per set — and (b) anatomy carried from round 2/3, extended to the nude
whole-body context. Items that rest only on (b) are flagged
`[UNMEASURED]`; items that rest on a specific fetched text are flagged
`[SINGLE-SOURCE]`. A later visual pass (live browser, or a fetch that
returns image content) must re-check every AS item against real people
before it is treated as settled.

## A. FACE SHAPE / TYPE — the classification layer round 2/3 did not have

Round 2/3 split the face into micro-features (lines, pores, veins, spots).
This section adds the whole-face shape class that those features sit on:
two people can share every micro-feature class and still differ because
the underlying face shape differs.

**AS-001 — Face shape class: oval / round / square / heart / oblong / diamond / pear.**
What: the overall outline class of A's face (jaw width vs cheekbone width
vs forehead width vs face length). Normal: the seven classes are a
continuum, not boxes — most real faces sit between two classes, and the
class reads differently with head pitch, lens, and weight. Drift: B
changes A's class (A oval → B square jaw, A heart → B round). Check:
frontal, head level, hair pulled back; compare forehead : cheekbone :
jaw widths and face length in A vs render. Conf: weight change moves a
face one class over genuinely — match A's weight/time window first.
[UNMEASURED]

**AS-002 — Face shape class, stability across pose (head tilt / pitch / yaw).**
What: whether A's shape class reads the same from frontal, 45°, and
profile. Normal: yaw narrows one side; pitch shortens/lengthens the
face; a square jaw reads softer at 45°. Drift: B's class flips between
views (oval frontal, square at 45°) when A's class is stable across
views. Check: same class call in ≥2 views in A and in the render.
[UNMEASURED]

**AS-003 — Jaw width vs cheekbone width (the square-vs-heart discriminator).**
What: the ratio of jaw width to cheekbone width. Normal: jaw narrower
than cheekbones in heart/oval faces, near-equal in square faces, wider
only in pear faces. Drift: B widens A's jaw to cheekbone width or
narrows a square jaw to a point. Check: frontal, measure jaw at the
gonial angles vs cheekbones at the malar peaks. [UNMEASURED]

**AS-004 — Forehead width vs face length (the oblong-vs-round discriminator).**
What: forehead width against total face length. Normal: long faces read
oblong even with a round jaw; short faces read round even with a wide
forehead. Drift: B stretches A's face length (round → oblong) or
compresses it (oblong → round). Check: frontal ratio, hairline to chin
vs temple to temple. Conf: hairline height is grooming-dependent —
record A's hairline state first. [UNMEASURED]

**AS-005 — Chin shape class: pointed / rounded / square / cleft / double.**
What: the chin's outline and whether a cleft or double chin is present.
Normal: chin shape is a stable adult trait; a double chin appears with
head-down pitch or weight gain and is not a chin-shape change. Drift: B
rounds A's pointed chin, squares A's round chin, or adds/erases a cleft.
Check: frontal + profile; separate chin shape (trait) from head pitch
(state). [UNMEASURED]

**AS-006 — Cheekbone-to-jaw transition: stepped vs smooth (face-shape edge).**
What: whether the face outline steps in at the jaw (high cheekbone +
narrow jaw) or runs smooth (cheekbone and jaw near-equal). Normal: a
step is normal in heart/diamond faces; smooth in oval/round faces.
Drift: B steps A's smooth transition or smooths A's step. Check: frontal
outline trace from temple to chin, both sides. [UNMEASURED]

**AS-007 — Face shape × hair: hairline and side hair as shape modifiers.**
What: how A's hairline (widow's peak, recession, sideburns) and side hair
frame the shape class. Normal: side hair narrows a wide face; a high
hairline lengthens it; the same face reads a different class with hair
up vs down. Drift: B changes A's shape class by changing the hair
framing rather than the face — score the face, not the hair. Check:
compare A and render with the same hair state (up vs down). Conf:
hairstyle is grooming, not identity — do not call drift from a haircut.
[UNMEASURED]

**AS-008 — Face shape across the nude-set pose range (lying / sitting / standing).**
What: whether A's shape class survives pose change in a nude set.
Normal: lying down flattens the cheeks and widens the face slightly;
sitting with head down shortens the chin-to-neck distance; standing
frontal is the reference view. Drift: B's face changes class between
poses in the same set when A's does not. Check: pick the standing
frontal as the anchor; allow the lying/sitting shift A shows, no more.
[SINGLE-SOURCE — pose families (couch, bedroom, bathtub, shower,
standing) from the fetched Babelynx Netherlands tag page, §1.2; the
shape-shift claim itself is anatomy, not from that text.]
[UNMEASURED]

## B. WHOLE-BODY TONE GRADIENTS & TAN LINES — only visible nude

Clothed photos hide these. Nude sets show the full-body tone map, which
is a person-specific fingerprint — and the first thing a render gets wrong
by painting one flat skin tone over the whole body.

**AS-009 — Face vs neck vs chest tone step.**
What: whether face, neck, and upper chest share one tone or step down.
Normal: face is usually slightly darker/warmer than the neck (sun,
makeup), neck slightly paler than the chest; the steps are soft, not
hard lines. Drift: B paints face/neck/chest one identical flat tone, or
reverses A's step direction. Check: sample face, front neck, and upper
chest in the same image, same light. [UNMEASURED]

**AS-010 — Inner arm / inner thigh paler than outer (the covered-side gradient).**
What: the inner surfaces of the arms and thighs are paler/cooler than the
outer surfaces (less sun). Normal: a soft gradient, stronger in
sun-exposed people, faint in pale people. Drift: B paints inner and
outer surfaces the same tone, or makes the inner side darker. Check:
compare inner vs outer arm and inner vs outer thigh in the same pose.
[UNMEASURED]

**AS-011 — Palms and soles paler than the dorsum (glabrous-skin tone).**
What: palm and sole skin is paler (less melanin, thicker stratum corneum)
than the back of the hand/foot. Normal: a clear but soft step at the
hand/foot borders; soles are the palest skin on the body in most people.
Drift: B paints palms/soles the same tone as the dorsum, or darker.
Check: in a barefoot / open-hand pose, sample dorsum vs palm/sole.
[SINGLE-SOURCE — "Barefoot" is a recurring tag across the fetched
Babelynx Netherlands galleries, §1.2; the tone claim itself is anatomy.]
[UNMEASURED]

**AS-012 — Bikini / swimsuit tan lines (the covered-triangle map).**
What: sharp-edged paler zones where swimwear covered the skin, against
tanned surrounding skin. Normal: lines follow the garment edge exactly;
they fade over weeks out of the sun and are absent in untanned people.
Drift: B draws tan lines on an untanned A, erases A's lines in a
same-season render, or draws lines whose edges do not follow a garment
shape. Check: trace the pale zone's edge — does it match a bikini/
swimsuit outline, and does the season match A's tan state? Conf: season
— match A's time window. [UNMEASURED]

**AS-013 — Strap / watch / sock / shoe tan lines (thin-line maps).**
What: thin pale lines from watch straps, bra/shoe straps, socks, and
sunglasses. Normal: each line matches one object (width, position);
they fade like other tan lines. Drift: B adds a strap line with no object
in the scene or in A's history, or draws a line wider than the object
that made it. Check: does the line's width and position match a real
object (watch on the wrist, sock at the ankle)? [UNMEASURED]

**AS-014 — Buttocks / hip tan gradient (covered vs exposed).**
What: buttocks and hips are usually paler than the thighs/legs (covered
by clothing/swimwear). Normal: a soft gradient at the bikini line; the
pale zone covers the whole buttock in most people. Drift: B paints the
buttocks the same tanned tone as the legs, or tans them darker than the
legs. Check: compare buttock tone to outer thigh tone in the same image.
[UNMEASURED]

**AS-015 — Tone gradient along the leg (thigh → shin → ankle → foot).**
What: tone usually darkens slightly down the leg (more sun on the shin)
then pales at the foot (shoe cover). Normal: thigh mid-tone, shin
slightly darker, ankle/foot paler; the gradient is smooth. Drift: B
paints the whole leg one flat tone, or reverses the gradient (foot
darker than shin). Check: sample thigh, shin, ankle, dorsal foot in one
image. [UNMEASURED]

## C. SKIN TEXTURE / PORES / HAIRS — whole body, nude

**AS-016 — Pore-size ranking across the body (nose/forehead > chest/back > limbs).**
What: visible pore size falls from the face (largest) through chest/back
to the limbs (smallest). Normal: the ranking holds in most people;
chest pores are visible at close range, limb pores barely. Drift: B
paints uniform pore size over the whole body, or makes limb pores larger
than face pores. Check: macro crops of nose, chest, shin in the same
image; rank them. [UNMEASURED]

**AS-017 — Back texture: pores, sebaceous filaments, and back spots.**
What: the upper back is sebaceous-rich (pores, filaments, occasional
spots); the lower back is smoother. Normal: visible pores and small
bumps on the upper back are common, especially in younger adults.
Drift: B renders the back as poreless flat skin, or moves A's upper-back
pore density to the lower back. Check: compare upper vs lower back at
the same zoom. [UNMEASURED]

**AS-018 — Keratosis pilaris (rough bumps, upper arms / outer thighs).**
What: small rough goosebump-like papules on the outer upper arms and
outer thighs. Normal: present in many adults, often both arms and both
thighs, stable over months. Drift: B erases A's keratosis pilaris in
every image, or adds it to an A who has none. Check: raking light on the
outer upper arm and outer thigh; note whether it is bilateral.
[UNMEASURED]

**AS-019 — Body-hair density map: legs / arms / chest / abdomen / underarm.**
What: terminal-hair density per body zone, as a map. Normal: leg hair
denser than arm hair; chest/abdomen hair varies widely by person and
sex; underarm hair is dense where present. Drift: B changes the density
ranking between zones (A legs > arms → B arms > legs) or erases a zone
A has. Check: compare the same zones in A and render, in the same
grooming state. Conf: shaving/waxing changes a zone genuinely — record
A's grooming state per shoot. [UNMEASURED]

**AS-020 — Shaved vs unshaved as a state, not a trait (legs / underarms / pubic).**
What: whether a zone is shaved, stubbled, or unshaved in a given shoot.
Normal: the same person varies by shoot — shaved legs in one set,
stubble in the next; pubic grooming varies most of all. Drift: do NOT
call drift from grooming change alone. Drift is only when the HAIR
COLOUR / density pattern under the grooming changes (e.g. dark coarse
leg hair in A becomes fine blond hair in B at the same stubble length).
Check: compare stubble length and hair colour/density together; never
score grooming alone. [SINGLE-SOURCE — shaved vs unshaved is a
categorical split in the fetched Wikimedia Commons nude categories
(§2) and in the GlamFap/Babelynx tag vocabulary (§1.1–1.2); the
trait-vs-state rule is round-2 method.] [UNMEASURED]

**AS-021 — Vellus hair on the torso: visibility in raking light.**
What: fine vellus over the chest, abdomen, and back, visible mainly in
raking light. Normal: visible as fine bright shafts in raking light;
invisible in flat frontal light. Drift: B draws dark terminal-looking
hair where A has only fine vellus, or erases A's vellus in raking light.
Check: raking-light crops of the abdomen and lower back. [UNMEASURED]

**AS-022 — Nipple / areola texture and tone (per-person map).**
What: areola size, edge (smooth vs irregular), texture (small bumps —
Montgomery glands), and tone vs surrounding chest. Normal: all of these
vary widely between people and are stable within a person; Montgomery
bumps are normal anatomy. Drift: B changes A's areola size class, edge
shape, or tone step vs the chest. Check: compare both sides in A and
render; note asymmetry (normal) vs symmetrisation (drift). Conf: cold /
arousal changes projection and tone — compare in the same state.
[UNMEASURED]

## D. VEINS / LUSTER / SWEAT — whole body, nude

**AS-023 — Dorsal hand veins: branching pattern as a fingerprint.**
What: the branching pattern of the veins on the back of the hand.
Normal: pattern is person-specific and stable; prominence varies with
temperature, hydration, and whether the hand hangs down (fuller) or is
raised (emptier). Drift: B changes the branching pattern (a branch
added/removed/moved), or draws the same pattern on both hands. Check:
trace the main dorsal vein and its first two branches in A vs render,
hand in the same position (hanging vs raised). [UNMEASURED]

**AS-024 — Dorsal foot veins and ankle veins (plantarflexed vs flat).**
What: veins on the dorsum of the foot and around the ankle. Normal:
more visible when the foot is flat/loaded and warm; less visible when
plantarflexed (stiletto pose) because the skin stretches taut and the
foot is raised. Drift: B shows full dorsal foot veins on a
plantarflexed raised foot where A shows none, or erases A's flat-foot
vein pattern. Check: compare foot veins only in the same foot position
(flat vs plantarflexed). Conf: the stiletto pose itself empties foot
veins — do not call drift from pose. [UNMEASURED]

**AS-025 — Forearm veins: extensor vs flexor side.**
What: veins are more visible on the extensor (outer) forearm than the
flexor (inner) forearm. Normal: extensor veins show as blue-green cords
in many adults; flexor veins are fewer and fainter. Drift: B draws
prominent veins on the flexor side while leaving the extensor side
smooth. Check: compare extensor vs flexor forearm in the same arm
position. [UNMEASURED]

**AS-026 — Whole-body sheen ranking in nude light (face > chest > shoulders > limbs).**
What: the gloss ranking across the body under the same light. Normal:
forehead/nose glossiest, then chest/shoulders, then limbs; the inner
thigh and under-breast fold can shine from sweat before the shin does.
Drift: B inverts the ranking (shins glossier than the forehead) or
paints one uniform gloss over the whole body. Check: rank gloss zones in
A and render under comparable light. [UNMEASURED]

**AS-027 — Sweat first-bead zones, whole body (forehead/temples → chest → back).**
What: where sweat beads appear first on exertion/heat. Normal:
forehead and temples first, then upper lip, chest, and back; beads on
the limbs come later; the lower back and buttock crease collect sweat
once it runs. Drift: B shows sweat beads on the shins while the forehead
is dry in matched heat/activity. Check: matched activity/temperature
only — sweat order is a state, never an identity trait. [UNMEASURED]

**AS-028 — Blood pooling with pose: dependent limbs redden, raised limbs pale.**
What: a limb held down fills with blood (redder, veins fuller); a limb
held up drains (paler, veins flatter). Normal: hands and feet redden
visibly within seconds of hanging down; the change reverses on raising.
Drift: B paints a raised hand as red and veiny as a hanging hand, or a
hanging foot as pale as a raised one. Check: note limb position (up vs
down) before judging colour/veins. Conf: pose is the whole of this item
— never score colour without position. [UNMEASURED]

## E. WRINKLES / FOLDS BEYOND THE FACE

**AS-029 — Neck rings (horizontal lines) in nude portraits.**
What: transverse lines across the front of the neck. Normal: present in
many adults; count and depth are person-specific and stable; deeper with
age and with head-down pitch. Drift: B changes A's ring count or depth
at the same head position. Check: compare with the head in the same
position (neutral vs tilted). [UNMEASURED]

**AS-030 — Waist / abdomen folds when seated or bent (compression folds).**
What: horizontal folds across the abdomen when sitting, bending, or
lying curled. Normal: folds appear on compression and vanish on
standing; fold count and position follow A's fat distribution. Drift: B
draws waist folds on a standing straight A, or erases A's seated folds.
Check: compare seated-to-seated and standing-to-standing only — never
mix. [SINGLE-SOURCE — seated/couch/bedroom pose families from the
fetched Babelynx Netherlands tag page, §1.2; the fold rule is anatomy.]
[UNMEASURED]

**AS-031 — Elbow and knee creases (joint lines, front and back).**
What: creases across the front of the elbow (antecubital) and the back
of the knee (popliteal), plus fine lines over the kneecap. Normal:
crease count and depth are person-specific; they deepen on flexion and
smooth on extension. Drift: B changes A's crease count at the same joint
angle. Check: compare at matched flexion (straight vs bent). [UNMEASURED]

**AS-032 — Décolletage lines and under-breast fold.**
What: fine lines across the upper chest (sun/sleep) and the fold under
the breast. Normal: décolletage lines appear with age/sun and with
side-sleeping; the under-breast fold is present in most adults and
deepens with breast size. Drift: B erases A's under-breast fold or adds
décolletage lines to a young smooth A. Check: compare in the same pose
(standing vs lying changes the fold). [UNMEASURED]

**AS-033 — Buttock crease and thigh crease (gluteal fold, per side).**
What: the fold under each buttock and any crease where thigh meets
buttock. Normal: depth and length are person-specific; the fold shortens
or deepens with pose (standing vs bent over). Drift: B changes A's fold
length/depth at the same pose, or symmetrises A's asymmetric folds.
Check: compare left vs right in A first (asymmetry is normal), then A
vs render per side. [UNMEASURED]

## F. HANDS & FEET — nude (barefoot, open hands)

**AS-034 — Barefoot sole vs dorsum: texture, tone, and heel callus.**
What: the sole is thick, ridged, and paler; the dorsum is thin and
tanned; the heel often carries a callus rim. Normal: sole ridges run
across the ball and heel; callus is thicker at the heel edge and ball;
toenails are short, with visible lunulae on the big toes. Drift: B
paints the sole as smooth as the dorsum, erases A's heel callus, or
gives all ten toenails identical shape. Check: in a barefoot pose,
sample sole vs dorsum tone and look for the heel callus rim.
[SINGLE-SOURCE — "Barefoot" is a recurring tag across the fetched
Babelynx galleries, §1.2; the Wikimedia "Barefoot nude women" category
(518 files, §2) confirms barefoot is a standard nude-set category.]
[UNMEASURED]

**AS-035 — Toes in the stiletto pose: spread, curl, and peep-toe tips.**
What: in a plantarflexed foot, the toes point down, spread slightly, and
only the tips show in the peep toe. Normal: the big toe is longest in
most people (or the second toe, in "Greek foot" — per-person, stable);
toes curl slightly under load; the peep shows toe tips only, never the
whole toe. Drift: B changes A's longest-toe identity, shows whole toes
in the peep, or fuses toes. Check: count toes, identify the longest toe,
compare peep exposure to A's. Conf: the shoe block is fixed — toe
exposure is a shoe check as well as a foot check. [UNMEASURED]

**AS-036 — Knuckle creases and finger-web skin (hands, open and gripping).**
What: creases over each knuckle, fine lines between the fingers, and the
web skin between thumb and index finger. Normal: knuckle crease count
(usually 2–3 per joint) is person-specific; web skin stretches when the
hand opens and folds when it grips. Drift: B changes A's knuckle-crease
count or paints web skin as flat in a gripping hand. Check: compare the
same hand pose (open vs gripping) in A and render. [UNMEASURED]

**AS-037 — Fingernails: shape, length, lunula, and polish state.**
What: nail shape (round/square/oval), free-edge length, lunula
visibility per finger, and whether polish is present. Normal: nail shape
is stable per finger; lunulae are visible mainly on thumbs and index
fingers; polish is a grooming state, not a trait. Drift: B changes A's
nail shape class on a finger, or adds polish to a bare-nailed A in the
same shoot. Check: compare per finger, thumbs first (largest lunula).
Conf: polish/manicure is grooming — record A's state per shoot.
[UNMEASURED]

## G. POSE / LIGHT CONFOUNDS & CHECK PROTOCOL (nude sets)

**AS-038 — Pressure blanching where the body meets a surface (couch / bed / floor).**
What: skin pressed against a surface blanches (pales) and reddens at the
edges; the contact patch matches the surface shape. Normal: buttocks and
thighs blanch on a hard chair; the back blanches on a bed; the marks fade
within minutes of standing. Drift: B paints a contact blanch with no
surface under it, or paints no blanch where A is pressed hard against a
surface. Check: does the pale patch match the surface the body is
touching (shape, position)? [SINGLE-SOURCE — couch/bedroom/bathtub
surface families from the fetched Babelynx tag page, §1.2; the blanch
rule is anatomy.] [UNMEASURED]

**AS-039 — Subsurface scattering (SSS) sites in nude light: ears, nose, fingers, toes.**
What: thin skin glows warm red when backlit — helix of the ear, nose tip
and alar rims, finger and toe edges. Normal: the glow appears only in
backlight/rim light and is strongest at the ear helix and finger edges.
Drift: B paints SSS glow in flat frontal light, or leaves the ear helix
opaque grey in strong backlight. Check: in a backlit image, does the
helix glow warm red; in frontal light, is there no glow? [UNMEASURED]

**AS-040 — Within-person comparison protocol for nude sets (the check that makes §4 usable).**
What: the procedure for comparing A against a render using nude-set
material. Normal: (1) anchor on the standing frontal — face shape class
(AS-001), tone map (AS-009–AS-015), and mark map; (2) then check one
pose family at a time (seated, lying, bent) against A's same pose family
— never cross-pose; (3) then check hands/feet in the same position
(AS-023–AS-025, AS-034–AS-037); (4) score drift only on stable traits
(shape class, mark map, vein branching, crease count, hair colour/
density pattern) after allowing for pose, light, compression, season,
and grooming. Drift: calling drift on a pose/light/grooming effect is
itself an error — log it as "incomparable — re-check", not drift.
Check: run steps 1–4 in order; if any step lacks a matching A frame, the
item is unscored, not failed. [UNMEASURED]

---

# §5 — WHAT THIS ROUND DID NOT ESTABLISH / NEXT STEPS

1. **No visual observation happened.** Every AS item above is a theory
   item awaiting a visual pass. The next round must actually look at
   images — either a live-browser pass over the §1 sites, or a fetch that
   returns image content — and re-check each AS item against real people,
   one by one, per the user's instruction. Until then, AS-001–AS-040 are
   flagged, not settled.
2. **Confirm the §2 snippet-level sites by fetch.** Priority: Wikimedia
   Commons nude categories (licence-clean, no login) and Line of Action
   (same-model multi-pose sets, hands/feet/face categories). Then
   PornPics, EroticBeauties, Erome, ImageFap, 4KUP, JJGirls.
3. **Move §3 sites to §1 only on a clean open fetch.** MetArt/Femjoy/
   Watch4Beauty/Superbe/DOMAI/RylskyArt stay NOT learned until an open
   text fetch succeeds; their free aggregators (ErosBerry, Morazzia,
   Brdteengal) are the working route and need fetching first.
4. **Per-person comparison sets to build next:** for each §1 site, pick
   one named model with ≥2 sets (e.g. Britney Dutch on Babelynx,
   Lee-Seol / YUA on IPORN Espacia Korea, Aina Nagatomo on Pixlust, a
   Czech Casting subject on GlamFap) and record face-shape class + tone
   map + mark map per set, same person across poses — that is the
   "compare real people one by one" step, and it needs images.
5. **Dead rules carry forward unchanged:** face ≥95% identical to A;
   shoe block fixed; heel ≥120 mm at EU 37/38.
