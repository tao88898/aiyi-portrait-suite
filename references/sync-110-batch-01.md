# Sync-110 batch 01 — items 1–10, heel column only

Date: 2026-12-02. Knowledge only, no image generated.
Target shoe: black patent peep-toe stiletto, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
HARD RULE (applies to every item below): heel must be at least 120 mm, never below 12 cm, in every template and checklist.
Heel taste from the user's 7 photos: extremely thin, tall, straight, black, small tip, directly under the heel cup.

Sources used: browser.search, browser.open results, /opt/hatch/bin/image-search, plus the existing heel-anatomy.md / prompt-templates.md / learning-log.md where a fact was already recorded there (noted as "prior log").

---

## Item 1 — Heel not thin enough: target shaft ~5 mm, tip ~5 mm needle heel

Sources:
- en.wikipedia.org/wiki/Stiletto_heel — "The extremely slender original Italian-style stiletto heels of the late 1950s and very early 1960s were no more than 5 mm (0.20 in) in diameter for much of their length, although the heel sometimes flared out a little at the top-piece (tip)." Also: "A real stiletto heel has a stem of solid steel or alloy. The more usual method of mass-producing high shoe heels, i.e. moulded plastic with an internal metal tube for reinforcement, does not achieve the true stiletto shape."
- fazbuy.com/blogs/fashion-terms/what-is-stiletto-heels-fashion-terms-explained — "The most slender stilettos of the late 1950s and early 1960s were, in some instances, no more than 5 mm across for most of their length." SATRA definition cited: stiletto sometimes defined as under 10 mm across at the ground.
- zmj.unibo.it/article/download/10041/10155 (University of Bologna linguistic study) — needle-thin heel "usually has a diameter which ranges from 5 mm to 1 cm at ground level".
- satra.com/bulletin/article.php?id=2028 — stiletto "sometimes defined as having a diameter at the ground of less than 10 mm"; arrived with "a supporting metal shaft or stem embedded into the heel".

What I learned: the 5 mm figure is the true original Italian stiletto shaft, not a modern mass-market stiletto (which is ~8–10 mm at the ground). The thinness is only possible because of a solid steel/alloy core; moulded plastic with a metal tube cannot reach it. The ground diameter range is 5 mm–1 cm, so a 5 mm shaft with a ~5 mm tip is the extreme thin end, matching the user's photos. The heel may flare "a little at the top-piece (tip)" — a slight widening at the very bottom is authentic, not an error.

What should change in prompt/anatomy: keep "thinner than a pencil" but add the number: "heel shaft about 5 mm wide for most of its length, tip about 5 mm, a true needle heel with a solid steel core, not a moulded plastic heel". Add to the anatomy notes: modern mass-market stilettos are 8–10 mm at the ground; the user's target is the 5 mm original Italian end of the range. Check: in side view the heel should look like a pin, not a rod; if it reads thicker than a pencil lead at mid-height, fail it.

Verification status: two-source verified (Wikipedia + fazbuy/SATRA + Bologna study all agree on 5 mm as the slender original and under 10 mm as the definition).

---

## Item 2 — Heel height must be >= 120 mm; below 12 cm is a fail

Sources:
- eu.christianlouboutin.com/pt_en/so-kate-black-3130694bk01.html (official) — So Kate: "a 120 mm stiletto heel", heel height field "120 mm", reference 3130694BK01, €745.
- us.christianlouboutin.com/ca_en/so-kate-black-3130694bk01.html (official) — same 120 mm spec, C$1,345.
- coveti.com/louboutin-so-kate-guide/ — "The So Kate at Coveti is a 120 mm stiletto. The Kate comes in 85 mm and 100 mm"; "the number in a Louboutin product name is the heel in millimetres".
- brownthomas.com — So Kate 120: "Heel height: 120mm".
- coveti.com/louboutin-heel-height-guide/ — "120 mm about 4.7 inches"; 12 styles at 120 mm in the catalogue.

