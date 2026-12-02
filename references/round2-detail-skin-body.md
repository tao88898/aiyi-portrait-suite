# Round 2 — Whole-Body Skin Realism: Per Part, Per Item
## Detailed theory draft — NO image generation

**Date:** 2026-12-02
**Scope:** Hands, feet, legs, torso / arms. For each part, eight items:
wrinkles / creases, texture, luster / sheen, pores, veins, dark marks,
fine hairs, tone / undertone.
**Shoe context throughout:** stiletto heel ≥120 mm, foot plantarflexed
(toes-down), skin compressed at heel cup and at the ball (metatarsal heads).
**Status:** DRAFT for theory / checking only. Not a prompt. Not a final skill text.

---

## 0. How to use this file — read first

### 0.1 What "Reference A" means here

"Reference A" = the one real person in the reference set for this project
(the model whose face / body / feet the images must stay true to).
It is **not** a generic "beautiful skin" ideal.

- **Drift from A** = a change in a *stable, person-specific* trait of A
  that cannot be explained by pose, light, compression, or camera:
  base tone / undertone, mole / freckle map, vein branching pattern,
  crease pattern, hair colour / density pattern, scar, knuckle / ankle
  pigmentation.
- **NOT drift** = a change that pose / light / shoe *should* cause:
  dorsal foot stretched and paler over the tendons when plantarflexed;
  skin blanched / reddened where the heel cup or strap presses;
  veins more visible when the hand hangs down, less visible when raised;
  shin shinier under a hard light than the calf in shadow.
  Judging drift without first allowing for those expected changes
  produces false positives.

Rule: **compare the same part, in the same pose family, under
comparable light, before calling drift.** If the pose or light differs,
note "incomparable — re-check" rather than "drift".

### 0.2 The eight items — shared definitions

These definitions apply everywhere. The per-part sections below say
how each item *changes* by site. Do not apply a face rule to a shin,
or a palm rule to a dorsum.

| Item | What it is (anatomy / optics) |
|---|---|
| **Wrinkles / creases** | Permanent or semi-permanent folds from repeated flexion + loss of elasticity, vs. flexion creases that are present from birth / early life and mark joints. Fine surface lines are a different scale from deep creases. |
| **Texture** | Micro-relief: the fine diamond / polygonal grid of surface lines, plus roughness from stratum corneum thickness, dryness, callus, and hair follicles. Felt as much as seen. |
| **Luster / sheen** | Specular (mirror-like) reflection off the sebum / sweat film on the stratum corneum, plus diffuse reflection from inside the skin. Sheen is *broken* by micro-relief in real skin; it is never a clean glass highlight. |
| **Pores** | Surface openings of hair follicles (oil / sebaceous pores) and of eccrine sweat ducts (sweat pores). Size and visibility track the gland underneath, not a beauty ideal. |
| **Veins** | Superficial veins in subcutaneous tissue, seen through thin skin as blue-green cords / networks. Visibility depends on skin thickness, fat, temperature, gravity / dependency, and pressure. |
| **Dark marks** | Any local melanin excess or deposit: freckles, lentigines, moles / naevi, post-inflammatory darkening, friction darkening, knuckle / joint pigmentation. Position is largely stable for one person; colour varies with sun. |
| **Fine hairs** | Vellus ("peach fuzz") — fine, short, lightly pigmented — vs. terminal hair — longer, thicker, pigmented. Almost all non-glabrous skin has vellus hair. Palms and soles have none. |
| **Tone / undertone** | Surface colour = melanin (amount + eumelanin vs. pheomelanin + melanosome size / distribution) + haemoglobin in dermal capillaries (red / pink) + the bluish-white connective tissue showing through thin, lightly pigmented skin. Undertone is the hue that persists in shadow, not the highlight colour. |

### 0.3 Three global facts that explain almost every per-part difference

1. **Skin is not one material.** Total skin thickness is thinnest
   over the eyelids (~0.5 mm) and thickest over palms / soles
   (~4 mm); most of the body sits at ~1–2 mm, thicker on posterior /
   extensor surfaces than on anterior / flexor surfaces.
   Source: ScienceDirect / Gooseflesh overview; Wikipedia "Skin".
   The epidermis alone is ~0.03–0.07 mm at eyelid / behind ear /
   armpit, ~0.14–0.19 mm at dorsum of hand / dorsum of foot / buttock,
   and ~0.60–0.64 mm at palm / sole (Korean adult biopsy study,
   PubMed 12375070). The dermis is ~0.3 mm on eyelid to ~3.0 mm on
   back, and in that biopsy study 469–645 µm at eyelid / postauricular
   vs. 1942 µm at back; chest / buttock / anterior neck dermis
   1318–1586 µm. **Do not mix epidermis-only, dermis-only, and
   total-skin numbers** — that is the commonest way a thickness
   claim goes wrong. [GROUNDED — multiple sources agree on rank order;
   absolute numbers are population-specific, see §7.]

