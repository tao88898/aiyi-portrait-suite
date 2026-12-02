# Sync-110 batch 11 — items 101–110, knowledge only, no image generated

Date: 2026-12-02. Task: sync-learn items 101–110 of the 110-item heel list.
Method: browser.search, browser.open results, /opt/hatch/bin/image-search, and local-file audit
(grep + python counts over SKILL.md, references/prompt-templates.md, references/heel-anatomy.md,
references/learning-log.md, references/iteration-plan.md).
Target shoe (unchanged): black patent peep-toe stiletto, pointed toe, small fish-mouth opening
showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
HARD RULE throughout: heel ≥ 120 mm, never below 12 cm.

Each section: item number, source(s) with URL/domain, what was learned, what should change
in the prompt/anatomy, verification status. This file proposes changes only; the coordinator merges.

---

## 101 — Adult forums not dug deep enough (only Crossdresser Heaven used)

### Sources
- hhplace.org — High Heel Place forum, threads "How long can we keep it up?",
  "Lies about heel height", "Jenny's High Heel Chat Room", "WHY STRAIGHT MEN LOVE WEARING HEELS".
  https://hhplace.org/topic/163-how-long-can-we-keep-it-up/ ,
  https://hhplace.org/topic/2914-lies-about-heel-height/ ,
  https://hhplace.org/topic/5700-jennys-high-heel-chat-room/
- Jenny's High Heel Forum / chat — the original board HHPlace spun off from,
  members3.boardhost.com/jennyheels ; SPiNChat room "Jenny@come.to/high-heels", active ~10 years
  (named inside the hhplace.org threads above).
- nsfwdog.com — "Highheels GW" subreddit description (heels must be ≥ 4 inches / 10 cm,
  heels must be the focus of the photo/video). https://nsfwdog.com/feature/styling/highheels-gw
- fetisheslife.com — FetLife foot-fetish groups: "Foot Fetishists United",
  "Foot Worship & Domination", "Femdom Feet & Trampling", hashtag #highheels.
  https://www.fetisheslife.com/foot-fetish.html
- decentfoot.com — "High Heel Fetish Websites" list naming Heel-Addict, High-Heel-Lovers,
  FetLife, Shoesource, The Shoe Fetish Society.
  https://decentfoot.com/is-there-a-high-heel-fetish-website/
- youlookfab.com — "Heel devotee" thread: daily 4–5 inch wearers.
  https://youlookfab.com/welookfab/topic/heel-devotee
- mumsnet.com — "Partner's 'thing' about heels", 106 replies.
  https://www.mumsnet.com/talk/relationships/4966201-partners-thing-about-heels?flipped=1&page=3
- melmagazine.com — wikiFeet: 700,000+ weekly visitors (per The Guardian), 30,000+ famous
  women's feet rated. https://melmagazine.com/en-us/story/wiki-feet-foot-fetish-community-aoc-nude-fake

### What was learned
- High Heel Place (hhplace.org) is the oldest dedicated heel forum found: a spin-off of
  Jenny's High Heel Forum, ~1,400 members as early as 2003, self-described "platform free
  shoe zone" — a community norm that matches the user's no-platform target shoe. Members
  report owning 50–60 pairs with a minimum height of 4 inches and only two pairs of flats.
- A whole HHPlace thread is titled "Lies about heel height": the community distrusts
  stated heel heights. This independently supports the existing rule to anchor 120 mm to a
  size-37/38 reference and judge proportion/pitch, not the headline millimetre figure.
- The 4-inch (10 cm) minimum is a recurring community floor: Highheels GW requires heels
  ≥ 4 inches to post; HHPlace members treat 4 inches as the entry level. The user's
  ≥ 120 mm (≈ 4.7 in) sits above that floor, not outside community norms.
- Daily 4–5 inch wear is reported as normal by some wearers (YouLookFab "Heel devotee"),
  which supports the existing "120 mm is trainable" finding from PurseForum/Crossdresser Heaven.
- FetLife's heel content lives in named groups (Foot Fetishists United, Foot Worship &
  Domination, Femdom Feet & Trampling) and the #highheels tag; face omission there is a
  deliberate privacy choice, which corroborates the existing "faceless leg-model framing is
  legitimate" note — but FetLife itself is login-gated, so no native thread text was retrieved.
- wikiFeet is foot-focused (celebrity feet, ratings), not heel-focused; low value for shoe
  anatomy, useful only for toe/arch appearance reference.
- Still gated / unreachable: r/HighHeels, r/Shoes, r/Heels (no direct thread text via search);
  highheelsforum.com (DNS/network failure in the 100-site sweep, not re-tried here);
  Heel-Addict, High-Heel-Lovers, The Shoe Fetish Society, Shoesource (named only, not opened).

### What should change in the prompt/anatomy
- Add a "Communities to mine" list to heel-anatomy.md / learning-log.md: HHPlace (open,
  readable), Jenny's board (archive), Highheels GW rules, FetLife group names (gated),
  YouLookFab heel-devotee thread. Next forum round should open HHPlace threads directly
  (they are publicly readable) instead of re-searching generally.
- Add to anatomy: "community floor is 4 inches; stated heel heights are distrusted
  ('Lies about heel height' thread) — anchor to size 37/38 and proportion."
- Do not treat FetLife/Reddit as searchable sources; mark them "login-gated, needs live
  browser or in-app check" so future rounds stop burning searches on them.

### Verification status
- Two-source verified: HHPlace + Jenny's board (hhplace.org threads cross-reference each
  other); 4-inch community floor (HHPlace member reports + Highheels GW rules via nsfwdog).
- Single-source flagged: FetLife group names (fetisheslife.com only, secondary description);
  Heel-Addict / High-Heel-Lovers / Shoe Fetish Society / Shoesource (decentfoot.com list only,
  not opened); wikiFeet visitor numbers (MEL citing The Guardian, secondary).

---

## 102 — Shoemaking books, last libraries, 3D last sources; spool heel mm still stuck

