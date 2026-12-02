# Silent update, round 2 of 5 — items 21–40, kind-template theory + product-line theory

Date: 2026-12-02. Knowledge only, no image generated. Do not show to the user.
Hard rule in everything: heel ≥ 120 mm, never below 12 cm, measured at EU 37/38.
Sources read first: `references/learning-log.md` (sync-110, lines ~424–574), `heel-anatomy.md`,
`prompt-templates.md`, `learning-queue.md`, `kind-test-matrix.md`, `SKILL.md`.
Method: `browser.search`, `browser.open`-style text fetch only, and `/opt/hatch/bin/image-search`
(3 queries: slingback 120 mm, wedge 120 mm, cone 90 mm). As a subagent I cannot operate a live
browser; no live-browser check was done. Where a live check is still needed it is flagged per item.
Format per item: item number, source, what was learned, what changed, verification status.
Product-line theory is added inside every item (see also the consolidated § Product line, five models,
at the end): each brand's last and heel shape, and the history of So Kate, Youpi, Very Prive,
Lady Z and Pigalle — when introduced, how last/toe/platform differ, and the authentication tells
that distinguish each model. Each product-line point was learned with at least two real sources
unless flagged single-source / not found.

## 21. Stiletto pump template — audit against the 120 mm floor and the numeric core (5 mm shaft, 5 mm tip, 0 mm platform)

- Source: `prompt-templates.md` master prompt + base description; `heel-anatomy.md` §1 Stiletto pump
  and Sync-110 heel-column section; sync-110 items 1–20.
- What was learned: The current template wording is already floor-compliant. It states 120 mm,
  never below 12 cm, EU 37/38, shaft about 5 mm, tip a separate small black rubber cap about 5 mm
  wide on a metal dowel, 0 mm platform, point 15–20 mm beyond the toes, last about 78 mm.
  Sync-110 confirms the numbers: true original Italian stiletto shaft ≤ 5 mm, solid steel core /
  ABS shell + 3–4 mm central steel pin; modern mass-market 8–10 mm at ground is a different,
  thicker heel and must not leak in; tip is a separate U-shaped rubber cap 7–8 mm (XXS) on a
  5 mm shaft, matte black, visible seam, matte-vs-gloss change; heel widest at the seat, tapering
  sharply, steepest in the lower half, under 1 cm at ground; rake is qualitative only
  ("straight and unbent, slight rearward rake" — do not state degrees); heel centred directly
  under the heel cup, 1.5 mm placement error shifts weight entirely; pair symmetry ±2.0 mm.
- What changed: No wording change needed. Audit result: PASS as written. One guard to keep:
  the template must never soften "120 mm" to "tall stiletto" or "high heel" alone, and must never
  import the 100 mm Kate / 85 mm Pigalle heights as variants of this template.
- Product-line theory: So Kate is the reference stiletto pump for this template (see § Product line).
  Its last is narrow (~78 mm), toe elongated needle-sharp, vamp deep and low-cut, no platform,
  heel a ~5 mm steel-cored pin. Pigalle is the older, shorter-toe-box, higher-vamp cousin on the
  same pointed-pump last family; its heel is slightly thicker than So Kate's at the same 120 mm
  (HighHeelsDaily + Avantelle, two-source). Do not use a Pigalle 85/100 mm listing as the
  stiletto-pump reference.
- Verification: Two-source verified.

## 22. Peep toe pump template — same audit, plus peep width ratio and walking-pose check

- Source: `prompt-templates.md` peep-toe opening rule; `heel-anatomy.md` peep-toe §2 and sync-110
  items 21–40; `browser.search` "peep toe opening width one third half forefoot width ratio"
  (FashionForward.life 2026 series, 4 articles).
- What was learned: Template is floor-compliant (120 mm, 0 mm platform for the Youpi-style
  target; Very Prive platform version is a separate template). Peep width ratio: the anatomy file
  already states the opening is about one third to one half of forefoot width; the 2026
  FashionForward series corroborates the functional version of the same rule — an opening
  "about as wide as my two middle toes", a shallow oval framing the first two toes with the
  joints covered, rear edge ahead of the nail beds, upper edge above the toenails. A narrow slit
  presses across nails and disappears at standing height; a broad opening releases the forefoot
  and lets toes spread/project as the wearer walks. Walking-pose check (sync-110 item 108,
  checklist checks 4 + 2): peep must still show 2 toe tips after the step — the "ten minutes"
  slide rule, verbatim in a current source; sizing up worsens slide; a one-squeezed-tip peep
  after walking fails even if the at-rest still passes.
- What changed: Add to the template, in words: "opening about one third to one half of forefoot
  width, about as wide as the two middle toes; verify in a walking pose, two toe tips still
  visible after the step". Do not write a peep-opening width in mm — still unmeasured
  (learning-queue Q2). Do not write "So Kate peep toe" — the peep-toe 120 mm model is Youpi.
