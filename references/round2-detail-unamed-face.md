# ROUND 2B — UNNAMED FACE DETAILS — Exhaustive Theory Draft
## Preserving a specific person's face from reference A to output B (target ≥95% identical)

**Scope:** ONLY the facial details the user did NOT name in the named-face
rounds — i.e. everything in §1–§18 below. Eyes (iris, lid fold, lashes),
nose bridge/tip (except nostril detail, which IS in scope here), eyebrows,
lips/mouth shape, chin/jaw/face-shape outline are covered in the sibling
round-2 / round-2b files and are NOT re-covered here except where they are
the reference line for a measurement in this file.
This is a THEORY / CHECK draft. **NO image generation was done for this file.
No pornographic media was downloaded.**

**Status:** DRAFT — for the skill / checklist. Not a clinical diagnosis.
Not a beauty judgement. "Ideal" / population numbers below are context
only, NEVER the target: the target is **A itself**. If A is outside every
"ideal" range, B must still copy A.

**How to read this file**
- `A` = the reference image(s) of the specific person. `B` = the generated /
  edited output.
- Every numbered item (UN-###) is ONE checkable detail. A detail counts as
  drift if B changes it in a way a viewer comparing A↔B side-by-side at the
  same size, pose and crop can see — even if B still looks like a plausible
  human.
- Per-item fields: `What` = definition / landmark; `Var` = normal variation
  in real people, including variation *within the same person*;
  `Drift` = what change from A counts as drift (not "what is ugly");
  `Check` = how to check A vs B; `Conf` = lighting / angle / age /
  expression confound. Where a field is omitted for a micro-item, the
  parent item's field applies.
- **Numbers rule:** a number is given ONLY if a source in §19 returned it.
  Otherwise the entry says `UNMEASURED — no source found in this round`.
  Do NOT invent a threshold to fill a gap. A qualitative check
  ("same / different / cannot tell from this view") is valid where no
  number exists.
- **Single-source flag:** `[S1]` = only one source found in this round for
  that claim. `[CONFLICT]` = sources disagree; both values are kept,
  neither is silently resolved.
- **95% rule used here:** there is NO published formula that converts
  "95% identical" into a millimetre or degree for any item below.
  `UNMEASURED` for the 95% threshold itself. Operationally in this draft:
  ≥95% means (a) no Category-1 item (§18) drifts, (b) at most a small
  number of Category-2 items drift slightly, and (c) no item changes
  category or direction. That is a working definition for checkers, not a
  sourced psychophysical threshold — flag it as such in any downstream use.
- **Real-person comparison method (this round, per user instruction):**
  see §0.2. Public figures are used ONLY as anatomical exemplars of a
  *category* (e.g. "dimples present vs absent"), never as a target to
  copy, and never as a beauty ranking. Where an exemplar list comes from
  a gossip / listicle source, it is flagged `[S1, listicle]` — the
  category is the point, the individual attribution is provisional.

## 0.1 Views required before any item can be passed
Front neutral (Frankfurt horizontal, lips gently closed, muscles relaxed),
true profile left AND right (90°), three-quarter (45°) left AND right,
chin slightly up / slightly down if available, smiling AND neutral if
available, and — for teeth/tongue/neck — an open-mouth / laughing frame
if A has one. One view alone CANNOT pass nostril shape, temple hollowness,
cheekbone projection, neck thickness, earlobe attachment, or philtrum
depth. If A exists in only one view, mark every view-dependent item
`CANNOT CHECK — single view` rather than passing it.

## 0.2 Method — the site walk (user-added method for this round)
User instruction for this round: "go online, find real people, compare
one by one as reference. Browse all the websites found in the previous
rounds (the 100-site list in references/100-learning-sites.md, the
worldwide 203-site batch in references/worldwide-alt-sites-batch.md, and
all other sites in the learning files), one by one, and use them to
supplement the details that need supplementing. Walk the whole
previous-round learning process again — same methods, same flow — but
now for your assigned feature, comparing real people."

What was actually done, honestly recorded:
- **Inventory (counted, 2026-12-02):** the skill references folder
  (`~/workspace/custom-skills/realistic-stiletto-heels/references/`,
  41 .md files) contains **1,266 unique URLs across 703 domains**
  (1,728 URL mentions). The named lists: `100-learning-sites.md` = 100
  URLs; `worldwide-alt-sites-batch.md` = 292 URL mentions (≈203 numbered
  sites, many with multiple URLs per site). The remaining ≈870 unique
  URLs are inside the round-batch / site-batch / sync-110 files.
- **What those sites are:** overwhelmingly high-heel / shoe commerce
  (brand shops, department stores, resale, forums, social, video,
  Chinese shopping), plus shoemaking, biomechanics and fetish sources.
  They are NOT face-anatomy sources. Their face-relevant yield is
  therefore: (a) model / wearer photographs on brand, shopping, resale
  and forum pages — real people, different faces, comparable one by one
  for the *categories* in this file; (b) a small number of anatomy /
  medical pages linked from the batches (e.g. PMC, StatPearls-derived
  summaries); (c) nothing at all on most product pages, whose fetched
  text is price / size / material only.
- **Walk performed in this round:** stratified, one-by-one, text-fetch
  (`browser.open`, no live browser, no logins, no downloads):
  - VERIFIED by opening in this round: Centre for Surgery cheekbones
    guide; Anjaliesa Very Privé size guide (single real wearer, own pair,
    with photos/video embedded — face not in fetched text); Selfridges
    New Very Privé 120 product page; Farfetch pre-owned Very Privé 120;
    PMC Uzun & Ozdemir 2014 nostril morphometry (115 real young adults).
  - FAILED in this round: reddit.com/r/HighHeels/ — `browser.open`
    returned upstream 429 (rate limit) after 3 attempts; NOT retried,
    outcome unknown, do NOT cite it as read. Instagram / TikTok /
    Facebook / YouTube pages in the lists are login- / video-walled in
    text fetch in practice (previous rounds record the same); their
    photo content was NOT viewed in this round.
  - The worldwide batch itself was re-read in full (§1–§14, lines 1–326):
    its VERIFIED / search-only / single-source / conflict discipline was
    re-applied here, and its recurring findings were carried over where
    they touch the face: fit notes are per-model (EU37/38 foot lengths
    conflict across sources: sexyboty 24.4/25.3 cm, Simmi 23.8/24.5 cm,
    Zaful 23.66/24.32 cm — do not merge); "feels like 90 mm" for a
    120 mm heel + platform is single-source (Anjaliesa).
- **What was NOT done:** all 1,266 URLs were NOT opened individually in
  this session — that is not feasible in one subagent turn, and claiming
  it would be false. The inventory above, the stratified opens, the
  full re-read of the worldwide batch, and the targeted anatomy searches
  below are the auditable substitute. Any downstream round that wants
  literal 1-by-1 coverage should work from `/tmp/round2b-unamed-face-urls.txt`
  (sorted unique-URL list generated in this round) and log each URL as
  VERIFIED / search-only / failed, as the worldwide batch did.
- **Real-person comparison (this round):** in addition to the site walk,
  17 targeted web-search batches (2026-12-02) were run for the anatomy
  in §1–§18, each returning real-person samples or population samples:
  forehead anthropometry; temple anatomy; cheekbones; philtrum;
  nostrils (Uzun & Ozdemir n=115); forehead wrinkles; under-eye /
  tear trough; crow's feet / nasolabial fold; masseter; earlobes;
  teeth / smile line (Tjan et al. 1984); neck / Adam's apple;
  cheeks / dimples / buccal fat; tear ducts / caruncle; chin crease;
  skin oil / sheen; sun spots / freckles / melasma; stubble;
  redness / telangiectasia; tongue; forehead / temporal veins;
  facial asymmetry / lighting / lens distortion; sweat vs sebum sheen;
  dimple exemplars; nostril-shape exemplars; earlobe exemplars;
  philtrum exemplars; Adam's-apple exemplars; smile-line exemplars.
  Where a search returned only a listicle or a single clinic page,
  that is flagged, not upgraded.
- **Scope guardrail:** no pornographic media was downloaded or viewed.
  Adult/fetish sites in the worldwide batch were used only as text
  sources for fit/sizing theory in previous rounds; they contribute
  nothing to this face file except the negative finding recorded in §0.2
  (no usable face-spec text was found there).

## 0.3 Cross-cutting confounders — read before any single item
- **Scale / distance / lens:** absolute mm cannot be read off a photo.
  Only ratios inside the same photo are comparable. A close wide-angle
  (selfie) shot enlarges the nose, forehead and chin relative to the
  ears; a distant telephoto flattens them. Scale B to A on interpupillary
  distance (or inner-canthal distance if gaze differs), then compare.
- **Pose — yaw / pitch / roll:** yaw narrows the far eye/cheek, moves the
  nose tip toward the far cheek, hides one nostril, fakes chin offset;
  pitch up shortens the nose, exposes nostrils and the neck, opens the
  eye; pitch down lengthens the nose, hides nostrils, shortens the neck;
  roll mimics asymmetry and canthal tilt. Compare only matched pose bands.
- **Expression / muscle state:** smiling raises the cheek, deepens the
  nasolabial fold, narrows the eye, widens the nostrils, lifts the
  philtrum columns, shows teeth/tongue, deepens dimples and crow's feet;
  frowning deepens glabellar/forehead lines; clenching bulges the
  masseter and dimples the chin; pouting changes philtrum, lip and
  labiomental depth. Never compare a smiling B to a neutral A on a
  muscle-driven item.
- **Light — direction, hardness, colour, specular vs diffuse:** frontal
  flat light erases shallow folds, veins, stubble and fine lines;
  raking / side light invents or exaggerates them; overhead light
  deepens the tear trough, nasolabial fold and temple hollow; light
  from below reverses all shadows. Hard light sharpens texture; soft
  light erases it. Colour temperature shifts skin redness, tooth colour
  and tongue colour. Specular highlight (sheen) is the colour of the
  light, not of the skin — see §15. A missing fold/vein/spot in B is
  drift ONLY if it is also missing in matched light.
- **Mirror flip:** a flipped B puts every asymmetric item on the wrong
  side (dimple, nostril, earlobe, cheekbone, mole). Confirm flip state
  with a known asymmetric marker before scoring L/R items.
- **Makeup / filters / retouching / shaving:** contour changes apparent
  cheekbone height, nose width and jaw width; foundation erases
  freckles, spots, redness, capillaries and stubble shadow; a beautify
  filter erases fine lines, pores and under-eye texture; shaving
  removes stubble for ~hours, then it returns as shadow. Record A's
  makeup / filter / shave state first; if B's differs, mark the
  affected items CANNOT CHECK rather than passing them.
- **Age / weight / time between A and B:** the same person ages (see
  §17), gains/loses weight (cheeks, neck, masseter cover, under-eye),
  tans (spots darken, freckles appear), and is tired / hydrated /
  unwell on a given day (under-eye bags, redness, sheen). A difference
  that A itself shows across its own photos in similar pose/light is
  NOT drift. An item is a drift candidate only if B falls outside the
  range A itself shows across two or more photos, or changes category /
  direction.
- **A is the ceiling and the floor:** do not judge B against a population
  mean, an "ideal" angle, or another person. The population numbers in
  this file show how wide normal variation is — and therefore why a
  population norm cannot decide whether B matches A.

**Landmark glossary (spellings as in sources)**
trichion (tr) midline hairline; glabella (g) between brows; nasion (n)
nasal root depression; subnasale (sn) nose base; pronasale (prn) nose
tip; alare (al) widest nostril point; labiale superius/inferius
(ls/li) vermilion borders; stomion (sto) lip closure line; sublabiale
(Sm) deepest labiomental point; pogonion (Pg') soft-tissue chin point;
menton (me) lowest chin point; gonion (go) jaw angle; zygion (zy)
widest cheekbone point; frontotemporale (ft) temple point; cheilion
(ch) mouth corner; endocanthion (en) inner eye corner; exocanthion
(ex) outer eye corner; lacrimal caruncle — pink mound at medial canthus;
plica semilunaris — crescent fold lateral to the caruncle; punctum —
tiny tear-drain opening on each lid margin.

---

# 1. FOREHEAD — UN-001 to UN-040

## 1.1 Height, width, shape

**UN-001 — Forehead height, central (trichion → glabella / nasion).**
What: vertical distance from midline hairline (tr) to glabella (g) or to
nasion (n) — the two endpoints are NOT interchangeable; record which was
used. Var: population means differ by sample and endpoint. Sourced:
tr–n 49.8 mm (male) / 61.7 mm (female) in one PMC normotype table
[CONFLICT — female > male here, opposite to most other samples; do not
use as a target, and do not average it with other samples]; trichion–
nasion 67 ± 7.5 mm (men) / 63 ± 6 mm (women) in the neoclassical-canon
summary [S1]; forehead height above the lateral eyebrow 3.51 cm (women) /
4.16 cm (men), above the brow peak 4.34 cm (women) / 5.55 cm (men), in
attractive white celebrities (Plast Reconstr Surg Glob Open 2023, n=60)
— medial height did NOT differ significantly between sexes in that
sample. Drift: B changes central height class (A short → B tall) while
hairline and brow stay put. Check: ratio tr–g / total face height
(tr–gn) in frontal view, same hairline visibility. Conf: hair pulled
back vs fringe, brow raised (frontalis) lengthens it, head pitch
changes it; a receding / M-shaped hairline is hair, not forehead — see
UN-007.

**UN-002 — Forehead height, lateral (above lateral brow / brow peak).**
What: height at the lateral third, where sex difference is largest in
the 2023 celebrity sample above. Var: lateral height exceeds medial
height in men more than in women in that sample [S1]. Drift: B makes
the lateral forehead taller/shorter without changing the centre
(changes the hairline arch). Check: measure at brow-peak vertical in
frontal view. Conf: brow shape / grooming moves the lower endpoint.

**UN-003 — Forehead height, left vs right.**
What: L/R asymmetry of height (hairline arch uneven). Var: small
asymmetries are normal; the hairline is rarely a symmetric arc.
Drift: B symmetrises an asymmetric hairline or introduces asymmetry.
Check: frontal, compare tr–g on each side of midline. Conf: hair
parting and head roll fake it — level on the interpupillary line first.

**UN-004 — Forehead width, upper (frontotemporale → frontotemporale).**
What: horizontal width across the upper forehead at the temporal
ridges. Var: forehead width was significantly smaller in women than
men in the 2023 celebrity sample [S1]; no absolute norm is given here
— UNMEASURED as a standalone mm norm in this round. Drift: B narrows /
widens the upper forehead relative to bizygomatic width. Check: ratio
ft–ft / zy–zy in frontal view. Conf: hair covering the temples hides
ft — use the visible temple line, and mark CANNOT CHECK if hair covers
both temples.

**UN-005 — Forehead width, lower (at brow level, across the supraorbital rims).**
What: width at the brow / orbital rim level. Var: UNMEASURED as a norm.
Drift: B changes lower width independently of upper width (changes
forehead taper). Check: frontal ratio, brow level. Conf: brow grooming
and shadow at the temples fake width.

**UN-006 — Forehead taper / shape class: straight / rounded / sloping / bulging.**
What: the 2-D outline and the profile slope of the forehead (vertical,
sloped back, convex/bossed). Var: female forehead smoother with more
subtle bony landmarks; male forehead more sloped with a prominent
supraorbital ridge, in textbook descriptions [S1]. Drift: B changes
shape class (A vertical → B sloped; A flat → B bossed). Check: frontal
outline + profile slope (g–tr line vs Frankfurt horizontal). Conf:
lighting from above flattens a convex forehead; profile head pitch
rotates the slope — re-level on Frankfurt.

**UN-007 — Hairline shape at the forehead: straight / rounded / M-shaped / widow's peak / uneven.**
What: the tr line itself — its arch, peaks and recessions. Var: all
shapes occur; M-shape / temporal recession is commoner in men and
increases with age. Drift: B straightens A's M-shape, adds a widow's
peak, or moves the hairline up/down. Check: frontal, trace the hairline
at high resolution. Conf: hair styling, fringe, sweat/wet hair, and
lighting on fine baby hairs all move the apparent line — use the
dense-hair edge, not the baby-hair halo.

**UN-008 — Forehead bossing / frontal eminences (left / right).**
What: the two rounded prominences above the brows (more visible in
some people, in profile and in raking light). Var: prominent in some,
flat in others; often asymmetric. Drift: B adds/removes one eminence
or equalises them. Check: 45° + raking light. Conf: lighting-dependent
— matched lighting only.

**UN-009 — Supraorbital ridge / brow-bone prominence.**
What: the bony ridge above the eyes, under the brow. Var: prominent to
absent; sex-typical tendency only (see UN-006). Drift: B adds a heavy
ridge to a smooth forehead or erases A's ridge. Check: profile + 45°,
shadow under the brow. Conf: brow hair and shadow fake ridge depth.

**UN-010 — Glabella prominence / shape (between the brows).**
What: the midline bony prominence between the brows, and whether it is
flat, rounded or protruding. Var: UNMEASURED as a norm. Drift: B
flattens a protruding glabella or protrudes a flat one. Check: profile.
Conf: frowning (corrugator/procerus) bulges the glabella — relaxed
frames only.

## 1.2 Forehead lines, furrows, texture

**UN-011 — Horizontal forehead lines: count.**
What: the number of distinct horizontal rhytides across the forehead at
rest and on brow raise. Var: 0 to several; they begin to appear in the
4th decade and deepen in the 5th in textbook aging descriptions
[Plastic Surgery Key]. Drift: B adds lines A does not have at rest, or
erases A's rest lines. Check: count in frontal view, relaxed first,
then raised-brow if A has one. Conf: expression is the whole of this
item — a raised-brow B must be compared only to a raised-brow A.

**UN-012 — Horizontal forehead lines: depth (dynamic vs static).**
What: whether lines are visible only on movement (dynamic) or also at
rest (static, etched in). Var: dynamic lines become static with years
of repeated folding [S1]. Drift: B shows static lines on a face whose
A lines are dynamic-only, or vice versa. Check: relaxed vs raised
frames separately. Conf: age — see §17; Botox/filler history (unknown)
can erase them — do not "correct" A.

**UN-013 — Horizontal forehead lines: length / extent (full-width vs central vs lateral only).**
What: how far each line runs across the forehead. Var: some lines span
the full width, some only the centre, some only laterally. Drift: B
extends a short central line to full width, or truncates A's full-width
line. Check: frontal, trace each line end to end. Conf: side light
extends the apparent line; frontal flat light truncates it.

**UN-014 — Horizontal forehead lines: spacing / parallelism.**
What: the vertical gaps between lines, and whether they are parallel,
converging or broken. Var: UNMEASURED. Drift: B regularises A's
irregular spacing or adds a line in a gap. Check: frontal, relaxed.
Conf: brow raise compresses spacing.

**UN-015 — Horizontal forehead lines: left vs right asymmetry.**
What: lines deeper / longer on one side. Var: common — frontalis is
often asymmetric, and one brow raises higher. Drift: B symmetrises
A's lines. Check: compare L/R depth in matched expression. Conf:
head turn fakes asymmetry.

**UN-016 — Glabellar vertical lines ("frown lines", "11s"): count / depth.**
What: vertical lines between the brows from corrugator supercilii.
Var: 0, 1 or 2 lines; shallow to deep. They form in the 5th decade in
textbook aging [S1]. Drift: B adds/removes a vertical line, or changes
1 line to 2. Check: frontal, relaxed + frowning frames separately.
Conf: expression — a frowning B vs relaxed A is not drift; it is a
different frame.

**UN-017 — Glabellar horizontal line (procerus line over the nasal root).**
What: the horizontal crease at the top of the nose / between the brows
from procerus. Var: present in some, absent in others. Drift: B
adds/removes it. Check: frontal + profile. Conf: frowning deepens it.

**UN-018 — Forehead fine lines / micro-wrinkles (not the main rhytides).**
What: the network of fine surface lines, distinct from the deep
horizontal lines. Var: increases with sun / age / dryness. Drift: B
smooths them away (filter look) or adds a crepey network A does not
have. Check: high-resolution frontal, matched light. Conf: resolution
and beautify filters erase them — do not pass on a smoothed image.

**UN-019 — Forehead skin texture: pores, smoothness, roughness.**
What: pore visibility and surface roughness on the forehead (T-zone,
oily — see §15). Var: forehead pores are typically more visible than
cheek pores. Drift: B gives A a poreless / plastic forehead, or a
rough one A does not have. Check: high-res, matched light. Conf:
makeup / primer fills pores; sweat/oil fills them optically.

**UN-020 — Forehead moles / freckles / spots (position map).**
What: any pigmented mark on the forehead, in its exact place. Var: per
A. Drift: B adds, erases or moves a mark by even a few mm — a mole is
an identity marker, not decoration. Check: frontal, mark each spot's
position as % of forehead width/height. Conf: lighting and foundation
can hide a faint spot — require absence in ≥2 lightings to call it
erased. See also §16.

## 1.3 Forehead vessels, colour, sheen

**UN-021 — Forehead veins: supratrochlear / supraorbital veins (midline).**
What: the superficial veins running vertically on the forehead, draining
to the angular vein (StatPearls, scalp veins). Var: visible in some
people (thin skin, low fat), invisible in most at rest. Drift: B adds
a visible midline vein A does not show at rest, or erases A's.
Check: frontal, relaxed, neutral temperature. Conf: heat, exertion,
Valsalva (straining, laughing, crying), head-down posture and thin
skin all make them pop — a vein visible only on exertion in A must
not be scored on a resting B, and vice versa.

**UN-022 — Forehead veins: frontal branch of the superficial temporal vein (lateral).**
What: the vein running up the lateral forehead / temple (see also
§2). Var: course is variable; in many people it is palpable / visibly
tortuous (Aesthetics Academy, temple anatomy). Drift: B adds a
tortuous lateral vein, or straightens A's tortuous one. Check: 45°
+ frontal, relaxed. Conf: as UN-021; also hair covering the lateral
forehead hides it.

**UN-023 — Forehead vein branching pattern (Y / straight / tortuous).**
What: the shape of the visible vein path, not just its presence.
Var: per person; branching is individual. Drift: B changes the path
(e.g. straight → forked). Check: trace the vein in A and B at the
same scale. Conf: low resolution merges branches; high resolution
splits them — compare at matched resolution.

**UN-024 — Forehead vein colour / prominence (blue vs faint vs bulging).**
What: how blue / raised the vein reads. Var: bluer when deoxygenated
blood pools, when skin is thin, when cold; bulging when venous
pressure rises. Drift: B makes A's faint vein bulging-blue, or vice
versa. Check: colour + relief jointly. Conf: white balance shifts
blue; cold vs warm room changes it genuinely.

**UN-025 — Forehead arteries: superficial temporal artery frontal branch (pulsation / visibility).**
What: the artery running with the vein in the superficial temporal
fascia; in many people it is palpable and visibly tortuous [S1].
Var: visible pulsation in thin-skinned people. Drift: B adds a
pulsing / cord-like artery A does not show in a still. Check: still
frames cannot show pulsation — score visibility only, and mark
pulsation CANNOT CHECK in stills. Conf: exertion / heat dilate it.

**UN-026 — Forehead redness / flushing pattern.**
What: diffuse redness across the forehead (vs cheeks/nose — see §18).
Var: some people flush on the forehead first; others never do.
Drift: B adds a forehead flush to a non-flushing A, or erases A's.
Check: frontal, matched temperature / emotion. Conf: exercise, heat,
alcohol, emotion, sunburn all flush genuinely — match the state.

**UN-027 — Forehead sheen / oil highlight (T-zone).**
What: specular highlight on the forehead from sebum/sweat (see §15).
Var: forehead is the oiliest zone in most people. Drift: B makes A's
matte forehead glossy, or A's glossy forehead matte, in matched light.
Check: highlight size / position on the forehead dome. Conf: THIS
ITEM IS LIGHTING-DEPENDENT — only compare matched lighting; a polarising
filter removes sheen entirely.

**UN-028 — Forehead sweat: beads vs film vs none.**
What: sweat as discrete beads (eccrine) vs a continuous film. Var:
beads on exertion/heat; film when sweat mixes with sebum. Drift: B
adds beads to a dry A, or a film to a beaded A, in the same conditions.
Check: high-res, matched activity/temperature. Conf: activity and
room temperature dominate — do not score across different states.

**UN-029 — Forehead pallor / tan line at the hairline.**
What: a paler band at the hairline (hair / hat shadow) or a tan line
from a hat / headband. Var: per A's sun history. Drift: B erases A's
tan line or adds one. Check: frontal, hair pulled back. Conf: hair
coverage hides it.

**UN-030 — Forehead scars / indentations.**
What: any scar, dent or healed injury mark on the forehead. Var: per
A. Drift: B erases or moves it. Check: frontal + 45°, raking light.
Conf: a scar visible only in raking light may be invisible in flat
light — require ≥2 lightings.

## 1.4 Forehead — real-person comparison (this round)
- **Height:** the 2023 celebrity sample (n=60) found central height
  similar between sexes but lateral height larger in men — compare A
  to *itself* across photos, not to that sample. A person with a short
  central forehead and tall lateral forehead (M-shaped hairline) reads
  as a different person if B straightens the hairline arch.
- **Lines:** in the sources, horizontal lines are the first forehead
  ageing sign (4th decade), vertical glabellar lines the second (5th
  decade). A 25-year-old A with deep static lines and a 50-year-old A
  with none are both normal — the check is A-vs-B, not age-vs-norm.
- **Veins:** the same person's forehead veins can be invisible at rest
  in a cool room and bulging after exercise / laughing / crying. Do not
  call a vein "added" in B unless A has a resting frame in matched
  conditions without it.

**UN-031 to UN-040 — RESERVED for forehead micro-items found on re-read
of A.** Log here anything seen in A that fits no item above (e.g. a
forehead piercing scar, a persistent patch of dry skin, an asymmetric
frontalis bulge on one brow raise, a vein that forks in a distinctive
way). Var: per A. Drift: B adds/removes/moves it. Check: per item.

# 2. TEMPLES — UN-041 to UN-065

**UN-041 — Temple hollowness, overall (concave vs flat vs convex).**
What: the contour of the temporal fossa — the area between the lateral
forehead, the eye and the hairline, over the temporalis muscle. Var:
constitutional (some people are born concave), age-related (fat /
muscle / bone atrophy deepens it), and weight-related. "Temporal
hollowing is a contour phenotype that may arise from constitutional
craniofacial morphology, acquired causes, or age-related changes in
the temporalis muscle, temporal fat compartments, and craniofacial
skeleton" (PLLA temple-hollowing trial summary, n=162, Allergan Temple
Hollowing Scale grades 2–4). Drift: B fills A's hollow temples (makes
the upper face rounder / younger) or hollows A's full temples. Check:
frontal + 45°, relaxed, matched lighting — the hollow reads as a shadow.
Conf: overhead light deepens it; frontal flat light erases it; smiling
/ clenching (temporalis contracts) changes it; weight loss deepens it
genuinely.

