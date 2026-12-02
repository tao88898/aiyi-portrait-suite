# Sync-learn batch 06 — items 51–60 of the 110-item heel list

Date: 2026-12-02. Knowledge only, no image generated.
Target shoe (unchanged): black patent peep-toe stiletto, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
HARD RULE (applies to every item below): heel must be at least 120 mm, never below 12 cm, in every template and checklist. Heel taste from the user's 7 photos: extremely thin, tall, straight, black, small tip, directly under the heel cup.

---

## 51. Upper material wrong — patent vs satin vs suede reflections differ completely

**Sources**
- shoeexpres.com — https://shoeexpres.com/what-fabric-are-high-heels-made-of/ : patent is real leather coated with a glossy plastic lacquer, mirror shine; suede is brushed for a napped finish; satin is a weave with a glossy face.
- freshkit.co.uk — https://www.freshkit.co.uk/slingback-tan-heels-vs-nude-slingbacks-a-complete-guide-to-choosing-the-right-neutral/ : patent has a high-gloss reflective finish from a plastic-based coating; suede absorbs light rather than reflecting it, rich muted colour; satin has a smooth lustrous surface.
- 3dfootwearacademy.com (PBR footwear guide) — https://staging.3dfootwearacademy.com/en/blog/pbr-materials-textures-footwear : roughness values — patent leather 0.05–0.15 (mirror-like reflections, almost no diffusion); polished full-grain leather 0.30–0.45 (tight specular highlight); nubuck/suede 0.75–0.90 (broad soft sheen, no clear highlight). A roughness shift from 0.35 to 0.85 turns the same geometry from polished calf to matte suede.
- kawaiipromptlab.com (material differentiation experiment) — https://kawaiipromptlab.com/en/tips/bunny-girl-outfit-test/ : satin = soft sheen, soft curved highlights, no specular reflection, most gentle sheen; patent leather = strong mirror gloss, sharp highlights, whiter highlights than satin.

**What I learned**
- The three materials are physically different light behaviours, not just different shininess: patent = hard specular mirror (sharp white highlight, near-zero diffusion); satin = soft diffuse sheen (broad, curved, low-contrast highlight, satin-weave floats reflect up to ~70% of light but spread it); suede = almost fully diffuse (no clear highlight at all, reads soft and slightly grey rather than black in photos).
- On black, the material IS the signal: black patent reads formal/evening and sharp; black suede absorbs light and reads richer, softer, more casual; black satin reads festive/party. A generator that gives the upper a soft satin sheen or a matte suede nap has changed the shoe's identity, not just its gloss.
- Satin is a weave, so it also shows fabric drape and weave texture; patent is a hard lacquer shell on leather, so its surface is perfectly smooth and shows distorted mirror reflections of the room/light source.

**What should change in the prompt / anatomy**
- Anatomy "Materials" section: add the roughness ladder (patent 0.05–0.15 mirror, satin soft diffuse sheen with curved highlights, suede 0.75–0.90 no highlight) so the distinction is measurable, not just "shiny".
- Prompt: keep "glossy black patent leather" but add the negative explicitly: "mirror gloss with sharp hard white specular highlight, not a soft satin sheen and not a matte suede nap; smooth hard lacquer surface, no fabric weave texture".
- Checklist: add a material check — upper must show a hard white specular highlight; if the highlight is soft/broad or absent, the material is wrong (satin/suede), not just "less shiny".

**Verification status: two-source verified** (shoeexpres + freshkit on the material descriptions; 3dfootwearacademy + kawaiipromptlab on the reflection physics).

---

## 52. Upper creasing wrong — patent cracks at flex points, not uniform wrinkles