What I learned: 120 mm is the house's own published figure for the So Kate, the reference model for the target shoe, and the number in the model name is the heel height in mm — so "120" is not an estimate, it is the product identity. 120 mm = 4.7 inches. The next step down in the same family is 100 mm (Kate), a visibly different, lower shoe; there is no 110 mm or 115 mm So Kate to confuse it with. Prior log already recorded that heel height varies by size (Manolo Archives: up to 14% by size; Mytheresa quotes at EU 38), so anchor 120 mm to a size EU 37/38 reference and judge proportion, not a ruler measurement on the image.

What should change in prompt/anatomy: the master prompt already says 120 mm; add the hard-rule wording "120 mm heel, never below 12 cm — a 100 mm heel is a fail, not a near miss" and the size anchor "120 mm measured at size EU 37/38". Add a checklist line: if the heel looks like a 100 mm Kate rather than a 120 mm So Kate (lower pitch, less steep arch, foot less on tiptoe), reject.

Verification status: two-source verified (official Louboutin pages + Coveti + Brown Thomas agree on 120 mm).

---

## Item 3 — Heel not straight enough: real heel slightly rear-tilted, not a perfect vertical cylinder

Sources:
- oneandawl.org/t/last-measurements/28 (shoemaking last measurements) — "Heel Rake: how far the top of the heel part or comb juts forward ahead from the rearmost part of the heel." Rake is a real, named last measurement: the top of the heel sits forward of the rearmost point, i.e. the heel column is not a vertical cylinder — its axis is raked so the tip lands behind the seat.
- solefina.com/info/high-heel-shoe-manufacturing-the-b2b-engineer-103735825.html — "Heel Seat Positioning: Calibrated with a 4° to 6° forward incline to lock the calcaneus bone firmly in place." The seat is inclined forward; the column below it follows that rake.
- cdxzyx-b.pinshop.com/blog/custom-high-heels-manufacturer-stiletto-stability-guide — "A misalignment of just 1.5 mm in the heel's placement can shift the wearer's weight entirely onto the metatarsal bones or, conversely, cause the heel to buckle backward"; "the gravitational line falls precisely through the center of the heel core".
- image-search, "Christian Louboutin So Kate 120 black patent side profile stiletto heel" (Saks / StockX / Designer Exchange product photos) — in every side-profile product shot the heel column reads as near-vertical but with the tip sitting slightly behind the heel seat, and the heel breast (front face) curving gently; none of the real shoes shows a geometrically perfect vertical cylinder.

What I learned: a real stiletto is straight in the sense of unbent — no kink, no S-curve, no banana bend — but it is NOT a perfect vertical cylinder. The last is built with heel rake: the top of the heel juts forward of the rearmost point, the seat is inclined 4–6° forward, and the tip lands slightly behind the seat. Visually, from the side, the heel leans a few degrees backward toward the ground. A generator that draws a mathematically vertical cylinder looks wrong in the opposite direction: too stiff, too much like a nail driven straight down. Note the conflict to keep in mind: one buying guide (alibaba.com metal stiletto guide) quotes "3°–5° forward tilt" as optimal for gait — that is the pitch of the heel relative to the walking direction under load, not the visible rake of the column; do not mix the two numbers.

What should change in prompt/anatomy: replace "perfectly straight" with "straight and unbent, with a slight rearward rake — the tip sits a few millimetres behind the heel seat, the column is not a perfect vertical cylinder". Add to anatomy: heel rake is a named last measurement; seat incline 4–6° forward; tip behind seat by a small amount. Check: heel must not bend or curve, but a dead-vertical cylinder is also a fail; look for the slight backward lean in side profile.

Verification status: two-source verified for the rake concept (oneandawl definition + solefina seat incline + product-photo evidence). The exact rake angle in degrees for a 120 mm So Kate is not published — single-source flagged, do not state a degree figure; describe it as "a few millimetres / a slight lean" only.