- Product-line theory: Youpi is the peep-toe 120 mm pump on a So-Kate-like heel (Fashionphile
  authenticated listings, 4.75 in heel, peep toe, red lacquered sole; PurseForum: "Peep toe
  with So Kate heel 120mm"). Very Prive is the peep-toe + concealed-platform sibling
  (15/17/20 mm by version, effective pitch 100–105 mm). Lady Z is the peep-toe + discreet
  platform + almond/round toe sibling. The three peep models are distinguished by
  toe + platform, not by the opening alone (see § Product line).
- Verification: Two-source verified for the ratio (anatomy sources + FashionForward 2026 series)
  and for the walking-pose check (sync-110 item 27/39, two-source). The 1/3–1/2 ratio itself
  rests on the anatomy file's earlier sources; no new mm measurement was found — flagged,
  do not convert the ratio to mm.

## 23. Pointed toe pump template — audit point length (~1 inch beyond toes) and empty-extension rule

- Source: `prompt-templates.md` master prompt; `heel-anatomy.md` §3 Pointed toe pump and
  sync-110 items 35, 41–44.
- What was learned: Template is floor-compliant and the numbers agree: point adds ~1 inch
  (~15–20 mm in the numeric core, "about 1 cm / ½ inch clearance past the longest toe" in
  sync-110 item 35 — the two figures describe different things and must not be conflated:
  15–20 mm is the visual extension of the point beyond the toes in the prompt core; ~1 cm is
  the clearance inside the shoe past the longest toe). Empty-extension rule confirmed:
  toes lie flat in the wider ball area, ~½ inch short of the front; the sharp tip is empty
  space; sizing up does not widen the point; taper begins ahead of the ball. Failures to
  keep in wording: winkle-picker (point longest part), banana (tip curls up 10–20°),
  beak (tip hooks down, seen in iteration 3); tip level with the sole.
- What changed: No numeric change. Clarify in the template that "15–20 mm beyond the toes"
  is visual length, not internal clearance, so a future merge does not "correct" one figure
  to the other. Keep the negative: no rounded cap, no almond curve at the tip.
- Product-line theory: So Kate has the longest, sharpest point in the five-model set
  (elongated needle-sharp, straight converging taper); Pigalle's point is shorter and its
  toe box shorter, with a higher vamp (ChicPursuit + ApartStyle + Avantelle, three sources
  agreeing on shorter toe box; HighHeelsDaily adds So Kate's heel is significantly thinner
  and its pitch greater). Very Prive / Lady Z / Youpi points are shorter/rounder than
  So Kate's because the peep opening interrupts the taper — a pointed + peep shoe accepts
  a slightly softer point than closed So Kate (sync-110 item 38).
- Verification: Two-source verified.

## 24. Slingback template — natural height unstated: common heights in real listings, guard note for the 120 mm floor

- Source: `browser.search` "slingback stiletto heel 120mm pointed toe pump listings";
  `heel-anatomy.md` §4 Slingback; `prompt-templates.md` slingback template.
- What was learned: Slingback has no single natural height — it is a back construction, not a
  heel height, and real listings span the whole range. At the 120 mm end, verified in this
  round: Valentino Garavani VLogo Slingback Platform Pumps 120 mm with a 20 mm platform
  (Poshmark listings, sizes 36 / 36.5 / 37.5, retail $1,270–$1,550); Christian Louboutin
  Very Privé Slingback 120 mm peep-toe (Poshmark); Private Number 120 slingback, ~120 mm
  stiletto, concealed platform, elasticated strap; Hot Chick Sling Alta 120 mm slingback,
  peep toe, patent calf. At the low end, the anatomy file already records Manolo Blahnik
  Mayslibi 70 (70 mm) and Hangisi 70 mm, and Neiman Marcus lists Miss Z slingback at 100 mm.
  So the common range is roughly 70–120 mm, with 85/100 mm the luxury middle and 120 mm the
  top end, usually with a platform when it is a Louboutin/Valentino slingback.
- What changed: Add an explicit height line to the slingback template — it currently has none:
  "heel 120 mm, never below 12 cm, measured at EU 37/38; if a platform is shown, state it
  (e.g. 20 mm) and keep the heel at 120 mm — the platform does not replace heel height."
  Guard note: a 70 mm Mayslibi/Hangisi slingback is a real shoe but is never the main model;
  record "natural height" if one is ever generated at 70/85/100 mm.
- Product-line theory: Paris Texas Lidia is the 120 mm pointed slingback reference in the
  existing file (black patent, 120 mm stiletto, tan sole, closed toe — take the silhouette,
  exclude strap/tan sole/closed toe for the strapless target). Louboutin slingback variants
  of the five models: Hot Chick Sling Alta 120 (peep, platform family) and Private Number
  120 (peep, concealed platform). Last/heel: slingback does not change the last; the strap
  must sit in the dip above the heel bone, elasticated or buckled, never cutting the Achilles,
  never floating — the strap is the retention device, so a slingback at 120 mm is walkable
  where the strapless pump relies on vamp + heel cup alone.
- Verification: Two-source verified for the 120 mm end (Valentino listings in three sizes +
  Louboutin Private Number / Hot Chick Sling Alta listings) and for the low end (anatomy
  file's Mayslibi/Hangisi 70 mm + Neiman Marcus Miss Z 100 mm). The "70–120 mm common range"
  is a synthesis of those listings, not a published range — flagged as synthesis, not a
  manufacturer's spec.

## 25. Mule template — priority test kind: theory test plan (vamp 60–65%, heel-cup depression 2.5–3.0 mm)

- Source: `heel-anatomy.md` §5 Mule + Round-2 mule detail; `prompt-templates.md` mule template;
  `browser.search` "mule heel 120mm stiletto backless pump" (this round);
  `kind-test-matrix.md` (priority: mule first).
- What was learned: A 120 mm mule is real, not a raised-variant invention: Christian Louboutin
  Multitaski Alta 120, backless sandal/mule, 120 mm thin stiletto, front platform
  (Poshmark/Grailed); mass-market 120 mm pointed mules exist (sexytag, ~120 mm/4.7 in);
  Instagram seller comparisons label mule heels 120 mm vs 100 mm explicitly. The anatomy
  numbers stand: vamp must cover 60–65% of foot length toe-tip to instep crest (~170 mm on a
  245 mm foot; below 55% / under 150 mm the foot slides out — sitting-only; above 70% the
  vamp digs into the instep tendon); contoured heel-cup depression 2.5–3.0 mm; arch biscuit
  3.5–4.0 mm high-density EVA; footbed lambskin/reverse micro-suede, not glossy synthetic PU;
  outsole under 120 g per half pair. Above 60 mm a backless shoe is held on by toe clawing,
  not construction (kitten-mule rule) — at 120 mm this is the central physical tension of
  the kind, and the test must show it, not hide it.
- What changed (theory test plan, no generation — testing is BLOCKED without user authorisation):
  Pass = (1) completely backless, no strap, no heel counter drawn; (2) vamp coverage reads
  60–65% of foot length, heel fully exposed; (3) heel 120 mm, 5 mm shaft, 5 mm tip, under the
  heel cup; (4) foot held by vamp friction — toes flat, no clawing, no heel-cup gap, no foot
  sliding forward out of the vamp; (5) walking pose: shoe dangles from the toes on lift,
  heel tip barely kissing. Fail = any of: counter/strap added by the model (the commonest
  mule failure); vamp <55% (foot slides out) or >70% (digs in); heel thick/bent; toes
  clawed to hold the shoe on; heel hidden behind the foot. Record height used (natural vs
  raised) — here 120 mm is natural for the Multitaski Alta reference, so no raised-variant
  label is needed.
- Product-line theory: No mule among the five Louboutin models is the mule reference; the
  closest is Multitaski Alta 120 (backless, platform, thin stiletto). Louboutin last/heel
  shape carries over: narrow last, ~5 mm stiletto, red sole. A mule on a So Kate last
  would read as a So Kate with the counter removed — that is the correct mental model, and
  the test must check the model does not re-add a counter.
- Verification: Two-source verified for 120 mm mules existing (Multitaski Alta 120 listings +
  Instagram 120 mm mule labelling) and for the vamp/cup numbers (anatomy Round-2 sources,
  two-source in the log). The "above 60 mm held by toe clawing" rule is from the anatomy
  file's kitten-mule note — single-source flagged in the log, keep as a check not a fact.

## 26. Ankle strap template — priority test kind: theory test plan (strap 1.5 cm above malleolus, buckle off Achilles, one-finger gap)

- Source: `heel-anatomy.md` §6 Ankle strap + Round-2 detail; `prompt-templates.md` ankle-strap
  template; `browser.search` "ankle strap stiletto heel 120mm pump" (this round);
  `kind-test-matrix.md` (priority: ankle strap second, after mule).
- What was learned: A 120 mm ankle-strap shoe is real and common at luxury level:
  Christian Louboutin Miradona 120 (black patent, peep toe, front platform, adjustable
  buckle ankle strap, thin stiletto, Grailed/Poshmark); Miss Z 120 mm leather ankle-strap
  sandals, open toe, 120 mm stiletto, red sole (Neiman Marcus, $1,195); Jimmy Choo Alva
  120 mm black suede ankle-strap stiletto sandals; The Attico pointed-toe stiletto pumps,
  buckle ankle strap, 120 mm. The anatomy numbers stand: strap in the dip just above the
  ankle bone, about 1.5 cm above the malleolus; 2 cm too low and it crosses the widest part
  of the instep where the tendons sit and leaves a red line; buckle slightly to the outside,
  never directly on the Achilles tendon; one finger must fit between strap and skin (ankles
  swell during the day); slim low-slung strap (Gianvito Rossi Portofino) avoids breaking the
  leg line; matching strap colour to skin tone removes the visual break.
- What changed (theory test plan, no generation — BLOCKED without user authorisation):
  Pass = (1) strap sits in the dip ~1.5 cm above the malleolus, circling the ankle, not the
  instep and not the calf; (2) buckle off-centre to the outside, never on the Achilles;
  (3) one-finger gap visible — strap touches skin, neither floating nor cutting in;
  (4) heel 120 mm, 5 mm shaft, 5 mm tip, under the cup; (5) ankle straight, Achilles straight
  into the cup, no twist. Fail = strap across the toes/instep; buckle centred on the Achilles;
  strap floating off the skin or pinching a red line; strap so wide it reads as a cuff;
  ankle twisted. Record height used: 120 mm is natural for Miradona/Miss Z/Alva, so no
  raised-variant label needed. Note the leg-line trade-off in the plan: the strap shortens
  the leg visually, so the test image should be judged on the strap, not on leg length.
- Product-line theory: Miss Z is the Louboutin ankle-strap 120 mm reference (open toe,
  platform sandal, 120 mm stiletto); Miradona 120 is the peep-toe + platform + ankle-strap
  combination. Neither is one of the five core models, but both prove the strap + 120 mm
  combination is a real last/heel shape, not a raised invention. Last: same narrow Louboutin
  last; the strap is an addition to the pump last, not a different last.
- Verification: Two-source verified for 120 mm ankle-strap shoes existing (Miradona +
  Miss Z listings, Neiman Marcus + Grailed) and for the strap numbers (anatomy Round-2
  sources, two-source in the log).

## 27. Mary Jane template — natural 40–65 mm block heel vs 120 mm floor: guard note and raised-height variant in theory

- Source: `heel-anatomy.md` §7 Mary Jane + Round-2 detail; `prompt-templates.md` Mary Jane
  template; `browser.search` "Mary Jane platform heel 120mm 8-13 cm" (this round).
- What was learned: The classic Mary Jane in the file (one instep strap, round toe, block heel
  40–65 mm) is below the floor and can never be the main model as written. But a 120 mm
  Mary Jane is a real, current product — it is always a platform Mary Jane: Jimmy Choo
  Marene Mary Jane 120, round toe, architectural block heel, 120 mm lift, 30 mm platform
  (jimmychoo.com + Level Shoes: heel 12 cm, platform 3 cm); Gianvito Rossi 120 leather
  platform Mary Jane pumps, ~120 mm heel with a 40 mm platform; Maison Margiela Sketch
  120 mm Mary Jane pumps, sculpted flared heel, front platform, peep toe. The anatomy
  file's "modern platform Mary Janes have 1–3 cm soles and 8–13 cm heels" is corroborated
  by all three. Effective pitch of the Marene is therefore 120 − 30 = 90 mm; of the
  Gianvito Rossi, 120 − 40 = 80 mm — state the platform whenever the 120 mm figure is used.
- What changed: Guard note (already in prompt-templates.md sync-110 section, now confirmed
  with named models): "Block version 40–65 mm is below the floor; never the main model.
  The floor-compliant variant is the platform Mary Jane: heel 120 mm, platform 30–40 mm,
  effective pitch 80–90 mm, round toe, one instep strap with buckle/button." Raised-height
  variant in theory: take the classic Mary Jane last (round toe, instep strap) and raise
  the heel to 120 mm on a 30 mm platform + block heel; do NOT raise it to a 120 mm stiletto
  with no platform and call it a Mary Jane — no such real shoe was found, and a needle
  stiletto under a round-toe Mary Jane upper contradicts the kind's block-heel identity.
  If generated at natural 40–65 mm, record "natural height, not the target shoe".
- Product-line theory: No Mary Jane among the five Louboutin models; the Marene is the
  non-Louboutin proof that the kind reaches 120 mm only via platform + block. Last/heel:
  round toe, wide block heel (base 25–40 mm class), strap across the instep transferring
  load to the arch — the strap, not the heel, is the kind's retention device. Authentication
  does not apply (not a Louboutin model); the Marene's tells are its crystal buckle and
  architectural block heel, per Jimmy Choo's own description.
- Verification: Two-source verified for 120 mm platform Mary Janes existing (Jimmy Choo
  official + Level Shoes for Marene; Reversible/Farfetch for Margiela Sketch).

## 28. Platform pump template — audit Very Prive 15/17/20 mm version wording and effective pitch 100–105 mm

- Source: `prompt-templates.md` platform pump template + sync-110 Very Prive section;
  `heel-anatomy.md` §8 Platform pump + Round-2 Very Prive correction; sync-110 item 17.
- What was learned: Template wording is correct and must not be "fixed" to one figure:
  original Very Prive 120: 15 mm in some listings, 17 mm measured in others; New Very
  Prive 120: 19–20 mm. Effective pitch: New 120 − 20 = 100 mm; original 120 − 17 = 103 mm,
  120 − 15 = 105 mm. The official Louboutin pages publish the 120 mm heel only and never
  the platform in mm — that is why listings disagree. Platform is forefoot-only by
  definition; patent taper fore ≥ 10 mm, thinner at rear; arch stays open; a sole thick
  to the heel is a wedge, not a platform pump. Platform body black patent; red only as a
  thin line along the bottom edge. "Concealed" ≠ invisible — it reads as a sculpted
  thickened forefoot.
- What changed: No change. Audit result: PASS. Keep the version-dependent wording
  ("concealed platform 15 to 20 mm depending on version, 20 mm for the New, 15 to 17 mm
  for the original") and the pitch range (100–105 mm). Add the guard: the platform
  figure is never the heel figure — a listing that says "120 mm platform" is a confusion
  to reject, and the heel stays 120 mm in every version.
- Product-line theory: Very Prive is the platform-pump model of the five (see § Product line):
  introduced 2009 (first released 2009 per the HuggingFace dataset of official descriptions;
  auction record dates a Very Prive 120 python pair c.2008–2012), peep toe, curved
  décolleté, little bow, concealed platform, 120 mm stiletto. New Very Prive has a shorter
  toe box than the original (Poshmark/retailer size notes, two-source). Lady Peep 150 is
  the taller platform sibling (150 mm heel, 30–50 mm platform, most listings 40–50 mm).
  Authentication: the platform is the tell — a "Very Prive" with no platform, or with a
  platform running to the heel, is not a Very Prive.
- Verification: Two-source verified (sync-110 item 17 + anatomy Round-2 correction, both
  two-source; 2009 date is single-source flagged — the HuggingFace dataset line only;
  the c.2008–2012 auction dating corroborates the era, not the exact year).

## 29. Wedge template — natural height unstated: real wedge heights, guard note

- Source: `browser.search` "wedge heel height mm women's shoes typical 80 100 120mm";
  `/opt/hatch/bin/image-search` "wedge heel 120mm sandal" (Chocazeppa Spikes 120 mm wedge
  sandal, Farfetch); `heel-anatomy.md` §9 Wedge.
- What was learned: Wedge has no single natural height; luxury listings cluster 85–140 mm.
  Verified in this round: Louboutin Zezeenella wedge sandal 100 mm; Saint Laurent Orhand
  peep-toe wedges ~110 mm; Saint Laurent La Scandale / Lydia wedge ~110 mm; Schutz wedge
  sandals 100 mm, Schutz Keefa platform sandals 120 mm wedge, Schutz Stella slingback
  ~120.65 mm wedge; Jimmy Choo Prova wedge sandals 120 mm; Louboutin Chocazeppa Spikes
  120 mm wedge sandal (image-search, Farfetch); Louboutin 140 mm peep-toe wedge sandals;
  Burberry espadrille wedge 140 mm; Gucci platform wedge 140 mm; Alaïa woven wedge
  slingback 110 mm. Mid-range guides put the wedge comfort range at 60–100 mm
  (JoesFootwear table) and the 3D Footwear Academy chart at 3–12 cm — the 120 mm end is
  real but is the top end, usually a sandal/espadrille, not a closed pump. Jute compresses
  30–50% under load, so cheap espadrille wedges arrive 1–3 cm shorter than advertised
  (anatomy file) — a wedge's stated height is less reliable than a stiletto's.
- What changed: Add an explicit height line to the wedge template — it currently has none:
  "heel 120 mm, never below 12 cm, measured at EU 37/38; wedge is one continuous solid
  piece toe to heel, no gap under the arch, no separate heel column." Guard note: the
  120 mm wedge is a real sandal/espadrille height (Prova / Chocazeppa / Keefa), so no
  raised-variant label is needed at 120 mm; below 120 mm (85/100/110 mm) record
  "natural height, not the target shoe". Keep the wedge-vs-platform distinction in the
  wording: a platform pump keeps the arch open; a wedge fills it.
- Product-line theory: No wedge among the five Louboutin models; the Chocazeppa 120 mm is
  the Louboutin wedge proof. Last/heel: a wedge has no heel column at all — the "heel
  shape" is the solid wedge itself, so the 5 mm shaft / 5 mm tip numeric core does NOT
  apply to a wedge; writing it into a wedge prompt would be a category error. The red-sole
  rule still applies where the shoe has a red sole (Zezeenella: red on the sole).
- Verification: Two-source verified for 100–120 mm wedges existing (Editorialist listings
  across brands + image-search Farfetch Chocazeppa 120 mm). The 85–140 mm cluster is a
  synthesis of those listings — flagged as synthesis.

## 30. Kitten heel template — 38–50 mm vs floor: guard note and raised-height variant in theory

- Source: `heel-anatomy.md` §10 Kitten heel + Round-2 exact mm; `prompt-templates.md` kitten
  template; sync-110 item 16; 3D Footwear Academy chart (kitten 3–5 cm) via search in
  item 33's round.
- What was learned: Kitten heel is defined by its height: 38–50 mm, base 10–15 mm, tip
  8–12 mm, about a pencil eraser, slight curve, set slightly in from the back. The
  3D Footwear Academy chart (kitten 1.2–2 in / 3–5 cm) and StyleWile (3.5–4.75 cm)
  agree. There is no real 120 mm kitten heel — "kitten" and "120 mm" contradict each
  other by definition, unlike Mary Jane or block, which reach 120 mm via platform.
  A 120 mm heel with a kitten-like slim shape is a stiletto, not a kitten heel.
- What changed: Guard note (already in prompt-templates.md, confirmed): "Natural height
  38–50 mm is below the floor; a kitten heel is never the main model. If generated,
  note 'natural height, not the target shoe'." Raised-height variant in theory: there is
  none that keeps the kind's identity — the honest raised variant is to rename it: use
  the kitten's other traits (slight curve, set in from the back edge, slim) on a 120 mm
  stiletto and call the result a stiletto pump, not a kitten heel. Do not write
  "120 mm kitten heel" in a prompt; the model will either draw a short heel (floor fail)
  or a stiletto mislabelled as a kitten (kind fail).
- Product-line theory: Khaite calls the Jett D'Orsay's 85 mm heel a "kitten heel" in
  retailer copy (FWRD) even though 85 mm is above the 38–50 mm kitten range — proof
  that "kitten" is used loosely in retail as "low stiletto", and that retail labels
  must not be trusted for the kind definition. None of the five Louboutin models is a
  kitten heel; the closest is the Kate 85 mm, which is a low stiletto, not a kitten.
- Verification: Two-source verified for the 38–50 mm definition (anatomy Round-2 +
  3D Footwear Academy / StyleWile charts). The "no 120 mm kitten heel exists" claim is
  a negative verified by absence across the searches in this round — flagged as a
  negative, not a positive source.

## 31. Block heel template — 25–100 mm, sweet spot 60–75 mm: audit against floor, where 120 mm block is and is not realistic

- Source: `heel-anatomy.md` §11 Block heel + Round-2 detail; `prompt-templates.md` block
  template; `browser.search` "block heel 120mm pump women's shoes" (this round).
- What was learned: The file's 25–100 mm range with a 60–75 mm sweet spot is the
  everyday block range, and it is below the floor at its top end. But a 120 mm block
  heel is real — it is almost always a platform block heel: Fendi After 9 Bow Platform
  Pump, 120 mm heel, 19 mm (3/4 in) platform, 100 mm heel slope, size 41 (Nordstrom,
  $1,350); Larroudé Ari Leather Platform Pumps, 120 mm heel, 40 mm platform, block heel,
  round toe (Shopbop, $395); Miu Miu 120 mm suede pumps, round toe, curved block heel
  (Editorialist); Fendi cavallino 110 mm block heel, square toe. Without a platform, a
  120 mm block heel is rare in listings — the block's wide base (25–40 mm vs 8–15 mm
  for a stiletto) makes a no-platform 120 mm block very steep and heavy, and brands
  offset it with a platform. Effective pitch: Fendi 120 − 19 ≈ 101 mm; Larroudé
  120 − 40 = 80 mm.
- What changed: Audit result: template wording is floor-compliant only if the height line
  is added. Add: "heel 120 mm, never below 12 cm; block heel at 120 mm is a platform
  block heel — state the platform (e.g. 20–40 mm) and the effective pitch; a no-platform
  120 mm block heel is not a standard real shoe, record it as a raised variant if drawn."
  Keep the block's own numbers (base diameter 25–40 mm, stacked ~5 mm layers or chunky
  moulded, almost as wide at base as at top, no taper to a stiletto point).
- Product-line theory: Jimmy Choo Marene Mary Jane 120 (item 27) is the same pattern in
  another kind — 120 mm block + 30 mm platform. No block heel among the five Louboutin
  models; the five are all stiletto-heeled, which is itself a distinguishing fact:
  a block heel on a So Kate / Pigalle last would be a different shoe, not a variant.
  Last/heel: block heel pairs with square/round toe (Bottega Veneta Tower 91 mm, block),
  never with a needle point — see item 34.
- Verification: Two-source verified for 120 mm platform block heels existing (Nordstrom
  Fendi + Shopbop Larroudé, both with platform figures). The "no-platform 120 mm block
  is rare" claim is a negative from those searches — flagged as a negative.

## 32. Cone heel template — 50–90 mm, tip 12–18 mm, top 22–30 mm: guard note and raised variant in theory

- Source: `heel-anatomy.md` §12 Cone heel + Round-2 exact mm; `prompt-templates.md` cone
  template; `browser.search` "cone heel 120mm spool heel 110mm square toe block heel 120mm"
  (3D Footwear Academy chart: cone 5–9 cm; StyleWile: cone maximum 5–7 cm).
- What was learned: Cone is defined by taper: wide at the top (22–30 mm where it meets
  the shoe), tapering to a tip 12–18 mm, height 50–90 mm, inverted triangle / funnel
  outline, softer than a stiletto. The two charts agree on the range (5–9 cm /
  max 5–7 cm). No 120 mm cone heel was found in this round's searches — the cone's
  geometry (wide top, narrow tip) at 120 mm would be a very tall funnel, and brands do
  not list one; the closest tall tapered heels are stilettos and flares.
  `/opt/hatch/bin/image-search` "cone heel pump 90mm" returned a pointed-toe cone pump
  described as ~5–7 cm, corroborating the top of the range.
- What changed: Guard note (already in prompt-templates.md, confirmed): "Natural height
  50–90 mm is below the floor; raise to 120 mm for the target, or record natural height."
  Raised-height variant in theory: scale the cone proportionally — keep the top:tip ratio
  (top ~22–30 mm, tip 12–18 mm at 50–90 mm; at 120 mm do NOT invent new mm, state the
  ratio: tip about half to three-fifths of top width, inverted triangle, no stiletto
  point). State explicitly that a 120 mm cone is a raised variant with no real-shoe
  reference found — unlike block/Mary Jane, there is no platform-cone 120 mm listing
  to anchor it. Fail modes to keep: reversing the taper (wide at floor = flare, not cone),
  making it a stiletto, making the tip too sharp.
- Product-line theory: No cone heel among the five Louboutin models; all five are
  stiletto-heeled. A cone on a So Kate last would change the heel silhouette entirely —
  the heel is the kind, so a cone So Kate is not a So Kate. Authentication does not
  apply; the cone's tell is its outline, not a brand mark.
- Verification: Two-source verified for the 50–90 mm / tip / top figures (anatomy Round-2 +
  3D Footwear Academy chart). The "no 120 mm cone found" claim is a negative — flagged
  as a negative, needs a live-browser listing check before the raised variant is ever
  generated.

## 33. Spool heel template — 57–110 mm, 60% waist proportion: proportion-based template wording, no invented mm

- Source: `heel-anatomy.md` §13 Spool heel + Round-2 note; `prompt-templates.md` spool
  template; sync-110 item 16 and item 102 (spool mm hunt closed after three rounds);
  `browser.search` cone/spool round (3D Footwear Academy: spool 4–8 cm; StyleWile:
  spool wide top/bottom, narrow middle, low variation now dominant; Luxe Digital:
  Amina Muaddi Gilda 70 mm spool mules).
- What was learned: Spool width in mm is still unfindable — sync-110 item 102 closed the
  hunt after three rounds, and this round found no new mm source either. Heights in
  listings: 57, 75, 85, 110 mm (anatomy file); the 3D Footwear Academy chart gives
  4–8 cm as typical, which conflicts with the 110 mm listing at the top end — the
  chart is a typical range, the listings are the extremes; both are recorded, neither
  is discarded. The proportion is the template: waist about 60% of top and base width,
  base about the same width as the top, hourglass / cotton-reel profile seen from the
  side, Victorian / Baroque-Rococo origin, most stable of the tapered shapes because
  the base is wide.
- What changed: Proportion-based wording to use (no invented mm): "spool heel, wide at
  top and bottom, narrow in the middle, waist about 60 percent of the top and base
  width, base about the same width as the top, hourglass profile seen from the side,
  height 57 to 110 mm in listings; heel 120 mm, never below 12 cm, for the target —
  a 120 mm spool is a raised variant, 10 mm above the highest listing found."
  Do not write any spool width in mm. Photo-ratio method (measure waist/top/base off a
  product photo) stays the only measurement route (learning-queue Q1, closed).
- Product-line theory: No spool heel among the five Louboutin models. The spool's
  nearest luxury reference is Amina Muaddi Gilda 70 mm spool mules (Luxe Digital) —
  a different house, a different last, and 70 mm, so it proves the shape, not the
  height. A spool heel must never be drawn as a cone (one pinch, not a straight taper)
  or as a straight column.
- Verification: Two-source verified for the 60% proportion and the hourglass shape
  (anatomy Round-2 + Luxe Digital / StyleWile descriptions). Two-source verified as a
  negative for spool mm (three-round hunt, sync-110 item 102). The 110 mm top listing
  vs 4–8 cm chart conflict is recorded, not resolved.

## 34. Square toe template — 90 mm, tapered square, pairs with block not stiletto: audit the no-stiletto rule

- Source: `heel-anatomy.md` §14 Square toe + Round-2 Bottega Veneta detail;
  `prompt-templates.md` square-toe template; sync-110 item 50.
- What was learned: The no-stiletto rule holds in the current line: Bottega Veneta's
  signature is a tapered square toe, not a blunt rectangle, paired with a block or
  sculptural heel, never a needle stiletto in the current line. Models: Mule Pump
  90 mm with Mary Jane strap and gold buckle; Parco 90 mm mule, modern square open toe,
  90 mm block heel; Tower pump 91 mm, flat square toe, block heel, rhinestone suede;
  Storm ankle boot, square toe, leather-covered block heel 90 mm. The 90 mm figure is
  the kind's natural height in those models, and it is below the floor. This round's
  block search corroborates the pairing from the other side: Fendi 110 mm block heel
  with square toe, Pinko 120 mm platform sandals with square toe + block heel.
- What changed: Audit result: template wording is correct on the pairing, but it lacks
  the floor line. Add: "heel 120 mm, never below 12 cm, for the target; square toe
  pairs with a block or sculptural heel — never draw a needle stiletto under a square
  toe in the current line; a 120 mm square-toe shoe is therefore a 120 mm platform
  block heel (see item 31), not a square-toe stiletto." Keep "tapered square, not a
  blunt rectangle" and "toes lying side by side, not squeezed".
- Product-line theory: None of the five Louboutin models has a square toe — So Kate,
  Pigalle, Youpi and Very Prive are pointed; Lady Z is almond/round. A square toe on
  any of the five lasts would be a different last, not a variant: the last determines
  the toe, and the toe determines the heel pairing. Authentication tell by exclusion:
  a "So Kate" with a square toe is not a So Kate.
- Verification: Two-source verified for the Bottega Veneta pairing rule (anatomy Round-2
  sources) and for square + block at 110–120 mm (Fendi + Pinko listings this round).

## 35. Open toe sandal template — natural height unstated: real heights, guard note

- Source: `browser.search` "open toe sandal stiletto heel 120mm high heel sandal";
  `heel-anatomy.md` §15 Open toe sandal; `prompt-templates.md` open-toe sandal template.
- What was learned: Open-toe sandal, like slingback, is a construction, not a height —
  real heights span kitten to 120 mm, and 120 mm is well represented: Femme LA GG Heel
  sandal, open pointed toe, adjustable ankle strap, self-covered stiletto 4.75 in
  (120 mm) (Nordstrom); Femme LA XIV sandal, open pointed toe, 120 mm stiletto;
  Femme LA Athens lace-up sandal, open rounded toe, 120 mm stiletto; Giuseppe Zanotti
  Chantal multi-strap sandal, open toe, 120 mm heel, ~5 mm platform, EU 37 (Poshmark);
  Christian Louboutin Choca Lux studded sandal, open round toe, stiletto, heel height
  listed as 120 mm (Poshmark — note: the same listing also gives 8.5 cm / 9 cm figures
  for height/platform, an internal inconsistency; do not cite Choca Lux alone);
  FSJ open-toe ruffle-strap sandal, 120 mm stiletto, lace-up ankle strap. The anatomy
  file's thong-sandal mechanics also stand: a thong + ankle strap is a three-point
  harness, ankle wrap stops forward slide, toe post is a rudder, a toe post half a
  centimetre too high loses tension.
- What changed: Add an explicit height line to the template — it currently has none:
  "heel 120 mm, never below 12 cm, measured at EU 37/38; toes fully open, all five toes
  visible, toenails painted, straps not cutting the toes, no toe past the front edge."
  Guard note: 120 mm is natural for this kind (Femme/Zanotti/Chantal), so no
  raised-variant label is needed at 120 mm; below 120 mm record "natural height".
  Keep the distinction from peep toe: peep shows two toe tips through an opening;
  open-toe sandal shows the whole forefoot.
- Product-line theory: Miss Z 120 (ankle-strap sandal, open toe) and Choca Lux 120 are
  the Louboutin open-toe proofs; none of the five core models is an open-toe sandal
  (Youpi/Very Prive/Lady Z are peep-toe, So Kate/Pigalle closed). Last/heel: same narrow
  last and ~5 mm stiletto as the pumps; the sandal upper is straps, not a vamp, so the
  vamp-depth and toe-cleavage rules do not apply — the strap-placement rules do.
- Verification: Two-source verified for 120 mm open-toe sandals existing (Nordstrom
  Femme GG/XIV + Poshmark Zanotti Chantal, both with 120 mm stated). Choca Lux is
  single-source flagged because of its internally inconsistent heights — do not use it
  as the sole proof.

## 36. Stiletto boot template — 85–120 mm, shaft measurements: audit zip side, shaft follow, heel under cup

- Source: `heel-anatomy.md` §16 Stiletto boot + Round-2 detail; `prompt-templates.md`
  stiletto-boot template; sync-110 guard note for boots.
- What was learned: Template range is 85–120 mm (anatomy Round-2 update corrected the
  earlier 85–110 mm to 85–120 mm). Shaft measurements are published like heel
  measurements: e.g. 330 mm / 13 in shaft with 15.7 in circumference; knee-high 15 in
  shaft, 14.5 in circumference typical. Models: Le Silla Colette 120 mm boots, lambskin,
  pointed toe, front lace-up + side zip, knee-high and thigh-high; Louboutin Miss Z
  Botta 100 mm knee-high, side zip, Everlasting Red sole; So Kate booties, covered
  stiletto ~85 mm, side zip; Raye Zepplin bootie 100 mm stiletto, shaft ~120 mm, side
  zip; Pavlova 100 mm satin booties, square toe, lace-up vamp, corset side boning.
  Zip is almost always on the side — the template's "side or back zip" is too loose:
  side is the norm, back is the exception, front zip is a lace-up-boot feature
  (Colette), not a pump-boot feature.
- What changed: Tighten the template: "side zip (almost always; back zip is the
  exception — state it if used), shaft follows the leg with only a slight fold at the
  ankle, heel 120 mm, never below 12 cm, for the target — use the 120 mm end of the
  85–120 mm range; heel directly under the heel cup; shaft height and circumference
  stated in mm (e.g. 330 mm shaft); pointed toe; no peep toe unless asked."
  Guard: an 85/100 mm boot (So Kate bootie 85, Miss Z Botta 100) is a real shoe but
  below the floor — record "natural height" if generated at 85/100 mm.