**Sources**
- tlsanmartin.com (TL San Martín tannery guide) — https://tlsanmartin.com/en/guides/patent-leather-for-shoes/ : patent is tanned leather coated with a high-gloss polyurethane film, usually 0.10–0.25 mm thick. Cracking (trade term "crazing") is fatigue of the film: the PU splits along the creases walking creates, usually across the toe. Flex test ISO 5402-1: 50,000 dry cycles without visible cracking. Conditioning only delays cracking; it does not prevent it.
- shoeexpres.com — https://shoeexpres.com/how-to-break-in-varnished-leather/ : untreated leather creases and moulds gradually; varnished leather holds its shape until the coating is stressed past its limit, then it cracks — usually along the vamp or the fold line. Once cracked there is no repair that restores it fully.
- urbanstylefootwear.com — https://urbanstylefootwear.com/what-is-patent-leather/ : cracking usually starts in the coating; repeated bending at the vamp and toe box is where lines form first.
- shoesneed.com — https://www.shoesneed.com/2026/11/30/black-shoes-womens-low-heels-what-the-camera-sees-that-the-mirror-does/ : patent highlights the toe crease where the foot bends; once that crease goes white it never comes back. Deep black drum-dyed leather creases as soft folds; surface-painted black cracks along the crease and shows a grey line.

**What I learned**
- Patent does NOT wrinkle like cloth or soft leather. It stays smooth and rigid, then fails as fine sharp cracks ("crazing") concentrated at one place: the vamp flex line across the toe box where the foot bends. Everywhere else the surface stays mirror-smooth.
- The crack signature is specific: fine lines, often white/grey-bottomed where the film has split and the paler leather beneath shows through. Faint horizontal creases are normal by ~month 3 of wear (already in the log from rounds 3–50); deep white-bottomed creases mean the coating has cracked.
- A generator that draws uniform wrinkles all over the vamp, or soft cloth-like folds, is drawing a different material (soft leather or fabric). A generator that draws a perfectly smooth vamp on a worn shoe is also wrong in the other direction, but for our target (new product-photo look) the vamp should be smooth with at most one faint flex line at the ball of the foot.

**What should change in the prompt / anatomy**
- Anatomy "Materials" (patent entry): extend from "cracks at flex points" to the mechanism — PU film 0.10–0.25 mm, crazing across the toe-box flex line, white/grey-bottomed fine cracks, rest of vamp stays mirror-smooth; no uniform wrinkles.
- Prompt: add "smooth mirror vamp, no wrinkles; at most one faint flex line across the toe box where the foot bends, never creases all over the vamp".
- Checklist: new check — vamp creasing: reject if the vamp shows uniform wrinkles/folds (wrong material behaviour); accept a smooth vamp or a single faint flex line at the ball.

**Verification status: two-source verified** (tlsanmartin + shoeexpres + urbanstylefootwear all agree on crack-at-flex-point mechanism).

---

## 53. Upper colour wrong — black patent must have a white highlight stripe

**Sources**
- shoesneed.com — https://www.shoesneed.com/2026/11/30/black-shoes-womens-low-heels-what-the-camera-sees-that-the-mirror-does/ : "Patent. Highest contrast. Patent reflects the light source as a hard white shape, which makes the shoe look sharp and expensive in a photo." Direct flash returns a single white streak across the vamp. "Put the foot near a window and let one side of the leather catch the light, so the camera records a highlight along the vamp." Matte black holds a soft gradient instead of a hard highlight.
- picjam.ai (shoe photography guide) — https://www.picjam.ai/blog/how-to-photograph-shoes : patent and glossy finishes need a very large diffused source or a light tent; use white and black cards to shape clean reflections; move the light until hot spots fall off the shoe.
- image-search, query "black patent peep toe stiletto pump red sole side profile": multiple studio product shots describe "sharp reflections on the glossy surfaces", "bright specular highlights along the curved vamp, the back of the heel counter, and the top of the platform", "specular highlights run along the curve of the heel counter and the instep".

**What I learned**
- On black patent, the white highlight is not decoration — it is the only thing that makes the black shape readable. Without a hard white specular stripe the shoe collapses into a flat black silhouette with no modelling, and the camera reads it as matte black or as a black void.
- The highlight's shape is diagnostic: it is a single hard, sharp-edged white streak/stripe following the curve of the vamp and heel counter (the reflection of the light source), not a soft gradient and not scattered sparkle. Matte leather gives a soft gradient; patent gives a hard white shape.
- In photography the highlight is deliberately shaped with white/black cards; in a generated image the equivalent is one clean white stripe along the vamp curve and one along the heel counter, with the rest of the upper staying deep black.