### Sources
- shoemakersacademy.com — Wade Motawi, "Footwear Pattern Making and Last Design" (2020,
  196 pp, $39.99, book 4 of "How Shoes are Made"); Pro Pack bundle includes 3D-print STL
  files for a size-9 shoe last + graded pattern for a women's T-strap high-heel shoe.
  https://shoemakersacademy.com/product/shoe-company-start-up-pro-pack/ ,
  https://shoemakersacademy.com/footwear-pattern-making-books-on-amazon/
- shoemaking.wiki — full chapter summary of Motawi's book (last geometry numbers) and
  "Last Designing & Making Manual" by George Koleff (metric throughout, toe allowances).
  https://shoemaking.wiki/Footwear_Pattern_Making_and_Last_Design ,
  https://shoemaking.wiki/Last_Designing_and_Making_Manual
- library2.pima.edu — library catalogue record for Motawi 2020 (TS990 .M66 2020, 196 pp).
- cults3d.com — Classic Sneaker Shoe Last STL, US 7–15 / EU 39–47, €19.90.
  https://cults3d.com/en/3d-model/tool/classic-sneaker-shoe-last-stl-3d-printable-file-us-7-15-chicago
- etsy.com — 1,000+ shoemaking-last items, including "digital 3d model fashion footwear
  last square toe extra high heel size 38" ($13), "Professional Heel Mule & Sandal Shoe
  Last Pack (Sizes 35-42) STL/IGS" ($10), "Professional Shoe Last 3D Model Pack Sizes
  35-42" ($10), Zelast made-to-order last ($35), "44 Rare Old Books on Shoemaking" (348 MB,
  $2.49–$3.32), "The Art of Boot and Shoemaking" 1885 ($1.49–$8.56).
  https://www.etsy.com/market/shoe_last_pattern , https://www.etsy.com/market/shoe_lasts_3d_files
- satra.com — SATRA Bulletin Jan 2025, "Heel styles used on women's footwear": spool heel
  narrows mid then widens; stiletto ground diameter < 10 mm; 1950s–60s stilettos ≤ 5 mm.
  https://www.satra.com/bulletin/article.php?id=3421
- en.wikipedia.org/wiki/Spool_heel — spool = wide top and bottom, narrow middle, hourglass.
- kelleykouture.com — Beverley/Brooke spool-heel sandals, heel height 85 mm, black lacquer
  painted hourglass heel. https://kelleykouture.com/products/beverley ,
  https://kelleykouture.com/products/brooke
- editorialist.com — Tony Bianco Fantasy boot, spool heel ≈ 75 mm.
- fsjshoes.com — spool-heel cowgirl boots, heel 57 mm.
- Image-search "spool heel hourglass heel side view": Zanea Martine spool pump ≈ 2.5 in
  (63.5 mm), flared base wider than waist, confirmed visually; no mm widths given.
  (zaneashoes.com, lamodeuse.com, threadcurve.com images.)

### What was learned
- Last-geometry numbers (Motawi via shoemaking.wiki, corroborated by Koleff):
  ball at 62% of last length; ball width = ball girth / 3; heel width at 17% of foot length;
  heel width = 60% of adjusted ball width + 2 mm; toe allowance for pointed-toe shoes
  15–20 mm; for ladies' high heels over 50 mm, pointed toes 15–20 mm, round toes 5–8 mm.
  These numbers let the prompt state the toe extension (15–20 mm) instead of "elongated".
- A 3D last for an "extra high heel, square toe, size 38" exists as a downloadable STL
  (Etsy, $13) — a size-38 high-heel last is exactly the reference the 120 mm anchor needs.
  Shoemakers Academy's Pro Pack also ships a size-9 last STL and a women's T-strap high-heel
  pattern. Last libraries are real, cheap, and searchable; the earlier "not searched" gap
  is now closed at the discovery level.
- Spool heel width in mm: STILL NOT FOUND after three rounds (round 1, round 2, this
  batch). Every source gives height only: 57 mm (FSJ), ~63.5 mm (Zanea), 75 mm (Tony Bianco),
  85 mm (Kelley Kouture). SATRA and Wikipedia define only the shape. No manufacturer,
  maker guide, or encyclopaedia entry publishes spool top/waist/base widths in mm.
  Recommendation: CLOSE the hunt. Keep the existing 60%-waist proportion rule and add a
  photo-ratio method (measure top/waist/base off a side-view product photo) instead of
  continuing to search for a number that is not published anywhere.

### What should change in the prompt/anatomy
- Add to heel-anatomy.md a "Last geometry (Motawi/Koleff)" block: ball 62%, heel width
  formula, pointed-toe allowance 15–20 mm — and use "toe extends 15–20 mm beyond the toes"
  in the pointed-toe prompt wording.
- Add a "3D last sources" line: Etsy extra-high-heel size-38 last STL; Shoemakers Academy
  Pro Pack (size-9 last STL + T-strap high-heel pattern); Cults3D (sneaker lasts only —
  not a heel source).
- Spool heel: mark "width in mm — closed as unfindable, use 60% waist proportion +
  photo-ratio measurement"; add the verified height range 57–85 mm from listings.
- Add the book list to the log: Motawi 2020; Koleff "Last Designing & Making Manual";
  "The Art of Boot and Shoemaking" 1885 (public domain); Shoemakers Academy "How Shoes
  Are Made" (3rd ed.).

### Verification status
- Two-source verified: Motawi book details (shoemakersacademy.com + shoemaking.wiki +
  library catalogue); last-geometry numbers (Motawi summary + Koleff manual agree on
  15–20 mm pointed-toe allowance); spool heights 57/75/85 mm (three independent listings).
- Single-source flagged: extra-high-heel size-38 last STL (Etsy listing only); Cults3D
  last (single listing).
- Two-source verified negative: spool width in mm is unpublished (SATRA + Wikipedia +
  all listings give height/shape only; third consecutive round with no mm figure).

---

## 103 — Chinese market baseline: ¥52.5 printed-red-sole 12 cm shoe vs $945 So Kate

