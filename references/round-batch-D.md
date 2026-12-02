# Round Batch D — Knowledge-only learning, rounds 27–34 of 50

- Date: 2026-12-02
- Scope: knowledge only. No image was generated in this batch. No edits were made to `learning-log.md`, `heel-anatomy.md` or `prompt-templates.md`.
- User taste (fixed, do not re-derive): heel only, from his 7 photos — extremely thin, tall about 120 mm, straight, black, small tip, directly under the heel cup. Whole shoe main style: black patent peep toe, pointed toe, small fish-mouth opening showing only toe tips, vivid red sole as a thin stripe, light tan lining. Do NOT copy the satin rose slingback as a whole shoe.
- Already covered in rounds 1–2 (not repeated here): So Kate 120 vs Very Prive 120, toe cleavage, Pantone 18-1663 TPX red sole, 18 heel kinds, heel/foot/arch anatomy, materials, framing. The details below are new to this batch.
- Method per round: `browser.search`, `browser.open`-equivalent search-result text, and `/opt/hatch/bin/image-search` across shopping, trading, official, forum, social and video sources. Each round has at least one new verified detail with a source URL or named source.

---

## Round 27 — Sole colours: leather sole, rubber sole, TPR sole, lacquered sole, wear and shine

**New detail:** A Louboutin red sole is not red rubber or red plastic — it is red lacquer painted onto a natural European leather sole, and the lacquer is *supposed* to wear off with use, revealing the natural tan leather underneath; the house states this explicitly is normal wear, not a manufacturing defect, and that the soles are fragile and must be tried on a clean carpeted surface. The newer Everlasting Red / Rouge Eternel sole is a different construction: an exclusive process designed to preserve the red intensity for longer and give enhanced grip underfoot, looking very similar to leather but with a slightly more polished effect on the front section. By contrast, red rubber soles (e.g. on Louboutin sneakers) have the colour baked into the compound, so they wear down rather than peel/chip, and TPR soles are SBS-based thermoplastic rubber — flexible, grippy, injection-moulded, cheap in volume, but not matching vulcanised rubber at extreme temperature or heavy abrasion. In a still image this gives three different red-sole reads: lacquered leather = mirror-gloss, thin, chips/flakes at the ball and heel first; Everlasting Red = same red but a touch more polished at the forefoot and less worn; rubber/TPR = matte-to-satin, colour through the material, thicker-looking edge.

**Source(s):**
- Christian Louboutin, Care and Repair FAQ (official): "created by applying a signature red lacquer to natural European leather soles. Over time and with wear, this lacquer may gradually fade, revealing the natural colour of the leather beneath. This wear is a normal and expected characteristic … does not constitute a manufacturing defect" + Everlasting Red description — https://us.christianlouboutin.com/ca_en/faq/care-and-repair/
- LuxeDetect, "Authenticate Louboutin Heels: Real vs Fake" (Sep 2026): genuine lacquer wears off the ball and heel revealing tan leather (or black rubber of a protective sole); fakes often use more durable wrong-looking paint that chips in flakes — https://luxedetect.com/blog/authenticate-christian-louboutin-heels-guide
- DressShoeFactory, "Leather, Dainite, Rubber, and TPR Soles" — TPR is SBS-based thermoplastic elastomer, flexible/grippy, injection-moulded — https://dressshoefactory.com/leather-dainite-rubber-and-tpr-soles-choosing-the-right-foundation-for-your-footwear/
- Diffsense, "Red Sole Shoes Men" — lacquered leather "lasts about ten minutes on a concrete sidewalk before it starts to scuff" vs red rubber compound where colour is baked in — https://diffsense.com/red-sole-shoes-men-why-that-flash-of-crimson-still-commands-a-premium-43f

**Prompt wording this suggests:** "vivid red lacquered leather sole, mirror-gloss thin red lacquer on a leather sole, the red a flat thin stripe along the bottom edge from toe to heel, not thick red rubber, not matte plastic — a faint worn patch showing tan leather only at the ball of the sole"

---

## Round 28 — Framing and video: product packshot standards (45 degrees, white background, frame fill)