2. **Glabrous vs. hairy skin is a hard split.** Palms and soles
   ("palmoplantar / glabrous skin") have: a very thick stratum
   corneum, dermatoglyphic ridges (fingerprints / sole ridges),
   **no hair follicles, no sebaceous glands**, many eccrine sweat
   glands, and a stratum lucidum. Everywhere else ("thin / hairy
   skin") has hair follicles + sebaceous glands in varying density.
   Source: Springer histology comparison of ridged vs. non-ridged
   skin; foot anatomy (dorsal ~2 mm, plantar 4–5 mm, plantar no hair /
   no sebaceous glands, numerous sweat glands).
   Consequence: **any visible hair, any oily pore, any sebaceous
   sheen on a palm or sole is wrong**; any perfectly smooth,
   pore-free, hair-free dorsum is also wrong — it has simply been
   given palm/sole treatment by mistake.

3. **Light does not just bounce off skin — it goes in.**
   Subsurface scattering (SSS): light enters, scatters among
   collagen, cells, melanin and blood, and exits at a different
   point, tinted warm/red because haemoglobin absorbs green and
   reflects red. Without it skin reads as plastic / wax / painted
   shell. With too much it reads as glowing / translucent jelly.
   SSS is strongest where skin is thin and / or blood is close to
   the surface and where light passes *through* tissue: fingertips
   held to light, ear helix, nostrils, lips, webbing between
   fingers, toe tips. It also shows as a **saturated reddish band
   at the terminator** (light–shadow boundary), not as a grey
   gradient. Source: Mimic Productions / ITU Online / Renso Art
   on SSS; Vectree on stratum corneum specular + capillary colour.
   **Check:** if the terminator goes straight from lit skin colour
   to grey / desaturated shadow with no warm band, SSS is missing.
   If the whole limb glows red, SSS is overdone.

### 0.4 What "plastic / fake" means in this file

"Plastic" is not one error. It is a cluster, and naming which one
is present matters for fixing it:

- **Poreless / textureless:** uniform surface, no micro-grid, no pores.
- **Uniform specular:** one clean, unbroken highlight like polished
  plastic, same gloss everywhere regardless of gland density.
- **Uniform tone:** one flat base colour, no per-part shift
  (palm = dorsum, shin = calf, sole = dorsum).
- **No SSS:** opaque, no warm terminator, thin parts (fingertips,
  toes) as opaque as thick parts (back, sole).
- **Wrong vein logic:** veins drawn as surface lines / tattoos,
  or the same vein pattern on palm and dorsum, or no veins at all
  on a thin-skinned dorsum in a hanging hand.
- **Wrong hair logic:** hairless everywhere (doll) or equally
  hairy everywhere (including palms / soles).
- **Wrong crease logic:** creases in the wrong place, or the same
  crease depth on a flexed and an extended joint, or no crease
  where flexion *must* fold skin.

### 0.5 How to check — general method (applies to every section)

1. **Zoom to 100–200% on the part, not the whole image.**
   Most skin errors are invisible at thumbnail size and obvious at
   100%.
2. **Raking-light test (mental):** imagine light at 45° from the
   side. Real micro-relief casts micro-shadow; a flat render stays
   flat. If pores / fine lines vanish under imagined raking light,
   texture is missing, not just "soft light".
3. **Same-part / same-pose comparison:** compare dorsal hand to
   dorsal hand, sole to sole, shin to shin — never dorsum to palm.
4. **Left–right symmetry test:** real asymmetry exists, but gross
   vein / mole / crease patterns should be *similar* in kind
   left vs. right, not mirrored exactly and not wholly different.
5. **Continuity test:** follow a vein, a crease, a hair patch,
   a tone boundary across a joint / edge. Real structures continue,
   bend, or fade — they do not stop dead at a seam or change
   colour abruptly for no anatomical reason.
6. **Pressure test (shoe context only):** where shoe meets skin,
   ask: is there blanching (pale), redness, indentation, or
   bunching? A shoe that touches skin and leaves *no* trace at
   all is suspicious; a shoe that leaves a bruise-coloured stripe
   everywhere is also suspicious. See §6.

---

## 1. HANDS — Dorsal (back of hand + dorsal fingers)

Anatomy baseline: dorsal skin is **thin, soft, mobile, pliable**,
attached only by loose areolar tissue containing superficial veins
and lymphatics. That is why oedema shows first on the dorsum, and
why veins / tendons / bones show through. Palmar skin is the
opposite (see §2). Source: PRS Global Open, "Importance of Hand
Appearance"; BoneAndSpine hand anatomy; Snell via Slideshare.
Young adult hands: supple soft tissue, few visible subcutaneous
structures; with age: dermal / fat atrophy, deepening
intermetacarpal spaces, prominent tendons / bones / veins.
Dominant wrinkles first appear in the 4th decade, notably at wrist
crease and over metacarpophalangeal (MCP) joints; by the 6th decade
epidermal thinning, thenar / hypothenar volume loss, prominent
dorsal veins. [GROUNDED — PRS Global Open.]

### 1.1 Wrinkles / creases — dorsal hand

- **What it is:** Fine wrinkles over joints (especially MCP and
  proximal interphalangeal joints) that allow unrestricted flexion;
  transverse wrist creases; fine crinkling over the knuckles when
  the hand is relaxed. These are present even in young adults as
  fine lines over joints.
- **Normal for a real person:** Fine, irregular, *transverse*
  lines over each knuckle; a looser, slightly crinkled texture
  between knuckles when the fingers are extended; deeper lines
  when the fist is made or the wrist is flexed. No two knuckles
  have identical crease maps. Skin bunches slightly on the dorsal
  side when fingers flex.
- **Fake / plastic:** Perfectly smooth knuckles with no lines at
  all; OR identical, evenly spaced, ruler-straight lines on every
  knuckle; OR deep trenches on a young hand at rest; OR creases
  that run *along* the finger instead of across the joint.
- **Drift from A:** A gains / loses a knuckle crease that was
  present / absent in every reference image of the same pose;
  crease count per knuckle changes (e.g. A has 2–3 fine lines over
  the middle-finger MCP, the render has 0 or 6). Wrist-crease
  number / position changing is drift; wrist-crease *depth*
  changing with flexion is not.
- **How to check:** Look at the hand in the same flexion as the
  reference (extended vs. fisted). Count lines per knuckle.
  Check that lines sit *over the joint*, not mid-phalanx.

### 1.2 Texture — dorsal hand

- **What it is:** Thin skin with a fine polygonal micro-grid,
  slightly looser than forearm skin, with visible follicle openings.
- **Normal:** Fine grain, slightly dry-looking in cold / low
  humidity, slightly smoother over the metacarpals than over the
  knuckles. Micro-relief is visible at close range but not
  pitted or rough.
- **Fake / plastic:** Airbrushed, poreless sheet; OR sandpaper
  grain applied uniformly like noise; OR texture that stops at
  the wrist (forearm textured, hand plastic, or vice versa).
- **Drift:** A's dorsal texture is finer / coarser than the
  render's *in the same light*. Note: texture visibility is
  strongly light-dependent — do not call drift from one
  soft-light image vs. one hard-light image.
- **How to check:** 200% zoom on the back of the hand between
  knuckles. There should be *some* irregular micro-grid, not
  a flat fill.

### 1.3 Luster / sheen — dorsal hand

- **What it is:** Low-to-moderate specular sheen. Dorsal hand
  has sebaceous glands (unlike palm) but far fewer than face /
  scalp; sheen is therefore present but modest, strongest on
  knuckles and over tendons where skin is stretched taut.
- **Normal:** Small, *broken* highlights on knuckles and on
  the ridge of an extended tendon; matte elsewhere. Sheen
  increases slightly with sweat / heat, and after moisturiser,
  but does not turn the whole dorsum glossy.
- **Fake / plastic:** Whole dorsum uniformly glossy like a
  latex glove; OR zero specular anywhere even under a hard key
  light (reads as powder / plaster); OR a single clean white
  stripe highlight running the length of the hand.
- **Drift:** A's characteristic sheen distribution changes —
  e.g. A is normally matte on the dorsum, the render is wet-look
  throughout. A single shiny image after exercise / in humidity
  is not drift; a *systematic* gloss shift across images is.
- **How to check:** Find the brightest highlight. Is it broken
  by micro-relief and confined to a bony / taut spot? If it is
  a smooth oval covering the whole metacarpal area, it is wrong.

### 1.4 Pores — dorsal hand

- **What it is:** Follicle openings (sebaceous pores) + eccrine
  sweat-duct openings. Dorsal hand eccrine density is quoted
  at ~200/cm² (Gray, via Wikipedia "Sweat gland") — lower than
  palm (~370/cm²) and higher than back / legs (60–80/cm²).
  **Flag:** Gray's numbers are old textbook estimates, repeated
  in secondary sources; treat as *rank order* (palm > dorsum >
  leg), not as a precise count. See §7 conflicts.
- **Normal:** Pores are *barely* visible on the dorsum at normal
  viewing distance; visible as tiny dots at macro / 200% zoom,
  slightly larger over the knuckles and wrist. Not pitted,
  not black-dotted.
- **Fake / plastic:** No pores at any zoom (doll hand); OR
  large, dark, evenly spaced pits like orange peel across the
  whole dorsum; OR pores only on the fingers and none on the
  back of the hand.
- **Drift:** Pore visibility is a weak drift signal on the hand —
  it varies too much with light / resolution. Use it only if
  the *same* camera / light in the reference shows pores and
  the render shows none, repeatedly.
- **How to check:** Macro crop. Pores should be irregular in
  spacing and size, denser near hair follicles, not a regular
  grid.

### 1.5 Veins — dorsal hand

- **What it is:** The dorsal venous network — dorsal digital
  veins → dorsal metacarpal veins → dorsal venous network →
  cephalic vein (lateral / radial side) and basilic vein
  (medial / ulnar side). Superficial veins lie in the loose
  areolar tissue just under thin dorsal skin, so they are
  normally visible, especially when the hand hangs down, is
  warm, or is exerted.
  Source: WikiLectures superficial / deep veins; PRS Global Open.
- **Normal:** 2–4 bluish-green, slightly raised, branching cords
  over the metacarpals, converging toward the wrist; finer
  branches over the proximal phalanges; veins flatten / partly
  empty when the hand is raised, fill when dependent. Colour is
  blue-green through skin, *not* bright blue surface paint,
  *not* red. Tendons (extensor) are straighter, paler, and sit
  more centrally over each finger; veins wander and branch.
  Do not confuse the two: a "vein" that runs perfectly straight
  down the middle of a finger is probably a tendon drawn as a vein.
- **Fake / plastic:** No veins at all on a hanging, warm,
  thin-skinned dorsal hand; OR veins as flat dark-blue lines
  with no volume / no branching; OR a single symmetrical
  "Y" on both hands identically; OR veins crossing *over*
  knuckle creases without dipping / flattening.
- **Drift from A:** **Strong drift signal.** A's dorsal vein
  branching pattern is individual — like a fingerprint in
  coarse form. A render that invents a new main branch, moves
  the cephalic / basilic convergence, or mirrors the left hand's
  veins onto the right is drift, even if it "looks plausible".
  Vein *prominence* changing with dependency / temperature is
  NOT drift.
- **How to check:** Trace each main vein from finger to wrist.
  Does it branch, taper, and disappear under skin at the wrist
  rather than stopping dead? Compare left vs. right reference:
  are the patterns similar in *style* but not identical?
  If the render's veins are identical left/right, it is copied.

### 1.6 Dark marks — dorsal hand

- **What it is:** Sun-related: freckles, lentigines (flat brown
  spots), actinic change on the dorsum — the dorsum is sun-exposed
  all year, unlike the palm. Also moles / naevi, and knuckle
  pigmentation.
- **Normal:** A few small, flat, irregular brown spots on the
  dorsum / wrist in many adults, more with age / sun; moles
  are few, round/oval, with a stable position. Knuckles may be
  slightly darker than the skin between them. The dorsum is
  typically *slightly darker* than the palm and often slightly
  darker than the forearm (sun).
- **Fake / plastic:** Perfectly even colour with zero spots on
  a sun-exposed adult dorsum (possible in a young, sun-protected
  person — so absence alone is not proof of fake, only a flag);
  OR spots that are perfectly round, identical in size, evenly
  spaced; OR a mole that moves position between images.
- **Drift:** **Strong drift signal.** A mole / freckle that
  changes position, size, or count between reference and render
  is drift. A freckle that darkens in summer / fades in winter
  is not.
- **How to check:** Map every dark spot ≥1 mm on the reference
  dorsum (position relative to knuckle / vein / wrist crease).
  Check each one in the render. One missing / moved spot = flag;
  two or more = drift.

### 1.7 Fine hairs — dorsal hand

- **What it is:** Vellus hair over most of the dorsum + terminal
  hair on the dorsal proximal phalanges (especially in men, and
  in many women to a lesser degree) and over the wrist / forearm
  junction. Palm has none.
  Source: Cleveland Clinic vellus hair — vellus on tops of
  knuckles on fingers and toes; Wikipedia body hair — terminal
  arm hair concentrated at wrist end of forearm, extending over
  the hand.
- **Normal:** Fine, light, short hairs visible at close range /
  in raking light, slightly denser over the proximal finger
  segments and the ulnar border; individual hairs catch light
  as tiny bright lines, not as a dark mat. Colour follows A's
  hair colour but is lighter / finer than scalp hair.
- **Fake / plastic:** Completely hairless dorsum at macro zoom
  in raking light (doll); OR thick dark stubble-like hair
  uniformly over the whole dorsum including the metacarpal
  centre; OR hair that is the same density on dorsum and palm.
- **Drift:** Hair *density pattern* changing (e.g. A has visible
  hair on proximal phalanges, render has none, or vice versa)
  across multiple images is drift. A single image where hair
  is invisible because light is frontal / soft is not.
- **How to check:** Raking-light crop over the proximal
  phalanges. Look for fine bright hair shafts against skin,
  not for dark dots.

### 1.8 Tone / undertone — dorsal hand

- **What it is:** Dorsum = A's general skin tone + sun. Palm =
  lighter (see §2.8). The dorsum therefore sits *between* palm
  lightness and forearm tone, usually a touch warmer / redder
  over knuckles (blood close to surface + friction) and slightly
  cooler / bluer over veins.
- **Normal:** Warm undertone persists in shadow; knuckles
  slightly pinker / redder; veins show as cool blue-green
  *through* skin, not as surface paint. Tone is not uniform:
  the skin over tendons is slightly paler when stretched.
- **Fake / plastic:** One flat colour across dorsum + fingers +
  wrist; OR knuckles the same colour as the web spaces; OR
  veins painted as opaque blue lines on top of the base colour.
- **Drift:** Base tone / undertone shifting (e.g. A is warm /
  yellow-undertone, render is cool / grey-undertone) across
  the whole hand is drift. Local redness from cold / pressure
  is not.
- **How to check:** Sample (by eye) three spots: metacarpal
  centre, knuckle, web space. They should differ slightly in
  warmth / lightness in a consistent direction. If all three
  are identical, tone is flat.

---

## 2. HANDS — Palm + palmar fingers

Anatomy baseline: palmar skin is **thick, hairless (glabrous),
firmly anchored** to palmar aponeurosis by vertical fibrous septa
(retinacula cutis), with a thick dermis and heavily cornified
epithelium with papillary ridges (fingerprints). It is highly
durable, less prone to wrinkling with age, and richly innervated.
Deep palmar creases allow flexion and permit folding.
Transition from glabrous to non-glabrous skin is at the mid-axial
line of each digit. Source: PRS Global Open; BoneAndSpine.

### 2.1 Wrinkles / creases — palm

- **What it is:** The major palmar creases — proximal palmar
  (transverse, proximal to MCP joints), distal palmar (at MCP
  level), thenar crease (around thenar eminence), wrist creases —
  plus digital flexion creases at each finger joint. These are
  *anchored* creases: skin is most firmly tethered at the crease,
  so the crease does not move with skin sliding.
  Source: BoneAndSpine palmar crease landmarks.
- **Normal:** 2 major transverse creases + thenar crease are
  present in most people, but their exact course, branching,
  and whether they join varies individually. Digital creases
  sit *exactly* over joints. Creases are deeper and sharper
  than dorsal wrinkles, with a clean edge.
- **Fake / plastic:** Missing major creases; OR a single
  transverse "simian" crease presented as normal for everyone;
  OR creases that wander mid-palm with no relation to joints;
  OR creases that are shallow / blurred like dorsal wrinkles.
- **Drift:** **Strong drift signal.** Palmar crease pattern is
  highly individual and stable for life. A render that changes
  the course of the proximal / distal crease, adds / removes a
  branch, or moves a digital crease off the joint is drift.
- **How to check:** Trace each crease. Does it start / end at
  the expected border (radial / ulnar / thenar)? Does it sit
  over a joint? Compare to reference palm in the same hand
  posture (open vs. cupped changes crease depth, not course).

### 2.2 Texture — palm

- **What it is:** Thick stratum corneum (23–71 corneocyte layers
  on palms / soles vs. 11–17 on most body skin, 4–8 on face —
  **flag: single secondary source**, StyleCraze table; see §7),
  with dermatoglyphic ridges: fingerprints on distal phalanges,
  palmar ridges elsewhere. Surface is *ridged*, not smooth.
- **Normal:** Fine parallel ridges visible at close range,
  especially on fingertips; palm centre has a finer, slightly
  pebbled ridge pattern. Skin looks denser / less translucent
  than dorsum. Slight roughness / dryness at the heel of the
  palm is common.
- **Fake / plastic:** Smooth, featureless palm with no ridges
  at any zoom; OR fingerprints drawn as concentric circles
  that do not follow the fingertip shape; OR identical ridge
  pattern on every finger.
- **Drift:** Fingerprint *pattern type* (arch / loop / whorl
  per finger) changing is drift in principle — but in practice
  fingerprints are rarely resolved in a portfolio image. Use
  ridge *presence* and *direction* (ridges follow the finger's
  long axis in a curved flow) as the check, not minutiae.
- **How to check:** 200% zoom on a fingertip pad. Ridges should
  be visible as fine parallel lines curving around the pad.
  On the palm centre, look for a fine cross-hatched ridge
  texture, not a flat fill.

### 2.3 Luster / sheen — palm

- **What it is:** Low sheen. Palm has **no sebaceous glands**,
  so there is no sebum film. Sheen comes only from sweat
  (eccrine) and from the smoothness of the thick corneum.
  Source: sebaceous review (Mosca et al. 2025) — palms / soles
  entirely devoid of sebaceous glands.
- **Normal:** Mostly matte; a slight damp sheen when sweating /
  nervous / warm, strongest on fingertips and palm centre,
  but not oily. After gripping, the palm may look slightly
  polished where ridges are compressed.
- **Fake / plastic:** Oily gloss on the palm identical to the
  dorsum / face; OR a wet-look palm in a calm, cool image;
  OR zero sheen even on a sweaty fingertip (reads as dry
  plaster).
- **Drift:** Systematic oily-palm rendering when A is normally
  matte-palmed is a style drift, not an identity drift — flag
  it as a realism error, not as "A changed".
- **How to check:** Compare palm sheen to dorsal sheen in the
  same image. Palm should be *less* oily-looking than dorsum.
  If palm is glossier, the gland logic is inverted.

### 2.4 Pores — palm

- **What it is:** Sweat pores only — openings of eccrine ducts
  along the dermatoglyphic ridges. **No sebaceous pores.**
  Eccrine density is highest here: palm ~370/cm² (Gray, old
  estimate) / 380/cm² (range 241–518, Taylor & Machado-Moreira
  2013 via SweatExplained) vs. back / legs 60–80/cm².
  **Flag:** numbers differ by source and method; rank order
  (palm / sole >> forehead > trunk / limbs) is consistent.
- **Normal:** Sweat pores are *tiny dots along ridges*,
  visible only at macro zoom, not as dark pits. They do not
  look like facial pores. The palm does not show "enlarged
  pores" in the facial sense.
- **Fake / plastic:** Large dark facial-type pores on the palm;
  OR no sweat-pore dots at all at macro zoom (less damning
  than on the face, but a miss at high resolution); OR pores
  in a regular grid unrelated to ridges.
- **Drift:** Weak drift signal. Use only as a realism check,
  not an identity check.
- **How to check:** Macro fingertip crop: pores should sit
  *on* ridges, in a line following the ridge, not scattered
  randomly.

### 2.5 Veins — palm

- **What it is:** Palmar veins are *deep* / not superficial in
  the dorsal sense. Palmar digital veins drain to the
  superficial palmar arch and to dorsal digital veins via
  oblique veins between metacarpal heads. The palm's thick
  skin + fat + fascia hide most veins.
- **Normal:** **Veins are normally NOT visible on the palm**
  (except faintly at the wrist / thenar edge in some people,
  and faint blue-green hints at the finger sides). The palm
  shows tendons / fat pads (thenar / hypothenar eminences)
  instead of veins.
- **Fake / plastic:** Prominent blue cords across the palm
  centre — this is the single commonest palm error. It
  treats the palm like a dorsum. Also wrong: a dorsal venous
  network copied onto the palm.
- **Drift:** A palm that *gains* dorsal-type veins is not A
  drifting — it is anatomy inverted. Flag as realism error.
- **How to check:** Look at the palm centre. If you can trace
  a blue vein there, it is wrong. Check the wrist: veins may
  appear at the distal wrist crease, but they should fade as
  they enter the palm.

### 2.6 Dark marks — palm

- **What it is:** Moles / naevi can occur on palms, but
  freckles / sun spots are *rare* on the palm (it is not
  sun-exposed and has low melanocyte activity). Pigmentation
  is lighter overall (see §2.8).
- **Normal:** Usually no freckles; an occasional small mole
  is normal and its position is stable. Callus / friction
  darkening at the palm heel / finger bases in manual work
  is possible but is texture + slight darkening, not a spot.
- **Fake / plastic:** Freckle / sun-spot pattern copied from
  the dorsum onto the palm; OR a palm as dark as the dorsum.
- **Drift:** A palmar mole changing position / appearing /
  disappearing is drift (same rule as §1.6, but rarer, so
  more significant if it happens).
- **How to check:** Compare palm to dorsum in the same image.
  Palm should have *fewer* and *fainter* dark marks.

### 2.7 Fine hairs — palm

- **What it is:** **None.** Glabrous skin has no hair follicles.
  Source: Cleveland Clinic; Wikipedia body hair — vellus
  covers almost the entire body *except* palms, soles, lips,
  backs of ears, navel, scar tissue.
- **Normal:** Zero hairs on palm and palmar fingers. The
  transition is at the mid-axial line of each digit — hair
  stops abruptly at the side of the finger, it does not fade
  gradually across the pad.
- **Fake / plastic:** Any hair on the palm / finger pad, even
  one fine hair, is wrong. Also wrong: a soft fade of hair
  from dorsum onto the pad (real transition is sharp).
- **Drift:** Not an identity drift — an anatomy error. Flag
  as such.
- **How to check:** Look at the finger side in profile. Hair
  should stop at the mid-line. Look at the palm at 200%:
  no hair shafts.

### 2.8 Tone / undertone — palm

- **What it is:** Palms are **lighter than the rest of the skin**,
  especially noticeable in darker-skinned people. Mechanism:
  fewer melanocytes per unit area in palm / sole skin (a 2004
  *Journal of Cell Biology* study, Yamaguchi et al., reported
  ~5× lower melanocyte density — **flag: single primary study,
  reported via secondary sources**; see §7) + high DKK1 from
  palmoplantar fibroblasts suppressing melanocyte growth /
  pigment production and transfer + thick stratum corneum
  scattering light (pale / cream / slightly yellow look).
  Source: LibreTexts melanin; YourHealthMagazine; Elcizgisi
  summary of Yamaguchi 2004.
- **Normal:** Palm is lighter, pinker / more yellow-cream than
  the dorsum, with a sharper boundary at the finger sides /
  wrist in darker skin and a subtler boundary in lighter skin.
  The palm is *not* white — it is a lighter version of A's
  tone, with more visible pink from blood (thin dermis over
  thenar fat + rich innervation / capillaries) and a slightly
  yellow cast from thick keratin.
  Thenar / hypothenar eminences are slightly pinker than the
  palm centre. Fingertip pads are pinker than the palm centre.
- **Fake / plastic:** Palm = dorsum colour (no lightening);
  OR palm rendered as pure white / bleached; OR palm *darker*
  than dorsum; OR a soft airbrushed gradient with no sharp
  mid-axial boundary.
- **Drift:** **Strong drift signal.** If A's palm-to-dorsum
  contrast changes (e.g. reference shows a clear light palm,
  render shows palm = dorsum), that is drift in tone logic,
  even if the absolute colour looks "plausible" alone.
- **How to check:** Compare palm and dorsum in the *same*
  image, same light. Is the palm lighter? Is the boundary
  at the finger side sharp? Is the fingertip pad pinker than
  the palm centre?

---

## 3. FEET — Dorsum (top of foot + dorsal toes)

Anatomy baseline: dorsal foot skin is **flexible, unspecialized,
~2 mm thick**, with hair follicles, sweat glands, and scanty
sebaceous glands. Few fibrous septa attach dermis to deeper fascia
except at creases over MTP and IP joints, where skin is more fixed.
Dorsal skin glides 2–3 cm over deeper structures (vs. ≤1 cm for
plantar skin). Source: foot anatomy (ScienceDirect / Calcutta
Univ. chapter); Springer ridged vs. non-ridged skin.
Epidermis at dorsum of foot ~138–189 µm (Korean biopsy study)
— thicker than eyelid, thinner than palm / sole.

### 3.1 Wrinkles / creases — dorsum of foot

- **What it is:** Transverse creases over MTP joints (where toes
  meet the foot) and over IP joints of toes; looser transverse
  wrinkling over the midfoot when the foot is plantarflexed;
  fine lines over the ankle when dorsiflexed.
- **Normal:** In a flat / standing foot, MTP creases are soft,
  shallow lines. In a **plantarflexed foot (stiletto, §6)**,
  the dorsum is stretched: MTP creases *flatten / disappear*
  over the extended toes, and new transverse bunching appears
  *proximal* to the stretch — over the midfoot / ankle where
  skin gathers. Toe IP creases deepen when toes curl to grip
  (as they do in a narrow toe box).
- **Fake / plastic:** MTP creases drawn as deep trenches on a
  fully plantarflexed foot (they should be stretched flat);
  OR no creases at all on a dorsiflexed / curled-toe foot;
  OR creases that run *along* the foot instead of across the
  joints.
- **Drift:** Crease *position* relative to the joint changing
  is drift; crease *depth* changing with plantarflexion is
  expected. Compare only in the same foot angle.
- **How to check:** Note the ankle angle first. If the foot is
  pointed, expect stretched dorsum + bunched ankle. If the
  foot is flat, expect soft MTP lines. Check each toe: does
  its crease sit over its joint?

### 3.2 Texture — dorsum of foot

- **What it is:** Thin hairy skin, fine micro-grid, slightly
  coarser than dorsal hand in many people (more sun / friction
  from shoes), smoother over the metatarsals, slightly rougher
  over the toes.
- **Normal:** Fine grain, visible follicle openings, slight
  dryness / scaling over the toes and around the ankle in
  many people (especially in winter / after shaving / with
  tight shoes). Not rough like sole, not smooth like palm.
- **Fake / plastic:** Glass-smooth dorsum with no grain;
  OR uniform sandpaper noise; OR texture that changes
  abruptly at the shoe edge (foot textured, ankle plastic).
- **Drift:** Same caveat as §1.2 — light-dependent. Use
  repeated comparisons.
- **How to check:** 200% zoom on the midfoot between the
  2nd–3rd metatarsals. Micro-grid should be present but fine.

### 3.3 Luster / sheen — dorsum of foot

- **What it is:** Low-to-moderate. Scanty sebaceous glands,
  so sebum sheen is low; sweat sheen can appear when warm.
  Sheen is strongest where skin is stretched taut over
  metatarsals / tendons in plantarflexion.
- **Normal:** Small broken highlights over the metatarsal
  ridges and over the ankle bones; matte between them.
  In a stiletto, the stretched dorsum may look slightly
  shinier than a flat foot — taut skin reflects more
  specularly — but it should still be *broken* by
  micro-relief, not a mirror.
- **Fake / plastic:** Whole dorsum glossy like patent leather
  (confusion with the shoe); OR zero specular under hard light.
- **Drift:** Systematic wet-look dorsum when A is normally
  matte is a realism error.
- **How to check:** Is the brightest highlight confined to a
  taut ridge? Does it break up? If the highlight is a smooth
  sheet, it is wrong.

### 3.4 Pores — dorsum of foot

- **What it is:** Follicle (sebaceous) pores + sweat pores.
  Sebaceous density is low (scanty glands); eccrine density
  is low on the dorsum compared with the sole (back / legs
  60–80/cm² in Gray's old estimates; dorsum of foot is in
  the same low range — **flag: rank order only**).
- **Normal:** Pores barely visible at normal distance; tiny
  dots at macro zoom, slightly larger around hair follicles.
  Not pitted.
- **Fake / plastic:** Large dark pits across the dorsum;
  OR no pores at macro zoom (less damning than face, but a
  miss at high resolution).
- **Drift:** Weak signal. Realism check only.
- **How to check:** Macro crop over the midfoot. Pores should
  be irregular, tied to follicles, not a grid.

### 3.5 Veins — dorsum of foot

- **What it is:** The **dorsal venous arch** — a network on
  the dorsum formed by dorsal digital veins — which gives rise
  medially to the great saphenous vein (passes anterior to the
  medial malleolus, up the medial leg) and laterally to the
  small saphenous vein (passes posterior to the lateral
  malleolus, up the posterior calf). Extensor tendons
  (tibialis anterior, extensor hallucis longus, extensor
  digitorum longus) run *under* / *between* veins and are
  straighter and more central.
  Source: WikiLectures veins of lower limb.
- **Normal:** A faint to moderate blue-green arch / network
  over the midfoot, more visible when the foot hangs down /
  is warm / after standing, less visible when elevated or
  cold. Individual branches wander; the arch is *not* a
  perfect semicircle. Tendons show as straight, pale cords
  when the toes are extended / foot is plantarflexed — in a
  stiletto, extensor tendons are often *more* visible because
  the dorsum is stretched taut over them.
- **Fake / plastic:** No veins at all on a hanging, warm,
  thin-skinned dorsum; OR veins as flat blue lines with no
  branching; OR a perfect symmetrical arch; OR veins that
  cross *over* tendons without dipping; OR tendons drawn as
  veins (straight blue cords down the middle of each toe).
- **Drift:** **Strong drift signal** — same logic as dorsal
  hand (§1.5). A's dorsal venous arch branching is individual.
  A render that invents a new main branch or mirrors one foot
  onto the other is drift. Vein *prominence* changing with
  dependency is not.
- **How to check:** Trace the arch. Does it connect to a
  vein passing the medial malleolus (great saphenous) and
  one passing the lateral malleolus (small saphenous)?
  Are tendons and veins distinguishable (tendon = straight,
  pale, central; vein = branching, blue-green, wandering)?

### 3.6 Dark marks — dorsum of foot

- **What it is:** Sun / friction marks: freckles, lentigines,
  moles; also darkening over the MTP joints / toe knuckles
  from shoe friction, and ankle pigmentation.
- **Normal:** A few small flat brown spots; moles are few and
  stable. The dorsum is typically slightly darker than the
  leg (sun + shoe exposure) and *darker than the sole*.
  Toe knuckles may be slightly darker than the skin between them.
- **Fake / plastic:** Zero spots on a sun-exposed adult dorsum
  (possible, but a flag); OR identical round spots evenly spaced;
  OR a mole that moves.
- **Drift:** **Strong drift signal** — mole / freckle map (§1.6
  rule applies).
- **How to check:** Map spots relative to MTP joints / veins /
  ankle bones. Check each in the render.

### 3.7 Fine hairs — dorsum of foot

- **What it is:** Vellus hair over the dorsum + terminal hair
  on the tops of toes (visible hair on top surfaces of feet
  and toes generally begins at puberty; more intense in men).
  Source: Wikipedia body hair / foot hair.
- **Normal:** Fine light hairs over the midfoot, slightly denser
  / darker on the proximal toe segments, especially the great
  toe. Hairs catch raking light as fine bright lines. Colour
  follows A's hair but is finer / lighter.
- **Fake / plastic:** Hairless dorsum at macro / raking light
  (doll foot); OR thick dark hair uniformly over the whole
  dorsum; OR hair on the sole (see §4.7 — impossible).
- **Drift:** Density pattern per toe changing across images
  is drift; invisibility in one soft frontal image is not.
- **How to check:** Raking-light crop over the great toe /
  midfoot. Look for fine shafts, not dark dots.

### 3.8 Tone / undertone — dorsum of foot

- **What it is:** Dorsum = A's general tone + sun, slightly
  warmer / redder over the MTP joints and ankle bones (blood
  + friction), slightly paler / cooler where skin is stretched
  taut over tendons in plantarflexion (blood displaced).
  In a stiletto, the stretched dorsum over the metatarsals
  may look *slightly paler* than the same foot flat — that is
  stretch blanching, not a tone change.
- **Normal:** Warm undertone in shadow; toe tips slightly
  pinker (capillaries close to surface); veins show as cool
  blue-green *through* skin.
- **Fake / plastic:** One flat colour across dorsum + toes +
  ankle; OR toe tips the same colour as the midfoot; OR
  veins as opaque blue paint.
- **Drift:** Base tone / undertone shifting across the whole
  dorsum is drift. Local paling from stretch / pressure is not.
- **How to check:** Sample three spots: midfoot centre,
  great-toe tip, ankle bone. They should differ slightly in
  warmth / lightness in a consistent direction.

---

## 4. FEET — Sole / plantar (including heel, ball, arch, toe pads)

Anatomy baseline: plantar skin is **4–5 mm thick**, heaviest over
heel and distal metatarsals (ball). It has **no hair follicles,
no sebaceous glands, numerous sweat glands**, rich innervation,
and heavy fibrous septa connecting dermis to deep fascia, dividing
subcutaneous fat into firm lobules — a shock-absorbing pad,
especially over the heel. Skin is relatively fixed: it glides
≤1 cm over deeper structures (vs. 2–3 cm dorsally). The arch area
is thinner-skinned than heel / ball. Source: foot anatomy
(ScienceDirect); Springer ridged skin.
Epidermis at palm / sole ~601–637 µm (Korean biopsy) — by far
the thickest epidermis on the body. Stratum corneum is the
reason: 23–71 layers (see §2.2 flag).

### 4.1 Wrinkles / creases — sole

- **What it is:** Plantar creases are *not* flexion creases
  in the palmar sense. They are: (a) deep transverse creases
  at the MTP joints (where toes flex), (b) the longitudinal
  arch curve itself, (c) fine dermatoglyphic ridges, and
  (d) pressure / weight-bearing folds at the heel / ball when
  loaded. The sole does not wrinkle like dorsal skin — its
  thick, tethered skin resists folding.
- **Normal:** Soft transverse lines at the base of the toes
  (MTP crease), deeper when toes are curled / gripping;
  fine ridges over the whole sole; the arch shows a smooth
  concave curve with no sharp crease. Heel skin shows fine
  cracking / dry lines in many people (especially if dry),
  not deep wrinkles.
- **Fake / plastic:** Deep, regular wrinkles across the whole
  sole like a palm; OR a perfectly smooth sole with no MTP
  crease and no ridges; OR creases that run *along* the sole
  (longitudinal) as if the sole were folding lengthwise.
- **Drift:** MTP crease position / depth in the *same* toe
  curl is a moderate drift signal. Crease depth changing
  with toe curl / load is expected.
- **How to check:** Look at the toe bases. Is there a transverse
  line at each MTP joint? Does it deepen when toes curl?
  Look at the arch: is it smooth, not creased?

### 4.2 Texture — sole

- **What it is:** Thick, ridged, slightly rough. Dermatoglyphic
  ridges (like fingerprints, but on the sole) + thick keratin.
  Callus is *local* thickening on top of this baseline, not
  the baseline itself.
- **Normal:** Visible fine ridges at close range; heel and ball
  look denser / slightly rougher / more matte than the arch;
  arch looks smoother and slightly thinner. Dry heel may show
  fine white scaling / small cracks. A *callus* — if present —
  is a localised, slightly yellowish, rough patch over a
  pressure point (heel, ball under 2nd/3rd metatarsal), with
  a diffuse edge, not a sharp disc.
  Source: ReviewStreets foot-care summary — sole thickness is
  normal structure; callus is local thickening on top of it.
- **Fake / plastic:** Sole as smooth as dorsal skin; OR sole
  as uniformly rough as sandpaper everywhere including the
  arch; OR a callus drawn as a perfect yellow circle with a
  hard edge; OR no difference between heel / ball / arch
  texture.
- **Drift:** Callus *presence / position* is a moderate drift
  signal — a callus that appears / disappears between images
  of the same foot in the same shoe history is suspicious,
  but callus can change over weeks with care / wear, so use
  it as a flag, not proof. Ridge *direction* (ridges follow
  the sole's contours) is a realism check.
- **How to check:** 200% zoom on heel vs. arch vs. ball.
  Three zones should look different. Ridges should be visible
  on the ball / toe pads. Callus, if present, should have a
  diffuse edge and sit over a pressure point, not randomly.

### 4.3 Luster / sheen — sole

- **What it is:** **Matte.** No sebaceous glands → no sebum
  film. Sheen comes only from sweat (eccrine — sole is among
  the densest eccrine sites) and from the smoothness of
  compressed keratin. The sole is the *mattest* skin on the
  foot.
- **Normal:** Mostly matte, even under hard light. A slight
  damp sheen on the ball / toe pads when sweating, but not
  oily. The arch, being thinner and less loaded, may look
  very slightly less matte than heel / ball.
- **Fake / plastic:** Glossy / oily sole; OR sole as glossy as
  the dorsum; OR a wet-look sole in a calm image. Also wrong:
  a sole that is *shinier* than the dorsum in the same light.
- **Drift:** Systematic glossy sole is a realism error, not
  identity drift.
- **How to check:** Compare sole sheen to dorsal sheen in the
  same image. Sole should be *less* glossy. If the sole shines,
  the gland logic is inverted (same error as §2.3).

### 4.4 Pores — sole

- **What it is:** Sweat pores only, along dermatoglyphic ridges.
  Eccrine density is highest here: sole ~395/cm² (range 294–497,
  Taylor & Machado-Moreira 2013 via SweatExplained) / ~370–500/cm²
  in older estimates. **Flag: numbers vary by method; rank order
  (sole / palm >> trunk / limbs) is consistent.**
- **Normal:** Tiny dots along ridges, visible only at macro zoom.
  No sebaceous pores, no "enlarged pores", no blackheads on the
  sole.
- **Fake / plastic:** Large dark facial-type pores on the sole;
  OR pores in a regular grid unrelated to ridges.
- **Drift:** Weak signal. Realism check only.
- **How to check:** Macro toe-pad crop: pores should sit *on*
  ridges, following the ridge line.

### 4.5 Veins — sole

- **What it is:** Plantar veins are *deep* (medial / lateral
  plantar veins → posterior tibial vein). The sole's thick skin
  + fat pad hide them.
- **Normal:** **Veins are normally NOT visible on the sole.**
  The sole shows fat pads, ridges, and callus — not veins.
  A faint blue-green hint may show at the *medial arch edge*
  in some people where skin is thinner, but not across the
  sole.
- **Fake / plastic:** Blue cords across the sole centre / ball /
  heel — same error as palmar veins (§2.5), but even more
  obvious because the sole is thicker.
- **Drift:** Not identity drift — anatomy error.
- **How to check:** Look at the sole centre / ball. If you can
  trace a vein, it is wrong.

### 4.6 Dark marks — sole

- **What it is:** Moles can occur on soles, but freckles / sun
  spots are rare (no sun, low melanocyte activity). Friction /
  pressure darkening can occur at heel / ball, but it is diffuse,
  not a spot.
- **Normal:** Usually no spots; an occasional small mole is
  normal and stable. The sole is *lighter* than the dorsum
  (same palmoplantar lightening as the palm, §2.8).
  Callus may look slightly yellow / pale, not dark brown.
- **Fake / plastic:** Freckle pattern copied from dorsum onto
  sole; OR sole as dark as dorsum; OR a dark spot drawn on
  the ball with a hard edge (confused with a callus).
- **Drift:** A sole mole changing position / appearing /
  disappearing is drift (rare, so significant).
- **How to check:** Compare sole to dorsum in the same image.
  Sole should be lighter and have fewer marks.

### 4.7 Fine hairs — sole

- **What it is:** **None.** Glabrous skin.
- **Normal:** Zero hairs on the entire sole, including heel,
  arch, ball, and toe pads. Transition at the toe sides /
  foot border is sharp (mid-axial / border line).
- **Fake / plastic:** Any hair on the sole is wrong.
- **Drift:** Anatomy error, not identity drift.
- **How to check:** 200% zoom on the sole border. Hair should
  stop abruptly at the edge.

### 4.8 Tone / undertone — sole

- **What it is:** Sole is **lighter than the dorsum**, same
  mechanism as palm (§2.8): fewer melanocytes, DKK1 suppression,
  thick stratum corneum scattering light (pale / cream /
  slightly yellow). The ball / heel, where callus thickens
  keratin, may look *paler / more yellow* than the arch.
  The arch, being thinner, may look slightly pinker (blood
  closer to surface).
- **Normal:** Light, cream / pale-yellow cast, pinker at the
  arch and toe pads, paler / yellower at heel / ball if callused.
  *Not* white, *not* the same as dorsum. In darker skin the
  contrast dorsum-vs.-sole is striking; in lighter skin it is
  subtler but still present.
- **Fake / plastic:** Sole = dorsum colour; OR sole rendered
  as pure white; OR sole *darker* than dorsum; OR heel / ball /
  arch all the same colour.
- **Drift:** **Strong drift signal.** Sole-to-dorsum contrast
  changing is drift in tone logic.
- **How to check:** Compare sole and dorsum in the same image.
  Is the sole lighter? Is the ball / heel paler than the arch?
  Is the toe pad pinker than the ball?

---

## 5. LEGS — Shin / anterior, calf / posterior, knee, ankle / Achilles, thigh

General leg baseline: leg skin is "thin / hairy skin" with
**low sebaceous density** (limbs considerably lower than scalp /
forehead 400–900/cm²; forearm / chest / forehead tape-strip study
shows HEAD > CHEST > ARM in sebum-related lipids — Nature Sci Rep
2018). Shins and forearms are among the *lowest* sebum production
on the body (secondary summary — **flag: single secondary source
for the "lowest" superlative**; the *rank order* limbs < trunk <
face is multi-source). Eccrine density on back / legs is low
(60–80/cm², Gray old estimate — rank order only).
Leg skin is thicker on posterior / extensor surfaces than anterior /
flexor surfaces (general rule, §0.3). Hair is vellus → intermediate
→ terminal depending on site / sex / hormones (see §5.7).

### 5.1 Shin (anterior leg, tibia)

#### Wrinkles / creases
- **What it is:** Few. The shin is a flat, bony, stretched surface
  with little flexion folding. Fine horizontal lines may appear
  above the ankle when dorsiflexed; otherwise the shin is
  smooth in the crease sense.
- **Normal:** Essentially no deep creases; fine surface lines
  only. Skin over the tibia is taut and does not bunch.
- **Fake:** Deep wrinkles / folds across the shin; OR creases
  that follow the tibia like a seam.
- **Drift:** A new deep shin crease is a realism error, not
  identity drift, unless it is a scar (see §5.6).
- **Check:** Look for absence — the shin *should* be crease-free.

#### Texture
- **What it is:** Thin, dry-prone skin over bone, with a fine
  micro-grid. Shins are famously dry / flaky in many people
  (low sebum + exposure + shaving).
- **Normal:** Fine grain, slightly dry / matte, occasional fine
  white scaling / flaking, especially in winter. Follicle
  openings visible at close range. Slight roughness over the
  tibial ridge is common.
- **Fake:** Glass-smooth shin with no grain; OR uniform
  sandpaper; OR flaking drawn as large white patches with hard
  edges.
- **Drift:** Dryness / flaking varies with season / care — weak
  drift signal. Use only repeated comparisons.
- **Check:** 200% zoom on the mid-shin. Fine grid + occasional
  tiny scale should be present.

#### Luster / sheen
- **What it is:** **Lowest sheen on the leg.** Low sebaceous
  density → little sebum film. Shin is typically matte, even
  under hard light, unless sweating / moisturised.
- **Normal:** Matte, with a small broken highlight only on the
  tibial ridge where skin is tautest. After moisturiser the
  shin may look slightly dewy, but not oily.
- **Fake:** Glossy shin like oiled skin; OR shin as glossy as
  the face / chest in the same image.
- **Drift:** Systematic glossy shin is a realism error.
- **Check:** Compare shin sheen to chest / face sheen in the
  same image. Shin should be *less* glossy.

#### Pores
- **What it is:** Follicle pores (low density) + sweat pores
  (low density, 60–80/cm² range).
- **Normal:** Pores barely visible; tiny dots at macro zoom,
  tied to follicles. "Strawberry legs" — dark dots at follicles
  after shaving, from trapped keratin / sebum / dead skin —
  is a *real* phenomenon, not a render error, but it should be
  subtle and tied to follicles, not a regular grid.
- **Fake:** Large dark pits across the shin; OR no pores at
  macro zoom (minor miss); OR strawberry dots as a perfect
  grid.
- **Drift:** Weak signal.
- **Check:** Macro crop. Dots, if present, should follow
  follicle positions, irregular spacing.

#### Veins
- **What it is:** Great saphenous vein runs medially: anterior
  to medial malleolus → medial leg → posterior to medial
  condyle at knee → groin. Small tributaries branch from it.
  The shin itself (anterior, over tibia) has *few* superficial
  veins — most are medial / posterior.
- **Normal:** A faint blue-green cord may show on the *medial*
  shin / ankle (great saphenous), especially when standing /
  warm. The *anterior* shin over the tibia normally shows
  **no prominent vein**. Veins are more visible in thin,
  fair skin and less in darker / thicker skin.
- **Fake:** A prominent vein running straight down the centre
  of the anterior shin over the tibia; OR a symmetrical vein
  pattern on both shins.
- **Drift:** Great saphenous course / branching is individual —
  moderate drift signal. Prominence changing with standing /
  warmth is not drift.
- **Check:** Is the vein medial, not central? Does it pass
  anterior to the medial malleolus? Does it branch?

#### Dark marks
- **What it is:** Freckles / lentigines (sun), moles, shaving
  irritation / folliculitis darkening, bruises (shins bruise
  easily — a real, common shin mark).
- **Normal:** A few small flat brown spots; occasional bruise
  (diffuse, yellow-green as it ages, not a sharp spot) is
  normal and *temporary* — it should not persist across
  images weeks apart.
- **Fake:** Perfectly even shin with zero marks on a sun-exposed
  adult (possible, flag only); OR identical round spots in a grid.
- **Drift:** Mole map (§1.6 rule). A bruise that is identical
  in every image is drift / copied — bruises heal and move.
- **Check:** Map moles; note bruises as *temporary* — do not
  treat a bruise as a stable identity mark.

#### Fine hairs
- **What it is:** Vellus → intermediate → terminal on the shin,
  depending on the person. Leg hair is terminal in many adults,
  but density / darkness varies hugely by sex, genetics, and
  shaving. **Shaving does not change the follicle** — stubble
  is short terminal hair, not a different skin type.
- **Normal:** If unshaved: fine to coarse hairs, visible at
  close range, following the leg's long axis, denser on the
  shin than on the calf in many people, lighter at the ankle.
  If shaved: smooth at a distance, but at macro zoom tiny
  dark dots at follicles (stubble shadow) may show, especially
  on darker hair. *Either* state is normal — what matters is
  *consistency* with A's known state and with the other leg.
- **Fake:** Hairless shin at macro zoom *and* no stubble dots
  on a person with dark leg hair (doll leg); OR hair that is
  the same length / density everywhere including the ankle
  bone; OR hair growing *across* the leg (perpendicular).
- **Drift:** **Moderate drift signal.** A's shaved vs. unshaved
  state, hair colour, and density pattern should be consistent
  across images in the same session. A leg that is hairy in
  one image and hairless in the next *in the same session*
  is drift (or a different session — check metadata / clothing).
- **Check:** Raking-light macro crop. Hairs should follow the
  leg axis. Compare left vs. right leg: density should be
  similar in kind, not identical.

#### Tone / undertone
- **What it is:** Shin = A's general tone, often slightly
  lighter than the thigh (less sun if covered) or slightly
  darker if habitually bare. Over the tibia, skin is taut and
  may look slightly paler / cooler (less blood, bone close).
  Bruises / redness from knocks show as local colour change.
- **Normal:** Warm undertone in shadow; tibial ridge slightly
  paler; ankle slightly pinker.
- **Fake:** One flat colour across shin + calf + ankle.
- **Drift:** Base tone shifting is drift. Local paling over
  the tibia is not.
- **Check:** Sample shin centre vs. tibial ridge vs. ankle.
  They should differ slightly.

### 5.2 Calf (posterior leg, gastrocnemius / soleus)

Differences from shin (do not copy shin rules onto calf):

- **Wrinkles / creases:** Fine horizontal lines at the back of
  the knee (popliteal crease) and fine crinkling when the calf
  contracts / the knee flexes. The calf belly itself has no
  deep creases; skin bunches slightly at the Achilles junction
  when plantarflexed.
- **Texture:** Slightly thicker / softer than shin (more fat,
  less bone). Micro-grid is finer / less dry-looking than shin
  in many people. The calf is less shaving-irritated than the
  shin (if shaved, the calf is often smoother).
- **Luster / sheen:** Low, like shin, but the calf's curved
  surface catches a broader, softer highlight than the flat
  shin. Sheen should be *diffuse*, not a sharp stripe.
- **Pores:** Same low density as shin; slightly less visible
  because skin is thicker / softer.
- **Veins:** **Small saphenous vein** runs posteriorly: lateral
  side of foot → posterior to lateral malleolus → up the
  posterior calf (along the lateral border of the Achilles
  tendon) → popliteal vein behind the knee. Tributaries branch
  over the calf. Veins are *more* visible on the calf than on
  the anterior shin, especially when standing. Varicose /
  prominent veins are a real variation in some adults — if A
  has them, they are a stable trait; if A does not, a render
  that adds them is drift.
- **Dark marks:** Fewer sun spots than shin (posterior, less
  sun). Moles follow the same map rule.
- **Fine hairs:** Similar to shin, often slightly less dense /
  finer on the calf belly than on the shin in many people —
  **flag: this is a common pattern, not a universal rule;
  individual variation is large.** Do not call drift from a
  small density difference alone.
- **Tone / undertone:** Calf is often *slightly warmer / redder*
  than shin (more muscle blood flow, thicker skin, less bone).
  The popliteal area (back of knee) may be slightly darker /
  redder. In a stiletto, the calf is *contracted / shortened*
  (see §6) — the muscle belly bulges, skin stretches over it,
  and the calf may look slightly paler over the bulge and
  redder in the crease behind the knee.

### 5.3 Knee (patella + popliteal)

- **Wrinkles / creases:** Anterior knee: fine transverse lines
  over the patella when the knee is flexed; smooth when extended.
  Posterior knee: a deep transverse popliteal crease when flexed.
- **Texture:** Anterior knee skin is thicker / rougher than shin
  (extensor surface, friction). It is often slightly dry /
  ashy / rough, with a coarser micro-grid. Posterior knee is
  thinner / softer (flexor surface).
- **Luster:** Anterior knee: matte, low sheen. Posterior knee:
  slightly higher sheen when sweating (skin folds trap moisture).
- **Pores:** Low density; not prominent.
- **Veins:** Popliteal vein is deep; superficial veins around
  the knee are tributaries of great / small saphenous veins.
  They should be faint, not prominent cords over the patella.
- **Dark marks:** Anterior knee may be slightly darker than
  surrounding skin (friction / pressure from kneeling). This
  is diffuse darkening, not a spot.
- **Fine hairs:** Sparse on the patella; slightly denser above /
  below.
- **Tone:** Patella often slightly paler (stretched over bone)
  or slightly darker (friction) — **both are real; which one
  A shows is the drift check, not a universal rule.** Do not
  assume one direction. Check A.
- **Fake tells:** A knee with no texture difference from the
  shin; a patella as smooth / glossy as a ball; a popliteal
  crease drawn on an extended leg.

### 5.4 Ankle / Achilles

- **Wrinkles / creases:** Fine transverse lines over the anterior
  ankle when dorsiflexed; bunching over the Achilles when
  plantarflexed. The malleoli (ankle bones) have taut skin with
  no creases.
- **Texture:** Thin over malleoli (bone close), slightly thicker
  over Achilles. Fine grid, often dry over the heel / ankle.
- **Luster:** Low; small broken highlights on malleoli.
- **Pores:** Low density.
- **Veins:** Great saphenous (anterior to medial malleolus) and
  small saphenous (posterior to lateral malleolus) both pass
  the ankle — **these are the two landmarks to check.** A vein
  that passes *posterior* to the medial malleolus or *anterior*
  to the lateral malleolus has its anatomy swapped.
- **Dark marks:** Ankle may show friction darkening from shoe
  collar / strap. Moles follow the map rule.
- **Fine hairs:** Sparse over malleoli; slightly denser above
  the ankle.
- **Tone:** Malleoli slightly paler (taut over bone); Achilles
  area slightly pinker. In a stiletto, the Achilles is
  *shortened* and the skin over it bunches — see §6.
- **Fake tells:** Veins on the wrong side of the malleolus;
  ankle bones with no taut-skin paling; Achilles with no
  bunching in a pointed foot.

### 5.5 Thigh (for completeness — torso / leg junction)

- **Texture:** Softer / thicker than shin, finer micro-grid,
  less dry. Inner thigh is thinner / softer than outer thigh
  (flexor vs. extensor / friction).
- **Luster:** Low; inner thigh may look slightly shinier when
  sweating (skin-on-skin).
- **Pores / veins:** Low pore density; great saphenous vein
  continues up the medial thigh (faint in most people).
- **Dark marks / hairs / tone:** Stretch marks (striae) are
  common on thighs / hips — they are *linear, slightly lighter
  or darker than surrounding skin, with a different texture*
  (thinned skin). If A has them, their position / direction is
  a stable trait. Do not erase them and do not invent them.
  Tone: outer thigh often slightly darker (sun) than inner thigh.

---

## 6. TORSO / ARMS — Chest, back, abdomen, upper arm, forearm, elbow, shoulder

General torso / arm baseline: sebaceous density is **high on
chest / upper back** (seborrheic areas: face, scalp, chest, upper
back — highest density; scalp / forehead 400–900 glands/cm²;
chest / back moderate, limbs considerably lower). Source: Mosca
et al. 2025 review; Nature Sci Rep 2018 (HEAD > CHEST > ARM).
Eccrine density on breast / abdomen / forearm ~155/cm² (Gray old
estimate) vs. back / legs 60–80/cm² — **rank order only**.
Dermis is thickest on the back (~1942 µm in Korean biopsy; back
is thickest total skin at ~1977 µm) and relatively thick on chest /
buttock / anterior neck (1318–1586 µm dermis). Epidermis at
buttock / dorsum of hand / dorsum of foot is relatively thick
(138–189 µm). Source: PubMed 12375070.
Hair: vellus covers chest / back / arms; terminal hair varies by
sex / hormones (chest / back terminal hair is more common in men).

### 6.1 Chest (including décolletage / sternum)

- **Wrinkles / creases:** Fine horizontal lines on the upper
  chest / décolletage with age / sun; cleavage / intermammary
  crease depends on anatomy / posture. The sternum itself has
  no deep crease.
- **Texture:** Finer / smoother than back, with a visible
  micro-grid. The chest is more sun-exposed than the back in
  many people (neckline), so texture may show sun-related
  coarsening with age.
- **Luster / sheen:** **Moderate — higher than limbs.**
  Chest is seborrheic: more sebum → more sheen, especially
  on the sternum / upper chest. Small broken highlights are
  normal; a dewy sternum is normal.
- **Pores:** **More visible than on limbs.** Higher sebaceous
  density → larger follicle openings, especially on the upper
  chest / between breasts. Pores are visible as tiny dots at
  close range, larger than on the forearm.
- **Veins:** Superficial veins may show faintly on the upper
  chest / breasts, especially in fair / thin skin — as faint
  blue-green branching, not prominent cords. The sternum
  itself normally shows no prominent vein.
- **Dark marks:** Freckles / lentigines are common on the
  sun-exposed upper chest; moles follow the map rule.
  Post-inflammatory darkening from acne is common on the
  chest (truncal acne affects chest in ~30% of truncal-acne
  cases — secondary source, GetClearSkin — **flag: single
  secondary source for the 30% figure**).
- **Fine hairs:** Vellus over the chest; terminal hair varies.
  Hairs are fine and light in most women, coarser in many men.
- **Tone / undertone:** Upper chest often slightly darker /
  redder than the abdomen (sun). The sternum may be slightly
  pinker (blood close to surface). Undertone is warm in shadow.
- **Fake tells:** Chest as matte / poreless as a shin; OR chest
  as glossy as an oiled face; OR no pores on a seborrheic chest
  at macro zoom.

### 6.2 Back (upper / mid / lower)

Differences from chest (do not copy chest rules onto back):

- **Wrinkles / creases:** Few, except fine lines with age /
  sun and the natural lumbar curve. The back does not fold
  like a joint.
- **Texture:** **Thickest / coarsest on the torso.** Back skin
  is thick (dermis ~1942 µm, thickest in biopsy study) with a
  coarser micro-grid than chest. It may look slightly rougher /
  more matte.
- **Luster / sheen:** Moderate (seborrheic — upper back is a
  high-sebum area), but the *thick* skin diffuses sheen more
  than the chest, so highlights are broader / softer, not sharp.
- **Pores:** More visible than limbs, similar to chest, larger
  on the upper back / shoulders. Back acne / folliculitis
  marks are common — if A has them, they are stable in
  position in the short term.
- **Veins:** Normally **not visible** on the back (thick skin +
  fat + muscle hide them). A prominent vein on the back is
  wrong.
- **Dark marks:** Freckles / lentigines on the upper back (sun);
  moles follow the map rule. The back may show tan lines
  (clothing / swimwear) — a *straight-edged* tone boundary
  that follows clothing, not anatomy. If A has a tan line,
  its position is a session trait, not a permanent trait.
- **Fine hairs:** Vellus over the back; terminal hair varies
  (more common in men, especially upper back / shoulders).
- **Tone / undertone:** Upper back often slightly darker (sun)
  than lower back. The back is generally *less* pink than the
  chest (thicker skin, blood deeper).
- **Fake tells:** Back as thin / translucent as a forearm;
  veins visible on the back; back as poreless as a shin.

### 6.3 Abdomen

- **Wrinkles / creases:** Fine horizontal lines with age /
  posture; stretch marks (striae) are common — linear, slightly
  lighter / darker, different texture (see §5.5). The navel has
  its own crease / fold.
- **Texture:** Softer / finer than back, similar to chest but
  less sun-coarsened. Micro-grid is fine.
- **Luster:** Low-to-moderate (lower sebaceous density than
  chest / upper back). Matte in most light.
- **Pores:** Low visibility — smaller than chest, larger than
  shin. Barely visible at normal distance.
- **Veins:** Faint superficial veins may show on the lower
  abdomen in fair / thin skin, as faint blue-green lines
  following the abdominal wall — not prominent cords.
- **Dark marks:** Moles follow the map rule. Linea nigra /
  pregnancy-related darkening is a *specific* life-stage trait
  — do not invent it, do not erase it if A has it.
- **Fine hairs:** Vellus; terminal hair on the midline varies
  (linea alba hair is common).
- **Tone:** Abdomen is often slightly lighter than chest /
  back (less sun). The navel area may be slightly darker /
  shadowed.

### 6.4 Upper arm (biceps / triceps / shoulder)

- **Wrinkles / creases:** Few. Fine lines at the shoulder /
  axilla when the arm is raised; otherwise smooth.
- **Texture:** Fine micro-grid, softer than forearm. The
  posterior upper arm (triceps) may show keratosis pilaris
  ("chicken skin" — small rough bumps at follicles) in many
  people — a *real* texture, not a render error. If A has it,
  it is a stable trait in the short term.
- **Luster:** Low (limb sebaceous density is low).
- **Pores:** Barely visible.
- **Veins:** Cephalic vein runs anterolaterally up the arm
  (deltopectoral groove at shoulder); basilic vein runs
  medially and goes deep at mid-arm. They are *faint* on the
  upper arm in most people, more visible when the arm hangs /
  is warm. They should not be prominent cords over the biceps.
- **Dark marks:** Moles follow the map rule; freckles on the
  shoulder (sun) are common.
- **Fine hairs:** Vellus; terminal hair on the upper arm is
  sparse in most women, denser in many men.
- **Tone:** Shoulder often slightly darker (sun) than inner
  upper arm (which is paler / less sun-exposed). Inner arm
  is thinner / softer.

### 6.5 Forearm (flexor / extensor)

Split this — flexor and extensor are different skins:

- **Extensor forearm (outer / dorsal side):**
  Thicker, slightly rougher, more sun-exposed, more hair
  (terminal arm hair is concentrated at the wrist end of the
  forearm, extending over the hand — Wikipedia body hair).
  Veins: cephalic (lateral) and basilic (medial) + median
  veins are *visible* here, especially on the extensor side
  when the arm hangs. Tendons are visible at the wrist when
  extended. Tone: slightly darker (sun) than flexor side.
- **Flexor forearm (inner / palmar side):**
  Thinner, softer, smoother, less hair, less sun. Veins are
  *less* visible than on the extensor side (thicker fat?
  — no: flexor skin is thinner but veins are deeper / less
  superficial here; the visible veins are mainly at the wrist
  / antecubital fossa). The median cubital vein crosses the
  antecubital fossa (elbow crease) — a *single* prominent
  vein here is normal and is the common venepuncture site.
  Tone: slightly lighter / pinker than extensor side.
- **Fake tells:** Forearm with the same vein pattern on flexor
  and extensor sides; OR no veins at all on a hanging extensor
  forearm; OR hair equally dense on flexor and extensor sides.

### 6.6 Elbow

- **Wrinkles / creases:** Transverse creases at the antecubital
  fossa (front) when flexed; fine crinkling over the olecranon
  (back) when extended.
- **Texture:** Posterior elbow (olecranon) is **thick / rough /
  dry** — extensor surface, friction, one of the driest spots
  on the arm. Anterior elbow is thin / soft.
- **Luster:** Posterior elbow: matte, low sheen. Anterior elbow:
  low sheen, slightly higher when sweating.
- **Pores / veins:** Low pore visibility. Median cubital vein
  at the anterior elbow (see §6.5) is the landmark.
- **Dark marks / tone:** Posterior elbow is often slightly
  darker / ashier than surrounding skin (thick keratin +
  friction). This is diffuse, not a spot.
- **Fake tells:** Elbow as smooth / glossy as the forearm;
  no texture difference between front and back of elbow.

---

## 7. STILETTO CONTEXT — what the shoe does to skin (≥120 mm)

This section is *not* a licence to invent shoe effects. It lists
only effects that follow from the anatomy / biomechanics above
plus the cited heel literature, and flags where the literature
does not cover a 120 mm heel.

### 7.1 What "≥120 mm" means biomechanically

- 120 mm ≈ 4.7 inches. The cited heel literature studies
  1-inch, 2-inch, and 3-inch heels. **No cited source in this
  draft studies a 120 mm (4.7-inch) heel directly.**
  Do not extrapolate a number from 3-inch data to 120 mm.
- What the 1–3 inch literature *does* say (with conflicts):
  - A 3-inch heel increases forefoot pressure by ~75% vs.
    barefoot (Michigan Foot Doctors) — **single clinical-site
    source for the 75% figure**.
  - A 2-inch heel increases forefoot load by ~50%; a 3-inch
    heel more than doubles it / pushes forefoot share to
    70–80% vs. ~40% in flat shoes (RoamingFeet) — **conflicts
    with the "75% increase" framing (different denominators:
    % increase vs. % share) — keep as a conflict, do not merge
    into one number.**
  - Another source says a 3-inch heel puts 75–90% of body
    weight on the metatarsal heads (Eskander Foot & Ankle,
    citing American Osteopathic Association) — **conflicts
    with 70–80% above; range is 70–90% across sources.**
  - A 1-inch heel increases forefoot pressure by ~20%
    (RoamingFeet) vs. "seven times more stress on the forefoot
    from a 3-inch heel than a 1-inch heel" (Eskander) —
    **these two framings are not directly comparable; do not
    combine.**
  - **Conclusion for this draft:** direction is certain
    (higher heel → much more forefoot load), magnitude at
    120 mm is **not established by the sources consulted**.
    Write "substantially higher than at 3 inches, magnitude
    unverified" — do not write a % for 120 mm.
- The foot is held in **plantarflexion** (toes-down). Chronic
  wear shortens gastrocnemius / soleus and Achilles tendon;
  the plantar fascia is functionally shortened; the forefoot
  fat pad thins / shifts with long-term wear. Source: Michigan
  Foot Doctors; RoamingFeet; Eskander; BiologyInsights.
  For a *single photo session*, the relevant effect is the
  *pose*, not the chronic adaptation: the calf is contracted,
  the Achilles is shortened in the image, the arch is raised,
  the dorsum is stretched.

### 7.2 Heel cup — compression

- **What happens:** The heel cup (posterior counter) holds the
  calcaneus. Skin over the heel is thick (plantar heel is the
  thickest plantar zone) and is compressed against the shoe.
  The posterior heel skin (Achilles / calcaneal area) is
  *bunched* where the cup meets the Achilles, and *stretched*
  where the foot plantarflexes.
- **What to expect in a real image:**
  - A slight **indentation / groove** where the heel cup edge
    meets skin, especially at the top edge of the cup.
  - Skin **bunched / folded** just above the cup (Achilles area)
    when the foot is pointed — the skin has nowhere to go.
  - **Blanching** (paling) where pressure is highest, and
    **redness** just outside the pressure zone where blood is
    displaced / reactive hyperaemia after pressure. Both can
    coexist: pale under the cup edge, pink around it.
  - No blanching / redness at all where a rigid cup touches skin
    is suspicious; a deep bruise-coloured stripe is also suspicious.
- **Fake tells:** Heel floating in the cup with a gap and no
  contact deformation; OR heel skin perfectly smooth with no
  bunching above a pointed foot; OR a uniform red ring around
  the whole heel (pressure is not uniform — it is highest at
  the cup edge / calcaneal prominence).
- **Drift:** Heel-cup redness / blanching is a *session* trait
  (depends on how long the shoe has been worn in that session).
  Do not treat it as a permanent identity mark. A render that
  *always* shows the same heel-cup mark in every image, even
  in barefoot images, is drift / copied.

### 7.3 Ball (metatarsal heads) — compression

- **What happens:** Weight shifts forward onto the metatarsal
  heads (ball). The plantar fat pad is compressed; the dorsal
  skin over the MTP joints is stretched; the toes are compressed
  together by a narrow / pointed toe box (if present) and curl
  to grip.
- **What to expect:**
  - **Dorsal MTP creases flatten** (stretched) — see §3.1.
  - **Toe IP creases deepen** (toes curling / gripping).
  - **Skin between toes is compressed** — toes touch / overlap
    slightly; there is no gap between toes that a flat foot would
    show. In a pointed toe box, the 4th–5th toes may be visibly
    squeezed.
  - **Ball skin (plantar, if visible) is flattened / spread** —
    the fat pad spreads under load; the ball looks wider than
    in a non-weight-bearing foot.
  - **Redness / blanching** at the ball where it meets the
    insole (if the sole is visible) and at the toe-box edge
    where it presses the dorsal MTP area.
  - **Callus logic:** a callus under the metatarsal heads from
    excessive pressure is a *real* long-term effect (Eskander:
    callus formation under metatarsal heads). If A has one, it
    sits under the 2nd/3rd metatarsal heads, diffuse-edged,
    slightly yellow. Do not invent a callus if A has none.
- **Fake tells:** Toes perfectly spaced with gaps in a pointed
  toe box; MTP creases deep on a fully plantarflexed foot;
  ball not widened under load; toes perfectly straight with no
  curl in a stiletto.

### 7.4 Ankle / Achilles / calf in a stiletto

- **Achilles:** Shortened in the image; skin over it bunches
  transversely. The Achilles tendon itself is *less* prominent
  when shortened (slack) than when stretched — a taut, cord-like
  Achilles on a fully pointed foot is wrong.
- **Calf:** Contracted; gastrocnemius belly bulges; skin over
  the bulge is stretched (slightly paler / shinier), skin in
  the popliteal crease bunches. The calf should look *different*
  from the same calf in flats — if it looks identical, the pose
  has not been carried through the leg.
- **Ankle bones:** Malleoli are more prominent when the foot is
  pointed (less soft tissue over them); skin over them is taut.
- **Veins:** Dorsal foot veins may be *more* visible when the
  foot is dependent / warm, *less* when elevated. In a stiletto
  standing pose, expect dorsal veins to be visible; in a seated
  pose with the foot raised, expect them to flatten.

### 7.5 Strap / edge marks (if the shoe has straps)

- **What happens:** A strap concentrates pressure on a small
  contact area (P = F/A). Capillaries are compressed → blanching
  under the strap, redness around it. Marks are *temporary*:
  they fade after pressure is removed. A source that claims a
  specific duration (e.g. "2–14 days" in a low-quality
  review-aggregation article, ChinaShoe.cc) is **single,
  low-quality source — do not cite as fact.** The medical
  literature on pressure injury says: redness that *does not
  blanch* when pressed (non-blanchable erythema) is a warning
  sign of Stage 1 pressure injury (NPIAP definition, via
  HealthEncyclo / VA). **Blanchable** redness (turns white when
  pressed, then returns) is temporary irritation. **Do not
  confuse the two in a render:** a strap mark in a fashion image
  should look like *blanchable* temporary redness / indentation,
  not like a pressure injury.
- **What to expect:** A shallow groove / pale line where the
  strap sat, with pink around it, following the strap's exact
  width and edge. The mark should *match the strap* — same width,
  same position, same angle. A mark that does not match any strap
  is invented.
- **Fake tells:** Strap with no mark at all after hours of wear
  (possible if the strap is loose, but a flag if the strap is
  tight); OR a mark wider / narrower than the strap; OR a mark
  that crosses a vein / bone without changing.

### 7.6 What the shoe does NOT change (do not "correct" these)

- **Palm / sole lightening** (§2.8 / §4.8) does not change with
  the shoe. A sole does not get darker because it is in a shoe.
- **Mole / freckle map** does not change with the shoe.
- **Vein branching pattern** does not change with the shoe
  (only prominence does).
- **Hair pattern** does not change with the shoe.
- **Base tone / undertone** does not change with the shoe
  (only local blanching / redness does).

---

## 8. Cross-part summary table — the checks that catch most errors

| Check | Pass | Fail (plastic / wrong) |
|---|---|---|
| Palm vs. dorsum tone | Palm lighter, sharp mid-axial boundary | Palm = dorsum, or palm darker |
| Sole vs. dorsum tone | Sole lighter, cream / pale-yellow | Sole = dorsum, or sole darker |
| Palm / sole hair | Zero hairs | Any hair on palm / sole |
| Palm / sole veins | No veins on palm / sole centre | Blue cords on palm / sole |
| Palm / sole sebum | No oily sheen on palm / sole | Oily gloss on palm / sole |
| Dorsal hand / foot veins | Branching blue-green network, tendons distinct | No veins, or flat blue lines, or veins = tendons |
| Knuckle / MTP creases | Transverse, over joint, depth follows flexion | Along the finger, or deep when stretched flat |
| Shin sheen | Matte, lowest on leg | Glossy like face / chest |
| Chest / upper-back sheen | Moderate, higher than limbs | Matte like shin, or oily like face |
| Back veins | Not visible | Prominent cords on back |
| SSS terminator | Warm reddish band at light–shadow edge | Grey gradient, no warm band; or whole limb glowing red |
| Specular highlight | Broken by micro-relief, confined to taut / bony spot | Smooth unbroken sheet, same gloss everywhere |
| Stiletto dorsum | MTP creases flattened, toes curled, dorsum stretched | Deep MTP trenches on a pointed foot, toes spaced |
| Stiletto calf / Achilles | Calf bulged, Achilles slack / bunched | Calf identical to flats, Achilles taut cord |
| Heel cup contact | Indentation / bunching / blanching at cup edge | Heel floating with no contact trace |

---

## 9. Conflicts, single-source items, and unverified numbers

Keep these as open items. Do not resolve them by picking the
number you like. Do not invent a number to fill a gap.

### 9.1 Conflicts (keep as conflicts)

1. **Forefoot load at 3-inch heel:** 70–80% of body weight on
   forefoot (RoamingFeet) vs. 75–90% (Eskander, citing AOA) vs.
   "~75% increase vs. barefoot" (Michigan Foot Doctors).
   These use different denominators (% share vs. % increase) and
   different populations. **Do not merge into one figure.**
2. **Eccrine gland density:** Gray's old estimates (palm ~370/cm²,
   dorsum of hand ~200/cm², forehead ~175/cm², breast / abdomen /
   forearm ~155/cm², back / legs 60–80/cm²) vs. Taylor &
   Machado-Moreira 2013 (palm 380/cm², range 241–518; sole
   395/cm², range 294–497; toes volar 540/cm²; fingers volar
   530/cm²; forehead 155/cm²; back / torso 117/cm²). Rank order
   agrees; absolute numbers differ by method / sample.
   Use rank order, not a single count.
3. **Melanocyte density, palm / sole vs. elsewhere:** LibreTexts /
   Wikipedia say "about the same number of melanocytes, activity
   differs" for skin colour in general; Yamaguchi 2004 (via
   secondary summaries) says melanocyte *density* in palm / sole
   is ~5× lower. These are not necessarily contradictory (density
   per area vs. total number; activity vs. count), but the
   5× figure is **single-study** and should not be stated as
   settled consensus without the primary paper in hand.