### Sources
- pinbaba.com (1688 mirror) — Taizhou Dayu Trading Co., Ltd.: "12cm Ultra-High Heel
  Metal Scepter-Style Shoes … with Printed Red Soles and Pointed Toes", ¥52.5,
  393+ bought in past month. https://pinbaba.com/shop?platform=1688&seller=BBBdnMCSSj3aE6H1jx3UFmOsQ&name=Taizhou+Dayu+Trading+Co.%2C+Ltd.
- accio.com (Alibaba aggregator) — "Elegant Black 12cm High Heels … Red Bottom Pointed
  Toe", $13.89–$14.49; "2022 Super High 12cm Stiletto Heels … Red Bottom", $11.85–$16.99.
  https://www.accio.com/plp/red-bottom-heels-for-women
- lazada.co.th — 12 cm red-sole pointed pump: PU upper, PU lining, rubber outsole,
  sizes 35–45, heel 12 cm. (617Women Shoes Red Sole High Heels Pointed Toe 12Cm Pumps.)
- m.shihuo.cn — GABPIHLA HEURST patent pointed thin-heel red-sole shoe, Dewu lowest
  price ¥330. https://m.shihuo.cn/page/supplierList/616358901?sku_id=616358901&id=6252210
- Prior local record: learning-log.md group 09 (site-batch-09-chinese-shopping.md) —
  same ¥52.5 / 393+ sales figure from the Taobao/1688 chain.

### What was learned
- The ¥52.5 / 393+ monthly sales baseline is now confirmed by a second, independent
  retrieval (Pinbaba 1688 mirror today vs group-09 Taobao/1688 in the 100-site sweep):
  same seller type, same price, same sales volume, same wording ("printed red sole",
  印红底; "metal scepter" heel; pointed toe; 12 cm).
- Price ladder, verified: ¥52.5 mass printed-red-sole pump → ¥330 domestic-brand patent
  pump on Dewu (GABPIHLA HEURST) → $945 So Kate 120. At ~¥7.2 per $1, $945 ≈ ¥6,804,
  so the gap is ~130× (¥6,804 / ¥52.5), not ~100× as the log rounded it. The order of
  magnitude was right; the precise ratio is ~130×.
- What the money buys, side by side: ¥52.5 shoe = PU upper, PU lining, rubber outsole,
  red PRINTED on (a printed layer, not a sole unit), "metal scepter" look heel, sizes
  35–45 mass range. So Kate = patent calf leather, leather lining, lacquered leather
  red sole (Pantone 18-1663 TPX, three layers), ABS + steel-pin stiletto ≈ 5 mm shaft,
  sizes 34–43. The visual differences a generated image must get right are exactly
  these: lacquered (not printed) red, calf patent (not PU sheen), 5 mm steel-core heel
  (not a thicker metal-look heel), leather lining.
- Chinese domestic pointed thin-heel pumps are normally sold at 4.5 / 6.5 / 8.5 cm
  (already in anatomy); a 12 cm domestic pump is the extreme end of that market, which
  is why the ¥52.5 listing leans on "printed red sole" and "metal scepter" as selling
  points rather than construction.

### What should change in the prompt/anatomy
- Add a "Price ladder (realism anchor)" block to heel-anatomy.md: ¥52.5 printed-red-sole
  mass pump → ¥330 Dewu domestic brand → $945 So Kate (≈130× gap). State the rule:
  "the generated image must look like the $945 end — lacquered leather red sole, calf
  patent, 5 mm steel-core heel — never like the ¥52.5 end — printed red, PU, rubber
  sole, metal-look heel."
- Correct the log's "~100×" to "~130× at $945 vs ¥52.5 (≈¥7.2/$1)".
- Add a checklist line: "red sole reads as lacquered leather, not printed on; upper
  reads as calf patent, not PU."

### Verification status
- Two-source verified: ¥52.5 / 393+ sales / printed red sole / 12 cm (group-09 Taobao/1688
  + Pinbaba 1688 mirror today); 12 cm red-bottom PU pump construction (Accio + Lazada listings agree).
- Single-source flagged: ¥330 Dewu price (shihuo.cn only); ~130× ratio is a derived
  computation using an approximate FX rate, not a quoted figure.

---

## 104 — Fake-shoe authentication details: half-size, genuine stamp, Made in Italy

### Sources
- luxedetect.com — "Authenticate Louboutin Heels: Real vs Fake" (Sept 2026, verified
  authenticator Marc Dubois). Ranks checks by reliability; "Virtually all Louboutin
  footwear is made in Italy, but the country line in the outsole stamp is never a test";
  "a blobby or doubled stamp, or decimal half sizes, is a warning."
  https://luxedetect.com/blog/authenticate-christian-louboutin-heels-guide
- luxurybagsz.com — "How to Spot Fake Christian Louboutin Shoes: Sole": half sizes as a
  fraction (38½), decimal style is a replica habit; "Made in Italy" crisp, centred,
  correctly spaced; plastic authenticity card = fake giveaway.
  https://luxurybagsz.com/how-to-spot-fake-christian-louboutin-shoes/
- baxterandblack.com — "Louboutin: Real vs Fake": half sizes always 1/2, not .5; no
  authenticity card (receipt is the only proof); Vero Cuoio on pre-2007 shoes.
  https://baxterandblack.com/louboutin-real-vs-fake/
- veridialux.com — "How to authenticate a Christian Louboutin": no public serial/date-code
  system; "never pass/fail on a single tell — superfakes reproduce individual markings
  well"; 'MADEINITALY' with no spaces is a tell but varies by model/era; Vero Cuoio
  presence/absence is not conclusive.
  https://www.veridialux.com/authentication-guide/christian-louboutin
- Prior local record: LegitGrails (genuine sole-stamp groove ~3× wider than fake hairline;
  back-seam flat-bar stitches vs bunched knots); Coveti (EU half sizes normal; 287 of 344
  pieces list Italy, 19 Spain, 2 Portugal); Dewu checks (wide-groove stamp, flat-bar back
  seam, ½ half-sizes, red never bleeding onto heel counter).