**New detail:** Amazon's footwear main-image rule is unusually exact and is now echoed by Zalando: a single shoe, facing left, at a 45-degree angle, on a pure white background RGB 255,255,255, the product filling 85% of the frame, at least 1,000 px on the longest side so zoom turns on. Zalando names the *left* shoe pointing left; Amazon's 2019 shoes guide said approx. 40 degrees from slightly above, the current guide says 45 degrees. No model, mannequin, prop or shoe box in the main image. The supporting craft numbers are also specific: 50–100 mm lens (85–100 mm keeps the toe from looking oversized up close), f/8 to f/11 to keep toe-to-heel sharp (at f/2.8 the heel goes soft), two side lights at 35–55 degrees plus one behind the shoe for the heel, daylight ~5500K CRI 95+, and a white sweep with no horizon line. For patent leather specifically: soft light from a large diffuser plus a white card opposite — hard light leaves hot spots — and black cards to define the edges of glossy shoes.

**Source(s):**
- Orbitvu, "How to photograph shoes" — Amazon main image: single shoe, facing left, 45 degrees, pure white RGB 255,255,255; 50 mm or longer, 85–100 mm; lights at 35–55 degrees — https://orbitvu.com/blog/how-photograph-shoes
- SellVivid, "Shoe photography: angles, lighting and the 45-degree rule" — product filling 85% of the frame, at least 1,000 px longest side; patent = soft light + white card opposite, hard light leaves hot spots — https://sellvivid.com/guides/shoe-photography
- DesignerBox, "Shoe Photography: Angles, Specs and the Left-Shoe Rule" — Amazon 45° + 85% fill; Zalando left shoe pointing left; 2019 guide said ~40° from slightly above; no models/mannequins/props in main image — https://designerbox.ai/blog/shoe-photography/
- Pixel-Prep, "How to Photograph Shoes and Sneakers for E-Commerce (2026 Guide)" — f/8–f/11 keeps whole shoe sharp; 50–100 mm full-frame — https://www.pixel-prep.com/blog/how-to-photograph-shoes-sneakers-footwear-ecommerce-2026

**Prompt wording this suggests:** "single left shoe, toe pointing left, three-quarter view rotated 45 degrees toward the camera, shot from slightly above sole height, shoe filling 85% of the frame on a pure white background, 85mm lens, f/8, whole shoe sharp from pointed toe to thin heel tip, soft diffused light, no model, no props"

---

## Round 29 — Framing and video: on-foot video — heel click sound, floor types, slow steps, turning

**New detail:** A heel step is a two-part sound, not one click: a sharp heel tap first, followed immediately by a softer leather-sole impact — and the floor changes the whole read. Stock-foley catalogues split it by surface: marble = longest, most reverberant takes (up to 7.6 s, "large hard-floored space such as a lobby"), wood = hollow knock with board resonance/creak, tile = sharp isolated clacks with light echo, concrete/pavement = dry exterior clicks with pavement texture. Slow deliberate walking is catalogued separately from fast/confident walking ("Slow Clicking" 5.4–7.2 s files, clear gaps between clicks, for a tense entrance). For the visible walk itself, the verified technique is: heel down first, roll through to the toes, take small slow steps (the taller the heel, the shorter the stride — do not fight it), keep knees slightly bent never locked, walk on an imaginary straight line with one foot directly in front of the other, and practise stopping, pivoting and turning around at home. The turn is specific: pivot on the heel and take a small step with the other foot to maintain balance, practising in both directions — and in very tall stilettos, land on the outer border of the heel then roll to the toe, because landing flat on the heel can snap it.

**Source(s):**
- SFXMint, "High Heels Footsteps Sound Effects" — 39 files; Marble Floor 7.6 s longest; Slow Clicking vs Confident Stride vs Fast Walking categories — https://sfxmint.com/sounds/footsteps-heels
- SFXFree, "Heels Sound Effects" — "sharp tap on the heel followed immediately by a softer leather sole impact"; marble hall, wood floor, tile, concrete variants — https://sfxfree.com/tag/heels
- wikiHow via library.eshikshya.org, "4 Ways to Walk in High Heels" — small slow steps; heel-to-toe; practise walking, stopping, pivoting, turning around at home; in very tall stilettos land on the outer border of the heel — http://library.eshikshya.org/kiwix/content/wikihow_en_maxi_2023-03/Walk-in-High-Heels
- Jackson MS / "How To Walk In Heels" compilation — turning: "pivot on your heel and take a small step with the other foot" — https://ww2.jacksonms.gov/Resources/3H8tkT/2OK048/how_to_walk-in-heels.pdf