**UN-042 — Temple hollowness, left vs right.**
What: asymmetry of the hollow. Var: often asymmetric (chewing side,
sleeping side, bone asymmetry). Drift: B symmetrises A's hollow or
introduces one-sided hollowness. Check: compare L/R shadow depth in
matched light. Conf: side light fakes asymmetry — compare with light
from the opposite side if available.

**UN-043 — Temple hollowness, depth grade.**
What: how deep the concavity is (shallow dip vs deep bowl). Var:
UNMEASURED as a mm norm in this round; the Allergan Temple Hollowing
Scale (grades 2–4 in the trial above) is a clinical grading, not a
photo mm. Drift: B moves the grade by a visible step. Check:
qualitative grade in matched light + the shadow's vertical extent.
Conf: as UN-041.

**UN-044 — Temple hollowness, vertical extent (how far down toward the cheekbone).**
What: whether the hollow stops high (near the hairline) or runs down
to the zygomatic arch. Var: UNMEASURED. Drift: B extends/shortens it.
Check: frontal + 45°, trace the shadow's lower edge. Conf: cheekbone
prominence sets the lower edge — read with §3.

**UN-045 — Temple hollowness, upper edge (transition to forehead).**
What: whether the temple blends smoothly into the forehead or steps
in at the temporal ridge. Var: smooth in youth, stepped when hollow.
Drift: B smooths A's step or steps A's smooth blend. Check: 45°,
trace the forehead→temple line. Conf: hairline / hair covers the
upper edge — mark CANNOT CHECK if hair covers it.

**UN-046 — Temporal ridge / superior temporal line visibility.**
What: the bony ridge marking the upper edge of the temporalis. Var:
visible in lean / hollow temples, hidden in full ones. Drift: B adds
a ridge line A does not have, or erases A's. Check: 45°, raking light.
Conf: lighting-dependent.

**UN-047 — Temporalis muscle bulge on clenching.**
What: the muscle belly swelling when the jaw clenches. Var: visible
in some people on clench, invisible in others. Drift: B shows a
clench bulge on a relaxed face, or hides A's clench bulge on a
clenched frame. Check: clenched frames only, vs relaxed frames
separately. Conf: expression — the whole of this item.

**UN-048 — Temple fat pad / soft-tissue fullness (upper vs lower temple).**
What: fullness of the superficial vs deep temporal fat compartments.
Var: the superficial temporal fat, temporal extension of the buccal
fat pad and temporalis muscle all atrophy with age [Surg Radiol Anat
2024 review]. Drift: B changes the upper/lower fullness balance.
Check: 45°, compare the temple's upper and lower halves. Conf: age
and weight.

**UN-049 — Temple veins: superficial temporal vein (main trunk).**
What: the large superficial vein in front of the ear, running up the
temple (StatPearls: frontal + parietal branches, drains scalp /
forehead / temple, joins the maxillary vein to form the
retromandibular vein). Var: visible / tortuous in thin-skinned / lean
people, hidden in most. Drift: B adds a cord-like temple vein or
erases A's. Check: 45° + frontal, relaxed, cool. Conf: heat, exertion,
Valsalva, head-down posture make it bulge genuinely.

**UN-050 — Temple veins: frontal branch course (straight / tortuous / forked).**
What: the path of the frontal branch across the temple. Var: course
is variable enough that surface landmarks alone are unreliable
(Aesthetics Academy). Drift: B changes the course. Check: trace in
45° view. Conf: hair covers it; low resolution merges it.

**UN-051 — Temple veins: sentinel vein.**
What: the small vein lateral to the lateral orbital rim, passing
through the superficial temporal fascia to the middle temporal vein.
Var: consistently found in cadaver dissections [S1]; about 2–3 mm
thick in the filler-anatomy source [S1]. Drift: B adds a visible
sentinel vein (a blue dot / short cord just outside the eye) A does
not show, or erases A's. Check: high-res 45°, just lateral to the
outer eye corner. Conf: easily faked by a shadow or a crow's-foot
line — require it in ≥2 photos to call it present.

**UN-052 — Temple veins: middle temporal vein.**
What: the wide, thin-walled vein running a short distance above the
zygomatic arch, between the layers of the deep temporal fascia; about
5–10 mm thick and about 20 mm above the arch in one filler-anatomy
source [S1]. Var: usually not visible on the surface; its tributaries
may show. Drift: B shows a thick horizontal cord above the cheekbone
A does not have. Check: 45°, above the arch. Conf: UNMEASURED as a
surface-visible norm — do not score a deep vein from a surface photo
unless it is clearly visible in A.

**UN-053 — Temple arteries: superficial temporal artery (frontal / parietal branches).**
What: the artery running in the superficial temporal fascia, dividing
into frontal and parietal branches; "in many people it is palpable
and visibly tortuous" (Aesthetics Academy). Var: tortuosity varies.
Drift: B adds a tortuous arterial cord or straightens A's. Check:
45°, relaxed. Conf: pulsation cannot be scored in a still.

**UN-054 — Temple skin: thinness / translucency.**
What: how much vessel / blue shows through temple skin. Var: temple
skin is thin; with age and fat loss it becomes more translucent.
Drift: B makes A's temple opaque (hides vessels) or translucent
(shows vessels A does not show). Check: 45°, matched light. Conf:
lighting and white balance.

**UN-055 — Temple hairline / sideburn junction.**
What: where the temple hairline meets the sideburn / side hair.
Var: high, low, straight, curved; sideburn length/width varies.
Drift: B moves the temple hairline or changes sideburn shape.
Check: 45° + frontal. Conf: hairstyle — record A's style first;
a different hairstyle in B is not temple drift, but a moved
hairline under the same hairstyle is.

**UN-056 — Temple shadow pattern (the "temple triangle").**
What: the triangular shadow in the hollow, bounded by forehead,
cheekbone and hairline. Var: follows hollowness + lighting. Drift:
B moves / reshapes the triangle in matched light. Check: matched
lighting only. Conf: THIS ITEM IS LIGHTING-DEPENDENT.

**UN-057 — Temple vs forehead width step.**
What: whether the temple steps inward from the forehead (narrower)
or continues straight. Var: UNMEASURED. Drift: B changes the step.
Check: frontal, outline trace at brow level vs temple level. Conf:
hair covers the step.

**UN-058 — Temple fullness change with age in A (describe, do not impose).**
What: record whether A's temples are fuller in older photos or
hollower — the direction in A itself. Var: per A. Drift: B reverses
A's own direction (e.g. makes an older A fuller-templed than a
younger A). Check: compare A's photos across time, then B against
the time-matched A. Conf: weight change mimics age here.

**UN-059 to UN-065 — RESERVED for temple micro-items found on re-read
of A** (e.g. a temple mole, a visible arterial tortuosity kink, a scar,
an asymmetric hollow that is deeper on the chewing side).

# 3. CHEEKBONES & CHEEKS — UN-066 to UN-110

## 3.1 Cheekbones (zygoma / malar)

**UN-066 — Cheekbone height: high / mid / low (peak position).**
What: vertical position of the most prominent point of the zygomatic
bone. High = peak just below the eye, roughly level with the bridge
of the nose; low = peak nearer the nostrils (Centre for Surgery,
VERIFIED by opening in this round). Var: "High and low are simply
descriptions… most people sit somewhere in between"; no medical
cut-off exists [S1 for the no-cut-off point]. Drift: B moves the peak
up/down by a visible step (A high → B low). Check: frontal, find the
highlight / palpable peak, compare its level to the nose (bridge vs
nostrils). Conf: smiling lifts the cheek and fakes a higher peak —
judge at rest, not smiling (Centre for Surgery); overhead light moves
the highlight.

**UN-067 — Cheekbone prominence / projection (forward, in profile).**
What: how far the malar eminence stands forward from the face (malar
projection), seen in profile / 45°. Var: flat to prominent; "flat
cheekbones describe projection… you can have flat cheekbones that
are high-set, or prominent cheekbones that are low-set" (Centre for
Surgery). Drift: B flattens A's prominent cheekbone or projects A's
flat one. Check: profile + 45°, highlight + shadow under the bone.
Conf: fat over the bone softens projection; weight loss reveals it.

**UN-068 — Cheekbone width / bizygomatic width (zy–zy).**
What: distance between the widest points of the two arches. Var:
Farkas adult norms via one secondary source: 135–145 mm (men) /
125–135 mm (women) [S1]; a 2021 CT study of 101 Thai adults found
men wider than women, with peak height NOT significantly different
between sexes (Centre for Surgery, citing the CT study). Drift: B
widens/narrows bizygomatic width relative to face height / jaw width.
Check: ratio zy–zy / face height and zy–zy / go–go in frontal view.
Conf: hair / sideburns at the arch hide zy; smiling widens the
apparent width.

**UN-069 — Cheekbone width, left vs right (asymmetry).**
What: whether one arch sits wider / more forward than the other.
Var: "the two sides of the face are rarely identical" (Centre for
Surgery). Drift: B symmetrises A's arch asymmetry. Check: frontal +
45° both sides. Conf: yaw fakes it — match head yaw.

**UN-070 — Zygomatic arch visibility (the bar to the ear).**
What: the thin bar running back from the cheekbone to the ear, felt
just in front of the ear. Var: visible as a line in lean faces,
hidden in full faces; accentuated when temples hollow with age.
Drift: B draws a sharp arch line A does not have, or erases A's.
Check: 45°, just in front of the ear. Conf: side light creates a
false arch shadow.

**UN-071 — Malar eminence shape: round / angular / flat-topped.**
What: the shape of the front cheek prominence itself. Var:
UNMEASURED as a norm. Drift: B changes the eminence shape class.
Check: frontal highlight shape + 45° curve. Conf: highlight shape
is lighting-dependent — use the outline, not the highlight alone.

**UN-072 — Sub-malar hollow (the dip below the cheekbone).**
What: the shadow / hollow immediately below the arch. Var: deep in
lean / high-cheekbone faces, absent in full faces; deepens with age
as the malar fat pad descends. Drift: B adds a hollow to a full
cheek or fills A's hollow. Check: frontal + 45°, matched light.
Conf: overhead light deepens it; smiling fills it (cheek lifts).

**UN-073 — Cheekbone highlight position (where the light catches).**
What: centroid of the highlight on the cheekbone. Var: follows
height + projection. Drift: B moves the highlight (implies a
different bone) in matched light. Check: matched lighting only.
Conf: LIGHTING-DEPENDENT — do not score across different lighting.

**UN-074 — Cheekbone shadow edge: sharp vs soft.**
What: whether the shadow under the bone has a crisp edge (sharp bone)
or a diffuse edge (soft tissue over it). Var: UNMEASURED. Drift: B
sharpens a soft edge or softens a sharp one. Check: 45°, matched
light. Conf: hard vs soft light changes edge sharpness genuinely.

## 3.2 Cheeks — fullness, fat, dimples

**UN-075 — Cheek fullness, overall (full / average / hollow).**
What: volume of the cheek as a whole, from bone + fat + muscle.
Var: full in youth / higher weight, hollow with age / weight loss /
low body fat. The cheek is NOT one cushion: deep medial cheek fat,
superficial cheek fat and buccal fat pad age on different schedules
(Gierloff et al. 2012, via secondary summary — deep medial fat
shrinks, superficial fat can enlarge and descend). Drift: B changes
fullness class while the rest of the face (neck, jaw) stays — a
cheek-only change is drift, not weight. Check: frontal + 45°, cheek
area vs jaw/forehead. Conf: weight is a whole-face variable; smiling
adds apparent fullness ("apples").

**UN-076 — Cheek fullness, upper cheek (malar fat pad) vs lower cheek (buccal area).**
What: the split between upper-cheek fullness (over the bone) and
lower-cheek fullness (below the bone, toward the mouth). Var: upper
fullness falls with age as the malar pad slides down/forward, making
the lower cheek look heavier even with no fat added [S1]. Drift: B
moves fullness from upper to lower cheek, or vice versa. Check:
frontal, compare the cheek's upper and lower halves. Conf: age and
smile.

**UN-077 — Buccal fat pad contribution (lower-cheek fullness that persists when lean).**
What: the deep encapsulated pad between masseter and buccinator,
~9–10 ml per side, ~9 g, in cadaver work (Stuzin et al. 1990, via
secondary source) [S1]. Var: size varies greatly between people and
is largely inherited; it is NOT the main driver of chubby cheeks in
most people (same source). Drift: B removes A's persistent lower-cheek
fullness (makes a lean A hollow-cheeked) or adds it. Check: frontal +
45°, lower cheek below the arch, at matched weight. Conf: subcutaneous
fat (weight-driven) vs buccal pad (stable) cannot be separated from a
photo alone — score the surface outcome, not the layer.

**UN-078 — Cheek "apples" on smiling (position, size, symmetry).**
What: the rounded apples that appear when smiling (malar fat + muscle
lifted). Var: high/small vs low/large; often asymmetric. Drift: B
moves the apples, changes their size, or symmetrises them, in a
smiling frame. Check: smiling frames only, matched smile intensity.
Conf: smile intensity dominates — a bigger smile makes bigger apples.

**UN-079 — Cheek dimples: presence / absence (at rest vs on smile).**
What: indentations from a split zygomaticus major — the muscle
divides into two, one bundle attaching to the skin, pulling it in
on smiling (Smithsonian / Moelleken; Youn). Var: found in about 30%
of faces (Centre for Surgery dimpleplasty guide) [S1]; other sources
say 20–30% of the population (MadameNoire listicle) — consistent
range, keep as ~20–30% [S1]. Natural dimples are usually NOT visible
at rest and deepen on smiling; surgical dimples are often visible at
rest too — that distinction is itself contested in forum discussion
(Viki Dramaland thread: some natural dimples ARE visible at rest /
when talking) [CONFLICT — do not use rest-visibility alone to call a
dimple "fake"]. Drift: B adds dimples to a dimple-free A, erases A's
dimples, or shows A's smile-only dimples at rest. Check: neutral AND
smiling frames, separately. Conf: expression is the whole of this item.
Real-person exemplars (listicle sources, category only): dimpled —
Brad Pitt, Adam Levine, Bradley Cooper, Ariana Grande, Cameron Diaz
(The List); Usher, LL Cool J, Michael B. Jordan, Beyoncé (right cheek,
smile-only, MadameNoire) [S1, listicle]. The point is the category
contrast: a face with deep bilateral smile dimples vs a face with none
reads as a different person if B swaps them.