**What should change in the prompt / anatomy**
- Prompt: add "one hard white specular highlight stripe running along the curved vamp and along the heel counter, sharp-edged, the rest of the upper deep black; the highlight is what models the shoe's shape".
- Anatomy "Parts / Upper": add — black patent reads through its highlight: a single hard white stripe along the vamp curve; without it the shoe is an unreadable black blob. Contrast with matte (soft gradient) and suede (no highlight).
- Checklist: new check — white highlight present: reject if the upper is uniformly flat black with no hard white stripe, or if the highlight is soft/diffuse (that is satin, see item 51).

**Verification status: two-source verified** (shoesneed + picjam on the hard-white-highlight behaviour; image-search product descriptions corroborate the stripe along vamp and heel counter).

---

## 54. Upper vs lining contrast missing — light tan lining must show at opening

**Sources**
- Instagram product posts (via browser search): a beige patent slingback listing notes "the interior lining is light tan" against the glossy upper; a nude-beige pointed pump post notes "the interior lining is light tan, and the branding is faintly visible inside the shoe"; a beige patent pump close-up notes "the interior lining visible inside the shoe is a tan leather with stitching along the edge".
- 1stdibs listing, Christian Louboutin Highness 160 — https://www.1stdibs.com/fashion/clothing/shoes/christian-louboutin-highness-160-beige-leather-wood-stacked-platform-pumps-eu38/id-v_30769212/ : "Completed with a nude leather inner lining and the signature red lacquered outsoles."
- image-search, query "black patent peep toe stiletto pump red sole side profile": multiple descriptions — "The interior lining and insole are a light tan or nude leather, visible along the opening"; "The interior lining is a light tan color"; "The interior lining is a smooth light nude or beige color, visible along the throat opening and inside the peep."
- Existing anatomy (already recorded): "Lining and insole: light tan or nude leather, visible along the opening and at the heel."

**What I learned**
- The lining is a deliberate contrast element, not an accident: in real product photos the light tan/nude leather lining is visible at three places — along the throat/topline opening, inside the peep-toe opening, and at the heel. It is the only light-coloured area on an otherwise all-black shoe, so it frames the foot and proves the shoe is open at the top.
- The contrast is strong: deep black patent outside vs pale tan leather inside. If the generator paints the lining black (same as the upper) or white, the opening disappears visually and the foot looks pasted onto a black shape; the shoe loses its depth and the peep opening loses its rim.
- Lining is leather (pigskin/calf in the anatomy notes), so it is matte, not glossy — it must not shine like the patent upper. The insole in some models carries gold script branding, but the lining colour itself is plain light tan.

**What should change in the prompt / anatomy**
- Prompt (already says "light tan leather lining visible at the opening"): strengthen to name the three places — "light tan matte leather lining visible along the topline opening, inside the peep toe opening, and at the heel; strong contrast against the black patent upper; lining is matte, not glossy".
- Checklist: add a lining-contrast check — reject if the lining is black, white, or red, or if no tan is visible at the opening; the opening must read as a pale tan rim against black.

**Verification status: two-source verified** (Instagram product descriptions + 1stdibs listing + image-search descriptions all show light tan/nude lining visible at the opening; consistent with the existing anatomy note).

---

## 55. Vamp coverage proportion not calculated — mule must cover 60–65% of foot length