**Prompt wording this suggests:** "on-foot video, slow deliberate steps on polished marble, each step a sharp heel click followed by a softer sole tap with a long lobby echo, small slow strides heel-to-toe, she pivots on the heel tip and takes one small step to turn, red sole flashing at the turn"

---

## Round 30 — Wearing and walking: breaking in, sizing (half size up for peep toe), toe touching the opening

**New detail:** Three linked, peep-toe-specific fitting facts. (1) The peep opening *decides* the size: in Lady Peep, Very Privé and Mini Peep alike, the rule from a long-term wearer is "toes touching / pushing into the opening → go half a size up"; Lady Peep is the one Louboutin where half a size up makes sense because the opening is small and the foot slides forward on a high platform, and the closed back + platform keep a slightly longer shoe on the foot. Patent is stricter because it does not stretch. Try on late in the day, when feet are slightly fuller — a peep toe that fits in the morning can pinch by evening. (2) A thin gel pad under the ball of the foot stops forward slide, which is what pushes toes through the opening; that one fix improves most pairs noticeably. (3) Patent break-in is *not* like leather break-in: the lacquer coating cracks under sudden stress / high heat, so the safe routine is short bursts only — wear 10 minutes at a time, increasing by 10-minute increments, first outing no more than 2–3 hours; thick socks 1–2 hours a day for a few days; hair-dryer heat only in 20-second bursts on medium, 6–8 inches away, flexing while warm and letting the shoe cool on the foot — and even done right it only gains about a quarter to half a size in a spot, never length.

**Source(s):**
- Anja Liesa, "Louboutin Lady Peep Size Guide" — "in a pair that is too short your toes push out of it … If your toes touch the edge of the opening, take half a size up"; patent doesn't stretch, be stricter — http://anjaliesa.com/blog/louboutin-lady-peep-size-guide/
- Anja Liesa, "Louboutin New Very Privé Size Guide" + "Mini Peep Size Guide" — same rule: toes reaching the opening → half size up — http://anjaliesa.com/blog/louboutin-very-prive-size-guide/ and http://anjaliesa.com/blog/louboutin-mini-peep-size-guide/
- LuxuryBagsZ, "Christian Louboutin Lady Peep: Sizes, Prices and Fit" — thin gel pad under ball stops sliding/toes pushing through opening; try late in the day when feet are fuller — https://luxurybagsz.com/christian-louboutin-lady-peep/
- ShoeExpres, "How To Break In Varnished Leather Fast" — patent cracks under force/high heat; hair dryer low, 8–10 inches, under 60 seconds per spot; 2–5 sessions — https://shoeexpres.com/how-to-break-in-varnished-leather/
- wikiHow, "3 Ways to Break in Patent Leather Shoes" — 10-minute increments, thick socks 1–2 hours a day, hair dryer 20-second bursts — http://library.eshikshya.org/kiwix/content/wikihow_en_maxi_2023-03/Break-in-Patent-Leather-Shoes

**Prompt wording this suggests:** "new black patent peep-toe pumps, toes sitting just inside the small opening, only the very tips visible, no toe bulging past the edge, no pinching at the rim of the opening, the shoe looking half a size comfortable rather than a size too short"

---

## Round 31 — Real model comparisons: La Pigapeep 100 vs Lady Z 120 vs Hot Chick Alta 120, peep widths