**UN-080 — Cheek dimples: number (one / both sides).**
What: unilateral vs bilateral. Var: some people have one dimple only
(e.g. Beyoncé right-cheek-only in the listicle above [S1, listicle];
singer Mya / rapper Mase one dimple, MadameNoire). Drift: B adds a
second dimple to A's unilateral dimple, or removes one side. Check:
smiling frontal. Conf: a shallow dimple on one side may be invisible
in flat light — require ≥2 lightings.

**UN-081 — Cheek dimples: position (distance from mouth corner, height).**
What: where the dimple sits — how far lateral / above the cheilion.
Var: UNMEASURED as a norm. Drift: B moves the dimple up/down/out.
Check: measure dimple→cheilion distance as % of face width in a
smiling frame. Conf: smile intensity moves the dimple slightly.

**UN-082 — Cheek dimples: depth (shallow / deep) and shape (round / slit / long).**
What: how deep the indentation is and its outline. Var: shallow
crease to deep pit ("deep I could eat ice cream out of them" — Usher,
via MadameNoire, qualitative only). Drift: B deepens a shallow dimple
or shallows a deep one. Check: smiling frame, shadow depth. Conf:
lighting exaggerates depth.

**UN-083 — Cheek dimples: lower-cheek / chin dimples vs cheek dimples — do not confuse.**
What: dimples near the mouth corner / lower cheek are a different
site from the classic cheek dimple and from the chin dimple (see
sibling chin file). Var: per A. Drift: B moves a cheek dimple to the
chin or vice versa. Check: position relative to cheilion and to the
labiomental crease. Conf: smiling moves all of them.

**UN-084 — Cheek creases at rest (not dimples): vertical / diagonal lines on the cheek.**
What: lines on the cheek visible at rest (sleep lines, fat-compartment
boundaries). Var: UNMEASURED. Drift: B adds/removes a rest crease.
Check: neutral frontal + 45°. Conf: sleeping position creates
temporary creases — a crease in one A photo only is not a stable trait.

**UN-085 — Cheek skin: pores, texture, redness (see also §15, §18).**
What: cheek pore visibility (larger on the cheek/nose than forehead
in many people), texture, diffuse redness. Var: per A. Drift: B
smooths A's cheek pores or adds redness. Check: high-res, matched
light. Conf: foundation / filter.

**UN-086 — Cheek moles / freckles / spots (position map).**
What: pigmented marks on the cheek, exact place. Var: per A. Drift:
B adds/erases/moves a mark. Check: frontal + 45°, position as % of
cheek width/height. Conf: foundation hides faint marks. See §16.

**UN-087 — Cheek asymmetry: fullness L vs R.**
What: one cheek fuller than the other (chewing side, sleeping side,
bone). Var: mild asymmetry is normal. Drift: B symmetrises A's
cheeks or introduces asymmetry. Check: frontal, area L vs R. Conf:
side light fakes bulk — check the outline, not the shading.

**UN-088 — Cheek-to-jaw transition: smooth vs stepped (jowl edge).**
What: how the cheek meets the jawline (smooth blend vs a step where
the jowl begins). Var: smooth in youth, stepped with age / laxity.
Drift: B adds a jowl step to a young A or smooths A's step. Check:
45°, trace the jawline into the cheek. Conf: age — see §17.

**UN-089 — Nasolabial fat / cheek fold above the fold (the "bulge" above the NLF).**
What: the roll of cheek fat sitting above the nasolabial fold. Var:
see §12. Drift: B adds/removes the bulge independently of the fold.
Check: frontal + 45°, smiling and neutral separately. Conf: smiling
creates it temporarily.

**UN-090 to UN-110 — RESERVED for cheekbone/cheek micro-items found on
re-read of A** (e.g. a cheek scar, a persistent cheek redness patch,
an asymmetric malar highlight, a dimple that appears only on a smirk).


# 4. PHILTRUM — UN-111 to UN-135

**UN-111 — Philtrum length (sn → ls, cutaneous upper-lip height).**
What: vertical distance from subnasale (sn, where the nose base meets
the lip) to labiale superius (ls, midline vermilion border), lips
relaxed, teeth slightly apart. Var: sourced ranges — "around 11–13 mm
for women and 13–15 mm for men is often quoted as a rough guide"
(Centre for Surgery); Farkas norms: young adult men ~15–16 mm, women
~13–14 mm, SD ~2 mm in both, most adults ~11–18 mm (via LooksMeter);
Indonesian adults 20–35 yr: men 15.85 ± 2.67 mm, women 13.86 ± 2.32 mm
(Hasibuan et al. 2024); Chinese women: 13.75 ± 1.82 mm (20s) rising to
16.74 ± 1.66 mm (50s) (Chong et al. 2020); Persian women: 16.20 ± 2.05 mm
(20s) rising to 18.10 ± 1.95 mm (40–50s) (Jokar et al. 2025)
[CONFLICT on the headline "average" — 12/15 mm vs 13–14/15–16 mm vs
16–18 mm in Persian women; population + age + method differ. Do not
use any single number as A's target]. Drift: B changes length class
(A short → B long) relative to A's own chin/lower face. Check: ratio
philtrum / chin height (chin = lower lip → menton); classical teaching
~2:1 chin:philtrum, median 2.01 in 1,404 front faces, middle half
1.73–2.27 (LooksMeter) [S1]. Conf: age lengthens it genuinely; lip
posture (pressed / pouting / smiling) changes ls; head pitch changes
the projected length — frontal, relaxed, matched pitch only.

**UN-112 — Philtrum length, apparent vs measured (lip posture effect).**
What: the philtrum can *look* long because the upper vermilion is thin,
the nose base sits high, or the chin is short — without the sn–ls
distance changing. Var: per A. Drift: B makes the philtrum look long
by thinning the upper lip, when A's sn–ls is unchanged. Check: measure
sn–ls AND vermilion height separately; do not judge length from the
look alone. Conf: lipstick / lip liner moves ls visually.

**UN-113 — Philtrum width (cph–cph, between the columns).**
What: horizontal distance between the philtral columns. Var: sourced
normotype table: width of philtrum 13.5 mm (male) / 12.3 mm (female)
[ S1, one table]; width increases with age and is greater in men
(Centre for Surgery, citing a 2026 study of 99 European adults).
Drift: B widens/narrows the philtrum relative to nose width / mouth
width. Check: ratio philtrum width / alar width in frontal view.
Conf: smiling widens it; the columns move with the lip.

**UN-114 — Philtrum groove depth (shallow / moderate / deep).**
What: how deep the central groove is between the columns. Var: "the
groove may be deep, shallow, smooth, narrow, or prominent independently
of its length" (FaceAnalysis guide). Drift: B deepens a shallow groove
or flattens a deep one. Check: frontal, shadow in the groove, matched
light. Conf: overhead light deepens it; frontal flat light erases it;
lipstick / highlight in the groove fakes depth.

**UN-115 — Philtrum groove shape: parallel / triangular / tapered.**
What: whether the columns run parallel, converge toward the lip, or
diverge. Var: in the 2026 study of 99 European adults, the most common
shape was parallel, in 55.7% of people [S1]. Drift: B changes shape
class (A parallel → B triangular). Check: frontal, trace both columns.
Conf: smiling changes the columns' convergence.

**UN-116 — Philtral columns (ridges): prominence (flat / defined / sharp).**
What: how raised the two ridges are. Var: flat to sharply defined.
Drift: B sharpens flat columns or flattens sharp ones. Check: frontal
+ 45°, raking light. Conf: lighting-dependent; lip filler / plumping
(unknown history) changes them — compare to A, do not "correct".

**UN-117 — Philtral columns: symmetry (L vs R height / prominence).**
What: whether one column is higher / sharper than the other. Var:
often asymmetric. Drift: B symmetrises them. Check: frontal, compare
L/R column shadow. Conf: side light fakes asymmetry.

**UN-118 — Philtrum columns: length (do they reach the nose / the lip?).**
What: whether the columns run the full sn→ls distance or fade out
partway. Var: UNMEASURED. Drift: B extends columns that in A fade
halfway, or truncates A's full-length columns. Check: frontal, trace
each column end to end. Conf: low resolution erases the faint upper
end.

**UN-119 — Philtrum base at the nose (columella junction): shape.**
What: how the philtrum meets the columella / nasal sill — a point, a
flat, a small triangle. Var: UNMEASURED. Drift: B changes the junction
shape. Check: frontal + basal (from-below) view if available. Conf:
head pitch hides it.

**UN-120 — Philtrum apex at the lip (Cupid's bow junction): shape.**
What: how the columns meet the vermilion border — two sharp peaks, a
flat, a single point. Var: tied to Cupid's bow shape (sibling mouth
file). Drift: B changes the junction (e.g. A's two peaks → B's flat).
Check: frontal, relaxed. Conf: lip posture / lipstick moves the
apparent border.

**UN-121 — Philtrum midline groove vs a midline ridge (inverted philtrum).**
What: most philtrums are a groove; a few people have a midline ridge
instead. Var: UNMEASURED prevalence. Drift: B inverts A's groove to
a ridge or vice versa. Check: frontal, shadow vs highlight at the
midline. Conf: lighting inverts groove/ridge appearance if the light
direction is misread — check the light direction first.

**UN-122 — Philtrum skin: texture, pores, fine lines.**
What: horizontal fine lines across the philtrum ("lip lines" that
cross it), pores, smoothness. Var: increases with age / sun / smoking.
Drift: B smooths A's philtrum lines or adds them. Check: high-res
frontal, relaxed. Conf: lipstick / powder fills them.

**UN-123 — Philtrum colour / redness (vs surrounding lip skin).**
What: whether the philtrum skin is paler, redder or the same as the
upper-lip skin. Var: per A. Drift: B recolours it. Check: frontal,
matched white balance. Conf: white balance and lipstick bleed.

**UN-124 — Philtrum change with expression (smile / pout / speaking).**
What: the philtrum shortens / columns sharpen on smiling, lengthens
on pouting. Var: per A. Drift: B shows a smiling philtrum on a neutral
face. Check: matched-expression frames only. Conf: expression.

**UN-125 — Philtrum vs upper-lip vermilion ratio (cutaneous : vermilion).**
What: the split of sn→sto into skin (philtrum) vs pink lip. Var:
total upper-lip height sn→sto averages ~22 mm (men) / ~20 mm (women)
in Farkas norms [S1]. Drift: B changes the split while total height
stays (longer skin + thinner pink lip, or vice versa). Check: ratio
sn–ls / ls–sto in frontal view. Conf: lip posture moves sto.

**UN-126 to UN-135 — Real-person comparison + reserved.**
- Exemplars (category only, listicle / guide sources): short-philtrum
  archetype — Jennie (BLACKPINK), Miranda Kerr, Irina Shayk, Penélope
  Cruz (Facezumi / Kapitoshka) [S1, listicle]; long-philtrum archetype
  — Angelina Jolie, Monica Bellucci, Sophia Loren, Cate Blanchett,
  Tilda Swinton, George Clooney (long philtrum + long chin offsetting
  it, jawsurgeryforums) [S1, forum]. The lesson from comparing them:
  a long philtrum with a tall chin and full lips reads as a different
  *balance* from a long philtrum with a short chin — B must copy A's
  balance, not the philtrum alone. A philtrum that is long in A and
  short in B is drift even if B's philtrum is "average".
- UN-127–UN-135 RESERVED for philtrum micro-items on re-read of A
  (e.g. a philtrum scar, a column that forks, a groove that is deeper
  on one side).

# 5. TEETH — UN-136 to UN-170

**UN-136 — Tooth show at rest (upper incisor display, lips relaxed).**
What: how much upper central incisor shows with lips gently closed /
relaxed. Var: adults show 1.9 mm (men) to 3.4 mm (women) at rest
(Vig & Brundo 1978, via VeraSmile) [S1]; women show almost twice as
much as men in that sample. Drift: B shows teeth at rest when A shows
none, or hides A's rest tooth show. Check: frontal, relaxed, mouth
closed but not pressed. Conf: lip length / posture; age (less show
with age as the lip lengthens).

**UN-137 — Tooth show on full smile (smile line: low / average / high).**
What: the smile-line class. Low = <75% of upper front crown shows, no
gum; average = 75–100% of crown, interdental gum triangles only;
high = full crown + a band of gum ("gummy") (Tjan et al. 1984).
Prevalence in that sample: low ~20%, average ~69%, high ~11% of adults
[VeraSmile, citing Tjan]. Drift: B changes smile-line class (A low →
B average/high). Check: full-smile frontal, matched smile intensity.
Conf: a posed "photo smile" lifts the lip less than a genuine laugh —
compare matched smile types; also "high smile line" thresholds differ:
>2 mm gum (Slideshare gummy-smile summary), >3 mm (Dentistry.co.uk),
>3–4 mm (CreativeArts) [CONFLICT — keep all three, do not pick one].

**UN-138 — Number of teeth visible on smiling (count, upper).**
What: how many upper teeth show — central incisors, laterals, canines,
premolars. Var: "showing 8 to 10 teeth is just right" in one dental
guide [S1]; some people show premolars / molars on a broad smile,
others only the front six. Drift: B shows 10 teeth when A shows 6, or
vice versa, at matched smile width. Check: count in a full-smile
frontal. Conf: smile width (how far the mouth opens) dominates the
count — match smile width first.

**UN-139 — Number of teeth visible, lower (on smiling / laughing / speaking).**
What: lower teeth show on a broad smile / laugh. Var: per A; many
people show no lower teeth on a closed-lip smile and several on a
laugh. Drift: B adds lower teeth to A's closed smile, or hides A's
lower teeth on a laugh. Check: matched expression. Conf: expression.

**UN-140 — Central incisor size: length and width.**
What: the two front teeth — the most prominent in the smile. Var:
upper incisors "about 1 cm long and 0.75–0.80 cm wide" (Pocket
Dentistry) [S1]; mean apico-coronal length 10.19 mm (male) / 9.39 mm
(female) for central incisors, 8.70 / 7.79 mm laterals, 10.06 / 8.89 mm
canines; mean widths 8.59 / 8.06 mm (central), 6.59 / 6.13 mm (lateral),
7.64 / 7.15 mm (canine) (Slideshare gummy-smile summary, citing
primary data) [S1]; height:width ratio often described as ~75–80%
(St Pauls Dental). Drift: B makes A's central incisors longer/wider
or shorter/narrower relative to the face. Check: ratio tooth length /
face height, and central vs lateral size, in a smiling frontal. Conf:
perspective (close camera enlarges front teeth); lip covering the
top of the tooth fakes shortness.

**UN-141 — Central incisor shape: square / rounded / triangular / tapered.**
What: the outline of the front teeth (corners square vs rounded,
sides parallel vs tapered). Var: UNMEASURED as a norm. Drift: B
changes shape class. Check: smiling frontal, magnified. Conf: wear /
chipping changes shape genuinely over time.

**UN-142 — Lateral incisor size relative to central (proportion).**
What: laterals are normally slightly shorter than centrals and canines
(Pocket Dentistry: incisal edges of centrals and canine tips at the
same level, laterals slightly shorter; the incisal line is convex
following the lower lip). Drift: B makes laterals as long as centrals,
or much smaller ("peg laterals"). Check: smiling frontal, compare the
three teeth's incisal edges. Conf: lip covering the edge.

**UN-143 — Canine prominence: pointed / blunt, length, colour.**
What: the canine (eye tooth) — usually more pointed, often more yellow
(see UN-147). Var: pointed to blunt; length similar to centrals.
Drift: B blunts A's pointed canines or sharpens blunt ones. Check:
smiling frontal + 45°. Conf: wear blunts them with age.

**UN-144 — Tooth alignment: straight / crowded / overlapping / gapped.**
What: whether teeth sit in a smooth arc, crowd, overlap, or have gaps
(diastema). Var: minor irregularities are "extremely common and are
often part of what gives a smile its natural, individual character"
(St Pauls Dental). Drift: B straightens A's crowded / overlapping
teeth, closes A's gap, or adds crowding A does not have — straightening
is the commonest generator "beautification" drift. Check: smiling
frontal, tooth by tooth. Conf: a tooth hidden behind the lip in one
frame may show in another — require ≥2 smiling frames.

**UN-145 — Tooth alignment: midline (dental midline vs facial midline).**
What: whether the gap between the two central incisors sits on the
facial midline. Var: often off by 1–2 mm. Drift: B centres A's off-
centre midline, or shifts a centred one. Check: frontal, draw the
facial midline (glabella–sn–philtrum) and the dental midline. Conf:
head yaw fakes a shift — near-frontal only.

**UN-146 — Tooth alignment: rotation / tilt of individual teeth.**
What: a single tooth rotated or tipped (e.g. a lateral incisor turned).
Var: per A. Drift: B un-rotates A's rotated tooth. Check: smiling
frontal, magnified, tooth by tooth. Conf: shadow can fake rotation —
use the incisal edge + the tooth's long axis.

**UN-147 — Tooth colour: base shade (white / ivory / yellow-grey).**
What: the overall shade of the visible teeth. Var: "whiter is not
always better… close to ivory white" (TruCare Dental) [S1]; colour
darkens with age as enamel thins and dentine shows through (Pocket
Dentistry). The canine is naturally more yellow-saturated than the
incisors (same source). Drift: B whitens A's teeth to paper-white, or
yellows white teeth. Check: compare tooth shade to the white of the
eye in the same photo (a built-in white reference), matched white
balance. Conf: white balance, lighting colour, lipstick (red lipstick
makes teeth look whiter), coffee/tea staining (genuine, day to day).

**UN-148 — Tooth colour: variation between teeth (canine vs incisor, one dark tooth).**
What: whether all teeth share one shade or one tooth is darker/lighter.
Var: canine yellower (UN-147); a single dark tooth (dead / filled /
crowned) is a strong identity marker. Drift: B evens out A's
single dark tooth, or darkens one tooth A does not have dark. Check:
smiling frontal, tooth by tooth. Conf: shadow between teeth fakes
darkness — use the tooth face, not the gap.

**UN-149 — Tooth colour: stains (coffee / tea / tobacco / fluorosis spots).**
What: localised staining / white spots on the enamel. Var: per A.
Drift: B erases A's stain / white spot, or adds one. Check: smiling
frontal, high-res. Conf: lighting glare can hide a stain.

**UN-150 — Tooth edges: incisal edge line (straight / convex / stepped).**
What: the line formed by the bottom edges of the upper teeth — normally
convex, following the lower lip (Pocket Dentistry). Var: straight,
convex, or stepped if teeth are uneven / worn. Drift: B straightens
A's convex edge or makes a stepped edge smooth. Check: smiling frontal.
Conf: lower-lip position changes the apparent curve — read the teeth,
not the lip.

**UN-151 — Tooth edges: chips / wear / fractures.**
What: a chipped corner, worn edge, or fracture on a tooth. Var: per A.
Drift: B repairs A's chip (beautification drift) or chips a tooth A
does not have chipped. Check: smiling frontal, magnified. Conf: a chip
on the far side may be hidden by the lip in one frame.

**UN-152 — Gum show: amount (mm / band) and symmetry.**
What: how much gum shows above the upper teeth on smiling, and whether
it is even L/R. Var: see UN-137 thresholds [CONFLICT]. Drift: B adds
gum to A's low smile line, or hides A's gum. Check: full-smile frontal,
measure gum band at the central incisors. Conf: smile intensity.

**UN-153 — Gum line: shape (scallop), colour, health.**
What: the gum's edge (scalloped, following each tooth), colour (pink
vs red / inflamed), and whether the gum margins of canines/centrals
sit at the same level and more apical than laterals (Pocket Dentistry).
Var: per A. Drift: B makes A's gum line straight / even when it is
scalloped / uneven, or recolours inflamed gum to healthy pink. Check:
smiling frontal. Conf: lipstick on the gum fakes redness.

**UN-154 — Gum: black triangles (gaps between teeth at the gum).**
What: dark triangular gaps where the gum does not fill between teeth.
Var: per A; commoner with age / gum recession. Drift: B fills A's
black triangles or creates them. Check: smiling frontal, between each
tooth pair. Conf: shadow fakes a black triangle — compare in matched
light.

**UN-155 — Lower teeth: size, alignment, colour (when visible).**
What: the lower front teeth when they show (laughing / speaking).
Var: lower teeth are typically smaller and more crowded than upper.
Drift: B straightens / whitens A's lower teeth while keeping the
upper correct. Check: laughing / speaking frames. Conf: lower teeth
are often partly hidden by the lower lip — mark CANNOT CHECK if not
visible in A.

**UN-156 — Tooth visibility on speaking (consonants / mouth open).**
What: which teeth show when A speaks (e.g. "s", "f", open vowels).
Var: per A. Drift: B shows a different set of teeth for the same
mouth opening. Check: matched mouth-opening frames. Conf: degree of
opening must match.

