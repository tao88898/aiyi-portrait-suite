# Sync-learn batch 05 — items 41–50 of the 110-item heel list

Date: 2026-12-02. Knowledge only, NO image generated.
Target shoe (all items): black patent peep-toe stiletto pump, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
**HARD RULE, applies to every template and checklist below: heel must be at least 120 mm, never below 12 cm. Every prompt/anatomy change in this file keeps the 120 mm stiletto heel; no item may lower it.**
Heel taste (user's 7 photos): extremely thin, tall, straight, black, small tip, directly under the heel cup.
Sources used: browser.search, browser.open, /opt/hatch/bin/image-search, across the 100-site list (brands, retailers, resale, forums, social, video, Chinese shopping, shoemaking/reference).

---

## 41 — Toe too round, target needle-sharp pointed toe

**Sources:**
- yournextshoes.com — https://www.yournextshoes.com/zendaya-christian-louboutin-so-kate-ballon-dor/ and https://coveti.com/louboutin-so-kate-guide/ (So Kate: "elongated pointed toe", "razor-sharp pointed toes", "sharply pointed silhouette"; house description "elongated silhouette and sharply pointed toe")
- lxrynow.com — https://lxrynow.com/christian-louboutin-so-kate-review/ (opened page: "sharply pointed, elongated silhouette", "sharply elongated pointed toe", "narrow toe, steep arch and needle-thin heel")
- Image-search, query "Christian Louboutin So Kate black patent pointed toe peep toe side profile" — Editorialist product shots: "sharply pointed toe", "glossy patent leather upper in black, a sharply pointed toe, and a very high stiletto heel"

**What you learned:**
- The real reference point is not "pointed" in general but the So Kate point specifically: elongated, needle-sharp, the tip converging to a single sharp point with straight (not curved) taper lines from the ball of the foot. The point adds about an extra inch of visual length beyond the toes (already in heel-anatomy.md; corroborated here by the repeated "elongated" wording across all three sources).
- A round toe is the opposite last: width at the tip close to width at the ball, broad continuous arc (see item 50). A generator that rounds the tip has slipped to a round/almond last, not merely softened the point.
- The point must read from every angle: in side profile the top line of the toe box runs almost straight down to the tip with no upward curl and no blunt cap; in top view both sides converge symmetrically to one point.

**What should change in the prompt / anatomy:**
- Keep the existing wording "elongated needle sharp pointed toe" and add the negative that distinguishes it from round: "toe tapers in straight lines to a single sharp point, no rounded cap, no blunt tip, no almond curve at the tip".
- Checklist addition: reject if the tip, seen from above, is wider than a pencil point or if the front outline is a continuous arc instead of two straight converging lines.
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (yournextshoes + Coveti + lxrynow opened page + image-search product descriptions all agree on elongated needle-sharp point).

---

## 42 — Toe too long, needle / banana / bird-beak, shorten it

**Sources:**
- apparelsearch.com — https://www.apparelsearch.com/definitions/footwear/winklepickers_definition_winkle.html ("Winklepickers … are a style of shoe or boot with a very sharp and long pointed toe … The toe is not structure but sculpture, an empty or lightly filled extension beyond the toes of the foot … a pointed toe that merely tapers stays a pointed toe; the winklepicker begins where the point becomes the longest part of the shoe")
- chinashoe.cc — https://www.chinashoe.cc/news/why-shoes-toe-box-curls-upturns-deformed/ (pointed-toe stiletto lasts need 8–12% stretch; over-pull leaves the toe box 1–3° above flat on day 1 and curling upward a further 8–15° over 4–5 months, to 10–20° of upward curl — the "banana" upturn)
- stridestrong.com — https://stridestrong.com/shoes-causing-foot-deformities/ ("Toe Spring … the very tip of the shoe where the angle of the sole changes from flat to upwardly curved … pulls the toes upward")
- Prior learning-log evidence: iteration 3 (2026-12-02) — "front toe point looks a little beak-like in side view" after narrowing the toe box; intensive iteration 1 then "softened the front toe point" and the check passed.

**What you learned:**
- Three distinct failure modes, not one: (a) **needle / winkle-picker** — the point is too long, the empty extension beyond the toes becomes the longest part of the shoe; (b) **banana** — the tip curls upward, 10–20° of upturn from over-pulled lasting / excess toe spring, so the sole line leaves the ground before the tip; (c) **bird-beak** — the tip hooks downward or pinches to a hooked beak in side view (seen in our own iteration 3 when the point was narrowed without shortening it).
- The correct So Kate point is long but bounded: about one extra inch of visual length beyond the toes, and the sole stays flat on the ground to the tip — the point extends forward, not upward or downward.
- Length and sharpness trade off: narrowing the toe box alone (iteration 3) produced the beak; the fix in intensive iteration 1 was to soften/shorten the point, not to narrow it further.

**What should change in the prompt / anatomy:**
- Add a length cap and a flatness rule: "pointed toe extends about one inch beyond the toes, no longer; tip stays level with the sole, flat on the ground, not curled up like a banana and not hooked down like a beak".
- Add negatives: "not a winkle-picker, not an empty needle extension, no upturned tip, no toe spring lifting the tip off the ground".
- Checklist addition: in side profile, draw/check a straight line along the sole — the tip must touch that line; reject if the tip rises above it (banana) or hooks below the taper line (beak), or if the point is longer than the forefoot is wide.
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (apparelsearch winkle-picker length rule + chinashoe upturn/curl mechanics + stridestrong toe-spring definition; plus our own iteration-3 beak observation).

---

## 43 — Toe asymmetric, two shoes different sharpness

**Sources:**
- lrshoe.com — https://lrshoe.com/blogs/latest-news/key-defects-to-inspect-mid-production-sandals-heels ("Left-Right Asymmetry (Minor to Critical): misalignment between the left and right shoe in any dimension: toe shape, vamp position, heel height, strap placement, quarter height … Even minor misalignment leads to uneven toe shape, skewed vamp positioning, or heel imbalance")
- genuineleathershoesfactory.com — https://genuineleathershoesfactory.com/resources/blog/common-defects-in-leather-shoes ("Asymmetric left/right (major): one toe box is square, the other is rounded. Different lasts or poor lasting")
- milkandhoneyshoes.com — https://www.milkandhoneyshoes.com/why-is-one-shoe-tighter-than-the-other/ (60–80% of people have feet of different size, usually the left larger; fit the larger foot; manufacturing variation in leather thickness/elasticity also contributes)
- Image-search, query "Christian Louboutin So Kate black patent pointed toe peep toe side profile" — paired product shots show both shoes with identical point angle and length.

**What you learned:**
- In real QC, left-right asymmetry of toe shape is a **major defect**, not a minor variation: one toe box square and the other rounded is listed as major, caused by different lasts or poor lasting. The same defect class covers vamp position and heel height mismatch.
- The common real-world confound is the wearer's own feet: 60–80% of people have measurably different feet, so a pair can *feel* asymmetric even when the shoes are identical. For image generation the rule is the opposite of fitting: the two shoes must be drawn as mirror images from the same last, regardless of foot asymmetry.
- Asymmetry in a generated image usually shows as: one point sharper/longer than the other, one peep opening wider, one vamp cut lower, or one heel thinner — i.e. the generator has drawn two different shoes, not one pair.

**What should change in the prompt / anatomy:**
- Strengthen the existing "both shoes the same style" line into a mirror rule: "both shoes identical mirror images from the same last: same toe length, same point sharpness, same vamp depth, same peep opening size, same 120 mm heel thickness and height on both feet".
- Checklist addition: compare the two shoes directly — overlay test in words: reject if either toe point, vamp edge, peep opening or heel differs in length, angle or sharpness between left and right shoe.
- Heel stays 120 mm on both shoes; asymmetry of heel height is itself a defect per lrshoe.com.

**Verification status: two-source verified** (lrshoe.com QC glossary + genuineleathershoesfactory.com defect list agree asymmetry of toe shape is a major defect; milkandhoneyshoes.com corroborates the foot-asymmetry confound).

---

## 44 — Toe box interior wrong, toes must not be squeezed into tip

**Sources:**
- shoes.wearwelljournal.com — https://shoes.wearwelljournal.com/guides/high-heels-without-pain/ ("A shoe with a roomy toe box lets the toes spread instead of squeezing them together … The last … determines the shape of the toe box — the front of the shoe where your toes live")
- consumerreports.org — https://www.consumerreports.org/cro/2014/01/don-t-let-stylish-shoes-give-you-unhappy-feet/index.htm ("Shoes with small or pointy toe boxes … force your big toe inward and don't leave enough room for your other toes … Jammed against a tight toe box, the other four toes can develop hammer toes")
- ozturkfootankle.com — https://www.ozturkfootankle.com/blog/high-heels-and-foot-pain ("A narrow, pointed toe box then squeezes the toes together … Hammertoes, corns and calluses, from crowded toes")
- tacticalgearguy.com — https://tacticalgearguy.com/comfortable-pointed-toe-boots/ ("A comfortable pointed-toe boot fits from the inside out: enough toe-box width and depth for every toe to sit flat, about ½ inch past the longest toe … The point shouldn't decide the purchase. A sharp taper looks sleek while pressing four toes into a wedge … Comfort comes from internal volume, not silhouette. A pointed boot is wearable when the usable toe box is wide and deep enough for the forefoot, even though the visible point extends well past where your toes stop … Every toe should wiggle without rubbing the top, sides, or front … Almond or gently tapered toes leave more forefoot room than ultra-pointed ones; the sharper the taper, the more the toes squeeze toward the center line")

**What you learned:**
- The decisive distinction is **internal volume vs silhouette**: the visible point extends well past where the toes stop; the toes themselves live in the wider ball area of the toe box, flat and straight, about ½ inch (about 1 cm) short of the front. A correct pointed shoe is empty at the tip.
- Failure signs from inside: toes jammed into the narrowing wedge, big toe forced inward toward the second toe, smaller toes curled/hammered, toes overlapping or folded across one another. In a generated image this reads as toes bunched, bent or crushed toward the point, or the foot visibly wedged into the tip with no empty point ahead of it.
- Sizing up does not fix a narrow point by itself (already in heel-anatomy.md round 2; corroborated by lxrynow: "Sizing up creates additional length, but it does not fundamentally widen the pointed toe box. Going too large can also allow the heel to slip").

**What should change in the prompt / anatomy:**
- Add the interior rule to the anatomy notes and the master prompt: "toes lie flat and straight in the wide ball area of the toe box, never squeezed into the point; the sharp tip is empty space extending about one inch beyond the longest toe; about 1 cm of space between the longest toe and the end of the shoe".
- Add negatives: "toes not jammed into the point, big toe not forced inward, toes not curled, overlapping or folded".
- Checklist addition: reject if any toe is bent, curled or pressed against the tip, or if the foot fills the point with no empty extension ahead of the toes.
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (wearwelljournal + consumerreports + ozturkfootankle + tacticalgearguy all agree: toes must sit flat in the ball area with room, not squeezed into the point; ½-inch clearance corroborated by tacticalgearguy and shoeexpres.com, see item 48).

---

## 45 — Vamp deep V not deep enough, toe cleavage not showing

**Sources:**
- apartstyle.com — https://www.apartstyle.com/post/louboutin-pigalle-vs-kate ("The Pigalle features a shorter toe box, a higher vamp (showing less toe cleavage) … In contrast, the Kate has a longer, more extended pointed toe box, a lower-cut vamp for a more pronounced décolleté effect … The Kate … refined the classic pointed pump with a graceful, low-cut side and vamp, creating more 'toe cleavage' for an elegant leg-lengthening effect")
- reversible.com — https://www.reversible.com/shopping/women/item/christian-louboutin-kate-black-210484245 ("Featuring a low cut vamp that reveals toe cleavage — a woman's second décolleté and a symbol of sensuality")
- lxrynow.com — https://lxrynow.com/christian-louboutin-so-kate-review/ (opened page: "a deep, sculpted vamp that reveals subtle toe cleavage"; "low-cut vamp exposes more of the foot than a conventional court shoe"; "the low-cut sides provide less containment than a higher vamp")
- net-a-porter.com — https://www.net-a-porter.com/en-us/shop/product/aquazzura/shoes/mid-heel/voltaire-85-suede-pumps/46376663163142579 ("rework the décolleté silhouette with a tapered toe, a deep vamp cut, and an 85mm heel")

**What you learned:**
- Toe cleavage is produced by **vamp depth**, not by the peep opening: a lower-cut vamp (décolleté) exposes the base and knuckles of the first two toes and the start of the gap between big toe and second toe. The Pigalle/Kate contrast proves it — same pointed toe, but the higher-vamp Pigalle shows less cleavage and the lower-vamp Kate shows more.
- The So Kate target is the deep end of this scale: "deep sculpted vamp", "deep vamp cut", low-cut on the sides as well as the front, so the eye travels from hip to toe tips without a horizontal leather line (already in heel-anatomy.md).
- Failure mode in generation: the vamp is drawn too high / too shallow, covering the toe knuckles, so the shoe reads as a conventional closed court shoe even when the toe is pointed and the peep is present. The fix is vamp depth, not a bigger peep opening.

**What should change in the prompt / anatomy:**
- Keep "deep sculpted low cut vamp showing toe cleavage at the base of the first two toes" and make the depth explicit: "vamp cut low and deep, a deep V / décolleté that exposes the base and knuckles of the first two toes and the start of the gap between them; only a few centimetres of leather from the peep edge back to the vamp topline".
- Add the Pigalle contrast as a negative: "not a high vamp, not a conventional closed court shoe, vamp must not cover the toe knuckles".
- Checklist addition: reject if the toe knuckles and the gap between big toe and second toe are covered by leather; the cleavage must be visible in side profile as well as from above.
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (apartstyle Pigalle-vs-Kate vamp-height contrast + reversible + lxrynow opened page + net-a-porter Aquazzura deep vamp cut all agree low/deep vamp = toe cleavage).

---

## 46 — Vamp has invented seams, zips, bows, must delete them

**Sources:**
- lxrynow.com — https://lxrynow.com/christian-louboutin-so-kate-review/ (opened page: "Unlike embellished Louboutin designs covered with crystals or spikes, the So Kate relies almost entirely on proportion. Its identity comes from the uninterrupted curve between the heel, arch and pointed toe … This is fundamentally a minimalist leather pump rather than an elaborately constructed shoe … Black patent can remain visually relevant for years because it is not dependent on embellishment or seasonal colour")
- coveti.com — https://coveti.com/louboutin-pumps-guide/ ("A Louboutin pump is a heeled court shoe with no strap … So Kate … Elongated silhouette, signature low-cut vamp … Patent calf leather"; signature details list contains no zip, bow, seam or buckle for So Kate/Kate)
- Image-search, query "pointed toe stiletto pump toe box vamp decollete toe cleavage" — product descriptions: "classic and minimal, with no decorative elements such as buckles, straps, bows, or logos visible in the image"; Saint Laurent Anja 90: "sleek and minimalist, with clean lines and no visible embellishments, hardware, or branding on the exterior"
- Prior learning-log evidence: browser research 2026-12-02 — "Common generation errors: … extra seams or bows".

**What you learned:**
- The target shoe is a **minimalist slip-on pump**: no strap, no zip, no bow, no buckle, no decorative seam across the vamp. Its identity is proportion only — "the uninterrupted curve between the heel, arch and pointed toe". Anything added to the vamp breaks that curve and turns it into a different shoe.
- The only legitimate vamp edge is the **topline stitching** along the curved topline (already in the skill: "visible stitching along the topline") and, on other models, a centre-back seam — never a seam, zip or bow across the front of the vamp.
- Confusion to guard against: other real models DO carry vamp decoration — e.g. Manolo Blahnik Hangisi crystal buckle, Hot Chick scalloped topline, Miss Z lace/mesh — and generators leak those details into the So Kate target. The Hot Chick's scalloped edge and the Hangisi buckle must not appear here.

**What should change in the prompt / anatomy:**
- Add an explicit negative to the master prompt: "plain uninterrupted black patent vamp, no zip, no bow, no buckle, no decorative seam or stitching across the vamp, no crystal, no logo on the vamp; only fine stitching along the curved topline".
- Anatomy note: "Vamp = one smooth piece of black patent; the only edge is the topline. If a zip, bow, buckle, cross-seam or appliqué appears on the vamp, it is an invented detail — delete it, do not restyle it."
- Checklist addition: reject if any hardware, bow, zip, cross-seam or ornament sits on the vamp or toe; the red rose / crystal buckle belongs to other models, never this one.
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (lxrynow opened page minimalism/uninterrupted curve + coveti pump definition and signature-details table + image-search product descriptions "no decorative elements such as buckles, straps, bows, or logos").

---

## 47 — Vamp arc not deep curved, patent vamp deep curved arc

**Sources:**
- neimanmarcus.com — https://www.neimanmarcus.com/p/christian-louboutin-100mm-hot-chick-patent-high-heel-pumps-prod283300130 ("The Hot Chick is an iconic Christian Louboutin stiletto with a pronounced arch, deep décolleté … Hand-stitched scalloped edges … Christian Louboutin 'Hot Chick' pump in patent leather, featuring curved topline")
- libascollective.com — https://www.libascollective.com/product/christian-louboutin-hot-chick-130--jhropMELK-A00255 ("a deep, low-cut vamp … The signature scalloped topline features hand-stitched curved edges that create a V-shaped notch detail at the heel")
- swagyofashion.com — https://swagyofashion.com/en/alaia-patent-pump-black/p2034978423 ("a curved topline at the vamp that visually lengthens the leg … the curved vamp topline isn't random but calculated to reveal an ideal amount of foot so the leg looks longer … On inspection the vamp's curve matches exactly across both shoes")
- valebags.online — https://www.valebags.online/index.php?route=product/product&product_id=7647125 (Fifille 85mm: "Its décolleté and curved topline hug the foot with finesse")
- lxrynow.com — https://lxrynow.com/christian-louboutin-so-kate-review/ (opened page: "deep sculpted vamp", "uninterrupted curve between the heel, arch and pointed toe")

**What you learned:**
- The vamp edge is a **deep curved arc**, not a straight diagonal and not a shallow scoop: the topline sweeps down from the quarter in a continuous curve to its lowest point near the toe box, then rises to the point. Retailer language converges on "curved topline", "deep décolleté", "deep, low-cut vamp".
- The curve is functional and calculated, not decorative: Alaia's note says the curved topline "isn't random but calculated to reveal an ideal amount of foot so the leg looks longer", and the Fifille note says the curved topline "hugs the foot with finesse". A straight or flat vamp edge reads as a different, plainer shoe and hides the arch line.
- The curve must match exactly across both shoes (Alaia inspection note) — this ties item 47 to item 43 (asymmetry): a different arc depth left vs right is a visible defect.
- Distinguish from the Hot Chick scallop: the Hot Chick topline is scalloped/hand-stitched with a V-notch at the heel; the So Kate target topline is a smooth deep curve without scallops (see item 46 — do not leak the scallop).

**What should change in the prompt / anatomy:**
- Replace/augment "deep curved vamp" with the arc geometry: "vamp topline is one smooth deep curved arc, sweeping low from the quarter down toward the toe box in a continuous curve, no straight edge, no shallow scoop, no scallop, no kink; the curve hugs the foot and reveals the arch line".
- Add the symmetry tie-in: "the same deep curve on both shoes, matching exactly".
- Checklist addition: in side profile, trace the topline — reject if it is straight, flat, kinked, or shallow (covering the toe knuckles, see item 45); reject if it is scalloped (wrong model).
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (neimanmarcus + libascollective Hot Chick curved/scalloped topline + swagyofashion Alaia curved topline + valebags Fifille curved topline + lxrynow deep sculpted vamp all agree the topline is a deep curve).

---

## 48 — Vamp too loose (foot slides out) or too tight (digs into instep)

**Sources:**
- shoeexpres.com — https://shoeexpres.com/how-should-a-pair-of-pumps-fit/ ("A well-fitting pump holds your foot firmly at three points: the heel, the arch, and the ball … Zone 3: The Instep and Vamp — The vamp is the fabric covering the top of your foot. If it gapes open, your foot slides forward with every step. If it cuts in, circulation suffers. A correct vamp kisses the instep without a visible ridge of skin bulging over it … Heel hold: no more than 1/4 inch of lift when you walk … Side fit: leather or fabric sits flush against the foot without bulging or digging")
- heelsman.com — https://heelsman.com/heels-slipping-off-feet/ ("If your foot slides forward inside a high heel, the heel may seem loose even when the overall length is reasonable … If the toes are cramped while the heel is slipping, you have a shape mismatch, not necessarily an oversized shoe")
- foot.it.com — https://foot.it.com/how-to-stop-heel-slip-in-shoes ("The American Academy of Orthopaedic Surgeons notes that a loose vamp can let the heel escape while an overly tight one can cause pain or numbness … The shoe should hug the midfoot without pressure, tingling or a visible bulge. A secure instep keeps the foot back")
- tacticalgearguy.com — https://tacticalgearguy.com/find-right-fit-size-pumps/ ("A pump that needs your toes to grip is a slip risk … Walk a few steps … A pump that pinches at the forefoot or slips at the heel is the wrong size … Heel hold: Firm counter grips the heel without rubbing — reject if heel lifts or slips as you walk")
- lxrynow.com — https://lxrynow.com/christian-louboutin-so-kate-review/ (opened page: "The heel should remain secure without excessive gripping from the toes … Sizing up … does not fundamentally widen the pointed toe box. Going too large can also allow the heel to slip, making the 120 mm pitch less stable … Gel forefoot cushions … take up space inside an already narrow shoe. Heel grips can help with slipping, although incorrect placement may push the foot further forward")

**What you learned:**
- The vamp is the retention device on a strapless pump: there is no strap, so fit lives or dies at the vamp + heel counter. Two opposite failures: **too loose** — vamp gapes open, foot slides forward with every step, heel lifts more than ¼ inch, toes jam into the point (linking to item 44) and the heel cup empties; **too tight** — vamp cuts into the instep, skin bulges in a visible ridge over the edge, circulation suffers, pain/numbness.
- The correct state has a visible test: the vamp "kisses the instep" — leather sits flush against the foot, no gap and no bulging ridge of skin over the edge; heel lift ≤¼ inch; toes do not need to grip/claw to keep the shoe on.
- At 120 mm with no platform the slide is worse: the steep pitch already pushes weight forward onto the ball, so a loose vamp fails faster than on a low heel; sizing up to fix tightness makes the slide worse (lxrynow), so the fix is vamp shape, not size.

**What should change in the prompt / anatomy:**
- Add the fit test to the anatomy notes and checklist: "vamp sits flush against the instep, kissing it with no gap and no ridge of skin bulging over the edge; heel seated firmly in the counter with no lift; foot does not slide forward, toes do not claw to hold the shoe on".
- Add negatives: "vamp not gaping open, not standing away from the foot, not cutting into the instep, no skin bulging over the topline, heel not lifting out of the counter".
- Checklist addition: reject if a visible gap shows between vamp and instep (too loose) or a ridge of skin bulges over the vamp edge (too tight); reject if the foot has slid forward so the toes crowd the peep (see items 44, 45).
- Heel stays 120 mm; the steep 120 mm pitch is exactly why vamp fit matters — do not lower the heel to fix the fit.

**Verification status: two-source verified** (shoeexpres five-zone fit guide + foot.it/AAOS loose-vs-tight vamp rule + heelsman + tacticalgearguy + lxrynow So Kate fit section all agree on the gape-vs-cut-in test and the ≤¼-inch heel-lift limit).

---

## 49 — Vamp vs toe box confused, keep them distinct

**Sources:**
- api.amu.ac.in — https://api.amu.ac.in/storage/file/study_material/1756728957_10503.pdf ("The Anatomy of Shoe": "Vamp: The vamp covers the top (dorsal) of the foot (includes the tongue piece) and superior aspects over the toes … Toe Cap … The toe box refers to the roofed area over and around the part of the shoe that covers the toes. The function of the toe box is to retain the shape of the forefoot and allow room for the toes. The height and width of the toe box is dictated by shape of the last … Throat: The central part of the vamp just proximal to the toe box. The throat is formed by the seam joining the vamp to the quarter i.e. throat-line")
- bespokeunit.com — https://bespokeunit.com/shoes/anatomy/ ("The vamp is the section of the upper that covers the forefoot, extending from the toe area back to the lacing system … The Toe Box is the area of the shoe in which the toes reside. It contains an internal stiffener (sometimes called a 'toe puff') that provides structure and protects the toes")
- ludic.life — https://ludic.life/blogs/footwear/parts-of-a-shoe ("Vamp: Front/top of upper — Covers the toes and instep … Toe Box: Front interior — Provides space and protection for the toes … The toe box refers to the area of the shoe where the toes sit … A toe puff is a structural reinforcement … Unlike the toe box, it is a construction component rather than simply the space around the toes")
- chinashoe.cc — https://www.chinashoe.cc/knowledge/anatomy-construction/ ("Toe Box: The front cap that shapes and protects the toes. Reinforced with a toe puff in formal shoes … Vamp: The middle section of the upper covering the instep")
- 3dfootwearacademy.com — https://staging.3dfootwearacademy.com/en/glossary ("Toe box: the reinforcement at the tip of the shoe that protects the toes and preserves its shape … Vamp: the front part of the upper that covers the toes and instep")

**What you learned:**
- The confusion is real because the two parts overlap in plain language: the vamp is the **outer upper panel** covering the top of the foot from the toe area back over the instep to the throat (the seam line where vamp meets quarter); the toe box is the **front interior space + its stiffener (toe puff)** — the roofed area where the toes actually sit, whose height/width come from the last.
- Clean way to keep them distinct: **vamp = what you see on top** (the leather panel, its topline curve, its depth — items 45, 47, 48 are all vamp properties); **toe box = the space and shape at the front** (the point shape, its length, its internal room for the toes — items 41, 42, 44 are all toe-box properties). The peep opening sits at the boundary: it is cut into the vamp at the front of the toe box.
- Generator confusion shows as: the "vamp" drawn as a separate cap over the toes with a seam across the forefoot (that seam would be a toe-cap seam, not a vamp); or the toe box drawn as if it were the whole vamp, so the point shape and the vamp depth change together when only one should change.

**What should change in the prompt / anatomy:**
- Add a definitions box to heel-anatomy.md: "Vamp — the upper panel over the top of the foot and instep, from the toe area back to the throat-line; its properties are depth (toe cleavage), arc (curved topline) and fit (flush on the instep). Toe box — the front interior space where the toes sit, plus its stiffener; its properties are point shape, point length and internal room. Change one without changing the other: deepening the vamp must not lengthen the point; sharpening the point must not raise the vamp."
- Prompt wording: name them separately — "deep curved vamp" for the top panel and "narrow tapered toe box ending in a sharp point" for the front — never use "vamp" to mean the toe tip or "toe box" to mean the instep covering.
- Checklist addition: when a check fails, name which part failed (vamp depth vs toe-box shape) and change only that part's wording next iteration.
- Heel stays 120 mm; no change to heel wording.

**Verification status: two-source verified** (AMU anatomy + bespokeunit + ludic.life + chinashoe.cc + 3dfootwearacademy glossary all give the same vamp-vs-toe-box split: vamp = upper panel over instep, toe box = front space/stiffener where toes sit).

---

## 50 — Square / round / almond / pointed toes mixed up, separate by kind

**Sources:**
- shoebidooshoes.com — https://www.shoebidooshoes.com/en/blogs/high-heel-hub/high-heel-toe-shapes-explained/ ("Classic pointed toe … creates a long, clean line … A well-known example is the Louboutin So Kate … Round-toe heels … keep to the natural shape of your foot … more room … more casual … Square-toe heels … flat, straight front … more structured, chunky look … more room in the toe box … Almond toe, also called oval toe, sits between pointed and round … more space in the toe box without losing the classic pump silhouette … Extreme pointed toe … noticeably longer tip that extends well beyond the toes")
- auravia.com.cn — https://www.auravia.com.cn/topics/what-are-almond-toe-boots-last-shapes-from-round-to-pointed ("Round toe: toe box follows the natural curve of the forefoot and finishes in a broad, continuous arc. Width at the tip is close to the width at the ball … Almond toe: lengthens slightly and narrows toward the front, but the tip remains curved … never resolves into a straight, sharp line … Square toe: ends in a flat, roughly horizontal edge across the front. Width at the tip stays closer to the ball width … reads as boxy rather than tapered … Pointed toe: tapers continuously to a narrow tip, so the outline converges toward a point. Elongation is the defining feature, and the tip is visibly narrower than in almond … Toe shape is set by the last, not by the upper pattern or seam layout")
- maisontoufet.com — https://www.maisontoufet.com/en/escarpins-femme-guide/ ("The pointed toe elongates the foot and slims the silhouette; it is the most formal shape … a well-defined pointed toe extends beyond the toes without squeezing them. The almond-shaped toe, which is slightly tapered but rounded at the tip, is the most common compromise … A rounded toe provides the most space and creates a softer, sometimes more casual look. The square toe … has a bold look … but it makes the foot appear shorter")
- shoegazing.com — https://shoegazing.com/2016/10/23/guide-toe-shapes/ ("Classic round … soft, rounded but quite roomy … Almond toe … just like a classic round toe, only slightly more pointed … resembles the shape of an almond … Pointy toe: the narrowest and most acute toe shape. The toe tapers sharply towards the end … a pointy toe is always also relatively elongated since to make room for the toes you must drag out the narrowest part … Soft square … two slightly sharped edges and a tip between those who are still rounded but straighter … Square toe … sharper square shape, also with a straighter front")
- Image-search, query "square toe round toe almond toe pointed toe comparison heels" — infographic "TOE SHAPES": Point / Tapered / Almond / Square / Round / Peep as six labelled categories; Chinese infographic classifying by toe shape: 杏仁头 almond / 圆头 round / 尖头 pointed / 方头 square / 露趾 open toe.

**What you learned:**
- Four kinds, one test each, all set by the **last**, not by the upper or seams:
  - **Pointed:** outline tapers continuously to a narrow tip converging to a point; elongation is the defining feature; tip visibly narrower than almond; most formal; narrowest fit. Target kind for this project. Sub-kind to avoid: extreme pointed / winkle-picker, where the tip extends well beyond the toes (see item 42).
  - **Almond (oval):** between pointed and round; slightly elongated, tapers toward the front, but the tip stays curved and never resolves into a straight sharp line. The most common generator slip: a "pointed" toe that is actually almond because the tip is rounded.
  - **Round:** broad continuous arc, tip width close to ball width, follows the natural forefoot curve; most room, most casual.
  - **Square:** flat, roughly horizontal front edge; tip width stays close to ball width; boxy, structured, chunky; pairs with block/sculptural heels (Bottega Veneta rule, already in heel-anatomy.md), never with the needle stiletto target here.
- The peep toe is a separate axis (an opening), not a fifth toe shape: a pointed peep toe is still a pointed toe with a small opening cut in it.

**What should change in the prompt / anatomy:**
- Add a four-row identification table to heel-anatomy.md (kind / tip outline / tip width vs ball / elongation / fit) using the definitions above, and a one-line kind tag that must appear in every prompt: "toe kind: pointed (not almond, not round, not square)".
- Add the almond negative, the most common confusion: "tip comes to a sharp point, not a rounded almond curve".
- Checklist addition: name the toe kind visible in the image before judging it — reject if the kind is not pointed; if it is almond, round or square, the fix is the last/kind wording, not more sharpening adjectives on the wrong kind.
- Heel stays 120 mm for the pointed target; note that square toes in current lines pair with block heels, so a square toe + needle 120 mm stiletto is a mixed-kind error.

**Verification status: two-source verified** (shoebidoo + auravia + maisontoufet + shoegazing + two image-search infographics all give the same four-kind split with the same definitions; pointed = So Kate example corroborated by shoebidoo and lxrynow).

---

## Batch summary for the coordinator (merge notes)

- Items 41–50 are all **two-source verified**; no single-source-flagged items in this batch.
- Cross-cutting prompt additions proposed (coordinator to merge, do not edit skill files here):
  1. Toe: "elongated needle sharp pointed toe, tapers in straight lines to a single sharp point, tip extends about one inch beyond the toes, tip level with the sole, flat on the ground, not curled up (banana), not hooked down (beak), not a winkle-picker empty needle; toe kind: pointed, not almond, not round, not square".
  2. Toe box interior: "toes lie flat and straight in the wide ball area, never squeezed into the point; the sharp tip is empty space; about 1 cm between longest toe and the end of the shoe".
  3. Pair: "both shoes identical mirror images from the same last: same toe length, point sharpness, vamp depth, peep size, and 120 mm heel on both feet".
  4. Vamp: "plain uninterrupted black patent vamp, no zip, no bow, no buckle, no decorative seam across the vamp; only fine stitching along the curved topline; topline is one smooth deep curved arc sweeping low toward the toe box, no straight edge, no shallow scoop, no scallop; deep V / décolleté exposing base and knuckles of first two toes; vamp sits flush on the instep, kissing it with no gap and no skin bulging over the edge; heel seated firmly, lift ≤¼ inch".
  5. Definitions box: vamp = upper panel over instep (depth/arc/fit); toe box = front interior space + stiffener (point shape/length/room); change one without changing the other.
- Hard rule restated: heel ≥120 mm in every template and checklist; no item in this batch lowers it.
- Open gaps / follow-ups: (a) no measured mm figure for the So Kate point length beyond "about an inch" — still a visual proportion, not a factory spec; (b) item 42 banana/beak mechanisms are from shoemaking sources (lasting over-pull, toe spring), not from a Louboutin spec — flagged as mechanism-level, not model-level; (c) item 43's 2 mm quarter-height QC threshold (lrshoe.com) was noted but not adopted as a generation check — it is a factory tolerance, not an image check.
