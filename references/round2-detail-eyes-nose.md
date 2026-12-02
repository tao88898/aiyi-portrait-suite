# Round 2 — Face Identity Detail: Eyes and Nose
## Detailed theory draft — A (reference) to B (output) preservation check

**Status:** Draft for theory research only. No image generation was done for this file.
**Scope:** Eyes and nose only, item by item. Each item is treated separately because a face can keep one item and lose another — e.g. correct eye spacing but wrong eyelid fold, or correct nose length but wrong tip.
**Definitions:** `A` = the original reference photo(s) of the specific person. `B` = the generated / edited output to be checked against A. "Drift" means B differs from A in a way that would make B read as a different person, or as the same person with a different eye/nose anatomy — not a difference that A itself would show in a different photo.
**How to use this file:** For each item, first record what A actually shows (in words and, where possible, in a ratio measured inside the same photo), then compare B on the same measure, in the same view. Do not judge B against a population average or an "ideal" nose/eye. The population numbers in this file are context only — they show how wide normal human variation is, and why a population norm cannot decide whether B matches A.

> **No settled numeric threshold.** No source consulted gives a validated "drift threshold" for AI-generated face identity — e.g. "X mm / X% change = a different person." This file therefore does **not** claim one. Where a number appears, it is a published anatomical / anthropometric measurement, with its source and population, and it is flagged when sources disagree. A change counts as drift here when it is (a) a category change, (b) a direction reversal, or (c) a visible change in a within-photo ratio that is stable across A's own photos. Magnitude alone, without that test, is not enough.

> **Conflicts are kept as conflicts.** Where sources disagree on a number or a definition, both values are listed and the disagreement is not resolved in this draft.

> **Single-source flag.** Items marked `[single-source]` rest on one source found in this round. Treat them as provisional, not established.

---

## 0. Cross-cutting rules — read before any single item

These confounders affect almost every eye and nose item below. A difference between A and B is not drift until these are controlled for.

### 0.1 Scale, distance and perspective
- Absolute millimetres cannot be read off a photo. Only **ratios inside the same photo** (e.g. inter-eye gap ÷ eye width, nose width ÷ inter-eye gap, pupil diameter ÷ iris diameter) are comparable between A and B.
- Camera distance / focal length changes apparent proportions: a close wide-angle shot enlarges the nose relative to the eyes and ears; a distant telephoto shot flattens the nose. A and B taken at different distances will differ in nose prominence even if the anatomy is identical.
- **Check:** scale B so that the distance between the two pupil centres (or, if gaze differs, between the two inner canthi) matches A, then compare all other ratios. Do not scale on face height alone — hair, chin and jaw framing differ.

### 0.2 Head pose — yaw, pitch, roll
- **Yaw (turning left/right):** the far eye narrows, the near eye widens; the nose tip moves toward the far cheek; one nostril becomes more visible; the bridge appears to bend. This is pose, not anatomy.
- **Pitch (tilting up/down):** looking up shortens the visible nose, exposes more nostril and under-tip, and opens the upper lid; looking down lengthens the nose, hides nostrils, and drops the upper lid over the iris.
- **Roll (tilting sideways):** mimics canthal tilt and eye-height asymmetry. A rolled head makes one outer corner look higher and one eye look smaller.
- **Check:** compare A and B only in the same pose band (both near-frontal, both near-profile, etc.). If pose differs, compare only the items that pose does not change (e.g. iris colour, lash curl direction) and mark the rest "not comparable in this pair."

### 0.3 Gaze, expression and muscle state
- Looking sideways moves the iris/pupil inside the eye opening without changing eye shape; squinting narrows the vertical opening; smiling raises the lower lid, narrows the eye, pushes the cheek up and can widen the nostrils; raising the brows lifts the upper lid and deepens / reveals the fold.
- **Check:** note gaze direction and expression in A first ("looking at camera, neutral, mouth closed"). If B smiles or looks away while A does not, eye-height, nostril-width and lid-fold differences in that direction are expected and are not, on their own, drift.

### 0.4 Light — direction, hardness, colour
- Light from above creates a catchlight at ~10 or 2 o'clock and a shadow under the brow and nose tip; light from below reverses it. Hard light sharpens the fold, the nose bridge edge and pore texture; soft / frontal light flattens them and can erase a shallow fold or a low bridge.
- Colour temperature and white balance shift apparent iris colour (a brown iris can read hazel in warm light, a blue iris grey in cool light) and skin / nose redness.
- **Check:** read the catchlight position and the nose shadow side in A, then in B. If the lighting direction differs, do not treat a missing fold, a paler iris, or a flatter bridge as drift until the same item is checked in matched light.

### 0.5 Mirror flip
- A mirror reverses left and right. A person's real asymmetry (see §1.10 and §2.5) will appear on the opposite side in a mirrored photo. Selfies, front-camera photos and flipped outputs are the commonest source of false "asymmetry drift."
- **Check:** confirm whether A and B are both unflipped (e.g. a mole, parting, or known asymmetry on the same side in both). If unsure, compare asymmetry as "one side differs from the other" without naming left/right, and flip B once to test whether the asymmetry then matches A.

### 0.6 Makeup, lashes, filters and retouching
- Mascara, false lashes, eyeliner, brow work, contour and skin smoothing change lash length/density, fold visibility, eye shape, nose width and pore visibility without changing anatomy. A filtered or retouched A is not a clean baseline.
- **Check:** record whether A shows makeup / false lashes / visible retouching. If A is bare and B is made up (or vice versa), lash, fold-depth and pore items are not directly comparable.

### 0.7 What "same person, different photo" normally looks like
- The same person varies between their own photos in pupil size, lid openness, puffiness, nostril flare (breathing / smiling), nose shine and pore visibility. Identity is therefore not "every pixel identical" — it is the set of traits that stay put across A's own photos: the category of the fold, the direction of the canthal tilt, the bridge profile in profile view, the tip shape, the iris base colour, and the direction of the person's asymmetry.
- **Practical rule for this draft:** an item is a drift candidate only if B falls **outside the range A itself shows across two or more photos of the same person in similar pose/light**, or if B changes the item's category / direction. A single-photo A is a weak baseline — say so in the check.

---

## PART I — EYES

General anatomy note: the eyeball itself is close to the same size in almost every adult; most visible eye-shape difference comes from the frame around it — orbital rim / socket depth, upper-lid crease, canthal tilt, orbital fat, and brow position (Vivid Clinic, reviewed Aug 2026). That is why two people can have the same iris size and still have unmistakably different eyes, and why a generator can keep the iris and still lose the person.

### 1.1 Inter-eye spacing

**What it is.**
- The gap between the eyes, measured in three related ways that are not interchangeable:
  - **Inner intercanthal distance:** between the two inner (medial) canthi — the inner corners.
  - **Outer intercanthal distance:** between the two outer (lateral) canthi.
  - **Interpupillary distance (IPD):** between the centres of the two pupils.
- The textbook "rule of thumb" / neoclassical canon is that the inner intercanthal distance should be about equal to the width of one eye (palpebral fissure width), and about half the interpupillary distance. Sources repeat this as a rule of thumb, not as a measurement of any individual.

**Grounded numbers — with a conflict that is not resolved here:**
- StatPearls / Telecanthus sources: average interpupillary distance 60–62 mm, corresponding intercanthal distance ~30–31 mm; intercanthal >40 mm described as "noticeably wide" (StatPearls, Naso-Orbito-Ethmoid Fractures).
- A South Indian children / adult review cited in search: intercanthal ~29–34 mm in women, 29–36 mm in men; interpupillary usually 60–62 mm.
- A Korean adult anthropometry study (498 adults, 234 male / 264 female): mean intercanthal distance 38.4 ± 3.0 mm (male) and 38.2 ± 2.8 mm (female); mean interpupillary distance 64.6 ± 2.9 mm (male) and 63.6 ± 2.9 mm (female) (PubMed 18349663; Springer chapter summary).
- **Conflict:** 30–31 mm vs ~38 mm for "intercanthal distance" cannot both be the same landmark in the same population. The likeliest explanation — not proven from the snippets alone — is a definition difference (inner vs outer intercanthal distance) and/or a population / method difference (caliper vs photograph, adult Korean sample vs textbook average). Do not use either number as a target for A. Use only the **ratio inside A's own photo**.

**What variation is normal for the same person.**
- **Pose:** yaw narrows the far eye and widens the gap on one side; the inner-canthal gap itself is relatively stable in frontal view but its ratio to eye width changes as the far eye foreshortens. Roll does not change the true gap but changes its horizontal projection.
- **Expression:** squinting / smiling does not move the canthi; the gap is one of the most pose-stable eye measures in a frontal photo, which is why it is a useful identity anchor — provided the photo is frontal.
- **Distance / lens:** perspective at very close distance can widen the apparent gap relative to the ears, but the gap ÷ eye-width ratio changes less than nose size does.
- **Age / growth:** intercanthal and interpupillary distances grow through childhood and adolescence; in adults they are treated as stable in the sources above. Do not compare a childhood A to an adult B on this item.

**What counts as drift from A.**
- B's inner-canthal gap, expressed as a multiple of B's own eye width, is visibly different from A's ratio in matched frontal pose — e.g. A has a gap clearly narrower than one eye width (close-set) and B has a gap clearly wider than one eye width (wide-set), or vice versa. A small shift that stays inside A's own photo-to-photo range is not drift.
- A change in IPD without a change in intercanthal distance (pupils moved apart/together inside the same eye openings) is a gaze / pupil-position issue (§1.4), not a spacing issue — record it there, not here.
- **Do not** call drift on the basis of "B's gap is 32 mm" — no millimetre value can be read from a generated image.

**How to check side-by-side.**
1. Use frontal or near-frontal A and B, both looking at camera, neutral expression.
2. Scale both to the same interpupillary distance (or same inner-canthal distance if gaze differs).
3. Measure in each image, in the same units (pixels are fine): (a) inner-canthal gap, (b) width of one eye (inner to outer canthus). Compute gap ÷ eye width for A and for B.
4. Also note the qualitative label for each: close-set (gap < one eye width), average (≈ one eye width), wide-set (gap > one eye width). Drift = label change, or a ratio change that is obvious at normal viewing distance without zooming.
5. If only a profile or three-quarter view is available, do not score spacing — mark "not comparable."

### 1.2 Eyelashes — length, density, curl (upper and lower, separately)

**What it is.**
- Eyelashes are hairs at the upper and lower lid margins, in multiple rows. Upper and lower lashes are different structures for identity purposes and must be scored separately: upper lashes are longer, more numerous and curve upward; lower lashes are shorter, fewer and curve downward.
- Three sub-traits, each independent:
  - **Length:** how far the lash extends beyond the lid margin.
  - **Density / count:** how many lashes, and how full the lash line looks (rows, gaps).
  - **Curl / angle:** the upward (upper) or downward (lower) curve and the angle at which lashes leave the lid.

**Grounded numbers — with conflicts:**
- **Length:** upper lashes typically 7–8 mm, with individual variation reported as 3–10 mm for upper lashes; lashes "generally do not exceed 10 mm" and ≥10 mm is described as remarkably long (Wikipedia / Eyelash, citing primary studies). Lower lashes average 5–6 mm. A Japanese study (20s adults) found mean upper length 7.33 ± 0.83 mm (male) / 7.47 ± 0.68 mm (female), lower 4.98 ± 0.75 mm (male) / 5.56 ± 0.60 mm (female).
- **Count / density:** StatPearls (NCBI Bookshelf): upper 90–160, lower 75–80. Anatomy.co.uk: upper 100–150, lower 50–75. **Conflict:** the lower-lid count differs substantially (75–80 vs 50–75) between these two sources; the upper-lid ranges overlap but are not identical. The Japanese study reports density as a count per unit (mean upper 12.12 ± 2.04 male / 15.24 ± 4.18 female; lower 5.80 ± 1.76 / 6.24 ± 1.16) on a different counting method — not directly comparable to total counts. Do not convert between methods.
- **Curl:** StatPearls states eyelashes curve in all racial/ethnic groups, that curvature is due to asymmetrical cell types in the hair bulb, and that "eyelash curvature is greater in White individuals than in Asian individuals" `[single-source for the group comparison]`. The Japanese study found upper-lash form curly in 40% of males / 76% of females, straight in the remainder; all lower lashes curly in that sample; mean lash angle upper 61.4° ± 13.7° (male) / 71.8° ± 13.5° (female), lower 90.0° ± 10.1° / 99.8° ± 10.8°. Those angles are method-specific (phototrichogram) and are not a universal "curl angle."

**What variation is normal for the same person.**
- **Light / angle:** lashes are most visible against a light background (sclera / skin) and in side / three-quarter light; in flat frontal light or low resolution they can nearly disappear. A lash that is invisible in A because of lighting is not "short" in A.
- **Expression:** looking down shows the upper lash line from above and makes upper lashes look longer; looking up hides them. Squinting bunches lashes together and makes them look denser.
- **Mascara / false lashes:** the largest confounder. Mascara lengthens, thickens and darkens; false lashes add a whole extra row, change the curl, and extend beyond the outer corner. A made-up A cannot be the baseline for a bare B, or vice versa.
- **Age / shedding:** lash length is described as largely genetically determined and not varying by sex or ethnicity in the Wikipedia summary (citing studies) — but the same summary notes length varies 3–10 mm between individuals. Within one adult, length is stable over weeks except for shedding/regrowth cycles (~7–8 weeks to regrow if pulled, per Wikipedia). Do not expect day-to-day length change; do expect visibility change.
- **Upper vs lower:** lower lashes are easily lost in a generator (omitted, or drawn as a dark line). Their absence in B when A clearly shows them is a real difference, not a resolution artefact, if B is otherwise high-resolution.

**What counts as drift from A.**
- **Length:** A has visibly short, stubby upper lashes and B has long, sweeping upper lashes (or the reverse), in matched lighting and makeup state. A length change that also changes the eye's apparent size — long lashes making the eye look larger / more open — is identity-relevant.
- **Density:** A has a sparse, gappy lash line (skin visible between lashes) and B has a dense, continuous dark lash line, or vice versa. Count rows if visible: A in 2–3 upper rows vs B in a single thin row is a difference.
- **Curl:** A has straight, forward-pointing upper lashes and B has strongly up-curled lashes that expose more lid, or vice versa; lower lashes in A curl down and out, in B point straight down or are absent.
- **Upper/lower mismatch:** B keeps the upper lashes but drops the lower lashes (or adds heavy lower lashes A never has). Score upper and lower separately — a pass on one does not cancel a fail on the other.
- Mascara alone is not drift if both A and B are made up to the same degree; it is drift if B adds a made-up lash look to a bare-faced A.

**How to check side-by-side.**
1. Crop to one eye at high zoom in both A and B, same eye, same gaze direction.
2. For each lid separately, note: (a) longest visible lash relative to eye width (e.g. "upper lash ≈ 1/4 eye width" — a within-photo ratio, not mm), (b) density impression: sparse / medium / dense, gaps visible Y/N, (c) curl: straight / slight up-curl / strong up-curl (upper); straight / down-curl (lower).
3. Check the outer corner: do lashes extend beyond it, fan outward, or stop at the corner? That corner behaviour is often person-specific.
4. Compare in the same lighting direction. If A is backlit and B is front-lit, mark lash density "uncertain" rather than scoring drift.

### 1.3 Double eyelid — single / double, width, fold depth

**What it is.**
- Whether the upper lid shows a visible crease (supratarsal crease) when the eye is open, and if so, how high and how deep that crease sits.
- **Single eyelid (monolid):** no apparent crease when the eye is open (and, in the strict definition, no crease when closed either). The upper lid is a single continuous surface from brow to lash line.
- **Double eyelid:** a visible crease when open, so the upper border of the eye shows two lines — the crease edge and the lash-line lid margin.
- **Low / hidden crease:** a crease exists but is hidden when the eye is open and only visible when closed, or only visible as a low line close to the lashes. This is a distinct third state, not "single." An in-vivo study of Asian-American adults (14 subjects) described three types: (1) single — no crease open or closed, (2) low crease — no crease open, measurable crease closed, (3) double — crease open and closed (IOVS 2008 abstract).
- **Width (crease height):** the vertical distance from the lash line to the crease when the eye is open. A low fold sits close to the lashes; a high fold sits well above them and shows a larger lid platform.
- **Fold depth:** how sharply the crease indents / shadows — a deep fold casts a clear shadow line and a distinct step; a shallow fold is a faint line that can disappear in soft light. Depth is not the same as height: a low fold can be deep, a high fold can be shallow.
- **Fold shape:** whether the crease is **infold** (joins the inner corner / epicanthal fold medially), **on-fold** (meets the epicanthal fold), or **outfold** (stays separate and visible to the inner corner), and whether it tapers toward the nose or stays parallel. These subtypes are described in EyeWiki's Asian blepharoplasty classification (Kiranantawat et al.) — useful vocabulary, not a diagnosis.

**Grounded numbers:**
- About 50% of people of Asian descent do not have an upper eyelid crease (EyeWiki, Asian Blepharoplasty) `[single-source for the 50% figure]`.
- In the IOVS Asian-American sample: among Chinese-American eyes, 11% single, 22% low crease (mean closed crease height 1.5 ± 1.1 mm), 67% double (mean open crease height 3.8 ± 1.3 mm; closed 6.3 ± 3.2 mm). Among Korean-American eyes, 10% single, 60% low crease (1.4 ± 0.6 mm), 30% double (all incomplete; open 2.0 ± 1.3 mm, closed 1.3 ± 0.3 mm). Small sample (n=14 subjects) — do not generalise beyond "low creases are common and easily missed."
- Korean adult anthropometry (498 adults): mean double-fold height in the closed eye 6.6 mm (male) / 6.5 mm (female).
- General (non-Asian) surgical anatomy sources give upper-lid crease height ~8–9 mm in men, 9–12 mm in women (ScienceDirect / Facial Plast Surg Clin N Am summary) — a different population and a different measurement point from the Asian-American study above. **Conflict / non-comparability:** do not mix these ranges.
- The anatomical cause is the level at which the levator aponeurosis / orbital septum fuse and send fibres to the skin: fusion above the tarsal border tends to give a visible crease; fusion below it tends to give a single or low fold (EyeWiki, Single/Double Fold Lid Surgery). This is why the trait is structural, not just "skin" — a generator that paints a crease line on a single-lid A has changed anatomy, not just shading.