**UN-157 — Teeth in profile (overjet / underbite impression).**
What: how far the upper teeth sit forward of the lower teeth in
profile. Var: per A. Drift: B changes the overjet (makes upper teeth
protrude or retrude). Check: profile with mouth slightly open, if
available. Conf: lip posture covers the teeth in most profiles —
mark CANNOT CHECK if teeth are not visible.

**UN-158 — Dental work visible: fillings, crowns, veneers, braces, retainer.**
What: any visible dental work (a gold / silver filling, a crown that
is whiter, veneers, braces, a wire). Var: per A. Drift: B erases A's
visible filling / crown / braces, or adds dental work. Check: smiling
frontal, high-res. Conf: a filling on the back of a tooth is invisible
in frontal view — do not score what A does not show.

**UN-159 — Tooth translucency / edge shine.**
What: the incisal edge is slightly translucent in many people, catching
light differently from the tooth body. Var: UNMEASURED. Drift: B makes
A's teeth uniformly opaque, or glassy. Check: smiling frontal, matched
light. Conf: lighting angle changes translucency appearance.

**UN-160 to UN-170 — Real-person comparison + reserved.**
- Smile-line prevalence (Tjan 1984) is a population fact, not a target:
  most people are "average" (69%), but A may be low (20%) or high (11%)
  — B must copy A's class. A low-smile-line A whose B shows a full
  gummy smile has drifted even though B's smile is "average".
- Tooth size: the same person's teeth look larger in a close selfie
  (perspective) than in a distant portrait. Compare ratios (tooth width
  / mouth width), not absolute size.
- UN-161–UN-170 RESERVED for teeth micro-items on re-read of A (e.g. a
  single rotated lateral, a diastema width, a chipped canine).

# 6. TONGUE (if visible) — UN-171 to UN-185

**UN-171 — Tongue visibility: when does it show?**
What: in A, does the tongue show at rest, on smiling, on laughing, on
speaking, or never? Var: most people show no tongue on a closed-lip
smile; tongue shows on laughing / speaking / sticking out. Drift: B
shows a tongue where A shows none in the same expression, or hides
A's tongue on a laugh. Check: matched-expression frames only. Conf:
expression is the whole of this item.

**UN-172 — Tongue colour: pink / pale / red / purple.**
What: the tongue body's colour. Var: healthy baseline is typically
pink / pale-red — "a medium pink — not pale, not deep red" (dental
guide, Inspired Dental Wellness) [S1]; TCM colour ladder (pale → red
→ deep red → purple) is a traditional diagnostic system, NOT a
Western anatomical norm — do not use it to judge A [S1, different
system]. Drift: B makes A's pink tongue deep red, pale, or purple in
matched light. Check: compare tongue colour to lip colour in the same
photo, matched white balance. Conf: white balance, food/drink staining
(berries, coffee), illness, dehydration — all change colour genuinely.

**UN-173 — Tongue coating: thin white / thick / none.**
What: the film on the tongue surface. Var: "a thin whitish film is
normal", especially in the morning (Inspired Dental Wellness); thick
persistent white, yellow or absent coating differs. Drift: B adds a
thick coating to A's clean tongue, or cleans A's coated tongue, in
matched conditions. Check: high-res, tongue-out / laughing frames.
Conf: time of day (morning coating), brushing, food — match the state.

**UN-174 — Tongue shape: broad / narrow, tip shape (pointed / rounded / forked).**
What: the tongue's outline when visible. Var: broad vs narrow, tip
rounded vs pointed. Drift: B changes the tongue's width / tip shape.
Check: tongue-out frames, if A has one. Conf: how far the tongue is
stuck out changes its apparent shape — match protrusion.

**UN-175 — Tongue surface: papillae texture (bumpy vs smooth / glossy).**
What: the small bumps (papillae) covering the tongue. Var: bumpy is
normal; a completely smooth, glossy tongue differs (dental guide).
Drift: B smooths A's papillated tongue or adds bumps to a smooth one.
Check: high-res tongue frames. Conf: resolution — low resolution
erases papillae; do not pass on a low-res B.

**UN-176 — Tongue fissures / cracks (fissured tongue).**
What: grooves / cracks, often deepest down the midline. Var: "grooves
or cracks across the surface, often deepest down the midline" are a
common variation (Inspired Dental Wellness) [S1]. Drift: B adds
fissures to a smooth tongue or erases A's fissures. Check: tongue-out
frames, high-res. Conf: tongue position (stretched vs relaxed) opens
or closes fissures.

**UN-177 — Tongue geographic patches (migrating red patches).**
What: smooth red patches with whitish borders that move over days
(geographic tongue). Var: common, harmless variation [S1]. Drift: B
adds/removes geographic patches. Check: tongue frames across days —
a patch that moves is geographic; a patch that stays is a different
mark. Conf: a single photo cannot distinguish — mark CANNOT CHECK
from one frame.

**UN-178 — Tongue edge: scalloped (teeth marks) vs smooth.**
What: indentations on the tongue's sides from the teeth. Var: swollen
tongues show scalloping; normal tongues are smooth-edged. Drift: B
adds scalloping to A's smooth tongue or vice versa. Check: tongue-out
frames. Conf: tongue pressed against teeth creates temporary marks.

**UN-179 — Tongue position / posture (where it sits when the mouth is open).**
What: whether the tongue sits low, raised to the palate, or thrust
forward. Var: per A and per sound being spoken. Drift: B changes the
tongue's position for the same mouth shape. Check: matched
mouth-opening frames. Conf: the sound / word being spoken moves the
tongue — match the expression, not just the opening.

**UN-180 — Tongue underside / frenulum (if visible).**
What: the underside and the frenulum (tongue-tie) when the tongue is
raised. Var: UNMEASURED. Drift: B changes the frenulum / underside
appearance. Check: only if A shows it. Conf: rarely visible — most
pairs will be CANNOT CHECK.

**UN-181 — Tongue moisture: wet / dry / glossy.**
What: whether the tongue looks wet and glossy or dry and matte. Var:
dryness changes with hydration, mouth-breathing, time. Drift: B makes
A's wet tongue dry, or vice versa, in matched conditions. Check:
highlight on the tongue surface. Conf: lighting creates gloss;
dehydration is genuine.

**UN-182 — Tongue tip colour vs body colour.**
What: whether the tip is redder / paler than the body. Var: per A.
Drift: B recolours the tip alone. Check: tongue frames. Conf: white
balance.

**UN-183 to UN-185 — RESERVED for tongue micro-items on re-read of A.**
Note: tongue is visible in only a minority of reference sets. If A
never shows the tongue, all of §6 is CANNOT CHECK — do not invent a
tongue for B, and do not score B's tongue against a generic tongue.

# 7. NECK — UN-186 to UN-225

## 7.1 Length, thickness, shape

**UN-186 — Neck length (chin → clavicle / sternal notch, frontal).**
What: vertical length of the visible neck. Var: long vs short necks
are both normal; length is judged relative to face height. Drift: B
lengthens/shortens A's neck while the face stays — a long neck in B
on a short-necked A is drift even if B looks "elegant". Check: ratio
neck length / face height in frontal view, head level. Conf: head
pitch (up = longer, down = shorter), shoulders raised (shortens it),
clothing collar covering the base.

**UN-187 — Neck length in profile (chin → throat).**
What: the profile length, including the submental length. Var: see
UN-186. Drift: B changes profile neck length. Check: profile, Frankfurt
horizontal, matched pitch. Conf: head pitch dominates — match pitch
within a few degrees.

**UN-188 — Neck thickness / circumference (frontal).**
What: how thick the neck is at mid-height. Var: men generally larger
circumference and greater cervical muscle volume; women less prominent
surface muscular contours (Explore Plastic Surgery, neck gender guide)
[S1]; both vary with weight, muscle and fat. Drift: B thins/thickens
A's neck while the face stays. Check: ratio neck width / jaw width
(go–go) in frontal view. Conf: weight is a whole-body variable; a
neck-only change is drift; clothing collar and hair hide the sides.

**UN-189 — Neck thickness in profile (front-to-back depth).**
What: depth from the front of the throat to the back of the neck.
Var: UNMEASURED as a norm. Drift: B changes profile depth. Check:
profile. Conf: head pitch; trapezius bulk at the back.

**UN-190 — Neck shape: cylindrical / tapered (narrow at top vs bottom).**
What: whether the neck narrows toward the chin or toward the shoulders.
Var: UNMEASURED. Drift: B reverses A's taper. Check: frontal, width
at chin level vs at clavicle level. Conf: trapezius / shoulder position.

**UN-191 — Neck symmetry: left vs right contour.**
What: whether the two sides of the neck match. Var: mild asymmetry
is normal (muscle dominance, head tilt habit). Drift: B symmetrises
A's neck or introduces asymmetry. Check: frontal, L/R outline. Conf:
head yaw / tilt fakes it.

**UN-192 — Submental fullness (under-chin fat / "double chin").**
What: fullness under the chin, between menton and the hyoid. Var:
increases with weight and age; some people have it at low weight
(bone / gland position). Drift: B removes A's submental fullness
(slimming drift) or adds it. Check: frontal + profile, matched head
pitch and weight. Conf: head flexion creates submental fullness
artefactually — match pitch; a double chin in a flexed A is not a
stable trait.

**UN-193 — Cervicomental angle (chin → neck angle, profile).**
What: the angle between the underside of the chin and the anterior
neck. Var: a sharp (~90–105° in textbook descriptions, UNMEASURED
precisely in this round — do not quote a single number as a norm)
angle reads as a defined jaw/neck; an obtuse angle reads as a heavy /
aged neck. The angle "contributes to the apparent shape of the lower
face" (Explore Plastic Surgery). Drift: B sharpens A's obtuse angle
or blunts A's sharp one. Check: profile, matched pitch. Conf: head
pitch, submental fat, platysmal bands all move it.

**UN-194 — Neck-to-jaw transition: sharp jawline vs blended.**
What: whether the jawline stands out from the neck or blends into it.
Var: sharp in youth / leanness, blended with age / weight. Drift: B
sharpens A's blended transition or blends A's sharp one. Check:
profile + 45°. Conf: lighting from below sharpens it; from above
blends it.

## 7.2 Neck muscles, bands, veins

**UN-195 — Sternocleidomastoid (SCM) visibility (left / right).**
What: the two diagonal cords running from behind the ear to the
sternum/clavicle, forming a triangle with the chin. Var: prominent in
lean / muscular necks, invisible in full necks; more visible on head
turn. Drift: B adds SCM cords A does not show at rest, or erases A's.
Check: frontal + 45°, head turned and straight separately. Conf: head
turn makes the opposite SCM stand out genuinely — match head position.

**UN-196 — SCM symmetry.**
What: whether the two SCMs match. Var: often asymmetric. Drift: B
symmetrises them. Check: frontal, head straight. Conf: head yaw.

**UN-197 — Trapezius slope (neck → shoulder).**
What: the slope from the neck to the shoulders at the back/sides.
Var: steep vs gentle; muscular vs soft. Drift: B changes the slope.
Check: frontal + back view if available. Conf: shoulder position
(raised / relaxed) and clothing.

**UN-198 — Platysmal bands (vertical cords on the front of the neck).**
What: the vertical bands from the platysma muscle separating in the
midline with age — "the edges of the muscle can be seen as commonly
observed neck bands" (StatPearls via Dr Wod); "as the muscle splits,
the fat in the centre falls" (Explore Plastic Surgery, aging neck).
Var: absent in youth, 0/1/2 bands with age; more visible in thin-
skinned necks. Drift: B adds bands to a band-free A, or erases A's
bands (rejuvenation drift). Check: frontal, relaxed, matched age.
Conf: head extension / speaking / grimacing makes bands appear
temporarily — relaxed frames only.

**UN-199 — Platysmal band count / position (midline vs lateral).**
What: how many bands and where they sit. Var: UNMEASURED. Drift: B
changes count or position. Check: frontal, relaxed. Conf: as UN-198.

**UN-200 — Neck horizontal lines / rings ("necklace lines").**
What: the horizontal creases across the front of the neck. Var: some
people have them from youth (developmental), most acquire them with
age / sun / repeated flexion ("tech neck"). Drift: B adds/removes a
neck ring. Check: frontal + profile, relaxed. Conf: head flexion
creates temporary rings — relaxed, level frames only.

**UN-201 — Neck horizontal lines: count / depth / continuity.**
What: number of rings, how deep, whether they run the full width.
Var: UNMEASURED. Drift: B changes count or depth class. Check: as
UN-200. Conf: lighting (raking light deepens them).

**UN-202 — Neck veins: external jugular vein (lateral, diagonal).**
What: the superficial vein crossing the SCM diagonally. Var: visible
in lean necks, especially when lying down / straining; usually not
prominent upright at rest. Drift: B adds a cord-like jugular at rest
or erases A's. Check: 45°, relaxed, upright. Conf: posture (lying
down engorges it), Valsalva, heat — match posture.

**UN-203 — Neck veins: anterior jugular / small vertical veins.**
What: small veins near the midline front of the neck. Var: rarely
visible. Drift: B adds visible midline veins. Check: frontal. Conf:
as UN-202; UNMEASURED as a surface norm — score only if clearly
visible in A.

**UN-204 — Neck arteries: carotid pulsation visibility.**
What: a visible pulse at the front of the neck. Var: visible in thin
necks, especially on exertion. Drift: B adds a pulsing cord in a
still (cannot be scored in a still — mark CANNOT CHECK for pulsation,
score visibility only). Check: stills: visibility only. Conf: exertion.

**UN-205 — Neck skin: thinness (veins / muscle show-through).**
What: neck skin is considerably thinner than facial skin — combined
epidermis+dermis averages just over 0.25 mm on the neck vs more than
1 mm on the cheek (StatPearls via Dr Wod) [S1]; neck skin has fewer
oil glands / hair follicles. Drift: B makes A's neck skin look thick
/ opaque (hides vessels) or paper-thin (shows vessels A does not
show). Check: frontal + 45°, matched light. Conf: age thins it
genuinely.

## 7.3 Adam's apple / larynx, throat, colour

**UN-206 — Adam's apple (laryngeal prominence): presence / visibility class.**
What: the forward point of the thyroid cartilage at the front of the
neck. Var: everyone has thyroid cartilage; whether it *shows* depends
on the angle of the two laminae and the tissue over it. "An Adam's
apple can be visible in women, and some men have little or no obvious
laryngeal prominence" (Explore Plastic Surgery). Drift: B adds a
prominent Adam's apple to an A that has none, or erases A's prominent
one — a TOP identity/sex-reading marker; either direction is drift.
Check: profile + frontal, head level, relaxed, swallowing neutral.
Conf: head extension makes it more visible; swallowing moves it up;
a lean neck shows it more.

**UN-207 — Adam's apple: size / projection (how far it juts).**
What: the forward projection of the prominence. Var: projection is
measurably greater in men on average and correlates with how narrow
the internal laryngeal angle is (BiologyInsights, citing CT studies).
Drift: B changes projection class (subtle → jutting). Check: profile,
compare the throat contour's forwardmost point. Conf: as UN-206.

**UN-208 — Adam's apple: angle / shape (pointed vs rounded vs flat).**
What: whether the prominence comes to a point or a smooth dome.
Var: tied to the laminae angle (see UN-209). Drift: B changes shape
class. Check: profile, magnified. Conf: skin / fat over it rounds it.

**UN-209 — Adam's apple: laminae angle (the number behind the shape).**
What: the internal angle where the two thyroid laminae meet. Var:
[CONFLICT — keep all values, do not average]: CT study 1: ~64° (men)
vs ~93° (women); radiological study 2: ~88° (men) vs ~103° (women);
CT study of 283 people: ~76° (men) vs ~94° (women), men falling from
~92° in boys to ~67° in adult men, steepest change at 14–15 yr;
textbook summary: ~90° (men) vs ~120° (women) (BiologyInsights /
ScienceTechnologyBlog, all via secondary summaries in this round)
[S1 for each — the primary CT papers were not re-read]. The *direction*
(men narrower, women wider, with overlap) is consistent across all
four; the *numbers* are not. Drift: do NOT score B against any of
these numbers — score B against A's visible prominence (UN-206/207).
Check: N/A for photos — this item is a guardrail against inventing a
photo angle from a CT angle.

**UN-210 — Adam's apple: vertical position (high / mid / low on the neck).**
What: where the prominence sits between chin and sternum. Var:
UNMEASURED. Drift: B moves it up/down relative to the chin–sternum
distance. Check: profile, position as % of neck length. Conf: head
pitch and swallowing move it.

**UN-211 — Adam's apple: movement on swallowing / speaking (if video).**
What: the prominence rises on swallowing. Var: per A. Drift: B
freezes it or exaggerates the rise (video only). Check: video frames
only. Conf: stills cannot show it — CANNOT CHECK in stills.

**UN-212 — Throat / larynx area above the Adam's apple (hyoid / upper throat).**
What: the contour between chin and Adam's apple (hyoid bone area).
Var: flat to full. Drift: B changes the upper-throat fullness. Check:
profile. Conf: head pitch; submental fat.

**UN-213 — Throat area below the Adam's apple (toward the sternum).**
What: the contour from the prominence to the sternal notch, including
the tracheal rings / suprasternal notch. Var: UNMEASURED. Drift: B
changes it. Check: profile + frontal. Conf: breathing (inspiration
deepens the notch).

**UN-214 — Suprasternal notch (the dip at the base of the throat).**
What: the visible dip above the sternum. Var: deep in lean necks,
shallow in full necks. Drift: B deepens/shallows it. Check: frontal,
head level. Conf: breathing, shoulder position, clothing collar.

**UN-215 — Neck redness / flushing (front / sides).**
What: diffuse redness on the neck. Var: some people flush on the neck
first (blushing / heat). Drift: B adds/removes neck redness in matched
state. Check: frontal, matched temperature/emotion. Conf: heat,
alcohol, emotion, sunburn.

**UN-216 — Neck tan / sun damage (front vs back, collar line).**
What: tanning, sun spots or a collar tan line on the neck. Var: per
A's sun history; the neck "often shows signs of sun exposure similar
to those seen on the face" (Dr Wod). Drift: B erases A's neck sun
marks or adds them. Check: frontal + back, matched season. Conf:
clothing covers it; season changes it genuinely.

**UN-217 — Neck moles / spots (position map).**
What: pigmented marks on the neck, exact place. Var: per A. Drift:
B adds/erases/moves a mark. Check: frontal + profile, position as %
of neck length/width. Conf: hair / collar hides them.

**UN-218 — Neck hair: fine hair / stubble on the neck (men).**
What: hair on the front/sides of the neck, and shaving state. Var:
see §17 (stubble). Drift: B adds neck hair to a clean-shaven A, or
shaves A's neck stubble. Check: frontal + profile, high-res. Conf:
shaving is a daily variable — record A's shave state and time if known.