4. **Patella tone:** Anterior knee may be paler (stretched over
   bone) *or* darker (friction) — both are real. Which one A
   shows must be read from A, not assumed.

### 9.2 Single-source items (flagged in text, listed here)

- Corneocyte layers: face 4–8, body 11–17, palms / soles 23–71
  — StyleCraze table (secondary, citing a source not verified
  in this draft). Use as *rank order* only.
- "Shins and forearms among the lowest sebum production" —
  secondary summary (Aloe-Tallow). Rank order limbs < trunk <
  face is multi-source; the superlative "lowest" is single-source.
- Sebaceous density 400–900/cm² on scalp / forehead — Mosca et
  al. 2025 review + Nature Sci Rep 2018 agree on the range;
  treat the *range* as grounded, the *exact* site value as
  study-specific.
- Chest affected in ~30% of truncal-acne cases — GetClearSkin
  (secondary). Do not cite as epidemiology.
- Strap-mark duration "2–14 days" — ChinaShoe.cc review
  aggregation (low quality). **Do not use.** The only grounded
  statement is: temporary marks fade after pressure is removed;
  non-blanchable redness is a medical warning sign (NPIAP).
- Vellus hair "<30 micrometres thick" / "<2 mm long" —
  BiologyInsights / ClearChannel (secondary). Use as "fine,
  short, lightly pigmented" without a number if the primary
  source is not checked.