- Product-line theory: So Kate booties (~85 mm, side zip, covered stiletto) are the
  boot form of the So Kate last — same pointed toe and narrow last, shorter heel.
  Miss Z Botta 100 mm is the knee-high boot form of the Miss Z sandal last. Neither
  reaches 120 mm as a bootie; Colette 120 mm is the 120 mm boot proof, from Le Silla,
  not Louboutin — its last is Le Silla's, pointed toe, front lace-up + side zip.
  Authentication for Louboutin boots follows the pump tells (red sole, insole stamp,
  outsole stamp, no certificate) plus the side-zip placement.
- Verification: Two-source verified for the 85–120 mm range and side-zip norm
  (anatomy Round-2 sources + the model list). The "front zip is lace-up-boot only"
  point is single-source flagged (Colette listing only).

## 37. D'Orsay template — 85 mm Khaite Jett: guard note for the floor, arch-reveal wording

- Source: `heel-anatomy.md` §17 D'Orsay + Round-2 detail; `prompt-templates.md` D'Orsay
  template; `browser.search` "Khaite Jett D'Orsay 85mm T-strap Sally pump 80mm" (this round).
- What was learned: Khaite Jett D'Orsay 85 mm is confirmed across retailers: FWRD
  ($980, patent leather, pointed toe, kitten heel, heel ~85 mm / 3.35 in, style
  KTAH-WZ246); Editorialist (85 mm / 3.4 in, stiletto heel, pointed toe); Italist
  (85 mm leather-covered stiletto, curvy side cut-out); Bloomingdales.ae (85 mm /
  3.34 in, discreet internal elasticated band at the back, soft patent, true to size).
  The arch-reveal wording is the house's own: "curvy cutaway designed to reveal the
  arch and visually elongate the leg" / "signature curvy side cut-out". The cutaway
  is the kind: sides cut away to show the arch, pointed toe, enclosed back, internal
  elastic band at the back for fit — the band is internal, never drawn outside.
  85 mm is 35 mm below the floor.