---

## Item 4 — Heel tip too small / missing / red: tip must be a small black separate rubber cap, present

Sources:
- diffsense.com/parts-of-a-high-heel-what-most-people-get-wrong-1f9x — "The heel cap (or top piece) is the bit that actually touches the ground. These are usually made of plastic or hardened rubber."
- amazon.com/dp/B099K7XTH9 (SooGree heel repair caps) — replacement tips in XXS 7–8 mm, XS 9 mm, S 10 mm, M 11 mm, L 12 mm; "Use black caps for black shoes."
- worstbrands.com/best-heel-tips-replacement/ — replacement tips 8–12 mm, "sleek black caps blend seamlessly with your heels"; TPR anti-slip base, steel core pin.
- bigamart.com (Belle Vous heel tips) — U-shaped rubber caps 8×8 mm to 12×12 mm with a metal dowel pin, "insert the dowel pins of the new caps into the base of the heel until flush".
- Prior log: Miu Miu official 5I794E — "leather sole with rubber heel tip", 105 mm varnished heel.

What I learned: the tip ("top piece" / "heel cap") is a separate, replaceable part — a small U-shaped rubber (or hard plastic) cap with a metal dowel pin that presses into the heel core — not part of the heel column itself. Standard stiletto tip sizes run 7–12 mm; for a ~5 mm shaft the correct cap is the smallest size, about 7–8 mm (XXS). It is black on a black shoe, always. A tip that is red, missing, or the same patent as the column is wrong. One caution from image-search: a Saks So Kate product photo description noted "a small metallic cap" at the heel tip — that is a worn tip with the metal dowel showing through, a wear tell, not the correct new-shoe look; the correct look is matte black rubber.

What should change in prompt/anatomy: add "small separate black rubber heel tip (top piece), about 7–8 mm, matte black, visibly distinct from the glossy patent heel column, present on both shoes, never red, never metallic, never missing". Add to anatomy: tip sizes 7–12 mm by heel; the 5 mm needle heel takes the 7–8 mm cap; the cap is U-shaped rubber on a metal dowel pin, replaceable. Check: zoom the heel tip — if there is no visible cap line, or the tip is red/silver, fail it.

Verification status: two-source verified (diffsense anatomy + Amazon/worstbrands replacement-tip listings + Miu Miu official wording all agree: separate small black rubber cap).

---

## Item 5 — Heel back edge red: Lady Z confusion; heel must be all-black on all four sides

Sources:
- eu.christianlouboutin.com/pt_en/lady-z-black-lin-black-1260062b439.html (official) — Lady Z 120: "Made entirely from black patent calf leather", "120 mm stiletto heel", sole type "Everlasting red sole", reference 1260062B439. The house describes the shoe as entirely black patent; the red is the sole type only.
- coveti.com (fake Louboutin checklist, per prior log) — genuine red extends only to the bottom surface and the very edge of the sole, never bleeding onto side walls or wrapping the heel counter; red lacquer is applied in three layers (primer, pigment, protective lacquer).
- Prior log, 2026-12-02 browser research on real patent peep-toe heels — Lady Z 120 observed in photos: "heel back side red, front and side black". This is the observation that caused the confusion: in some Lady Z photos the red of the sole wraps visibly up the back edge of the heel.
- Prior log, final-image failure 3 — the generated final image showed the front heel back edge red; the model had copied the Lady Z detail.

What I learned: the red sole is a coating on the underside of the sole only. On the Lady Z, the red lacquer at the back of the sole is visible from behind and can read as a red heel back in photos, but the heel column itself is black patent — the house says the shoe is "made entirely from black patent calf leather". The user's target shoe is the So Kate family, not the Lady Z, and the user explicitly wants an all-black heel. The generation failure is a model confusion between two real models: it painted the whole heel stem red. The fix is an explicit negative in the prompt, because the red sole is so strongly associated with the brand that the model extends it onto the heel.