- "3-inch heel creates seven times more stress than 1-inch" —
  Eskander (secondary, no primary cited in the excerpt).
  Do not use as a ratio.

### 9.3 Numbers NOT found / NOT invented

- No verified number was found in this draft for: pore diameter
  in mm by body site; vein diameter by site; hair density
  (hairs/cm²) by leg site; the exact % forefoot load at 120 mm;
  the exact duration of a heel-cup blanch mark; the exact
  thickness of dorsal foot skin in a living (non-cadaver) subject
  by age / sex. **These are left blank on purpose.** If a later
  round needs them, find a primary source first — do not estimate.

### 9.4 What would strengthen this draft

- Primary paper for Yamaguchi et al. 2004, *J Cell Biol* (DKK1 /
  palmoplantar melanocytes) — read the paper, not summaries.
- Primary paper for Taylor & Machado-Moreira 2013, *Extreme
  Physiol Med* (eccrine density by site).
- Primary paper for the Korean biopsy study (PubMed 12375070) —
  full table by site, not the search excerpt.
- A primary biomechanics paper that actually tests heels
  ≥100 mm (not 1–3 inch), if one exists.
- Reference A itself: a per-part mole / vein / crease map made
  from the actual reference images, with pose / light noted per
  image. This draft gives the *rules* for that map; it does not
  replace it.

