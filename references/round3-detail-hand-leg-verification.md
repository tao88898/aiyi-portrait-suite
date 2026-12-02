# Hand and leg/torso checklist verification against real-person photos

## Round 2 polish point (4) — whole-body skin per part, same template

- Date: 2026-12-02
- Source checklists: `face-and-foot-realism.md` §6 (per-body-part template) and §8
  (merged checklist), items H1–H10 (hand) and L1–L8 (leg / torso / arms).
  Checklist wording below is copied verbatim from §8.
- Status before this file: H1–H10 and L1–L8 were anatomy-grounded proposals with
  zero generation evidence (§9 G2, G3). This file does NOT add generation evidence.
  It checks each item against real-person photo descriptions and anatomy /
  population text found by text search and text fetch.
- Theory only. No image generation in this file. No invented numbers: every
  number below is a number a cited source itself states, with the source named.
- Measurement methods are NOT in this file. Measurement belongs in Round 3 only
  (see `round3-detail-measurement.md`). Nothing here prescribes how to measure,
  score, calibrate, or set a pass threshold.

## Method and honest limits — read this before using any verdict

1. **Text only, never visual.** Every verdict below rests on text: search-result
   text, fetched page text, and anatomy / population sources. Text search and
   text fetch cannot visually inspect a photograph. No photograph was visually
   inspected for any item in this file. A verdict of VERIFIED therefore means
   "supported by real-person text evidence", NOT "confirmed by looking at a
   photo". A live-browser visual pass — a human looking at actual photographs
   and checking each item against what is visible — is still open work. It is
   NOT claimed as done anywhere in this file.
2. **What counts as a source here.** Two tiers, kept separate:
   - (A) Pages actually opened with `browser.open` in this pass: Refinery29
     "Real Women Discuss Body Insecurities Photographs" (unretouched analogue
     film, no retouching) and Homegrown "BARE" by Roshni Kumar (nude /
     semi-nude, no touch-ups or edits). These two are the only full pages
     opened.
   - (B) Search-result text from open sources (anatomy textbooks and reviews,
     clinical / dermatology pages, population studies, photo-description
     snippets). These pages were NOT opened in full; only the text the search
     tool returned was used. They count as text evidence, not as opened pages.
3. **Adult sites are a main source in principle, and a weak source in this
   pass.** MetArt gallery index pages appeared in search results
   (metartintimate.com: Maxine "See Your Face", Lillie Pie "Confessions",
   Milena D "Maituse"). What the search text actually shows for them is:
   photo file sizes and resolutions, and viewer comments describing legs,
   hands-to-body poses, feet, underarm hair and body hair, and full-body nude
   sets. That is viewer commentary, not a systematic per-item check, and no
   photograph on those pages was visually inspected. The full photo sets sit
   behind "Join Now" / subscription ("Access The Full Set Of 120 Images By
   Joining MetArt Today!"). Paywalled full sets do NOT count. See
   "Login-walled / not counted" below.
4. **Verdict meanings (text-evidence verdicts only).**
   - VERIFIED — the item's real-person core claim is supported by text evidence
     in tier (A) or (B). It does NOT mean visually confirmed in a photo.
   - CONTRADICTED — a cited source directly contradicts the item as worded.
     The item needs rewording, not just more evidence.
   - UNTESTED — no supporting or contradicting real-person photo-description
     evidence was found in this pass for the item's core claim.
   - Where an item bundles several sub-claims, the verdict is for its core
     claim; sub-clauses that differ are named explicitly under the item
     ("split"). A split does not change the headline verdict, and the split is
     part of the verdict — do not quote the headline without it.
5. **Cross-shot / cross-generation clauses are not real-person claims.** Several
   items contain a clause about consistency "across shots" or "across both
   hands and across shots" (H2), or about marks being "present in A" (L5).
   Those clauses are workflow rules for generated images, not facts observable
   in a single real-person photograph. Text evidence can support the anatomy
   underneath them; it cannot verify the workflow clause itself. Each such
   clause is flagged under its item.

## Summary — per-item verification status

| Item | Verdict | One-line reason |
|---|---|---|
| H1 Finger count: exactly 5 digits per visible hand | VERIFIED | Five-digit hand is the stated norm in anatomy sources; extra digits are a named condition (polydactyly, ~1 in 500–1,000 births). |
| H2 Finger order/length pattern | VERIFIED | Order middle > ring ≈ index > little, thumb shortest/thickest at base, is supported; index/ring order varies by person and sex. "Across shots" clause is a workflow rule, not testable here. |
| H3 Knuckle creases anchored at MCP/IP joints; three palmar creases, tethered | VERIFIED | Three palmar creases + MCP/IP creases, tethered to deep fascia, confirmed. Precision correction: most creases lie near, not directly over, the joint. |
| H4 Dorsal vs palmar skin correct | VERIFIED | Dorsum thin/mobile/hairy/veiny; palm thick, glabrous, ridged, no hair, no sebaceous glands, no superficial veins — all confirmed. |
| H5 Nails: short, clean, curved over fingertip pulp, cuticle line visible | VERIFIED* | *Anatomy clauses verified (curve follows fingertip/root, cuticle defined). Styling clauses ("short", one solid polish colour, no art, no cloned nails) are UNTESTED as real-person claims. |
| H6 Skin texture: pores/fine lines on dorsum at close crop | VERIFIED | Close-crop / macro photo descriptions and a topography study show pores and fine lines on hand/finger skin. "No over-sharpened pore dots" is a generation-artifact clause, not a real-person fact. |
| H7 Sheen localised: knuckles/dorsal ridges shinier, palm matte | UNTESTED | Knuckle highlights have partial support; the specific knuckles-shinier / palm-matte mapping has no direct real-person photo-description evidence in this pass. |
| H8 Veins follow anatomy: dorsal venous arch, radial/ulnar drainage | CONTRADICTED | Drainage to cephalic (radial) / basilic (ulnar) is verified, but a consistent dorsal venous "arch" is contradicted: in an 804-hand study 75% of hands showed no connection between the veins. |
| H9 Left/right asymmetry: hands are not mirror clones | VERIFIED | Dominant hand larger (2–4% in one source) with bilateral bone asymmetry documented. Vein-pattern and crease-depth L/R sub-clauses are UNTESTED in this pass. |
| H10 Hand pose matches the phase | UNTESTED | No real-person photo-description evidence was found for phase-matching as a rule. Rest-flexion detail only. |
| L1 Skin texture visible at close crop on every visible part | VERIFIED | Texture (pores, fine lines, fine hairs) at close crop is documented for hand, arm/leg, face, abdomen and knee. "Every" part is not exhaustively covered — back/chest close-crop pore evidence was not found. |
| L2 Sheen localised per part (shin/collarbone/shoulder shinier; calf/abdomen/back more matte) | UNTESTED | Bony-vs-fleshy optical difference has principle support; the specific per-part mapping has no direct evidence in this pass. |
| L3 Veins where anatomy puts them (shin/calf/forearm/chest faint; abdomen/back almost none) | VERIFIED | GSV inner shin / SSV back of calf / forearm cephalic-basilic routes confirmed; abdomen/back normally hidden by fat/thicker dermis. Qualification: the GSV trunk itself is usually NOT visible — what shows are tributaries. |
| L4 Creases/folds only where joints bend or load folds skin | VERIFIED | Joint creases (knee, elbow, wrist, fingers) from tethered folds, and variable folds (abdomen, waist) from movement/gravity/fat, are confirmed. The "no random wrinkles" absence half is not directly evidenced. |
| L5 Marks consistent: mole/freckle/scar/stretch mark in A present, correct side/position/size | VERIFIED | Moles are age-stable position markers; pigmented-mark patterns are point-matched across photos of the same person in the literature. Qualification: raised moles can grow; stretch-mark colour fades pink → white. |
| L6 Tone matches the rest of the body under this light (face = hands = legs = torso) | CONTRADICTED | As worded (flat equality, "="), contradicted: face and hands are commonly darker than covered torso because of chronic sun exposure; tone varies by body region. Needs rewording to a gradient. |
| L7 Pressure/compression only where something pressed — faint, horizontal, exactly where it sat | VERIFIED | Sock/stocking band lines: faint ring, fades in minutes, mirrors the exact cuff line — confirmed by several sources. |
| L8 Left/right asymmetry preserved (calf size, vein pattern, hair density, crease depth differ) | VERIFIED | Calf-size asymmetry is well supported (dominant-leg calf bigger; 0.5–1.5 cm difference normal in >60% of adults in one tailoring-source summary). Vein-pattern, hair-density and crease-depth L/R sub-clauses are UNTESTED. |

Tally: VERIFIED 13 (including H5* with its split) · CONTRADICTED 2 (H8, L6) ·
UNTESTED 3 (H7, H10, L2). Total 18.

Two items need rewording before they are used as pass/fail rules (see
"Corrections register"): H8 (drop "arch" as a universal) and L6 (replace flat
equality with a sun-exposure gradient). The three UNTESTED items (H7, H10, L2)
must not be treated as verified rules; they remain proposals awaiting the
visual pass.

---

## HAND — H1–H10

### H1 — Finger count: exactly 5 digits per visible hand (4 fingers + thumb); no extra, missing, or fused fingers; each finger has its own knuckle and nail where visible. **Reject on fail.**

- Verdict: **VERIFIED**
- Evidence:
  - JaypeeDigital, hand surface anatomy: "Each hand consists of five
    rays/digits (standard nomenclature: thumb, index, long, ring, and small
    fingers), a palmar and a dorsal surface" —
    https://jaypeedigital.com/eReader/chapter/9781907816321/ch1
  - Plastic Surgery Key, examination of the hand: "The five digits include
    the thumb and the four fingers, namely the index (IF), long (LF), ring
    (RF), and small finger (SF)" —
    https://plasticsurgerykey.com/1-examination-of-the-hand-and-wrist/
  - Britannica, polydactyly: "condition that is present at birth in which a
    person has more than five fingers on a hand or more than five toes on a
    foot … Polydactyly occurs in an estimated 1 in 500–1,000 births" —
    https://www.britannica.com/science/polydactyly
  - The same 1-in-500–1,000 figure is repeated by ScienceABC and Biology
    Insights — https://www.scienceabc.com/humans/polydactyly-six-fingers-more-useful-than-five-fingers ;
    https://biologyinsights.com/how-many-people-have-6-fingers-and-why/
- What this supports: five digits is the stated norm; more than five is a
  named congenital condition, not the default. The "reject on fail" line is
  therefore consistent with real-person anatomy as a default rule.
- What remains untested: no photograph in this pass was visually counted
  finger by finger. Photo-description text (MetArt comments mentioning hands,
  feet and full-body sets; Refinery29 / Homegrown unretouched photos) does
  not record finger counts per photo. Per-photo visual counting is open work.
- Note: the 1-in-500–1,000 rate means an extra digit is rare but not
  one-in-a-million; a portfolio model is expected to have five digits, and a
  sixth digit in a generated image is a fail against the model's own hand,
  not against the population rate.

### H2 — Finger order/length: index/ring length pattern consistent across both hands and across shots; thumb thickest at base, little finger smallest; no two fingers identical. **Reject on fail.**

- Verdict: **VERIFIED** (anatomy core; workflow clause flagged below)
- Evidence:
  - ScienceInsights, finger lengths in young adults: "the middle finger
    averages about 7 cm, the ring and index fingers about 6.4 to 6.6 cm, the
    little finger about 5.3 cm and the thumb about 5 cm" ; "The order of the
    fingers is close to universal, but the exact proportions differ from
    person to person" ; "The index and ring finger are only about 1.6 mm
    apart on average, so your index may well be longer than your ring finger
    and still be perfectly normal" —
    https://scienceinsights.org/how-long-are-fingers-average-lengths-and-why-they-vary/
  - J Anat. 2008 (Medscape abstract, 3,172 radiographs): hands classified
    visually into Type 1 (index longer than ring), Type 2 (index = ring),
    Type 3 (index shorter than ring); "Prevalence of Type 3 hand was 61% in
    men and 37% in women" ; "The ratio is symmetrical with only very small
    differences between right and left hands" (mean right–left difference
    −0.001 for the phalangeal ratio) —
    https://reference.medscape.com/medline/abstract/18005121
  - Proc. R. Soc. B / PMC: "in men, the 2nd digit tends to be shorter than
    the 4th, while in women the 2nd digit tends to be of the same size or
    slightly longer than the 4th, although the sexes overlap to a great
    extent" — https://pmc.ncbi.nlm.nih.gov/articles/PMC2781964/