**What variation is normal for the same person.**
- **Eye open vs closed:** the same eye can look single when open and double when closed (low crease), or double when open and higher when closed (crease height when open was about half the closed height in the IOVS double-eyelid group). Always note eye state before comparing.
- **Gaze / brow:** looking down or raising the brow can reveal a low crease; looking up / brow lowered can hide it. Tiredness and time of day change lid fullness and can make a shallow fold appear or disappear.
- **Swelling / hydration:** EyeWiki notes there are eyelids with a fold that "changes with hydration, swelling, etc." and multifold variants. A fold that is double on one day and single on another in A's own photos is a shallow / variable fold — record it as variable, not as a fixed single or double.
- **Light:** a shallow fold vanishes in flat frontal light and appears in top / side light. A deep fold survives both.
- **Asymmetry:** the two eyes can differ — one double, one single, or different heights. See §1.10; do not average the two eyes into one label.

**What counts as drift from A.**
- **Category change:** A is single (no crease open or closed, in multiple photos) and B is clearly double, or vice versa. This is the strongest eyelid drift — it changes the whole upper border of the eye.
- **Low-to-double change:** A is low/hidden crease and B is a high, fully visible double fold. Even though both are "not single," the visible lid platform is different.
- **Height change:** A has a low fold (crease just above the lashes, small lid platform) and B has a high fold (large lid platform, eye looks larger / more open), or vice versa, in matched gaze and brow position.
- **Depth change:** A has a faint, shallow fold and B has a deep, shadowed fold that reads as a different lid structure — or B erases A's deep fold entirely.
- **Shape change:** A's fold tapers and joins at the inner corner (infold) and B's fold runs parallel and stays open to the inner corner (outfold), or vice versa.

**How to check side-by-side.**
1. For each eye separately, in A and in B, with the eye open and looking at camera: is a crease visible? If yes, trace it from inner to outer corner — does it join, taper, or stay parallel?
2. Measure crease height as a ratio: crease-to-lash distance ÷ vertical eye opening (lid margin to lid margin) in the same eye. Compare A vs B ratios, not millimetres.
3. Check the closed-eye or looking-down photo if A has one: a low crease that is invisible open may be visible closed. If B has no closed-eye view, do not score a low crease as "single" in B — mark "cannot tell from open-eye view alone."
4. Check in two lighting conditions if available: a fold that appears in A only in side light and never in frontal light is shallow; B should show the same behaviour.

### 1.4 Pupil — size, position, highlight (catchlight)

**What it is — three separate sub-traits, do not merge them:**
- **Size:** the diameter of the black central opening, relative to the iris.
- **Position:** where the pupil/iris sits inside the eye opening — centred, or shifted up/down/left/right by gaze; and whether the two pupils are aligned with each other (conjugate gaze) or not.
- **Highlight (catchlight):** the small bright specular reflection of a light source on the wet cornea. It is a reflection **on** the eye surface, not inside it, and it moves much less than the iris when the eye looks around.

**Grounded numbers — size:**
- Pupil diameter is usually quoted as ~3–4 mm in ordinary light, varying with light from ~1.5 mm to ~8 mm (Jovanović, Iris: physiological and pathological phenomena). Wikipedia / Pupil gives a similar range: constriction to as small as 2 mm, dilation larger than 8 mm in some individuals, with maximum dilation varying by individual and decreasing with age; dark-adapted pupil at age 15 can vary 4–9 mm between individuals.
- **Conflict / range warning:** the lower bound is given as 1.5 mm in one source and 2 mm in another; the upper bound as 8 mm in one and ">8 mm" / "up to 9 mm at age 15" in another. The range is wide because it depends on light, age, arousal and medication. No single "normal pupil size" exists without stating the lighting.
- Control: sphincter pupillae (parasympathetic) constricts; dilator pupillae (sympathetic) dilates. Light reflex (direct + consensual) constricts both pupils when light enters one eye. Near vision also constricts. Fear / arousal / effort dilates.

**Grounded facts — highlight:**
- The cornea is a smooth, wet, dome-shaped convex mirror; it reflects ~2.5% of light head-on (Photography Icon, Catchlight). The catchlight is the image of the light source in that mirror: its shape (square = window/softbox, round = round softbox, ring = ring light, pinpoint = bare lamp/sun), size (large/close source = large soft catchlight; small/far source = small sharp pinpoint) and position (clock position) record the lighting.
- Natural position is usually ~10 or 2 o'clock, in the upper iris, matching light from above/side. Dead centre means an on-axis source; low in the eye (6 o'clock) means light from below (Flashboards / Yaroflasher; Photography Icon). One catchlight per eye reads as one light source; two or three give away multiple lights / a rig.
- When the eye looks around, the catchlight moves much less than the iris and appears to slide across it (Photography Icon). That relative movement is a useful check: in a real photo, catchlight position is tied to the light, not to the gaze.

**What variation is normal for the same person.**
- **Size:** the largest normal variation of any item in this file. The same person's pupil can be 2 mm in bright sun and 8 mm in a dim room, and can differ between two photos taken seconds apart if lighting changes. Age narrows the maximum (senile miosis). Emotion, focus and some medicines also change it. **Pupil size alone, without matched lighting, tells you almost nothing about identity.**
- **Position:** gaze direction moves the iris/pupil freely — looking left, right, up or down is normal and expected. What is stable is **where the pupil sits when looking at the camera**: normally centred (or very slightly nasal) in the eye opening, with the upper lid covering the top edge of the iris by ~1–2 mm and the lower lid at the lower limbus (surgical anatomy summaries). Looking at camera in A vs looking away in B is not a pupil-position drift — it is a gaze difference.
- **Highlight:** position, shape, size and count change completely when the light moves. The same person in window light vs ring light will have a different catchlight. A missing catchlight in flat / overcast light is normal; a missing catchlight in a bright portrait can make the eye look flat/dead, but is a lighting/rendering issue, not an anatomical one.