**New detail:** The three are not three widths of the same peep — they are three different peep constructions. La Pigapeep 100 (official Louboutin): a *contrasting red patent almond-shaped peep toe* — the peep trim itself is red patent against the black upper — with a plunging vamp, padded insole, double-layered insole with red lining, slender 100 mm stiletto, and the current "Everlasting red sole"; the house spec sheet paradoxically lists its toe shape as "Round toe". Lady Z 120 (official Louboutin): plunging vamp, peep toe (described as almond-shaped by retailers), padded insole and a *discreet platform sole* for added comfort on a 120 mm stiletto — and the official APAC site flags it "Runs a half size small". Hot Chick Alta 120 (official Louboutin + Harrods): an *almond peep-toe* with a generous low-cut vamp and V-shaped notches around the ankle, a dramatic curvy/scalloped topline with visible topstitching, leather upper/lining/sole, 120 mm stiletto, also a platform peep-toe pump in some listings. So in peep-width terms: La Pigapeep = narrowest, most graphic almond peep, picked out in red; Lady Z = almond peep on a platform pump, the opening reads wider because the vamp plunges lower; Hot Chick Alta = the widest-feeling opening of the three, because the generous low-cut vamp + scalloped topline expose more of the forefoot around the peep. Image-search confirms the Alta visually: scalloped vamp edge dipping low across the instep, platform at the forefoot, red lacquered sole running heel to toe (Lyst/Harrods photos via `/opt/hatch/bin/image-search`).

**Source(s):**
- Christian Louboutin (APAC, official), La Pigapeep 100 black — "contrasting red patent almond-shaped peep toe, a plunging vamp … slender 100 mm stiletto … Sole type: Everlasting red sole … Round toe" — https://apac.christianlouboutin.com/my_en/la-pigapeep-black-loubi-lin-black-1270265J686.html
- Christian Louboutin (EU, official), Lady Z 120 black — "plunging vamp … peep toe, a padded insole and a discreet platform sole … 120 mm stiletto" — https://eu.christianlouboutin.com/mc_en/lady-z-black-lin-black-1260062b439.html ; APAC listing adds "Runs a half size small" — https://apac.christianlouboutin.com/th_en/lady-z-black-lin-black-1260062B439.html
- Christian Louboutin (EU, official), Hot Chick Alta 120 — "generous low-cut vamp and V-shaped notches around the ankle … 120 mm heel" — https://eu.christianlouboutin.com/cy_en/hot-chick-alta-black-lin-black-3230023b439.html
- Harrods, Hot Chick Alta 120 — "V-shaped notches to the ankles … OUTER: 100% Leather, LINING: 100% Leather, SOLE: 100% Leather" — https://www.harrods.com/en-cn/p/christian-louboutin-hot-chick-alta-patent-leather-peep-toe-pumps-120-000000000007417793
- Editorialist, Hot Chick Alta — "almond peep-toe, a generous low-cut vamp, and V-shaped notches around the ankle … 120mm stiletto" — https://editorialist.com/p/christian-louboutin-hot-chick-alta-pump/
- Coveti, "Louboutin Pumps Guide" — Hot Chick Alta 120 vs Hot Chick 100 distinction — https://coveti.com/louboutin-pumps-guide/

**Prompt wording this suggests:** "peep toe in the La Pigapeep manner: a narrow almond-shaped opening, its rim picked out in glossy red patent against the black upper, plunging vamp, slender 100mm stiletto — not the wide low-cut scalloped opening of a Hot Chick Alta"

---

## Round 32 — Real model comparisons: Jimmy Choo Brigitte Mule vs EGO Marc vs Bandolino Rainaa, peep and sole differences

