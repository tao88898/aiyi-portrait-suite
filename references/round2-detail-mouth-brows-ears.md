# Round 2 — Face identity detail: mouth / lips, eyebrows, ears, chin / jaw, moles / freckles / scars, hairline, asymmetry

**Date:** 2026-12-02
**Status:** DRAFT — theory only. No image generation. No pornographic media downloaded.
**File:** `/tmp/round2-mouth-brows-ears.md` (draft only — NOT in the skill folder)
**Assigned feature:** preserving a specific person's face from reference A to output B, item by item.
**Parent framework:** `~/workspace/custom-skills/realistic-stiletto-heels/references/face-and-foot-realism.md` §0–§1.6 — the ≥95% identity rule, F1–F15 checklist, A-vs-B (never B-vs-B), never flip A or B. This file deepens F3 (eyebrows), F5 (lips/mouth), F6 (chin & jawline), F7 (ears), F8 (moles/freckles/marks), F9 (asymmetry), F11 (hairline & hairstyle). It does NOT replace that file's F1 (face outline), F2 (eyes), F4 (nose), F10 (skin tone/texture), F12–F15.

## How to read this file

- **A** = the original reference photo(s) of the person. **B** = any generated output. Every B is measured against the original A, every time.
- **What it is / Normal variation for the same person / What counts as drift / How to check A vs B** — every item below follows this four-part form, as assigned.
- **Numbers are ratios or sourced ranges, never invented absolutes.** Absolute millimetres vary by population, sex, age, face size and photo scale. Where a number is given, its source, sample and limit are stated in the same line. Where no number exists, the file says so.
- **`[SINGLE-SOURCE]`** = found in only one source in this pass; provisional, never a template rule.
- **`[CONFLICT]`** = sources disagree; both readings are kept, not merged, not averaged.
- **Celebrity names are comparison anchors, not measurements.** They show that two real people can differ on one axis while matching on others. No celebrity's measurements are stated, because no source in this pass measured them. Side (left/right) is stated only where at least two independent sources in this pass agreed; where they disagreed, the file says so and the name must NOT be used as a side exemplar.
- **"Real people, compared one by one"** in this round means: (a) the site walk in §0, and (b) the paired real-person contrasts in §9. No new photos were downloaded, no faces were measured from images by eye and turned into numbers.

---

## §0. Method — the previous-round walk, repeated for this feature

### §0.1 What the previous rounds actually were

The previous rounds were a heel-learning programme, not a face programme. Their method, repeated here, was: browser search + browser text fetch only (`browser.search` / `browser.open`), no live browser, no logins, no accounts, no purchases, no image generation in theory rounds, one site at a time, VERIFIED = page opened and read, search-snippet-only flagged as such, prices/stock dated to the crawl, conflicts kept as conflicts, unfindable numbers closed as unfindable rather than invented. Sources for that method statement: `worldwide-alt-sites-batch.md` header; `learning-log.md` ("100-site sweep", "50-round run, rounds 3–50").

### §0.2 The site audit for this round

All reference files under `~/workspace/custom-skills/realistic-stiletto-heels/references/` were inventoried by script on 2026-12-02:

- **1,266 unique URLs, 703 unique domains** across all learning files (1,728 URL mentions). Full deduped list saved at `/tmp/round2-url-audit.txt`.
- Crude classification by domain/URL keyword: ~19 anatomy/medical URLs (PMC/PubMed/Nature/ScienceDirect/Springer/Wiley), ~113 shoe-shopping URLs, ~96 forum/social/video URLs, ~878 other (mostly brand/retailer/product pages). The "face-relevant" keyword count (~160) is inflated — it counts any URL containing "face" (e.g. facebook.com) and the face-consistency guides.
- **Honest limit, stated plainly:** 1,266 URLs cannot literally be opened one by one inside one subagent turn, and most of them cannot help this feature at all. They are shoe product pages. The walk was therefore done as: (1) audit + classify all of them; (2) open the face-relevant core first; (3) sample the shoe sites to test what real faces they actually show; (4) supplement the gaps with targeted anatomy searches and real-person exemplar searches, exactly as the previous rounds supplemented a thin site with a targeted search. Any report claiming every one of the 1,266 was opened this round would be false.

### §0.3 Pages opened and read this round (VERIFIED, text fetch, 2026-12-02)

| Page | What it contributed | What it did NOT contribute |
|---|---|---|
| https://imastudio.com/blog/ai-character-face-consistency | Anchor discipline; fixed identity block; still-approval table (eye spacing, nose, jaw, hairline); one variable at a time; never reuse B as reference | No per-item mouth/brow/ear numbers |
| https://www.timtis.com/blog/how-to-keep-ai-character-consistent/ | Character DNA fixed vs flexible columns; distinctive features (freckles, moles, scars, dimples) belong in the fixed column; hair/age/build are identity anchors, not decoration; "a two-millimetre shift in eye spacing or a slightly rounder chin" reads as a different person | No per-item measurements |
| https://thefaceanalysis.com/lip-shape | The four lip axes (§2); full/thin cut-offs; bow-depth and corner-angle numbers; lip-shape names are labels on combinations, not nine alternatives | Sample is the site's own 102 research faces; preference studies are narrow (see §2) |
| https://jcasonline.com/the-science-and-art-of-eyebrow-transplantation-by-follicular-unit-extraction/ | Brow head/body/tail lengths; average length/width by sex; arch position; male vs female brow | "Ideal brow" is a surgical ideal, not a description of any real person; arch position is called "the most controversial point" in the source itself |
| https://pmc.ncbi.nlm.nih.gov/articles/PMC5550315/ (Ali et al., protruding ear, 2017) | Ear height/width, protrusion limits, helix–mastoid distances, ear position vs brow/nose, conchoscaphal angle | Surgical framing; "prominent" is a deformity label in this source, not an identity label |
| https://www.nordstrom.com/s/lady-z-peep-toe-pump-women/8416079 | Lady Z 120 mm, runs small half size up, $1,345, 1 ratings-only review | Product-only text. No face, no model description, no usable face reference. Customer-photos section empty in text fetch |
| https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit-a911 | First-person fit test; opening as load-bearing edge; foot slide changes which toes show | No face. Author's own foot only; heel ~2.5 in, below the 120 mm floor — mechanics only |

### §0.4 Pages NOT re-verified this round (rate limit — do not retry as the same request)

Three `browser.open` calls in this round returned upstream 429 (rate limit) after 3 attempts each: the Christian Louboutin official New Very Prive page, Anjaliesa's Very Prive size guide, and Avantelle's 120 mm walking guide. Per the rate-limit notice they were not retried. Their content in this file is taken **only** from the previous round's VERIFIED notes in `worldwide-alt-sites-batch.md` (§1 items 5, 15; §6 item 72) and is flagged as second-hand this round. Nothing in this file depends on them alone.

### §0.5 What the shoe-site walk actually found about faces

This is a finding, not a failure to look: **the 100-site list and the 203-site batch are shoe sites. Their pages are product packshots, on-foot shoe crops, and fit text. Faces are cropped out, turned away, blurred, or absent.** That is consistent with the project's own learning log: the final master image was "a tight feet only crop from the waist down, so the face cannot be checked" and the appraisal image still had "face cropped at the top of the frame". Consequences for this feature:

1. Do not cite a shoe retailer as a face reference. It has no face to cite.
2. The usable face sources in the previous rounds are the small set already in `face-and-foot-realism.md` §1 (IMAStudio, Timtis, Pict, Charmloop, Kahma/ArcFace sources) plus the anatomy/medical sources found by targeted search in this round and the previous round's foot-biomechanics sources.
3. Real-person comparison for faces therefore had to come from targeted searches for named, photographed people (§9) and from anatomy sources — not from re-opening shoe shops. That is a change of source class, recorded here rather than hidden.
4. Login-walled / JS-heavy / video-only sites in the lists (Instagram, TikTok, Facebook, FetLife, OnlyFans-adjacent, YouTube, Douyin, Weibo, Xiaohongshu) were not logged into and no media was downloaded. Their text-fetchable content is, for this feature, nil or snippet-only. This matches the previous rounds' own verdict on adult/video sites: "Adult video sites are NOT usable as measurement sources — only text-verified shoe/fit/wear counts" (`worldwide-alt-sites-batch.md` §V29).

### §0.6 Anatomy searches run for this round (first pass + this pass)

First pass (theory grounding, before the site-walk instruction): lip anatomy / Cupid's bow / mouth width; eyebrow anatomy; ear anatomy / earlobe / helix; chin / jawline / cleft; facial asymmetry; moles vs freckles; hairline / widow's peak; gonial angle; teeth visibility / gummy smile; eyebrows in face recognition; prominent-ear protrusion; philtrum / Cupid's bow peaks. This pass (real-person comparison): famous moles by side; widow's-peak celebrities; cleft-chin celebrities; freckled celebrities; thick-brow celebrities; prominent-ear celebrities; full/thin-lip celebrities; square-jaw celebrities. All searches are listed in §12 with verbatim URLs.

---

## §1. General principles — what "same person" means before any single item

### 1.1 Identity is a pattern of small differences, not a list of beauties
A text description ("long brown hair, brown eyes, oval face") describes a category, not a person (IMAStudio). Timtis: the model "fills every gap you didn't specify a little differently on each run, and there are hundreds of gaps", and human perception is "brutally sensitive to faces… a two-millimetre shift in eye spacing or a slightly rounder chin" reads as a different person. That sensitivity is why this file is item-by-item: each item below is one gap the model would otherwise fill at random.

### 1.2 Normal variation for the SAME person (do not mistake for drift)
The following change the *photo* of A without changing A, and must not be "corrected" in B:

- **Expression:** smiling lifts/spreads cheeks, changes lower-face outline; jaw clench, lip pose, brow lift all move landmarks (`face-and-foot-realism.md` §1.4). A neutral A vs a smiling B is a different test, not a failed identity test. Lock neutral, mouth-closed, relaxed brow for the identity check.
- **Camera distance / perspective:** close selfie enlarges nose/central features; ~18% increase in selected midface dimensions at 8 in, ~12% at 12 in; ~1.5 m portrait essentially no meaningful difference (cited in `face-and-foot-realism.md` §1.4). Do not compare a close-selfie A against a distant full-body B.
- **Camera height / angle:** slightly above eye level (10–15° down) makes eyes larger, face narrower, jaw more defined; below eye level emphasises chin/nostrils. Head turn changes projected widths of forehead/cheekbones/jaw.
- **Lighting:** harsh overhead light deepens shadows under brow/nose/chin and can make one cheek look sunken; side light emphasises contours/asymmetry; soft diffused front light evens tone. Lock soft, slightly-above-and-front light.
- **Age / makeup / hairstyle:** ArcFace is trained to be invariant to these, but generators are not — they leak them into identity (`face-and-foot-realism.md` §1.4). Fix hairstyle, makeup (natural/minimal) and apparent age verbatim; verify by eye, not by any embedding score.
- **Resolution / face size:** a small face in frame under-samples micro-geometry; upscalers/restorers smooth micro-texture and subtly alter landmark geometry. Face must be fully in frame and large enough to judge (≥~10% of frame height per `face-and-foot-realism.md` §0.1; below that = "cannot verify", not a pass).
- **Mirror flip:** a mirror reverses left/right; a mole, parting or raised eyebrow appears to switch sides. Never flip A or B. See §6.5 and §8 for why this is the single most common false "drift".
- **Day-to-day soft tissue:** sleep, hydration, chewing side, minor swelling, lip dryness, brow grooming regrowth. These move soft-tissue items (lips, brows, jaw soft tissue) slightly between two real photos of the same person taken days apart. Bone-anchored items (ear cartilage shape, chin bone, hairline, mole position) do not move. §10 gives the practical rule: bone/cartilage/mark items are strict; soft-tissue items are checked as a *pattern* (which lip is fuller, which corner sits lower), not to the millimetre.

### 1.3 What counts as drift, in one sentence per item class
Drift = B changes a *stable, person-specific* value that is stable across real photos of A, in a direction that makes B look like a different (usually more average / more symmetrical / more "beautified") person. Symmetrising, slimming, enlarging eyes, narrowing the nose, plumping lips, erasing a mole, moving a mole to the other side, straightening a widow's peak, or pinning protruding ears are all drift even if B is prettier. "Prettier" is not a pass criterion; §0 of the parent file outranks everything.