- What this supports: middle longest, little smallest, thumb shortest in
  length; index/ring order varies (all three types occur) and is broadly
  symmetric left/right. The checklist's "index/ring length pattern
  consistent across both hands" is supported as a left/right symmetry claim.
- What this does NOT support, and what is flagged: "consistent … across
  shots" is a cross-generation workflow rule, not a real-person fact. No
  real-person photo can verify consistency across generated shots. That
  clause is untestable by this method and stays a workflow rule.
- Precision note: "no two fingers identical" is true as exact equality
  (index vs ring differ by ~1.6 mm on average) but index and ring are close
  enough that in a photograph they can look near-equal. Do not use H2 to
  reject a hand solely because index and ring look the same length at a
  glance; the checkable claim is the order pattern for that model, kept the
  same across shots.

### H3 — Knuckle creases anchored at MCP/IP joints; palm creases (three) present and tethered; no random wrinkles on the dorsum. **Reject on fail.**

- Verdict: **VERIFIED** (with a precision correction)
- Evidence:
  - JaypeeDigital: "Thick skin creases: Seen over the wrist joint (proximal
    and distal wrist creases), the palm (three palmar skin creases), and over
    the metacarpophalangeal (MCP) and interphalangeal (IP) joints of the
    fingers. These skin creases are tethered to the deep fascia, which
    stabilize the palmar skin and prevent skin gliding over the hand when
    handling objects" ; "if a flexion crease is absent, this means that the
    underlying joint has not been moving" —
    https://jaypeedigital.com/eReader/chapter/9781907816321/ch1
  - TeachMe Orthopedics, surface anatomy: "Two creases are present over the
    proximal interphalangeal (PIP) joints … only one crease is found adjacent
    to the metacarpophalangeal (MCP) and distal interphalangeal (DIP)
    joints" ; "only one of the 17 creases (the thumb MCP joint) lies directly
    over the joint. Look at your own hand and note that the MCP flexion
    crease lies at the midpoint between the MCP and PIP joints" —
    https://teachmeorthopedics.info/surface-anatomy/
  - ASU / Dupuytren review: "there are creases on the dorsum of the fingers,
    which lie approximately over the MCP, PIP, and DIP joints" —
    https://research.asu.edu.eg/bitstream/12345678/14968/1/92199Shereef%20Abd%20El%20Azeem%20Final.pdf
  - Musculoskeletal Key: "The distal palmar crease marks the volar location
    of the metacarpophalangeal (MCP) joints" —
    https://musculoskeletalkey.com/the-wrist-and-hand-3/
- Precision correction: "anchored at MCP/IP joints" is correct as a
  tethering claim, but "directly over the joint" is wrong as a position
  claim for most creases — the MCP crease sits about midway between MCP and
  PIP. The checklist wording ("anchored at") survives; any stricter reading
  ("crease line sits exactly on the joint line") does not.
- What remains untested: "no random wrinkles on the dorsum" is an absence
  claim. Dorsal finger creases over MCP/PIP/DIP are documented (above), but
  no photo-description evidence in this pass enumerates which dorsal wrinkles
  are present vs absent in real hands. The visual pass still has to confirm
  that real dorsal hands do not show wrinkles away from the joints.