- What changed: Guard note (already in prompt-templates.md, confirmed with four
  retailers): "Natural height 85 mm is below the floor; raise to 120 mm for the
  target, or record natural height." Raised-height variant in theory: keep the Jett
  last (pointed toe, curvy cutaway, enclosed back, internal elastic band) and raise
  the stiletto to 120 mm; the cutaway must not be enlarged to compensate — cutting
  away more so the foot falls out is the kind's failure mode, and a higher heel makes
  it worse, not better. Arch-reveal wording to keep: "sides cut away in a curvy
  cutaway that reveals the arch and visually elongates the leg; arch visible, foot
  held by the enclosed back and the internal elastic band, band never visible outside."
- Product-line theory: No D'Orsay among the five Louboutin models; the Louboutin
  D'Orsay analogue is Iriza (85/100 mm, asymmetric Orsay cut showing the arch, deep
  vamp — Coveti pump guide, two-source). Jett is Khaite's last, not Louboutin's:
  85 mm stiletto, patent calfskin, $980. A D'Orsay on a So Kate last would be an
  Iriza/Jett hybrid, not a So Kate — the cutaway changes the vamp, and the vamp is
  part of the last.
- Verification: Two-source verified for Jett 85 mm and the cutaway wording (FWRD +
  Editorialist + Italist + Bloomingdales.ae — four sources agreeing).