### 1.4 How to check anything in this file (general protocol; item protocols in §10)
1. Put A and B side by side, same scale, unflipped, same implied camera distance/angle/lighting as far as possible.
2. Check the item at rest (neutral expression) first; check it smiling only as a second, separate test.
3. Describe the item in words *before* judging ("A: lower lip clearly fuller; left corner 1–2 mm lower; bow shallow, peaks rounded") — if you cannot describe A, you cannot check B.
4. Use ratios inside the face (lip height ÷ mouth width; brow length ÷ eye width; ear height ÷ face length), not absolute millimetres on screen, because screen scale is arbitrary.
5. One fail on F1–F8 = reject B (parent file §0.1). A fail on F9–F15 = note and re-test with that variable isolated.

---

## §2. Mouth / lips (parent checklist F5)

Landmarks to name before checking anything (from Looksmaxpedia / PMC lip anatomy, corroborated by thefaceanalysis.com): **vermilion** = the coloured part; **stomion** = midpoint where the two lips meet; **labial superius** = highest central point of the upper vermilion, in the hollow of the Cupid's bow; **labial inferius** = lowest central point of the lower vermilion; **cheilions / commissures** = mouth corners; **crista philtri** = the two peaks of the Cupid's bow; **subnasal** = base of nose where it meets the upper lip; **philtrum** = groove from subnasal to bow, framed by philtral columns.

### 2.1 Lip thickness — upper vs lower (separately, never "lips" as one number)
- **What it is:** visible height of each vermilion at the midline. Upper = labial superius → stomion. Lower = stomion → labial inferius. Total = superius → inferius.
- **Normal variation for the same person:** lips look thicker when relaxed/open slightly, thinner when pressed together, smiling, dehydrated, or in cold; upper-lip vermilion shows less with age (upper lip lengthens, shows less red vermilion, border loses definition — thefaceanalysis.com, citing a study of 182 people + MRI). Lipstick/liner can add apparent thickness; check A and B with the same makeup level.
- **What counts as drift:** B swaps which lip is fuller; B makes both lips fuller (the "beautified" drift); B thins a full lip to average. The single most common lip drift is adding volume to both lips at once.
- **How to check:** measure each lip's midline height as a share of mouth width in A and in B. Compare the *ratio* upper:lower, not the absolute heights.
- **Grounded numbers (do not use as targets — use as orientation):**
  - thefaceanalysis.com (own 102-face sample, `[SINGLE-SOURCE]` for the cut-offs): total lip height ÷ mouth width ≥ ~0.42 reads as full; ≤ ~0.28 reads as thin; median ~0.34. Fullness is independent of bow definition and corner angle — a full pair can have a flat bow and downturned corners.
  - Upper:lower reference on that test ~1:1.6 (a proportion convention borrowed from golden-ratio writing, explicitly "not a measurement of anyone"). Popenko et al. 2017: 1:2 was rated most attractive and 2:1 least — but only in digitally altered photos of 20 white women aged 18–25, rated by several hundred raters. Penna et al. 2015 (176 real photos): no single ratio; a taller upper lip relative to nose-to-mouth distance was rated attractive in both sexes. **[CONFLICT]** — 1:1.6, 1:2 and "no single ratio" are three different kinds of number (convention / preference in a narrow sample / real-photo finding). Do not pick one as A's target; record A's own ratio.
  - Looksmaxpedia (300 young Caucasian male models, `[SINGLE-SOURCE]`): upper vermilion mean 5.9 mm, lower 11.15 mm, ratio ~1:1.89, total 17.05 mm for a mouth ~51 mm wide, total/width ~0.33. Male-model sample only; do not apply to women.
  - PMC lip table (Black vs White, female/male — population differences are large and real): total lip height Black female 25.0 mm (SD 4.1), Black male 26.3 mm, White female 14.6 mm, White male 14.4 mm; mouth width Black female 53.7 mm, White female 51.2 mm, White male 59.0 mm. Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC9439251/table/pone.0274127.t005/ . Lesson: absolute millimetres without population/sex/face-size context are meaningless. Use A's own ratio.
  - Korean photogrammetry (2,229 young people 18–33, KoreaMed): upper vermilion male 0.74 cm / female 0.70 cm; lower vermilion male 1.08 cm / female 1.02 cm. Same lesson.

### 2.2 Mouth width
- **What it is:** distance between the two cheilions (corners), at rest, lips naturally joined without tightening (Looksmaxpedia).
- **Normal variation:** mouth widens when smiling/laughing, narrows when lips are pressed/pursed; a wide-angle close photo exaggerates width. Check at rest only for the identity value.
- **What counts as drift:** B narrows a wide mouth or widens a narrow mouth toward the face average. Width is a separate axis from fullness — "a wide mouth with average lip height reads as thin, and a narrow mouth with the same height reads as full — the height did not change" (thefaceanalysis.com). The most common chart error is confusing the two; the most common generation error is the same confusion.
- **How to check:** mouth width ÷ face length (thefaceanalysis median ~0.3 in its sample, `[SINGLE-SOURCE]`), or mouth width against the inner edges of the irises / nose width in the same photo. In A, note whether the corners sit inside, level with, or outside the inner iris edges; check the same in B. In the Korean female sample above, mouth width 46.9 ± 3.6 mm, nose (bialar) width 37.8 ± 2.6 mm — mouth wider than nose is normal; the *amount* wider is the person-specific part.

### 2.3 Lip shape (outline, not a single label)
- **What it is:** the combined outline from the four axes — fullness, upper:lower ratio, Cupid's bow depth, corner angle. Named shapes (full, thin, wide, round, heart-shaped, bow-shaped, downturned, top-heavy, bottom-heavy) are labels applied to combinations; one mouth can match several at once (thefaceanalysis.com).
- **Normal variation:** shape reads differently smiling vs at rest; lip liner redraws the border. Check the *unlined, at-rest* outline.
- **What counts as drift:** B replaces A's combination with a generic one — e.g. A is thin + defined bow (bow-shaped) and B is full + flat bow; A is bottom-heavy and B is 1:1 balanced. Record A as four values, not one word: e.g. "fullness mid, lower clearly fuller, bow shallow, corners level".
- **How to check:** trace the vermilion border in A and in B. Note: (a) does the upper border have two peaks or one gentle curve; (b) does the lower border curve evenly or flatten in the middle; (c) do the corners taper to a point or stay rounded; (d) is the outline symmetric left–right (see §2.5, §8).

### 2.4 Cupid's bow
- **What it is:** the double curve along the top edge of the upper lip — two peaks (crista philtri) with a dip between them. "Everyone has one; what varies is how sharply defined it is" (thefaceanalysis.com).
- **Normal variation:** definition is independent of volume — a thin lip can have a sharply defined bow (ibid.). Bow flattens with age as the vermilion border loses definition. Lipstick can sharpen or erase it; check unlined A.
- **What counts as drift:** B flattens a defined bow into a single curve, or invents a sharp bow on a person whose bow is soft/flat. This is a high-visibility drift because the bow anchors the whole upper-lip outline and the philtrum columns run into its peaks.
- **How to check:** bow depth ÷ mouth width. thefaceanalysis.com (102 faces, `[SINGLE-SOURCE]`): defined bow ≥ ~0.035, median ~0.030; only 4 of 102 faces met the "defined" cut-off. Also note peak spacing: the two peaks sit about a quarter to a little over a third of nose width apart, about a fifth of mouth width (Archive of Fine Arts drawing-measurement guide — drawn heads, not people; use as a *check direction*, not a target). Note peak shape: pointed vs rounded/flat-topped — where you put the point changes the spacing, so record shape as well as spacing.
- **Philtrum (belongs here, not as a separate face part):** groove + two columns from subnasal to bow. Length subnasal → labial superius. Commonly cited aesthetic ranges ~10–15 mm women, ~12–18 mm men (Vivid Clinic guide, `[SINGLE-SOURCE]` for the range as stated); Korean young-adult means: philtrum height male 1.6 cm / female 1.47 cm, Cupid's bow height male 0.88 cm / female 0.83 cm; Korean female sample (1998): philtral length 15.2 ± 2.0 mm. In the 300-male-model sample, philtrum 15.82 mm vs upper vermilion 5.9 mm, ratio ~2.68 (`[SINGLE-SOURCE]`). What matters for identity: philtrum length relative to upper-lip height and to nose-to-mouth distance in A — a long philtrum visually lowers the mouth into the lower third; a short one raises it. Drift = B shortens a long philtrum or lengthens a short one toward average. Check: does the distance nose-base → bow look the same *relative to* nose-base → chin in A and B.

### 2.5 Mouth corners (commissures) — position, angle, symmetry
- **What it is:** where the upper and lower lips meet at each side; height relative to the centre line (stomion) = corner angle; left vs right height = corner asymmetry.
- **Normal variation:** corners drop with age; they lift when smiling (zygomaticus major pulls them up/out); one corner commonly sits slightly higher at rest and lifts more in a smile. A resting droop is an angle, not a mood (thefaceanalysis.com).
- **What counts as drift:** B levels corners that sit below the centre line in A (erasing a downturned mouth), or drops level corners, or symmetrises a one-sided corner difference. Also: B moves the corners inward/outward, changing mouth width (see §2.2) — corner position and width are the same measurement seen two ways.
- **How to check:** hold a straight horizontal edge across the centre of the mouth in A: are the corners above, level with, or below it, and by how much on each side separately. thefaceanalysis.com (102 faces, `[SINGLE-SOURCE]`): downturned = corner angle < −6.5°, median −3°; 19% of its sample met downturned. Record left and right separately — the test's own corner angle averages both corners, so "one corner higher than the other reads as a single middle value" (ibid.); the A-vs-B check must NOT average them. See §8.

### 2.6 Teeth visibility (smile / speech / at rest)
- **What it is:** how much upper tooth, lower tooth and gum show (a) at rest with lips parted, (b) in a natural smile, (c) in a full smile. Determined by maxilla position, upper-lip length/mobility, tooth size/position and gum tissue — not by the lips alone.
- **Normal variation for the same person:** huge, by expression. At rest many people show no teeth; a natural smile shows upper teeth; a full smile may show gum. With age, upper-tooth visibility falls and lower-tooth visibility rises (loss of muscle tone — Dental Hypotheses review). The identity check must therefore compare *the same expression*: rest-to-rest, smile-to-smile. A smiling B against a neutral A proves nothing about teeth.
- **What counts as drift:** B shows teeth where A shows none in the same expression (or vice versa); B shows gum where A shows teeth only; B gives A a different tooth *pattern* — e.g. a wide even upper-tooth band vs only the two central incisors; B straightens/whitens/evenises teeth that are uneven, gapped, chipped or crowded in A. Teeth are as person-specific as a mole: "chipped teeth" are listed alongside freckles/scars as individual characteristics in the facial-marks literature (Jain & Park 2009, §6).
- **How to check:** in the same expression, note: (1) upper teeth visible — none / central incisors only / incisors + canines / full arch; (2) lower teeth visible — yes/no; (3) gum visible — none / thin line / band; (4) midline — does the gap between the two central upper incisors sit on the face midline, and does it shift in a smile; (5) tooth colour/shape irregularities visible in A — record them, do not "fix" them.
- **Grounded numbers (expression-specific, not identity targets):** gummy smile = continuous gingival band ≥ 3 mm on natural smile/speech (Dental Hypotheses, citing the literature — `[SINGLE-SOURCE]` for the 3 mm line as a definition; other sources say "no single measurement defines a gummy smile for everyone"). A healthy continuous gingival display of ~3 mm during natural smile is described as desirable for women; for men, only anterior teeth display, without a continuous band of gingiva (same review). High smile line: maxilla lower, revealing 4–8 mm or more of upper teeth on full smile; low smile line: 2–4 mm or less (CDHP summary — `[SINGLE-SOURCE]`, clinic site, not a primary study). Use these only to *describe* A's smile line (high / average / low), never to judge it.
- **Lip–teeth interaction:** thicker lips hide more upper teeth on smiling; thinner lips expose more (CDHP). So a lip-thickness drift (§2.1) and a teeth-visibility drift usually travel together — if B plumps the lips, check the teeth too.