### H4 — Dorsal vs palmar skin correct: dorsum thin, veins/tendons/fine hairs visible; palm thick, glabrous, ridged, no hair, no surface veins. A veiny or hairy palm = fail. **Reject on fail.**

- Verdict: **VERIFIED**
- Evidence:
  - JaypeeDigital: "On the palm, the skin is composed of thick keratinized
    papillary squamous epithelium" ; "The dorsal skin is supple, thin, and
    mobile" ; "the palm … thick glabrous (hairless) skin with noticeable skin
    creases" ; "the dorsal surface is covered with thin mobile skin
    containing hair follicles" ; "On the dorsum of the hand, the skin is thin
    owing to the much thinner dermis and epidermis" —
    https://jaypeedigital.com/eReader/chapter/9781907816321/ch1
  - Chaurasia, Human Anatomy Vol. 1 (via FlipHTML5): "The superficial veins
    run away from pressure points. Therefore, they are absent in the palm
    (fist area)" ; "Most of the blood from the palm courses through veins
    passing around the margins of the hand and also by perforating veins" —
    https://fliphtml5.com/rjnvk/inmx/bd-chaurasias-human-anatomy-volume-1/111/
  - Cosmetics & Toiletries (snippet; full text registered-users only, see
    not-counted list): "The palm of the hand is often described as glabrous,
    meaning it is smooth and lacks hair. This means palmar skin also lacks
    lipid-producing sebaceous glands" ; "the palm has numerous eccrine sweat
    glands" ; "The skin of the dorsum is notably thinner and more pliable
    than palmar skin" ; "the dorsum has fine hairs, especially over the first
    bones of the fingers" —
    https://www.cosmeticsandtoiletries.com/research/literature-data/article/22937933/the-flip-sides-of-hand-skin-aging-how-dorsal-differences-present-a-novel-market-opportunity
  - Surf Skin Lab: "The skin on the palms … a much thicker stratum corneum,
    a very high density of sweat glands, no hair follicles and effectively no
    sebaceous glands" ; "The dorsal skin, the back of the hand, is … thin,
    poorly padded" — https://www.surfskinlab.co.uk/cold/hand-skin-in-cold-water
  - Elsevier, dorsal venous network: "The palmar venous drainage is
    insufficient and blood of the palm of the hand is drained primarily by
    the dorsal venous network via the intercapitular veins" —
    https://www.elsevier.com/resources/anatomy/cardiovascular-system/veins/dorsal-venous-network-of-hand/17151
- What this supports: every element of H4 — thin veiny/hairy dorsum vs
  thick glabrous ridged palm with no superficial veins. The "veiny or hairy
  palm = fail" line matches the anatomy: superficial veins are absent in the
  palm because veins run away from pressure points.
- Qualification: deep palmar arches exist (superficial and deep venous
  palmar arches, under the palmar aponeurosis / lumbricals), but they are not
  surface-visible. H4 says "no surface veins", which is the correct scope.

### H5 — Nails: short, clean, curved over fingertip pulp, cuticle line visible; polish (if any) one solid colour, no art, no cloned nails. **Reject on fail.**

- Verdict: **VERIFIED*** — *split: anatomy clauses VERIFIED; styling clauses UNTESTED (see below). Counted as VERIFIED in the tally only with this split attached.
- Evidence (anatomy clauses):
  - Nailicy, healthy nail appearance: "nails should appear smooth, uniform
    in color" ; "a slightly whitish half-moon shape at the base called the
    lunula" ; "Cuticles: Clear, smooth, and well-defined without redness or
    swelling" ; "Shape: Smooth, evenly curved from cuticle to tip, slightly
    rounded or squared edges" —
    https://nailicy.com/article/what-are-nails-supposed-to-look-like
  - ScienceInsights, why nails curve: "Most nails have some natural downward
    curve" ; "the curve of the root, and of the fingertip bone beneath it,
    sets the curve of the nail. A highly curved fingertip produces a highly
    curved nail, and a flatter one produces a flatter nail" ; "In clubbing,
    the tissue under the nail thickens, the fingertip becomes rounded and
    bulbous, and the nail curves over it" —
    https://scienceinsights.org/why-is-my-nail-curving-down-causes-and-when-to-worry/
  - Cosmetology Q&A (Brainly): "For a natural effect, the shape of the
    fingernails should conform to the shape of the fingertip" —
    https://brainly.com/question/48345484
- What this supports: the nail curves over the fingertip pulp (the curve
  follows root + fingertip bone), and a defined cuticle line is part of a
  healthy nail. "Curved over fingertip pulp" is therefore a real-person
  claim, not a styling invention.
- What is UNTESTED as a real-person claim (styling clauses): "short" — no
  source in this pass defines a universal short length for real fingernails;
  real nail length varies, and long nails are common in real-person photos.
  "Polish (if any) one solid colour, no art, no cloned nails" — no
  real-person photo evidence supports this as a fact about real people; real
  photos show varied polish including art, and "cloned nails" (identical
  nails) is a generation-artifact concern, not something real hands exhibit
  or fail. These clauses are portfolio styling choices. They may stay as
  styling rules, but they must not be cited as verified against real-person
  photos.

### H6 — Skin texture: pores/fine lines on dorsum at close crop; no poreless plastic; no over-sharpened pore dots.

- Verdict: **VERIFIED**
- Evidence:
  - PubMed, "Human cutaneous topography" (photographic technique, normal
    young adults): "With this method, the fine lines of the skin appear as
    furrows or folds. The furrows demarcate units of epidermal structure" ;
    surface features fall into four patterns including dermatoglyphic and
    hair-bearing; MeSH terms include Fingers, Hand, Knee, Abdomen —
    https://pubmed.ncbi.nlm.nih.gov/467103/
  - Instagram macro photo description (search snippet; post itself
    login-walled, not counted as opened): "an extreme close-up macro
    photograph of human skin … shows detailed skin texture including pores,
    fine lines, and a prominent diagonal crease or fold" —
    https://www.instagram.com/p/DUl7biGkjwh/
  - Instagram close-up description (search snippet; login-walled): "a very
    close … photograph … Visible details include skin texture, numerous
    pores, and fine hair follicles" (arm or leg) —
    https://www.instagram.com/p/DepDpfGiv7E/
  - Facebook close-up description (search snippet; login-walled): "a person's
    lower leg … The skin shows natural texture including fine hair, visible
    pores commonly called 'strawberry legs'" —
    https://www.facebook.com/permalink.php?story_fbid=pfbid0iGRsh5j57ZrePCdDgKduhNEiMLmXEMFDR28qsdK22jZ7gQmSbrf8gKU3e7Rg36kwl&id=61563410672117
  - Refinery29 (opened): unretouched analogue-film portraits; subjects
    describe freckles, skin problems and stretch marks as visible in the
    photos — https://www.refinery29.com/en-gb/body-insecurities-women-naked
  - Homegrown BARE (opened): "highlights the textures, forms, colours of the
    body in its purest natural form with no edits" ; "every freckle, stretch
    mark, dimple, mole, roll, fold and bit of cellulite … photographed in
    their natural state" —
    https://homegrown.co.in/homegrown-voices/an-indian-photo-series-lays-bare-the-raw-beauty-of-human-anatomy
- What this supports: at close crop, real skin shows pores and fine lines;
  poreless skin is not what a close crop of a real hand looks like.
- What is not a real-person claim: "no over-sharpened pore dots" describes a
  generation / retouching artifact (pores drawn too crisply). No real-person
  source sets a sharpness line for pores. That half of H6 is a generation
  guardrail, not a verified real-person fact.

### H7 — Sheen localised: knuckles/dorsal ridges shinier, palm matte; no uniform gloss.

- Verdict: **UNTESTED**
- Evidence (partial, not sufficient):
  - Vectree, dermatological anatomy and skin rendering: "skin its specular
    reflection: small, sharp highlights on the nose, forehead, lower lip and
    knuckles. Because the surface is microscopically uneven, these highlights
    are broken and scattered, never as clean as the highlight on glass" ;
    "fleshy areas glow and bony areas (temple, wrist, shin) look cooler and
    harder" — https://vectree.io/pdf/c/anatomical-skin-rendering
  - This supports "knuckles carry small sharp highlights" and a bony-vs-
    fleshy optical difference in principle.