**Sources**
- solefina.com (mule manufacturing guide) — https://www.solefina.com/info/womens-mule-loafers-fit-and-manufacturing-guide-103721125.html : "Golden Coverage Ratio: The vamp length should cover 60% to 65% of the total foot length from the toe tip to the instep crest. Vamp below 55%: the upper fails to grip the metatarsal cone, causing the foot to slide backward and slip out mid-stride. Vamp above 70%: the upper restricts dorsal flexion, digging painfully into the instep tendon when walking."
- shoesneed.com (kitten heel mules) — https://www.shoesneed.com/2026/11/18/kitten-heels-mules-for-women-the-45mm-rule-for-all-day-wear-2/ : on a 245 mm foot, about 170 mm of upper coverage from heel to vamp front edge is needed; under 150 mm the shoe is for sitting only; the vamp has to cross the widest part of the foot, not the toes; the heel-to-ball distance is roughly 70% of total foot length.
- heelsman.com — https://heelsman.com/heeled-mules/ : the vamp does most of the work keeping a mule on the foot; pay attention to vamp coverage — a deeper upper holds more of the forefoot; if you must curl your toes to keep the shoe attached, the design fails.
- Existing anatomy (round 2): same 60–65% rule already recorded from solefina/mychonly/shoesneed, with contoured heel cup 2.5–3.0 mm and arch biscuit 3.5–4.0 mm.

**What I learned**
- The 60–65% figure is an engineering rule, not a style preference: it is the band in which a backless shoe stays on by construction. Below 55% the foot slides out; above 70% the vamp digs into the instep tendon. For the target shoe (a pump, not a mule) the same proportion is the check that the vamp is long enough to hold the foot — a vamp drawn too short makes the shoe look like it would fall off and makes the foot look unsupported.
- In absolute terms: on a 245 mm foot, ~170 mm of upper coverage from heel to vamp front edge; under 150 mm is sitting-only. The vamp must cross the widest part of the foot (the ball/metatarsal cone), not stop at the toes.
- Note the scope limit: this rule is for backless mules. The user's target is a closed-back peep-toe pump, so the rule applies as a proportion check on vamp length, not as a requirement to draw a mule. Do not let the 60–65% number turn the pump into a mule.

**What should change in the prompt / anatomy**
- Anatomy "Mule" entry already has the numbers; add a cross-reference note under the main target shoe: "vamp length check (from the mule rule): the vamp must cover roughly 60–65% of foot length from toe tip to instep crest and must cross the ball of the foot; a vamp ending at the toes is too short and the shoe will look like it slips off".
- Prompt (mule template only): add "vamp covering 60 to 65 percent of foot length from toe tip to instep crest, crossing the widest part of the foot, about 170 mm of upper coverage on a 245 mm foot".
- Checklist: for any backless/mule generation, check vamp length against the 60–65% band; for the pump target, check the vamp reaches past the ball of the foot.

**Verification status: two-source verified** (solefina + shoesneed agree on 60–65% / ~170 mm on a 245 mm foot; heelsman corroborates the mechanism).

---

## 56. Red sole missing — no red line visible from side

**Sources**
- Alibaba authentication guide — https://www.alibaba.com/product-insights/how-to-choose-authentic-red-bottom-shoes-expert-buying-guide.html : genuine soles are high-gloss, almost wet-looking, with consistent depth; "the red extends only to the bottom surface and the very edge of the sole".
- image-search, query "black patent peep toe stiletto pump red sole side profile": every product description reports the red as visible from the side — "A vivid red outsole is visible as a thin stripe running the full length of the bottom from toe to heel"; "the iconic lacquered red outsole is clearly visible along the underside and up the heel curve".
- image-search, query "Christian Louboutin red sole side view thin red line black heel": "The sole edge where it meets the upper shows a thin line of the red outsole"; "A thin, bright red line traces the edge of the sole".
- Existing anatomy (iterations 2–3): "Red sole in side view: a thin vivid red stripe along the bottom from toe to heel and up the heel curve, not a large red block."

**What I learned**
- In every real side-view photo the red sole IS visible — as a thin stripe along the bottom edge, toe to heel. A side view with no red at all is not a real Louboutin-style shoe; it means the red was omitted, which is exactly the generation failure (seen in iteration 1: "red sole only a tiny red edge at the front, not visible as a stripe").
- The failure mode is predictable: from the side, the red is only a 2–3 mm edge, so a generator that treats "red sole" as a bottom-only feature hides it entirely in side view. The prompt must force the side-visible stripe, not just "red sole".
- The stripe must run the full length: toe → platform/waist → heel curve. A red patch only under the forefoot (also seen in iteration 1) is a partial failure of the same item.