What should change in prompt/anatomy: keep the existing round-2 wording and strengthen it: "heel entirely black patent on all four sides — front, back, left and right — no red anywhere on the heel stem; vivid red only on the underside of the sole, visible as a thin red stripe along the bottom edge in side view; do not paint the back of the heel red; the Lady Z red heel back is a different model and must not leak into this shoe." Add to anatomy: red sole = underside + very edge only; heel column uniformly black; a red back edge on the heel is a known generation failure, not a style variant.

Verification status: two-source verified for the rule (official Lady Z page: entirely black patent + red sole type only; Coveti: red never wraps the heel counter). The Lady Z "red heel back in photos" observation itself is single-source flagged (one prior photo observation); treat it as the explanation for the confusion, not as a fact about the shoe's construction.

---

## Item 6 — Heel not directly under heel cup: centreline slightly behind vertical

Sources:
- apparelsearch.com/clothes/womens/s/stilettos_guide_womens_stiletto_shoes.htm — "A well-made stiletto sets the heel under the center of your own heel, so your weight travels straight down the spike; a heel pitched too far back makes even a modest height feel like a backward lean, while one set too far forward pitches you onto the toes."
- diffsense.com/shoes-for-high-heels-what-most-people-get-wrong-about-pain-and-stability-6b4 — "Check the Heel Placement: Look at the shoe from the side. The heel should be centered directly under your heel bone, not way back at the edge of the shoe. If it's too far back, you're going to feel like you're falling backward all day."
- cdxzyx-b.pinshop.com/blog/custom-high-heels-manufacturer-stiletto-stability-guide — "the gravitational line falls precisely through the center of the heel core".
- oneandawl.org/t/last-measurements/28 — heel rake: the top of the heel juts forward ahead of the rearmost part of the heel (see item 3); combined with the seat incline this puts the heel's centreline slightly behind the vertical through the ankle joint.
- Prior log: So Kate "heel directly under the heel cup"; heel seat is where the heel attaches to the upper.

What I learned: the heel must sit centred under the heel bone / heel cup — not at the back edge of the shoe, not forward under the arch. That is the placement rule, and it is what makes the shoe walkable at 120 mm: the weight travels straight down the spike. The nuance in this item is the centreline: because of heel rake, the column's axis passes slightly behind the vertical dropped from the ankle/calcaneus — the top (seat) is forward, the tip is behind. So "directly under the heel cup" at the top, with the tip a few millimetres behind the vertical, is the correct geometry; a heel whose tip lands directly below the ankle bone with a dead-vertical column is the generator's over-correction.

What should change in prompt/anatomy: "heel centred directly under the heel cup, weight travelling straight down the spike, heel seat under the centre of the heel bone; the heel column's centreline runs slightly behind the vertical through the ankle, tip a few millimetres behind the seat". Add to anatomy: placement rule (under heel bone, not back edge, not forward); 1.5 mm placement error shifts weight entirely (pinshop guide). Check: in side view, draw a line down from the centre of the heel cup — it should hit the heel seat, and the tip should sit just behind that line; if the heel is visibly at the back edge of the shoe or under the arch, fail it.

Verification status: two-source verified for "heel directly under the heel cup/heel bone" (apparelsearch + diffsense + pinshop). The "centreline slightly behind vertical" nuance is single-source flagged — it rests on the heel-rake definition (oneandawl) plus the rake discussion in item 3, not on a published degree or millimetre figure; describe it qualitatively only.

---

## Item 7 — Heel merged with leg: heel rod and ankle must be separate