**UN-219 — Neck shadow / highlight pattern.**
What: where light catches the neck (under the chin, on the SCM, on
the Adam's apple). Var: follows shape + light. Drift: B moves the
highlight in matched light (implies a different shape). Check:
matched lighting only. Conf: LIGHTING-DEPENDENT.

**UN-220 to UN-225 — RESERVED for neck micro-items on re-read of A**
(e.g. a neck scar, a prominent hyoid, a unilateral SCM bulk, a
visible thyroid gland fullness — note: a visibly enlarged thyroid is
a medical sign, not an identity target to "fix"; copy A as-is).

# 8. JAW MUSCLES / MASSETER — UN-226 to UN-240

**UN-226 — Masseter bulk at rest (jaw angle fullness).**
What: the thick quadrilateral chewing muscle from the zygomatic arch
to the mandibular angle/ramus; its bulk sets lower-face width at rest.
Var: small to large; "lower-face width comes mainly from three layers:
bone, the masseter and fat" (FaceYoga Plus, citing Ferrillo 2025)
[S1]. Drift: B thins A's bulky masseter (slimming drift) or bulks a
slim one, at rest. Check: frontal + 45°, width at the jaw angle vs
bizygomatic width, relaxed (teeth apart). Conf: clenching (see UN-227)
is the main confound — relaxed frames only.

**UN-227 — Masseter bulge on clenching (the clench test).**
What: the muscle rises under the fingers / visibly bulges when teeth
clench. Var: "a soft swelling at the angle of the jaw that grows more
prominent when you clench" (FaceYoga Plus). Drift: B shows a clench
bulge on a relaxed face, or hides A's clench bulge on a clenched frame.
Check: clenched vs relaxed frames separately; the hand test (two
fingers on the jaw angle, clench, feel the rise) is the clinical
check — in photos, compare the jaw-angle outline relaxed vs clenched.
Conf: expression — the whole of this item.

**UN-228 — Masseter bulk, left vs right (asymmetry).**
What: one masseter larger than the other (chewing-side dominance,
unilateral hypertrophy). Var: bilateral hypertrophy in ~60% of
hypertrophy cases, unilateral in the rest (FaceYoga Plus, citing
Ferrillo 2025) [S1]; mild asymmetry is normal even without
hypertrophy. Drift: B symmetrises A's masseters or introduces
asymmetry. Check: frontal, L/R jaw-angle width. Conf: head yaw;
chewing gum / clenching on one side temporarily bulks it.

**UN-229 — Masseter hypertrophy class (normal / bulky / hypertrophic).**
What: whether the muscle is enlarged enough to square the lower face.
Var: hypertrophy is "generally benign, often painless, most commonly
noticed because it creates a wider, more square-shaped lower face"
(UF Dermatology); "most often noticed in the teens and twenties, no
clear sex difference" (FaceYoga Plus) [S1]. Drift: B changes class.
Check: frontal, jaw width / face width + the square-ness of the lower
face. Conf: bone vs muscle vs fat cannot be separated from a photo
alone — score the surface outline, and use the clench test (UN-227)
to separate muscle from bone: muscle rises on clench, bone does not
(Jaw-contouring guide).

**UN-230 — Masseter vs bone vs fat (which layer makes A's jaw wide?).**
What: the decomposition of lower-face width into bone (mandibular
angle), masseter, and subcutaneous fat. Var: "most wide lower faces
combine layers" (Jaw-contouring guide). Drift: B changes the *layer*
while keeping the outline (e.g. bony square → soft muscular square).
Check: clench test + edge sharpness (bone = sharp angle, muscle =
soft bulge, fat = diffuse). Conf: weight changes fat only; clenching
changes muscle only; bone does not change in adults.

**UN-231 — Gonial (jaw-angle) region fullness from masseter.**
What: fullness specifically at the gonion, vs the ramus above it.
Var: UNMEASURED. Drift: B moves fullness up the ramus or down to the
angle. Check: 45°, trace the jaw from ear to chin. Conf: parotid gland
overlaps the posterior third of the masseter and can fake fullness.

**UN-232 — Masseter anterior edge (where it meets the cheek).**
What: the front border of the muscle, near the buccal fat pad.
Var: UNMEASURED. Drift: B moves the edge forward/back. Check: 45°,
relaxed. Conf: smiling (risorius / zygomaticus over it) moves it.

**UN-233 — Masseter change with age / use in A.**
What: whether A's masseter is bigger in later photos (bruxism /
chewing) or smaller (tooth loss / disuse). Var: per A. Drift: B
reverses A's own direction. Check: A's photos across time. Conf:
Botox to the masseter (unknown history) shrinks it for ~3–6 months
(FaceYoga Plus) — do not "correct" A.

**UN-234 — Temporalis bulk (the other jaw muscle, at the temple).**
What: the temporalis at the temple/side of the head, visible on
clenching. Var: see §2 (UN-047). Drift: B changes it independently
of the masseter. Check: 45°, clenched vs relaxed. Conf: as UN-227.

**UN-235 to UN-240 — RESERVED for masseter micro-items on re-read of A**
(e.g. a masseter that bulges paradoxically on one side only, a visible
parotid fullness behind the jaw angle).

# 9. EARLOBES — UN-241 to UN-260

**UN-241 — Earlobe attachment: free / attached / intermediate.**
What: whether the lobule hangs below the point where the ear joins the
cheek (free), blends straight into the cheek with no hanging flap
(attached), or sits in between. Var: a continuum, not two boxes —
"lobes do not sort into two groups. They form a continuous range, with
many in-between shapes" (Bodily Oddities, citing the 2017 GWAS of
74,660 people, 49 DNA regions) [S1]; "most people fall somewhere
along a continuum" (BabyMorph). Drift: B changes attachment class
(A free → B attached, or vice versa) — a TOP identity marker, because
it is stable for life and visible in every profile/45° photo. Check:
profile / 45°, side view: find the lowest point where the ear meets
the cheek; if the lobe hangs below it and can be lifted away, it is
free; if it curves straight into the cheek, it is attached (Bodily
Oddities test). Conf: head position, facial fullness, photographic
angle, and whether the ear is pulled forward all change the apparent
attachment — compare matched angles; earrings pull the lobe down and
fake "free".

**UN-242 — Earlobe attachment, left vs right.**
What: whether the two ears match. Var: often different — one free,
one attached, or different degrees. Drift: B symmetrises A's ears.
Check: both sides, matched angles. Conf: angle — each ear must be
checked in its own profile/45° view, not in a frontal view.

**UN-243 — Earlobe size: length (top of lobe → bottom).**
What: how long the lobe is. Var: "earlobes average about 2 centimeters
long, and elongate slightly with age" (Wikipedia Earlobe, via DejaVu
mirror) [S1]; ear circumference increases ~0.51 mm per year in one
older study (Verywell Health) [S1]. Drift: B lengthens/shortens A's
lobes by a visible step. Check: ratio lobe length / ear length in
profile. Conf: age elongates genuinely; heavy earrings stretch it.

**UN-244 — Earlobe size: width / thickness.**
What: how wide and how thick the lobe is. Var: per A; thickness varies
with fat / connective tissue. Drift: B thins a thick lobe or thickens
a thin one. Check: profile + frontal (thickness reads in 45°).
Conf: earrings and lighting.

**UN-245 — Earlobe shape: arched / tongue-shaped / square / triangular.**
What: the outline of the lobe. Var: shapes listed include arched,
tongue-shaped, square and triangular (Health.com) [S1]. Drift: B
changes shape class. Check: profile, trace the lobe outline. Conf:
earring weight distorts the shape.

**UN-246 — Earlobe bottom edge: rounded / pointed / flat.**
What: the shape of the lowest point. Var: UNMEASURED. Drift: B
changes it. Check: profile. Conf: as UN-245.

**UN-247 — Earlobe crease (diagonal earlobe crease / Frank's sign).**
What: a diagonal crease across the lobe. Var: present in some adults,
commoner with age; in children it is associated with rare syndromes
(Health.com / Verywell Health) — do not diagnose from it. Drift: B
adds/removes A's crease. Check: profile, high-res. Conf: earring
holes and folding fake a crease.

**UN-248 — Earlobe cleft / split / duplication.**
What: a congenital split (cleft lobe, usually unilateral) or a
duplicated lobe. Var: rare [S1]. Drift: B erases A's cleft or adds
one. Check: profile, high-res. Conf: an earring tear looks like a
cleft — check whether the split reaches the edge and whether A has
an earring there.

**UN-249 — Earlobe piercing: holes (count, position), stretching, gauges.**
What: piercing holes, their number and place, and any stretching.
Var: per A. Drift: B adds/removes/moves a piercing hole, or changes
a stretched lobe to unstretched. Check: profile, high-res. Conf: a
hole closed after earring removal leaves a faint mark — record it as
a mark, not a hole, if no earring is in.

**UN-250 — Earlobe colour / redness (vs surrounding skin).**
What: whether the lobe is redder / paler than the cheek. Var: lobes
are rich in blood vessels (Verywell Health). Drift: B recolours the
lobe alone. Check: profile, matched white balance. Conf: cold /
emotion flushes the lobe.

**UN-251 — Earlobe attachment — population numbers [CONFLICT, keep all].**
- "Around 17–18% of people have an attached earlobe" (h-o-m-e.org)
  [S1, low-quality source; also contradicts itself in the same article
  ("attached more common than detached") — do not use].
- "About 40–58% have free earlobes, only 20–50% attached" (Speeli)
  [S1, low-quality source].
- Korean sample (500 men + 500 women, 20s, Daegu): 61.2% attached
  (65.4% women, 57.0% men) by angle scoring — but the share falls to
  41.2% if the right-angled fifth is counted as free (Bodily Oddities,
  citing the Korean study) [S1]. The count depends on where the
  observer draws the line.
- 2017 GWAS (n=74,660): 49 DNA regions linked to attachment; no single
  variant has a large effect; the old "one dominant gene" classroom
  story is wrong (Bodily Oddities) [S1].
Conclusion: there is NO settled population % for attached earlobes.
Do not score B against any % — score B against A's ears.
- Exemplars (category only, listicle sources [S1, listicle]): attached
  — Ryan Gosling, David Duchovny, Heath Ledger, Taylor Swift, Justin
  Timberlake, Angelina Jolie, Gwyneth Paltrow (h-o-m-e.org / Speeli
  lists — the two lists disagree in part, e.g. on Jolie; treat the
  individual attributions as provisional, the category contrast as the
  point). Free — the complement in the same lists. The check is: does
  B's lobe hang like A's, or blend like A's?

**UN-252 to UN-260 — RESERVED for earlobe micro-items on re-read of A**
(e.g. a lobe that is free on one side and attached on the other, a
skin tag on the lobe, a lobe that folds forward).


# 10. NOSTRIL SHAPE IN DETAIL — UN-261 to UN-290

**UN-261 — Nostril outline (basal view): oval / round / triangular / rectangular / keyhole / diamond.**
What: the shape of the nare (opening) seen from below. Var: in
Uzun & Ozdemir (2014, n=115 young Turkish adults, 18–30 yr, PMC9444613),
nostril models I–V per sex: females — I narrow oval 28.81%, II
triangular 28.81%, III round 13.55%, IV long/large 16.94%, V wide oval
11.86%; males — II wide oval 37.50%, IV narrow oval 26.78%, I narrow
oval 21.42%, III round 8.92%, V narrow oval 5.35% (the five models are
defined by the authors, not a universal taxonomy). A separate
low-quality source (restonyc.com) claims oval ~60%, triangular ~25%,
rectangular ~10%, diamond ~3%, keyhole <1% — treat as provisional,
[S1, low-quality], do NOT present as established epidemiology. Drift:
B changes the outline class (A oval → B triangular). Check: basal
(from-below) view; if A has no basal view, score from frontal + 45°
only and mark BASAL CANNOT CHECK. Conf: head pitch changes the
apparent outline — basal view requires the head tilted back; a frontal
nostril outline is a foreshortened version of the basal one.

**UN-262 — Nostril long axis: direction (angle to the facial midline).**
What: the direction each nostril's long axis points. Var: "the nares
are ovoid openings that are angled about 45–60° to the long axis"
(Jung et al. 2013, via Reston) [S1]; the nostril axis direction
correlates with the nose's shape (Uzun & Ozdemir). Drift: B rotates
the axis (A's nostrils point outward-forward → B's point straight
forward). Check: basal view, measure axis vs midline. Conf: head yaw
rotates both axes together — compare the *angle between* the two axes,
which is yaw-resistant, as well as each axis.

**UN-263 — Nostril axis: symmetry (L vs R angle).**
What: whether the two nostrils' axes match. Var: often asymmetric.
Drift: B symmetrises A's axes or introduces asymmetry. Check: basal
view, L/R axis angles. Conf: head yaw.

**UN-264 — Nostril size: length (front-to-back) and width (side-to-side).**
What: the nare's dimensions. Var: UNMEASURED as a standalone norm in
this round; related: alar width al–al 34.9 mm (men) / 30.6 mm (women)
(PMC normotype table) [S1]; "nare length is about 2/3 of the
columellar length" (Jung et al. 2013) [S1]. Drift: B enlarges/shrinks
A's nostrils relative to the nose. Check: ratio nare length / nose
length (n–sn) in basal view; ratio nare width / alar width. Conf:
head pitch; breathing (flaring) enlarges them temporarily.

**UN-265 — Nostril size, left vs right.**
What: whether one nostril is larger. Var: often asymmetric. Drift:
B equalises A's nostrils or introduces size asymmetry. Check: basal
view, L/R area. Conf: head yaw; a cold / congestion on one side
swells one nostril genuinely.

**UN-266 — Nostril rim (alar rim): shape — straight / curved / notched.**
What: the lower edge of the alar rim that bounds the nostril. Var:
UNMEASURED. Drift: B straightens A's curved rim or adds a notch.
Check: frontal + basal. Conf: lighting (shadow under the rim).

**UN-267 — Nostril sill: presence / shape (the floor at the front of the nostril).**
What: the sill — the horizontal floor of the nostril at the base of
the nose, between the columella and the alar base. Var: present and
well-defined vs low / absent. "The sill should be full and the nostril
floor should be continuous" (Reston / Jung). Drift: B erases A's sill
or builds one A does not have. Check: frontal + basal. Conf: head
pitch; smiling raises the sill.

**UN-268 — Nostril sill: height / fullness.**
What: how high / full the sill sits. Var: UNMEASURED. Drift: B
changes sill fullness. Check: frontal, matched expression. Conf:
smiling.

**UN-269 — Alar flare (how far the nostril wings splay outward).**
What: how much the alae flare beyond the alar base. Var: "alar flare
is the outward splaying of the alar rim" (Reston); flare is greater
in some populations and individuals, and increases on smiling /
flaring. Drift: B flares A's nostrils or de-flares flared ones.
Check: frontal, ratio alar width / intercanthal distance ("rule of
fifths" — an *ideal*, not a norm; use only as a ratio check, never as
a target). Conf: smiling / nostril flaring (see UN-270) — relaxed
frames only.

**UN-270 — Nostril flaring on smiling / breathing / exertion.**
What: the nostrils widen when smiling, laughing, exercising, or on
deep inspiration. Var: per A. Drift: B shows flared nostrils on a
relaxed face, or un-flared nostrils on A's laugh. Check: matched
expression. Conf: expression is the whole of this item.

**UN-271 — Columella show (how much of the columella is visible from the front / side).**
What: the strip of columella visible below the alar rim in frontal
view. Var: "columellar show is normally 2–4 mm" in one source
(Jung et al. 2013), "3–5 mm" in another (Reston) [CONFLICT — keep
both]; "the columella:lobule ratio is 2:1" (Jung et al.). Drift: B
increases/decreases A's columella show by a visible step. Check:
frontal + profile, measure the visible strip. Conf: head pitch
(up = more show, down = less); smiling (pulls the columella up);
a hanging columella vs a retracted one are different classes — record
the class, not just the mm.

**UN-272 — Columella shape: straight / curved / hanging / retracted.**
What: whether the columella hangs below the alar rim (hanging),
sits above it (retracted), or is level. Var: UNMEASURED as a norm.
Drift: B changes the class. Check: profile, the columella vs the
alar rim line. Conf: head pitch.

**UN-273 — Columella width (thickness).**
What: how thick the columella is. Var: UNMEASURED. Drift: B thickens/
thins it. Check: frontal + basal. Conf: lighting.

**UN-274 — Nostril base (alar base) position: width vs intercanthal distance.**
What: the width of the nose base relative to the distance between the
inner eye corners. Var: "alar base width ≈ intercanthal distance" is
the rule of fifths — an idealised proportion, not a population norm;
many people are wider or narrower. Drift: B forces A's alar base to
the rule-of-fifths width when A is wider/narrower. Check: frontal,
ratio al–al / en–en. Conf: head yaw; smiling widens it.

**UN-275 — Nostril base insertion: where the alar base meets the cheek.**
What: the point / angle where the nose wing joins the cheek, and
whether it sits high or low. Var: UNMEASURED. Drift: B moves the
insertion up/down. Check: frontal + 45°. Conf: smiling raises it.

**UN-276 — Nostril visibility from the front (how much of the opening shows).**
What: in a straight frontal photo, how much of the nostril openings
is visible. Var: depends on tip rotation (upturned tip = more visible)
and head pitch. Drift: B shows A's nostrils from the front when A
shows none (implies a more upturned tip), or hides them. Check:
frontal, matched pitch. Conf: head pitch is the dominant confound —
match pitch within a few degrees; tip rotation is the anatomical
variable (see sibling eyes-nose file).

**UN-277 — Nostril interior: visibility of the nasal lining / septum edge.**
What: whether the inside of the nose (pink lining, septum edge) is
visible, and its colour. Var: per A and pitch. Drift: B shows lining
A does not show, or hides A's. Check: frontal + basal, matched pitch.
Conf: head pitch; a cold / congestion reddens the lining genuinely.

**UN-278 — Nostril asymmetry of the sill / rim (one side higher).**
What: whether one nostril's sill or rim sits higher. Var: common.
Drift: B levels A's uneven sills. Check: frontal, L/R sill height.
Conf: head roll (tilt) fakes it — level the head first using the
interpupillary line.

**UN-279 — Nostril shape change with smiling (widening / lengthening).**
What: smiling widens and shortens the nostrils. Var: per A. Drift:
B shows a relaxed nostril shape on a smiling face. Check: matched
expression. Conf: expression.

**UN-280 — Basal-view triangle: overall outline (equilateral / wide / narrow).**
What: the basal view of the whole nose base should "resemble an
equilateral triangle" in textbook descriptions (Jung et al. 2013)
[S1] — an ideal, not a norm. Var: wide (flat) vs narrow (pointed)
triangles are both normal. Drift: B changes A's basal triangle
shape class. Check: basal view. Conf: head pitch (the basal view is
defined by the pitch — match it).

**UN-281 to UN-290 — Real-person comparison + reserved.**
- Uzun & Ozdemir angles (n=115, Turkish, 18–30 yr) for reference, not
  as targets: nasofrontal F 133.16° ± 8.88 / M 123.85° ± 13.23; nasal
  tip F 77.91° ± 9.80 / M 82.16° ± 9.98; nasolabial F 98.91° ± 10.01 /
  M 97.91° ± 8.78; alar slope F 80.89° ± 8.33 / M 85.98° ± 8.72.
  Nasal index (al–al × 100 / n–sn): narrow type 78% (female) / 70%
  (male) in that sample. These are *one* young Turkish sample — do not
  apply them to A.
- UN-281–UN-290 RESERVED for nostril micro-items on re-read of A
  (e.g. a nostril that is round on one side and triangular on the
  other, a sill that is present on one side only, a columella that
  deviates to one side).

# 11. TEAR DUCTS (medial canthus / lacrimal apparatus) — UN-291 to UN-305

**UN-291 — Lacrimal caruncle: size (how big the pink mound is).**
What: the small pink mound at the inner corner of each eye. Var:
"the caruncle is a small, pink, globular nodule at the inner canthus"
(StatPearls, Lacrimal Caruncle); it contains sebaceous glands, sweat
glands, hair follicles and accessory lacrimal tissue. Size: NO sourced
mm size in this round — UNMEASURED. Drift: B enlarges/shrinks A's
caruncle by a visible step, or erases it. Check: frontal, high-res,
magnified medial canthus. Conf: resolution — the caruncle is a few
mm; low-res photos cannot show it, so mark CANNOT CHECK if A is
low-res; eye redness / irritation swells it genuinely.

**UN-292 — Lacrimal caruncle: colour (pink / red / pale).**
What: the caruncle's colour. Var: pink normally; redder when irritated
/ inflamed. Drift: B makes A's pink caruncle red, or whites it out.
Check: frontal, matched white balance, high-res. Conf: irritation,
allergy, crying — match state.

**UN-293 — Lacrimal caruncle: shape (round / elongated / irregular).**
What: the caruncle's outline. Var: UNMEASURED. Drift: B changes shape
class. Check: high-res frontal. Conf: resolution.

**UN-294 — Plica semilunaris: visibility (the crescent fold beside the caruncle).**
What: the crescent-shaped fold of conjunctiva lateral to the caruncle
— the vestigial remnant of the third eyelid (nictitating membrane).
Var: visible as a thin pink crescent in most people when the eye
looks outward; invisible in straight gaze in some. Drift: B adds a
prominent plica where A has none, or erases A's. Check: frontal,
eye looking slightly outward (abducted) shows it best; straight-gaze
frames may hide it. Conf: gaze direction is the whole of this item —
match gaze.

**UN-295 — Plica semilunaris: size / prominence.**
What: how large / raised the fold is. Var: UNMEASURED. Drift: B
changes it. Check: as UN-294. Conf: gaze direction; irritation
swells it.

**UN-296 — Upper and lower puncta: visibility.**
What: the tiny openings (puncta) on the upper and lower lid margins
near the inner corner, draining tears into the canaliculi. Var:
"the puncta are normally not visible unless the lower lid is
depressed" (clinical anatomy); in photos they are usually invisible.
Drift: B draws visible puncta / dark dots at the inner corners where
A shows none. Check: high-res frontal. Conf: lid eversion (pulling
the lid down) makes them visible genuinely.

**UN-297 — Medial canthus: angle / shape (sharp / rounded / hooded).**
What: the inner corner's shape — sharp point vs rounded vs covered by
an epicanthal fold (see sibling eyes file). Var: per A. Drift: B
changes the canthus shape. Check: frontal, high-res. Conf: gaze
direction; epicanthal fold (ancestry / age).

**UN-298 — Medial canthus: redness / vessels (the inner-corner pink).**
What: whether the inner corner looks pink/red from vessels. Var:
per A; redder when tired / irritated / crying. Drift: B adds redness
to A's pale inner corner or whites a red one, in matched state.
Check: frontal, matched state. Conf: tiredness, crying, allergy.

**UN-299 — Tear meniscus: the wet line along the lower lid (if visible).**
What: the thin line of tears along the lower lid margin. Var: visible
in high-res close-ups, especially on a glossy eye. Drift: B adds a
thick tear line to a dry eye, or dries A's wet eye, in matched state.
Check: high-res frontal. Conf: resolution; crying / wind / cold
increase it genuinely.

**UN-300 — Tear duct area: moisture / gloss.**
What: whether the inner corner looks wet/glossy or dry. Var: per A
and state. Drift: B changes it in matched state. Check: high-res.
Conf: lighting (a specular highlight on the caruncle is light, not
moisture — check the light direction).

**UN-301 to UN-305 — RESERVED for tear-duct micro-items on re-read of A**
(e.g. a caruncle that is larger on one side, a plica visible in one
eye only, a medial canthus that sits lower on one side).

# 12. UNDER-EYE — UN-306 to UN-335

## 12.1 Bags / fat herniation

**UN-306 — Lower-eyelid bags: presence / absence (bulge vs flat).**
What: a bulge of the lower lid from herniated orbital fat. Var: "the
lower eyelid contains three fat compartments (medial, central,
lateral) that can herniate when the orbital septum weakens"
(aesthetic anatomy); bags appear with age but can be present in
youth (constitutional). Drift: B adds bags to a flat-lidded A, or
erases A's bags (rejuvenation drift — the commonest under-eye
generator change). Check: frontal, relaxed, looking straight ahead,
matched light. Conf: fluid / salt / sleep / allergy worsen puffiness
for a day; looking up makes bags more prominent; looking down hides
them — match gaze.