## 38. T-strap template — 80 mm Sally Pump: guard note, strap-centred wording

- Source: `heel-anatomy.md` §18 T-strap + Round-2 detail; `prompt-templates.md` T-strap
  template; sync-110 guard note.
- What was learned: The iconic model is the 1920s Sally Pump: strap from the toe to
  the vamp making a T, closed with tiny sparkly buckles or decorative buttons; the
  vertical strap added support for dancing the Charleston; Met Museum pair c.1925,
  silk, large topstitched flaring tab cut to extend as narrow curved bands down to
  the sole. Modern version in the file: Aachcol round-toe T-strap stiletto Mary Jane
  8 cm / 3.2 in (80 mm). No 120 mm T-strap was found in this round's searches — the
  kind's natural height in the file is 80 mm, 40 mm below the floor. The strap is
  the kind: vertical strip up the centre of the foot joining the ankle strap to the
  front, buckle at the ankle, strap centred, foot centred. Failures: strap off
  centre, strap ending at the toes, buckle missing.
- What changed: Guard note (already in prompt-templates.md, confirmed): "Natural height
  80 mm is below the floor; raise to 120 mm for the target, or record natural height."
  Strap-centred wording to keep/add: "vertical strip up the exact centre of the foot,
  joining the ankle strap to the front vamp in a T, buckle at the ankle, strap centred
  on the foot's midline, foot centred in the shoe; heel 120 mm, never below 12 cm,
  for the target." Raised-height variant in theory: keep the T-strap geometry and raise
  the heel to 120 mm on the same last; do not widen the vertical strap to "support"
  the higher heel — the strap's width is a style fact, not a structural compensation.
  Note the historical anchor (Sally Pump, 1920s, Charleston) so the model does not
  modernise the strap into a generic ankle strap.