---

## 10. Sources consulted (verbatim URLs from search results)

- Skin face vs. body: https://www.acne.org/what-is-the-difference-between-skin-on-the-face-and-skin-on-the-body
- Regional anatomy of human integument (hair / sweat / melanocytes): https://royalsocietypublishing.org/rstb/article-abstract/252/779/447/113078/The-regional-anatomy-of-the-human-integument-with?redirectedFrom=fulltext
- Face vs. body skin: https://biologyinsights.com/is-face-skin-different-from-body-skin/
- Face vs. body skin (Helios): https://www.heliosfilter.com/blogs/news/face-skin-vs-body-skin
- Face vs. body skin (StyleCraze): https://www.stylecraze.com/articles/difference-between-skin-on-face-and-body/
- Hand appearance (PRS Global Open): https://journals.lww.com/prsgo/fulltext/10.1097/gox.0000000000000550~the-importance-of-hand-appearance-as-a-patient-reported
- Hand anatomy: https://boneandspine.com/hand-anatomy-and-function/
- Foot anatomy (dorsal ~2 mm, plantar 4–5 mm): https://www.sciencedirect.com/sdfe/pdf/download/eid/3-s2.0-B9780323041454500259/first-page-pdf
- Ridged vs. non-ridged skin (Springer): https://link.springer.com/article/10.1007/s00418-018-1701-x?error=cookies_not_supported&code=b0a1a3cd-2e98-447c-ab0b-3aa1c6bd26d7
- Foot anatomy chapter: https://s3.ap-south-1.amazonaws.com/calcutta-university/medical-dissertations/MD5013/08_Chapter%204.pdf
- Melanin / skin colour (LibreTexts): https://med.libretexts.org/@api/deki/pages/128781/pdf/3.11%253A%2bMelanin%2band%2bSkin%2bColor.pdf
- Human skin colour (Wikipedia via archive): https://www.dejavu.org/cgi-bin/get.cgi?ver=95&url=http://web.archive.org%2Fweb%2F20170326091049%2Fhttps%3A%2F%2Fen.wikipedia.org%2Fwiki%2FHuman_skin_color
- Palms / soles lighter: https://yourhealthmagazine.net/article/uncategorized/why-palms-and-soles-are-lighter-than-the-rest-of-the-skin/
- Palms lighter, DKK1 / Yamaguchi 2004 summary: https://elcizgisi.com/en/blog/why-are-palms-lighter-than-skin
- High heels / forefoot pressure: https://www.michiganfootdoctors.com/high-heels-foot-pain/
- High heels / metatarsalgia: https://www.roamingfeet.com/high-heels-metatarsalgia/
- High heels / foot health: https://eskanderfootandankle.com/blog/high-heels-and-foot-health-understanding-the-long-term-impact-on-your-feet
- Why feet hurt after heels: https://biologyinsights.com/why-do-my-feet-hurt-after-wearing-heels/
- Sebaceous gland review (Mosca et al. 2025): https://mdpi-res.com/d_attachment/cells/cells-14-00747/article_deploy/cells-14-00747.pdf
- Sebaceous density / stratum corneum lipidome (Nature Sci Rep 2018): https://www.nature.com/articles/s41598-018-29742-7?error=cookies_not_supported&code=43a8916c-aaec-4023-b69f-bb139831b93f
- Vellus hair (Cleveland Clinic): https://my.clevelandclinic.org/health/body/23098-vellus-hair-peach-fuzz
- Body hair / foot hair (Wikipedia): https://en.wikipedia.org/wiki/Foot_hair
- Skin thickness, Korean adults (PubMed): https://pubmed.ncbi.nlm.nih.gov/12375070/
- Skin thickness overview: https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/gooseflesh
- Eccrine sweat gland: https://en.wikipedia.org/wiki/Eccrine_sweat_gland
- Eccrine density by site (Taylor & Machado-Moreira 2013 via SweatExplained): https://sweatexplained.com/research/emotional-sweating-and-the-nervous-system
- Subsurface scattering: https://www.mimicproductions.com/post/what-is-subsurface-scattering-the-secret-behind-realistic-digital-human-skin
- Subsurface scattering guide: https://www.ituonline.com/tech-definitions/what-is-subsurface-scattering/
- Skin sheen / stratum corneum specular: https://vectree.io/pdf/c/anatomical-skin-rendering
- Pores, face vs. body: https://shanga.com.au/blogs/skin-education/enlarged-pores-explained-what-causes-large-pores-and-how-to-improve-their-appearance
- Superficial veins, upper / lower limb: https://www.wikilectures.eu/w/Superficial_and_Deep_Veins_of_Extremities
- Pressure / blanching, non-blanchable erythema: https://www.healthencyclo.com/en/article/non-blanchable-erythema-a-warning-sign-for-pressure-ulcers
- Pressure injury (VA): https://www.veteranshealthlibrary.va.gov/Encyclopedia/142,86326_VA

---

*End of draft. No images were generated for this file.*