**What counts as drift from A.**
- **Size:** only in **matched lighting** (both bright, or both dim, same room): A's pupil is consistently small (iris dominates, pupil is a small black dot) and B's pupil is consistently large (pupil fills much of the iris, "dilated" look), or vice versa, across multiple matched pairs. A one-off difference in unmatched light is not drift. A pupil that is different in size between B's two eyes when A's pupils are equal (anisocoria in B only) is a drift / error flag — in real life, unequal pupils in the same person at the same moment are called anisocoria and are uncommon as a stable trait (see sources above).
- **Position:** in both photos looking at camera, A's pupils are centred and B's pupils are shifted (e.g. both looking sideways, one up/one down, or cross-eyed / wall-eyed), or B's pupils are not at the same height as each other when A's are. A gaze shift that is consistent across B (both eyes looking the same way) is a gaze choice, not necessarily drift — but if A is looking at camera and B is looking away, the portrait's gaze identity has changed even if the anatomy has not; record it as gaze, not anatomy.
- **Highlight:** B invents a catchlight that contradicts its own lighting (e.g. two different catchlight shapes, one per eye; a ring catchlight in a window-lit scene; a catchlight at 6 o'clock with light from above), or B places the catchlight in a different clock position in the two eyes, or B omits the catchlight in both eyes in a bright, high-key portrait where A has a clear one. A generator's generic white dot in the centre of each pupil is a common tell — it is not A's catchlight, even if it "looks alive." Conversely, do not demand B reproduce A's exact catchlight shape if B's lighting is intentionally different — demand consistency **within** B and plausibility for B's light.

**How to check side-by-side.**
1. **Size:** only compare pairs with matched lighting. In each eye, compute pupil diameter ÷ iris diameter (both visible in the same photo). Compare A vs B ratios. If lighting differs, write "not comparable — lighting differs" and do not score.
2. **Position:** in frontal, camera-looking photos, draw a horizontal line through the two pupil centres in A and in B. Are the pupils at the same height? Is each pupil centred vertically in its own eye opening (upper lid just covering the iris top, lower lid at the iris bottom)? Note any up/down/left/right shift.
3. **Highlight:** for each eye, note catchlight clock position (e.g. 10, 2, centre, 6), shape (square / round / ring / pinpoint / irregular), size (pinpoint / small / large soft), and count (0 / 1 / 2+). Compare A vs B only if the lighting setup is meant to be the same. Flag internal inconsistency in B first (different in the two eyes), then A-vs-B difference.
4. A useful negative check: flip B horizontally — a real catchlight stays tied to the light direction in the scene; a painted-on dot often stays tied to the pupil.

### 1.5 Pupil / iris colour

**What it is.**
- **Iris colour:** the colour of the ring around the pupil — brown, blue, green, hazel, grey, amber — determined by melanin in the iris stroma and by light scattering. There is no blue or green pigment in the human iris: blue is scattering off a low-melanin stroma (Rayleigh/Tyndall), brown is dense melanin absorbing light, green/hazel is moderate melanin + scattering + the yellow pigment lipochrome (multiple sources: Jovanović; Opterio; Vectree; Educated / Human eye).
- **Iris pattern:** the radial texture — crypts of Fuchs (dark pits), contraction furrows, pigment spots, radial ridges, and the collarette (the wavy raised ring ~1.5 mm from the pupil edge that divides the inner pupillary zone from the outer ciliary zone). The inner and outer zones can differ in colour (central heterochromia, e.g. a gold ring around the pupil in a green eye) (Vectree / Iris).
- **Pupil colour:** the pupil itself is black (light entering it is absorbed); it is not a colour trait. "Pupil/iris colour" in the task is therefore read as iris colour + pupil blackness/contrast. Do not score a brown pupil or a coloured pupil as a variant — that would be an error.
- Sectoral heterochromia (a sector of one iris a different colour) and complete heterochromia (two eyes different colours) exist but are uncommon; if A has them, they are highly identity-specific.

**Grounded facts:**
- Brown is the most common iris colour globally (~79% in one summary — Educated / Human eye `[single-source for the 79% figure]`); blue ~8–10% worldwide in the same summary. These are population frequencies, not identity thresholds.
- Iris colour is polygenic, not simple Mendelian recessive (Educated / Human eye).
- The posterior pigment epithelium is densely pigmented (almost black) in everybody regardless of apparent iris colour, so light only enters through the pupil (Opterio; Vectree).

**What variation is normal for the same person.**
- **Light:** the same iris looks different in different light — brighter / lighter in strong light, darker in dim light; warm light brings out brown/gold, cool light brings out blue/grey. A brown iris can photograph as hazel; a blue iris as grey. This is the largest confounder for iris colour.
- **Pupil size:** a dilated pupil makes the visible iris ring thinner and can make the eye look darker overall; a constricted pupil shows more iris. Do not judge colour from a dilated eye.
- **Distance / resolution:** iris pattern (crypts, furrows, collarette) is only visible in high-resolution close-ups. In a normal portrait, only base colour and the light/dark zoning are visible. A low-resolution A cannot be the baseline for pattern detail in B.
- **Age:** iris colour is largely stable in adults; the often-cited lightening/darkening in infancy does not apply to adult A-vs-B comparison. Do not expect adult iris colour to change between A's photos.
- **Contact lenses:** coloured contacts change iris colour and can add a limbal ring. Record whether A wears them; if so, the lens colour is not the person's iris colour.

**What counts as drift from A.**
- **Base colour category change:** A is dark brown and B is blue/green/grey, or A is blue and B is brown, in matched lighting. This is a strong drift — iris colour is one of the most salient identity cues.
- **Sub-category change within a family:** A is a clear blue and B is a dark grey-blue that reads as a different eye, or A is a warm hazel with a gold centre and B is a flat green with no centre — judge by whether a viewer who knows A would name the colour differently.
- **Pattern loss / invention:** A has a visible limbal ring (dark rim at the iris edge), a gold central ring, or a distinct sector / spot, and B erases it — or B invents a ring / sector A never has — in a high-resolution pair where the pattern should be visible in both.
- **Two-eye mismatch:** A's two irises are the same colour and B's are different, or vice versa (unless A has documented heterochromia).
- **Pupil not black:** B renders the pupil brown, grey, or with a coloured glow. That is a rendering error, not a colour variant.

**How to check side-by-side.**
1. Use matched lighting (same colour temperature, same brightness band) and matched pupil size as far as possible. Crop to the iris only, at the same zoom.
2. Name the colour in words for each eye in A and in B separately: base colour (brown / blue / green / hazel / grey / amber), lightness (dark / medium / light), centre vs edge (uniform / darker edge / gold centre / lighter edge), limbal ring (present / absent / faint).
3. Compare the names, not the pixel values — white balance alone shifts pixel values. If the names differ, it is drift; if only the pixel values differ but the names match, it is lighting.
4. In high-resolution pairs, also compare pattern: crypts / furrows visible Y/N, collarette visible Y/N, any spot/sector and its clock position. A spot at 3 o'clock in A should be at 3 o'clock in B (unflipped) — a moved spot is drift.

### 1.6 Eye shape — round / long (almond / elongated)

**What it is.**
- The shape of the visible eye opening (palpebral fissure) — how tall it is relative to how wide it is.
- Vocabulary used in the sources (not clinical boxes — the same eye can be described on two axes at once):
  - **Round:** iris fully visible with white (sclera) showing above or below it; eye taller relative to width.
  - **Almond:** corners taper; lids just graze the iris top and bottom; white shows at the sides but not above/below; the middle value.
  - **Long / elongated (narrow):** eye wider relative to height; lids cover more of the iris top/bottom; the opening is a narrow slit.
- The underlying measure is the **palpebral fissure**: horizontal width (inner to outer canthus) and vertical height (upper to lower lid margin at the pupil meridian). The ratio height ÷ width is the shape; the absolute size is not.

**Grounded numbers — with conflicts:**
- Korean adult anthropometry (498 adults): palpebral fissure horizontal 27.0 ± 1.8 mm (male) / 26.8 ± 1.7 mm (female); vertical 8.0 ± 1.0 mm (male) / 8.2 ± 1.1 mm (female). Ratio ~0.30 (height/width).
- Serbian young adults (90 subjects, ~19 years): fissure height ~9.35 ± 1.55 mm (right) / 9.41 ± 1.56 mm (left); width 27.05 ± 1.71 mm / 27.18 ± 1.68 mm. Ratio ~0.35.
- Surgical anatomy summaries: fissure 28–30 mm wide, 9–10 mm high (ScienceDirect); or 27–30 mm × 8–11 mm (Sand et al., Facial Plast Surg Clin N Am 2016); Farkas compilation as cited by FacialBrief: 27–31 mm × 8–12 mm.
- **Conflict:** the "normal" vertical height is given as 8.0 mm, 9–10 mm, and up to 12 mm in different sources — population, age and measurement point (mid-pupil vs maximum) differ. Do not use any one range as a target.
- **Tool thresholds — not clinical, flagged as such:** TheFaceRating (MediaPipe-based tool) uses openness H÷W: round ≥0.34, almond 0.22–0.34, narrow <0.22, with a canonical average face ~0.26. FacialBrief uses Eye Aspect Ratio: round ≥0.36, almond 0.26–0.35, elongated ≤0.25. **Conflict:** the round cut-off is 0.34 in one tool and 0.36 in the other; the almond band also differs. Both are tool definitions, not anatomical standards. Use them only as a rough vocabulary check, never as a pass/fail threshold for identity.

**What variation is normal for the same person.**
- **Expression — the dominant confounder:** a smile / squint narrows the vertical opening and makes a round eye look almond or long; wide-eyed surprise / brow raise opens it and makes an almond eye look round. The same eye can cross a "round vs almond" label by expression alone.
- **Gaze:** looking up opens the eye (more white below the iris); looking down narrows it.
- **Fatigue / time of day:** tired eyes are narrower; morning puffiness (§1.9) narrows the opening.
- **Camera height:** a camera above eye level makes the eye look more open; below eye level makes it look narrower.
- **Age:** lid laxity and brow descent with age can narrow the opening over years — not between two photos taken close together.

**What counts as drift from A.**
- In **matched expression and gaze** (both neutral, looking at camera, brows relaxed), A's eye is round (white visible above/below the iris, tall opening) and B's is long/narrow (lids cutting the iris, slit opening), or vice versa. That is a shape drift.
- A change that also changes sclera visibility: A shows no white above/below the iris and B shows a clear white crescent above or below, or vice versa, in matched gaze — this is part of shape, not just "eye size."
- A change in the **width** alone (B's eye wider but same height ratio) is a size/proportion issue — record it under spacing / fissure width, not shape. Shape is the ratio.

**How to check side-by-side.**
1. Use neutral, camera-looking, brow-relaxed photos for both A and B.
2. For each eye, measure (in pixels): width = inner to outer canthus; height = upper to lower lid margin at the pupil centre. Compute H÷W for A and for B.
3. Also record the qualitative label (round / almond / long) and sclera visibility (white above iris Y/N, white below iris Y/N) for each.
4. Drift = label change **and** a ratio change in the same direction, in matched expression. If the ratio changes but the label does not, note it as a minor shift, not a category drift. If expression differs, mark "not comparable — expression differs" and re-check in a matched pair.

### 1.7 Eye corners — upturned / downturned (canthal tilt)

**What it is.**
- **Canthal tilt:** the angle of a line from the inner canthus (medial) to the outer canthus (lateral), relative to horizontal. If the outer corner is higher than the inner, the tilt is positive / upturned; if lower, negative / downturned; if level, neutral.
- This is an **orientation** trait, independent of eye shape (§1.6) and of fold (§1.3): an eye can be almond + upturned, round + downturned, long + upturned, etc. Do not collapse them into one label.
- The lateral canthus is normally 2–4 mm higher than the medial canthus in surgical anatomy summaries (Sand et al.: 2–4 mm; ScienceDirect summary: 2 mm higher, 3 mm in Asian population `[single-source for the 3 mm figure]`). That is a small absolute difference — a few degrees, not a dramatic slant.

**Grounded numbers — with conflicts:**
- Korean adult anthropometry: mean palpebral fissure slant 7.9° ± 2.4° (male) / 8.8° ± 2.3° (female).
- IOVS Asian-American sample: mean fissure inclination 5.6° ± 3.0° (Chinese-American) / 6.7° ± 2.5° (Korean-American).
- FacialBrief (compiling Farkas): healthy canthal tilt spanning –5° to +8°, typical +1° to +5° `[single-source compilation — flag]`.
- TheFaceRating (MediaPipe tool): upturned ≥ +8°, downturned ≤ 0°, level in between `[tool definition, not clinical]`.
- FacialBrief (tool definition): upturned ≥ +1.8° (primary cut-off +5.5°), downturned ≤ –1.0° `[tool definition, not clinical]`.
- **Conflict:** the "upturned" cut-off is +8° in one tool and +1.8° in another, and the population means (5.6–8.8°) already exceed the lower tool's upturned cut-off. This shows the cut-offs are not interchangeable and cannot be used as identity thresholds. The population means also show that a positive tilt of a few degrees is the norm, not an exception — "upturned" in the cosmetic sense (a dramatic fox-eye slant) is not the same as a positive anatomical tilt of a few degrees.

**What variation is normal for the same person.**
- **Head roll:** the largest confounder. A head tilted a few degrees makes both eyes' tilt read as changed in the photo, and makes one eye look more upturned than the other. Always level the face before measuring tilt (see check below).
- **Head pitch / camera height:** a camera above the face can exaggerate an upturn; below can flatten it.
- **Expression:** a smile raises the outer corner slightly via the cheek; a frown / brow lowering drops it. The change is small (a degree or two) in a normal smile.
- **Brow position:** a raised outer brow can make the eye look more upturned without changing the canthal line itself. Judge the canthi, not the brow.
- **Age:** lid / canthal laxity can lower the outer corner over years — not between close-together photos.

**What counts as drift from A.**
- **Direction reversal:** A's outer corner is above the inner (positive tilt) and B's is below (negative), or vice versa, after levelling the face. This is a direction drift and is highly visible.
- **Magnitude change that changes the reading:** A is level / slightly upturned and B is strongly upturned (a steep slant that reads as a different eye style), or A is slightly downturned and B is level/upturned, in matched pose. Because the normal range is only a few degrees, a change that is obvious without measuring is already large relative to the trait.
- **One-eye change:** A has the same tilt in both eyes and B has one eye upturned and the other downturned. That is both a tilt drift and an asymmetry drift (§1.10).

**How to check side-by-side.**
1. Level both images: rotate each so the line through the two pupil centres (or, if gaze differs, through the two inner canthi) is horizontal. Do not measure tilt on an unlevelled photo.
2. For each eye, draw the line inner canthus → outer canthus and note whether the outer end is above / level / below the inner end, and by roughly how much relative to eye width (e.g. "outer ~1/10 eye width above inner" — a within-photo ratio).
3. Compare the direction first (up / level / down), then the magnitude. Drift = direction change, or a magnitude change that moves the eye into a different qualitative reading.
4. Do not report a degree number as a fact unless you measured it on a levelled image with a stated method — and even then, note that tool cut-offs disagree (see above).

### 1.8 Eyelid thickness / swelling (puffiness)

**What it is.**
- How thick / full the upper and lower lids look: the amount of skin, fat and fluid visible above/below the eye. This includes:
  - **Upper-lid fullness:** a puffy upper lid hides the crease, reduces the visible lid platform, and makes the eye look smaller / heavier.
  - **Lower-lid fullness / bags:** fullness under the lower lid, under-eye bags (protruding orbital fat), and the lid–cheek junction.
  - **Transient swelling (oedema):** fluid in the thin, loosely attached eyelid skin.
- **Thickness vs swelling — keep them apart:** some people have a constitutionally thick / full upper lid (more fat / skin) that is stable across photos; others have a thin lid that only looks puffy on a given morning. A stable full lid is an identity trait; a one-morning puffiness is not.

**Grounded facts:**
- Eyelid skin is the thinnest and loosest skin on the body, so it is one of the first places fluid collects when lying flat overnight, and gravity clears it within an hour or two of standing (multiple ophthalmology / oculoplastic sources: Chow 2026; Skouteris; NH Eye Associates). Morning puffiness that settles by mid-morning is described as the strongest clue for simple fluid rather than disease.
- Salt, alcohol, crying, poor sleep, sleeping face-down, allergy and rubbing all worsen transient puffiness. Age weakens the orbital septum that holds fat back, so fat protrudes forward and creates persistent bags that do not change much day to day (NH Eye Associates; Skouteris). Oedema (fluid) appears suddenly / changes during the day, skin tight/shiny; bags (fat) are permanent, more visible looking up, and do not go away with creams/compresses (Skouteris).
- The fold/crease itself is affected: a puffy lid can hide a double fold (making a double-lid eye look single in that photo), and removing / reducing puffiness can reveal it. This is why §1.3 and §1.8 must be checked together — a "fold loss" in B may be a puffiness gain, not a fold change.

**What variation is normal for the same person.**
- **Time of day:** the single largest variation. Morning (just woken) vs midday can change upper-lid fullness visibly in the same person. A morning A vs a midday B will differ in puffiness without any identity change.
- **Sleep, salt, alcohol, crying, allergy:** all of the above can add puffiness for hours to a day or two. A crying / allergic A is not a baseline for lid thickness.
- **Expression / gaze:** looking up makes lower-lid bags more visible; looking down makes upper-lid fullness more visible; smiling pushes the lower lid up and can create a temporary under-eye fold.
- **Light:** top light casts a shadow in the lid–cheek junction and exaggerates bags; frontal soft light flattens them.
- **Age (long term):** progressive fat protrusion and skin laxity (dermatochalasis) increase fullness over years. Not a same-week change.

**What counts as drift from A.**
- **Stable trait change:** A consistently has a thin upper lid with a clearly visible lid platform and crease across multiple photos at different times of day, and B consistently has a thick, puffy upper lid that hides the platform — or vice versa. That is a lid-thickness drift.
- **Bag change:** A has no visible under-eye bag / a flat lid–cheek junction and B has a prominent bag / deep junction, or vice versa, in matched gaze (looking straight ahead) and matched time of day as far as known.
- **One-sided change:** A is symmetric in puffiness and B is puffy in one eye only (or vice versa) without a reason (e.g. crying on one side, a stye — which would be visible as redness/pain in real life, not in a generated image).
- **Not drift:** B is puffier than a midday A but matches a morning A; B's puffiness disappears in a second B photo taken in different light; the difference is only in the shadow under the eye, not in the lid volume itself.

**How to check side-by-side.**
1. Record time-of-day / state for A if known (morning / just woken / crying / allergy). If unknown, use multiple A photos at different times — the range across them is the baseline, not any single photo.
2. For each eye, in matched gaze (straight ahead, neutral): note upper-lid fullness (thin / medium / full — does the lid platform show? is the crease visible or hidden?), lower-lid fullness (flat / mild / bag), and the lid–cheek shadow (none / soft / deep).
3. Compare the **stable** component: if A varies from thin (midday) to full (morning), B should fall inside that same range. B falling outside A's own range on the full side, in a photo that is not a morning photo, is a drift candidate.
4. Check the crease at the same time: if B's fold is hidden, is it because the lid is puffy (§1.8) or because the fold is absent (§1.3)? Record which explanation fits B's lid volume.

### 1.9 (numbering note) — see §1.8 above for thickness/swelling; this section is the eye-asymmetry item

### 1.10 Eye asymmetry (left vs right eye)

**What it is.**
- Any stable difference between the person's two eyes: one eye slightly higher, larger, more open, more upturned, with a different fold height, a different lash density, or a different pupil size. Asymmetry is itself an identity trait — a perfectly symmetric B can look like a different person from an asymmetric A, even if each eye individually is "correct."
- Sub-types to record separately (do not collapse into "asymmetric Y/N"):
  - Height: one eye's centre / canthus sits higher.
  - Size / openness: one eye's vertical opening is larger.
  - Tilt: one eye more upturned than the other.
  - Fold: one eye double, the other single/low, or different fold heights.
  - Lash / lid: one eye puffier, or denser lashes on one side.

**Grounded facts:**
- Perfect symmetry is rarely found; mild asymmetry is so common that the person and others usually miss it (Thiesen et al. 2015 review, summarised in multiple secondary sources). A 3D study of 80 healthy young adults found measurable soft-tissue asymmetry in the group, concentrated in the middle/lower face; a larger 3D study of 748 Finnish adults also measured asymmetry across the face (summarised in Looksmaxxing / Facial Asymmetry guide).
- In a dentofacial clinic sample (1,460 patients, UNC — a clinic population, not the general public), ~34% had clinically apparent asymmetry; when present it most often involved the chin (74%), then the nose/midface (36%), and only rarely the upper face (5%) (Thiesen et al. 2015). That does **not** mean eye asymmetry is rare in the general public — it means visible upper-face asymmetry was uncommon in that clinic sample. Do not use 5% as a population rate.
- A non-clinical synthesis (NASAColab / Are Asymmetrical Faces Ugly?) gives a table of typical ranges and visibility thresholds: left–right eye height difference 0–1.5 mm typical, 2–3 mm visible/notable, >4 mm clinical concern; nasal deviation 0–2 mm typical, 3 mm visible. `[single-source synthesis — flag; the underlying studies are small (often 30–100 participants) and 2D photo, 3D scan and CT give different millimetre values for the same face, as the same source notes.]` Use these only as an order-of-magnitude sense that 1–2 mm of eye-height difference is ordinary, not as a threshold.
- Directional asymmetry also exists at population level: on average the face (mouth, nose, eyes) sits systematically to the left with respect to the axis through the ears (aurofacial asymmetry, Wikipedia / Facial symmetry). That is a population average, not a rule for any individual — an individual can be symmetric or asymmetric to the opposite side.

**What variation is normal for the same person.**
- **Pose is the main mimic:** yaw makes the far eye look smaller/higher; roll makes one eye look higher; pitch makes one eye's lid look more open. Most "asymmetry" in a single photo is pose. True asymmetry is the difference that **persists across photos in different poses** and, ideally, reverses side when the photo is mirrored.
- **Expression:** a unilateral smile, a wink, or a raised brow on one side creates temporary asymmetry. A photo where the person is mid-expression is not a baseline for stable asymmetry.
- **Fatigue / puffiness:** one eye can be puffier on a given morning (§1.8) — transient, not stable.
- **Gaze:** looking slightly to one side makes one iris more centred and the other more nasal — not an eye-size asymmetry.

**What counts as drift from A.**
- **Erasure:** A has a stable, visible asymmetry (e.g. left eye consistently slightly smaller / higher / with a lower fold than the right, across multiple photos) and B renders both eyes identical. The face will look "cleaned up" and less like A, even if each eye is plausible on its own.
- **Reversal:** A is asymmetric in one direction (e.g. right eye higher) and B is asymmetric in the opposite direction (left eye higher), after confirming neither photo is mirrored. This is a strong drift — it is the opposite face.
- **Invention:** A is symmetric (or only minimally asymmetric) across multiple photos and B introduces a clear one-sided difference (one eye larger, one fold higher, one lid puffier) with no pose explanation.
- **Exaggeration:** A has a subtle asymmetry (visible only on close inspection) and B makes it gross (one eye obviously half-closed, or a fold height difference that dominates the face).

**How to check side-by-side.**
1. Use at least two A photos in different poses (frontal + slight turn, or two frontals on different days). An asymmetry that appears in both, on the same side, is stable; one that appears in only one is pose or transient.
2. Level both images (pupil line horizontal). For each eye separately, record: height of the eye centre, vertical opening, tilt direction, fold height, and puffiness. Then record the **difference** (left minus right) for each measure, in words ("left eye slightly higher / slightly smaller opening / fold slightly lower").
3. Compare the difference pattern, not the absolute values: does B show the same side higher/smaller, the opposite side, or no difference?
4. Flip test: flip B horizontally and re-check. If the flipped B matches A's asymmetry direction, the original B was mirrored — record it as a flip issue, not an anatomical drift, but still a mismatch to fix.
5. Do not score asymmetry from a single three-quarter photo — yaw alone can create all of the above.

---

## PART II — NOSE

General anatomy note: the upper third of the nose is supported by nasal bones; the middle and lower thirds are shaped by cartilage (upper lateral, lower lateral, septal) and by the skin-soft-tissue envelope over them. The bridge runs from the root (sellion / radix, between the eyes) to the tip (pronasale). The alar base is the width across the nostrils at their widest point. Three structural variables account for most variation between noses: bridge profile (straight / convex / concave), tip rotation (upturned / downturned / neutral), and alar base width relative to the inner eye corners (Regenerative Health Center / Nose Types; PMC Nasal Analysis in Asians). A nose can be described more accurately as a list — "straight bridge, rounded tip, narrow nostrils" — than as a single type label (FaceCoda / Nose Types). There is no official catalogue of nose types (FaceCoda).

**Views needed:** no single view shows the whole nose. Frontal view shows width, tip shape and nostril width, but not bridge profile or tip rotation. Profile (side) view shows bridge line, tip rotation and projection, but not width. Basal (from below) view shows nostril shape/symmetry, columella and base triangle. If A is frontal-only, bridge height and tip rotation in B cannot be scored from A — mark them "no baseline in A" rather than guessing.

### 2.1 Nasal bridge — height and width

**What it is — two separate traits:**
- **Height / profile (side view):** how far the bridge projects from the face, and the shape of its dorsal line from root to tip — straight, convex (bows outward, a hump), or concave (dips inward, scooped). Height also includes the **radix** (root) height: a high radix makes the forehead continue into the nose in a straight line and the nose look long; a deep nasofrontal angle (low radix) makes the nose look short (PMC Nasal Analysis in Asians).
- **Width (frontal view):** how wide the bridge is across, read from the **dorsal aesthetic lines** — the two soft lines that run down the sides of the bridge. A narrow bridge has close, well-defined lines; a wide bridge has far-apart, flat lines. Width at the root, at the mid-bridge, and at the bony vault are not the same — record where the width is measured.

**Grounded numbers / canons — with conflicts:**
- **Root width:** the ideal / typical nasal root width is given as two-thirds of the alar base width or two-thirds of the intercanthal distance (PMC Nasal Analysis in Asians). Bony base width should be 70–80% of alar base width (Plastic Surgery Key / Rhinoplasty Consult; also Tanna: 75–80% of alar base). These are surgical ideals, not population measurements.
- **Body width:** the width of the body of the nose should be 80% of the width at the alar bases (Plastic Surgery Key / Filler Rhinoplasty) `[single-source for the 80% figure]`.
- **Radix position:** ideal vertical position of the nasion is between the supratarsal fold and the lash line of the upper eyelid in one source (PMC, citing Caucasian norms), and at or lower than the lower margin of the upper eyelid in forward gaze for the Asian nose in the same paper — **a population difference, not a disagreement about the same nose**. Do not apply one population's radix position to another person's A.
- **Profile:** a systematic review summarising a 1986 study of 123 White American females described nasal shape as straight / convex / concave (FaceCoda, citing the review). That is a shape vocabulary from a specific sample, not a universal distribution.
- **No settled millimetre height:** no source consulted gives a population mean for "bridge height in mm" that can be used as a target. Bridge height is normally described as a profile (straight/convex/concave) and as projection relative to nose length (see §2.4), not as an absolute height.

**What variation is normal for the same person.**
- **View:** bridge height is a profile trait — it cannot be judged from a frontal photo. A frontal B that "looks like a higher bridge" because of contouring / shadow is not a height change; a profile B is needed.
- **Light:** a shadow along one dorsal aesthetic line makes the bridge look narrower; frontal flat light makes it look wider and flatter; side light makes a hump cast a shadow and look larger. A low bridge can look high in side light and vice versa.
- **Expression / breathing:** the bridge itself does not move with expression (it is bone/cartilage), but smiling can widen the alar base and make the lower bridge look wider by comparison.
- **Age:** the nose continues to change slowly with age (tip droop, dorsal changes) over years — not between close-together photos.
- **Makeup contour:** contour lines painted on the bridge narrow its apparent width without changing anatomy. A contoured A is not a baseline for width.

**What counts as drift from A.**
- **Profile change (side view):** A has a straight bridge and B has a convex hump, or A has a concave/scooped bridge and B is straight, or A has a visible dorsal hump at the bone–cartilage junction and B has erased it (or invented one). This is a bridge-profile drift.
- **Height change:** A has a low, flat bridge (little projection, forehead-to-nose angle deep) and B has a high, projecting bridge (forehead continues straight into the nose), or vice versa, in matched profile view.
- **Width change (frontal view):** A's bridge is narrow with close dorsal lines and B's is wide and flat with far-apart lines, or vice versa, in matched lighting and without contour in either photo.
- **Root change:** A's radix is low/deep and B's radix is high (nose appears to start at the brow), or vice versa.

**How to check side-by-side.**
1. **Profile:** use side-view A and B, same side if possible, same head pitch. Trace the dorsal line from radix to tip in each. Label it straight / convex (hump — note where: upper / middle / at the junction) / concave (dip — note where). Drift = label change, or a hump appearing/disappearing at the same point.
2. **Frontal width:** in frontal A and B, trace the two dorsal aesthetic lines. Measure bridge width at the radix and at mid-bridge, each as a ratio to intercanthal distance (or to alar base width) in the same photo. Compare ratios, not pixels.
3. Check lighting: if the dorsal lines are invisible in one photo because of flat light, mark width "uncertain in this light" and use a second photo with side light if available.
4. Do not score bridge height from a frontal photo, and do not score bridge width from a profile photo.

### 2.2 Nose tip — shape (including rotation and projection)

**What it is.**
- The tip is the most prominent point of the nose (pronasale) and the lobule around it. It has several independent traits — do not collapse them into "pointy vs round":
  - **Shape / definition:** triangular and well-defined (two clear tip-defining points, a narrow domal arc) vs bulbous (rounded, ill-defined, wide) vs boxy (square and wide) vs pinched / narrow.
  - **Rotation:** which way the tip points — upturned (tip rotated up, more nostril shows from the side), downturned (tip droops toward the lip), or neutral. Measured clinically by the **nasolabial angle** — the angle between the upper lip and the columella (the strip between the nostrils).
  - **Projection:** how far the tip extends forward from the face, relative to nose length.
  - **Width:** the distance between the two tip-defining points.

**Grounded numbers — with conflicts:**
- **Tip configuration (10-7-5 method, PMC):** normal tip is triangular and well-defined, distinguished from bulbous (rounded, ill-defined) and boxy (square, wide). Anatomically, the nasal tip has an angle of divergence of 30°, a domal arc width of ≤4 mm, and a distance between tip-defining points of 5–6 mm. `[single-source (PMC 7159929, citing a surgical reference) for the 30° / 4 mm / 5–6 mm figures]` — these are surgical planning numbers, not a population survey.
- **Nasolabial angle — conflict:** one source (Regenerative Health Center) gives >95–100° in women / 90–95° in men as upturned; another (PSLScore / Nose Analysis) gives ideal 90–100° for men and 95–110° for women. The Face Report's analyser reads straight as ~90–115°. **Conflict:** the ranges overlap but the cut-offs for "upturned" differ by up to 10–15°. Do not use any one range as a threshold; use the qualitative direction (tip points up / neutral / down) in matched profile view.
- **Projection:** Goode's rule (most widely used, per Rhinology Online review): tip projection (from alar crease) should be 0.55–0.60 of nasal dorsal length. Crumley's 3-4-5 triangle: projection is 60% of nasal length (Plastic Surgery Key / Facial Analysis). Simons: tip projection should approximate upper-lip height. These are three different methods that give roughly similar but not identical ideals — they are ideals, not measurements of A.
- **Tip rotation vocabulary:** upturned / celestial (nasolabial angle above ~115° in the Face Report's tool reading), downturned / hawk (below ~90° in the same tool) — tool readings, not clinical cut-offs.

**What variation is normal for the same person.**
- **Head pitch — the dominant confounder:** tilting the head up rotates the tip up in the photo; tilting down rotates it down. A tip that looks upturned in a low-angle photo and downturned in a high-angle photo is the same tip. Only compare tip rotation in matched pitch (both photos taken at eye level, head level).
- **Smiling:** smiling raises the tip slightly and shortens the upper lip, increasing the nasolabial angle a little; a neutral A vs a smiling B will differ in tip rotation without anatomy changing.
- **Light / shadow:** the tip's definition (sharp vs soft) depends on the shadow under the tip and the highlight on the domes. Soft frontal light makes a defined tip look bulbous; side light makes a bulbous tip look more defined.
- **Skin thickness:** thick tip skin (see §2.6) blurs the tip-defining points and makes the tip look rounder; thin skin shows the cartilage points sharply. The same tip can look different if the skin is swollen (e.g. after crying, allergy, or in the morning).
- **Breathing:** flaring the nostrils on inspiration widens the tip base a little — transient.

**What counts as drift from A.**
- **Shape change:** A has a triangular, well-defined tip with two visible points and B has a bulbous, rounded, ill-defined tip (or a boxy/square tip), or vice versa, in matched lighting and pitch.
- **Rotation change:** A is upturned (nostrils clearly visible from the side, tip points up) and B is neutral/downturned (tip points down toward the lip), or vice versa, in matched pitch.
- **Projection change:** A has a tip that projects clearly forward from the face (long nose in profile) and B has a tip that sits close to the face (short / under-projected), or vice versa — judged as projection ÷ nose length in the same profile photo, not by absolute size.
- **Width change:** A's tip-defining points are close together (narrow tip) and B's are far apart (wide tip), or vice versa, in frontal view.

**How to check side-by-side.**
1. **Frontal (shape/width):** in frontal A and B, outline the tip lobule. Is it triangular / rounded / square? Are two tip-defining points visible, and how far apart are they relative to alar base width? Note any asymmetry in the two points (one higher than the other — see §2.5).
2. **Profile (rotation/projection):** in profile A and B at the same pitch, note tip direction (up / neutral / down) and whether the nostril / columella shows from the side. Estimate projection as tip-to-face distance ÷ nose length (nasion to tip) in the same photo and compare ratios.
3. **Basal (if available):** the base view shows the tip as the apex of the base triangle — a boxy tip makes the apex wide, a pinched tip makes it narrow.
4. If only a frontal A exists, do not score rotation or projection — mark "no profile baseline."

### 2.3 Nostrils — shape and size

**What it is.**
- The two openings at the base of the nose, seen from the front (as slits / shadows) and from below (basal view, where their true shape is visible). Traits:
  - **Shape:** teardrop / oval is the described ideal in surgical sources; round, long-narrow, short-wide, and slit-like are variants. The teardrop's long axis extends from base to apex, angled 30–45° toward the midline in one surgical source (Tanna) `[single-source for the 30–45° figure]`.
  - **Size:** how large the opening is — long/narrow vs short/wide, and how much of the opening is visible from the front.
  - **Alar flare / rim:** how much the outer wing (ala) flares outward, and the shape of the alar rim (ideal described as "gull in flight" — a gentle curve; retraction, notching or collapse are deformities in surgical language, not normal variants).
  - **Sill / floor:** the nostril sill (the floor of the opening) — visible vs hidden — affects how wide the base looks from the front.

**Grounded facts:**
- The 10-7-5 method (PMC) lists, for the basal view: nostril symmetry, long/narrow vs short/wide, nostril–tip ratio, concave vs convex ala. The ideal nostril–tip relationship is given as approximately 2:1, and the nostrils should be symmetric and teardrop-shaped with a long axis from base to apex (PMC / Plastic Surgery Key summary of the same method).
- The base of the nose, seen from below, should form a triangle (ideally close to equilateral, with the tip as the anterior vertex and the two alae as the lateral angles; columella-to-lobule ratio 2:1 in the same method). A very wide base makes the triangle trapezoidal; a very narrow base makes it acutely triangular (Looksmaxpedia / Nose shape; Plastic Surgery Key).
- A very round nostril visually increases the width of the base; a very long and narrow nostril often accompanies a more projected tip (Looksmaxpedia).

**What variation is normal for the same person.**
- **View — the dominant factor:** nostrils are barely visible from a straight frontal photo at eye level, clearly visible from below, and asymmetrically visible in a three-quarter view (the near nostril larger). A nostril that is "large" in a low-angle B and "small" in an eye-level A is a camera-angle difference, not a size difference.
- **Breathing / flaring:** inspiration, exertion, smiling and laughing flare the alae and widen the nostrils transiently; the shape must be observed at rest (Looksmaxpedia). A smiling B will have wider nostrils than a neutral A.
- **Light:** a shadow inside the nostril makes it look larger/darker; a highlight on the sill makes it look smaller. The dark opening is not the same as the anatomical opening — the rim is the boundary.
- **Congestion / cold:** a blocked nostril can look different for a day — not a baseline trait.

**What counts as drift from A.**
- **Shape change:** A has long, narrow, teardrop nostrils and B has short, round, wide nostrils (or vice versa), in matched basal / low-angle view at rest.
- **Size change:** A's nostrils are small slits barely visible from the front and B's are large openings clearly visible from the front, or vice versa, in matched angle and expression.
- **Flare change:** A's alae sit close to the face with little flare and B's flare widely outward (or vice versa), making the base look bottom-heavy in B.
- **Asymmetry change:** see §2.5 — one nostril larger / differently shaped in A and the pattern reversed or erased in B.

**How to check side-by-side.**
1. Prefer the basal (from-below) view if A has one; otherwise use a matched low-angle frontal view. Do not compare a basal A to a frontal B.
2. For each nostril, note shape (teardrop / oval / round / long-narrow / short-wide), long-axis direction (angled toward midline / vertical / angled outward), and size relative to the tip (nostril length ÷ tip width, or nostril area as a share of the base triangle).
3. Note alar flare: do the alae extend beyond the inner eye corners' vertical lines in frontal view? Do they flare outward or sit straight?
4. Check at rest: if either photo shows a smile / laugh / deep breath, mark nostril size "not at rest — not comparable" for that photo.

### 2.4 Nose length

**What it is.**
- The vertical length of the nose, normally measured as **nasion (n) to subnasale (sn)** — from the root (deepest point between the eyes / nasofrontal junction) to the base (junction of columella and upper lip). This is the "nose height" in anthropometry.
- It is judged **relative to the face**, not in millimetres: as a share of face height, of midface height, or of the lower face. A nose that is long on a long face can be proportionally average; the same absolute length on a short face is long.

**Grounded canons — with conflicts (these are ideals, not population means):**
- **Thirds:** the face is classically divided into equal vertical thirds (hairline–glabella, glabella–subnasale, subnasale–menton); the nose (glabella–subnasale, or nasion–subnasale in the redefined version) is one third of face height. Powell & Humphrey's redefinition (cited in Plastic Surgery Key) makes the middle third (nasion–subnasale) ~43% and the lower third ~57% of nasion-to-menton distance — **a different definition of "third" from the classical one**. Do not mix them.
- **Other canons:** the ideal nose length is given as three-quarters the length of the lower third (subnasale–menton) in one filler-rhinoplasty source; as 0.67× midfacial height in a literature review (Rhinology Online 2020); and as one third of facial height in another surgical source. **Conflict:** 0.67× midface, ¾× lower third, and ⅓ face height are different formulas that do not give the same length for the same face. They are competing aesthetic canons, not measurements. None of them is A's length.
- **Ethnic variation noted in the same sources:** the middle third (nasion–subnasale) is frequently longer than the lower third in Middle Eastern patients, and shorter in East Asian and African American patients (Plastic Surgery Key / Facial Analysis). A canon derived from one population cannot be used to judge another person's A.
- **Projection vs length:** nasal projection is ideally ~60% of nasal length (3-4-5 triangle, Crumley) or 0.55–0.60 of dorsal length (Goode) — see §2.2. Length and projection are separate; a nose can be long but under-projected, or short but over-projected.

**What variation is normal for the same person.**
- **Head pitch:** the dominant confounder. Tilting the head up foreshortens the nose (it looks short); tilting down lengthens it. A low camera angle (looking up at the face) shortens the nose; a high angle lengthens it.
- **Radix height:** a high radix makes the nose look longer because the forehead continues into it; a low radix makes it look shorter (PMC). This is part of length perception, not a separate length change.
- **Expression:** smiling shortens the visible nose a little (tip rises, upper lip shortens); a neutral face is the baseline.
- **Distance:** a close wide-angle photo enlarges the nose relative to the rest of the face and makes it look longer; a distant photo flattens it.

**What counts as drift from A.**
- In **matched pitch, distance and expression**, B's nose is visibly longer or shorter relative to the face than A's — e.g. A has a short nose (nose clearly less than one facial third, tip sits high above the lip) and B has a long nose (nose clearly more than one third, tip sits low, close to the lip), or vice versa.
- A length change that also changes the nose-to-mouth or nose-to-chin balance: the distance from nose base to lip / chin is a sensitive check — if B's nose is longer, the upper lip looks shorter by comparison.
- **Not drift:** a length difference that appears only in a photo taken from a different height / pitch, and disappears when pitch is matched.

**How to check side-by-side.**
1. Use frontal photos at the same pitch (head level, camera at eye level) and similar distance. Mark pitch for each photo (camera above / at / below eye level) before measuring.
2. Measure in each photo, in the same units: (a) nose length (nasion/sellion to subnasale), (b) face height (glabella to menton, or nasion to menton — use the same landmarks in both). Compute nose length ÷ face height for A and for B.
3. Also compute nose length ÷ lower-face height (subnasale to menton) as a second ratio — if both ratios move in the same direction, the length change is real; if they move in opposite directions, a landmark (e.g. chin position) is the problem, not the nose.
4. Cross-check in profile if available: profile nose length (nasion to tip along the dorsum) ÷ profile face height should move in the same direction as the frontal ratio. If frontal and profile disagree, pose is confounding the result.

### 2.5 Nose asymmetry

**What it is.**
- Any stable deviation of the nose from the facial midline, or any left–right difference in the nose itself:
  - **Dorsal deviation:** the bridge bends to one side — C-shaped, reverse-C, or S-shaped (bridge bends one way, tip the other).
  - **Tip deviation:** the tip points to one side while the bridge is straight.
  - **Columella / septal deviation:** the strip between the nostrils tilts or the base is off-centre.
  - **Alar / nostril asymmetry:** one ala flares more, one nostril is larger / differently shaped, one alar rim is higher.
- The nose sits at the geometric centre of the face, so even a small deviation is noticeable — more so than the same millimetres of asymmetry elsewhere.

**Grounded facts:**
- In the UNC dentofacial clinic sample (Thiesen et al. 2015, via secondary summaries), when asymmetry was present it involved the midface (nose / upper lip area) in 36% of cases — second to the chin (74%). Again, a clinic sample, not a population rate.
- A non-clinical synthesis (NASAColab) gives nasal deviation from midline as 0–2 mm typical, 3 mm visible/notable, >4 mm (with breathing obstruction) clinical concern. `[single-source synthesis — flag; same caveats as §1.10 about small samples and method differences.]`
- The 10-7-5 method lists symmetry / nasal deviation as a frontal-view item: midline, dorsal deviation, C-, reverse-C, or S-shaped deviation (PMC).
- **Directional note:** a slightly asymmetric nose is common; a perfectly straight nose is the exception, not the rule, in the same way as §1.10. The question is not "is it straight?" but "does B bend the same way as A?"

**What variation is normal for the same person.**
- **Yaw:** turning the head makes the nose tip appear to move toward the far cheek and the bridge appear to bend — a pose artefact. A nose that looks deviated in a three-quarter photo and straight in a frontal photo is not deviated.
- **Light:** a shadow on one side of the bridge makes that side look narrower and the bridge look bent toward the light. Side light is the worst for judging deviation.
- **Smiling:** a smile can pull the tip and alae to one side a little, especially if the smile itself is asymmetric.
- **Swelling / congestion:** one-sided swelling can make one ala look larger for a day.

**What counts as drift from A.**
- **Erasure:** A has a stable deviation (bridge bends left, tip points right, one nostril larger — visible in multiple frontal photos) and B renders the nose perfectly straight and symmetric.
- **Reversal:** A deviates to one side and B deviates to the opposite side (after confirming neither photo is mirrored).
- **Invention:** A is straight/symmetric across multiple frontals and B introduces a bend, a tip deviation, or a one-sided flare.
- **Change of pattern:** A is C-shaped (bridge and tip bend the same way) and B is S-shaped (bridge bends one way, tip the other), or vice versa.

**How to check side-by-side.**
1. Use frontal photos, head level, neutral expression, frontal or near-frontal light. Draw the facial midline (glabella → philtrum centre → chin centre) in each photo.
2. Mark where the nose sits relative to that line at three levels: radix, mid-bridge, tip, and columella/base. Note the direction and the level(s) at which deviation occurs.
3. Compare the pattern (which side, which level, C vs S), not just "deviated Y/N." A nose that deviates at the tip only in A should deviate at the tip only in B.
4. Also compare nostril/alar asymmetry in the same frontal photo: which nostril is larger / which ala flares more? The nostril pattern should match the deviation pattern (or be independent — record it separately if it is).
5. Flip test as in §1.10: if flipped B matches A, the issue is mirroring, not anatomy.

### 2.6 Nose skin — texture and pores

**What it is.**
- The surface quality of the skin over the nose, distinct from the nose's shape:
  - **Thickness:** thin skin shows the underlying cartilage/bone definition sharply; thick skin blurs it and makes the tip look rounder/softer. Thickness varies across the nose — thinnest over the upper bridge, thickest and most variable over the tip (Ottawa Rhinoplasty / Nasal Skin Thickness, summarising the skin-soft-tissue envelope literature).
  - **Pores:** the visible openings of pilosebaceous units (hair follicle + sebaceous gland). On the nose they are dense, active, and often visible as small dots, especially on the tip and alae.
  - **Shine / sebum:** the oily sheen from sebum, most prominent on the nose (T-zone).
  - **Texture:** smoothness vs roughness, fine lines, blackheads / sebaceous filaments, acne scarring, redness / vessels.
- **What pores are not:** pores do not open and close like doors; they look larger or smaller depending on oil, skin texture, and whether surrounding skin is firm or stretched (Acibadem Health Point / What Is Nose Pores?). A "large pore" in a photo is usually a pore + oil + shadow, not a larger anatomical hole.

**Grounded facts:**
- The lower third (tip/nostrils) has the thickest skin on the nose and the most variation between individuals, and is rich in sebaceous glands (Ottawa Rhinoplasty). The upper third has the thinnest skin. This is why tip definition is the least predictable part of the nose from shape alone — thick tip skin can hide a well-defined cartilage tip.
- Histology: the skin of the nose is characterised by "often conspicuously dilated openings of the ducts of many sebaceous follicles" and "gigantic sebaceous follicles" dominate histological sections (PubMed 999299, Histology and cytochemistry of human skin XXXVI — nose and lips).
- Pores are the openings of pilosebaceous units; on the nose these units are dense and active, so pores are easier to notice there than on drier areas (Acibadem). Sebaceous filaments — thin, normal columns of oil and skin cells lining every pore, most visible on the nose — are normal anatomy, not blackheads; blackheads are blocked pores whose contents darken by oxidation (Acibadem International / Sebaceous Filaments vs Blackheads).
- **Gland density number — single-source, low credibility, flag:** one commercial source (Alibaba / Sebum Mapping Explained) states the nose averages 500–600 sebaceous glands/cm² vs forehead 300–400/cm² and cheeks 100–200/cm², and that nasal pores are wider and more vertically oriented. `[single-source, commercial, no primary citation in the snippet — do not use the 500–600 figure as a fact; use only the qualitative point that nasal glands are denser/larger and closer to the surface, which is consistent with the rhinoplasty and histology sources above.]`
- **What was not found:** no source consulted gives a population norm for "pore size in mm" or a pore-count per nose, or a validated scale for nose skin texture. Texture is described qualitatively (thin/medium/thick, oily/dry, smooth/rough) in the surgical literature, not numerically.

**What variation is normal for the same person.**
- **Light — the dominant factor:** pores and texture are visible in hard, close, side light and in high-resolution close-ups; they disappear in soft frontal light, at normal portrait distance, and after any skin smoothing. A pore-free A in soft light is not "smooth-skinned"; a pore-visible B in hard light is not "rough-skinned."
- **Oil / shine over time:** sebum accumulates over hours — a morning photo can be matte and a midday photo shiny on the same nose. Heat, humidity and exertion increase shine.
- **Age / sun:** pore visibility increases with age and sun exposure (loss of firmness around the pore, more oil oxidation) — a slow change, not a same-week one.
- **Makeup / skincare:** foundation, powder and primer fill / cover pores; a made-up A cannot be the baseline for a bare B. Retouching / filters erase pores entirely — a retouched A is not a baseline at all.
- **Resolution:** pore detail is a high-frequency signal. At normal portrait resolution (face ~500 px tall), individual pores are not resolvable even in a real photo. Demanding pore-level match at that resolution is demanding something the reference itself does not contain.

**What counts as drift from A.**
- **Texture category change in matched light/resolution:** A has visibly thick, oily tip skin with prominent pores and a soft/rounded tip definition (because of that skin) across multiple close, hard-lit photos, and B has thin, smooth, matte, pore-free tip skin with sharp cartilage definition in the same lighting — or vice versa. The skin change and the tip-definition change go together; score them together.
- **Shine change:** A is consistently shiny on the nose (even in matte, powder-free photos) and B is consistently matte/dry, or vice versa, in matched lighting and time of day.
- **Pore pattern invention / erasure in close-up:** in a high-resolution close-up pair where pores should be visible in both, A shows a distinct pore pattern (e.g. prominent pores concentrated on the tip and alae, finer pores on the bridge) and B shows a uniform plastic-smooth nose with no pores at all, or B invents large, dark, regular "pores" (a dotted texture) that A never has. The latter — a regular dot grid — is a common generator artefact, not a pore pattern (real pores are irregular in size and spacing, and sebaceous filaments are uniform, flat, grey/tan dots — see above).
- **Scar / mark loss:** A has a visible scar, mole, vessel or persistent redness on the nose and B erases it in a close-up where it should be visible. That is a skin-mark drift, not a texture drift — record it separately if it occurs.
- **Not drift:** B is smoother than A because B is lower resolution, softer light, or further away; B is shinier because B is in warmer / more humid light; a single pore is visible in one photo and not in another.

**How to check side-by-side.**
1. Match the pair first: same distance band (close-up vs portrait), same lighting hardness/direction, same makeup state (bare vs foundation). If any of these differ, mark texture/pores "not comparable in this pair" and find a matched pair.
2. In a close-up (or the highest-resolution crop available), divide the nose into three zones — bridge, tip, alae — and note for each: skin thickness impression (thin = cartilage edges show / thick = soft, blurred), pore visibility (none / faint / prominent), pore distribution (tip+alae only / whole nose / bridge only), shine (matte / slight / shiny).
3. Compare zone by zone. A nose that is thick-tipped in A should be thick-tipped in B; a nose that is pore-prominent on the tip but fine on the bridge in A should show the same distribution in B.
4. Zoom test: if pores are not visible in A at 100% zoom, do not demand them in B. If they are visible in A at 100%, B at the same zoom and lighting should show a comparable irregular pore pattern — not a smooth surface and not a regular dot grid.
5. Do not score pores from a compressed / low-resolution image. Compression creates dot artefacts that look like pores and erases real ones.

---

## PART III — Combined check: eyes + nose together

Eyes and nose are not independent for identity: the nose width is judged against the inter-eye gap (§1.1 / §2.1), the radix height against the eyelid fold (§2.1), and the whole midface against the eye spacing. Check these cross-item ratios after scoring the items separately:

- **Alar base width ÷ intercanthal distance:** the canon says ≈1.0 (alar base ≈ intercanthal gap, = one facial fifth). In practice it varies by population — the same sources note alar base is often wider than intercanthal distance in some groups (Plastic Surgery Key / Facial Analysis). For A-vs-B, the question is only: does B keep A's ratio? If A is 1.2 and B is 0.9, the midface balance has changed even if nose width and eye spacing each look "normal" alone.
- **Nose length ÷ eye spacing, bridge width ÷ eye width:** same logic — compute the ratio in A, compute it in B, compare.
- **Radix vs fold:** a high radix + a high fold reads differently from a low radix + a low fold. If B changes one without the other, the upper midface will look off even if each item passes alone.
- **Asymmetry coherence:** if A's right eye is higher and the nose deviates to the right, B should keep that coherence. A B that fixes the eye but keeps the nose (or vice versa) has broken a pattern that was part of A's face.

**Order of work for a single A–B pair (suggested):**
1. Note pose, gaze, expression, light, makeup and flip state for A and for B. Mark items that are not comparable in this pair.
2. Score the category items first (fold single/double, iris colour category, bridge profile, tip shape, nostril shape) — these are the least confounded by light/pose and the most identity-relevant.
3. Score the ratio items (spacing, eye shape, tilt, nose length/width, tip projection) on levelled, scaled images.
4. Score the state items last (pupil size, puffiness, pores/shine) — these vary most within the same person and need matched light/time.
5. Score asymmetry last, across at least two A photos, not one.
6. Write the result as: for each item — A shows X, B shows Y, comparable Y/N, drift Y/N, and the reason (category / direction / ratio change, or "inside A's own range").

---

## Appendix A — Sources consulted (this round)

All URLs are copied verbatim from search results. Page content was not re-fetched beyond the search snippets unless noted; where a snippet was the only source, that is stated in the text as `[single-source]`.

**Eyes — spacing / fissure / tilt**
- Entokey, Developmental anomalies of the lids — https://entokey.com/developmental-anomalies-of-the-lids/
- StatPearls, Naso-Orbito-Ethmoid Fractures — https://www.statpearls.com/articlelibrary/viewarticle/25562/
- Ophthalmopedia, Telecanthus — https://www.ophtalmopedia.eu/wiki/Telecanthus
- Springer, Anthropometry of Eyelids (chapter preview) — https://link.springer.com/chapter/10.1007/978-1-4419-1788-1_35?error=cookies_not_supported&code=21f020ba-3006-45f9-adf6-865ac4f324c1
- PubMed, Anthropometry of Asian eyelids by age — https://pubmed.ncbi.nlm.nih.gov/18349663/
- KoreaMed, J Korean Soc Plast Reconstr Surg 1999;26(6):1131-1137 — https://koreamed.org/SearchBasic.php?RID=2119636
- SciELO, Morphometric Analysis of the Palpebral Fissure and Canthal Distance in Serbian Young Adults, Int. J. Morphol. 38(5):1381-1385, 2020 — https://www.scielo.cl/pdf/ijmorphol/v38n5/0717-9502-ijmorphol-38-05-1381.pdf
- ScienceDirect, Anatomy (Facial Plast Surg Clin N Am 2010) — https://www.sciencedirect.com/sdfe/pdf/download/eid/1-s2.0-S1064740610000684/first-page-pdf
- Daneshyari / Sand et al., Surgical Anatomy of the Eyelids, Facial Plast Surg Clin N Am 24 (2016) 89–95 — https://daneshyari.com/article/preview/4110528.pdf
- Vivid Clinic, Types of Eyes — https://vividclinic.net/types-of-eyes/
- TheFaceRating, Eye Shape Detector — https://thefacerating.com/tools/eye-shape-detector
- The Face Report, What Eye Shape Do I Have? — https://thefacereport.com/tools/eye-shape
- FacialBrief, Hunter Eyes / Eye Shape Chart — https://facialbrief.com/guides/hunter-eyes and https://facialbrief.com/guides/eye-shape-chart

**Eyelashes / eyelid fold**
- Wikipedia, Eyelash — https://en.wikipedia.org/wiki/Eyelashes
- Anatomy.co.uk, Eyelash — https://anatomy.co.uk/eyelash
- StatPearls / NCBI Bookshelf, Anatomy, Head and Neck: Eyelash — https://www.ncbi.nlm.nih.gov/sites/books/NBK537278/?report=printable
- ResearchGate, A study of normal eyelashes in Japanese individuals — https://www.researchgate.net/publication/273124224_A_study_of_normal_eyelashes_in_Japanese_individuals
- Plastic Surgery Key, Double-Eyelid Surgery: Nonincisional Suture Techniques — https://plasticsurgerykey.com/12-double-eyelid-surgery-nonincisional-suture-techniques/
- IOVS / ARVO, In vivo Measurements of Asian Upper Eyelids (2008 abstract) — https://iovs.arvojournals.org/article.aspx?articleid=2377741
- EyeWiki, Single Fold/Double Fold Lid Surgery — https://eyewiki.org/w/index.php?title=Single_Fold/Double_Fold_Lid_Surgery&diff=cur&oldid=90274
- EyeWiki, Asian Blepharoplasty (Double Eyelid Procedure) — https://eyewiki.org/w/index.php?title=Asian_Blepharoplasty_(Double_Eyelid_Procedure)&oldid=75116
- Thieme, Archives of Plastic Surgery, Principle and Mechanism of Double Eyelid Formation — https://www.thieme-connect.com/products/ejournals/html/10.1055/s-0042-1751100

**Pupil / iris / catchlight**
- Jovanović, Iris: physiological and pathological phenomena — https://drsandrajovanovic.rs/iris-physiological-and-pathological-phenomena/
- Opterio, Iris & Pupil Function for ABO — https://www.opterio.com/learn/iris-pupil-function-abo
- Wikipedia, Pupil — https://en.wikipedia.org/wiki/Pupil
- Vectree, Iris — https://vectree.io/pdf/c/iris
- Educated, Human eye — https://educated.space/article/human-eye
- Photography Icon, Catchlight — https://photographyicon.com/catchlight/
- Flashboards / Yaroflasher, Catchlight: Meaning, Film Examples & How to Light Eyes — https://flashboards.yaroflasher.com/learn/lighting/catchlight/

**Eyelid swelling / asymmetry**
- Chow, Puffy eyelids in the morning — https://drcatherinechow.com/journal/puffy-eyelids-in-the-morning-causes/
- Skouteris, Swollen Eyes: Causes and Treatment — https://skouteris.gr/en/swollen-eyes-causes/
- NH Eye Associates, Swollen & Puffy Eyelids — https://beta.nheyeassociates.com/swollen-eyelids/
- Eureka Health, Why Are My Eyelids Puffy — https://www.eurekahealth.com/resources/why-do-i-have-puffy-eyelids-en
- Wikipedia, Facial symmetry — https://en.wikipedia.org/wiki/Prima_copulism (URL as returned by search; the facial-symmetry article — note the returned URL slug does not match the title, so verify before citing elsewhere)
- Lookist, Asymmetrical Face: Is Facial Asymmetry Normal? — https://lookist.app/blog/asymmetrical-face
- NASAColab, Are Asymmetrical Faces Ugly? — https://www.nasacolab.org/are-asymmetrical-faces-ugly-the-measurement-science-behind-facial-symmetry-2270b6c8f3635da47830
- FaceStats, How to fix facial asymmetry — https://facestats.app/guides/how-to-fix-facial-asymmetry
- Looksmaxxing.space, Facial Asymmetry: What's Normal and What Helps — https://looksmaxxing.space/courses/facial-asymmetry

**Nose**
- PMC, Nasal Analysis and Anatomy: Anthropometric Proportional Assessment in Asians — https://pmc.ncbi.nlm.nih.gov/articles/PMC4656173/
- PMC, Evidence-based Nasal Analysis for Rhinoplasty: The 10-7-5 Method — https://pmc.ncbi.nlm.nih.gov/articles/PMC7159929/
- Plastic Surgery Key, Facial Analysis of the Rhinoplasty Patient — https://plasticsurgerykey.com/31-facial-analysis-of-the-rhinoplasty-patient/
- Plastic Surgery Key, The Rhinoplasty Consult (14.1.3 Nasofacial Proportions) — https://plasticsurgerykey.com/14-the-rhinoplasty-consult/
- Plastic Surgery Key, Nose / Filler Rhinoplasty — https://plasticsurgerykey.com/nose/
- Rhinology Online, What is the perfect nose? Lesson learnt from the literature (2020) — https://www.rhinologyonline.org/Rhinology_online_issues/manuscript_65.pdf
- Regenerative Health Center, Nose Types: How to Identify Your Nose Shape — https://regenerativehealthcenterlp.com/nose-types/
- The Face Report, Nose Shapes: Types Chart — https://thefacereport.com/guides/nose-shapes
- FaceCoda, Nose Types: Roman, Button, Upturned and Other Common Shapes — https://facecoda.com/blog/nose-types
- Looksmaxpedia, Nose shape and proportions — https://www.looksmaxpedia.com/en/encyclopedia/nose
- Tanna, Nasal Analysis — https://www.neiltanna.com/face/rhinoplasty/nasal-analysis/
- PSLScore, Nose Analysis: Proportions, Angles, and What Makes an Ideal Nose Shape — https://pslscore.com/blog/nose-analysis-guide
- Ottawa Rhinoplasty, How Nasal Skin Thickness Affects Rhinoplasty Results — https://ottawarhinoplasty.ca/skin-thickness-rhinoplasty/
- Acibadem Health Point, What Is Nose Pores? A Complete Medical Guide — https://www.acibademhealthpoint.com/blog/what-is-nose-pores-a-complete-medical-guide/
- Acibadem International, Sebaceous Filaments vs Blackheads — https://acibademinternational.com/blog/sebaceous-filaments-vs-blackheads-the-difference-and-why-squeezing-backfires/
- PubMed, Histology and cytochemistry of human skin XXXVI. The nose and lips — https://pubmed.ncbi.nlm.nih.gov/999299/
- Alibaba, Why Does My Nose Get Shiny While My Forehead Stays Matte — https://www.alibaba.com/product-insights/why-does-my-nose-get-shiny-while-my-forehead-stays-matte-sebum-mapping-explained.html

## Appendix B — Conflicts and gaps kept open (do not resolve by picking one side)

1. **Intercanthal distance:** 30–31 mm (StatPearls / telecanthus canon) vs ~38.4 mm (Korean adult study) vs 29–36 mm (sex-stratified review). Likely a landmark/method difference (inner vs outer), but not proven from snippets — do not use any as a target.
2. **Palpebral fissure vertical height:** 8.0 mm (Korean) vs 9–10 mm (surgical summaries) vs up to 12 mm (Farkas compilation). Population / measurement-point differences; no single normal.
3. **Canthal tilt / upturned cut-off:** population means 5.6–8.8° vs tool cut-offs +1.8° (FacialBrief) vs +8° (TheFaceRating). Tool definitions are not clinical thresholds.
4. **Eye-shape ratio cut-offs:** round ≥0.34 (TheFaceRating) vs ≥0.36 (FacialBrief); almond bands differ. Both are tool definitions.
5. **Eyelash counts:** lower lid 75–80 (StatPearls) vs 50–75 (Anatomy.co.uk); upper 90–160 vs 100–150. Counting methods differ.
6. **Pupil range:** lower bound 1.5 mm vs 2 mm; upper bound 8 mm vs >8 mm / 9 mm at age 15. Depends on light, age, arousal.
7. **Nasolabial angle / upturned:** 95–100° (women) in one source vs 95–110° in another; Face Report tool reads straight as 90–115°. No settled cut-off.
8. **Nose-length canons:** ⅓ face height vs 0.67× midfacial height vs ¾× lower third. Competing aesthetic canons, not measurements.
9. **Nose gland density 500–600/cm²:** single commercial source, no primary citation — not used as a fact.
10. **No validated drift threshold:** no source consulted gives a numeric A-vs-B identity threshold for any item in this file. All drift judgements in this draft are category / direction / within-photo-ratio judgements, not millimetre thresholds.
11. **Gaps with no usable source in this round:** a population norm for pore size/count; a quantitative scale for fold depth (vs height); a quantitative scale for eyelid thickness; a validated measure for catchlight "correctness" beyond clock position/shape consistency. These are recorded as qualitative checks only.

## Appendix C — One-page per-item checklist (copy for a single A–B pair)

| Item | A shows | B shows | Comparable? (pose/light/expression/makeup) | Drift? | Reason |
|---|---|---|---|---|---|
| 1.1 Inter-eye spacing (gap ÷ eye width) | | | | | |
| 1.2 Lashes — upper length / density / curl | | | | | |
| 1.2 Lashes — lower length / density / curl | | | | | |
| 1.3 Fold — single / low / double; height; depth; shape | | | | | |
| 1.4 Pupil — size (÷ iris, matched light) | | | | | |
| 1.4 Pupil — position / gaze (camera-looking) | | | | | |
| 1.4 Highlight — clock / shape / size / count, per eye | | | | | |
| 1.5 Iris — base colour, centre/edge, limbal ring, pattern/spot | | | | | |
| 1.6 Eye shape — H÷W, round/almond/long, sclera above/below | | | | | |
| 1.7 Corners — tilt direction, magnitude (levelled) | | | | | |
| 1.8 Lid thickness / swelling — upper fullness, lower bags | | | | | |
| 1.10 Eye asymmetry — which side higher/smaller/different fold | | | | | |
| 2.1 Bridge — profile straight/convex/concave; height; width | | | | | |
| 2.2 Tip — shape (triangular/bulbous/boxy), rotation, projection, width | | | | | |
| 2.3 Nostrils — shape, size, flare (at rest, matched view) | | | | | |
| 2.4 Nose length — ÷ face height, ÷ lower-face height | | | | | |
| 2.5 Nose asymmetry — deviation side/level, C vs S, nostril pattern | | | | | |
| 2.6 Nose skin — thickness by zone, pores, shine | | | | | |
| Cross: alar base ÷ intercanthal; radix vs fold; asymmetry coherence | | | | | |

*End of draft.*


---

# SUPPLEMENT — Round 2b: walk the previous rounds again, comparing real people one by one
## Date: 2026-12-02. Theory only. No image generation. No pornographic media downloaded.

## S1. What this supplement is, and what it is not

The user added a method for this round: go online, find real people, compare
one by one as reference; browse all the websites found in the previous rounds
(the 100-site list, the worldwide 203-site batch, and all other sites in the
learning files), one by one; walk the whole previous-round learning process
again — same methods, same flow — but now for eyes and nose.

This supplement records that walk, and the details it added to the draft above.
It does **not** rewrite the draft above. Where the walk corrects the draft,
the correction is stated explicitly in §S4, with the old wording quoted.

### S1.1 Method, as used in the previous rounds (recovered from the files)
- Site by site, in list order, no sampling: each site gets VERIFIED (page opened
  and read) or search-only (snippet only, e.g. browser.open 429 / login wall),
  with price/stock dated to the crawl day.
- Two-source rule: a detail is promoted only when two independent sources agree;
  single-source items are flagged `[single-source]` and never promoted to a
  template rule.
- Conflicts are kept as conflicts, not merged by averaging.
- No number is invented. Unmeasured items stay unmeasured (cf. learning-queue
  Q1–Q4: spool mm, peep width, red-stripe thickness, vamp depth — all closed
  as unfindable, not re-hunted without a new source type).
- Theory only in this round: no image generation, no downloads of pornographic
  media, no logins, no accounts.

### S1.2 Inventory audit (done this round, by script, before browsing)
- Files in `~/workspace/custom-skills/realistic-stiletto-heels/references/`:
  41 `.md` files.
- URL mentions across those files: **1,728**. Distinct URLs: **1,266**.
  Distinct domains: **703**.
- Per-file URL counts include: `100-learning-sites.md` 100,
  `worldwide-alt-sites-batch.md` 292, `face-and-foot-realism.md` 116,
  site-batches 01–10 totalling ~600 mentions, round-batches A–F ~238,
  sync-110 batches 01–11 ~400, silent5 batches ~20.
- The inventory list was saved to `/tmp/eyes-nose-site-inventory.txt`
  (1,266 distinct URLs, sorted) so the walk is auditable.

### S1.3 Honest scope limit — what was actually walked live, and what was not
- I read the batch files' own site-by-site verdicts in full. Those files
  **are** the record of the previous walk: each site already carries a
  VERIFIED / search-only verdict, a date (2026-12-02), and the fact extracted
  (or the negative result). Re-reading them is how the previous process is
  walked again without pretending the earlier work did not happen.
- I re-opened a stratified live subset and re-searched the face-specific
  literature (see §S2–S3). I did **not** individually re-open all 1,266 URLs
  live in this turn. That is not feasible in one subagent turn: a single
  index page (SSENSE designer list) already returns ~892 lines of text, and
  the browser service rate-limited further opens with HTTP 429 during this
  walk (see §S2.3). Claiming all 1,266 were re-opened would be false.
  The gap is: live re-verification of every URL, and visual inspection of
  model photos. The parent can commission that as a multi-agent sweep if
  wanted; this supplement is the face-specific layer on top of the existing
  walk, not a replacement for it.
- **Text-fetch limit, stated plainly:** `browser.open` returns page *text*
  only. It does not show me the model photographs on a shopping page, so I
  cannot visually compare one real model's eyes/nose against another's from
  these sites. "Compare real people one by one" is therefore done here in
  the only form a text-only agent can do honestly:
  (a) published anthropometric studies that measured real people one by one
  (Farkas international study, Malay/Chinese 3D photogrammetry, Saudi
  rhinoplasty cohorts, pupillometry studies — §S3);
  (b) textual descriptions of named, published cases / traits where a source
  describes them in words (heterochromia counts, anisocoria counts);
  (c) the sites' own text (product copy, reviews, forum posts) where it
  describes a real wearer's face or fit — which, for shoe sites, is almost
  never (see §S2).
- No real private person is named or diagnosed in this supplement. Public
  figures named in sources (e.g. heterochromia lists) are not repeated here
  as evidence, because a press list is not a measurement.

## S2. Site-by-site walk — what the previous-round sites yield for eyes and nose

### S2.1 The 100-site list (references/100-learning-sites.md), in order
Walked by reading the list + the site-batch files that already worked each
group (site-batch-01 to -10), plus live re-checks noted below.

- **1–20 Brand official sites** (Louboutin, Jimmy Choo, Manolo Blahnik,
  Gianvito Rossi, Stuart Weitzman, Sergio Rossi, Valentino, YSL, Gucci,
  Prada, Casadei, Aquazzura, Le Silla, Rene Caovilla, Mach & Mach, Amina
  Muaddi, Bottega Veneta, Miu Miu, Versace, Alexandre Birman).
  Yield for eyes/nose: **none in text**. Brand sites are shoe-first:
  product name, heel height, material, price, "Made in Italy". Model faces,
  where a campaign photo exists, are not described in the fetched text, and
  no eye/nose measurement appears. This is a finding, not an omission:
  brand copy cannot be a face reference. It can only confirm that the
  *shoe* in the photo is a real product (e.g. Very Privé 120, So Kate 120),
  which matters for dating a photo, not for reading a face.
- **21–40 Department / shopping** (Farfetch, Net-a-Porter, SSENSE, MyTheresa,
  Nordstrom, Saks, Bergdorf, Neiman Marcus, Harrods, Selfridges,
  MatchesFashion, LuisaViaRoma, Shopbop, Revolve, Macy's, Bloomingdale's,
  Zalando, ASOS, EGO, Public Desire).
  Live re-checks this round:
  - Farfetch Very Privé 120 (exact URL from the worldwide batch):
    VERIFIED again 2026-12-02. Text is shoe-only: black, calf patent,
    stiletto, peep toe, platform, $490, GOOD condition. "Image 1 of 7"
    is listed but no face is described. Yield for eyes/nose: none.
  - Nordstrom Lady Z Peep Toe Pump (exact URL from the batch): VERIFIED
    again 2026-12-02. Text is shoe-only: 120 mm, Everlasting Red Sole,
    padded footbed, runs small, $1,345, 1 review (ratings-only, no text).
    Yield for eyes/nose: none.
  - SSENSE Christian Louboutin designer page: opened, returned a ~892-line
    designer index (A–Y brand list). No product, no model, no face.
    Yield for eyes/nose: none. (Also a cost lesson: index pages are the
    worst text-fetch value in this walk; product pages are the only
    useful ones, and even those are shoe-only.)
  - Net-a-Porter and MyTheresa product URLs I tried this round returned
    HTTP 404. **That was my error, not the sites': I constructed product
    slugs that do not exist; they were not in the inventory.** I do not
    cite those 404s as evidence about either site, and I did not retry
    them. Correct product URLs must come from search results, as the
    previous rounds did.
- **41–50 Resale** (Vestiaire, RealReal, StockX, eBay, Poshmark, Depop,
  Etsy, 1stDibs, Rebag, Fashionphile).
  Yield for eyes/nose: none in text. Listings are shoe condition, size,
  price, seller location. The one face-relevant note is negative: seller
  photos are usually shoe-only / feet-only, so even a visual check would
  rarely show a face. Poshmark "Customer photos" exist as a section
  (seen on Nordstrom) but carry no face description in text.
- **51–60 Forums / community** (r/HighHeels, r/Shoes,
  r/femalefashionadvice, r/Heels, The Fashion Spot, PurseForum,
  Crossdresser Heaven, Shoeaholics, High Heels Forum, FetLife).
  Yield for eyes/nose: none directly, with two indirect notes.
  (a) PurseForum Very Privé threads (already VERIFIED in the worldwide
  batch) discuss peep-toe squeeze, toe sticking out, platform comfort —
  foot/fit text, not face text. (b) FetLife is login-walled (already
  recorded as CLOSED for measurements in learning-queue Q37); no face
  text was obtained, and none was sought by logging in.
- **61–70 Social** (Instagram, TikTok, Facebook, X, Pinterest, Threads,
  Snapchat, Tumblr, Flickr, LinkedIn).
  Yield for eyes/nose in text fetch: none. These are login/app-walled for
  the content that would matter (a model's face in a post). The previous
  rounds already downgraded Reddit/X/Instagram to "needs live browser /
  app" (learning-queue Q11). That downgrade stands. I did not attempt to
  log in, and I did not download any media from them.
- **71–80 Video** (YouTube, Vimeo, Dailymotion, Twitch, Bilibili, Douyin,
  Kuaishou, Weibo, Xiaohongshu, Zhihu).
  Yield for eyes/nose in text fetch: titles only (e.g. YouTube "Walking
  in a Classic Italian High Heels 120mm" — title only, no transcript,
  no face description, already recorded as such in the worldwide batch).
  Video is the one source type that *could* show a real person's face
  moving (pupil, blink, fold in motion), but text fetch cannot watch it.
  Gap, recorded honestly: a video watch-through is a live-browser / viewing
  task, not a text-fetch task.
- **81–90 Chinese shopping / content** (Taobao, Tmall, JD, Pinduoduo, Dewu,
  Goofish, Vip, Suning, Dangdang, Meituan).
  Yield for eyes/nose: none. Listings are shoe specs (heel cm, platform,
  size chart). The worldwide batch already records all five attempted
  opens in this group as browser.open 429 (search-snippet only).
- **91–100 Shoemaking / review / encyclopedia** (Shoemaking Forum,
  Cordwainer, LegitGrails, Coveti, Diffsense, LxryNow, Maigoo, Tongqin,
  Wikipedia High-heeled shoe, Google).
  Yield for eyes/nose: none, except Wikipedia's general anatomy pages,
  which are not in this group for the face. LegitGrails / Coveti /
  Diffsense are authentication guides (sole stamp, stitching) — useful
  for dating a shoe in a photo, not for reading a face.

### S2.2 The worldwide 203-site batch (references/worldwide-alt-sites-batch.md)
Walked by reading the batch file in full (sections 1–8, sites 1–107 in the
portion read; the file's own header records 203 sites, 29 countries, 17
parallel researchers, 2026-12-02). Section-by-section face yield:

- **§1 Europe (14 sites: Selfridges, Brown Thomas, Farfetch, Vestiaire FR,
  Anjaliesa, Maison Ernest, Identità, Vintage Bar, Editorialist, ARHC,
  Zalando DE, JoliCloset, Osmose, Dione Couture).** Shoe-only text
  (heel mm, platform, price, fit). One face-adjacent note: Anjaliesa is a
  named individual blogger writing in the first person about her own feet
  ("Own pair 37.5 EU", "Nike 38 EU → heels 37.5 EU") — a real person, but
  the text is about her feet/shoe size, not her eyes/nose. No face data.
- **§2 Japan / Korea (16 sites: Louboutin EU/APAC, Rakuten RILLA/Belinda/
  DECILITER/Pleaser, Mercari, Rakuma, Trefac, ALLU, Qoo10, au PAY, Musinsa,
  Modique, KREAM, 11st, Shopconti).** Shoe-only. Negative results are
  themselves the record (Yahoo Auctions Japan: spam mirrors only; Naver
  Blog/Cafe: no usable review found; ZOZOTOWN: heel not given). No face data.
- **§3 Brazil / Latin America / India (12 sites: Dafiti, Zattini, Marisa,
  Le Bianco, Nordstrom/Neiman/ModeSens, Desertcart, Natya, Slikk/GNIST,
  Wiaps, Heraldo/Mercado Libre, Myntra/Flipkart/Nykaa/Tata CLiQ, other
  Brazil leads).** Shoe-only. Le Bianco's "feels like 9cm" (12 cm heel +
  3 cm platform) is the clearest effective-pitch statement in the batch —
  a foot-comfort fact, not a face fact. No face data.
- **§4 Shoemaking books / last libraries / 3D lasts (14 sources: Manolo
  Archives, Tebbutt 1895, Shoemakers Academy, Golding, I Can Make Shoes,
  Valevro, Cults3D, Printables, ChinaShoe, EPO patent, Wikipedia Patent
  leather, OESH, Xingzirain, So Kate APAC/Harrods).** No face data. The
  Manolo Archives note (last scaled from EU 37, heel scales up to 14% by
  size) is a last fact. The EPO patent's "stiletto tip <1 cm" is a heel fact.
- **§5 Foot biomechanics / podiatry (13 sources: MDPI, Snow 1992,
  Speksnijder 2005, JFAR toe-box 2013, Jacobs 2019, Tanigawa 2025,
  Barkema 2012, Titchenal 2015, Błażkiewicz 2024, Chen 2020, heel-base
  study, Shang 2020, Michigan Foot Doctors, Vertex Podiatry).** No face
  data, but method-relevant: these are the batch's best example of
  real-person measurement done right — named samples (n=10–45), named
  instruments (F-Scan, ultrasound), and an explicit "120 mm remains
  extrapolation, not measured" verdict. The face draft should be held to
  the same standard: where a number is extrapolated, say so (see §S4).
- **§6 Forums / social alternatives (13 sites: Avantelle, Anjaliesa,
  FashionForward, FeminizationSecrets, Susan's Place, PurseForum, Neiman
  Lady Fanny, Transbeauté, Amenzia, YouTube, Shoecup, Anja Liesa Lady
  Peep, Reddit directories).** Shoe/walking text only. Avantelle is the
  batch's best 120 mm gait source (ball-first, 4–6 short wears). No face data.
- **§7 US / Canada (14 sites: Louboutin US, Neiman, Farfetch US/CA,
  Nordstrom Naked Wolfe, Saks Retrofête, PurseForum, Poshmark, Vestiaire
  US, Macy's Bandolino, Editorialist, Rakipsiz, Anjaliesa So Kate, Arno/
  Shopconti, eBay US).** Shoe-only. Two cautions carry over as method:
  (a) Arno/Shopconti share verbatim text — mirrored dropship, do not
  count as two sources; (b) Macy's Bandolino does **not** confirm 120 mm
  (no heel height in snippet) — do not use as a ≥120 mm source. The
  face equivalent: a face claim repeated verbatim on two mirrored sites
  is one source, not two.
- **§8 China / Hong Kong / Taiwan (11 sites: 1688, Louboutin APAC HK,
  Louboutin EU, Farfetch CN, Shopee TW Tata, Ruten EFP, Ruten patent,
  Shopee TW LANA, UDN/PChome Messa, + further sites beyond the portion
  re-read).** Shoe-only, all search-snippet only (browser.open 429 for
  all five attempted). No face data.

### S2.3 Live re-checks attempted this round, and their outcomes
- Farfetch Very Privé 120 — VERIFIED (shoe-only, §S2.1).
- Nordstrom Lady Z — VERIFIED (shoe-only, §S2.1).
- SSENSE designer index — opened, no face/product content (§S2.1).
- Net-a-Porter / MyTheresa guessed product URLs — HTTP 404, my
  construction error, not evidence (§S2.1). Not retried.
- Avantelle 120 mm walk guide + FashionForward peep-toe fit article
  (exact URLs from the worldwide batch) — browser.open returned HTTP 429
  (rate limit, 3 attempts exhausted) during this walk. Outcome **unknown**:
  I do not claim they were re-verified, and I do not claim they failed.
  Their earlier VERIFIED verdicts (2026-12-02, worldwide batch) stand
  un-changed. Per the runtime instruction, I did not repeat those opens.
- **Net conclusion of the site walk for eyes/nose:** the 100 + 203 sites
  are a shoe corpus, not a face corpus. They are the right place to find
  *real people wearing the shoe* (models, reviewers, forum posters), but
  their *text* contains no eye/nose description. Any face comparison that
  claims to be "from Farfetch / Nordstrom / Instagram" without a visual
  inspection step is inventing the comparison. The real-person face
  evidence therefore had to come from the published measurement
  literature in §S3 — which is where the previous rounds' own
  face-and-foot file already pointed (ArcFace calibration on A↔A pairs,
  Farkas anthropometry).

### S2.4 Other learning files walked (read in full or in relevant part)
- `face-and-foot-realism.md` — the fused face+foot branch. Its §1.6
  (ArcFace thresholds conflict 0.28–0.85; calibrate A↔A ceiling and
  A↔other floor first) and §0 (95% by F1–F8 item check + F15 blind check,
  never by an ArcFace number) are the governing rules for this supplement.
  Nothing in this supplement overrides them.
- `learning-log.md`, `learning-queue.md` (Q1–Q52), `iteration-plan.md`,
  round-batches A–F (Rounds 3–50), site-batches 01–10, sync-110 batches
  01–11, silent5 batches 01–05 — read for method (headings + queue
  entries). Face-relevant queue items carried forward: Q39 (ArcFace
  threshold unresolved), Q40 (adapter choice untested), Q41 (ReActor
  128×128 ceiling), Q45 (95% has no numeric harness), Q22
  (one-variable-at-a-time face rule, proposal only). None of these is
  closed by this supplement.
- `heel-anatomy.md`, `prompt-templates.md`, `kind-test-matrix.md` —
  shoe files; no face content added or changed by this supplement.

## S3. Real-person comparisons, one by one — what the literature adds

Each comparison below is a real group of real people measured one by one,
not a single ideal face. "Comparison" means: the same trait measured in
two groups, or in the same people under two conditions, and the difference
(or lack of it) recorded. Where the source is a clinic / rhinoplasty-seeking
sample, that is stated — clinic rates are not population rates.

### S3.1 Comparison 1 — The neoclassical canons fail in real people (eyes + nose together)
- **Source:** Farkas et al., International Anthropometric Study of Facial
  Morphology in Various Ethnic Groups/Races (1,470 healthy subjects,
  18–30 y, 750 male / 720 female; 53.1% European Caucasian; Middle East,
  Asian and African groups). Via Academia.edu copy of the paper.
  - Orbital regions "exhibited the greatest variations" vs North American
    White norms. Nose heights and widths "contrasted sharply": nose "very
    or extremely significantly wide" in both sexes of Asian and Black
    ethnic groups vs NAW. Among Caucasians, nose height differed
    significantly in three groups (one shorter, two greater). Middle
    Eastern groups: nose width identical to NAW but height significantly
    greater.
  - The study is described by its own authors as "clearly preliminary in
    nature and extent" (small samples per group, investigators working
    separately). `[single-source for the study's own caveat wording as
    quoted here; the study itself is the source]`
- **Independent replication of the failure, different population:**
  Saudi Arabian young adults (168 dental students, 20–24 y, caliper
  measurements; Springer / Head & Face Medicine).
  - Facial thirds were **not** equal (p < 0.0001). 91.4% of males and 88%
    of females had a larger lower third than middle third.
  - Orbital canon (intercanthal = eye fissure length): most frequent
    variation was a **wider intercanthal distance than eye fissure length**
    (55.9% of males, 74.7% of females).
  - Orbito-nasal canon (intercanthal = nasal width): most frequent
    variation was a **wider nasal width than intercanthal distance**
    (92% of males, 56% of females).
  - Conclusion in the paper: the three neoclassical canons "could not be
    validated" in this cohort; aesthetic goals should respect ethnic
    variation.
- **What this adds to the draft (§1.1, §2.1, §2.4):** the draft already
  says "do not judge B against a canon." These two studies are the
  evidence for that rule, with real counts: in one healthy, aesthetically
  pleasing young-adult sample, the canon fails for the *majority* on
  both eye and nose canons. A B that matches a canon but not A is still
  drift; a B that matches A but not a canon is not drift. This also
  sharpens §1.1: the "gap = one eye width" rule is a canon, not a
  measurement — in the Saudi sample the gap is *usually wider* than one
  eye width.

### S3.2 Comparison 2 — Same label, different faces: Malays vs Chinese (eyelid + spacing)
- **Source:** Ting et al. 2017, "The Prevalence of Double Eyelid and the
  3D Measurement of Orbital Soft Tissue in Malays and Chinese" (103 Malay
  + 97 Chinese volunteers in Malaysia; indirect 3D photogrammetry).
  - Double eyelid on **both** eyes: **all** Malays (100%), **70.1%** of
    Chinese in this sample.
  - Mean pretarsal skin height: Malays 3.99 mm, Chinese 2.29 mm.
  - Mean upper eyelid crease height: Malays 8.33 mm, Chinese 4.91 mm.
  - Intercanthal distance: Chinese 35.85 mm (wider), Malays 34.21 mm.
  - Interpupillary distance: Chinese 62.85 mm (narrower), Malays 64.04 mm.
  - Authors' conclusion: "significant differences in the prevalence of
    double eyelid and periorbital tissue measurements between the Malays
    and Chinese."
- **What this adds to the draft (§1.1, §1.3):** (a) a second, independent
  intercanthal range (34–36 mm) that sits *between* the draft's conflicting
  30–31 mm and ~38 mm values — the conflict in Appendix B item 1 is
  therefore not a two-way tie but a spread across populations/methods,
  and it stays unresolved; (b) two groups both routinely labelled "Asian"
  differ by 30 percentage points in double-eyelid prevalence and by
  ~3.4 mm in mean crease height. Any prompt or check that writes "Asian
  eyelid" as one trait is wrong. Record the person's own fold, not the
  group label. (c) Note the internal pattern: the group with the wider
  intercanthal distance has the *narrower* interpupillary distance —
  inner-canthal gap and pupil distance move independently, so §1.1's
  instruction to score them separately is necessary, not pedantic.

### S3.3 Comparison 3 — Double-eyelid prevalence: the range widens, and why
- **Sources (kept as a conflict, not merged):**
  - Wikipedia / East Asian blepharoplasty (citing Mikamo and others):
    naturally occurring upper eyelid creases in East Asian women range
    **41% in Koreans to 70–83% in Chinese and Japanese**; Mikamo recorded
    82–83% of Japanese women as having the double-eyelid appearance.
  - Plastic Surgery Key / Double-Eyelid Surgery (incisional): "generally
    agreed that ~50% of Asians are born with naturally occurring upper
    eyelid creases. However … well-defined double eyelids are present in
    only ~10% of Asian men and 33% of Asian women." Crease height in
    East Asians 6–8 mm (female), slightly lower in males. Epicanthal
    folds in 50–80% of South Koreans; caruncle/lacrimal lake not overtly
    visible in 70% of eyelids because of the fold.
  - Science4School summary (secondary, no primary survey of its own):
    crease present in ~80–90% in European/African populations, "below
    20%" across much of East/Southeast Asia in one framing, but its own
    table gives East Asian ancestry 15–50% — **internally inconsistent
    with the 41–83% range above**, because studies define "crease"
    differently (any visible fold incl. faint/intermittent vs clearly
    defined crease in a standardised photograph). `[single-source for the
    15–50% table; treat as a definitional warning, not a prevalence fact]`
  - Modified Z-Epicanthoplasty paper (Park, 475 Korean American patients):
    epicanthal fold present at 3–6 months' gestation in 100% of both
    Asian and non-Asian groups; in non-Asians it persists in only 2–5%
    of the general population; in Asians incidence ranges **40–90%**.
    "The majority of the East Asian population has type 2 or 3 medial
    epicanthal folds."
- **What this adds to the draft (§1.3):** the draft's "~50% of people of
  Asian descent do not have a crease" (EyeWiki) is one point in a
  41–83% (women, by country) / ~50% (both sexes, loose definition) /
  15–50% (strict photographic definition) spread. The spread is the
  finding: prevalence depends on (i) country, (ii) sex, (iii) whether a
  faint/low/intermittent crease counts. For A↔B, the only definition that
  matters is the one applied identically to A and B: "visible crease
  when the eye is open, in a frontal photo, looking at camera." Also add:
  **epicanthal fold is a separate item from the crease** — a person can
  have a double fold *and* an epicanthal fold (Park: inner-type double
  eyelid, crease ~3–5 mm above the lash margin, fold follows the
  epicanthal curve; outer-type, crease ~7–10 mm, runs parallel to the
  lash margin). The draft's infold/on-fold/outfold vocabulary (§1.3)
  should be checked against the epicanthal fold, not instead of it.
  **New sub-item for the checklist:** epicanthal fold present/absent,
  and whether it covers the caruncle/lacrimal lake. If A has a fold
  covering the inner corner and B shows a bare pink caruncle, that is
  drift even if the crease height matches.

### S3.4 Comparison 4 — One monolid, one double eyelid: a real, common asymmetry
- **Sources:**
  - BiologyInsights summary: "Having one monolid and one double eyelid
    is not rare… plastic surgeons and ophthalmologists see it routinely."
    Mechanism: levator-to-skin fibrous attachments need not develop
    identically on both sides; small differences in soft tissue, fat pad
    or insertion point produce a fold on one lid and none on the other.
    A 3D photogrammetry study in Caucasian populations measured mean
    absolute L–R crease-height difference **~0.65 mm in women, ~0.90 mm
    in men** (average — "plenty of individuals had even larger
    differences"). A survey classifying 485 eyes from 247 participants
    found ten distinct upper-eyelid shapes. `[single-source summary —
    the underlying studies are named but not independently re-fetched
    here; treat the 0.65/0.90 mm figures as provisional]`
  - Optifold (commercial, but summarising a 2024 3D photo study):
    "crease height varied more between the left and right side than any
    other measurement taken" around the eyes; a crease can come and go
    on one side with sleep/puffiness; sleeping on one side makes that
    side puffier and its crease show later or not at all.
    `[single-source, commercial source — flag]`
  - AB Plastic Surgery Korea / Wave Plastic Surgery (clinic sources):
    uneven eyes are "very common", mild asymmetry normal; causes listed
    as ptosis, different crease heights, brow position, uneven fat/volume,
    eyeball position. A crease that disappears with fatigue / fluid
    retention is described as common.
- **What this adds to the draft (§1.3, §1.10):** the draft already says
  "do not average the two eyes." These sources give it a number and a
  mechanism: mean L–R crease difference under 1 mm is *average*, so a
  B that renders both creases exactly equal is rendering an idealised
  face, not A — unless A's own photos show equal creases. Conversely, a
  one-monolid/one-double A is not a "defect" to be fixed by symmetrising;
  it is the person's fold pattern, and §1.10's "erasure" drift applies
  with full force. Also add a **time-of-day note**: if A was photographed
  in the morning (puffy side) and B in the afternoon, a crease that
  "appears" in B may be a time effect, not a fold change — check A's
  afternoon photos before scoring.

### S3.5 Comparison 5 — Pupils: same person, different sizes, in both eyes and between eyes
- **Correction to the draft (§1.4) — stated explicitly.** The draft said:
  "A pupil that is different in size between B's two eyes when A's pupils
  are equal (anisocoria in B only) is a drift / error flag — in real life,
  unequal pupils in the same person at the same moment are called
  anisocoria and are uncommon as a stable trait."
  That wording is too strong and is corrected here: **transient**
  anisocoria is common; **stable, all-lighting, all-session** anisocoria
  is uncommon. The distinction matters for scoring a single photo pair.
- **Sources (real people, photographed one by one):**
  - Lam et al. 1987 (PubMed 3605282): 128 normal subjects, pupils
    photographed in dim light, morning and afternoon, for five
    consecutive days. **52/128 (41%)** had anisocoria ≥0.4 mm at one time
    or another during the five days, but only **4/128 (3%)** had unequal
    pupils ≥0.4 mm in **all ten** photography sessions. At any given
    examination, a fairly constant **19% (24/128)** showed ≥0.4 mm.
    Prevalence did not vary with time of day, day to day, or week to
    week, nor with sex, age, or iris colour.
  - Steck / Rickmann pupillometry (PMC 5757963, 126 healthy subjects):
    **23.8%** anisocoria (≥0.4 mm) in photopic conditions; **43.1%** in
    scotopic and in low mesopic; **47.1%** in high mesopic. ~73% showed
    anisocoria in at least one light setting; only ~8% in every light
    setting. Raising the cut-off to ≥0.6 mm reduced "in every setting"
    to almost zero — prevalence is cut-off-dependent.
  - PMC 9307830 (195 participants, four lighting levels): 3.1% high
    photopic, 5.6% low photopic, 12.8% high mesopic, 17.4% low mesopic.
    Literature range quoted there: **8–43.1%**, "depending on the
    definition of anisocoria, level of illumination and measurement
    method."
  - Stanford neuro-ophthalmology summary: physiologic anisocoria is
    typically ≤0.6 mm; a difference ≥1.0 mm is rare; the degree "may
    change from day to day or even from hour to hour." MedlinePlus:
    slight differences in up to 1 in 5 healthy people, usually <0.5 mm,
    up to 1 mm.
- **What this changes in the check (§1.4):** (a) Do **not** score pupil
  asymmetry from a single A–B pair. A one-off 0.4–0.6 mm difference in
  B is inside the normal transient range. (b) Score it only if B's
  asymmetry is **large (≥1 mm by within-photo ratio), in the same
  direction across two or more B photos, in matched light**, while A's
  pupils are equal across multiple photos in the same light. (c) The
  same logic applies to absolute pupil size: the draft is right that
  size needs matched light, and these studies add that even the
  *difference between the two eyes* needs matched light — anisocoria
  prevalence roughly doubles from bright to dim light in the same people.

### S3.6 Comparison 6 — Iris colour: same iris, different colour in different photos
- **Sources:**
  - Iris Analyzer (guide): "A photograph does not record an abstract,
    permanent color label. It records the light reflected from your iris,
    then the camera interprets that signal." Warm indoor light makes
    gold/amber/brown more prominent; cool shade makes grey/blue/green
    read more strongly; white balance, exposure, HDR, phone processing
    all shift the recorded colour; pupil size changes how much of each
    iris zone is visible. Advice: "Compare zones, not one average
    swatch" — inner zone vs outer zone separately.
  - The Touring Eye (iris photography): "A hazel eye may look brown
    indoors, green outdoors, amber in sunlight, and much lighter in
    flash photography. A brown eye may appear dark brown in normal life
    but show amber, honey, copper or golden tones when photographed
    closely." Blue eyes: "pale blue in one image, grey-blue in another
    and almost turquoise in a third" — flash direction, ambient light,
    reflections from clothing, white balance, eye angle, moisture, and
    pupil/iris/sclera contrast all contribute. Macro/flash reveals
    radial fibres, limbal rings, crypts and tone shifts "usually hidden"
    in everyday lighting.
  - Science4School (hazel subtypes, secondary): hazel is "a scattering
    effect layered over a small amount of melanin", roughly half the
    melanin of brown eyes, mostly in a ring around the pupil; the border
    between inner ring and outer zone (width/sharpness of the lipochrome
    band) explains most subtype differences. In bright daylight the
    pupil constricts and the golden ring becomes more obvious; in dim
    light the pupil widens and pushes the ring outward, so the eye can
    look almost brown. `[single-source for the five-subtype scheme and
    the 30–50% / 50–70% ring-coverage figures — do not use those
    percentages as measurements]`
- **What this adds to the draft (§1.5):** the draft already warns that
  light shifts apparent colour. These sources make the warning
  operational: (a) judge colour **by zone** (inner ring vs outer ring
  vs limbal ring) in matched light, not by a single colour name for the
  whole iris; (b) a hazel/blue eye is *expected* to change name between
  indoor, outdoor and flash photos — a name change across those
  conditions is not drift; a name change in the *same* condition is;
  (c) macro/flash B will show fibres and rings that a normal-light A
  does not show — that is a capture difference, not an invented pattern,
  unless the pattern contradicts A's zones (e.g. B shows a gold centre
  where A in flash also shows none).

### S3.7 Comparison 7 — Heterochromia: how rare "different-coloured eyes" really is
- **Sources (two direct counts, ~50 years apart, agreeing):**
  - Stelzer, Vienna (in-person examination, 25,346 people, ages 1–80):
    complete + non-pathological heterochromia **0.063%**.
  - West Point study (J Optometry, 2021; 11,111 cadet yearbook portraits,
    face-detection + non-expert flagging + optometrist confirmation):
    **7 confirmed complete cases, 0.063%**, 95% CI ~0.028–0.133%.
    Authors note the estimate may be conservative (a portrait can hide
    subtle cases). Stelzer's all-types figure for the same Vienna sample
    was 0.256%.
  - Versus the shorthand: Reader's Digest / ScienceInsights quote
    "less than 1%" / "about 1%"; Avortas gives complete ~0.01%,
    sectoral ~0.1%, central ~1%; ColorWithLeo gives complete ~0.2%,
    sectoral ~1%, central with limbal ring ~6%. **Conflict, kept as a
    conflict:** the direct counts (0.063% complete) are the strongest
    evidence; the larger figures mix in central/sectoral patterns and,
    for central heterochromia, overlap with hazel (see below).
  - Central heterochromia has **no agreed boundary with hazel**: both
    describe a gold/brown zone around the pupil inside a greener/greyer
    outer ring; "the call is made by eye" (Avortas / EyeColorRarity).
    "One person can look centrally heterochromic in one photo and
    plainly hazel in the next." (Avortas)
  - Eye-colour frequencies quoted alongside (Reader's Digest, secondary):
    brown 70–80%, blue 8–10%, hazel and amber 5% each, grey 3%, green 2%.
    `[single-source for that exact split; the draft's earlier "~79% brown"
    figure is consistent with it, but neither is a census]`
- **What this adds to the draft (§1.5):** (a) complete heterochromia
  (two eyes different colours) is ~1 in 1,600 by direct count, not
  ~1 in 100 — if A has it, it is an extremely strong identity marker
  and B must keep it; if A does not have it, B must not invent it, and
  a B that invents it has made a ~1-in-1,600 error, not a subtle one.
  (b) Central heterochromia / hazel is a **judgement call, not a
  measurement** — do not score it as a binary pass/fail. Score the
  inner-ring width/sharpness and the outer-zone colour separately, in
  matched light (§S3.6). (c) Sectoral heterochromia (a wedge/patch):
  Stelzer noted patches usually sat in the **lower half** of the iris —
  a positional detail worth recording if A has one (clock position +
  upper/lower half), because a generator that moves the patch has
  changed the marker even if it keeps "a patch".

### S3.8 Comparison 8 — Nose deviation: common in clinic samples, not a population rate
- **Sources — all rhinoplasty-seeking samples, stated as such:**
  - Frontiers in Surgery 2024 (293 participants, Saudi Arabia, ages
    15–54, seeking rhinoplasty): dorsal hump 59.0% most prevalent,
    followed by **external nasal deviation 54.6%**. Males more prone
    to deviation (65.6%); decreased tip rotation more common in
    females (40.6%); broad tip more prevalent in females (35.2%).
  - Second Saudi cohort (310 seeking rhinoplasty): external deviation
    **55.5%**, broad dorsum 36.1%, dorsal hump 57.7%. Males 2.15× odds
    of deviation; broad tip less likely in males (OR 0.33).
  - Alharethy et al. (248 Saudi patients, via ResearchGate figure):
    broad dorsum 65.7%, bulbous tip 62.1%, **deviation 60.5%**.
    Deviation more frequent in males (69% vs 53.3%, OR 1.95); males
    also more likely under-projected tip (OR 3.6) and asymmetric tip
    definition (OR 2.65).
  - Aesthetic Surgery Journal (76 primary rhinoplasty patients, 12-month
    review): **68% deviated nasal bones, 46% deviated nasal tips, 70%
    asymmetric midfaces, 36% deviated chins**. Only 9% reported prior
    nasal trauma. Nasal bones most commonly deviated toward the side of
    midface hypoplasia (53%); tip most commonly deviated contralateral
    to septal deviation (59%). Authors' conclusion: deviation is
    "primarily driven by asymmetric facial growth rather than … nasal
    trauma." Also: "As many as 85% to 97% of patients presenting for
    rhinoplasty have measurable facial asymmetry" (cited there).
- **What this adds to the draft (§2.5):** the draft's single-source
  synthesis (0–2 mm typical, 3 mm visible) is now backed by a pattern,
  but the pattern is **not a population rate**: 55–68% deviation is the
  rate *among people seeking rhinoplasty*, who are selected for having
  a nose they want changed. Do **not** quote "55% of people have a
  deviated nose." The usable additions are qualitative and structural:
  (a) deviation is usually a growth asymmetry, not a trauma souvenir —
  so a deviated A is a stable trait, not a one-photo artefact, and B
  should keep its direction; (b) bone deviation and tip deviation
  commonly point in **different** directions (tip contralateral to
  septum in 59%) — so §2.5's instruction to record deviation *per
  level* (radix / mid-bridge / tip / columella) is necessary: a B that
  bends the whole nose one way has not matched an A whose bridge bends
  one way and whose tip bends the other (S-shape); (c) males show
  deviation more often than females in these cohorts — a group
  tendency, not a rule for any individual A.

### S3.9 Comparison 9 — Nose skin: skin thickness vs soft-tissue envelope, and who has thicker skin
- **Correction to the draft (§2.6) — stated explicitly.** The draft said
  the lower third (tip) "has the thickest skin on the nose." That is
  true for **skin** (epidermis + dermis), but the **soft-tissue envelope**
  (skin + subcutaneous fat/muscle) measured by MRI is thickest at the
  **nasion** and thinnest at the **rhinion**. The two statements measure
  different things and must not be merged.
- **Sources:**
  - Soft Tissue Thickness Variations of the Nose: Radiological Study
    (MRI, 325 patients, 11 landmarks): "Soft tissue was thickest at the
    nasion and thinnest at the rhinion." Significantly thicker in males
    at supratip, tip, nasal bones, upper lateral cartilages and alar
    lobules; thicker in females at the rhinion. "Average thickness …
    increases with age except the rhinion." "The STT is variable over
    different parts of the framework. Gender and age influence the STT."
    Thinning over the rhinion and columella, thickening at tip/supratip,
    is corroborated across the cited literature in that paper.
  - Predicting Nasal Soft Tissue Envelope Thickness (Ann Otol Rhinol
    Laryngol 2021;130(1):60–66, via ResearchGate): visual predictors of
    a **thicker** envelope — more sebaceous skin, telangiectasias,
    higher Fitzpatrick skin type, male sex, higher BMI. Predictors of a
    **thinner** envelope — increased visibility of tip cartilages,
    freckles, lower Fitzpatrick type, female sex, lower BMI. "Presently
    lacks validated tools" — the model is a correlation, not a
    measurement device. `[single-source for the predictor list as a set]`
  - McGraw Hill / AccessDermatologyDxRx, Nose (Facial Flap Surgery):
    three skin zones — **Type I**: bridge/upper nose, thin, nonsebaceous,
    mobile; **Type II**: alae/distal nose, thicker, sebaceous;
    **Type III**: nares, columella, soft triangle, thin, less sebaceous,
    relatively immobile. "They do not exist in a predictable location
    and transition variably. Some individuals have thin, mobile type I
    skin on the majority of the nose, while others — particularly older
    men — have a thick sebaceous quality of almost all of the nasal skin."
- **What this adds to the draft (§2.6):** (a) score skin thickness
  **by zone** (bridge / tip / alae / columella), not as one "thick vs
  thin nose" label — a person can have thin bridge skin and thick tip
  skin, and the zone boundaries vary between people; (b) sex and age
  are real predictors (male + older = thicker distal nose on average),
  so a B that gives a young woman's nose the thick, sebaceous, blurred
  tip of an older man's nose has changed the skin, not just the shape;
  (c) the visible predictors (sebaceous shine, telangiectasias, freckles,
  visible tip cartilage) are themselves checkable in a photo — if A
  shows visible tip cartilage points (thin skin) and B shows a smooth,
  blurred tip (thick skin), that is a skin drift even if the tip outline
  matches; (d) **still unmeasured:** no source in this round gives a
  pore size/count in mm, or a validated thickness scale from a photo.
  §2.6 stays qualitative. The draft's Appendix B gap 11 ("no population
  norm for pore size/count") is confirmed, not closed.
- **Pore-visibility note, carried from the draft and unchanged:**
  pores look larger/smaller with oil, texture and surrounding firmness,
  not by opening/closing. The new zone model explains *where* that
  matters: Type II (alae/distal) is where pores are dense and visible;
  Type I (bridge) is where they are fine. A B that puts prominent pores
  evenly across the whole nose has the distribution wrong even if the
  average pore size is right.

### S3.10 Comparison 10 — Real-person A↔A: the ceiling that decides drift
- **Method point, from face-and-foot-realism.md §1.6, applied per item:**
  no drift judgement in this file is complete without an A↔A ceiling —
  two real photos of the *same* person, in similar pose/light, scored on
  the same item. The studies above give three concrete ceilings:
  - Pupil asymmetry: same person, 10 sessions over 5 days — 41% show
    ≥0.4 mm at least once, 3% in all sessions (Lam). Ceiling: a pupil
    difference that appears in *one* A photo is not a trait.
  - Crease: same person, morning vs afternoon — a crease can appear /
    disappear on one side with puffiness/sleep side (Optifold / Wave).
    Ceiling: a fold difference that appears in only one A photo is not
    a trait.
  - Iris colour: same iris, indoor vs outdoor vs flash — brown/green/
    amber/blue-grey readings all occur (Touring Eye / Iris Analyzer).
    Ceiling: a colour-name change across lighting conditions is not a trait.
- **Rule added to the checklist (Appendix C):** for each item, record
  "A↔A range (across ≥2 photos of A)" before recording "B vs A". If
  only one A photo exists, write "A↔A range unknown — single photo" and
  treat every state item (pupil size, puffiness, pores/shine, nostril
  flare) as **uncertain**, not as pass/fail. Category items (fold
  single/double, iris base colour family, bridge profile, tip shape)
  can still be scored from one good A photo, because they are stable
  across the ceilings above.

## S4. Corrections and additions to the draft (numbered, so the parent can merge)

| # | Draft location | Old wording / gap | Correction / addition (this supplement) |
|---|---|---|---|
| C1 | §1.1, §2.1, §2.4 (canons) | "Rule of thumb … about equal to one eye width" stated without population evidence | Add S3.1: in a healthy Saudi sample the orbital canon fails for the majority (gap wider than fissure in 55.9% M / 74.7% F; nasal wider than gap in 92% M / 56% F); thirds not equal (p<0.0001). Canon is not a measurement. |
| C2 | §1.1 Appendix B item 1 | Intercanthal conflict 30–31 vs ~38 mm, two-way | Add a third point: Malay 34.21 mm / Chinese 35.85 mm (Ting 2017, 3D). The conflict is a spread, still unresolved. Do not pick a value. |
| C3 | §1.3 (double eyelid) | "~50% of people of Asian descent do not have a crease" as the single figure | Replace with the spread in S3.3: 41% Koreans to 70–83% Chinese/Japanese women (Wikipedia/Mikamo); ~50% both sexes loose definition; well-defined only ~10% Asian men / 33% women (Plastic Surgery Key); strict photographic definition lower. Definition decides the number. |
| C4 | §1.3 (new sub-item) | Epicanthal fold mentioned only inside infold/on-fold/outfold | Add as its own check: epicanthal fold present/absent; covers caruncle/lacrimal lake Y/N; inner-type crease 3–5 mm vs outer-type 7–10 mm (Park). Fold 40–90% in Asians, 2–5% in non-Asians. |
| C5 | §1.3, §1.10 | "Do not average the two eyes" without a number | Add S3.4: mean L–R crease-height difference 0.65 mm (women) / 0.90 mm (men) is *average* (3D photogrammetry, single-source summary); one-monolid/one-double is not rare. Equal creases in B are not automatically correct. |
| C6 | §1.4 (pupil asymmetry) | "Unequal pupils … uncommon as a stable trait" — too strong, implies any asymmetry is drift | **Corrected** in S3.5: transient anisocoria ≥0.4 mm in 19% at any exam, 41% at least once in 5 days, 3% in all sessions (Lam 1987); 8–43.1% range by definition/light. Score asymmetry only if large (≥1 mm ratio), same direction, repeated, matched light. |
| C7 | §1.5 (iris colour) | Light shifts colour (general warning) | Operationalised in S3.6: judge by zone (inner/outer/limbal), matched light; hazel/blue name changes across indoor/outdoor/flash are expected, not drift. |
| C8 | §1.5 (heterochromia) | "Uncommon" without a number | Add S3.7: complete heterochromia 0.063% by two direct counts 50 years apart (Stelzer 25,346; West Point 11,111, CI 0.028–0.133%). "<1% / 1%" shorthand overstates it. Central vs hazel: no agreed boundary — score ring width/sharpness, not a binary label. Sectoral patch usually lower half of iris (Stelzer). |
| C9 | §2.5 (nose asymmetry) | Single-source synthesis 0–2 mm typical / 3 mm visible | Add S3.8: clinic rates 54.6–60.5% deviation / 68% deviated bones / 46% deviated tips **among rhinoplasty seekers only** — do not quote as population rates. Structural addition: bone and tip commonly deviate in different directions (tip contralateral to septum 59%); record per level. Growth, not trauma, is the usual driver (9% prior trauma in one series). |
| C10 | §2.6 (nose skin) | "Lower third has the thickest skin" stated without distinguishing skin from envelope | **Corrected** in S3.9: skin thickest at tip; soft-tissue envelope thickest at nasion, thinnest at rhinion (MRI, n=325). Add three-zone model (Type I bridge thin/nonsebaceous, Type II alae/distal thick/sebaceous, Type III columella thin) and sex/age predictors (male/older/higher BMI/sebaceous = thicker). Pore size/count in mm: still unmeasured — gap confirmed, not closed. |
| C11 | Appendix C checklist | No A↔A column | Add S3.10: record "A↔A range (≥2 photos)" per item first; single-photo A → state items uncertain. |
| C12 | §1.1 (spacing) | Gap and IPD scored together in places | Add S3.2: Malay vs Chinese — wider intercanthal (35.85 vs 34.21) with *narrower* IPD (62.85 vs 64.04). Score gap and IPD separately, always. |

## S5. What is still unmeasured after this walk (do not re-hunt without a new source type)
1. A numeric A↔B drift threshold for any eye/nose item. No source found.
   The draft's category/direction/ratio rule stands.
2. Pore size/count in mm; a validated fold-depth scale; a validated
   eyelid-thickness scale; a validated catchlight-correctness measure
   beyond clock/shape/count consistency. All still qualitative.
3. A visual, photo-by-photo comparison of named real models from the
   100/203 sites. Text fetch cannot do it; it needs a viewing agent
   (live browser / image inspection) and a named set of model photos.
   The shoe sites' text will not supply it.
4. Live re-verification of all 1,266 URLs, and of the login-walled
   social/video sites (Instagram, TikTok, Douyin, Weibo, Xiaohongshu,
   Zhihu, JD reviews, FetLife). Already recorded as needing live
   browser/app in learning-queue Q11; this round hit the same wall
   (browser.open 429 on two exact-URL re-checks).
5. Double-eyelid prevalence by country/sex under one shared definition.
   The spread (41–83% vs 15–50%) is definitional; a new count needs a
   stated definition first.
6. Nasal deviation prevalence in the *general* population (not clinic
   samples). The 54–68% figures are clinic-selected and must not be
   generalised.

## S6. Sources added in this supplement (verbatim URLs from search/open results)
- Farkas et al., International Anthropometric Study — https://www.academia.edu/27080453/International_Anthropometric_Study_of_Facial_Morphology_in_Various_Ethnic_Groups_Races
- Saudi neoclassical canons — https://link.springer.com/article/10.1186/s13005-015-0064-y
- Ting et al. 2017, double eyelid Malays/Chinese (PMC5665901) — https://rcastoragev2.blob.core.windows.net/539cdc1c669ebada4a7f963cf8026d1f/PMC5665901.pdf
- Wikipedia, East Asian blepharoplasty — https://en.wikipedia.org/wiki/Asian_blepharoplasty
- Plastic Surgery Key, Double-Eyelid Surgery: Incisional Techniques — https://plasticsurgerykey.com/13-double-eyelid-surgery-incisional-techniques/
- Park, Modified Z-Epicanthoplasty (Academia.edu) — https://www.academia.edu/97872855/Modified_Z_Epicanthoplasty_in_the_Asian_Eyelid
- Science4School, How Common Are Double Eyelids? — https://www.science4school.com/how-common-are-double-eyelids-a-complete-anatomical-and-statistical-breakdown-7eb00002f8d92a89b8f6
- BiologyInsights, One Monolid and One Double Eyelid — https://biologyinsights.com/is-it-rare-to-have-one-monolid-and-one-double-eyelid/
- Optifold, Uneven Eyelids — https://opti-fold.com/blogs/science/uneven-eyelids
- AB Plastic Surgery Korea, Uneven Eyes — https://abplasticsurgerykorea.com/ab-blog/uneven-eyes-5-common-causes-and-the-most-effective-ways-to-correct-them
- Lam et al. 1987, prevalence of simple anisocoria — https://pubmed.ncbi.nlm.nih.gov/3605282/
- Physiologic anisocoria under various lighting (PMC5757963) — https://pmc.ncbi.nlm.nih.gov/articles/PMC5757963/
- Pupillary dynamics in physiological anisocoria (PMC9307830) — https://pmc.ncbi.nlm.nih.gov/articles/PMC9307830/
- Stanford, Physiologic Anisocoria — https://neuro-ophthalmology.stanford.edu/2016/12/neuro-ophthalmology-question-of-the-week-physiologic-anisocoria/
- MedlinePlus, Anisocoria — https://medlineplus.gov/ency/article/003314.htm
- Iris Analyzer, Why Eye Color Looks Different in Photos — https://irisanalyzer.com/guides/why-eye-color-looks-different-in-photos
- The Touring Eye, Iris Photos Explained — https://thetouringeye.com/are-you-sure-thats-my-eye-iris-photos-explained/?utm_source=rss&utm_medium=rss&utm_campaign=are-you-sure-thats-my-eye-iris-photos-explained
- The Touring Eye, Blue Eyes — https://thetouringeye.com/10-fascinating-facts-about-blue-eyes-you-probably-didnt-know/
- Science4School, Hazel Eye Subtypes — https://www.science4school.com/are-there-different-types-of-hazel-eyes-five-subtypes-and-what-sets-them-apart-4c0ab30f755a4e30e2c4
- Reader's Digest, Heterochromia — https://www.rd.com/article/different-colored-eyes/
- ScienceInsights, Heterochromia — https://scienceinsights.org/how-rare-are-heterochromia-eyes-types-causes-more/
- Avortas, How Rare Is Heterochromia? — https://www.avortas.com/rarest-heterochromia/
- EyeColorRarity, Heterochromia — https://eyecolorrarity.com/eye-colors/heterochromia
- Frontiers in Surgery 2024, nasal deformities Saudi cohort — https://www.frontiersin.org/journals/surgery/articles/10.3389/fsurg.2024.1426170/full
- Estimation model, nasal deformities Saudi cohort (PubMed 41538532) — https://pubmed.ncbi.nlm.nih.gov/41538532/
- Aesthetic Surgery Journal, Nasal Deviation and Facial Asymmetry — https://academic.oup.com/asj/article/44/11/1149/7687726
- Predicting Nasal Soft Tissue Envelope Thickness (ResearchGate) — https://www.researchgate.net/publication/342692224_Predicting_Nasal_Soft_Tissue_Envelope_Thickness_for_Rhinoplasty_A_Model_Based_on_Visual_Examination_of_the_Nose
- Soft Tissue Thickness Variations of the Nose (ResearchGate) — https://www.researchgate.net/publication/338958407_Soft_Tissue_Thickness_Variations_of_the_Nose_A_Radiological_Study
- McGraw Hill, Nose — Facial Flap Surgery — https://dermatology.mhmedical.com/content.aspx?bookid=2829&sectionid=245994585
- Live re-checks this round: Farfetch Very Privé 120 — https://www.farfetch.com/shopping/women/christian-louboutin-pre-owned-120mm-very-prive-pumps-item-30327146.aspx ; Nordstrom Lady Z — https://www.nordstrom.com/s/lady-z-peep-toe-pump-women/8416079 ; SSENSE designer index — https://www.ssense.com/en-us/women/designers/christian-louboutin
- Inventory: `/tmp/eyes-nose-site-inventory.txt` (1,266 distinct URLs, script count, this round)

*End of supplement.*