**What should change in the prompt / anatomy**
- Prompt: keep "vivid red outsole from heel to toe" and add the side-view clause already in the master prompt — "visible as a thin red stripe along the bottom edge in side view, running the full length from toe to heel and up the heel curve". Do not let the clause be dropped in shorter prompts.
- Checklist: add an explicit side-view red check — in any side-profile image, a continuous thin red line must be visible along the entire bottom edge; reject if absent or only at the front.

**Verification status: two-source verified** (Alibaba guide + multiple image-search product descriptions).

---

## 57. Red sole colour wrong — pink/orange/matte; must be Pantone 18-1663 TPX glossy bright red

**Sources**
- Alibaba authentication guide — https://www.alibaba.com/product-insights/how-to-choose-authentic-red-bottom-shoes-expert-buying-guide.html : three layers — base primer, Pantone 18-1663TPX "Louboutin Red" pigment, final protective lacquer; "Genuine soles exhibit a high-gloss, almost wet-looking finish with consistent depth and zero orange or pink undertones."
- Coveti — https://coveti.com/louboutin-vs-louis-vuitton-red-bottoms/ : "The shade is Pantone 18-1663 TPX, the reference cited by Wikipedia."
- Marie Claire UK — https://www.marieclaire.co.uk/fashion/christian-louboutin-retrospective : "Each sole is now lacquered in Pantone 18-1663 TPX, also known as Chinese Red."
- coloracci.ai — https://coloracci.ai/blog/louboutin-red-pantone-18-1663-tpx-hex : Pantone 18-1663 TPX, Chinese Red; screen approximations #BE2239 (PerBang) / #BE132D (Chinese Red 18-1663 TCX); TPX is a paper-based reference, not a Solid Coated ink number — the lacquered sole is a glossy lacquer, not a printed colour, so HEX values are approximations only.
- artsilhouette.com — https://artsilhouette.com/articles/red-sole-louboutin.html : "a bright blue-leaning scarlet… applied as a high-gloss lacquer rather than dyed leather, which is why it reflects so hard under street lighting".