**UN-307 — Bags: which compartment (medial / central / lateral).**
What: which of the three fat pads bulges. Var: medial alone, central
alone, lateral alone, or all three. Drift: B moves the bulge to a
different compartment. Check: frontal, high-res, trace the bulge.
Conf: lighting (shadow under the bulge defines it).

**UN-308 — Bags: size / projection (how far they bulge).**
What: how far the bag projects forward. Var: UNMEASURED in mm in this
round. Drift: B changes the projection class (flat → slight → marked).
Check: 45° / profile shows projection best; frontal shows the shadow.
Conf: as UN-306.

**UN-309 — Bags: left vs right.**
What: whether the two sides match. Var: often asymmetric. Drift: B
symmetrises A's bags or introduces asymmetry. Check: frontal, L/R.
Conf: head yaw; sleep side (the side slept on can be puffier).

**UN-310 — Bags vs tear trough: bulge vs groove (they are opposite).**
What: a bag is a bulge; a tear trough is a groove below it; they can
coexist (bulge above, groove below) and are often confused. Var: per
A. Drift: B converts A's bag into a trough or vice versa, or fills
the trough while keeping the bag (changing the step). Check: frontal,
trace the contour from lid margin down: bulge then groove, or groove
only, or bulge only. Conf: lighting — a shadow can be either a bulge's
shadow or a groove; read the contour in 45° as well.

**UN-311 — Festoons (malar bags / cheek bags below the trough).**
What: a second, lower bulge on the upper cheek (malar mound / festoon),
separate from the eyelid bag, from fluid / lax skin over the malar
area. Var: present in some people, commoner with age / sun. Drift:
B adds/removes A's festoon. Check: frontal + 45°, below the tear
trough. Conf: smiling pushes the cheek up and can create a temporary
festoon-like bulge — relaxed frames only.

## 12.2 Dark circles

**UN-312 — Dark circles: presence / absence and depth of colour.**
What: darkening under the eyes. Var: "dark circles are multifactorial
— thin skin showing muscle/vessels, pigment, tear-trough shadow, and
fat herniation" (aesthetic dermatology). Drift: B erases A's dark
circles (the commonest under-eye beautification drift) or adds them.
Check: frontal, relaxed, matched light and sleep state. Conf: the
biggest confound in the whole file — tiredness, sleep, illness, and
lighting all change them; compare A across several days and use the
*usual* depth, not the worst or best day.

**UN-313 — Dark circles: cause class (pigment vs vascular vs shadow vs structural).**
What: *why* A is dark — brown pigment (melanin), blue/purple vessels
showing through thin skin, shadow from a tear trough / bag, or a
combination. Var: "pigmentary dark circles are brown; vascular are
blue/purple and change with pressure; structural are shadow that
disappears with direct light" (dermatology guides). Drift: B changes
the cause class (e.g. A's blue vascular circle becomes a brown
pigment circle, or a shadow circle becomes a flat pigment stain).
Check: frontal + 45°, press test is impossible in photos — use colour
(brown vs blue) and whether the darkness moves with the light (shadow)
or stays (pigment/vessel). Conf: white balance changes brown/blue;
lighting creates or erases shadow circles.

**UN-314 — Dark circles: colour (brown / blue / purple / grey).**
What: the hue of the darkening. Var: per A (see UN-313). Drift: B
changes the hue. Check: frontal, matched white balance. Conf: white
balance; foundation / concealer (unknown history) changes it.

**UN-315 — Dark circles: extent (inner corner only / full under-eye / down the cheek).**
What: how far the darkening spreads. Var: inner corner only vs the
whole lower lid vs extending onto the cheek. Drift: B changes the
extent. Check: frontal, trace the boundary. Conf: lighting.

**UN-316 — Dark circles: edge (sharp / diffuse).**
What: whether the dark area has a sharp boundary or fades out. Var:
UNMEASURED. Drift: B changes the edge class. Check: frontal. Conf:
lighting.

**UN-317 — Dark circles: left vs right.**
What: whether the two sides match. Var: often asymmetric. Drift: B
symmetrises them. Check: frontal, L/R. Conf: head yaw; sleep side.

## 12.3 Tear trough, fine lines, skin

**UN-318 — Tear trough: presence / depth (the groove from the inner corner diagonally down).**
What: the groove running from the medial canthus diagonally down-
outward, tethered by the tear-trough / orbitomalar ligament. Var:
"the tear trough is present in all age groups" (aesthetic anatomy);
depth varies from a faint line to a deep groove. Drift: B fills A's
trough (rejuvenation drift) or deepens a faint one. Check: frontal,
relaxed, matched light. Conf: lighting (overhead light deepens it;
frontal flat light erases it); smiling shallows it; looking up
deepens it.

**UN-319 — Tear trough: length (how far it runs).**
What: whether the trough stops near the inner corner or runs to the
mid-cheek. Var: UNMEASURED. Drift: B changes the length class. Check:
frontal, trace it. Conf: as UN-318.

**UN-320 — Tear trough: direction (angle).**
What: the angle of the trough (steep diagonal vs shallow). Var:
UNMEASURED. Drift: B changes the angle. Check: frontal. Conf: as
UN-318.

**UN-321 — Under-eye fine lines: presence / count (at rest).**
What: fine horizontal lines under the lower lid at rest. Var: few in
youth, more with age / sun / smiling. Drift: B smooths A's fine lines
or adds them. Check: high-res frontal, relaxed. Conf: smiling creates
them temporarily — relaxed frames only; resolution erases them.

**UN-322 — Under-eye fine lines: depth (fine vs etched).**
What: whether the lines are faint or etched in. Var: UNMEASURED.
Drift: B changes the depth class. Check: high-res, matched light.
Conf: as UN-321.

**UN-323 — Under-eye skin: thinness / translucency (vessels showing through).**
What: lower-lid skin is "among the thinnest on the body, about 0.5 mm"
(aesthetic anatomy) — vessels and muscle show through, giving a
bluish tint. Drift: B makes A's under-eye skin look thick/opaque or
paper-thin. Check: frontal, colour + vessel visibility. Conf: as
UN-312.

**UN-324 — Under-eye skin: crepey texture / laxity.**
What: whether the under-eye skin looks smooth, crepey (fine crinkled),
or lax (loose). Var: increases with age / sun. Drift: B smooths A's
crepey skin or adds crepiness. Check: high-res, 45°. Conf: smiling
creates temporary crepiness — relaxed frames only.

**UN-325 — Under-eye puffiness (fluid, not fat): morning vs evening.**
What: transient swelling from fluid, distinct from a fat bag (UN-306):
fluid puffiness is diffuse, soft, and changes within a day. Var:
worse in the morning, after salt / alcohol / allergy. Drift: B shows
A's morning puffiness in an evening frame, or vice versa, as a stable
trait. Check: A's photos across the day; use the usual state. Conf:
time of day is the whole of this item.

**UN-326 — Under-eye veins: visible blue veins (lower lid / inner corner).**
What: blue veins visible through the thin lower-lid skin. Var: per A.
Drift: B adds/erases A's under-eye veins. Check: frontal, high-res.
Conf: lighting; head position (looking down engorges them).

**UN-327 — Under-eye redness / irritation.**
What: redness under the eyes (allergy / rubbing / crying). Var: per
A and state. Drift: B adds/removes it in matched state. Check:
frontal, matched state. Conf: allergy, crying, rubbing.

**UN-328 to UN-335 — RESERVED for under-eye micro-items on re-read of A**
(e.g. a single under-eye milium, a vein that is visible on one side
only, a trough that is deep on one side only).

# 13. CROW'S FEET — UN-336 to UN-350

**UN-336 — Crow's feet: presence / absence at rest (static vs dynamic-only).**
What: the fan of lines at the outer corner of the eye (lateral canthus).
Var: dynamic first (visible only on smiling/squinting, mid-20s to
early 30s), then static (visible at rest) as collagen/elastin fall
(aesthetic anatomy). Drift: B shows static crow's feet on an A that
has only dynamic ones, or erases A's static ones (rejuvenation drift).
Check: relaxed frontal + smiling frontal separately — the two states
are different items. Conf: expression is the whole of this item;
squinting / bright light creates them temporarily.

**UN-337 — Crow's feet: count (how many lines in the fan).**
What: the number of distinct lines radiating from the outer canthus.
Var: UNMEASURED as a norm; typically 1–5 in a smiling frame. Drift:
B changes the count by a visible step. Check: smiling frontal,
high-res, count the lines. Conf: resolution; smile intensity (a
bigger smile makes more lines).

**UN-338 — Crow's feet: length (how far the fan extends).**
What: how far from the outer canthus the lines reach (toward the
temple / cheek). Var: UNMEASURED. Drift: B extends A's short fan or
shortens a long one. Check: smiling frontal, measure from the canthus
to the farthest line tip, relative to eye width. Conf: smile intensity.

**UN-339 — Crow's feet: fan pattern (upward / horizontal / downward).**
What: the direction the lines fan — mostly upward toward the temple,
horizontal, or downward onto the cheek. Var: per A. Drift: B changes
the fan direction. Check: smiling frontal, trace each line. Conf:
smile intensity.

**UN-340 — Crow's feet: depth (fine / etched).**
What: whether the lines are fine or deeply etched. Var: UNMEASURED.
Drift: B changes the depth class. Check: smiling + relaxed frontal,
matched light. Conf: lighting (raking light deepens them).

**UN-341 — Crow's feet: upper vs lower (above / below the canthus).**
What: whether the lines sit mainly above the outer canthus (toward
the brow), at the canthus, or below it (onto the cheek). Var: per A.
Drift: B moves the fan up/down. Check: smiling frontal. Conf: smile
intensity.

**UN-342 — Crow's feet: left vs right.**
What: whether the two sides match. Var: often asymmetric (the side
that squints more / the dominant smiling side). Drift: B symmetrises
them. Check: smiling frontal, L/R. Conf: head yaw; one-sided squinting
(bright light from one side).

**UN-343 — Crow's feet: single dominant line vs multiple fine lines.**
What: whether one deep line dominates or several fine lines share the
fan. Var: per A. Drift: B changes the pattern class. Check: smiling
frontal, high-res. Conf: as UN-337.

**UN-344 — Crow's feet vs lower-lid lines (are they continuous?).**
What: whether the crow's feet join the under-eye fine lines (UN-321)
into one continuous fan, or stay separate. Var: per A. Drift: B joins
A's separate lines or separates A's joined ones. Check: smiling
frontal. Conf: smile intensity.

**UN-345 — Crow's feet: skin texture between the lines (smooth / crepey).**
What: the skin between the lines — smooth vs crepey. Var: per A.
Drift: B changes it. Check: high-res smiling frontal. Conf: as
UN-340.

**UN-346 to UN-350 — RESERVED for crow's-feet micro-items on re-read of A.**

# 14. SMILE LINES / NASOLABIAL FOLDS — UN-351 to UN-370

**UN-351 — Nasolabial fold: presence / depth class at rest.**
What: the crease running from the nose ala to the mouth corner. Var:
"the nasolabial fold is present in every face at every age" (aesthetic
anatomy) — depth is the variable, from a faint line to a deep fold.
Drift: B erases A's fold (rejuvenation drift) or deepens a faint one.
Check: frontal, relaxed, matched light. Conf: smiling deepens it
genuinely; do NOT score a fold as "added" if only its depth changed
with a smile — compare relaxed to relaxed.

**UN-352 — Nasolabial fold: depth (shallow / moderate / deep).**
What: how deep the fold is at rest. Var: deepens with age as the
malar fat pad descends/rotates and the maxilla resorbs, and as the
dermal insertions of levator labii superioris, zygomaticus major/
minor and risorius pull (aesthetic anatomy). Drift: B changes the
depth class. Check: frontal + 45°, relaxed. Conf: lighting (raking
light deepens it); smiling; weight (fat loss deepens it, fat gain
shallows it — match weight).

**UN-353 — Nasolabial fold: length (how far it runs).**
What: whether the fold stops at the mouth corner or continues below
it (toward the chin, becoming a marionette line — see sibling chin
file). Var: UNMEASURED. Drift: B extends A's short fold or truncates
a long one. Check: frontal, trace it end to end. Conf: smiling
extends it.

**UN-354 — Nasolabial fold: shape (straight / curved / S-shaped).**
What: the fold's path — straight, gently curved, or S-shaped. Var:
per A. Drift: B changes the shape class. Check: frontal, trace it.
Conf: smiling changes the curve.

**UN-355 — Nasolabial fold: left vs right (asymmetry).**
What: whether the two folds match in depth/length. Var: often
asymmetric (the side that smiles more is deeper). Drift: B
symmetrises A's folds or introduces asymmetry. Check: frontal, L/R.
Conf: head yaw; one-sided smiling.

**UN-356 — Nasolabial fold: depth change on smiling (dynamic range).**
What: how much deeper the fold gets on smiling. Var: per A. Drift:
B shows a relaxed-depth fold on a smiling face, or a smiling-depth
fold on a relaxed face. Check: relaxed vs smiling frames separately.
Conf: expression is the whole of this item.

**UN-357 — Nasolabial fold: the fat bulge above it (malar / cheek fullness).**
What: the fullness of the cheek fat pad sitting above the fold — the
fold is partly the *edge* of that pad. Var: "the fold is formed by
the malar fat pad descending and the dermal muscle insertions"
(aesthetic anatomy). Drift: B changes the bulge while keeping the
fold (or vice versa) — the two are linked; changing one without the
other is drift. Check: frontal + 45°, the cheek contour above the
fold. Conf: weight; smiling pushes the pad up.

**UN-358 — Nasolabial fold: skin above vs below (texture / colour difference).**
What: whether the skin above the fold differs from below (e.g. the
cheek is smoother, the area below is lined). Var: per A. Drift: B
evens them out. Check: frontal, high-res. Conf: lighting.

**UN-359 — Smile lines (dynamic cheek lines on smiling, distinct from the fold).**
What: the shorter lines that appear on the cheek *when smiling*,
separate from the nasolabial fold itself. Var: per A. Drift: B adds
smile lines to a relaxed face, or erases A's smiling lines. Check:
smiling frontal. Conf: expression.

**UN-360 — Nasolabial fold vs marionette line (continuity below the mouth).**
What: whether the fold continues past the mouth corner into a
marionette line. Var: per A; see sibling chin file for marionette
lines. Drift: B joins A's separate fold and marionette line, or
breaks A's continuous line. Check: frontal, trace past the corner.
Conf: smiling.

**UN-361 to UN-370 — RESERVED for nasolabial micro-items on re-read of A**
(e.g. a fold that is deep on one side and absent on the other, a
fold with a double line, a fold that kinks at the ala).

# 15. CHIN CREASE (labiomental / mentolabial fold) — UN-371 to UN-385

*Cross-reference: the sibling chin file (`/tmp/round2b-chin-face.md`)
covers the chin in full (chin shape, cleft, mentalis dimpling,
marionette lines). This section covers only the crease itself — do not
duplicate the sibling file's chin treatment.*

**UN-371 — Chin crease: presence / absence.**
What: the horizontal crease between the lower lip and the chin (the
labiomental / mentolabial fold, deepest point = supramentale, Sm).
Var: present in most adults, depth varies; absent / very shallow in
some. Drift: B adds a crease to a crease-free A, or erases A's crease.
Check: profile + frontal, relaxed, lips closed. Conf: lip posture
(pouting deepens it); mentalis contraction (see UN-376) deepens it
temporarily.

**UN-372 — Chin crease: depth (mm, where measurable).**
What: how deep the crease is. Var: [CONFLICT — keep all]: depth
4 ± 2 mm (Naini 2011, via Plastic Surgery Key) [S1]; men ~6 mm /
women ~4 mm (same source); Qoves summary: typical 2–8 mm, <2 mm
"merged" (chin blends into lip), >8 mm "pinched" (chin looks
separated); "ideal" men 4–8 mm, women 2–6 mm (Qoves) [S1, ideal not
norm]. Drift: B changes the depth class (A shallow → B deep). Check:
profile, measure Sm depth relative to the lip–chin line. Conf: lip
posture; mentalis contraction.

**UN-373 — Chin crease: angle (li–Sm–Pg', the labiomental angle).**
What: the angle at the crease between the lower lip and the chin.
Var: [CONFLICT — keep all]: ~130° in textbook descriptions, men
115–145°, women 120–130° (Naini 2011, via Plastic Surgery Key)
[S1]; Akter 2017 (Bangladeshi young adults): men ~124°, women ~117°
[S1]. Drift: do NOT score B against these numbers — score B against
A's angle class (shallow / moderate / sharp). Check: profile, the
angle at Sm. Conf: lip posture; head pitch.

**UN-374 — Chin crease: position (height on the lower face).**
What: where the crease sits between the lower lip and the menton.
Var: UNMEASURED. Drift: B moves the crease up/down relative to the
lip–chin distance. Check: profile, position as % of lip-to-menton.
Conf: lip posture.

**UN-375 — Chin crease: continuity (full width / partial / double).**
What: whether the crease runs the full width of the chin, is partial,
or is doubled. Var: UNMEASURED. Drift: B changes the continuity class.
Check: frontal + profile. Conf: lighting (a shadow can look like a
second crease).

**UN-376 — Mentalis dimpling (cobblestone / orange-peel chin).**
What: the pebbled / dimpled texture of the chin when the mentalis
muscle contracts (pouting / closing the lips firmly). Var: "mentalis
contraction creates a cobblestone or orange-peel chin" (aesthetic
anatomy). Drift: B shows mentalis dimpling on a relaxed face, or
erases A's dimpling on a pouting frame. Check: matched lip posture —
pouting frames vs relaxed frames separately. Conf: lip posture is the
whole of this item.

**UN-377 — Chin crease: shadow vs line (is it a shadow or an etched line?).**
What: whether the crease reads as a soft shadow or a sharp etched
line. Var: per A. Drift: B changes the class. Check: frontal + profile,
matched light. Conf: lighting (overhead light makes a shadow crease
look etched).

**UN-378 — Chin crease change with expression (pout / smile / speaking).**
What: the crease deepens on pouting / lip-closing and shallows on
smiling. Var: per A. Drift: B shows a pout-depth crease on a relaxed
face. Check: matched expression. Conf: expression.

**UN-379 to UN-385 — RESERVED for chin-crease micro-items on re-read of A**
(e.g. a crease that is deeper on one side, a crease that joins the
marionette line on one side only).

# 16. SKIN OIL / SWEAT SHEEN — UN-386 to UN-405

**UN-386 — Sebum vs sweat: which is making the shine?**
What: two different fluids — sebum (oil from sebaceous glands, waxy,
stays) and sweat (water from eccrine glands, evaporates). Var:
"sebum is a mixture of triglycerides, wax esters, squalene and
cholesterol esters" (dermatology); sweat is mostly water + salt.
Drift: B shows a sweat sheen (beads / wet look) on an A that has only
a sebum glow, or vice versa. Check: high-res — sweat forms beads /
droplets, sebum forms a continuous film. Conf: temperature / exertion
(sweat is a state, sebum is a trait — match the state).