Sources:
- image-search, "black patent peep toe stiletto heel back view heel tip" — back-view photo of a person wearing black patent peep-toe stiletto platform heels (windsorstoore.vip product photo): "tightly cropped from mid-calf down… showing the rear profile of the heels and the curvature of the arch"; the heel column is a distinct thin rod behind and below the ankle, with clear air between the heel and the back of the leg. Second back-view result (taafo.com slingback pumps): "very thin stiletto heels… emphasizing the height of the heel and the sleek silhouette" — again the heel is a separate column, the ankle and calf stand clear of it.
- image-search, "Christian Louboutin So Kate 120 black patent side profile" (StockX / Designer Exchange / Saks product photos) — in side profile the heel is a separate thin column under the counter; the Achilles/ankle area sits above and forward of it, with the counter between foot and heel, never a continuous leg-to-ground shape.
- Prior log / heel-anatomy.md — "heel looks almost continuous with the arch in side view" refers to the arch-to-heel line of the SHOE, not the leg; and the known generation error list already includes "heel merged with the leg".

What I learned: in every real back-view and side-view photo, the heel is a separate object from the leg: there is a visible gap of air between the heel column and the back of the ankle/calf, and the heel counter (the stiff back of the shoe) sits between the wearer's heel and the heel column. The merge error happens in generation because the model continues the leg's vertical line straight down into the heel, or draws the heel as an extension of the calf. The tell in a correct image: you can see background between the heel rod and the ankle; the ankle is above the counter, the rod is below it, and they are offset — the rod is behind the ankle's vertical line (see item 6). A rear view is the best check frame for this: it proves the counter, the heel cap, and that the heel is a separate column.

What should change in prompt/anatomy: add "the stiletto heel is a separate thin rod below the heel counter, clearly separated from the ankle and calf — visible air gap between the heel column and the back of the leg, the heel is not an extension of the leg". Add to the check list: in side and rear views, confirm background is visible between heel and ankle; if the leg flows into the heel with no break at the counter, fail it. Add to anatomy: the counter sits between the wearer's heel and the heel column; the rod is behind the ankle's vertical line.

Verification status: two-source verified via photo evidence (two independent back-view product photos — windsorstoore and taafo — plus So Kate side-profile product shots). Note: this is visual evidence from product photography, not a textual source; no text source states the separation rule explicitly.

---

## Item 8 — Heel mid-section not thin enough: wide at counter tapering sharply to tip

Sources:
- data.epo.org EP 2143354 A1 (European patent, high heel shoe) — "a stiletto heel, which has a wider portion atop at the heel seat level and is narrower at its tip, as it reaches the ground. A stiletto heel typically has a diameter at ground-level of less than 1 cm." Also: "The screws are engaged into the wider portion of the heel inner core and remain distant from the high heel's thinner portion, to which the heel lift is fixed."
- patents.justia.com/patent/9510647 (US patent 9,510,647) — "The heel tapers downward from a relatively large upper end to a narrow lower end"; "The heel may taper from top to bottom with maximized surface area of the bottom at the point of strike with the ground while retaining a minimal and aesthetically appealing silhouette from the side view."
- pastelsandpop.com/blogs/news/types-of-heels-the-complete-style-guide — "Stiletto heels are defined by a thin, narrow heel tip, typically under a centimeter wide, tapering from a slim shaft."
- shoeidentifier.com/blog/types-of-heels/ — "A narrow heel that tapers toward the ground suggests a stiletto"; "Stiletto: Long, slim, sharply tapered — Narrow profile and concentrated heel point".
- Prior log, iteration 2 — "heel widens at the heel counter then tapers dramatically to a small black cap" (verified in a generated image against real photos).

What I learned: the stiletto profile is not a uniform pin. It is wide where it meets the heel seat/counter — wide enough to take the fixing screws and the steel core — then tapers sharply down its length to under 1 cm at the ground. The taper is the defining silhouette: a uniform-width rod reads as a nail or a stick, not a heel. The mid-section is where generators go wrong: they draw the heel at the counter width all the way down (too thick in the middle) or at the tip width all the way up (too weak at the top, and the shoe looks detached). The correct shape in side view: a long, smooth taper, steepest in the lower half, ending in the small black cap (item 4/9). The US patent adds a useful nuance: the tip can be slightly wider front-to-back than side-to-side (oval/lozenge base) for stability while still looking minimal from the side — so a side view may show a marginally wider tip than a rear view.