**What I learned**
- The correct red is a bright, blue-leaning scarlet — not orange-red, not pink-red, not matte. The two failure directions are diagnostic: orange undertone = wrong pigment; pink undertone = faded/wrong pigment; matte/chalky = cheap enamel paint, a documented fake tell (counterfeits "appear matte or chalky").
- Gloss is part of the colour: the red is a lacquer (primer + pigment + protective lacquer), high-gloss, almost wet-looking, reflecting sharply, not diffusely. A correct hue rendered matte is still wrong.
- The Pantone number is a paper reference (TPX), not a paint formula — so in a prompt the useful specification is the description, not the number alone: "bright blue-leaning scarlet, glossy lacquer, wet-looking shine, zero orange or pink undertones". The HEX approximations (#BE2239 / #BE132D) are screen simulations, not certified matches; do not present them as exact.

**What should change in the prompt / anatomy**
- Prompt: strengthen the existing "Pantone 18-1663 TPX" to "vivid glossy Italian Red lacquer, Pantone 18-1663 TPX, bright blue-leaning scarlet, high-gloss wet-looking finish, no orange undertones, no pink undertones, not matte".
- Anatomy "Materials / Outsole": add — dull, rubbery, orange or pink red is a fake tell; genuine is glossy lacquer, three layers, wet-looking.
- Checklist: red-sole colour check — reject if the red reads pink, orange, or matte/chalky; accept only bright scarlet with a glossy reflection.

**Verification status: two-source verified** (Alibaba + Coveti + Marie Claire all cite Pantone 18-1663 TPX; Alibaba + artsilhouette agree on glossy lacquer with zero orange/pink undertones).

---

## 58. Red sole painted onto whole heel — red only on sole underside and edge

**Sources**
- Alibaba authentication guide — https://www.alibaba.com/product-insights/how-to-choose-authentic-red-bottom-shoes-expert-buying-guide.html : "the red extends only to the bottom surface and the very edge of the sole; it never bleeds onto the side walls or wraps around the heel counter."
- Existing anatomy + learning log (round 2, failure 3): the final image's front heel back edge showed red — the model copied the Lady Z detail where the back of the heel is red, but the user asked for an all-black heel. Fix already recorded: "heel entirely black patent on all four sides, front, back, left and right, no red anywhere on the heel stem".
- image-search, query "Christian Louboutin red sole side view thin red line black heel": one product description reports "a bright red lacquered heel post" on a specific pump — i.e. a red heel back DOES exist on some real models (Lady Z family). This is the confusion source: the generator copies a real but wrong model.
- Coveti — https://coveti.com/christian-louboutin-red-sole-history/ : the red "has marked the underside of the house's heels since" the early 1990s — underside, not the heel column.

**What I learned**
- The rule for the user's target: red lives ONLY on the underside of the sole and its thin edge. The heel column (stem) is covered in the same black patent as the upper on all four sides, and the heel tip is a separate small black rubber cap.
- The generator's error has a real-world cause: some genuine models (Lady Z) do have a red heel back, so "red sole + black shoe" is ambiguous to the model and it picks the wrong variant. The prompt must name the exclusion explicitly, not just describe the correct version.
- The red may legitimately run "up the heel curve" — that is the red underside of the sole wrapping under the heel seat, visible as a thin line at the back of the heel where sole meets heel — but it must never climb the heel stem itself.

**What should change in the prompt / anatomy**
- Prompt: keep the existing negative from round 2 — "heel entirely black patent on all four sides, front, back, left and right, no red anywhere on the heel stem; vivid red only on the underside of the sole, visible as a thin red stripe along the bottom edge in side view; do not paint the back of the heel red (that is the Lady Z model, not this shoe)".
- Checklist: heel-colour check — reject if any red appears on the heel stem, front, back, or sides; the only red near the heel is the thin sole-edge line at its base.

**Verification status: two-source verified** (Alibaba guide on red never wrapping the heel counter + Coveti on red marking the underside; the Lady Z exception is itself documented in the existing anatomy and in one image-search result, which explains the confusion).

---

## 59. Red sole painted onto upper/vamp — must delete

**Sources**
- Alibaba authentication guide — https://www.alibaba.com/product-insights/how-to-choose-authentic-red-bottom-shoes-expert-buying-guide.html : red "never bleeds onto the side walls or wraps around the heel counter"; counterfeits show "uneven coverage near the toe box or heel curve".
- Coveti — https://coveti.com/louboutin-vs-louis-vuitton-red-bottoms/ and https://coveti.com/christian-louboutin-red-sole-history/ : the red sole is a colour applied to a specific place (the outsole) in contrast with the rest of the shoe; the 2012 US ruling protects it only where the red sole contrasts with the upper — an all-red shoe is a different thing.
- image-search descriptions: in every product shot the red is confined to the sole edge/underside while the vamp is uniformly black patent; no real product shows red on the vamp.

**What I learned**
- Red on the vamp is not a variant — it does not exist on any real model of this shoe. It is purely a generation bleed: the model associates "red" with the shoe and smears it onto the largest surface. The trademark itself is defined by contrast (red sole vs non-red upper), so red on the upper destroys the signature.
- The bleed typically appears near the toe box or along the vamp edge closest to the sole — exactly where the authentication guide says counterfeits show uneven coverage. So a red smear on the vamp is both a generation error and, in the real world, a fake tell.
- The fix is a hard negative in the prompt, plus a boundary rule: the red stops dead at the sole edge; the welt/sole-edge line is the boundary, and above it everything is black patent.

**What should change in the prompt / anatomy**
- Prompt: add an explicit negative — "no red anywhere on the upper, vamp, toe box, or heel counter; the black patent upper is entirely black above the sole edge; the red stops exactly at the sole edge".
- Anatomy "Common generation errors": extend "red sole … bleeding onto the upper" with the boundary rule — red stops at the sole edge; any red above that line is a reject.
- Checklist: vamp-colour check — reject if any red appears on the vamp, toe box, or quarter, however small.

**Verification status: two-source verified** (Alibaba guide on red never bleeding onto side walls + Coveti on the red sole as a contrast mark confined to the outsole).

---

## 60. Red sole drawn as large red block — from side only a thin red line

**Sources**
- Alibaba authentication guide — https://www.alibaba.com/product-insights/how-to-choose-authentic-red-bottom-shoes-expert-buying-guide.html : red extends "only to the bottom surface and the very edge of the sole".
- image-search, query "black patent peep toe stiletto pump red sole side profile": "A vivid red outsole is visible as a thin stripe running the full length of the bottom from toe to heel, contrasting sharply with the black upper and platform"; "the iconic lacquered red outsole is clearly visible along the underside and up the heel curve".
- image-search, query "Christian Louboutin red sole side view thin red line black heel": "The sole edge where it meets the upper shows a thin line of the red outsole"; "A thin, bright red line traces the edge of the sole"; a boot listing: "A thin, bright red line traces the edge of the sole".
- Existing anatomy (iterations 1–3, verified): "Red sole in side view: a thin vivid red stripe along the bottom from toe to heel and up the heel curve, not a large red block." Also: "the red sole is Pantone 18-1663 TPX glossy Italian Red lacquer… Red covers only the underside, side view is a thin red line".

**What I learned**
- Geometry of the side view: the sole is only a few millimetres thick, so from the side the red can only ever be a thin stripe — roughly the thickness of the sole edge (2–3 mm on a pump, plus the platform edge where a platform exists). A large red block means the generator has painted the whole side wall of the sole/platform red, or has drawn the red as if seen from underneath.
- The correct side view: black platform/sole side walls (same black as the upper, or black leather), with a single thin vivid red line at the very bottom edge, running toe to heel, plus a short red run up the heel curve under the heel seat. The red must never be taller than the sole edge itself.
- This is the same error family as items 58/59 (red escaping its place) but in the opposite direction: instead of red climbing the shoe, the red is drawn too thick. Both are fixed by the same boundary rule — red = underside + edge only, and the edge is thin.

**What should change in the prompt / anatomy**
- Prompt: add the thickness constraint — "red sole visible from the side only as a thin stripe, about the thickness of the sole edge, along the bottom from toe to heel; never a large red block, never a red side wall".
- Anatomy "Parts / Sole": add — side view is a thin red line, never a block; the platform and sole side walls stay black.
- Checklist: sole-thickness check — reject if the red area in side view is taller than the sole edge (a block, a wedge, or a red platform side); accept only a thin continuous red line.

**Verification status: two-source verified** (Alibaba guide + multiple image-search product descriptions; already verified in iterations 1–3 and recorded in the anatomy).

---

## Batch summary

- All 10 items researched; 10/10 two-source verified, 0 single-source flagged.
- New prompt language proposed: material reflection negatives (item 51), vamp flex-line rule (52), hard white highlight stripe (53), lining visible at three places, matte (54), vamp 60–65% proportion (55, mule template), side-view red stripe full length (56), red hue with zero orange/pink undertones + gloss (57), heel-stem black on all four sides with Lady Z exclusion (58), red-stops-at-sole-edge negative (59), thin-stripe thickness constraint (60).
- New checklist checks proposed: material highlight type, vamp creasing, white highlight present, lining contrast, vamp length proportion, side-view red line present, red hue/gloss, heel-stem colour, vamp colour, sole-stripe thickness.
- One confusion source documented: some genuine models (Lady Z) have a red heel back, which is why generators paint the heel red; the target shoe explicitly excludes it (item 58).
- HARD RULE restated: heel ≥120 mm in every template and checklist; no item in this batch changes the heel height.