**UN-387 — T-zone map: where the shine sits (forehead / nose / chin vs cheeks).**
What: the distribution of shine across the face. Var: "the T-zone
(forehead, nose, chin) has more sebaceous glands and expresses more
androgen receptor, so output is higher than on the cheeks"
(dermatology). Drift: B moves the shine (A shiny on the nose only →
B shiny all over, or B matte on the nose where A shines). Check:
frontal, map the shiny zones. Conf: lighting (a highlight is not
shine — check whether the bright area follows the light direction or
the T-zone).

**UN-388 — Shine intensity: matte / satin / glossy / wet.**
What: how shiny the skin is, from matte to wet-looking. Var: per A
and state (time since washing, powder, temperature). Drift: B changes
the intensity class in matched state. Check: frontal, matched time /
state. Conf: makeup (powder mattifies, highlighter adds shine);
lighting (a strong key light makes any skin look glossy).

**UN-389 — Specular highlight: position and shape (does it follow the face's shape?).**
What: the bright reflection on oily skin — its position follows the
face's curvature and the light direction. Var: per A. Drift: B puts
the highlight in the wrong place (implies a different face shape) or
paints a highlight where A's skin is matte. Check: frontal, matched
light — the highlight should sit on the highest points (forehead
centre, nose bridge, cheekbone). Conf: LIGHTING-DEPENDENT — the whole
of this item is light + shape; a highlight that does not follow the
light direction is a generator artefact, not a skin trait.

**UN-390 — Sweat beads: presence / size / distribution.**
What: visible droplets of sweat. Var: none at rest in cool conditions;
beads on the forehead / upper lip on exertion / heat. Drift: B adds
sweat beads to a cool, resting A, or erases A's beads on a hot frame.
Check: high-res, matched temperature / exertion. Conf: temperature /
exertion is the whole of this item; a bead on the upper lip is also a
common generator artefact — check whether A has it.

**UN-391 — Sweat vs sebum on the nose (the oiliest site).**
What: the nose is the oiliest site (most sebaceous glands per area).
Var: per A. Drift: B makes A's nose matte while the forehead shines,
or vice versa. Check: frontal, nose vs forehead shine. Conf: as
UN-387.

**UN-392 — Shine on the scalp / hairline (oily hairline).**
What: shine at the hairline / on the forehead near the hair. Var:
per A. Drift: B changes it. Check: frontal. Conf: hair products.

**UN-393 — Shine change over time (within a day).**
What: shine increases through the day as sebum accumulates. Var: per
A. Drift: B shows A's evening shine in a morning frame, or vice
versa, as a stable trait. Check: A's photos across the day. Conf:
time of day; powder / blotting (unknown history).

**UN-394 — Sebum measurement: is there a number?**
What: sebum can be measured with a sebumeter in µg/cm², but NO
absolute norm was returned in this round — UNMEASURED as a number.
Do not invent a µg/cm² threshold for "oily". Score shine by class
(UN-388), not by number. Check: N/A. Conf: N/A.

**UN-395 — Shine vs highlight makeup (is the glow makeup or skin?).**
What: highlighter makeup creates a glow that mimics sebum shine but
sits in specific places (cheekbone top, brow bone, nose tip) and has
a different texture (shimmer particles). Var: per A. Drift: B adds
highlighter glow to a bare-skinned A, or removes A's highlighter.
Check: high-res — shimmer particles vs smooth film. Conf: lighting;
resolution erases shimmer.

**UN-396 — Pores + shine interaction (does shine pool in pores?).**
What: on oily skin, shine can pool in visible pores (see §3 UN-095).
Var: per A. Drift: B changes the pooling. Check: high-res frontal.
Conf: resolution.

**UN-397 to UN-405 — RESERVED for oil/sheen micro-items on re-read of A**
(e.g. a shiny patch that is always on one cheek, a matte patch where
A has a scar, shine that appears only on the nose tip).


# 17. SUN SPOTS / PIGMENTATION — UN-406 to UN-435

## 17.1 The four kinds (do not confuse them)

**UN-406 — Solar lentigo (sun spot / age spot / liver spot): presence / count.**
What: flat, well-defined, tan to dark brown spots on sun-exposed skin
(face, hands, forearms), that persist year-round. Var: "solar lentigines
are found in more than 90% of Fitzpatrick skin types I–III over the
age of 50" in one source [S1]; they increase with cumulative sun.
Drift: B erases A's lentigines (rejuvenation drift) or adds them.
Check: frontal + profile, matched season and light. Conf: season
(they do not fade in winter, unlike freckles — see UN-407); makeup /
foundation covers them.

**UN-407 — Freckles (ephelides): presence / count / distribution.**
What: small, usually <5 mm, light-to-medium brown spots, scattered
over the nose / cheeks / forehead, that appear in childhood (age 5–10),
are genetic (MC1R) + UV-driven, darken in summer and fade in winter
(dermatology). Var: "freckles are usually less than 5 mm" (dermatology
guides) [S1]. Drift: B erases A's freckles or adds freckles A does not
have — a TOP identity marker, because freckles are a fingerprint
(see UN-409). Check: frontal, high-res, matched season (summer vs
winter). Conf: SEASON is the whole of this item — a winter A with
faded freckles is not drift; compare matched-season frames.

**UN-408 — Melasma: presence / pattern (broad blotchy patches).**
What: broad, blotchy, brown / grey-brown patches, usually bilateral
and roughly symmetric, on the cheeks / forehead / upper lip. Var:
"melasma most often affects women in their 20s–40s, driven by sun +
hormones, and can last years" (dermatology) [S1]. Drift: B erases A's
melasma or adds it. Check: frontal, matched season / hormone state.
Conf: season (darkens in summer); pregnancy / hormones change it
genuinely; foundation covers it.

**UN-409 — Post-inflammatory hyperpigmentation (PIH): marks that follow an injury.**
What: dark marks that follow the site of an injury / inflammation
(acne, a cut, a burn, a rash) — the colour follows the injury site.
Var: per A; fades over months, faster in lighter skin, slower in
darker skin. Drift: B erases A's PIH or adds a mark where A had no
injury. Check: frontal, position map. Conf: time (PIH fades genuinely
— compare matched-time frames).

**UN-410 — Freckles vs lentigo vs melasma vs PIH: the differential (which kind is A's mark?).**
What: the four kinds differ in size, edge, colour, site, symmetry and
seasonality — freckles small/scattered/seasonal, lentigo larger/
well-defined/persistent, melasma broad/bilateral/symmetric, PIH
follows an injury. Var: per A. Drift: B changes the *kind* (e.g. A's
scattered freckles become a single large lentigo, or A's bilateral
melasma becomes unilateral). Check: for each mark, record size, edge,
colour, site, symmetry, seasonality. Conf: a single photo cannot
always separate them — if in doubt, record the mark's appearance and
mark the KIND as UNCERTAIN, do not guess.
**Safety note:** a mark that is changing, bleeding, multicoloured,
or new and growing needs a clinician — do not diagnose from a photo,
and do not "fix" it in B.

## 17.2 Per-mark record (the fingerprint)

**UN-411 — Pigmentation map: position of each mark (the fingerprint).**
What: the exact position of every spot / freckle / patch, as % of face
width/height and relative to landmarks (nose, eye, lip). Var: per A.
Drift: B moves a mark, adds a mark, or erases a mark — ANY move/add/
erase of a visible pigmented mark is Category-1 drift. Check: frontal
+ profile, high-res, mark by mark. Conf: resolution (small freckles
disappear in low-res — do not pass a low-res B as "no freckles");
makeup covers them.

**UN-412 — Pigmentation: size of each mark (mm / relative).**
What: the size of each mark. Var: per A. Drift: B enlarges/shrinks a
mark. Check: high-res, size relative to a stable reference (e.g. the
eye width). Conf: resolution; lighting (a shadow can look like a
larger mark).

**UN-413 — Pigmentation: edge (sharp / diffuse / irregular).**
What: whether each mark has a sharp, diffuse or irregular edge. Var:
per A (lentigo = sharp, melasma = diffuse). Drift: B changes the edge
class. Check: high-res. Conf: resolution.

**UN-414 — Pigmentation: colour (light brown / dark brown / grey-brown / black).**
What: the colour of each mark. Var: per A. Drift: B changes the colour
class (A's light brown freckle becomes dark brown). Check: frontal,
matched white balance. Conf: white balance; sun (darkens in summer).

**UN-415 — Pigmentation: symmetry (bilateral vs unilateral).**
What: whether marks are mirrored on both sides. Var: freckles are
often roughly bilateral but not exact; melasma is bilateral; lentigo
and PIH are often unilateral. Drift: B mirrors A's unilateral mark
or un-mirrors a bilateral pattern. Check: frontal, L/R. Conf: head yaw.

**UN-416 — Pigmentation: seasonality (summer darkening / winter fading).**
What: whether A's marks darken in summer and fade in winter (freckles)
or persist (lentigo). Var: per A. Drift: B shows A's summer darkness
in a winter frame, or vice versa, as a stable trait. Check: A's photos
across seasons. Conf: SEASON.

**UN-417 — Pigmentation: density (how many freckles / spots per area).**
What: the count per region (nose, cheek, forehead). Var: per A.
Drift: B changes the density in a region. Check: frontal, count per
region. Conf: resolution; season.

**UN-418 — Pigmentation on the nose (bridge / tip / alae).**
What: marks specifically on the nose. Var: freckles cluster on the
nose. Drift: B changes them. Check: frontal + 45°. Conf: as UN-411.

**UN-419 — Pigmentation on the forehead / temples.**
What: marks on the forehead / temples. Var: lentigo commoner here.
Drift: B changes them. Check: frontal. Conf: hair covers them.

**UN-420 — Pigmentation on the cheeks / jaw.**
What: marks on the cheeks / jaw. Var: melasma commoner here. Drift:
B changes them. Check: frontal + 45°. Conf: as UN-411.

**UN-421 — Pigmentation on the neck / ears (if visible).**
What: marks on the neck / ears. Var: per A. Drift: B changes them.
Check: frontal + profile. Conf: hair / collar covers them.

**UN-422 — Pigmentation: new marks vs old marks (change over time in A).**
What: whether A gains marks over time (sun) or loses them (fading
PIH). Var: per A. Drift: B reverses A's own direction. Check: A's
photos across time. Conf: time.

**UN-423 to UN-435 — RESERVED for pigmentation micro-items on re-read of A**
(e.g. a single lentigo that is the most recognisable mark on A's face,
a freckle cluster that forms a shape, a mark that sits exactly on the
lip border).

# 18. FACIAL HAIR / STUBBLE — UN-436 to UN-465

## 18.1 Stubble stage and length

**UN-436 — Stubble stage: five o'clock shadow / light / medium / heavy / short beard.**
What: the length stage of A's facial hair. Var: [CONFLICT on the
shortest stage — keep both]: five o'clock shadow ~0.2–0.5 mm
(stubbleandstache) vs 0.5–1 mm (shavingschool); light stubble
0.5–1.5 mm / 1–3 days; medium 2–3 mm / 3–7 days; heavy 4–5 mm (or
4–6 mm) / 7–10+ days; short beard 5 mm+ (stubbleandstache /
shavingschool) [S1 for each]. Drift: B changes the stage (A light
stubble → B clean-shaven, or A clean → B heavy stubble). Check:
frontal + 45°, high-res, matched shave state. Conf: SHAVING is a
daily variable — record A's shave state and, if known, the time since
shaving; a morning A and an evening A are different states, not drift.

**UN-437 — Stubble length in mm (where measurable).**
What: the actual hair length. Var: see UN-436; growth ~0.3–0.5 mm/day
(stubbleandstache) [S1]. Drift: B changes the length class. Check:
high-res, compare to a known scale (e.g. the lip width). Conf: as
UN-436; a photo cannot measure 0.2 mm reliably — score by stage
(UN-436), not by a false mm precision.

**UN-438 — Stubble vs clean-shaven: is there visible shadow at all?**
What: whether any shadow is visible. Var: "dark hair on light skin
shows a shadow earliest; blonde/red hair may never show a visible
shadow" (stubble guides) [S1]. Drift: B adds a shadow to a
clean-shaven A whose hair is too light to show, or erases A's shadow.
Check: frontal, high-res. Conf: hair colour vs skin colour (see
UN-444); lighting (raking light shows stubble, flat light hides it).

**UN-439 — Stubble growth rate / time since shaving (if known).**
What: how fast A's hair grows and how long since the last shave. Var:
~0.3–0.5 mm/day (UN-437). Drift: B shows a 7-day stubble on an A
photographed 1 day after shaving (if the shave date is known). Check:
only if the shave date is known — otherwise CANNOT CHECK. Conf: as
UN-436.

## 18.2 Density, direction, colour, patchiness

**UN-440 — Stubble density map: where hair grows (cheeks / jaw / chin / neck / upper lip).**
What: the map of where hair is dense vs sparse. Var: "about 30,000
beard hairs on an average male face" (stubbleandstache) [S1]; density
is highest on the chin / jaw, lower on the cheeks. Drift: B changes
the map (adds cheek hair A does not grow, or erases A's neck hair).
Check: frontal + profile, high-res, region by region. Conf: lighting
(raking light shows hair, flat light hides it); hair colour.

**UN-441 — Stubble density: dense / medium / sparse (per region).**
What: how dense the hair is in each region. Var: per A. Drift: B
changes the density class in a region. Check: high-res, region by
region. Conf: as UN-440.

**UN-442 — Hair direction / grain (which way the hairs point).**
What: the direction each region's hairs grow — down on the cheeks,
up/sideways on the neck, with whorls. Var: "neck hairs often point
up or sideways and form whorls" (stubble guides) [S1]. Drift: B
reverses the grain (e.g. neck hairs pointing down when A's point up).
Check: high-res, 45°, trace the grain. Conf: resolution; hair length
(short stubble shows grain less clearly).

**UN-443 — Hair curl / straightness.**
What: whether the hairs are straight, wavy or curly. Var: per A.
Drift: B changes the curl class. Check: high-res, longer stubble /
beard frames. Conf: length (short stubble looks straight even if the
hair is curly).

**UN-444 — Hair colour vs skin colour (contrast).**
What: the contrast between hair colour and skin — dark hair on light
skin = high contrast shadow; blonde/red on light skin = low contrast.
Var: per A. Drift: B changes the hair colour (darkens blonde stubble
to black, or lightens dark stubble). Check: frontal, matched white
balance. Conf: white balance; lighting.

**UN-445 — Patchiness: where hair does not grow (cheeks / jaw / chin).**
What: patches where hair is thin or absent. Var: "patchiness is
follicle density — the cheeks are the last to fill in" (stubble
guides) [S1]; patchiness is normal in young men and decreases with
age. Drift: B fills A's patches (evening out the beard) or creates
patches A does not have. Check: frontal + 45°, high-res, region by
region. Conf: length (longer hair covers patches); lighting.

**UN-446 — Patchiness: symmetry (L vs R).**
What: whether patches match on both sides. Var: often asymmetric.
Drift: B symmetrises A's patches. Check: frontal, L/R. Conf: head yaw.

**UN-447 — Vellus vs terminal hair (fine peach fuzz vs thick beard hair).**
What: vellus (fine, pale, short) vs terminal (thick, pigmented, long)
hair. Var: women and children have mostly vellus on the face; men
have terminal on the beard area; the boundary (cheek line) is per A.
Drift: B turns A's vellus into terminal hair (adds a visible beard
shadow to a face that has only peach fuzz) or vice versa. Check:
high-res, 45°, raking light. Conf: lighting (raking light shows
vellus as a halo); resolution.

## 18.3 Edges, lines, and the beard (if any)

**UN-448 — Cheek line (where the beard stops on the cheek): height / shape.**
What: the upper edge of the beard on the cheek — high, low, straight,
curved. Var: per A. Drift: B raises/lowers A's cheek line. Check:
frontal + 45°, high-res. Conf: shaving (the line is shaved daily —
record A's shave state).

**UN-449 — Neckline (where the beard stops on the neck): height / shape.**
What: the lower edge of the beard on the neck. Var: per A. Drift: B
raises/lowers A's neckline. Check: frontal + profile. Conf: shaving.

**UN-450 — Moustache: presence / shape / connection to the beard.**
What: the moustache — its shape, whether it connects to the beard
(sideburns / chin), and whether it covers the upper lip. Var: per A.
Drift: B adds/removes a moustache, or changes its shape. Check:
frontal. Conf: shaving / trimming is a daily variable.

**UN-451 — Moustache over the lip: does it cover the upper lip / philtrum?**
What: whether the moustache hangs over the upper lip. Var: per A.
Drift: B changes it. Check: frontal. Conf: trimming.

**UN-452 — Sideburns: presence / length / width.**
What: the sideburns — how long and wide. Var: per A. Drift: B
changes them. Check: frontal + 45°. Conf: haircut (a daily/weekly
variable — record A's haircut state).

**UN-453 — Beard (if A has one): length / shape / outline.**
What: a full beard's length, shape and outline. Var: per A. Drift:
B changes the beard's length / shape class. Check: frontal + profile.
Conf: trimming is a frequent variable — compare matched-trim frames.

**UN-454 — Beard: colour variation (grey / white hairs, patches).**
What: grey / white hairs mixed into the beard, and where. Var: per
A; greying starts at the chin / moustache in many men. Drift: B
removes A's grey hairs (rejuvenation drift) or adds grey. Check:
frontal + 45°, high-res. Conf: lighting; dye (unknown history).

**UN-455 — Beard: texture (coarse / soft, straight / curly).**
What: the beard's texture. Var: per A. Drift: B changes it. Check:
high-res. Conf: length; products (oil / balm).

**UN-456 — Stubble on the upper lip (moustache shadow) vs the chin.**
What: whether the upper-lip shadow matches the chin shadow in density
/ length. Var: per A. Drift: B changes one without the other. Check:
frontal, high-res. Conf: as UN-436.

**UN-457 — Facial hair on women (if present): vellus / terminal, where.**
What: fine vellus on the cheeks / upper lip, or terminal hair if
present. Var: per A; do NOT assume absence — record what A shows.
Drift: B adds terminal hair to a face that has only vellus, or erases
A's terminal hair. Check: high-res, 45°, raking light. Conf:
lighting; resolution.

**UN-458 to UN-465 — RESERVED for facial-hair micro-items on re-read of A**
(e.g. a single dark hair on the cheek, a mole with hair, a soul patch,
a chin-strap line).

# 19. SKIN REDNESS / CAPILLARIES — UN-466 to UN-490

**UN-466 — Diffuse redness: presence / extent (which zones are red).**
What: a general reddening of the skin, by zone (cheeks, nose, chin,
forehead, neck). Var: per A and state (heat, emotion, exertion,
alcohol, sunburn). Drift: B adds redness to a pale A, or whites A's
red cheeks, in matched state. Check: frontal, matched state and white
balance. Conf: STATE is the whole of this item — blushing, heat,
exercise and sunburn are genuine and temporary; compare matched-state
frames.

**UN-467 — Diffuse redness: intensity (faint / moderate / strong).**
What: how red the skin is. Var: per A. Drift: B changes the intensity
class in matched state. Check: frontal, matched state. Conf: as
UN-466; white balance shifts redness.

**UN-468 — Telangiectasia ("broken capillaries"): presence / count / sites.**
What: permanently dilated superficial blood vessels — thin red / pink /
purple / blue lines on the skin. Var: "telangiectasia are permanently
dilated (not ruptured) superficial vessels, most common on the nose,
cheeks and chin" (dermatology); "telangiectasia around the nasal alae
is described as almost universal in adults" (ROSCO 2017, via secondary
source) [S1]. Drift: B erases A's telangiectasia (beautification drift)
or adds lines A does not have. Check: frontal + 45°, high-res,
site by site. Conf: resolution (fine vessels disappear in low-res —
do not pass a low-res B as "no vessels"); foundation covers them.

**UN-469 — Telangiectasia: colour (red / pink / purple / blue).**
What: the colour of the vessels — red = capillary level, blue =
venule level (dermatology). Var: per A. Drift: B changes the colour
class. Check: high-res, matched white balance. Conf: white balance.

**UN-470 — Telangiectasia: pattern (linear / branching / spider / dot).**
What: the shape of the vessels — a straight line, a branching tree,
a spider (central dot with radiating legs), or a dot. Var: per A.
Drift: B changes the pattern class. Check: high-res, magnified.
Conf: resolution.

**UN-471 — Telangiectasia: size (fine / coarse).**
What: how thick the vessels are. Var: UNMEASURED. Drift: B changes
the size class. Check: high-res. Conf: resolution.

**UN-472 — Perinasal vessels (around the nose / alae / nasolabial fold).**
What: the vessels around the nose — the commonest site (UN-468).
Var: per A. Drift: B changes them. Check: frontal + 45°, high-res.
Conf: a cold / congestion reddens the nose genuinely.

**UN-473 — Cheek vessels (malar / cheek).**
What: vessels on the cheeks. Var: per A. Drift: B changes them.
Check: frontal, high-res. Conf: as UN-468.

**UN-474 — Chin / forehead vessels.**
What: vessels on the chin / forehead. Var: per A. Drift: B changes
them. Check: frontal, high-res. Conf: as UN-468.

**UN-475 — Blanching: does the redness fade on pressure? (photo proxy)**
What: telangiectasia and diffuse redness blanch (fade) on pressure;
petechiae / purpura (bleeding under the skin) do not. Var: in photos,
blanching cannot be tested directly — the proxy is: does the redness
follow a vessel's shape (telangiectasia) or a blotch (diffuse)? Drift:
B turns A's vessel-shaped redness into a diffuse blotch or vice versa.
Check: high-res, shape of the red area. Conf: this is a proxy, not a
test — mark UNCERTAIN if the shape is ambiguous.

**UN-476 — Rosacea pattern: central-face redness + papules / pustules (if present).**
What: the rosacea pattern — persistent central-face redness (cheeks,
nose, chin, forehead), sometimes with small bumps / pimples. Var: per
A. Drift: B erases A's rosacea pattern or adds it. Check: frontal,
matched state. Conf: flushing is episodic — compare matched-state
frames; do NOT diagnose rosacea from a photo, record the pattern only.

**UN-477 — Flushing: episodic redness (blushing / heat / alcohol).**
What: temporary flushing — a wave of redness that comes and goes. Var:
per A (some people flush easily, some never). Drift: B shows A's
flushing in a calm frame, or erases A's flush on a flushing frame.
Check: matched state. Conf: STATE.

**UN-478 — Redness vs tan: is the colour red or brown?**
What: whether the skin's colour shift is red (blood) or brown
(melanin / tan). Var: per A. Drift: B turns A's redness into a tan
or vice versa. Check: frontal, matched white balance. Conf: white
balance; season (tan is seasonal, redness is state-dependent).

**UN-479 — Redness around the eyes / eyelids.**
What: redness on the eyelids / around the eyes (allergy / rubbing /
crying). Var: per A and state. Drift: B changes it in matched state.
Check: frontal, matched state. Conf: allergy, crying, rubbing.

**UN-480 — Redness on the lips / lip border.**
What: redness of the lips / the vermilion border. Var: per A. Drift:
B changes it. Check: frontal. Conf: lipstick; chapping.

**UN-481 to UN-490 — RESERVED for redness micro-items on re-read of A**
(e.g. a single spider naevus, a red patch that is always on one cheek,
a vessel that crosses the nose bridge).

# 20. CROSS-CUTTING: AGE / SEX / ANCESTRY / WEIGHT — UN-491 to UN-505

**UN-491 — Age: describe A's apparent age, do not impose one.**
What: the apparent age read from A (skin, fat, bone, hair, teeth).
Var: apparent age is a *reading* of A, not a target. Drift: B makes
A look younger (smoothing, filling, whitening — the rejuvenation
drift family, UN-306/312/351/371/406/454) or older (adding lines,
grey, spots). Check: compare B's apparent age to A's, not to a
population age. Conf: lighting, makeup, sleep, season — all shift
apparent age by years; compare matched-state frames.

**UN-492 — Age: which age markers does A actually show?**
What: the specific markers (lines, spots, bags, grey, tooth wear,
neck bands, earlobe length) that A shows. Var: per A. Drift: B drops
one of A's markers while keeping the rest (partial rejuvenation).
Check: the marker list from §§1–19, item by item. Conf: as UN-491.

**UN-493 — Sex: describe A's sex-linked traits, do not impose them.**
What: sex-linked traits (Adam's apple, brow, jaw, stubble, neck
thickness) as A shows them. Var: per A — "some women have a visible
Adam's apple, some men barely show one" (UN-206); overlap is normal.
Drift: B masculinises a feminine A or feminises a masculine A (e.g.
adding an Adam's apple, removing stubble, softening the jaw). Check:
the sex-linked items (§§1, 7, 8, 18), item by item. Conf: makeup,
hair, clothing, lighting — none of these change the anatomy.

**UN-494 — Ancestry: describe A's ancestry-linked traits, do not impose them.**
What: ancestry-linked traits (epicanthal fold, nose shape, nostril
shape, lip fullness, pigmentation, hair) as A shows them. Var: per A
— every trait varies within every population; no trait belongs to one
population. Drift: B changes A's ancestry-linked traits toward a
different population's average (e.g. narrowing A's nostrils, changing
A's lip fullness). Check: the ancestry-linked items (§§10, 11, 17),
item by item. Conf: do NOT use population norms (e.g. the Uzun &
Ozdemir Turkish sample, UN-281) as targets for A.

**UN-495 — Weight: describe A's weight-linked traits, do not impose them.**
What: weight-linked traits (cheek fullness, submental fullness, neck
thickness, nasolabial depth) as A shows them. Var: per A. Drift: B
slims A's face (thinner cheeks, sharper jaw, less submental fullness)
or fattens it, while the body stays — a face-only weight change is
drift. Check: the weight-linked items (§§3, 7, 14), item by item.
Conf: head pitch (flexion fakes submental fullness); lighting (shadow
fakes thinness).

**UN-496 — Weight change in A over time (is A gaining / losing?).**
What: whether A's own photos show a weight direction. Var: per A.
Drift: B reverses A's own direction. Check: A's photos across time.
Conf: as UN-495.

**UN-497 — Sun history: describe A's sun-linked traits, do not impose them.**
What: sun-linked traits (lentigines, freckles, wrinkles, neck sun
damage) as A shows them. Var: per A. Drift: B erases A's sun history
or adds sun damage A does not have. Check: §§1, 12, 17. Conf: season;
makeup.

**UN-498 — Smoking / lifestyle markers (if visible in A).**
What: markers sometimes linked to smoking (perioral lines, skin
texture) — record only what A shows, do not infer a habit from them.
Var: per A. Drift: B adds/removes them. Check: §§1, 3. Conf: do NOT
diagnose a habit from a photo.

**UN-499 — Medical markers (if visible in A): copy, do not "fix".**
What: any visible medical sign (a scar, a palsy, a thyroid fullness,
a birthmark, a lesion). Var: per A. Drift: B "fixes" A's medical
marker (the beautification drift family). Check: the relevant section.
Conf: a changing / bleeding / multicoloured mark needs a clinician —
do not diagnose, do not fix, copy A as-is.

**UN-500 to UN-505 — RESERVED for cross-cutting micro-items on re-read of A.**

# 21. CATEGORY-1 / CATEGORY-2 PASS–FAIL SUMMARY AND IDENTITY FINGERPRINT — UN-506 to UN-520

**UN-506 — Category-1 drift (identity-breaking): any one fails the pair.**
Category-1 = a change that breaks "same person" recognition. Any ONE
of these in B is a fail, regardless of how good the rest is:
- a pigmented mark added / erased / moved (UN-411, §17);
- earlobe attachment class changed (UN-241);
- Adam's apple added / erased (UN-206);
- nostril outline class changed (UN-261);
- philtrum length class changed (UN-111);
- tooth alignment straightened / gap closed (UN-144);
- a scar / cleft / split / crease added or erased (UN-248, §15, §1);
- sex-linked or ancestry-linked trait changed toward a different
  population/sex average (UN-493, UN-494);
- a whole feature's presence flipped (bags, folds, stubble, telangiectasia
  — UN-306, UN-351, UN-436, UN-468) when A clearly shows it or clearly
  does not.

**UN-507 — Category-2 drift (identity-weakening): a few slight ones may pass.**
Category-2 = a change that weakens likeness without breaking identity:
a slight depth change (a fold a little deeper/shallower), a slight
colour shift (teeth a shade whiter, redness a little less), a slight
size change (a bag a little smaller, a nostril a little narrower), a
slight symmetry change. Operational working definition (UNMEASURED —
no published threshold exists): no Category-1 drift, at most a small
number of slight Category-2 drifts, and no category/direction change
in any item. If in doubt, count it as Category-1.

**UN-508 — The identity fingerprint: the few items that most often break identity.**
The items that carry the most identity information, in order of
practical weight in this round's comparisons:
1. Pigmentation map (§17) — the freckle/spot fingerprint; unique to A.
2. Earlobe attachment + shape (§9) — stable for life, visible in
   profile/45°.
3. Nostril outline + axis (§10) — visible in every frontal/basal frame.
4. Philtrum length + shape (§4) — sets the upper-lip balance.
5. Tooth alignment + midline + single dark/chipped tooth (§5) — the
   smile fingerprint.
6. Adam's apple presence (§7) — a sex-reading marker.
7. Nasolabial fold depth + asymmetry (§14) — the age/expression marker.
8. Under-eye bags + tear trough (§12) — the tiredness/age marker.
9. Stubble map + patchiness (§18) — the male face's texture fingerprint.
10. Telangiectasia map (§19) — the vessel fingerprint.
Check these ten FIRST in any A→B pass; if any one has drifted, the
pair has already failed, and the remaining items are a diagnostic
list, not a rescue.

**UN-509 — The pass procedure (in order).**
1. Collect A's frames: frontal relaxed, frontal smiling, 45° L/R,
   profile L/R, basal if available, matched-season and matched-state
   frames for pigmentation / redness / stubble.
2. Build A's record: for each UN item, record A's class/value and
   whether it is CANNOT CHECK in this set.
3. Check the fingerprint ten (UN-508) first.
4. Check Category-1 items (§§1–19) one by one.
5. Count Category-2 drifts; apply UN-507.
6. Re-check every drift against the confounders (lighting, angle, age,
   expression, season, state) — a drift that disappears when the
   confounder is matched is not drift, it is a confound.
7. Verdict: PASS (no Category-1, Category-2 within UN-507) or FAIL
   (any Category-1, or Category-2 beyond UN-507), with the item numbers
   listed.

**UN-510 — What "95%" means here (and what it does not).**
There is NO published mm/degree formula that converts "95% identical"
into a per-item threshold — recorded as UNMEASURED for the threshold
itself (see §0.1). 95% is therefore used here as an operational
standard: the face in B must be recognised as the same person by a
viewer who knows A, with no Category-1 drift and only slight
Category-2 drift (UN-506/507). Do not claim a numeric similarity
score (e.g. an ArcFace cosine) unless a specific model and threshold
are named — the sibling realism file records ArcFace thresholds in
conflict (0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85, no settled
threshold).

**UN-511 to UN-520 — RESERVED for summary micro-items on re-read of A**
(e.g. a per-A fingerprint sheet: the 5–10 items that are most
distinctive for *this* A, to be filled in when A is known).

# 22. SOURCES CONSULTED IN THIS ROUND

*URLs verbatim from search/open results on 2026-12-02. Do not guess or
reconstruct URLs. [S1] = single source in this round. Prices/stock are
as crawled on 2026-12-02, not live.*

## 22.1 Pages VERIFIED by opening (text fetch, browser.open) in this round

- Centre for Surgery — High Cheekbones vs Low Cheekbones:
  https://www.centreforsurgery.com/high-cheekbones-vs-low-cheekbones-causes-treatments/
- Anjaliesa — Louboutin Very Privé size guide:
  https://anjaliesa.com/blog/louboutin-very-prive-size-guide/
- Selfridges — Christian Louboutin New Very Privé 120:
  https://www.selfridges.com/GB/en/product/christian-louboutin-new-very-prive-120-patent-leather-courts_684-10145-1150600BK01/
- Farfetch — Christian Louboutin pre-owned 120mm Very Privé pumps:
  https://www.farfetch.com/shopping/women/christian-louboutin-pre-owned-120mm-very-prive-pumps-item-30327146.aspx
- PMC — Uzun & Ozdemir 2014, nostril morphometry (n=115):
  https://pmc.ncbi.nlm.nih.gov/articles/PMC9444613/

## 22.2 Search-only sources (snippet / summary only, not opened)

- Facezumi — philtrum archetypes (short: Jennie, Miranda Kerr, Rooney
  Mara, Winona Ryder; long/full: Angelina Jolie, Monica Bellucci,
  Sophia Loren; long/slender: Cate Blanchett, Tilda Swinton) [S1, listicle]
- LooksMeter — chin:philtrum median 2.01, middle half 1.73–2.27 (n=1,404) [S1]
- VeraSmile — smile line (Tjan 1984: low ~20%, average ~69%, high ~11%);
  rest tooth display 3.4 mm women / 1.9 mm men (Vig & Brundo 1978) [S1]
- Pocket Dentistry — upper incisor ~1 cm long, 0.75–0.80 cm wide;
  laterals slightly shorter than centrals/canines; incisal line convex [S1]
- Slideshare — gummy-smile summary: central incisor 10.19 mm (M) /
  9.39 mm (F); gummy thresholds >2 mm / >3 mm / >3–4 mm [CONFLICT] [S1]
- St Pauls Dental — height:width ratio ~75–80%; minor irregularities
  "extremely common" [S1]
- TruCare Dental — "whiter is not always better… close to ivory white" [S1]
- Inspired Dental Wellness — healthy tongue pink, thin whitish coating,
  fissured/geographic tongue common variations [S1]
- StatPearls (via Dr Wod) — neck epidermis+dermis ~0.25 mm vs cheek
  >1 mm; platysma sheet; relaxed skin tension lines horizontal [S1]
- Explore Plastic Surgery — neck gender guide (men larger circumference,
  more prominent muscle; women less prominent contours); Adam's apple
  visible in some women, absent in some men [S1]
- BiologyInsights / ScienceTechnologyBlog — Adam's apple laminae angles
  [CONFLICT: 64°/93°, 88°/103°, 76°/94° (n=283), 90°/120°] [S1 each]
- FaceYoga Plus (citing Ferrillo 2025) — masseter: bilateral hypertrophy
  ~60%; lower-face width = bone + masseter + fat; clench test [S1]
- UF Dermatology — masseter hypertrophy benign, squares the lower face [S1]
- Bodily Oddities (citing 2017 GWAS n=74,660, 49 DNA regions) — earlobe
  attachment is a continuum, not one-gene Mendelian [S1]
- h-o-m-e.org / Speeli — attached earlobe rates [CONFLICT: 17–18% vs
  20–50% vs 61% Korean sample] [S1, low-quality]
- Health.com — earlobe shapes (arched, tongue-shaped, square, triangular);
  average lobe ~2 cm [S1]
- Verywell Health — ear circumference +0.51 mm/year (older study) [S1]
- Jung et al. 2013 (via Reston) — nares ovoid, 45–60° to long axis;
  nare length ~2/3 columella; columella:lobule 2:1; columellar show
  2–4 mm [CONFLICT: 3–5 mm, Reston] [S1]
- restonyc.com — nostril outline prevalence (oval ~60%, triangular ~25%,
  rectangular ~10%, diamond ~3%, keyhole <1%) [S1, low-quality, provisional]
- StatPearls — lacrimal caruncle (pink globular nodule, sebaceous glands,
  hair follicles) [S1]
- ROSCO 2017 (via secondary source) — telangiectasia around nasal alae
  "almost universal in adults" [S1]
- stubbleandstache / shavingschool — stubble stages [CONFLICT on 0.2–0.5 mm
  vs 0.5–1 mm for five o'clock shadow]; growth 0.3–0.5 mm/day; ~30,000
  beard hairs [S1 each]
- Naini 2011 (via Plastic Surgery Key) — chin crease depth 4 ± 2 mm,
  men ~6 mm / women ~4 mm; labiomental angle ~130°, men 115–145°,
  women 120–130° [S1]
- Qoves — chin crease typical 2–8 mm, <2 mm merged, >8 mm pinched;
  ideal men 4–8 mm, women 2–6 mm [S1, ideal not norm]
- Akter 2017 (Bangladeshi young adults) — labiomental angle men ~124°,
  women ~117° [S1]
- Centre for Surgery — dimples in ~30% of faces; split zygomaticus major [S1]
- MadameNoire — dimples in 20–30% of population [S1, listicle]
- Gierloff et al. 2012 — deep medial cheek fat shrinks with age,
  superficial fat can enlarge/descend [S1]
- Stuzin et al. 1990 — buccal fat pad ~9–10 ml per side, ~9 g [S1]
- Hasibuan et al. 2024 — philtrum length Indonesian adults 20–35 yr:
  men 15.85 ± 2.67 mm, women 13.86 ± 2.32 mm [S1]
- Chong et al. 2020 — philtrum length Chinese women: 13.75 ± 1.82 mm
  (20s) to 16.74 ± 1.66 mm (50s) [S1]
- Jokar et al. 2025 — philtrum length Persian women: 16.20 ± 2.05 mm
  (20s) to 18.10 ± 1.95 mm (40–50s) [S1]
- 2026 study of 99 European adults — parallel philtrum shape most common,
  55.7% [S1]

## 22.3 Site walk (previous-round lists, re-applied in this round)

- References folder: `~/workspace/custom-skills/realistic-stiletto-heels/references/`
  — 41 `.md` files; mirrored at `~/workspace/heel-learning-repo/references/`.
- Inventory (counted by script on 2026-12-02): 1,728 URL mentions,
  1,266 unique URLs, 703 unique domains. Sorted unique-URL list:
  `/tmp/round2b-unamed-face-urls.txt`.
- Named lists: `100-learning-sites.md` = 100 URLs;
  `worldwide-alt-sites-batch.md` = 292 URL mentions, ≈203 numbered sites.
- Honest method note (§0.2, repeated here): all 1,266 URLs were NOT
  opened individually in one turn. The inventory, the stratified opens
  (§22.1), the full re-read of the worldwide batch, and the targeted
  searches (§22.2) are the auditable substitute. The lists are
  overwhelmingly high-heel / shoe commerce (brand shops, department
  stores, resale, forums, social, video, Chinese shopping), plus
  shoemaking, biomechanics and fetish sources — they are NOT
  face-anatomy sources. Their face-relevant yield is: (a) model/wearer
  photographs of real people, different faces, comparable one by one
  for categories; (b) a small number of anatomy/medical pages; (c)
  nothing on most product pages, whose fetched text is price/size/
  material only.
- Failed in this round: `https://www.reddit.com/r/HighHeels/` —
  `browser.open` returned upstream 429 (rate limit) after 3 attempts on
  2026-12-02. NOT retried, per the developer instruction received after
  that failure. Outcome unknown; do NOT cite it as read. Instagram /
  TikTok / Facebook / YouTube pages in the lists are login- / video-
  walled in text fetch in practice (previous rounds record the same);
  their photo content was NOT viewed in this round.

## 22.4 Sibling files read back in this round

- `/tmp/round2-eyes-nose.md` (98 KB), `/tmp/round2-skin-body.md` (87 KB),
  `/tmp/round2b-brows-ears.md` (43 KB), `/tmp/round2b-chin-face.md` (39 KB),
  `/tmp/round2b-mouth.md` (34 KB) — all dated 2026-12-02.
- `~/workspace/custom-skills/realistic-stiletto-heels/references/face-and-foot-realism.md`
  (99 KB, 1,462 lines) — face ≥95% rule, F1–F15 checks, ArcFace
  threshold conflict (0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85).

## 22.5 Open gaps / unmeasured items (carried forward)

- No published mm/degree formula for "95% identical" — UNMEASURED.
- No per-item mm drift threshold for most items — UNMEASURED.
- Philtrum depth in mm, temple hollowness in mm, caruncle size in mm,
  tongue size in mm, sebum µg/cm² norm, nostril size norm, tear-trough
  depth in mm, crow's-feet count norm — all UNMEASURED in this round.
- Population % for attached earlobes — CONFLICT, no settled number.
- Adam's apple laminae angles — CONFLICT across four sources.
- Philtrum length "average" — CONFLICT across populations.
- Gummy-smile threshold — CONFLICT (2 / 3 / 3–4 mm).
- Stubble shortest stage — CONFLICT (0.2–0.5 mm vs 0.5–1 mm).
- Chin-crease depth and labiomental angle — CONFLICT.
- Columellar show — CONFLICT (2–4 mm vs 3–5 mm).
- Nostril outline prevalence (restonyc.com) — single low-quality source,
  provisional only.
- The draft's reserved items (UN-127–135, UN-161–170, UN-183–185,
  UN-220–225, UN-235–240, UN-252–260, UN-281–290, UN-301–305,
  UN-328–335, UN-346–350, UN-361–370, UN-379–385, UN-397–405,
  UN-423–435, UN-458–465, UN-481–490, UN-500–505, UN-511–520) are
  intentionally left for filling on re-read of a specific A.

---
*End of draft. File complete: §§0–22, UN-001 to UN-520.*