- Why UNTESTED, not VERIFIED: no source in this pass directly describes a
  real person's hand with knuckles/dorsal ridges shinier and the palm matte,
  and no photo description compares dorsal vs palmar sheen. The palm half is
  actively uncertain: the palm has no sebaceous glands but the highest
  density of eccrine sweat glands (see H4 sources), and §6.2 itself describes
  the palm as "slightly damp-looking from sweat" — damp sweat sheen and
  "matte, never glossy" sit uneasily together, and no source in this pass
  resolves which the camera sees. "No uniform gloss" as a generation
  guardrail is plausible from skin optics (diffuse + specular reflection,
  §2.2) but was not evidenced by a real-person photo description in this
  pass.
- What would change this: a visual pass in which real-hand photos are looked
  at and dorsal vs palmar sheen is recorded per photo (flagged as open work,
  not done here).

### H8 — Veins follow anatomy: dorsal venous arch, radial/ulnar drainage; veins differ left/right; no random blue lines.

- Verdict: **CONTRADICTED** (as worded — the "arch" half; drainage half verified)
- Evidence for the verified half (drainage):
  - Elsevier: "The veins of the dorsal venous network coalesce on the radial
    aspect with digital veins of the thumb and form the cephalic vein.
    Conversely, on the ulnar aspect, the network coalesces with the digital
    veins of the little finger and forms the basilic vein" —
    https://www.elsevier.com/resources/anatomy/cardiovascular-system/veins/dorsal-venous-network-of-hand/17151
  - Chaurasia: "The efferents of dorsal venous arch are the cephalic and
    basilic veins" —
    https://fliphtml5.com/rjnvk/inmx/bd-chaurasias-human-anatomy-volume-1/111/
- Evidence contradicting the "arch" half:
  - J. Anatomical Society of India (Ovid), "Do we have a Dorsal Venous Arch
    on the Dorsum of the Hand": infrared vein illumination of 804 hands of
    students and staff; "Four different patterns were recognized; 75% of the
    studied veins were not connected at all, 12% showed a connection between
    only two veins, and 12% of the hands showed no specified pattern. A
    connection between all superficial veins … was found in a negligible
    percentage of < 1%" ; "there is a lack of a consistent and well-formed
    dorsal venous arch on the dorsum of the hand in the majority of
    individuals tested" —
    https://www.ovid.com/jnls/joai/fulltext/10.4103/jasi.jasi_2_24~do-we-have-a-dorsal-venous-arch-on-the-dorsum-of-the-hand
  - The same Elsevier page notes the network "forms a dorsal arch (Tubbs et
    al., 2016)" in 70% of individuals — i.e. the sources conflict (70%
    arch vs 75% no connection), and the 804-hand direct-observation study is
    the stronger real-person evidence against a universal arch. The
    checklist as worded presents the arch as the rule; real hands mostly
    show a variable network / plexus instead.