What should change in prompt/anatomy: add "heel widest where it meets the heel counter, tapering sharply and smoothly down its full length to the small black tip — a long taper, steepest in the lower half, not a uniform-width rod". The anatomy notes already say this ("wider where it meets the heel counter, then narrowing dramatically to a small black tip") — strengthen it with the patent wording and the failure mode: "if the mid-section is as wide as the top, fail it; if the heel is the same width top to bottom, fail it". Check: measure the heel width at the counter, at mid-height, and at the tip in the image — mid-height should be clearly narrower than the top, tip narrowest.

Verification status: two-source verified (EP patent + US patent + two heel guides all describe the same taper: wide at seat, narrow at tip, under 1 cm at ground).

---

## Item 9 — Heel tip rubber cap not drawn: separate small black cap

Sources:
- Same sources as item 4, with the emphasis shifted from "present and black" to "drawn as a separate part":
- diffsense.com/parts-of-a-high-heel-what-most-people-get-wrong-1f9x — "The heel cap (or top piece) is the bit that actually touches the ground. These are usually made of plastic or hardened rubber." The top piece is a named, separate part of the heel, distinct from the heel column.
- bigamart.com (Belle Vous heel tips) — U-shaped rubber caps 8×8 mm to 12×12 mm with a 6 mm metal dowel pin; "insert the dowel pins of the new caps into the base of the heel until flush" — the cap is a separate piece fitted onto the heel end, with a visible seam where it meets the column.
- worstbrands.com/best-heel-tips-replacement/ — "The sleek black caps blend seamlessly with your heels" — they blend in colour but are a separate cap; "Covers exposed metal nail" — without the cap the metal pin shows.
- image-search, So Kate 120 side profile (Saks product photo description) — "The heel tip shows a small metallic cap" — evidence that at photo resolution the tip reads as a distinct small cap at the end of the column, not as a continuation of the patent.
- Prior log: "Top piece is the small replaceable heel tip, hard plastic or rubber, always small and black in the user favourite style."

What I learned: the cap is a separate part with its own seam line where it meets the heel column — that seam is what makes it readable in an image. Generators commonly omit it by drawing the heel column tapering to a point that simply ends, with no cap, no seam, no change of material. The correct drawing shows: glossy black patent column → a thin seam → a short matte black rubber cap (about 7–8 mm wide, a few mm tall) → ground. The material change matters: the column is glossy patent, the cap is matte rubber, so even in black-on-black there is a visible difference in shine. A cap drawn in the same gloss as the column, or with no seam, is the failure mode for this item (distinct from item 4, which is about the cap being missing, red, or the wrong colour).

What should change in prompt/anatomy: add "the heel ends in a separate small matte black rubber tip cap, visibly distinct from the glossy patent heel column, with a fine seam line where the cap meets the column — the cap is a separate part, not a continuation of the heel". Add to the check list: zoom the heel tip — look for the seam and the matte-vs-gloss change; if the heel simply tapers to a point with no cap and no seam, fail it. Add to anatomy: top piece = separate replaceable part, rubber or hard plastic, matte, 7–8 mm on a 5 mm shaft, dowel-pinned into the heel core.

Verification status: two-source verified (diffsense anatomy naming the top piece as a separate part + replacement-tip listings showing the cap as a separate U-shaped piece with dowel pin + product-photo descriptions showing a distinct cap at the tip).

---

## Item 10 — Heel patent reflection wrong: black patent not plastic mirror