- Product-line theory: No T-strap among the five Louboutin models. The T-strap's
  nearest Louboutin relative is the Mary Jane (instep strap) family, not the pump
  family — the T adds a vertical member to the Mary Jane's horizontal strap.
  Authentication does not apply (not a Louboutin model); the tell is the T itself:
  a shoe with only an ankle strap and no vertical member is an ankle-strap heel
  (item 26), not a T-strap.
- Verification: Two-source verified for the Sally Pump history and 80 mm modern
  version (anatomy Round-2 sources). The "no 120 mm T-strap found" claim is a
  negative — flagged as a negative, needs a live-browser listing check before the
  raised variant is ever generated.

## 39. Kind-test order — rank all 18 kinds for theory-test priority after mule and ankle strap, with a reason per kind

- Source: `kind-test-matrix.md` (all 18 untested; priority mule first, ankle strap second);
  items 21–38 above; `learning-queue.md` Q8 (kind tests BLOCKED without user authorisation).
- What was learned / ranking (theory-test priority, after #1 mule and #2 ankle strap):
  3. Slingback — 120 mm is natural (Valentino/Lidia/Private Number), so the test isolates
  the strap, not the height; high information, low height confound.
  4. Open-toe sandal — 120 mm is natural (Femme/Zanotti), isolates straps + full-toe
  visibility; tests the peep-vs-open distinction.
  5. Platform pump — the Very Prive 15/17/20 mm version question is the sharpest
  numeric test in the set; tests whether the model keeps heel 120 mm AND platform
  version-dependent.
  6. Stiletto boot — 120 mm exists (Colette), tests shaft follow + side zip + heel
  under cup, a different failure class (shaft, not vamp).
  7. Wedge — 120 mm exists (Prova/Chocazeppa/Keefa), tests the arch-fill rule; the
  wedge/platform confusion is a known failure class.
  8. D'Orsay — 85 mm natural, raised to 120 mm; tests whether the cutaway survives a
  height raise without the foot falling out.
  9. T-strap — 80 mm natural, raised to 120 mm; tests strap centring at height.
  10. Mary Jane — platform 120 mm exists (Marene); tests round toe + block + platform
  together, and the "never a stiletto Mary Jane" rule.
  11. Block heel — platform 120 mm exists (Fendi/Larroudé); tests the block's wide
  base at height and the platform accounting.
  12. Square toe — 90 mm natural, raised to 120 mm as a platform block; tests the
  no-stiletto rule under a height raise.
  13. Stiletto pump — the target itself; ranked low for kind-testing because it is
  already the most-tested shoe in the project (every image ever made is the target
  or its variant) — a kind test here adds little.
  14. Peep-toe pump — same reasoning as 13: the Youpi-style peep is the target; its
  specific risks (opening ratio, walking slide) are already covered by items 22/108.
  15. Pointed-toe pump — same reasoning: the So Kate point is the target; already
  covered by items 23/41–44.
  16. Cone heel — no 120 mm reference found; a test would test an invented shoe,
  so it ranks below kinds with a real 120 mm anchor.
  17. Spool heel — same as cone, plus the mm hunt is closed; a test would test the
  60% proportion only, which is a drawing check, not a height check.
  18. Kitten heel — last by design: there is no floor-compliant kitten heel, so a
  test can only confirm the guard note ("never the main model"); it teaches the
  least about generation.
- What changed: This ranking replaces the matrix's "then one kind per generation"
  vagueness with an ordered queue. No generation is authorised by this ranking —
  testing remains BLOCKED (learning-queue Q8) until the user authorises it.
- Product-line theory: The ranking is also a product-line ranking: kinds with a real
  120 mm Louboutin or luxury reference (slingback, sandal, platform, boot) rank above
  kinds whose 120 mm form is a raised variant (D'Orsay, T-strap, cone, spool) or a
  definitional impossibility (kitten). The five models anchor the top of the ranking:
  So Kate (stiletto/pointed), Youpi (peep), Very Prive (platform), Lady Z (peep +
  platform + round toe) — a kind test that uses one of the five as its reference
  inherits a verified last; a kind test with no five-model reference inherits an
  invented last.
- Verification: Single-source flagged — this ranking is a judgement synthesis of
  items 21–38, not a sourced fact. Each kind's height claim inside the ranking is
  two-source verified per its own item; the ordering itself is the author's proposal
  for the coordinator to approve, not a verified finding.

## 40. Kind vs floor matrix — for each of the 18 kinds: natural height, floor-compliant as-is or needs a raised variant, and the one wording change that would make it floor-compliant

- Source: `kind-test-matrix.md` + items 21–38 above.
- What was learned / matrix (heel ≥ 120 mm, EU 37/38; "as-is" means a real 120 mm shoe
  of that kind exists; "raised" means the 120 mm form is a theoretical raise with no
  real-shoe anchor found, or a platform-mediated form):

| # | Kind | Natural height | Floor-compliant as-is, or raised variant | One wording change for floor compliance |
|---|------|----------------|------------------------------------------|------------------------------------------|
| 1 | Stiletto pump | 75 mm+, target 120 mm | As-is (So Kate 120) | None — already "120 mm, never below 12 cm, EU 37/38, 5 mm shaft, 5 mm tip, 0 mm platform" |
| 2 | Peep-toe pump | 120 mm (Youpi target) | As-is (Youpi 120) | None — already floor-compliant; add "Youpi-style peep, never 'So Kate peep toe'" |
| 3 | Pointed-toe pump | 120 mm (So Kate) | As-is | None — already floor-compliant; keep "point 15–20 mm beyond toes, tip empty" |
| 4 | Slingback | No height stated; real 70–120 mm | As-is at 120 mm (Valentino VLogo / Private Number / Hot Chick Sling Alta 120) | Add height line: "heel 120 mm, never below 12 cm, EU 37/38" |
| 5 | Mule | No height stated; real 120 mm exists (Multitaski Alta 120) | As-is at 120 mm | Add height line + vamp 60–65% + "no counter, no strap" |
| 6 | Ankle strap | 40–120 mm | As-is at 120 mm (Miradona / Miss Z / Alva 120) | Add "heel 120 mm" + strap 1.5 cm above malleolus, buckle off Achilles, one-finger gap |
| 7 | Mary Jane | 40–65 mm block; platform 8–13 cm | Raised / platform-mediated: as-is only as platform Mary Jane 120 mm (Marene, 120 + 30 mm platform) | Replace "block heel 40 to 65 mm" with "heel 120 mm, platform 30–40 mm, effective pitch 80–90 mm" |
| 8 | Platform pump | 120 mm + 15–20 mm platform | As-is (Very Prive 120) | None — keep version-dependent "15 to 20 mm depending on version, 20 mm New, 15–17 mm original; pitch 100–105 mm" |
| 9 | Wedge | No height stated; real 85–140 mm | As-is at 120 mm (Prova / Chocazeppa / Keefa 120) | Add height line: "heel 120 mm, never below 12 cm; one solid piece, no gap under arch" |
| 10 | Kitten heel | 38–50 mm | Neither — no floor-compliant form; definitional conflict | Do not raise; guard note only: "38–50 mm natural, never the main model" |
| 11 | Block heel | 25–100 mm, sweet spot 60–75 mm | Raised / platform-mediated: as-is only as platform block 120 mm (Fendi After 9 / Larroudé Ari 120) | Replace "25 to 100 mm" with "heel 120 mm, platform 20–40 mm, effective pitch stated" |
| 12 | Cone heel | 50–90 mm | Raised variant, no real 120 mm anchor found | Add "heel 120 mm, raised variant; tip about half to three-fifths of top width, inverted triangle" — no invented mm |
| 13 | Spool heel | 57–110 mm | Raised variant (120 mm is 10 mm above the highest listing) | Add "heel 120 mm, raised variant; waist about 60% of top/base width" — no invented mm |
| 14 | Square toe | 90 mm | Raised / platform-mediated: 120 mm as platform block (Fendi/Pinko pattern) | Add "heel 120 mm; square toe pairs with block/sculptural heel, never a needle stiletto" |
| 15 | Open-toe sandal | No height stated; real 120 mm exists (Femme / Zanotti Chantal 120) | As-is at 120 mm | Add height line: "heel 120 mm, never below 12 cm; toes fully open" |
| 16 | Stiletto boot | 85–120 mm | As-is at 120 mm (Colette 120) | Add "heel 120 mm, use the 120 mm end; side zip; shaft height/circumference in mm" |
| 17 | D'Orsay | 85 mm (Khaite Jett) | Raised variant | Add "heel 120 mm, raised from 85 mm; curvy cutaway reveals the arch, internal elastic band never visible" |
| 18 | T-strap | 80 mm (Sally Pump) | Raised variant, no real 120 mm anchor found | Add "heel 120 mm, raised from 80 mm; vertical strap up the exact centre, buckle at ankle" |

- What changed: This matrix supersedes the sync-110 guard-note list for the four
  no-height kinds (slingback, mule, wedge, open-toe sandal): all four now have a real
  120 mm anchor, so they are "as-is at 120 mm", not "add a height line and hope".
  It also corrects the sync-110 lumping of cone/spool with block: block and Mary Jane
  reach 120 mm via a real platform product; cone and spool reach it only as an
  unanchored raised variant; kitten reaches it never.
- Product-line theory: The matrix is a product-line matrix too — the "as-is" column is
  populated by real models (So Kate, Youpi, Very Prive, Marene, Fendi After 9,
  Colette, Miradona, Miss Z, Chantal, Prova, Chocazeppa), while the "raised" column
  has no five-model anchor. A kind test should start from the "as-is" rows.
- Verification: Two-source verified per kind (see items 21–38). The matrix as a whole
  is a synthesis of those items — flagged as synthesis, not a single sourced fact.

## Product line, five models — consolidated theory (applies to items 21–40)

### Timeline (when each was introduced)

- Pigalle — 2004, Fall/Winter 2004–2005 collection (icon-icon.com + Valois Vintage +
  FirstClasse + ChicPursuit, four sources agreeing; Footwear Magazine: "introduced
  in 2004, reworked in 2026"). Named after the Paris Pigalle district. The house's
  founding pointed pump; the only recurring shoe in the Maison's seasonal collections
  (FirstClasse).
- Very Prive — 2009, first released 2009 (HuggingFace dataset of official Louboutin
  descriptions: "First released in 2009, it has become a cult style"). Auction dating
  corroborates the era: a Very Prive 120 python pair dated c.2008–2012 (AZC Auctions).
  Exact year is single-source flagged (dataset line only); the late-2000s era is
  two-source. One of the oldest Louboutin icons (Anjaliesa size guide).
- So Kate — 2013, as a higher-heeled follow-up to the Kate pump of 2012 (Harper's Bazaar
  + YourNextShoes + Refinery29 + LxryNow, four sources agreeing). Named for Kate Moss.
  Net-a-Porter first invested in So Kate 120 for AW13. One resale listing says
  "introduced in 2012" (TheWayWeWore) — that date belongs to the Kate, not the So Kate;
  the 2013 date is the verified one, and the 2012 claim is recorded as a confusion to
  reject. So Kate was reshaped from the Pigalle silhouette (YourNextShoes/Blac Chyna
  piece + ChicPursuit: altered from Pigalle for Moss's wedding).
- Youpi — introduction date NOT FOUND. No source in this round (or in sync-110) gives
  a launch year for Youpi. What is verified: Youpi 120 is a real peep-toe pump,
  120 mm / 4.75 in heel, patent/jazz calf/suede/strass, red lacquered sole
  (Fashionphile authenticated listings, multiple + ThredUp + PurseForum: "Peep toe
  with So Kate heel 120mm"). Platform status unconfirmed — do not claim one
  (sync-110 item 97, still open). Do not invent a launch year.
- Lady Z — introduction date NOT FOUND. No source in this round gives a launch year.
  What is verified: Lady Z 120, ref 1260062B439, black patent calf, 120 mm stiletto,
  peep toe, plunging vamp, padded insole, discreet platform, $1,345 (Neiman Marcus +
  Editorialist + official Louboutin APAC page, three sources agreeing on spec and
  price; ref number from the official page). Runs half a size small (official page:
  "runs_a_half_size_small"). Do not invent a launch year.

### How last, toe and platform differ (the five-model comparison)

| Model | Introduced | Toe | Vamp | Platform | Heel | Last character |
|-------|-----------|-----|------|----------|------|----------------|
| Pigalle | 2004 | Pointed, shorter toe box, slightly less sharp than So Kate | Higher vamp, less toe cleavage (ApartStyle; but see conflict note below) | None (0 mm) | 85 / 100 / 120 mm | Shorter, more compact toe box; runs small/narrow, size up ½; heel slightly thicker than So Kate at 120 mm |
| So Kate | 2013 | Elongated needle-sharp point, ~1 in extra visual length, straight converging taper | Deep sculpted low-cut vamp, toe cleavage | None (0 mm) | 120 mm only (Kate 85/100 is a different shoe) | Narrow last ~78 mm; longer, sharper, narrower toe box; steepest pitch; thinnest heel; ref 3130694BK01; €745 patent / €695 leather, $945 US |
| Youpi | Date not found | Peep toe (pointed-to-peep; opening interrupts the taper, slightly softer point than closed So Kate) | Low-cut, peep-toe vamp | Unconfirmed — do not claim one | 120 mm / 4.75 in | So-Kate-like heel ("peep toe with So Kate heel 120mm", PurseForum); otherwise the peep-toe counterpart of So Kate |
| Very Prive | 2009 | Peep toe, rounded/pointed peep (shorter toe box in New Very Prive) | Curved décolleté, plunging, toe cleavage, little bow (single-source: Anjaliesa) | Concealed 15/17/20 mm by version (New 19–20, original 15–17); pitch 100–105 mm | 120 mm | Platform last; true to size (New); padded insole; red lining |
| Lady Z | Date not found | Almond/round peep toe (not pointed) | Plunging vamp | Discreet platform (mm not published — do not invent) | 120 mm | Rounder, wider forefoot than So Kate/Youpi; padded insole; runs ½ size small; red up the heel back (genuine for Lady Z only) |

- Conflict note (recorded, not resolved): ApartStyle says Pigalle has a higher vamp
  showing less toe cleavage and Kate a lower-cut vamp; ChicPursuit says the same
  (Pigalle shorter toe box, So Kate longer). But the Instagram comparison summarised
  in the Pigalle-vs-So-Kate search (Red Sole Gazette) says the opposite — Pigalle
  more pointed with a more revealing décolleté, So Kate less revealing. HighHeelsDaily
  resolves the practical point: both show pretty much the same amount of toe cleavage
  because So Kate's longer vamp is offset by its pointier toe. Keep the template
  wording on cleavage ("deep sculpted low-cut vamp, showing toe cleavage") and do not
  adjudicate the Pigalle/So Kate vamp-depth dispute in a prompt; it is a single-source
  social post against three written guides.
- Last/heel shape per brand (beyond Louboutin, from items 21–40): Valentino VLogo
  slingback — pointed toe, 120 mm stiletto + 20 mm platform; Jimmy Choo Marene —
  round toe, architectural block heel, 120 + 30 mm platform; Fendi After 9 — square/
  round toe, wide block heel, 120 + 19 mm platform; Schutz wedge/sandal lasts —
  pointed open toe, 100–120 mm wedge; Le Silla Colette boot — pointed toe, 120 mm
  stiletto, lace-up + side zip. No brand other than Louboutin publishes a last width
  in the sources found — do not invent last widths for non-Louboutin brands.

### Authentication tells that distinguish each model

General tells (all five; LuxeDetect + Avantelle + Vereev, three sources agreeing):
red sole is Pantone 18-1663 TPX, thick glossy lacquer, applied in three layers
(primer/pigment/protective lacquer); genuine wear rubs to tan leather, fakes chip
in flakes; insole is supple nude/beige leather with a clean gold-foil script
"Christian Louboutin Paris", serif font, even spacing; outsole stamp is a broad
rounded groove ~3× wider than a fake hairline at equal loop height (3× ratio
single-source, LegitGrails photographed guide), contents script + MADE IN ITALY +
EU size in fractions — half-size is a FORMAT tell (38½ genuine, decimal 38.5 fake),
"Made in Italy" is a SPACING tell (clear spaces genuine, "MADEINITALY" fake);
no plastic authenticity card exists for genuine pairs (hard fail if present);
no serial/date system exists; boutiques issue no authenticity certificates;
box label must match model + heel height + size; weight is noticeably heavier than
a fake; stitching tight and even, no glue marks; no single tell decides — superfakes
pass individual checks. Model-first rule (LuxeDetect + Vereev): name the exact model
and height before checking anything, and compare toe/vamp/heel against a same-model
reference.

Per-model tells:

- So Kate: elongated needle point + deep low-cut vamp + no platform + no bow +
  120 mm only. A "So Kate" with a platform, a bow, a round toe, or an 85/100 mm heel
  is not a So Kate (the 85/100 mm shoe is Kate). Ref 3130694BK01.
- Pigalle: shorter toe box + higher vamp + 85/100/120 mm range. A Pigalle at 120 mm
  exists but is rarer now; Pigalle Follies has a thinner stiletto than the original
  Pigalle. La Pigalle (current) is listed at 100 mm with a padded sole and
  double-thickness insole with red lining (Coveti).
- Youpi: peep toe + 120 mm + no platform claimed. A "Youpi" with a platform is a
  Very Prive / Lady Z confusion; a "Youpi" with a closed toe is a So Kate confusion.
  Fashionphile's authenticated Youpi listings give heel 4.75 in (one listing gives
  4.25 in for a 35.5 — a measurement inconsistency in the resale data, flagged;
  do not cite the 4.25 in figure as a spec).
- Very Prive: peep toe + concealed platform + 120 mm + little bow (single-source)
  + curved décolleté house wording. The platform is the tell: no platform, or a
  platform running to the heel (wedge), is not a Very Prive. New Very Prive has a
  shorter toe box than the original.
- Lady Z: almond/round peep toe + plunging vamp + discreet platform + 120 mm +
  red up the heel back. The red heel back is genuine for Lady Z and is the documented
  confusion source for the target shoe: it must never leak into a So Kate / Youpi
  prompt, where the heel is black on all four sides. Ref 1260062B439, $1,345,
  runs ½ size small.

### Still missing / unverified (product line)

- Youpi launch year: not found in any source this round — do not invent.
- Lady Z launch year: not found — do not invent.
- Lady Z discreet platform in mm: not published — do not invent.
- Very Prive launch year 2009: single-source (dataset line) — era corroborated
  (c.2008–2012 auction dating), exact year flagged.
- Very Prive "little bow": single-source (Anjaliesa size guide) — flagged.
- So Kate "introduced in 2012": one resale listing; rejected — 2012 is the Kate's year.
- Fashionphile Youpi heel 4.25 in on one 35.5 listing vs 4.75 in elsewhere:
  inconsistent resale measurement, flagged — the 120 mm / 4.75 in figure stands.
- Choca Lux 120 mm vs 8.5/9 cm in the same listing: internally inconsistent, flagged.
- Live-browser follow-ups still needed: official Louboutin pages for Youpi and Lady Z
  launch/history (official site lists specs, not launch years, in the pages fetched);
  a second source for the Very Prive 2009 date; a second source for the Lady Z
  platform mm. No live browser was used in this round (subagent limitation);
  search + text fetch only.
- No image was generated in this round. Kind generation tests remain BLOCKED
  (learning-queue Q8) without user authorisation.

## Batch summary

- Items covered: 21–40 (20/20). No image generated.
- Floor audits: items 21, 22, 23, 28 pass as written; items 24, 25, 26, 29, 35 need an
  added height line (all four have a real 120 mm anchor, so "as-is at 120 mm");
  items 27, 31, 34 need a platform-mediated 120 mm wording; items 32, 33, 37, 38 need
  a raised-variant wording; item 30 (kitten) has no floor-compliant form; item 36
  needs the side-zip tightening + "use the 120 mm end".
- Product-line theory added to all 20 items + consolidated five-model section above.
- Two-source verified: items 21–38 (per-item claims), 40 (per-kind claims).
  Single-source flagged: item 39 (ranking is a judgement synthesis); the Very Prive
  2009 year, the Very Prive bow, the Lady Z / Youpi launch years (not found),
  the "no 120 mm cone / T-strap / kitten" negatives, the 70–120 mm slingback and
  85–140 mm wedge ranges as syntheses, and the Choca Lux / Fashionphile Youpi
  measurement inconsistencies.
- Files NOT edited: `learning-log.md`, `heel-anatomy.md`, `prompt-templates.md`,
  `learning-queue.md`, `kind-test-matrix.md`, `SKILL.md` — coordinator merges.