- Other sub-clauses: "veins differ left/right" — no direct vein-pattern
  left/right study was found in this pass; the closest evidence (2D:4D
  ratio "symmetrical with only very small differences between right and left
  hands", J Anat. 2008) concerns finger length, not veins. UNTESTED.
  "No random blue lines" — no photo-description evidence enumerates random
  vs anatomical blue lines; UNTESTED as a photo claim.
- Correction (see Corrections register): reword to "dorsal venous network /
  plexus, variable pattern; drainage to cephalic (radial) and basilic
  (ulnar)".

### H9 — Left/right asymmetry: hands are not mirror clones (size, vein pattern, crease depth, callus).

- Verdict: **VERIFIED** (size core; three sub-clauses untested)
- Evidence (size):
  - HealthEncyclo, average male hand size: "always measure your dominant
    hand first, as it is typically 2% to 4% larger due to greater muscular
    development and bone density from years of preferential use" ; "Dominant
    hand asymmetry is physiologically normal … The dominant hand typically
    exhibits 1-4% greater bone density, muscle cross-sectional area, and
    connective tissue thickness" —
    https://www.healthencyclo.com/en/article/average-male-hand-size-measurements-factors-and-health-insights
  - CliffsNotes summary of Plato, Wood & Norris (1980) and Roy, Ruff & Plato
    (1994): "individuals with a dominant hand exhibit visible differences in
    bone measurements compared to their non-dominant hand" ; second-metacarpal
    bilateral asymmetry — https://www.cliffsnotes.com/study-notes/11672845
  - PubMed, HRpQCT laterality study: "despite a significant lateralization
    in grip strength for all patients, the endostructural variability between
    dominant and non-dominant sides was limited" —
    https://pubmed.ncbi.nlm.nih.gov/28421607/ — i.e. bone micro-architecture
    asymmetry is limited even when grip strength is lateralised; size
    asymmetry is small, not dramatic.
  - MedBound Hub: "having a dominant side … the muscles here tend to grow
    larger than those on the less utilized side" —
    https://www.medboundhub.com/t/one-side-of-your-body-is-asymmetric-why-does-that-happen/25164
- What this supports: hands are not mirror clones in size; the dominant hand
  is slightly larger. The "not mirror clones" core is verified.
- Untested sub-clauses: vein pattern differing left/right, crease depth
  differing left/right, and callus differing left/right — no source in this
  pass directly evidences any of the three for hands. They are plausible
  (use-dependent callus is documented in general terms for occupations), but
  plausible is not verified. Do not cite H9 as verified for vein pattern,
  crease depth, or callus until the visual pass checks them.

### H10 — Hand pose matches the phase: grip, touch, or rest is consistent with standing/walking and with what the hand is holding; no floating or rubber-bent fingers.

- Verdict: **UNTESTED**
- Evidence (only a rest-pose fragment):
  - Musculoskeletal Key: "The MCP and interphalangeal (IP) joints should
    have slight flexion at rest, and the fingers should line up parallel to
    each other and pointing toward the thenar and hypothenar eminences" —
    https://musculoskeletalkey.com/the-wrist-and-hand-3/
  - That supports a rest-hand detail (slight flexion, parallel fingers), not
    the phase-matching rule.
- Why UNTESTED: no source in this pass describes real-person photographs in
  terms of hand pose matching a standing/walking phase, or grip matching the
  held object, as a checkable rule. "No floating or rubber-bent fingers"
  describes generation failure modes (a hand detached from contact, fingers
  bent beyond joint range); no real-person photo description in this pass
  evidences a boundary for it. H10 is a coherence rule for generated images.
  It is not contradicted — real hands obviously do grip, touch and rest
  consistently — but "obviously" is not evidence, and this file does not
  upgrade it to VERIFIED on that basis.

---

## LEG / TORSO / ARMS — L1–L8

### L1 — Skin texture visible at close crop on every visible part (pores, fine lines, fine hairs where anatomy puts them); no poreless plastic anywhere.

- Verdict: **VERIFIED** (multi-part core; "every" not exhaustively covered)
- Evidence:
  - PubMed, "Human cutaneous topography": fine lines appear as furrows /
    folds in normal young adults; patterns cover abdomen, fingers, hand and
    knee — https://pubmed.ncbi.nlm.nih.gov/467103/
  - Rutgers skin-texture database paper (Heriot-Watt PDF): "Human skin is a
    complex surface, with fine scale geometry" ; database of "more than 3500
    images" of normal skin and disorders, including face locations and an
    upper-arm example and a below-knee example —
    http://www.macs.hw.ac.uk/~mjc/texture2003/tar/texture03-camera-ready/cam-rdy-ab014.pdf
  - Instagram / Facebook close-up descriptions (search snippets; posts
    login-walled, not counted as opened): macro skin showing "pores, fine
    lines"; arm/leg close-up showing "skin texture, numerous pores, and fine
    hair follicles"; lower leg showing "natural texture including fine hair,
    visible pores commonly called 'strawberry legs'" (URLs in H6 above).
  - Refinery29 (opened): unretouched portraits in which freckles, skin
    problems and stretch marks are visible as photographed —
    https://www.refinery29.com/en-gb/body-insecurities-women-naked
  - Homegrown BARE (opened): "every freckle, stretch mark, dimple, mole,
    roll, fold and bit of cellulite … photographed in their natural state" —
    https://homegrown.co.in/homegrown-voices/an-indian-photo-series-lays-bare-the-raw-beauty-of-human-anatomy
  - Bored Panda, "Real Beauty … Instead Of Photoshop" (search text): "Skin
    Texture And Wrinkles"; "Hip Dips (Aka Normal Body Anatomy), Skin
    Texture, Rolls, Stretch Marks" —
    https://2.boredpanda.com/unedited-real-beauty-pics/?media_id=4341555&all_submissions=true
- What this supports: at close crop, real skin on hand, arm/leg, face,
  abdomen and knee shows pores, fine lines and (where anatomy puts them)
  fine hairs. Poreless skin at close crop is not what real skin looks like.
- Scope limit: "every visible part" is universal. Close-crop pore evidence
  for the back and the chest specifically was not found in this pass. L1 is
  VERIFIED for the parts evidenced; do not quote it as verified for back or
  chest close-ups until the visual pass looks at them.

### L2 — Sheen localised per part (shin/collarbone/shoulder shinier, calf/abdomen/back more matte); no uniform gloss, no uniform matte.

- Verdict: **UNTESTED**
- Evidence (principle only, not the mapping):
  - Vectree: "fleshy areas glow and bony areas (temple, wrist, shin) look
    cooler and harder" ; specular reflection gives "small, sharp highlights
    on the nose, forehead, lower lip and knuckles" —
    https://vectree.io/pdf/c/anatomical-skin-rendering
  - Polycount, specular colour discussion: "Skin on the other hand is very
    complex in its layers, opacity and colors … on the cheek bone you might
    want something closer to white as it won't be as fleshy or thick" —
    https://polycount.com/discussion/50391/specular-color-help
  - These support a bony-vs-fleshy optical difference in principle, and name
    the shin as a bony area — but neither source states the checklist's
    mapping (shin / collarbone / shoulder shinier; calf / abdomen / back
    more matte), and no photo description in this pass compares sheen across
    those parts in one person.
- Why UNTESTED, not VERIFIED: the item's checkable content is exactly the
  per-part mapping, and that mapping has no direct evidence here. The
  "no uniform gloss, no uniform matte" half is plausible from skin optics
  (diffuse + specular reflection, fine relief breaking specular into small
  highlights, §2.2) but was not evidenced by a real-person photo description
  in this pass either.
- Do not use L2 as a verified rule. It stays a proposal until the visual
  pass records sheen per part from real photos.

### L3 — Veins where anatomy puts them (shin/calf/forearm/chest faint; abdomen/back almost none); no random or mirrored vein maps.

- Verdict: **VERIFIED** (with a qualification on the leg veins)
- Evidence:
  - Cleveland Clinic, saphenous vein: "Your great saphenous vein extends
    from your foot to your upper thigh. Your small saphenous vein extends
    from your foot to the back of your knee" ; both "begin on the top of your
    foot" from "the dorsal venous arch of the foot" ; great saphenous "travels
    upward along the inner surface of your leg", small saphenous "travels up
    the back of your calf" —
    https://my.clevelandclinic.org/health/body/23946-saphenous-vein
  - AccessSurgery: great saphenous "is found anterior to the medial malleolus
    at the ankle. As it ascends in the calf …" ; small saphenous "arises from
    the superficial dorsal venous arch behind the lateral malleolus … curves
    toward the midline of the posterior calf" —
    http://accesssurgery.mhmedical.com/content.aspx?bookid=3532&sectionid=291225157
  - Phlebo.uz: "The GSV … starts on the top of the foot, passes in front of
    the inner ankle bone, climbs along the inner side of the shin" ; "The SSV
    starts at the outer edge of the foot, passes behind the outer ankle bone
    and climbs up the back of the calf" ; and the qualification — "The main
    trunk of the GSV does not sit directly under the skin. It lies in its own
    sheath between layers of fascia … That is why in most people a healthy
    GSV cannot be seen. What you usually see under the skin are its
    tributaries" — https://phlebo.uz/en/blog/veny-nog-anatomiya-bpv-mpv
  - Forearm: BiologyInsights — "For most people, the forearms and hands are
    among the first places veins pop out … even modest fat loss can expose
    the cephalic and basilic veins that run along the forearm" —
    https://biologyinsights.com/does-weight-loss-cause-veins-to-show/ ;
    VeinCare — "Common superficial veins of the upper limbs include the
    cephalic and basilic veins" ; "Having visible superficial veins does not,
    by itself, mean that a person has venous reflux" —
    https://veincare.com.au/ambulatory-phlebectomy-for-varicose-veins-arms/
  - Chest / abdomen / back: BiologyInsights — "On the trunk or thighs, more
    fat and thicker dermis keep most veins hidden" ; "The inner wrist, the
    back of the hand, the crook of the elbow, and the temples are all spots
    where veins commonly show through" —
    https://biologyinsights.com/why-can-i-see-my-veins-through-my-skin/ ;
    Premier Vein — "New prominent veins on the abdomen, groin, chest or one
    leg can signal a blocked deep vein and should be checked promptly" ; "New
    collateral veins … on the abdomen, chest, groin or one thigh" are "not
    common" — https://premiervein.com/why-are-my-veins-so-visible/
- Qualification: L3 says "shin/calf … faint". The GSV trunk itself is usually
  NOT visible in most people; what is faintly visible on the shin/calf are
  tributaries. The checklist should not be read as "the GSV trunk shows as a
  faint line up the shin". Chest "faint" is likewise conditional: chest veins
  show mainly in lean / fair-skinned people or at low body fat (see the
  forearm/chest sources), and newly prominent chest/abdomen veins are a
  medical red flag, not a portfolio default. "Abdomen/back almost none" is
  supported.
- "No random or mirrored vein maps": no photo-description evidence in this
  pass enumerates random vs anatomical vein maps; UNTESTED as a photo claim,
  attached to a VERIFIED anatomy core.

### L4 — Creases/folds only where joints bend or load folds skin (knee, elbow, waist, neck, ankle); no random wrinkles on a straight, relaxed limb or a flat back.

- Verdict: **VERIFIED** (joint-crease core; absence half not directly evidenced)
- Evidence:
  - Cinderella Layer, fascia tethers: "Tethers at the midaxial (lateral)
    lines of hinge joints are tight and deeply anchored around the joint
    capsules. They form the origin of the creases and folds in the skin seen
    around the knees, elbows, wrists and finger joints. Like an accordion or
    Roman shade, these lateral tethers help store redundant skin as folds in
    extension that can then be used when you bend or flex your joints" —
    https://cinderellalayer.com/media/accordionlike-tethers
  - BiologyInsights, skin folds: "Fixed folds are genetically predetermined
    and occur at predictable locations, such as over joints (elbows, knees,
    fingers)" ; "Variable folds are formed by the interaction of movement,
    gravity, and the subcutaneous fat layer. These are often seen in areas
    like the abdomen, under the chin, or in the armpit" ; "The primary
    function of skin folds is to facilitate an unrestricted range of motion
    at the joints they cover" —
    https://biologyinsights.com/what-are-skin-folds-and-why-do-they-matter-2/
  - HarlanMD / MSD Manual, flexural sites: "Flexural eczema is eczema in the
    creases where your joints bend, mostly the inner elbows and backs of the
    knees" ; "Flexural areas are the parts of the body where skin folds or
    creases, such as behind the knees and the inner folds of the elbows" —
    https://harlanmd.com/blogs/smartlotion-blog/flexural-eczema ;
    https://www.msdmanuals.com/home/multimedia/image/atopic-dermatitis-flexural-areas-1
- What this supports: creases/folds belong at joints (knee, elbow, wrist,
  fingers) and where movement/gravity/fat folds skin (abdomen, waist, under
  chin, armpit). Neck lines from flexion and waist folds when seated/bent
  (§6.5) are consistent with the variable-fold mechanism.
- What remains untested: "no random wrinkles on a straight, relaxed limb or
  a flat back" is an absence claim; no photo-description evidence in this
  pass surveys straight relaxed limbs and flat backs for absence of wrinkles.
  The visual pass still has to confirm the absence half.

### L5 — Marks consistent: every mole/freckle/scar/stretch mark in A present, correct side/position/size; none added, none erased.

- Verdict: **VERIFIED** (position/side persistence; size and colour need tolerance)
- Evidence:
  - Science and Justice 57 (2017), via Academia: "Using the position of
    moles as a reference point for recognition of the same person on
    age-different images seems to be a useful method … it can be concluded
    that moles represent age-stable facial features that may be considered
    for preliminary recognition" ; "Usually large moles (flat or raised) do
    not disappear" ; "Siskind et al. observed the tendency to increase in
    size among raised but not among flat moles" —
    https://www.academia.edu/180945075/Recognition_of_children_on_age_different_images_Facial_morphology_and_age_stable_features
  - Park et al., IEEE Trans. Inf. Forensics Security 2010 (MSU PDF): "Facial
    marks can also be useful to differentiate identical twins whose global
    facial appearances are very similar" ; scars, moles and freckles are
    "representative examples of the local facial features" used to improve
    face-image matching — https://cse.msu.edu/~rossarun/BiometricsTextBook/Papers/OtherBiometrics/Park_SoftBioFace_TIFS10.pdf
  - US Patent SG185245A1: "Relatively permanent pigmented or vascular skin
    marks (RPPVSM) include but are not limited to nevi, lentigos, ephilides,
    seborrheic keratoses, and cherry hemangiomas. Locations of RPPVSM in
    different images of people are point matched" for personal identification
    in photographs — https://patents.google.com/patent/SG185245A1/en
  - Refinery29 (opened): Raph's freckles "around my lips" are described as a
    stable, identifying feature ("they're a really integral part of who I
    am"); Tessa's stretch marks are "really prominent all over my legs and
    my bum", and "when they're not pink I worry less" — i.e. present, in
    place, changing colour over time —
    https://www.refinery29.com/en-gb/body-insecurities-women-naked
  - Stretch-mark colour change (several sources): new marks red/purple
    (striae rubrae), older marks silvery-white (striae albae); "The transition
    from red to white happens over roughly 6 to 12 months" (OcuraLife) —
    https://ocuralife.com/blogs/skin-conditions/stretch-marks ;
    https://www.goodrx.com/health-topic/dermatology/how-to-get-rid-of-stretch-marks
- Qualifications: "correct … size" needs tolerance — raised moles can grow
  over time, and stretch marks shrink / sink as they age (GoodRx). "Correct
  side/position" is the strongly supported half. The "in A" / cross-shot
  half is a workflow rule (compare B against A), not a fact a single
  real-person photo can verify. Body (non-face) marks: the RPPVSM literature
  covers skin marks in photographs generally, including body skin; face
  evidence is the strongest, body evidence thinner — noted, not hidden.

### L6 — Tone matches the rest of the body under this light (face = hands = legs = torso, as one person, one light).

- Verdict: **CONTRADICTED** (as worded — flat equality; see correction)
- Evidence:
  - Practo Consult: "Body parts like face and hands are constantly exposed
    to sunlight, so they are darker compared to covered body parts" —
    https://www.practo.com/consult/amp/uneven-skin-tone-my-face-and-hands-are-darker-compared-to-rest-of-the-body-i-have-this-uneven-skin-tone-problem-since/q
  - Dr Batra's: "It's completely normal for certain areas of your body to
    have slight variations in skin tone" ; "your face remains exposed to
    sunlight, dust, heat, and environmental stress every single day. Over time,
    this constant exposure can make your complexion appear darker" ; "if your
    face is consistently much darker than your neck, chest, or arms, it's
    usually a sign that your skin may producing excess melanin" —
    https://www.drbatras.com/blog/skin/why-is-your-face-darker-than-your-body
  - InformClinic: "Some difference in skin tone between exposed and covered
    areas is common because of sun exposure" ; "The face is particularly
    exposed … facial skin is rarely covered by clothing throughout the day" —
    https://www.informclinic.com/blogs/why-face-is-darker-than-body
  - UseTanAI: "your shoulders and arms often go noticeably darker than your
    chest, face, or the front of your legs, even with equal time outside" ;
    "Areas like the face and hands, which get chronic low-level sun exposure
    over a lifetime, tend to develop more responsive pigment behavior over
    time … while areas that are usually covered, like the chest or the front
    of the thighs, have less built-up [pigment]" —
    https://usetanai.com/en/blog/why-wont-my-chest-and-face-tan
  - RestonYC: "some people tend to tan more easily on their face and hands
    while other body parts remain paler. This can be due to having less
    melanin … in some areas than others" —
    https://www.restonyc.com/why-is-body-fair-except-face/
- What this means: real people normally show a sun-exposure gradient — face
  and hands darker than covered torso, shoulders/arms darker than chest /
  front of legs, melanocyte density differing by region. The checklist as
  written ("face = hands = legs = torso") states flat equality. Read
  literally, it is contradicted. Read as intent ("same person, same
  undertone"), it is supported — but the "=" wording is what a checker will
  apply, so the wording must change, not the evidence.
- Correction (see Corrections register): reword to one person, one
  undertone, WITH a sun-exposure gradient (exposed face/hands typically
  darker than covered torso). This matches §5.2 rule 8 and §9 G6, which
  already flag the gradient as unquantified: no number is set for the
  gradient here, and none should be invented.

### L7 — Pressure/compression only where something pressed (strap, band, shoe, grip) — faint, horizontal, exactly where it sat.

- Verdict: **VERIFIED**
- Evidence:
  - BiologyInsights, sock marks: "Removing a sock to find a distinct ring
    imprinted on the skin is a common daily occurrence" ; "This recovery time
    determines how long the mark lasts, which in a healthy individual is
    typically only a few minutes" —
    https://biologyinsights.com/why-do-my-socks-leave-marks-on-my-legs/
  - BiologyInsights, tight socks: "A faint mark that fades in a few minutes
    is normal. A deep groove that stays visible for more than 15 to 20 minutes
    after you take your socks off suggests the elastic is too tight" ; chronic
    pressure can leave "sock-line hyperpigmentation" in "a band of darker skin
    around your ankles or lower calves that lines up with where your sock
    elastic sits" —
    https://biologyinsights.com/can-socks-be-too-tight-signs-and-health-risks/
  - Diabetic Sock Club: "Normal sock marks fade in 15–30 minutes" ; "those
    temporary indentations … typically mirrors the exact line where your sock
    cuff sits" — https://diabeticsockclub.com/blogs/news/how-long-should-sock-marks-last
  - Times of India: "faint lines appear around the ankles. In many cases,
    those marks are harmless. They simply reflect pressure from the elastic
    band of the sock" ; "Most of the time, the mark disappears within
    minutes" —
    https://timesofindia.indiatimes.com/health/if-your-socks-leave-deep-marks-on-your-legs-doctors-say-your-circulation-may-need-checking/amp_articleshow/129573843.cms
- What this supports: pressure marks are faint, horizontal, exactly where the
  band/strap sat, and fade in minutes. The sock/stocking band case is the
  strongest-evidenced pressure case in this file.
- What remains untested: grip pressure on the palm and shoe-strap lines at
  the ankle are named in §6 but no photo-description source in this pass
  evidences them directly. The "only where something pressed" universal is
  supported for bands/straps; grip and shoe-strap instances still await the
  visual pass.

### L8 — Left/right asymmetry preserved (calf size, vein pattern, hair density, crease depth differ).

- Verdict: **VERIFIED** (calf-size core; three sub-clauses untested)
- Evidence (calf size):
  - The Workout Mag: "Minor asymmetry is normal; research on limb dominance
    shows that a 5-10% strength or size difference between sides is typical
    in the general population (Carper et al., 2014)" ; "If you're left-leg
    dominant, your left gastrocnemius and soleus absorb more force … Over
    years, this extra mechanical tension drives more hypertrophy on that
    side" — https://theworkoutmag.com/training/left-calf-bigger-than-right-calf-fix
  - ScienceInsights: "Nearly everyone's calves differ a little, so a small
    mismatch is usually just how bodies are built" ; "Sports that favour one
    leg, like football kicking or a dominant takeoff leg in jumping, can build
    one calf more" — https://scienceinsights.org/what-causes-one-calf-to-be-bigger-than-the-other/
  - Lifting Post: "Most people have a dominant leg. It's the one you kick
    with, step up with, and push off with when you start running. Over years,
    that leg does more work, and its calf ends up a bit bigger" ; "A small
    difference is fine. Nobody's legs are perfectly symmetrical" —
    https://www.liftingpost.com/blog/one-calf-bigger-than-the-other/
  - Nathan Tailors (calf measuring guide): "Asymmetry of 0.5-1 cm between
    calves is common — runners and cyclists often have a slightly larger
    dominant-leg calf" ; "over 60% of adults have a 0.5-1.5 cm difference
    between left and right calf" —
    https://www.nathantailors.com/guides/how-to-measure-calf
  - ePainAssist: "A small difference between the right and left calf is
    common, especially if there is no pain, redness, warmth, tightness, skin
    change, or sudden increase in size" —
    https://www.epainassist.com/sports-injuries/lower-leg-injuries/why-one-calf-is-bigger-than-the-other
- What this supports: calf size differs left/right in most people, with the
  dominant leg usually bigger. The "asymmetry preserved" core is verified.
- Untested sub-clauses: vein pattern differing left/right, hair density
  differing left/right, and crease depth differing left/right — no source in
  this pass directly evidences any of the three for legs. Do not cite L8 as
  verified for those three until the visual pass checks them.

---

## Corrections register — reword before using as pass/fail rules

1. **H8 — replace "dorsal venous arch" with "dorsal venous network / plexus,
   variable pattern".** Proposed wording: "Veins follow anatomy: dorsal
   venous network (variable pattern, not a single arch in most hands),
   drainage to cephalic (radial) and basilic (ulnar); veins differ left/right
   [UNTESTED]; no random blue lines [UNTESTED]." Reason: 804-hand study, 75%
   no connection between veins, <1% full connection (J. Anatomical Society
   of India). The old wording would fail most real hands.
2. **L6 — replace flat equality with a gradient.** Proposed wording: "Tone is
   one person, one undertone, under one light, WITH a sun-exposure gradient:
   exposed face/hands typically darker than covered torso; shoulders/arms
   often darker than chest/front of legs. Flat equality across parts is not
   the standard." Reason: five sources above document the gradient. No
   gradient size is stated here — none is known from this pass, and none is
   invented. This is the same gap as §9 G6.
3. **H3 — precision note, no reword needed.** "Anchored at MCP/IP joints"
   stays; do not strengthen it to "crease lies directly over the joint" —
   the MCP crease lies about midway between MCP and PIP (TeachMe
   Orthopedics).
4. **L3 — qualification, no reword needed.** "Shin/calf faint" must be read
   as tributaries, not the GSV trunk (usually not visible in most people,
   phlebo.uz). Chest "faint" is conditional on lean / fair skin, not a
   default.
5. **H5 — split the item.** Keep the anatomy clauses (curve over pulp,
   cuticle line) as the verified reject core. Move "short", "one solid polish
   colour, no art, no cloned nails" out of the verified claim and label them
   portfolio styling choices. They are not verified against real-person
   photos.
6. **H7, H10, L2 — do not promote.** They stay proposals. H7 (sheen mapping),
   H10 (phase matching) and L2 (per-part sheen mapping) have no direct
   real-person photo-description evidence in this pass. Using them as reject
   rules now would be enforcing unverified wording.

## Login-walled / NOT counted — listed separately, as instructed

These appeared in search results but do NOT count as evidence, because the
content sits behind a login, subscription, or registration wall and was not
opened:

- MetArt full photo sets — "Access The Full Set Of 120 Images By Joining
  MetArt Today!", "Join Now" / subscription model (metartintimate.com
  galleries for Maxine, Lillie Pie, Milena D; metartme.com). Only search
  snippets (file sizes, viewer comments) were used, and only as weak
  viewer-description text, never as inspected photographs.
- Instagram posts — search snippets only, e.g. macro skin texture
  (instagram.com/p/DUl7biGkjwh/), arm/leg close-up (instagram.com/p/DepDpfGiv7E/),
  unretouched skin (instagram.com/p/DFYEtnpNHsX/, instagram.com/p/DVJJXqhjAoE/,
  instagram.com/p/DgGP5zYDSdO/), dominant-hand reel (instagram.com/reel/DcETMybuO1L/).
  Login-walled; not opened; snippet text only.
- Facebook posts — search snippets only, e.g. lower-leg texture
  (facebook.com, "strawberry legs" post), dominant-hand infographic
  (facebook.com/permalink.php?story_fbid=pfbid0x6updaUSXYkkoMkFya48JzNPT4Sptt8wE8sAW5MwVhmsmpqmaw65nSqfWXKcXRool&id=100086291616250),
  unretouched-celebrity carousel (facebook.com/reel/1580590230307463/).
  Login-walled; not opened; snippet text only.
- Cosmetics & Toiletries, "The Flip Sides of Hand Skin Aging" — "This article
  is only available to registered users. Log In to View the Full Article."
  Only the search snippet was used.
- Any site not listed in the sources section below was not used.

## What is still missing

1. **The visual pass — open, not done, not claimed.** No photograph was
   visually inspected in this file. The verdicts are text-evidence verdicts.
   What remains is a live-browser visual pass over real-person photographs
   (adult nude sets where hands/legs/torso are unobstructed, plus unretouched
   non-adult photos) in which each of H1–H10 and L1–L8 is checked against
   what is actually visible in each photo. Until that pass exists, no item
   may be described as "verified against photos" without the qualifier
   "by text evidence only".
2. **Three UNTESTED items (H7, H10, L2).** All three are sheen or pose
   coherence claims. They need the visual pass; text sources did not settle
   them.
3. **Untested sub-clauses inside VERIFIED items.** H5 styling clauses; H8
   vein left/right difference; H9 vein pattern / crease depth / callus
   left-right; L1 back/chest close-crop texture; L3 "no random or mirrored
   vein maps"; L4 absence half; L7 grip and shoe-strap pressure instances;
   L8 vein pattern / hair density / crease depth left-right. Each is named
   under its item; none is silently promoted.
4. **Two CONTRADICTED wordings (H8, L6).** Reword per the Corrections
   register before either is used as a pass/fail rule. The old wordings would
   fail most real hands (H8) and most real bodies (L6).
5. **No generation evidence.** Nothing in this file scores a generated image.
   G2 (hand checklist) and G3 (leg/torso checklist) in §9 remain open on the
   generation side. This file changes their status only on the real-person
   text-evidence side.
6. **No measurement content was added here, by design.** Anything about how
   to measure, score, calibrate or set thresholds lives in
   `round3-detail-measurement.md`, not here.

---

## Sources — all URLs used, verbatim, accessed 2026-12-02

Pages actually opened with `browser.open` (tier A):

- https://www.refinery29.com/en-gb/body-insecurities-women-naked
- https://homegrown.co.in/homegrown-voices/an-indian-photo-series-lays-bare-the-raw-beauty-of-human-anatomy

Search-result text from open sources (tier B). Only the returned text was used;
the pages were not opened in full:

- https://www.elsevier.com/resources/anatomy/cardiovascular-system/veins/dorsal-venous-network-of-hand/17151
- https://fliphtml5.com/rjnvk/inmx/bd-chaurasias-human-anatomy-volume-1/111/
- https://www.ovid.com/jnls/joai/fulltext/10.4103/jasi.jasi_2_24~do-we-have-a-dorsal-venous-arch-on-the-dorsum-of-the-hand
- https://easyanatomyapp.com/cardiovascular/veins-of-the-hand/
- https://www.brainscape.com/flashcards/venous-and-lymphatic-drainage-of-the-upp-20971639/packs/23548464
- https://scienceinsights.org/how-long-are-fingers-average-lengths-and-why-they-vary/
- https://reference.medscape.com/medline/abstract/18005121
- https://pmc.ncbi.nlm.nih.gov/articles/PMC2781964/
- https://scienceinsights.org/what-does-finger-length-mean-for-health-and-traits/
- https://jaypeedigital.com/eReader/chapter/9781907816321/ch1
- https://research.asu.edu.eg/bitstream/12345678/14968/1/92199Shereef%20Abd%20El%20Azeem%20Final.pdf
- https://plasticsurgerykey.com/1-examination-of-the-hand-and-wrist/
- https://musculoskeletalkey.com/the-wrist-and-hand-3/
- https://teachmeorthopedics.info/surface-anatomy/
- https://julliannepiano.com/fingernail-curve
- https://nailicy.com/article/what-are-nails-supposed-to-look-like
- https://brainly.com/question/48345484
- https://scienceinsights.org/why-is-my-nail-curving-down-causes-and-when-to-worry/
- https://www.healthencyclo.com/en/article/average-male-hand-size-measurements-factors-and-health-insights
- https://www.cliffsnotes.com/study-notes/11672845
- https://www.giulianoderosas.com/journal/why-your-tailor-asks-about-your-dominant-hand
- https://www.medboundhub.com/t/one-side-of-your-body-is-asymmetric-why-does-that-happen/25164
- https://pubmed.ncbi.nlm.nih.gov/28421607/
- http://accesssurgery.mhmedical.com/content.aspx?bookid=3532&sectionid=291225157
- https://phlebo.uz/en/blog/veny-nog-anatomiya-bpv-mpv
- https://geoapi.goldenline.pl/blog/geoapi.goldenline.pl/great-and-small-saphenous-veins-explained-1764800932
- https://my.clevelandclinic.org/health/body/23946-saphenous-vein
- https://www.elsevier.com/resources/anatomy/cardiovascular-system/veins/superficial-veins-of-leg-left/18494
- https://pubmed.ncbi.nlm.nih.gov/467103/
- https://claid.ai/ai-skin-texture
- https://www.runcomfy.com/comfyui-nodes/ComfyUI_LC123_nodes/lc-skin-texture
- http://www.macs.hw.ac.uk/~mjc/texture2003/tar/texture03-camera-ready/cam-rdy-ab014.pdf
- https://vectree.io/pdf/c/anatomical-skin-rendering
- https://polycount.com/discussion/50391/specular-color-help
- https://cinderellalayer.com/media/accordionlike-tethers
- https://www.msdmanuals.com/home/multimedia/image/atopic-dermatitis-flexural-areas-1
- https://harlanmd.com/blogs/smartlotion-blog/flexural-eczema
- https://biologyinsights.com/what-are-skin-folds-and-why-do-they-matter-2/
- https://www.dermatocare.com/stretch-marks/
- https://ocuralife.com/blogs/skin-conditions/stretch-marks
- https://www.goodrx.com/health-topic/dermatology/how-to-get-rid-of-stretch-marks
- https://neurolaunch.com/stretch-marks/
- https://wikimd.org/wiki/Striae_distensae
- https://usetanai.com/en/blog/why-wont-my-chest-and-face-tan
- https://www.drbatras.com/blog/skin/why-is-your-face-darker-than-your-body
- https://www.practo.com/consult/amp/uneven-skin-tone-my-face-and-hands-are-darker-compared-to-rest-of-the-body-i-have-this-uneven-skin-tone-problem-since/q
- https://www.informclinic.com/blogs/why-face-is-darker-than-body
- https://www.restonyc.com/why-is-body-fair-except-face/
- https://biologyinsights.com/can-socks-be-too-tight-signs-and-health-risks/
- https://biologyinsights.com/why-do-my-socks-leave-marks-on-my-legs/
- https://timesofindia.indiatimes.com/health/if-your-socks-leave-deep-marks-on-your-legs-doctors-say-your-circulation-may-need-checking/amp_articleshow/129573843.cms
- https://diabeticsockclub.com/blogs/news/how-long-should-sock-marks-last
- https://theworkoutmag.com/training/left-calf-bigger-than-right-calf-fix
- https://scienceinsights.org/what-causes-one-calf-to-be-bigger-than-the-other/
- https://www.epainassist.com/sports-injuries/lower-leg-injuries/why-one-calf-is-bigger-than-the-other
- https://www.liftingpost.com/blog/one-calf-bigger-than-the-other/
- https://www.nathantailors.com/guides/how-to-measure-calf
- https://biologyinsights.com/does-weight-loss-cause-veins-to-show/
- https://herbsfitness.com/wrist/wrist-bones-anatomy/what-is-the-major-vein-in-your-wrist-called/
- https://theworkoutmag.com/training-guide/veiny-arms-vascularity-science-guide
- https://veincare.com.au/ambulatory-phlebectomy-for-varicose-veins-arms/
- https://2.boredpanda.com/unedited-real-beauty-pics/?media_id=4341555&all_submissions=true
- https://www.britannica.com/science/polydactyly
- https://www.scienceabc.com/humans/polydactyly-six-fingers-more-useful-than-five-fingers
- https://biologyinsights.com/how-many-people-have-6-fingers-and-why/
- https://www.acibademhealthpoint.com/healthlibrary/polydactyly-extra-digits/
- https://www.surfskinlab.co.uk/cold/hand-skin-in-cold-water
- https://scales.arabpsychology.com/trm/palmar/?wpa_download_pdf=1
- https://mdpi-res.com/d_attachment/cosmetics/cosmetics-13-00123/article_deploy/cosmetics-13-00123.pdf?version=1779110221
- https://www.medspot.ai/blog/hand-skincare-guide
- https://ecampusontario.pressbooks.pub/loffingerprints/?p=40
- https://www.brainscape.com/flashcards/forearm-and-hand-5736470/packs/8609159
- https://www.academia.edu/180945075/Recognition_of_children_on_age_different_images_Facial_morphology_and_age_stable_features
- https://patents.google.com/patent/SG185245A1/en
- https://cse.msu.edu/~rossarun/BiometricsTextBook/Papers/OtherBiometrics/Park_SoftBioFace_TIFS10.pdf
- https://ai.neiroset.com/en/tools/photo-retouch
- https://premiervein.com/why-are-my-veins-so-visible/
- https://biologyinsights.com/why-can-i-see-all-my-veins-and-when-should-i-be-concerned/
- https://www.justanswer.com/medical/cove6-just-wanted-second-opinion-spider-veins.html
- https://thehindimeaning.in/blue-veins-meaning/
- https://biologyinsights.com/why-can-i-see-my-veins-through-my-skin/

Adult-site search text (tier B, weak viewer-description text only; full sets
paywalled, photographs not inspected):

- https://www.metartme.com/index.html
- https://www.metartintimate.com/model/maxine/gallery/20210701/SEE_YOUR_FACE/
- https://www.metartintimate.com/model/lillie-pie/gallery/20260327/CONFESSIONS/
- https://www.metartintimate.com/model/milena-d/gallery/20140127/MAITUSE/

Checklist source (read, not a web source):

- `face-and-foot-realism.md` §6 and §8 (H1–H10, L1–L8 verbatim), §9 G2/G3.