### 2.7 Lip colour, border, and surface (often missed)
- **What it is:** vermilion colour (pink/red/brown by skin tone and blood flow), vermilion border crispness ("white roll"), surface lines, dryness, and the small central fullness of the upper lip (tubercle) just above where the lips meet.
- **Normal variation:** colour deepens with blood flow, cold, makeup; border softens with age; lips chap and peel. Check A and B at the same makeup level.
- **What counts as drift:** B evens lip colour into a uniform "lipstick" pink/red where A has a darker border / paler centre / two-tone lips; B erases the tubercle (flattening the upper lip's centre) or invents a pout; B sharpens a soft border into a lined edge. The tubercle is a depth trait a front photo does not measure (thefaceanalysis.com) — in a three-quarter/profile B it becomes checkable; do not invent it from a front A.
- **How to check:** side by side, at the same scale: is the border a crisp line or a soft blend in A? Is the colour even or darker at the border / centre? Is there a visible central pad on the upper lip?

### 2.8 Real-person lip contrasts (see §9 for the full table)
Full + defined bow: Angelina Jolie (heart-shaped pout, prominent Cupid's bow, full rounded lower lip). Full + 1:1: Scarlett Johansson / Lori Harvey (per Tribune guide). Heavy lower (1:2): Lana Condor, Sofia Vergara, Rihanna, Adriana Lima. Heavy upper (2:1): Rosie Huntington-Whiteley. Thin/subtle: Emma Watson (thin, "neither too thin nor too full" in one source — `[CONFLICT]` between sources calling her thin vs average; record the disagreement, do not resolve it), Kate Middleton (thinner side). Wide: Julia Roberts, Rosario Dawson. Downturned: Brigitte Bardot, Simone Ashley, Aubrey Plaza. The point of the list is not the names — it is that *each axis varies independently*: Jolie is full AND bow-defined; Watson is thin AND bow-soft; a generator that couples "full" with "defined bow" automatically will drift both types of person.

---

## §3. Eyebrows (parent checklist F3)

**Why brows matter most:** Sadr et al. 2003 (Perception 32:285–293): removing eyebrows from familiar faces disrupted recognition more than removing eyes. Zhang et al. 2024 (Front. Comput. Neurosci. 18:1209082, DCNN blocking): eyebrows were the most critical feature for face recognition, followed by eyes, mouth, nose, in that order; the presence of eyebrows mattered more than their fine detail, and unlike other features the network could not compensate for missing brow information. Practical consequence: a brow drift is the highest-cost drift in this file. Check brows first, not last.

### 3.1 Thickness (and density)
- **What it is:** vertical width of the brow hair mass, and how dense/sparse the hairs are. Thickest medially (head/body), tapering to the tail.
- **Normal variation:** brows thin with age (tail first), change with grooming/plucking, makeup (pencil/powder/gel), lighting (dark hair reads thicker in hard light), and hair growth cycle. A and B must be compared at the same grooming/makeup level; a freshly groomed A vs an ungroomed B is not a drift finding.
- **What counts as drift:** B thins a thick brow toward average, thickens a sparse brow, or evens out a brow that is thick medially and sparse at the tail. Also: B fills in a sparse patch / gap in A (a scar gap, see §6) — that is erasing a mark, not grooming.
- **How to check:** compare brow width against eye/face scale in A and B at three points: head, mid-body, tail. JCAS anatomy (Gupta et al.): maximum brow width 1.5 cm men / 1.3 cm women; average length 5.5 cm men / 5.0 cm women (`[SINGLE-SOURCE]` for those exact figures; they describe an "idealised" sample, not a population norm). Do not use 1.5/1.3 cm as a target — use the *pattern* (head widest, tail narrowest, medial denser than lateral in women; uniform thickness throughout in men — JCAS).
- **Real-person contrast:** thick/bushy — Brooke Shields (the 1980s reference for the look, "caterpillar" brows), Cara Delevingne (2010s power brow, thick and bushy, deliberately contrasting with honey-blonde hair), Lily Collins, Sofia Vergara; thin — Marlene Dietrich (1930s pencil-thin, reportedly shaved and redrawn), Kate Moss (1990s barely-there). Same face, different decades, different brows — which is exactly why A's *own* brow thickness must be recorded, not the decade's.

### 3.2 Length (mediolateral extent) and spacing (inter-brow distance)
- **What it is:** where each brow starts (head) and ends (tail) horizontally; the gap between the two heads.
- **Normal variation:** head position shifts with expression (brows draw together when frowning) and with grooming. Check at rest, relaxed brow.
- **What counts as drift:** B starts the brows closer together (reads angry/tense) or farther apart (reads wide-nosed, incomplete) than A; B shortens a long tail or extends a short tail past the eye corner.
- **How to check (landmarks, JCAS + Hall et al. 2009 periorbital terminology):** medial end should start on the same vertical plane as the lateral extent of the ala (nose wing) and the inner canthus — but it shifts with intercanthal distance: begin medial to the medial canthus when eyes are wide-set, lateral to it when close-set. Lateral end should end on an oblique line from the most lateral point of the ala through the lateral canthus. Brow mapping (makeup): start = vertical from nose side; arch = line nostril → pupil centre; tail = line nostril → outer eye corner. These are *mapping conventions*, not anatomy laws — use them to describe where A's brows start/end relative to A's own nose/eyes, then check B against the same landmarks in B. Record: "A left head starts level with inner canthus; tail ends just past outer canthus" — not "brows should start at X".
- **Spacing check:** inter-brow gap vs one eye width. Wide-set heads vs close-set heads change the whole upper-face reading; generators commonly pull heads toward the "one eye width apart" average.

### 3.3 Arch — height, shape, and peak position
- **What it is:** the highest point (apex) of the brow's top edge, and whether the brow is flat, softly curved, or sharply angled.
- **Normal variation:** arch rises with brow lift (surprise) and falls when relaxed; makeup can draw a higher arch. Check at rest.
- **What counts as drift:** B moves the peak medially (reads surprised — JCAS: "even medial placement of peak creates 'surprised' appearance"), or laterally, or raises/lowers it, or turns a flat brow arched / an arched brow flat. Arch is the most expression-loaded brow item; a small move changes the whole face's mood.
- **How to check:** locate the apex in A as a fraction along the brow (e.g. "apex at ~2/3 from head, just inside the lateral canthus") and compare in B. JCAS: apex "should lie on a vertical line directly above the lateral limbus" in the older consensus, but "recent consensus is to keep the arch more lateral than the lateral limbus and may be just medial to the lateral canthus" — **[CONFLICT / explicitly "the most controversial point" in the source]**. Do not enforce either position; record A's.
- **Shape vocabulary (record, don't judge):** flat/straight, soft curve, angled/peaked, rounded arch, S-shaped. Female brow in JCAS: arch peaking in the lateral third, medial denser/thicker than lateral; male brow: heavier/thicker, little or no arch, uniform thickness, lateral brow more prominent, brow overlying the orbital rim (female brow a few mm above the rim).

### 3.4 Brow sections — head, body, tail (check separately)
- **What it is (JCAS):** Head = innermost 0.5–0.7 cm, hairs pointing up, smaller calibre, lighter colour. Body = central ~2.5 cm, most dense and wide; hairs point up/laterally medially, herringbone convergence from the medial limbus. Tail = outer ~2 cm, less dense, smaller calibre, becomes less pronounced with age.
- **Normal variation:** head hairs are naturally lighter/sparser; tail thins with age. Makeup often darkens the tail more than the head.
- **What counts as drift:** B makes the head as dark/dense as the body (a drawn-on look); B drops the tail (reads sad — JCAS: "inferior placement of lateral edge can create a sad expression"); B raises the head (reads surprised); B gives both brows identical head/body/tail when A has, e.g., a sparse tail on one side only.
- **How to check:** three-point check per brow (head/body/tail density + direction). Hair direction matters: head hairs point up, body herringbones, tail points laterally — a generator that draws all brow hairs in one direction has drifted even if the outline matches.

### 3.5 Colour (and relation to hair colour)
- **What it is:** brow hair colour vs scalp hair colour vs skin tone. Brows are often darker than scalp hair, or lighter at the head.
- **Normal variation:** sun lightening, dye, makeup, greying (brows grey later/slower than scalp in many people — no sourced number in this pass; do not state one).
- **What counts as drift:** B matches brow colour to scalp hair colour when A has darker/lighter brows (the Cara Delevingne case: dark power brows against honey-blonde hair is the identity point); B evens the two brows' colours when A has one lighter brow.
- **How to check:** compare brow darkness to scalp hair and to skin in A and B under the same lighting. Do not check colour from a black-and-white A.

### 3.6 Brow asymmetry (see also §8)
- **What it is:** one brow higher, thicker, longer, more arched, or differently shaped than the other — in A, at rest.
- **Normal variation:** "nearly every face has some degree of asymmetry: one brow sits higher, one eye opens wider, or one side has a stronger arch" (brow-mapping guide, Cursa). Brow-mapping sources explicitly warn against over-correcting: "symmetry doesn't mean identical brows".
- **What counts as drift:** B symmetrises A's brows — equal height, equal arch, equal thickness. This is the most common brow drift and the most damaging to recognition, because brows are the top recognition cue (§3, head).
- **How to check:** per-brow record (left head height, right head height; left apex, right apex; left tail, right tail) relative to the eye line in the same photo. If A has a higher left brow, B must have a higher left brow — same side, same amount, same brow. Never mirror the asymmetry.

---

## §4. Ears (parent checklist F7)

Ears are the most neglected identity item in generation: they are often hidden by hair, small in frame, or "corrected" into a generic ear. That neglect is itself the risk — when an ear *is* visible in A (hair up, three-quarter/profile, ear detail shot), its shape is highly person-specific. Forensic ear studies treat ear morphology as individualistic: "the shape of the ear and the important structures such as the tragus, helix, earlobe, and Darwin's tubercle show a variety of structures and individuality" (Springer, north-Indian population study); auricle shape/size/orientation are "as unique as a fingerprint" in the multi-country auricle study (Nature Sci. Rep. 2026, 1,351 auricle photos, 676 volunteers) — that phrasing is the authors', not a measured uniqueness rate; do not quote it as a statistic.

### 4.1 Size — height, width, and proportion
- **What it is:** auricle (pinna) height (top of helix to bottom of lobule) and width.
- **Normal variation for the same person:** ears grow through life (length and width increase with age; males larger than females on average — Nature Sci. Rep. auricle study). Perspective: an ear nearer the camera in a three-quarter shot reads larger. Check size *relative to the same head* (ear height vs face length / nose length), not in screen millimetres.
- **What counts as drift:** B shrinks a large ear or enlarges a small ear toward average; B changes the height:width proportion (tall-narrow vs short-wide).
- **How to check:** ear height ÷ face length; ear width ÷ ear height. Grounded orientation (Ali et al. PMC5550315, corroborated by Plastic Surgery Key): average adult ear height ~6 cm, width ~55% of height; range height 5.5–6.5 cm, width 3.0–4.5 cm (30–60% of height). `[CONFLICT]` on the top of the range: Semin. Plast. Surg. gives 5.5–7.5 cm height, width ~55%. Do not use any of these as A's target; use them to know what "large" and "small" mean in words. Earlobe alone: older research average 1.88 cm high × 1.96 cm wide, males typically larger (Health.com summary — `[SINGLE-SOURCE]`, old study).

### 4.2 Protrusion — how far the ear stands out from the head
- **What it is:** helix-to-mastoid distance and auriculocephalic angle (angle between ear plane and mastoid/scalp). Determined mainly by antihelical fold (underdeveloped fold → ear flops forward) and conchal depth (deep concha pushes the rim out) — Ali et al.
- **Normal variation:** protrusion is largely stable in an adult; it reads differently front vs three-quarter vs profile. In a front photo, a protruding ear shows more of the inner ear (concha/antihelix) and a wider ear silhouette; a flat ear nearly disappears behind the head edge. Check protrusion in the *same view* in A and B.
- **What counts as drift:** B pins a protruding ear flat ("correcting" it) or sticks out a flat ear. This is a "beautifying" drift with high identity cost when the ear is visible.
- **How to check:** front view — how much of the ear's inner surface is visible, and how wide the ear reads against the head. Profile/three-quarter — the gap between helix and scalp. Grounded orientation: auricle normally projects ≤ 2 cm from the mastoid, auriculocephalic angle < 25° (Ali et al.); helix–mastoid distance typically 10–12 mm upper third, 16–18 mm middle, 20–22 mm lower third; left–right difference usually within 3 mm (same source). **[CONFLICT]** on the angle: other sources give normal 20–30° (Semin. Plast. Surg.), 15–30°, "up to 35°" (Mackenzie Bowes summary), and prominent-ear diagnosis at >30–40° (ISUOG) vs >25° (Ali et al. / ScienceDirect summary). The 2 cm / 25° figures are the most-cited pair; the conflict is about the boundary, not the direction. For A-vs-B: do not measure an angle from a photo; record "A: upper third sits close, lower third stands out ~X relative to head" in words and check B matches in the same view.
- **Real-person contrast:** protruding ears named in multiple sources: Barack Obama, Will Smith, Stephen Colbert, Kate Hudson, Jennifer Garner, Emma Watson (Calendar-UK / AEDIT — the same list repeats across those pages, `[SINGLE-SOURCE]` as a list; treat the names as "commonly cited", not as measured). Otoplasty (ear pinning) is openly discussed for Jennifer Aniston, Prince William, Zac Efron, Ariel Winter, Ricky Martin, Victoria Beckham, Ashton Kutcher (Ruli — self-reported / reported claims, not verified medical records; do not state any of these as fact about a person's medical history beyond "reported"). The identity lesson is the opposite of the surgery lesson: if A has protruding ears, B must keep them protruding.

### 4.3 Earlobe — attached / free, shape, size
- **What it is:** the lobule — soft fibroadipose tissue, no cartilage. Attachment: attached (joins the cheek with no free hang), free/detached (hangs free), partially attached (in between). Shape: round, flat, triangular (Plastic Surgery Key); also arched, tongue-shaped, square (Health.com). Size varies by sex and side.
- **Normal variation:** earlobes "continue growing with age" — a 1997 study still cited estimates earlobe circumference increases ~0.51 mm per year, theorised as stretching/sagging (Health.com — `[SINGLE-SOURCE]`, old). Heavy earrings, fat change and collagen loss elongate them. Attachment itself does not change in adulthood.
- **What counts as drift:** B flips attached ↔ free (the classic single-feature identity error — attachment is binary-looking and easy for a viewer to spot); B changes lobe shape (round → triangular) or size relative to the ear.
- **How to check:** in a view where the lobule is visible, note per ear: attached / partially / free; shape; size relative to the whole ear. Check left and right separately — "the earlobe showed different characteristics in different individuals… in nearly half of the cases… attached; in many cases free, in some partially attached" and "size and shape showed variations with respect to sides as well as sexes" (Springer north-Indian study). Bilateral asymmetry of the ear is normal, not an error to fix.
- **Note on genetics folklore:** "attached = recessive / free = dominant" is a classroom simplification. The CANDELA GWAS (Nature Commun., 5,062 individuals) found lobe attachment moderately negatively correlated with lobe size (r = −0.49) and heritability highest for protrusion (61%) among the traits tested — attachment is heritable and polygenic, not a single-gene classroom trait. Do not use attachment to infer anything else about the person.

### 4.4 Helix, antihelix, tragus, antitragus, concha, Darwin's tubercle
- **What it is:** helix = curved outer cartilage rim framing the pinna, root in the concha, narrowing toward the lobule, overhanging/curled then more tubular at mid-ear; antihelix = inner ridge splitting into inferior (anterior) and superior (posterior) crura with the triangular fossa between; concha = triangular bowl ~1.5 × 2.5 cm; tragus = firm nodule in front of the ear canal; antitragus = small bump diagonal from the tragus; Darwin's tubercle = small projection on the helix rim (present/absent, variable).
- **Normal variation:** helix form varies (normal rolled, wide covering scapha, flat, concave margin, folded upper/lower, notch — Nature Sci. Rep. 10-country coding); antihelix strong/medium/weak; tragus long/round/single-knob/W-knob/triangular; Darwin's tubercle absent / nodosity / enlargement / projection. All vary left vs right in the same person (bilateral asymmetry observed in the Springer study for tragus, lobe and Darwin's tubercle).
- **What counts as drift:** B smooths the ear into a generic "ear shape" — flat helix with no fold, no antihelix ridge, no tragus, no tubercle where A has one. In a small-face B this is unavoidable (ears under-sampled, §1.2); that is a "cannot verify" for ears, not a pass. In a large-face B with visible ears, a smoothed generic ear is a fail on F7.
- **How to check:** only when the ear is large enough in A *and* B. Trace the helix rim: does it roll over or lie flat? Is there a visible antihelix Y-shape? Is the tragus prominent or slight? Is there a Darwin's tubercle on the upper helix rim, and on which ear? Record per ear, not "the ears".

### 4.5 Ear position and rotation
- **What it is:** where the ear sits on the head: top of helix level with the brow, bottom of lobule level with the base of the columella (nose base); ear about one ear-length behind the lateral orbital rim (~6.5–7.5 cm); long axis tilted posteriorly ~15–30° (Ali et al.) / ~20° (Semin. Plast. Surg.).
- **Normal variation:** head tilt changes apparent position; hair covers the top/bottom landmarks. Check position only in a neutral-head, hair-back view.
- **What counts as drift:** B moves the ear up/down or rotates it (low-set ear vs normal) — rare in generation, but a rotated ear in a profile B is a strong "different person" cue.
- **How to check:** in A, draw the brow line and the nose-base line across: does the ear sit between them, above, or below? Check the same in B.

---

## §5. Chin / jaw (parent checklist F6)

The chin (mentum) is the forward-most part of the lower jaw; the jawline is the mandibular border from chin to gonion (jaw angle under the ear). Three layers make the chin's shape: bone (projection, height, width), a fat pad + mentalis muscle in front of it, and skin over both (Vivid Clinic chin guide, corroborated in structure by Plastic Surgery Key fat-grafting chapter). Bone sets long/short/wide/prominent/receding; soft tissue sets round/padded/double; skin/age sets sagging. Check bone items and soft-tissue items separately — a weight change moves the soft tissue, not the bone.

### 5.1 Chin shape — outline from the front
- **What it is:** the chin's frontal outline: round (soft curved transition, generous padding), pointed (narrows to a defined point, often with a narrow/V lower face), square (broad flat base, strong corners blending into a wide jaw), plus long/short/wide/small/prominent/receding as separate axes. Most faces combine two or three labels (e.g. long *and* pointed) — labels overlap by design (Vivid Clinic).
- **Normal variation:** chin reads rounder with weight gain / softer with age (lateral/inferior fullness lost, central "button" remains — Plastic Surgery Key: the youthful chin has two lateral protuberances with a central flattening/cleft, the "ball-ball"; ageing loses lateral/inferior fullness, the chin looks more pointed and the lower border flattens). Expression (jaw clench, mouth open) changes the chin's apparent width.
- **What counts as drift:** B changes the outline class — round → pointed, square → round, wide → narrow — or slims the chin/jaw (the "beautified" drift). Also: B changes chin *height* (long ↔ short) while keeping the outline.
- **How to check:** trace the jawline-to-chin transition in A: is the turn from jawline into chin a soft curve, a defined corner, or a point? Measure chin width vs jaw width vs cheekbone width in the same photo. Note the two lateral chin protuberances if visible: close together = more pointed, far apart = more angular with more midline definition (Plastic Surgery Key).

### 5.2 Jawline angle — gonial angle (profile) and frontal jaw angle (front)
- **What it is:** gonial (mandibular) angle = angle where the posterior border of the ramus (vertical branch under the ear) meets the lower border of the mandibular body, at the gonion. Frontal jaw angle = how sharply the two jawlines converge toward the chin from the front.
- **Normal variation:** gonial angle is a bone angle; it does not change with expression. Its *appearance* changes with soft tissue (masseter bulk, submental fat), head posture, and camera angle (shooting from below bunches skin under the jaw). A photo angle is not a bone angle — do not measure degrees from a photograph and call it the gonial angle (LooksLab: "a side-photo tracing is not the same as the bone measurement").
- **What counts as drift:** B sharpens a soft/obtuse jaw corner into a square corner, or softens a square corner; B changes the jawline's slope from ear to chin (steep vs flat mandibular border). In front view: B narrows the jaw (bigonial width) relative to cheekbone width.
- **How to check:** front — bigonial width vs bizygomatic width (aesthetic writing cites ~0.80–0.85:1 as a paired ratio — `[SINGLE-SOURCE]`, aesthetic convention, not a norm; record A's own ratio). Profile — the corner under the ear: is it a visible angular break or a smooth curve? Is the lower border near-horizontal (low angle, square) or sloping down steeply toward the chin (high angle, longer/softer lower face)?
- **Grounded numbers (bone, not photo — orientation only):** adult gonial angle typically ~120–130° (CBAM summary of cephalometric studies; means ~121.8° and ~122.7° in two cited studies). Bakan et al. 2022 (CBCT-reformatted panoramics, Türkiye, dentate adults, right side): women 20–39: 125.83 ± 7.87° (n=28); men 20–39: 120.27 ± 6.15° (n=22); women 40–59: 124.82 ± 5.83°; men 40–59: 120.66 ± 6.22°. **[CONFLICT]** on sex difference: CBAM notes one study found 122.7° female vs 121.1° male, another found no significant difference (122.72° vs 122.76°), while Bakan found a significant sex difference in the two younger groups. Do not state "women have a larger gonial angle" as a fact; state the conflict. Vertical-pattern split (Bajracharya 2021, 166 orthodontic patients 17–30, Nepal): steep-border pattern ~133°, average ~124°, flat-border ~120° — same direction as the 120–130° range, different sample. Aesthetic "ideal" ranges quoted online (men 115–123°, women 120–128°) are preference claims, not norms, and conflict with each other across sites — do not use them as A's target.

### 5.3 Chin projection and chin height (profile + front)
- **What it is:** projection = how far the chin sits forward relative to lips/nose (profile); height = vertical distance lower lip → chin point (front). A fully developed human chin (bone) is 0.7–1.1 cm in the Wikipedia chin article's wording (`[SINGLE-SOURCE]`, and the figure's exact meaning — bone prominence — is unclear in that summary; do not use it as a measurement).
- **Normal variation:** projection reads differently with head pitch (chin up/down) and with lip position. Height changes with mouth open/closed.
- **What counts as drift:** B pushes a receding chin forward or pulls a prominent chin back (profile drift — check profile B against profile A only, never against a front A); B lengthens/shortens the lower third (lower lip → chin) relative to the middle third.
- **How to check:** profile — chin point vs a vertical line through the lower lip; front — lower-third proportions (nose base → chin) vs middle third in A and B. Record "A: chin sits behind the lower lip / level / ahead" and "A lower third is long / average / short relative to A's own middle third".

### 5.4 Chin cleft (and chin dimple)
- **What it is:** a vertical dimple/furrow in the middle of the chin, present when the two halves of the soft tissue (and sometimes the underlying bone) meet with a visible groove. "Chin dimples result when the chin does not fuse correctly during embryologic development, leaving a cleft" (Smithsonian, quoting a surgeon). A cleft chin is also called a dimple chin / butt chin when the dimple is significant.
- **Normal variation:** a cleft is stable in adulthood; its *visibility* varies with lighting (a shadow in the groove), expression, facial hair (a beard can hide it; stubble can emphasise it), and age/soft-tissue change. It does not appear/disappear between two real photos of the same adult in the same lighting.
- **What counts as drift:** B erases A's cleft (very common beautifying drift — the chin is smoothed into one curve) or invents a cleft where A has none. Depth matters too: a deep groove vs a faint dimple are different chins; B must match the depth, not just presence.
- **How to check:** front view, neutral, soft front light (harsh side light can create a false cleft shadow; soft light shows the true groove). Note: present/absent; if present — shallow dimple / clear groove / deep cleft; centred or slightly off-centre; does it run the full chin height or only the lower half.
- **Real-person contrast:** deep/prominent — Kirk Douglas ("probably the most famous chin dimple of all time", Smithsonian), John Travolta, Henry Cavill, Cary Grant; subtle — Sandra Bullock, Eva Longoria, Beyoncé, Jude Law; women with clefts also include Demi Lovato, Christina Hendricks, Jessica Simpson, Brigitte Bardot (multiple list sources agree on the names above; depth judgements — "deep" vs "subtle" — are this file's reading of the consensus descriptions, not measurements). The contrast to use in training the eye: Douglas vs Bullock — same feature, very different depth; a generator that renders every cleft at one depth drifts both.

### 5.5 Jaw asymmetry
- **What it is:** one side of the jaw wider / more angular / higher than the other; chin point off the face midline; one gonion more flared.
- **Normal variation:** the mandible grows from separate centres and "rarely grows at identical rates" — even in people with no visible asymmetry, left/right ramus heights can differ by 2–4 mm on CT (Nasacolab synthesis — `[SINGLE-SOURCE]` for that figure). Masseter bulk can differ 10–15% between sides in one-sided chewers (same synthesis, `[SINGLE-SOURCE]`). Dental factors (a missing molar, a crossbite) can rotate the lower jaw 1–2 mm at the chin (same synthesis).
- **What counts as drift:** B centres a chin that sits off-centre in A, or equalises a jaw that is wider on one side in A. See §8 for the full asymmetry rule: jaw/chin asymmetry is the *most common* visible asymmetry (see §8.2) and therefore the most commonly erased.
- **How to check:** front view — chin point vs the midline through nose bridge / philtrum; left vs right jaw width from the midline; left vs right gonion height. Record direction (chin deviates to A's left / right — subject's side, never the viewer's side; see §6.5 on side language).

---

## §6. Moles / freckles / scars (parent checklist F8)

**Why marks matter most per unit size:** facial marks are the smallest features in this file and the most person-specific. Jain & Park 2009 (IEEE ICIP, "Facial Marks: Soft Biometric for Face Recognition"): adding automatically detected facial marks (freckles, moles, scars) improved rank-1 identification from 92.96% to 93.90% on FERET (426 images, 213 subjects) and from 91.88% to 93.14% on a mugshot set (1,225 images, 671 subjects) — a small absolute gain, but on top of an already-strong matcher, and the authors note marks are what distinguish identical twins. A US DOJ forensic report on the same work: mark representation is "a set of point locations in image coordinates and zero or more attributes (e.g. face mark type) on each point"; some marks are not stable (pimples) or are lost to low resolution/blur. Practical rule: **a mark's identity value is its position + type + side. Move it, erase it, or add one, and B is a different person even if everything else matches.**

### 6.1 Moles (melanocytic naevi)
- **What it is:** a growth of clustered melanocytes (pigment cells gathered in nests), vs a freckle which is extra melanin with no increase in cell number. A mole can be flat or raised, round or oval, smooth-bordered, colour tan / dark brown / black / pink / blue / skin-toned, sometimes with a hair. Most adults have 10–40 moles on the body (AAD, via Verywell Health / ScienceAlert summaries).
- **Normal variation for the same person:** moles are relatively permanent — they do not fade in winter (unlike freckles), but they can change slowly in size/shape/colour, grow in childhood/adolescence, and new ones can appear until ~age 40. A mole darkened with makeup (Monroe, §6.5) is a makeup change, not a different mole. A mole hidden by foundation in one photo and visible in another is a makeup/coverage difference — check A with the least makeup available.
- **What counts as drift:** (a) erasing A's mole; (b) adding a mole A does not have; (c) moving it (wrong side, wrong distance from a landmark); (d) changing its size class (pinpoint → prominent) or colour (brown → black); (e) changing flat → raised in a way that changes its shadow in the same lighting. Any one of these is an F8 fail.
- **How to check:** for each mole visible in A, record: side (subject's left/right), landmark + distance (e.g. "above left lip, ~2 mm from the vermilion border, just left of midline"), size relative to a local scale (e.g. "about the width of the nostril edge" — never screen mm), shape (round/oval/irregular), colour (light brown / dark brown / black), flat/raised. Then find the same entry in B. Count: number of moles in A (face only) vs in B (face only). A mole count mismatch is a fail even if the "main" mole matches.
- **Size orientation (general dermatology, not face-specific):** most moles are < 6 mm in diameter (about a pencil eraser); larger is not automatically abnormal, but it is a different size class. Do not measure a mole in screen millimetres; classify it (pinpoint / small / prominent / large) relative to A's own features.

### 6.2 Freckles (ephelides) — and how they differ from moles and sun spots
- **What it is:** ephelides = small, flat, light-brown/tan/red spots where the normal number of melanocytes produces extra melanin in response to UV. No increase in cell number; always flat; usually 1–2 mm (Verywell Health) / < 3 mm (DermNet via DifferenceBetweenZ); poorly defined borders; appear in groups on sun-exposed skin (nose, cheeks, shoulders); darken in summer, lighten/fade in winter; appear from ~age 2–3 after sun exposure; strongly inherited (MC1R variants).
- **Solar lentigines ("age spots / sun spots"):** larger (millimetres to centimetres), light yellow to dark brown, appear after age 50 typically, do not fade in winter, persist year-round. A generator that renders lentigines as freckles (or vice versa) has changed the person's age/skin story.
- **Normal variation for the same person:** freckle *visibility* varies seasonally and with sun exposure and makeup — a winter A may show faint freckles that a summer A shows strongly. That is not drift; it is the same freckle pattern at different contrast. What does NOT vary: the *pattern* — which areas have freckles (nose bridge? cheeks? forehead? chin?) and their relative density.
- **What counts as drift:** (a) erasing A's freckles entirely (the most common freckle drift — foundation/airbrushing in generation); (b) adding freckles where A has none (the "cute freckles" beautifying drift); (c) changing the distribution (nose-only in A → all-over in B); (d) rendering freckles as uniform dots of one size/colour (real freckles vary in size, darkness and edge softness, and cluster).
- **How to check:** map the freckle field in A by zone (forehead / nose bridge / left cheek / right cheek / chin / upper lip): density per zone (none / sparse / moderate / dense), not a count of individual dots. Check the same zone map in B. Note: freckles are often invisible in a small-face B — that is "cannot verify" for freckles, not a pass, if A is known to be freckled.
- **Real-person contrast:** heavy/all-over — Alia Shawkat (freckles "all over her face, from nose to cheekbones to jawline", Bustle), Eddie Redmayne (freckles "all over his face", AllWomanstalk); nose-bridge-centred — Kesha, Emma Stone (freckles "hiding underneath foundation", Bustle), Lucy Liu (dusting on nose and cheeks), Meghan Markle (light brown, lightly spread across the face, Madamenoire); faint/few — Kirk Franklin (several across the nose, lighter on cheeks), Chris Brown (tiny, forehead/cheekbones, "basically have to zoom in"). The check is the *zone map*, and these four people have four different zone maps.

### 6.3 Scars (and other acquired marks)
- **What it is:** a scar is fibrous tissue replacing normal skin after injury/surgery — linear, raised (hypertrophic/keloid), pitted, or pale/flat; plus other acquired marks: pockmarks, stitch marks, burn marks, piercing holes/scars.
- **Normal variation:** scars fade/lighten over years but do not move or disappear; a scar's visibility varies with lighting (a raking side light shows a raised scar; soft front light can hide a flat pale one). Check a scar in the lighting that shows it in A.
- **What counts as drift:** erasing A's scar (very common — generators smooth skin); adding a scar; moving it; changing its shape (a straight surgical line → a curved mark). A scar is an F8 mark exactly like a mole: position + type + side.
- **How to check:** same per-mark record as §6.1: side, landmark + distance, length relative to a local feature, direction (horizontal/vertical/diagonal), colour (paler than skin / pink / brown), raised/flat/pitted. Note also: acne pockmarks are a *field* (like freckles) — record zone + density, not each pit.
- **What this round did NOT find:** no sourced, verifiable list of named celebrities with a specific facial scar in the searches run. Do not invent one. If A has a scar, describe A's scar; do not borrow a celebrity's.

### 6.4 What is NOT a permanent identity mark (do not preserve as if it were)
- Pimples/zits, cold sores, shaving cuts, makeup (including drawn-on beauty marks), temporary redness, sleep creases, food/dirt on the face. The DOJ facial-marks report explicitly warns: "some facial marks are not stable due to their temporary nature (e.g. pimples or zits)". A pimple present in A and absent in B is NOT drift. A mole present in A and absent in B IS drift. Record in A's mark list which marks are permanent (mole/freckle/scar/birthmark) and which are transient, before checking B.

### 6.5 Correct side — the side rule, and the Marilyn Monroe cautionary case
- **The rule:** always state side as the *subject's* side (A's left = the left side of A's own face), never the viewer's left. In an unflipped photo, the subject's left appears on the viewer's right. In a flipped photo, everything reverses. That is why the parent rule is "never flip A or B".
- **The cautionary case — Marilyn Monroe's mole (CONFLICT, kept as a conflict):** sources in this pass disagree with each other. Toptrendsguide: "signature mole on the left cheek"; Diffsense: "dark spot just above the left side of her mouth"; LiveAbout: "hers was on her left cheek above her lip line"; Restonyc: "mole located just above the right corner of her mouth"; Pinkvilla: "mark on her right cheek right above her lip"; Calendar-UK: "famous beauty mark was on her right cheek above her lip" — and the same page notes a 1959 report of the mole "on her lower left cheek" disappearing and being replaced by one on her chin, and that "most reports say it was a natural feature on her left cheek but she covered it up early in her career". Diffsense also notes Monroe "would often darken her natural mole with makeup". **Conclusion: do NOT use Monroe as a side exemplar. The side is genuinely disputed in the sources, and at least part of the mark was drawn on.** Any file that states Monroe's mole side as a settled fact is overstating its sources. Use Cindy Crawford instead for a side exemplar — and even there, state the basis: Pinkvilla ("mole above her lip on the left"), Restonyc ("just above her lip on the left side"), Toptrendsguide ("tucked right above her lip", no side) — left is the majority reading in this pass, with one source not specifying side. Kate Upton: above her *right* lip (Toptrendsguide). Rachel McAdams: large raised mole on the *right* side below her lip, plus a mark on the far-left cheek (Toptrendsguide). Blake Lively: right side, close to the nose (Pinkvilla). Angelina Jolie: a faint mark just above her eyebrow (Diffsense) — and separately "small mole on the side of her nose" (Popado) — two different marks or two descriptions of one mark is not resolved in this pass; do not merge them.
- **Practical side check:** pick a fixed landmark that cannot flip (e.g. "the mole is on the same side as A's higher eyebrow" or "on the same side as the parting"). If B's mole is on the opposite side from that landmark, B is flipped or drifted — either way it fails.

---

## §7. Hairline (parent checklist F11 — hairline half; hairstyle is in the parent file)

### 7.1 Hairline shape
- **What it is:** the front edge where hair meets forehead, temple to temple: straight (level edge), rounded/bell-shaped (highest in the middle, curving down to the sides), widow's peak (lowest in the middle — a V point dipping toward the forehead, rising to each temple), M-shaped (temples notched back, middle forward), uneven (one side higher), cowlick (a whorl at the edge that lifts the line).
- **Normal variation:** the hairline is stable in adulthood except for recession/thinning and styling (hair pulled back shows the true line; a fringe hides it; a side part changes which temple is exposed). A and B must be compared with the hair pulled back / parted the same way — a fringe in B hides the hairline and makes it "cannot verify", not a pass.
- **What counts as drift:** B straightens a widow's peak into a rounded line, rounds an M-shape, evens an uneven hairline, or moves the whole line up/down (changing forehead height). The widow's peak is the highest-risk item here because it is a single point — erasing it changes the forehead's whole geometry.
- **How to check:** trace the front edge in A with hair back: is the lowest point in the middle (widow's peak), the highest point in the middle (rounded), or level (straight)? Are the temple corners full or notched? Is the line symmetric left–right? Compare the same trace in B.
- **Widow's peak — definition and prevalence [CONFLICT]:** definition is agreed: "a V-shaped point in the middle of the front hairline: the hairline dips toward the forehead in the centre and rises on either side" (thefaceanalysis.com widow's-peak guide). Prevalence is NOT agreed: "one study counted it in 81% of 360 women, another in about 3% of 1,039 male medical students" (same guide). The gap is a definition/sample difference (what counts as a "peak" — sharp and deep vs a shallow dip visible only when hair is slicked back — plus sex/sample), not a real contradiction about any one person. Do not quote a prevalence. Also: the classroom claim that a widow's peak is a simple dominant gene "has no evidence behind it; the one genome-wide study found several genetic regions and a partly inherited trait" (same guide). Do not state a mode of inheritance.
- **Widow's peak vs recession (must not be confused):** a widow's peak is about the *middle* of the hairline; recession is about the *corners* at the temples. Hair at the peak is usually as thick as the rest of the hairline; if the edge hairs are finer/shorter than the hair behind them, that is a different question (thinning/recession) (thefaceanalysis.com). An M-shape has notched temples with a forward middle; a widow's peak can have full corners with only the centre dipping (same guide). In A-vs-B: if A has a widow's peak with full temples and B has notched temples, B has added recession, not preserved the peak.

### 7.2 Hairline height / forehead height
- **What it is:** distance from glabella (between the brows) up to the hairline at the middle of the forehead, relative to the face's own middle third (glabella → nose base). Forehead height is measured in middle-thirds so photo scale does not matter (SkinPal hairline-test method).
- **Normal variation:** a mature hairline "moves back a little in early adulthood, mostly at the temples, and then holds" (SkinPal); a receding hairline keeps moving. Forehead height differs by sex/age/ethnicity; "there is a wide range of what is biologically normal" (Theradome hairline guide). Hair pulled tightly back raises the apparent line slightly; a fringe lowers it.
- **What counts as drift:** B raises A's hairline (longer forehead — the "youthful" vs "aged" confusion runs both ways: a higher line can read older *or* more open, depending on the face) or lowers it (shorter forehead, hairier brow area). Either direction changes the face's thirds.
- **How to check:** forehead height ÷ middle-third height in A vs in B. Do not use absolute millimetres. Note the trichion (the landmark point just above the glabella at the midline hairline) and the temporal peaks (the "corners" of the forehead) as the trace points.

### 7.3 Parting side (and cowlicks)
- **What it is:** which side the hair is parted on (centre / left / right), and any cowlick — a whorl where hair grows in a different direction, often at the hairline or crown, that lifts or splits the hair.
- **Normal variation:** parting can be changed by styling — it is a *hairstyle* choice, not bone. But in the identity check it is fixed: the parent file's fixed identity block includes "parting side", and a parting switch in B is listed as a check item because it changes which temple/forehead is exposed and can mimic a hairline change.
- **What counts as drift:** B switches the parting side (centre → side, or left → right) when the brief was to keep hairstyle fixed; B erases a cowlick that shapes A's hairline, or adds one. A parting switch also flips which side of the forehead shows more hair — combined with a mole/asymmetry on that side, it can hide a mark that should be visible.
- **How to check:** in A, note parting (centre/left/right from the *subject's* side) and any cowlick at the hairline. In B, same. If the brief explicitly changes the hairstyle, the hairline *shape and height* must still match A — only the styling changes.
- **Real-person contrast (widow's peak):** prominent — Keanu Reeves, Colin Farrell, Jude Law ("the most prominent widow's peak out of everyone on this list", FamousPeopleToday), Leonardo DiCaprio, Chris Hemsworth, Marilyn Monroe (subtle), Grace Kelly; straight hairline (contrast) — David Beckham, Bradley Cooper (per the Lumen Center Instagram summary of five male hairline patterns — `[SINGLE-SOURCE]`, social-media summary, not a measurement). The teaching contrast: Farrell/Law (sharp deep V) vs Monroe (subtle shallow V) — a generator that renders every widow's peak at one depth drifts both, exactly as with cleft-chin depth (§5.4).

---

## §8. Asymmetry — which asymmetries are identity and must be preserved

### 8.1 The baseline: asymmetry is the norm, not a flaw
Every human face is asymmetrical to some degree. 3D studies of healthy volunteers: Taylor et al. 2014 (100 volunteers, 3D photogrammetry, at rest) — mean RMS deviation from the mirrored face 0.80 ± 0.24 mm; Linden et al. 2018 (191 volunteers, age 0.3–88) — RMS clustered 0.4–1.3 mm, mean 0.8 ± 0.2 mm; Hwang et al. 2012 (48 adults, CBCT, 27 soft-tissue landmarks) — left–right differences 0.6–4.6 mm, larger for lower and more lateral landmarks; Harnádková et al. 2023 (300 healthy adults 20–80, 28 landmarks) — directional asymmetry present in the whole sample, average midline bent in a slight C shape (FaceCoda summary of all four — the summary is a secondary source; the individual study figures are as cited there). Observers scoring asymmetry by eye agreed poorly with each other (r = 0.56, Taylor et al.). **Conclusion: "symmetrical" is not the target. A's specific asymmetry pattern is.**

### 8.2 Where asymmetry lives (and therefore where drift lives)
- **Lower third dominates.** Taylor et al.: greatest asymmetry localised 49% middle third, 41% lower third, 10% upper third. Severt & Proffit (1,460 dentofacial clinic patients, 1997): ~34% had clinically visible asymmetry; of those, ~75% showed it around the chin, ~33% across the midface, ~5% around the forehead (FacialRate summary). Hwang et al.: larger differences lower on the face and further from the midline. Practical order for checking: chin/jaw first, then mouth corners, then brows/eyes, then nose, then forehead last.
- **Detection thresholds (orientation, not pass lines):** Nasacolab synthesis table (single-source synthesis — `[SINGLE-SOURCE]` for the table as a whole): chin midline deviation typical 0–2 mm, visible/notable 3–4 mm, clinical concern > 5 mm; eye-height difference typical 0–1.5 mm, visible 2–3 mm, concern > 4 mm; mouth commissure height difference typical 0–2 mm, visible 3 mm, concern > 5 mm; mandibular ramus height difference (CT) 2–4 mm, visible 5 mm, concern > 8 mm. Observer studies with morphed faces: people reliably detect asymmetry only when one side is displaced by ~3–4 mm at the mouth or jaw (same synthesis). FacialRate: ordinary people still called a chin shifted by ~5.6 mm "normal"; orthodontists were stricter, ~3.6 mm (2014 simulated-3D-faces study). **[CONFLICT]** on age: Linden et al. reported asymmetry increased with age; Harnádková et al. (adults 20–80) "did not attribute an increase in asymmetry to age" (FaceCoda). Samples/methods differ; both are kept.
- **Layers (why one number never captures it):** skeletal (mandible/maxilla/zygoma grow from separate centres), soft tissue (fat pads, masseter/temporalis bulk — masseter alone can differ 10–15% between sides in one-sided chewers, Nasacolab `[SINGLE-SOURCE]`), functional/postural (sleeping position, unilateral chewing, phone-cradling), dental (a missing molar / crossbite can rotate the lower jaw 1–2 mm at the chin). A generator that symmetrises the bone but keeps the soft-tissue asymmetry (or vice versa) has still drifted — check each layer's items separately.

### 8.3 Which asymmetries are identity (preserve) vs which are photo artefacts (do not preserve)
**Preserve — stable across real photos of A (check in at least two real photos of A if available):**
- One eyebrow higher / thicker / more arched than the other (§3.6).
- One eye slightly smaller / more open than the other, or one eyelid fold different.
- Mouth corner higher on one side; smile pulling to one side (§2.5).
- Chin point deviating to one side; one jaw side wider/more angular (§5.5).
- Nose deviating slightly to one side (typical 0–2 mm, visible ~3 mm — Nasacolab table).
- One ear larger / more protruding / differently attached than the other (§4).
- A mole/freckle/scar on one side only (§6) — the strongest asymmetry signal, because it is binary.
- Hair parting / cowlick favouring one side (§7.3).
**Do NOT preserve — these are artefacts of the photo, not of A:**
- Asymmetry caused by head turn (if all landmark pairs lean the same way, the head was turned — FacialRate: "look at the direction first"). A turned head makes one eye look smaller, one cheek wider, the nose deviate — all in the same direction. Correct the head angle, do not copy the lean into B.
- Asymmetry caused by lighting (one side in shadow reads smaller/flatter).
- Asymmetry caused by expression in that one photo (a half-smile, a raised brow, a squint) — unless the same asymmetry is present in A's neutral photos too.
- Asymmetry caused by lens/perspective (close selfie, wide angle) or by a flipped image.
- **Test:** if the asymmetry is present in two real photos of A taken on different days, in different light, at neutral expression — it is identity. If it appears in only one photo and reverses in another, it is artefact. If only one real photo of A exists, record the asymmetry as *provisional* and do not let B symmetrise it away on the basis of one photo — the safe default is to preserve what A shows.

### 8.4 How to check asymmetry A vs B (the directional check)
1. Draw the face midline in A (through glabella / nose bridge / philtrum / chin centre — note that the midline itself may bend in a slight C, Harnádková et al.).
2. For each paired landmark (brow heads, brow apexes, eye corners, mouth corners, jaw angles, ear tops), record left-vs-right *in A's own terms* (e.g. "left brow head ~1–2 mm higher than right; left mouth corner lower; chin deviates to A's left").
3. Do the same in B. Compare the *pattern of directions*, not just the size: B must have the same side higher/lower/wider on each item. A B that has the same *amount* of asymmetry but on the opposite side has failed (it is flipped or mirrored).
4. Never "average" the two sides into one number (the lip test's corner-angle error, §2.5, applies everywhere).

### 8.5 The symmetrising trap — why generators erase asymmetry
Generators are trained toward the average face; the average face is symmetrical. Every item in §§2–7 has a "symmetrised" failure mode listed. The trap is cumulative: one symmetrised item is a small drift; brows + corners + chin + ears all symmetrised at once is a different person who happens to share A's colouring. The parent file's F9 exists for exactly this reason: "A's natural asymmetry (one eyebrow higher, smile pull, eye-size difference) is preserved, not averaged into symmetry." Check F9 *after* F1–F8, item by item, not as a general impression.

---

## §9. Real-person comparisons, one by one (paired contrasts)

Method: each row contrasts two real people who differ on *one* axis and are similar on the others, so the axis can be seen in isolation. Names come from the searches in §12; no measurements are claimed for any named person. "vs" means "compare these two faces and notice this axis", not "these two people are otherwise identical". Where sources disagreed on a side or a description, the row says so.

| # | Axis | Person X — what to notice | Person Y — what to notice | What the pair teaches for A→B |
|---|---|---|---|---|
| 1 | Lip fullness | Angelina Jolie — full upper and lower, defined Cupid's bow, full rounded lower lip (heart-shaped pout) | Emma Watson — thin/subtle lips; Kate Middleton — thinner side (sources differ on whether Watson is "thin" or "average" — see §2.8) | Fullness and bow definition vary independently; do not couple them |
| 2 | Upper vs lower lip | Rosie Huntington-Whiteley — heavy upper lip (2:1) | Rihanna / Sofia Vergara / Adriana Lima — heavy lower lip (1:2) | Which lip is fuller is the identity datum; swapping them is drift |
| 3 | Mouth width | Julia Roberts / Rosario Dawson — wide mouth | (narrow-mouth exemplar not verified in this pass — do not invent one; use A's own width) | Width ≠ fullness; a wide mouth with average height reads as thin |
| 4 | Mouth corners | Brigitte Bardot / Aubrey Plaza — downturned corners | (level-corner exemplar: any neutral face with corners level — record A's own angle) | Corner angle is an angle, not a mood; levelling a downturned mouth erases it |
| 5 | Teeth in smile | (No named exemplar verified for a specific tooth pattern in this pass) | — | Record A's own tooth pattern (§2.6); do not borrow a smile |
| 6 | Brow thickness | Brooke Shields / Cara Delevingne / Lily Collins — thick, bushy, dense | Marlene Dietrich — pencil-thin (shaved/redrawn); Kate Moss — 1990s barely-there | Thickness is era-independent identity; a thick brow thinned to average is drift |
| 7 | Brow arch | Sophia Loren — high, strongly arched (1960s) | Cara Delevingne — full, flat/straight power brow | Arch height and peak position change the face's mood; moving the peak medially reads as surprise |
| 8 | Brow colour vs hair | Cara Delevingne — dark brows vs honey-blonde hair | (light-brow exemplar not verified — use A's own contrast) | Do not match brow colour to scalp colour automatically |
| 9 | Ear protrusion | Barack Obama / Will Smith / Emma Watson / Kate Hudson — commonly cited protruding ears | (pinned/flat exemplar: reported otoplasty cases, §4.2 — reports, not verified records) | Pinning a protruding ear in B is "correcting" identity away |
| 10 | Earlobe attachment | (No named exemplar verified for attached vs free in this pass) | — | Record A's own attachment per ear (§4.3); do not guess from a celebrity |
| 11 | Chin shape | Henry Cavill / Brad Pitt / Angelina Jolie — square, strong jaw, forehead ≈ jaw width | (pointed-chin exemplar not verified as a named contrast — use A's own outline, §5.1) | Outline class (round/pointed/square) is a bone datum, not a styling choice |
| 12 | Chin cleft depth | Kirk Douglas — deep, prominent cleft | Sandra Bullock / Eva Longoria — subtle, delicate cleft | Same feature, different depth; render the depth, not just presence |
| 13 | Mole side | Cindy Crawford — above the lip on the left (majority reading, §6.5) | Kate Upton — above the lip on the right | Side is the datum; a mole on the wrong side is a fail even if the distance is right |
| 14 | Mole side — caution | Marilyn Monroe — side DISPUTED in sources (left vs right, §6.5) | — | Do not use as an exemplar; the dispute itself is the lesson (verify side in A, never from memory) |
| 15 | Freckle zone map | Alia Shawkat / Eddie Redmayne — dense, all over face | Lucy Liu / Meghan Markle — light dusting, nose/cheeks centred | Freckles are a zone map, not a count; erasing them or spreading them both fail |
| 16 | Hairline — widow's peak depth | Colin Farrell / Jude Law — sharp, deep V | Marilyn Monroe — subtle, shallow V | Same feature, different depth; a peak rendered at one standard depth drifts both |
| 17 | Hairline — shape | Keanu Reeves / Leonardo DiCaprio / Chris Hemsworth — widow's peak | David Beckham / Bradley Cooper — straight hairline (per Lumen Center summary, `[SINGLE-SOURCE]`) | Straightening a peak (or adding one) changes forehead geometry |
| 18 | Asymmetry pattern | (No single named exemplar verified for a specific asymmetry pattern) | — | Record A's own directional pattern (§8.4); do not borrow one |

**Gaps in this table are findings, not oversights.** Rows 5, 10, 11 (partial), 18 have no named exemplar because the searches run did not verify one. Filling them with a guessed name would be inventing a reference. The correct action is to describe A's own value for that axis (§10) and leave the celebrity column blank until a verified exemplar is found in a later round.

---

## §10. Side-by-side check protocol (A vs B, per item)

Use this as the working sheet. Copy it per B, fill in A's values first (from A alone), then B's, then Pass / Fail / Cannot verify per row. **Fail on any F1–F8 row = reject B** (parent file §0.1). "Cannot verify" (face too small, hair covering the item, wrong expression) is NOT a pass.

### 10.1 Before you start
- [ ] A is the original anchor, unflipped, full face in frame, neutral expression, mouth closed, relaxed brow, soft even light, hair not covering the item being checked.
- [ ] B is the same implied camera (distance ~1.5 m, eye level, same angle), same expression, same makeup level, same hairstyle/parting as A — or the difference is recorded as a deliberate, isolated variable.
- [ ] A and B are side by side at the same scale. No flipping, no cropping A to "fix" it.

### 10.2 A-record sheet (fill from A alone — if you cannot fill a row from A, mark "unknown in A" and do not judge B on it)
| # | Item | A's value (words + ratio, not screen mm) | B's value | Verdict |
|---|---|---|---|---|
| M1 | Upper lip thickness (midline, vs mouth width) | | | |
| M2 | Lower lip thickness (midline, vs mouth width) | | | |
| M3 | Upper:lower ratio (which is fuller) | | | |
| M4 | Mouth width (vs face length / iris landmarks) | | | |
| M5 | Cupid's bow (defined / soft / flat; peak shape; peak spacing) | | | |
| M6 | Philtrum length (vs upper-lip height; vs nose→chin) | | | |
| M7 | Left mouth corner (above / level / below centre) | | | |
| M8 | Right mouth corner (above / level / below centre) | | | |
| M9 | Teeth at rest (none / upper centrals / more) | | | |
| M10 | Teeth in smile — same expression as B (upper / lower / gum; midline) | | | |
| M11 | Lip colour / border crispness / tubercle | | | |
| B1 | Brow thickness — head / body / tail, left | | | |
| B2 | Brow thickness — head / body / tail, right | | | |
| B3 | Brow length — head start vs nose/eye landmarks, left/right | | | |
| B4 | Brow tail end vs outer eye corner, left/right | | | |
| B5 | Arch — apex position (fraction along brow), height, shape, left/right | | | |
| B6 | Brow colour (vs scalp hair; head lighter?) left/right | | | |
| B7 | Brow asymmetry (which brow higher / thicker / more arched) | | | |
| E1 | Ear height ÷ face length; width ÷ height, left/right | | | |
| E2 | Ear protrusion in this view (flat / average / protruding), left/right | | | |
| E3 | Earlobe attachment (attached / partial / free) + shape, left/right | | | |
| E4 | Helix roll / antihelix / tragus / Darwin's tubercle, left/right | | | |
| E5 | Ear position (top vs brow line; bottom vs nose-base line) | | | |
| C1 | Chin outline (round / pointed / square / other), front | | | |
| C2 | Chin height (lower lip → chin, vs middle third) | | | |
| C3 | Chin projection (profile only: behind / level / ahead of lower lip) | | | |
| C4 | Jawline angle — corner under ear (sharp / smooth), slope ear→chin | | | |
| C5 | Jaw width (bigonial vs bizygomatic), front | | | |
| C6 | Chin cleft (absent / shallow dimple / groove / deep; centred?) | | | |
| C7 | Jaw/chin asymmetry (chin deviates to subject's L/R; one side wider) | | | |
| K1 | Moles — one row per mole: side, landmark + distance, size class, colour, flat/raised | | | |
| K2 | Freckle zone map (forehead / nose / L cheek / R cheek / chin): density per zone | | | |
| K3 | Scars — one row per scar: side, landmark, length/direction, colour, raised/flat/pitted | | | |
| K4 | Mole/freckle/scar count — face total in A vs in B (added? erased?) | | | |
| H1 | Hairline shape (straight / rounded / widow's peak / M / uneven / cowlick) | | | |
| H2 | Hairline height (forehead ÷ middle third) | | | |
| H3 | Widow's peak (absent / shallow / deep; temple corners full / notched) | | | |
| H4 | Parting side (centre / subject's left / right) + cowlick | | | |
| A1 | Asymmetry pattern — direction per paired landmark (brows, eyes, corners, jaw, ears) | | | |
| A2 | Which asymmetries are stable across ≥2 real photos of A (identity) vs single-photo only (provisional) | | | |

### 10.3 Drift signatures — the five patterns that account for most failures
1. **Beautified:** lips fuller, chin slimmer, jaw softer, nose narrower, brows symmetrised, mole erased, cleft erased, ears pinned — all in the same B. Cause: generic beauty words / high CFG / beautifying restorer. Fix: remove beauty words, lower CFG, verify before/after restoration (parent file §1.6 table).
2. **Symmetrised:** every paired item equalised. Cause: model prior toward the average face. Fix: write the asymmetry pattern (§8.4) into the fixed identity block verbatim.
3. **Flipped:** mole/parting/raised brow on the wrong side. Cause: a flipped A, a flipped B, or a mirrored reference. Fix: never flip; check side against a fixed landmark (§6.5).
4. **Expression-locked:** B copies A's smile/frown/pose instead of A's identity (InstantID KPS) or B changes expression and with it the mouth/chin/brows. Cause: expression not locked as a separate variable. Fix: neutral anchor; test expression separately (parent file §1.4).
5. **Small-face smoothing:** ears, freckles, bow, cleft and tubercle all vanish together. Cause: face too small in frame / under-sampled micro-geometry. Fix: face-detailer / regional re-check pass; do not pass a B whose face is too small to judge (parent file §0.1, §1.2).

### 10.4 One variable at a time (from the parent file, applied to this feature)
If B fails, change only one thing (identity block wording for *one* item, adapter weight, CFG, seed, or shot conditions) and re-test against A. Never change the lip wording and the brow wording and the lighting in the same test — you will not know which change fixed (or broke) what.

---

## §11. Identity-block wording for this feature (template — fill from A, do not copy the examples as values)

Add this block to the fixed identity block in `face-and-foot-realism.md` §1.5. Values in [brackets] must be filled from A for each person; the example words after the colon are *forms*, not A's traits.

```
FIXED IDENTITY — MOUTH / BROWS / EARS / CHIN / MARKS / HAIRLINE (from reference A, neutral, mouth closed)
Mouth: upper lip [thinner than / equal to / fuller than] lower lip; mouth [narrow / average / wide] for the face;
  Cupid's bow [sharply defined with pointed peaks / soft with rounded peaks / flat];
  philtrum [short / average / long] relative to upper lip;
  left corner [above / level with / below] centre, right corner [above / level with / below] centre;
  teeth at rest [none visible / upper centrals visible]; in smile [upper teeth only / upper + lower / gum band visible].
Eyebrows: [thick / medium / sparse], head [dense / sparse], tail [tapering / short / long];
  arch apex at [~1/2 / ~2/3] along the brow, [flat / soft curve / sharply angled];
  left brow [higher / lower / same height as] right brow; brow colour [darker than / same as / lighter than] scalp hair.
Ears: [small / average / large] for the head, [flat against head / average / protruding], left [more / less] protruding than right;
  earlobes [attached / partially attached / free], [round / flat / triangular].
Chin/jaw: chin [round / pointed / square], [short / average / long] lower third,
  jaw corner [sharp / smooth], jaw [narrow / average / wide] vs cheekbones;
  chin cleft [absent / shallow dimple / clear groove / deep cleft].
Marks: mole [side, landmark, size, colour] — list every mole; freckles [zones + density];
  scar [side, landmark, length/direction] — list every scar; no other marks.
Hairline: [straight / rounded / widow's peak (shallow/deep) / M-shaped / uneven];
  forehead [low / average / high]; parting [centre / subject's left / right].
Asymmetry (preserve, do not symmetrise): [e.g. left brow higher; left mouth corner lower;
  chin deviates to subject's left; right ear more protruding].
```

**What NOT to write in this block:** generic beauty words ("beautiful lips", "perfect brows", "flawless skin"); any "ideal" ratio (1:1.6, 120° gonial, etc.) as if it were A's value; a celebrity's name as a substitute for describing A ("lips like Angelina Jolie" — that describes a category, and the model will borrow Jolie's whole face, not just her lips).

---

## §12. Conflicts and single-source register (kept, not resolved)

| # | Topic | Conflict / single source | Status |
|---|---|---|---|
| C1 | Lip upper:lower "ideal" | 1:1.6 convention vs Popenko 1:2 preference (20 white women 18–25, morphed) vs Penna "no single ratio" (176 real photos) | Kept as three kinds of number; record A's own ratio |
| C2 | Lip full/thin cut-offs | thefaceanalysis 0.42 / 0.28, median 0.34, n=102 own sample | `[SINGLE-SOURCE]` |
| C3 | Bow-depth cut-off | ≥0.035 mouth width = defined, median 0.030, n=102 | `[SINGLE-SOURCE]` |
| C4 | Corner-angle cut-off | Downturned < −6.5°, median −3°, n=102 | `[SINGLE-SOURCE]` |
| C5 | Male-model lip means | Upper 5.9 mm / lower 11.15 mm, n=300 young Caucasian male models | `[SINGLE-SOURCE]`; male only |
| C6 | Philtrum "normal" range | 10–15 mm women / 12–18 mm men (Vivid Clinic guide) | `[SINGLE-SOURCE]` for the range as stated |
| C7 | Gummy smile ≥3 mm | Definition vs "no single measurement defines it for everyone" | Kept; use as description, not diagnosis |
| C8 | Brow arch position | Above lateral limbus (older) vs more lateral, just medial to lateral canthus (recent) | Source itself calls it "most controversial" |
| C9 | Brow length/width | 5.5 cm men / 5.0 cm women; max width 1.5 / 1.3 cm (JCAS) | `[SINGLE-SOURCE]`; idealised sample |
| C10 | Brow recognition rank | Eyebrows > eyes > mouth > nose (Sadr 2003 human; Zhang 2024 DCNN) | Two independent methods agree on rank — stronger than single-source |
| C11 | Ear height range | 5.5–6.5 cm (Plastic Surgery Key) vs 5.5–7.5 cm (Semin. Plast. Surg.) | Kept; range differs by source |
| C12 | Auriculocephalic angle | <25° (Ali) vs 20–30° / 15–30° / up to 35° (others); prominent at >25° vs >30–40° | Kept; boundary disputed, direction agreed |
| C13 | Earlobe growth | +0.51 mm/yr circumference (1997 study, via Health.com) | `[SINGLE-SOURCE]`, old |
| C14 | Gonial angle sex difference | Bakan 2022: women > men (significant, younger groups) vs CBAM: no consistent difference | `[CONFLICT]`; do not state a sex rule |
| C15 | Gonial "ideal" ranges | Men 115–123° / women 120–128° (aesthetic sites) vs clinical ~120–130° both sexes | Preference claims, not norms; not used as targets |
| C16 | Chin bone 0.7–1.1 cm | Wikipedia chin article wording | `[SINGLE-SOURCE]`; meaning unclear; not used |
| C17 | Widow's peak prevalence | 81% of 360 women vs ~3% of 1,039 male medical students | `[CONFLICT]` — definition/sample difference |
| C18 | Widow's peak genetics | Simple dominant (classroom) vs polygenic/partly inherited (one GWAS) | Classroom claim has "no evidence behind it" per source |
| C19 | Monroe mole side | Left (Toptrendsguide, Diffsense, LiveAbout) vs right (Restonyc, Pinkvilla, Calendar-UK) | `[CONFLICT]`; Monroe not used as side exemplar |
| C20 | Emma Watson lips | "Thin" (Tribune) vs "neither too thin nor too full" (Medium) | `[CONFLICT]`; recorded, not resolved |
| C21 | Freckle size | 1–2 mm (Verywell) vs <3 mm (DermNet) | Minor; both agree "small, flat" |
| C22 | Asymmetry vs age | Linden: increases with age vs Harnádková: not attributed to age | `[CONFLICT]`; samples/methods differ |
| C23 | Asymmetry thresholds table | Nasacolab synthesis (chin 0–2 / visible 3–4 / concern >5 mm, etc.) | `[SINGLE-SOURCE]` synthesis; orientation only |
| C24 | Facial-marks recognition gain | +0.94 pp FERET / +1.26 pp mugshot (Jain & Park 2009) | Single study; small absolute gain on a strong matcher |
| C25 | Very Prive platform | 15 / 17 / 20 mm by version (previous rounds) | Version-dependent; no single figure (carried from round 2) |
| C26 | Shoe-site face value | Nordstrom/FashionForward opened this round: product/fit text only, no face | Finding, not a gap to re-hunt in shoe shops |

---

## §13. Gaps — not found, not invented, for the next round

1. **No named exemplar verified** for: a specific tooth pattern in a smile; attached vs free earlobe (named person); a pointed-chin contrast name; a specific asymmetry pattern (named person); a specific facial scar (named person). Do not fill these from memory in the next round — run the searches and record what the sources actually say, including disagreements.
2. **No population norm** for most items in this file is a usable A-target. Norms describe populations; A is one person. The next round should not hunt for "the normal lip ratio" — it should refine the *recording* method (how to describe A in words + ratios reliably from two photos).
3. **Ear detail at portfolio scale:** in full-body heel shots the ears are usually hair-covered or <10% of frame height. The ear section (§4) is checkable only when the ear is large in frame. The next round should state the face-size threshold at which each item becomes checkable (ears and freckles need a larger face than lips and brows do) — no source in this pass gave that threshold.
4. **Three shoe pages not re-verified this round** (Louboutin official New Very Prive, Anjaliesa Very Prive guide, Avantelle 120 mm guide — upstream 429, §0.4). They are not face sources, so the gap does not block this feature; re-check them only if a future round needs their shoe content.
5. **The full 1,266-URL list was audited, not opened one by one** (§0.2). A future round that wants a literal page-by-page walk needs to budget for it as a multi-turn sweep with a per-site log (as the 100-site and 203-site batches did), and should start from the face-relevant subset, not the shoe-shopping majority.
6. **Live-browser follow-ups still open** (carried from the worldwide batch): Instagram/X threads, Douyin/Weibo, JD full reviews — search cannot settle them; a live-browser agent would be needed, and no media should be downloaded. None of these is a face-anatomy source; they are listed here only so the gap is not silently dropped.
7. **No ArcFace / embedding threshold is settled for this feature** (parent file §1.6: 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85 conflict). This file deliberately does not add a new number. The human item check (§10) is the pass criterion until a threshold is calibrated on real A↔A and A↔other pairs with one named embedder.

---

## Sources (verbatim URLs as returned by search / open in this round and the first pass)

**Face consistency / workflow (opened and read 2026-12-02):**
- https://imastudio.com/blog/ai-character-face-consistency
- https://www.timtis.com/blog/how-to-keep-ai-character-consistent/
- https://pict.ai/blog/how-to-keep-same-face-in-ai-images/ (parent file §1.5; not re-opened this round)
- https://www.charmloop.ai/learn/pro/face-identity (parent file §1.2; not re-opened this round)

**Lips / mouth:**
- https://thefaceanalysis.com/lip-shape
- https://pmc.ncbi.nlm.nih.gov/articles/PMC9439251/table/pone.0274127.t005/
- https://www.looksmaxpedia.com/en/encyclopedia/lips
- https://pmc.ncbi.nlm.nih.gov/articles/PMC11856795/
- https://www.ovid.com/jnls/dhyp/fulltext/10.4103/2155-8213.113014~gummy-smile-a-contemporary-and-multidisciplinary-overview
- https://www.cdhp.org/why-are-my-upper-teeth-hidden-when-i-smile/
- https://koreamed.org/SearchBasic.php?RID=2203460
- https://vividclinic.net/philtrum/
- https://tribune.com.pk/story/2506560/understanding-your-lip-shape-a-guide-to-identifying-and-enhancing-your-natural-pout
- https://medium.com/@jlj292598/celebrity-lip-shapes-the-secrets-behind-those-perfect-pouts-1f0e7636d609

**Eyebrows:**
- https://jcasonline.com/the-science-and-art-of-eyebrow-transplantation-by-follicular-unit-extraction/
- https://onlinelibrary.wiley.com/doi/10.1002/ajmg.a.32597
- https://cursa.app/en/article/brow-mapping-fundamentals-measure-balance-and-customize-eyebrows-for-every-face
- https://www.researchgate.net/publication/10776606_The_Role_of_Eyebrows_in_Face_Recognition
- https://www.frontiersin.org/journals/computational-neuroscience/articles/10.3389/fncom.2024.1209082/full
- https://www.women.com/1831749/celebs-embrace-bushy-brow-trend-look-chic/
- https://fq.co.nz/gallery/the-most-iconic-eyebrows-of-all-time/

**Ears:**
- https://pmc.ncbi.nlm.nih.gov/articles/PMC5550315/
- https://plasticsurgerykey.com/15-ear-reconstruction-and-otoplasty/
- https://link.springer.com/article/10.1186/s41935-019-0111-0
- https://www.nature.com/articles/s41598-026-58157-y?error=cookies_not_supported&code=e8a69391-1711-4c33-8ba3-55824e1043ed
- https://www.nature.com/articles/ncomms8500?error=cookies_not_supported&code=291b34ae-340f-41f3-ad6b-36aa25deb591
- https://www.health.com/earlobe-8424335
- https://www.calendar-uk.co.uk/frequently-asked-questions/how-far-should-ears-protrude
- https://en.ruli.com/article/7-celebrities-who-arent-afraid-to-share-their-ear-pinning

**Chin / jaw:**
- https://vividclinic.net/chin-types/
- https://plasticsurgerykey.com/chapter-28-structural-fat-grafting-in-the-chin-and-jawline/
- https://en.wikipedia.org/wiki/Chin
- https://www.smithsonianmag.Com/smithsonian-institution/ask-smithsonian-what-is-a-dimple-180960272/
- https://www.lookslab.app/blog/gonial-angle
- https://www.cbamedicine.com/blog/what-is-the-gonial-angle/
- https://faceshape.io/blog/is-a-square-face-shape-attractive
- https://www.mewing.app/blog/types-of-chin-shapes

**Moles / freckles / scars:**
- https://www.verywellhealth.com/freckles-vs-moles-8400702
- https://www.sciencealert.com/freckle-sunspot-or-mole-an-expert-explains-how-to-tell-the-difference
- http://biometrics.cse.msu.edu/Publications/SoftBiometrics/JainParkFacemarks_ICIP09.pdf
- https://ojp.gov/pdffiles1/nij/grants/243277.pdf
- https://www.toptrendsguide.com/celebrities-with-beauty-marks/
- https://www.restonyc.com/which-supermodel-has-a-mole/
- https://www.pinkvilla.com/fashion/CelebFashion/celebrities-with-beauty-marks-1203606
- https://www.calendar-uk.co.uk/frequently-asked-questions/which-side-was-marilyn-monroes-mole-on
- https://diffsense.com/celebrities-with-beauty-marks-why-were-still-obsessed-with-hollywoods-most-iconic-flaws-21vj
- https://www.bustle.com/articles/29609-8-celebrities-with-freckles-that-let-their-adorable-speckles-shine-through
- https://madamenoire.com/1560867/love-your-freckles-day-heres-to-our-favorite-freckled-icons/

**Hairline:**
- https://thefaceanalysis.com/guides/widows-peak
- https://skinpalai.app/tools/hairline-test
- https://theradome.com/blogs/blog/types-of-hairlines-in-men-and-women
- https://aventusclinic.com/what-is-a-widows-peak/
- https://www.ancestry.com/c/traits-learning-hub/widows-peak
- https://famouspeopletoday.com/celebrities-with-widows-peaks/

**Asymmetry:**
- https://www.nasacolab.org/are-asymmetrical-faces-ugly-the-measurement-science-behind-facial-symmetry-2270b6c8f3635da47830
- https://facecoda.com/blog/asymmetrical-face
- https://www.facialrate.com/guide/facial-symmetry/

**Shoe sites sampled this round (face value: none — product/fit text only):**
- https://www.nordstrom.com/s/lady-z-peep-toe-pump-women/8416079 (opened, VERIFIED)
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit-a911 (opened, VERIFIED)
- Louboutin official New Very Prive, Anjaliesa Very Prive guide, Avantelle 120 mm guide — open returned upstream 429 this round, NOT re-verified; content via previous-round notes in `worldwide-alt-sites-batch.md` only.

**Previous-round files consulted (local, not web):**
- `~/workspace/custom-skills/realistic-stiletto-heels/references/face-and-foot-realism.md` (§0–§1.6, F1–F15)
- `~/workspace/custom-skills/realistic-stiletto-heels/references/100-learning-sites.md`
- `~/workspace/custom-skills/realistic-stiletto-heels/references/worldwide-alt-sites-batch.md`
- `~/workspace/custom-skills/realistic-stiletto-heels/references/learning-log.md`
- `~/workspace/custom-skills/realistic-stiletto-heels/SKILL.md`
- Deduped URL audit: `/tmp/round2-url-audit.txt` (1,266 unique URLs, 703 domains)