### What was learned
- The log's existing line — "a fraction half-size stamp is NOT a fake tell" — is
  imprecise and needs correction. The correct rule, now agreed by three guides:
  half sizes EXIST on genuine Louboutins (so a half-size stamp alone proves nothing),
  but the FORMAT is a tell: genuine = fraction (38½), fake habit = decimal (38.5).
  Existence is not a tell; format is.
- Same correction for "Made in Italy": its PRESENCE proves nothing (virtually all pairs
  are made in Italy per LuxeDetect, yet multi-country production exists per Coveti —
  Spain/Portugal pieces are genuine too). What IS a tell is the SPELLING/SPACING:
  genuine = "MADE IN ITALY" with clear spaces, crisp and centred; fake habit =
  "MADEINITALY" run together, or wobbly/uneven-depth letters. Veridia adds the caveat
  that embossing style varies by model/era and better fakes get spacing right — so
  spacing is a tell, never a verdict alone.
- Ranked reliability (LuxeDetect): (1) red sole colour/finish/wear — matte, streaky,
  brush-marked = fast fail; hue alone is weak (genuine reads orange-red to crimson by
  light); (2) insole logo font/placement; (3) sizing + outsole stamp (fraction halves,
  crisp centred lettering); (4) construction/leather/heel (asymmetric toe cuts, leaning
  heel, plasticky upper); (5) box label + extras — support only, never prove alone.
- Hard tells that DO settle it: a plastic "authenticity card" (genuine pairs never include
  one — three guides agree); a box label for a different model/height/size; no serial or
  date code exists on Louboutin, so any "serial" claim is invented.
- The genuine-stamp groove finding stands: broad rounded groove ~3× wider than a fake
  hairline outline at the same loop height; side light (not overhead) reveals the two
  groove edges (LegitGrails, photographed). Back-seam tell stands but stays single-source:
  genuine = thin flat bars of thread like ladder rungs; fakes = small raised knots.
- Direct link to the generation task: the Dewu visual checks map onto the red-back-edge
  failure — genuine red extends only to the bottom surface and the very edge of the sole,
  never bleeding onto side walls or wrapping the heel counter. A generated image with red
  on the heel counter is, literally, drawing a fake.

### What should change in the prompt/anatomy
- Rewrite the authentication note in heel-anatomy.md as a ranked table (LuxeDetect order)
  with the two corrections: (a) half-size = FORMAT tell (½ genuine, .5 fake), not an
  existence tell; (b) Made in Italy = SPACING tell (clear spaces genuine, MADEINITALY
  fake), not a presence tell. Add the overarching rule: "no single tell decides;
  superfakes pass individual checks; a plastic authenticity card is a hard fail; there
  is no serial/date code."
- Add a generation-checklist line: "red never bleeds onto the heel counter or side walls
  — red on the counter is how a fake looks."

### Verification status
- Two-source verified: fraction-vs-decimal half-size rule (LuxeDetect + LuxuryBagsZ +
  Baxter & Black, three sources); Made-in-Italy spacing nuance (LuxeDetect + Veridia +
  Coveti country counts); no authenticity card (LuxuryBagsZ + Baxter & Black + Veridia);
  no serial/date system (Veridia + LegitGrails reference anatomy).
- Single-source flagged: back-seam flat-bar vs knots (LegitGrails only); groove-width
  3× figure (LegitGrails photographed guide only, corroborated on Pantone/trademark
  facts by Coveti but not on the groove measurement itself).

---

## 105 — Every kind template untested against generation (18 kinds, theory only)