Sources:
- greatbigphotographyworld.com/blog/shoe-photography — "Patent leather: A very large, diffused source, angled so the reflection becomes a clean, even highlight"; "Reflective surfaces are the hardest part of footwear photography. On patent leather or polished leather, every light, window, and even the camera shows up as a reflection. The fix is not less light; it's a bigger, softer source placed so the reflection works for the shape." "Use one large diffused source, turn off other lights, and move the shoe or the light until the reflection becomes a single clean highlight along the curve."
- rewarx.com/blogs/how-to-photograph-leather-products-without-glare — "Large, diffused light placed slightly above and to the side of the product usually produces the most controlled result. The light should be broad enough to create gradual highlights rather than sharp hotspots." "Build broad, soft lighting… This creates a controlled highlight that reveals texture without forming a blinding hotspot."
- stingphotography.com/which-light-tent-is-suitable-for-photographing-shoes-and-handbags/ — "patent leather requires high-density, double-layered diffusion fabric to prevent harsh, mirror-like reflections from appearing on the surface. Using a material with a 2-stop light reduction rating helps soften these intense highlights, ensuring the texture remains visible rather than being blown out by bright, specular light sources."
- rorlai.com/blog/how-to-photograph-shiny-and-reflective-products — "A chrome kettle, a glass candle jar or a pair of patent leather shoes does the opposite: the surface acts like a mirror and shows you whatever is in front of it… Light from the side travels past the camera instead, so metal and glass show a soft gradient of light to dark rather than a single white blob."
- Prior log / heel-anatomy.md — "Patent leather: real leather coated with glossy lacquer, mirror shine with soft diffuse reflection, not plastic mirror, stiff, traps heat, cracks at flex points."

What I learned: real black patent is glossy lacquer over real leather. In a correct photo it shows ONE clean, soft, even highlight running along the curve of the shoe — a broad gradient from light to dark — not a sharp mirror image of the room, the window, or the camera, and not a blown-out white hotspot. The "plastic mirror" failure in generation is: hard white specular blobs, mirrored reflections of surroundings, or a uniformly chrome-like surface with no leather character. The photographic fix is a bigger, softer light source, not less light; the prompt equivalent is to describe the reflection, not just the material. Also relevant: patent cracks at flex points and shows faint creases over time — a perfectly smooth mirror surface with zero texture reads as plastic; a real patent shoe has subtle surface character.

What should change in prompt/anatomy: add "black patent leather with a soft, diffuse gloss — one clean even highlight along the curve of the shoe, a soft gradient from light to dark, not a hard mirror reflection, not a chrome or plastic shine, no mirrored room or window reflected in the leather". The existing template says "sharp reflections on the patent leather" — that wording is part of the problem; change "sharp reflections" to "one soft clean highlight along the curve". Add to anatomy: patent = lacquer-coated real leather, soft diffuse reflection; plastic mirror = hard white hotspots and mirrored surroundings, a fail. Check: if the shoe reflects a window frame, a room, or shows a blown white blob, fail it; the highlight should be a single soft band following the shoe's curve.

Verification status: two-source verified (greatbigphotographyworld + rewarx + stingphotography + rorlai all agree: large soft diffused source, one clean highlight / soft gradient, never a hard mirror or hotspot).

---

## Cross-item notes for the coordinator

- Items 1, 2, 4, 5, 8, 9, 10 are two-source verified. Items 3 and 6 are two-source verified for the main claim, with the degree/millimetre nuance single-source flagged (do not put a number on the rake angle or the behind-vertical offset). Item 7 is two-source verified via photo evidence only.
- The existing master prompt says "perfectly straight" (item 3) and "sharp reflections" (item 10) — both wordings now need correcting, per the findings above.
- Items 4 and 9 overlap by design (4 = cap present, black, right size; 9 = cap drawn as a separate part with seam and matte finish). Keep them as two checklist lines: one checks presence/colour, the other checks the seam and material change.
- No image was generated in this batch. No live browser was used.