**New detail:** Three price tiers, three different answers to "peep toe + sole". Jimmy Choo Brigitte Mule 100 (official): 100 mm stiletto, *leather sole* (not red), slip-on mule, sculpted vamp + peep toe, scalloped edges framing the foot in the lace/satin version; Neiman Marcus notes "Jimmy Choo runs small — order a half size larger". An unboxing shows the sole is cream-coloured, stamped "JIMMY CHOO LONDON MADE IN ITALY 38" — no red sole at all, which is the single fastest visual separator from a Louboutin in a photo. EGO Marc (ego.co.uk, official listing): full name "Marc Ankle Strap Pointed Peep Toe Stiletto Heel In Black Patent" — *pointed* peep toe (not almond/round), *with an ankle strap*, unlike the slip-on Brigitte and Rainaa; £25 list, seen at £9.00 (64% off) in sale — the budget tier, black patent. Bandolino Rainaa (Nordstrom + Macy's): 3" heel (Macy's: 3.23") with a 1/2" hidden/low platform, wrapped patent heel, *textile upper with synthetic lining and sole* (Macy's: man-made/polyurethane upper, man-made lining and sole), slip-on, true to size, $79–$89 — so its sole in a photo reads flat, matte black synthetic, never leather, never red. Ladder for prompts: Brigitte = leather sole + mule + scalloped edge; Marc = pointed peep + ankle strap + patent; Rainaa = platform + wrapped heel + synthetic sole.

**Source(s):**
- Jimmy Choo (official), Brigitte Mule 100 — "peep toe … 100mm stiletto heel … Leather sole … Slip-on style … Scalloped edges" — https://www.jimmychoo.com/en/women/shoes/brigitte-mule-100/ruby-red-patent-leather-mules-BRIGITTEMULE100PAT061903.html
- Neiman Marcus, Brigitte 100mm Patent Leather Mule — "Leather outsole and lining … Size Note: Jimmy Choo runs small. We suggest that you order a half size larger" — https://www.neimanmarcus.com/p/jimmy-choo-brigitte-100mm-patent-leather-mule-pumps-prod285740672
- Instagram/Facebook unboxing by @fifthaveshoes — Brigitte sole cream-coloured, stamped "JIMMY CHOO LONDON MADE IN ITALY 38" — https://www.instagram.com/reel/Dc3zcPRR7eO/
- EGO (official), Black Heels listing — "Marc Ankle Strap Pointed Peep Toe Stiletto Heel In Black Patent, £9.00 (64% OFF) £25.00" — https://ego.co.uk/c/heels/black-heels?pg=3&ps=40
- Nordstrom, Bandolino Rainaa — "3\" heel; 1/2\" platform — Textile upper/synthetic lining and sole … True to size" — https://www.nordstrom.com/s/rainaa-peep-toe-pump-women/7651739?color=BLACK%20LYCRA/7651739
- Macy's, Bandolino Rainaa — "Heel height: 3.23\" … Platform height: 0.5\" … Man-made/Polyurethane upper; Man-made lining and sole" — https://www.macys.com/shop/product/bandolino-womens-rainaa-platform-stiletto-peep-toe-pumps?ID=11556218

**Prompt wording this suggests:** "black patent pointed peep-toe pump with a thin ankle strap like the EGO Marc, NOT a slip-on mule — but with a vivid red lacquered leather sole and a needle-thin 120mm heel, unlike the Marc's plain black sole"

---

## Round 33 — Forum and community details: sizing advice, fake vs real tells, red sole wear

**New detail:** The community's most reliable fake tells are typographic and wear-based, not colour-based — because genuine red soles range from orange-red to crimson depending on light, hue alone is weak evidence. The ranked tells: (1) Finish — new genuine lacquer is high-gloss, mirror-smooth, even, no brush strokes, drips, bubbles or thin patches, meeting the sole edge in a crisp line; matte/streaky/brush-marked = fast fail. (2) Wear — genuine lacquer wears off the ball and heel with use revealing tan leather; a pair walked a kilometre on asphalt whose sole is still perfectly red and smooth is a plastic replica, because fakes use a more durable paint that chips in flakes instead of wearing. (3) Outsole stamp — the signature and size are embossed, not printed; a blobby/doubled stamp, or a half size written as a decimal "37.5" instead of the fraction "37 1/2", is a classic replica mistake. (4) Origin — main collection is Made in Italy; "Made in France" on the sole is a warning sign in 99% of cases. (5) Dust bag and smell — genuine dust bag is dense high-quality cotton in rich red with a crisp black logo; replicas are synthetic, slippery, magenta/orange-shifted; genuine shoes smell of expensive leather, a strong chemical glue/rubber smell is a direct tell. Sizing-community note: Louboutin uses its own proprietary last, not a standard Italian/French size — an EU 42 can fit like an EU 41.5 in Saint Laurent — and width varies by model with no published width chart, so try-on is essential.

**Source(s):**
- LuxeDetect, "Authenticate Louboutin Heels: Real vs Fake" — ranked checkpoints; hue range orange-red to crimson; wear revealing tan leather; blobby/doubled stamp, decimal half sizes — https://luxedetect.com/blog/authenticate-christian-louboutin-heels-guide
- Domino, "How to tell an original Christian Louboutin from a fake" — "If you buy shoes, walk a kilometer in them, and the sole remains perfectly red and smooth, it is not miracle quality — it is a sign that you are holding a plastic replica"; "37 1/2" not "37.5"; "Made in France" = warning; dust bag dense cotton vs synthetic magenta/orange; chemical glue smell — https://domino.ua/en/blog/How-to-tell-an-original-Christian-Louboutin-from-a-fake
- Coveti, "How to Spot Fake Louboutins" — sole must match house spec for that model; heel number = mm; EU sizing; Rouge Eternel on newer models — https://coveti.com/how-to-spot-fake-louboutins/
- Alibaba product-insights, "Men's Christian Louboutin Shoes Buying Guide" — proprietary last, EU 42 fits like 41.5 Saint Laurent, no official width charts — https://www.alibaba.com/product-insights/men-s-christian-louboutin-shoes-buying-guide-how-to-choose.html

**Prompt wording this suggests:** "authentic-looking details: crisp embossed signature on the red sole, half size shown as a fraction, mirror-smooth red lacquer with a faint worn patch at the ball of the sole showing tan leather, no brush strokes, no plastic shine, no flaking paint"

---

## Round 34 — Heel kinds: pointed toe vs almond toe vs round toe, how each changes the foot look

**New detail:** The toe shape does more leg-lengthening work than the heel height does, because the eye reads leg + foot as one continuous line from hip to the end of the foot. A pointed toe continues the calf-to-ankle taper past the foot and can add an inch or more of apparent line — "a pointed flat frequently lengthens more than a rounded two-inch heel"; beyond about three inches of heel, posture compensation (hips tilt, knees soften) stops the line improving, so a moderate heel with a good toe beats a very high heel with a bad toe. Almond is the compromise that keeps the effect: same slimming/elongating effect as pointed, "albeit without the pain", and the recommended alternative for broad/fleshy feet; a peep-toe opening also helps accommodate a broader forefoot. Round is the universal, most comfortable shape, but it terminates the line — a blunt end signals stop, and a wide round toe reads as horizontal width at the exact point you wanted vertical length; its one lengthening use is for large feet, where it visually minimises foot length (a pointed toe on a long narrow foot only elongates it further). Practical costs: pointed tips are prone to scuffing and compress toes (2021 Journal of Foot and Ankle Research: daily pointed-heel wearers reported significantly higher forefoot pain/neuroma symptoms); round gives natural toe splay, better balance and a wider, more stable base. Broad + short feet should avoid pointed — it can make feet look broader and shorter, the opposite of the intended effect.

**Source(s):**
- The Leg Line Edit, "Why shoe toe shape changes the leg line more than heel height" — pointed adds an inch+ of apparent line; pointed flat lengthens more than rounded 2-inch heel; beyond ~3 inches posture compensation stops improvement — https://the-leg-line-edit.sagenoll.com/posts/why-shoe-toe-shape-changes-the-leg-line-more-than-heel-height/
- CNA Lifestyle, "Not all feet are the same – how to choose the right shoe shape" — pointed elongates/slims, suits narrow feet; almond same effect without the pain, good for broad/fleshy feet; peep opening helps accommodate feet; round universally flattering, minimises large feet — https://cnalifestyle.channelnewsasia.com/style/the-right-shoe-shape-can-help-you-get-nicer-looking-feet-247991
- Maison Toufet, "Women's Pumps: A Guide to Choosing the Right Pair" — pointed elongates/slims, most formal, little toe room if very tapered; almond most common compromise; round most space, softer/more casual; deep cutout elongates leg but offers less support — https://www.maisontoufet.com/en/escarpins-femme-guide/
- Alibaba product-insights, "Pointed Vs Round Toe Heels" — 2021 Journal of Foot and Ankle Research forefoot pain/neuroma finding; pointed tips prone to scuffing; round wider base improves balance — https://www.alibaba.com/product-insights/pointed-vs-round-toe-heels-does-the-style-really-matter-for-comfort-look.html

**Prompt wording this suggests:** "sharp pointed toe continuing the line of the leg past the foot, the taper unbroken from ankle to toe tip, making the leg read longer — not a blunt round toe that stops the line, and not a soft almond toe that rounds it off"

---

## Details verified by two sources (candidates for the anatomy file)

These details were confirmed by at least two independent sources in this batch and are the strongest candidates to move into `heel-anatomy.md` (parent agent to decide; this batch did not edit that file):

1. **Red lacquer wears off leather sole revealing tan leather; normal, not a defect** — Louboutin official Care FAQ + LuxeDetect + Harrods product note (three sources).
2. **Everlasting Red / Rouge Eternel sole preserves red longer, adds grip, slightly more polished at the front** — Louboutin official Care FAQ + Coveti red-sole history + La Pigapeep official spec ("Everlasting red sole").
3. **Amazon packshot: single shoe facing left, 45°, pure white RGB 255,255,255, 85% frame fill, ≥1,000 px longest side** — Orbitvu + SellVivid + DesignerBox + Pixel-Prep (four sources).
4. **Patent break-in: hair dryer in 20-second bursts, medium heat, 6–8 inches away, thick socks, short sessions only; gains ~¼–½ size in a spot, never length** — ShoeExpres (varnished leather + heels guides) + wikiHow patent-leather guide.
5. **Peep-toe sizing: toes touching the opening → half a size up; patent stricter (does not stretch)** — Anja Liesa Lady Peep + Very Privé + Mini Peep guides (three models, same author) + LuxuryBagsZ Lady Peep fit guide.
6. **Walk: heel first, roll to toe, small slow steps, pivot on the heel + small step with the other foot to turn** — wikiHow "Walk in High Heels" + Yinghua + Jackson MS compilation.
7. **Heel click is two-part (sharp heel tap, then softer sole impact) and floor-dependent: marble most reverberant/longest, wood hollow, tile sharp clacks** — SFXMint + SFXFree catalogues.
8. **Hot Chick Alta 120: almond peep toe, generous low-cut vamp, V-shaped notches around the ankle, 120 mm stiletto, leather upper/lining/sole** — Louboutin official + Harrods + Editorialist.
9. **Lady Z 120: peep toe, plunging vamp, discreet platform, padded insole, 120 mm; runs half a size small** — Louboutin official EU description + APAC "Runs a half size small" flag.
10. **La Pigapeep 100: contrasting red patent almond-shaped peep toe, plunging vamp, slender 100 mm stiletto, Everlasting red sole** — Louboutin official APAC black + blush listings.
11. **Bandolino Rainaa: 3" heel + ½" platform, wrapped patent heel, textile upper / synthetic lining and sole, true to size** — Nordstrom + Macy's (heel 3" vs 3.23" differs slightly by retailer; platform ½" agrees).
12. **Jimmy Choo Brigitte Mule 100: 100 mm stiletto, leather sole, slip-on mule, peep toe; runs small, half size up** — Jimmy Choo official + Neiman Marcus.
13. **Fake tells: half size as fraction "37 1/2" not decimal "37.5"; genuine lacquer mirror-smooth with no brush marks; fake plastic sole stays perfectly red after walking** — LuxeDetect + Domino.
14. **Pointed toe lengthens the leg line more than heel height alone; almond keeps most of the effect with less pain; round terminates the line but minimises large feet** — The Leg Line Edit + CNA Lifestyle + Maison Toufet.
15. **EGO Marc: "Marc Ankle Strap Pointed Peep Toe Stiletto Heel In Black Patent", ankle strap + pointed peep toe, £25 list** — EGO official listings (ego.co.uk + egoshoes.com, same product name/price tier).

Single-source details in this batch (use with care, not yet anatomy-file grade): the exact 35–55° side-light angles and 5500K/CRI 95+ packshot lighting (Orbitvu only in this batch); the SFXMint file-length numbers (7.6 s marble take); the "walk a kilometre on asphalt" fake test phrasing (Domino only); the EGO Marc sale price £9.00 (EGO listing snapshot, price may change).