### Sources
- Local audit only: references/learning-log.md (iterations 1–3, intensive 01/02, final
  master, rose slingback — all the same target-shoe family), round-batch-A–F.md
  (rounds 3–50, "knowledge only, no image generated"), site-batch-01–10.md (100-site
  sweep, "knowledge only"), references/prompt-templates.md ("Round 2 corrections …
  theory only, not yet tested in an image"), references/heel-anatomy.md ("All heel kinds,
  learned 2026-12-02, knowledge only, no image generated").
- No external source needed: this is a test-coverage audit of the project's own files.

### What was learned
- Test coverage is 0 of 18 kinds. The 18 kind templates (stiletto pump, peep toe pump,
  pointed toe pump, slingback, mule, ankle strap, Mary Jane, platform pump, wedge, kitten
  heel, block heel, cone heel, spool heel, square toe, open toe sandal heel, stiletto boot,
  D'Orsay pump, T-strap heel) have never been rendered. Every image ever generated in
  this project is the one target shoe (black patent peep-toe stiletto) or its rose-slingback
  variant — the slingback generation (rose slingback iteration 1) tested the user's
  favourite shoe, not the slingback kind template.
- The log itself records this gap four times (round 1 "What is still missing", round 2
  "Still missing", rounds 3–50 summary, 100-site sweep "Still missing"), and round 3's
  plan already said "test one new kind template per generation, starting with mule and
  ankle strap, which now have numbers to check against" — that plan was never executed
  because the user then ordered "learn only, no image generation".
- Testing is therefore BLOCKED by user instruction, not by lack of a plan. No image was
  generated in this batch either, per the task.
- A second blocker is now visible: most kind templates state heights BELOW the user's
  ≥ 120 mm floor (see item 110 — kitten 38–50 mm, block 25–100 mm, cone 50–90 mm,
  spool 57–110 mm, Mary Jane 40–65 mm, square toe 90 mm, D'Orsay 85 mm, T-strap 8 cm).
  A kind test must record which height it used — the kind's natural height, or the height
  raised to ≥ 120 mm — because raising the height changes the kind (a 120 mm kitten heel
  is not a kitten heel).

### What should change in the prompt/anatomy
- Add a test matrix to prompt-templates.md (or a new references/kind-test-matrix.md):
  18 rows, one per kind, columns: kind | natural height | test height used | generation
  file | checks passed | checks failed | status (untested / tested once / confirmed twice).
  All 18 rows start as "untested".
- Priority order (from round 3's plan, unchanged): mule, ankle strap (both have numeric
  fit rules to check against), then slingback, platform pump, wedge, stiletto boot,
  D'Orsay, T-strap, then the heel-shape kinds (kitten, block, cone, spool), then square
  toe, open-toe sandal, Mary Jane, pointed toe, peep toe.
- Add the rule: a kind template is "confirmed" only after two generations pass its own
  kind checklist; one pass is "tested once". Do not promote a kind template to "verified"
  on theory — the current file header "verified from at least two real sources" means
  source-verified, not generation-verified, and the two must not be confused.
- Do NOT generate any test image until the user authorises it; the matrix is the
  deliverable for this item, not images.

### Verification status
- Verified from local record: 0/18 tested — stated explicitly in learning-log.md in four
  separate entries (round 1, round 2, rounds 3–50, 100-site sweep) and in the
  prompt-templates.md round-2 header. No external verification required or possible.

---

## 106 — Learning log records results only, not root cause of each failure

### Sources
- Local audit only: references/learning-log.md — iterations 1–3, tall-heel peep toe,
  intensive 01/02, final master, rose slingback iteration 1; round 2 "The three
  final-image failures, solved in theory" (the only entries that give causes).

### What was learned
- The log's per-iteration entries follow one shape: prompt used → checks passed →
  checks failed → one change for next iteration. A cause is stated only for the three
  final-image failures in round 2, and only in theory. The other eight failures have a
  next step but no diagnosed cause, so the same failure recurred: the back-foot peep
  failed identically in intensive 01, intensive 02, and the final master (three times,
  two "widen the opening" fixes that could not work), and the face was cropped in both
  the final master and the rose slingback (twice, same framing cause).
- Root-cause taxonomy proposed (5 causes — use these labels in every future log entry):
  - (A) Framing/geometry conflict — two requirements fight in one frame, or the detail
    faces away from the camera. Fix by changing angle, distance, or splitting the shot.
  - (B) Wording too weak/vague — an adjective with no number, or a word the model reads
    loosely. Fix by writing a number (see item 107).
  - (C) Cross-model confusion — the model copies a detail from a different real model.
    Fix by naming the exclusion explicitly ("do not paint the back of the heel red").
  - (D) Model prior/default — the generator's default shoe (front view, rounded toe,
    dropped platform) overrides the prompt. Fix by stating the non-default explicitly
    and checking first.
  - (E) Physically impossible in one frame — the requested combination cannot exist in a
    single image (low close-up + full face). Fix by splitting into two images.
- Backfill — every known failure reclassified:
  - Iter 1, front view hides heel/platform/red sole → (A) framing; the fix (side profile)
    was correct and worked.
  - Iter 2, wide rounded toe → (D) default + (B) no numeric toe spec; fix (narrow the
    wording) worked once, needs a second confirmation.
  - Iter 3, peep opening became a narrow slit + beak-like point → (B) "narrow tapered toe
    box" was applied by the model to the opening as well as the toe; the wording was
    imprecise, not the toe.
  - Intensive 01/02 + final master, back-foot peep shows only one toe tip (×3) → (A)
    angle: the back opening faces away from the camera in side profile; width wording
    cannot fix an angle problem. Round 2 already diagnosed this; the log should record
    the two failed widenings as evidence for (A), not as two separate failures.
  - Final master, face cropped out → (A) + (E): tight feet-only framing + low camera
    cannot hold a full face; fix is splitting hero shot vs shoe detail shot.
  - Final master, front heel back edge red → (C) cross-model confusion with Lady Z
    (red heel back); fix is the explicit exclusion.
  - Rose slingback 1, front heel stem blue instead of black → (C) confusion: blue sole
    edge colour bled onto the heel stem; fix is "blue only on the sole edge, heel stem
    black on all four sides".
  - Rose slingback 1, face cropped at top → (A) same framing cause as the final master.
- New rule for the log: if the same failure repeats twice with the same fix wording,
  the cause is (A) or (C), not (B) — change the angle or add the exclusion; do not
  repeat the adjective. Record the cause label on the same line as the failed check.

### What should change in the prompt/anatomy
- Add a "Root cause (A–E)" field to the log format in SKILL.md ("Log every generation …
  with the date, the prompt used, the checks that passed and the checks that failed" →
  add "and the root-cause label for each failed check").
- Backfill the eight reclassifications above into learning-log.md at the next merge
  (coordinator's job; this file only proposes them).
- Add to prompt-templates.md "What to add when a check fails": a cause-first note —
  "before rewording, ask whether the failure is angle (A), a confusion (C), or a
  default (D); only reword for (B)."

### Verification status
- Verified from local record: the log's shape (results without causes) is visible in
  every iteration entry; the recurrence of the back-peep and face-crop failures is
  recorded in the log itself. The A–E taxonomy is a proposal from this batch
  (single-source, untested — apply it to the next three logged failures and keep it
  only if it predicts the right fix twice).

---

## 107 — Prompt has too many adjectives, too few numbers; write numbers dead

### Sources
- Local audit: references/prompt-templates.md, counted with python (2026-12-02).
- Numbers already verified in the project's own files: heel shaft ≤ 5 mm (rounds 3–50,
  "true 1950s stiletto shaft no more than 5 mm with solid steel core"); heel tip ≈ 5 mm
  wide (avantelle.co.uk 120 mm walk guide, corroborated by SATRA "ground diameter under
  10 mm; 1950s–60s stilettos no more than 5 mm"); tip under 10 mm across, ~78 sq mm
  contact (shoesneed.com); last ≈ 7.8 cm / 78 mm wide (So Kate); platform 15–20 mm
  version-dependent (Very Prive); heel height varies up to 14% by size (Manolo Blahnik
  Archives); kitten tip 8–12 mm, base 10–15 mm; cone tip 12–18 mm, top 22–30 mm;
  block base 25–40 mm; toe allowance pointed 15–20 mm (Motawi/Koleff, item 102).

### What was learned
- Counted: the final master prompt is 209 words and contains exactly ONE dimensional
  number — "120 mm". The only other numbers are "Pantone 18-1663 TPX" (a colour code,
  not a dimension) and "two toes" (a count). Everything else that specifies the heel is
  adjectives: "extremely thin", "thinner than a pencil", "perfectly straight", "elongated",
  "needle sharp", "deep", "sculpted", "low cut", "small", "vivid", "glossy", "thin",
  "light tan", "high", "steep".
- The whole prompt-templates.md contains 42 mm/cm tokens, but they live almost entirely
  in the kind templates and the 100-site update section — not in the master prompt, the
  base description, or the framing templates that are actually used for generation.
- The numbers the project already knows are not reaching the prompt. The master prompt
  does not state: shaft 5 mm, tip 5 mm, platform 0 mm, last 78 mm, size EU 37/38 anchor,
  toe extension 15–20 mm. Each of those is two-source verified in the files; each is
  currently expressed only as an adjective ("needle thin", "small black tip",
  "no visible platform", "elongated point").
- Numbers still UNMEASURED — do not invent them: peep-opening width in mm (known only
  as "about one third to one half of the forefoot width", which would imply ~26–39 mm
  on a 78 mm last, but that is a derivation, not a measurement); red-sole stripe
  thickness in side view in mm ("thin stripe" only); vamp depth in mm from the stiletto
  base to the opening edge ("only a few centimetres"). These three need measuring off
  Lady Z / Youpi / Hot Chick Alta product photos before any number is written.
- Why it matters: the log shows adjective-only fixes failing twice (back-peep widenings)
  and an adjective ("narrow tapered toe box") overshooting onto the wrong part (peep
  slit in iter 3). Numbers pin one part; adjectives bleed across parts.

### What should change in the prompt/anatomy
- Proposed numeric master-prompt core (for the coordinator to merge; not applied here):
  "120 mm heel, ≥ 120 mm, never below 12 cm, measured at size EU 37/38; heel shaft
  5 mm diameter, straight, black patent; heel tip 5 mm wide, small black rubber cap;
  no platform, 0 mm (Very Prive version: concealed platform 15–20 mm); pointed toe
  extending 15–20 mm beyond the toes; last 78 mm wide at the ball; peep opening showing
  only the tips of the first two toes; red sole Pantone 18-1663 TPX, visible in side view
  as a thin red stripe along the bottom edge only."
- Rule for all templates: every adjective that describes a size must carry its number
  on first use — "needle thin (5 mm shaft)", "small tip (5 mm)", "no platform (0 mm)".
  Adjectives without numbers stay only for qualities that have no number (gloss, curve).
- Measure the three unmeasured numbers (peep width, red-stripe thickness, vamp depth)
  from real product photos before writing them; record "unmeasured — do not invent" in
  the anatomy until then.

### Verification status
- Verified from local record: the 209-word / 1-number count was computed from
  prompt-templates.md in this batch.
- Two-source verified: 5 mm shaft (rounds 3–50 + SATRA ≤ 5 mm / < 10 mm); 5 mm tip
  (avantelle + SATRA); 15–20 mm pointed-toe allowance (Motawi + Koleff); 15–20 mm
  platform (multiple Very Prive listings); 78 mm last (So Kate sources in anatomy).
- Single-source flagged: the ~26–39 mm peep derivation (arithmetic from two verified
  inputs, not a measurement — do not use as a prompt number).

---

## 108 — Acceptance checklist only checks a static image, not a walking pose

### Sources
- avantelle.co.uk — "How to Walk in 120mm Heels: What the Shoe Asks of You":
  ball-forward, heel barely contacts the ground, trailing stabiliser, short stride,
  slight forward lean, tip ≈ 5 mm, 4–6 short wears to learn.
  https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you
- howcast.com — "How to Walk in Stilettos" (video + transcript): aim for the ball of the
  foot; heel strikes first but weight goes to the ball; heel-toe, heel-toe.
  https://howcast.com/videos/500318-how-to-walk-in-stilettos-high-heel-walking/
- facebook.com — Isabella Freo split-screen reel: "what the foot looks like with the shoe
  on" vs "what the foot is actually doing inside the shoe": toe contacts first, weight
  transfers through the ball until the heel lowers. https://www.facebook.com/reel/1794002391612620/
- femmehobbies.com — "How to Walk in High Heels Confidently": heel-to-toe roll, push off
  from the toes, smaller controlled steps, weight almost entirely on the toes in thin heels.
  https://femmehobbies.com/how-to-walk-in-high-heels-confidently/
- instagram.com — @yarakaitlinh, Miss Z 120 mm walk reel: foot-level camera, front/side/
  rear gait, heel click, ankle flex in 120 mm. https://www.instagram.com/reel/DYfV-y0sxki/
- instagram.com — Dr. Dana Figura, DPM: X-ray of foot in stiletto, weight shifted to the
  ball, plantar flexion shortens calf/Achilles. https://www.instagram.com/reel/DaiNO1kif6G/
- Image-search "walking in stiletto heels 120mm gait ball of foot": street-walk clip
  (hellorf.com) — trailing foot heel lifted, weight on the ball, heel tip contact only;
  4-panel gait illustration (guiame.com.br) — heel-first landing, both feet flat mid-stride,
  push off the ball, toe-off.
- Prior local record: 100-site update in prompt-templates.md already says "Peep check must
  be a walking pose" (foot slides forward after ~10 minutes; two-toe-tip peep becomes
  one-toe-tip peep) — but the SKILL.md checklist was never updated to match.

### What was learned
- The current SKILL.md checklist is entirely static: heel thick/bent/merged/missing tip;
  toe round/closed/square; peep too large/small; sole missing/pale/partial; platform
  missing/uneven/floating; toe count; ground contact ("both heels touching the ground").
  None of it can catch the failures that only appear in motion — and the log proves
  motion failures are the real ones: the peep slide (10-minute rule), the ball-forward
  gait, the heel-cup gap on a lifted foot.
- The old cue "both heels touching the ground" is WRONG for a walking pose and now
  contradicts the verified gait: at 120 mm with no platform the heel tip barely touches
  the ground and acts as a trailing stabiliser; the ball takes the weight from the moment
  of contact (Avantelle + lxrynow, already in anatomy). In a mid-stride frame only one
  heel is down at all, and barely. The static check must be split: standing pose = both
  heels down; walking pose = ball-forward, heel hovering/kissing.
- Walking-pose acceptance checklist (new, 8 checks — proposed for SKILL.md):
  1. Mid-stride frame: one foot ball-loaded, the other at toe-off with the heel lifted.
  2. Loaded foot: heel tip barely kissing the ground or hovering just above it — NOT
     planted flat as in a low heel.
  3. Trailing foot: heel lifted, shoe dangling from the toes at toe-off (the top-selling
     heel-dangle pose); sole flexes at the ball.
  4. Peep after the step: still two toe tips visible in BOTH shoes — the 10-minute slide
     must not have collapsed it to one tip; no toe squeezed to a single tip.
  5. No heel-cup gap on the lifted foot: vamp and heel cup do all retention work
     (strapless target — cf. Lidia, whose strap does this job).
  6. Ankle straight, not rolled in or out; knee soft, not locked; body slightly forward
     over the ball; short stride; arms natural.
  7. Red sole flashes as the foot lifts ("red sole facing the sky" — Bilibili standard
     credible shot); red only on the underside, never on the heel stem.
  8. Heel stays straight and vertical through the whole stride — no backward buckle, no
     forward lean; tip stays 5 mm, black.
- Camera for the walking check: ankle height, ground-level side-on stride (already in the
  video template); 120–240 fps freezes the 200–300 ms ground contact if video is ever used.

### What should change in the prompt/anatomy
- Add the 8-check walking-pose checklist to SKILL.md ("Check the result like a product
  photo" → add "Check the walking pose") and to prompt-templates.md as a "Walking pose"
  section. Amend "both heels touching the ground" to standing-pose-only.
- Add to the master prompt: "walking pose, mid-stride, weight on the ball of the front
  foot, heel tip of the loaded foot barely kissing the ground, trailing heel lifted with
  the shoe held by the toes, two toe tips visible in each shoe after the step."
- The peep check moves from the static list to the walking list (it already says so in
  the 100-site update; this item makes the checklist match).

### Verification status
- Two-source verified: ball-forward 120 mm gait, heel as trailing stabiliser
  (Avantelle + Howcast/Freo mechanics agree; Freo split-screen + @yarakaitlinh reel agree
  on toe-off/dangle); peep slide in motion (fashionforward wear test + Macy's reviews +
  PurseForum, already in the log).
- Single-source flagged: 4–6 wears to learn (Avantelle only); "red sole facing the sky"
  as the standard credible shot (Bilibili description via site-batch-08, single source).

---

## 109 — Daily learning and 50-round learning not joined into one continuous evolution workflow

### Sources
- Local record only: references/iteration-plan.md ("Daily supplement: the daily cron at
  about 09:38 CST does one extra iteration a day, studies one new real detail, logs it,
  and updates the skill. It does not replace the short term plan"); references/learning-log.md
  (rounds 3–50 in six batch files round-batch-A–F, then merged; 100-site sweep in ten
  site-batch files; each with its own "still missing" list, never cross-linked to the
  daily queue); SKILL.md ("When a fix works twice, move it into the prompt template …
  When a fix fails twice, drop it" — the promotion rule, with no tracker anywhere).

### What was learned
- Three separate tracks exist and never touch: (1) the daily cron — 1 iteration/day, 1 new
  detail, log + skill update; (2) the 50-round burst — 48 rounds in six parallel batches,
  merged once into the log; (3) the 100-site sweep — 10 site batches, merged once.
  Each track ends with its own "still missing" list (spool mm, Youpi single-source, EU
  price 695 vs 745, untested kind templates, untested framing). No file lists which
  "still missing" items the daily cron has picked up since, and daily entries do not
  reference round or site-batch numbers — so the same gap can be "discovered" again
  (spool mm was hunted in round 1, round 2, and again in this batch, item 102).
- The promotion rule ("works twice → template; fails twice → drop") has no tracker: no
  file records how many times a fix has worked or failed. The back-peep widening failed
  three times before anyone stopped rewording it (see item 106) — exactly the failure
  the rule was written to prevent.
- The iteration plan's Phase 1–4 is a one-shoe plan (heel → peep → whole shoe → final
  validation); the daily cron is a one-detail-a-day plan; the 50-round run was a
  knowledge-burst plan. None of them says what happens to a gap after it is found.

### What should change in the prompt/anatomy
- Proposed unified workflow — "continuous evolution loop", 7 stages, one queue
  (for the coordinator to create as references/learning-queue.md):
  1. INTAKE — one queue file holds every open gap with its origin (round/site-batch/log
     line), e.g. spool mm, Youpi confirmation, EU price, 18 untested kinds, 3 unmeasured
     numbers (item 107). Daily cron and burst rounds both pull from this queue; nothing
     is researched twice without a queue entry saying so.
  2. RESEARCH — search + image-search, two-source rule; single-source items stay flagged.
  3. LOG with root cause — every entry carries an A–E cause label (item 106) and the
     queue item it closes or advances.
  4. PROMOTE / DROP — a fix that works twice moves into the template; a fix that fails
     twice is dropped with its reason written down. Keep a two-column count per fix in
     the queue file so the rule is checkable.
  5. KIND-TEST QUEUE — the 18 untested kind templates (item 105) wait here for authorised
     generation; research does not mark a kind "done".
  6. WEEKLY MERGE — coordinator merges batch files into anatomy/templates/log, closes
     queue items, re-prioritises. Daily work without a weekly merge drifts (this batch
     is the 11th sync file; merges are the only thing that stops drift).
  7. GATE — a final image is generated only when the queue is empty for the target shoe
     AND both checklists pass (static + walking, item 108).
- Cadence: daily = 1 intake from the queue; weekly = merge + re-prioritise; burst rounds
  = only to clear a queue backlog, never as a separate track with its own numbering.
- Batch-file header standard (so merges are mechanical): date, items covered, sources,
  verification status per finding — the format this file uses.

### Verification status
- Verified from local record: the three tracks and their disconnected "still missing"
  lists are visible in iteration-plan.md and learning-log.md; the missing promotion
  tracker is visible by its absence (no file records fix work/fail counts).
- Single-source flagged: the 7-stage workflow itself is a design proposal from this
  batch, not a verified practice — adopt it for one week and keep it only if the queue
  stops producing duplicate hunts.

---

## 110 — Heel ≥ 12 cm hard rule not yet synced into every prompt template and checklist

### Sources
- Local audit only, 2026-12-02: grep + python section scan of SKILL.md,
  references/prompt-templates.md, references/heel-anatomy.md, references/learning-log.md,
  references/iteration-plan.md, searching for floor phrasing (≥120, >=120, "at least 120",
  "never below 12", "minimum 120") and for any "120" mention per section.

### What was learned
- Audit result: ZERO occurrences of any floor phrasing in any of the five files. The hard
  rule ("heel must be at least 120 mm, never below 12 cm") exists only in memory (added
  2026-12-02) and in this task's instructions — not in a single template or checklist.
- SKILL.md contains no "120" at all. Its prompt rule says "give its height in the prompt
  when the user gives one" — conditional, no floor. Its heel check ("reject when the heel
  looks thick, bent, merged with the leg or missing a tip") has no height check at all.
- prompt-templates.md: the master prompt states "120 mm" once, as a value, not a floor —
  nothing stops a later edit from drifting it to 100 mm. The whole file has 42 mm/cm
  tokens, almost all in kind templates and the 100-site update, not in the templates
  actually used for generation.
- Templates/checklists that LACK the floor and MUST carry it (target shoe):
  1. SKILL.md — build-prompt rule + heel acceptance check (no height check exists).
  2. Base shoe description ("use in every prompt" — currently no height at all).
  3. Full body, standing (no height).
  4. Side profile, verified in iterations 2 and 3 (no height).
  5. Close up, foot and shoe (no height).
  6. "What to add when a check fails" (no height-fail entry — add "heel under 120 mm:
      add 120 mm heel, ≥ 120 mm, never below 12 cm").
  7. Hero shot, full body (refers to the master prompt; carries no floor of its own).
  8. Shoe detail shot, low camera (no height).
  9. Framing templates (no height).
  10. Video framing template (no height).
  11. iteration-plan.md pass criteria ("tall about 120mm" — approximate, no floor).
  12. learning-log.md checklist ("heel thin tall straight black small tip" — no number).
- Kind templates whose stated heights are BELOW the floor — correct for the kind, but
  they need a guard note, not the floor imposed (a 120 mm kitten heel is not a kitten
  heel): Mary Jane 40–65 mm (platform version 8–13 cm); kitten heel 38–50 mm; block heel
  25–100 mm; cone heel 50–90 mm; spool heel 57–110 mm; square toe 90 mm; D'Orsay 85 mm;
  T-strap 8 cm; ankle strap 40 mm–120 mm (low end below floor); stiletto boot 85–120 mm
  (low end below floor). Guard wording: "below the user's ≥ 120 mm floor — do not use
  for the target shoe unless the height is raised to ≥ 120 mm, which changes the kind."
- Kind templates with NO height at all (need a height line added, with the floor for the
  target shoe): slingback pump, mule, wedge, open-toe sandal heel.
- Templates that HAVE 120 mm but still lack floor wording: master prompt ("120 mm" only);
  platform pump ("120 mm heel with 17 mm concealed platform" / round-2 "15 to 20 mm" —
  add "≥ 120 mm, never below 12 cm"); stiletto boot ("85 to 120 mm" — low end violates
  the floor as written).
- Direct conflict to fix: the 100-site update says "proportion and pitch matter more than
  the millimetre figure" (under "Anchor the height to a size"). That sentence now reads
  as permission to drift below 120 mm. It must be qualified: "proportion and pitch matter
  — but the 120 mm floor is absolute and never trades off against proportion."
- Proposed floor line (one sentence, paste into every target-shoe template/checklist):
  "Heel ≥ 120 mm, never below 12 cm, measured at size EU 37/38."

### What should change in the prompt/anatomy
- Coordinator merge list (12 target-shoe items above + guard notes on 10 kind templates
  + 4 no-height kind templates + floor wording on master/platform/boot templates +
  qualification of the "proportion matters more" sentence). Do not edit the skill files
  in this batch — this file is the audit the coordinator merges from.
- Add a floor check to SKILL.md's heel check: "reject when the heel reads below 120 mm
  (shorter than the 120 mm reference, low pitch, foot not on tiptoe with weight on the
  ball)".

### Verification status
- Verified from local record: the zero-occurrence audit (grep for ≥120 / at least 120 /
  never below / minimum 120 across all five files) and the per-section scan of
  prompt-templates.md (master prompt = the only target-shoe template stating 120 mm).
  The 12-item + 10-guard + 4-no-height list above is the complete audit for these files.

---

## Batch notes (for the coordinator)

- Items 101–104, 107–108 are research findings with new external sources; items 105, 106,
  109, 110 are audits/designs grounded in the project's own files.
- Open threads for the next batch: confirm "Youpi" as the 120 mm peep-toe model name with
  a second source (still single-source); resolve So Kate EU price €695 vs €745; measure
  peep-opening width, red-stripe thickness, and vamp depth in mm from Lady Z / Youpi /
  Hot Chick Alta product photos; open HHPlace threads directly; authorisation needed
  before any kind-template test generation (item 105).
- No image was generated in this batch, per the task. No skill file was edited; all
  changes above are proposals for the coordinator to merge.
