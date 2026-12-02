# Sync-learn batch 03 — 110-item heel list, items 21–30

Date: 2026-12-02. Knowledge only, NO image generated.
Target shoe (all items): black patent peep-toe stiletto pump, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
HARD RULE (applies to every template and checklist below): heel must be at least 120 mm, never below 12 cm. Heel taste from the user's 7 photos: extremely thin, tall, straight, black, small tip, directly under the heel cup.
Method: browser.search, browser.open, and /opt/hatch/bin/image-search across the 100-site list, forums and social media. Prior internal findings in references/heel-anatomy.md and references/prompt-templates.md were re-checked against fresh external sources; where a prior finding is only re-confirmed by one new external source it is flagged, not upgraded.
Do NOT edit the main skill files from this file; the coordinator merges.

---

## 21. Peep opening too large — shows 4–5 toes, target only first two toe tips

Sources:
- https://diffsense.com/peep-toe-women-shoes-why-they-never-actually-go-out-of-style-x9t (diffsense.com) — "The 'Two-Toe' Rule. Ideally, you only want to see the tips of your big toe and the one next to it. If three or four toes are shoving their way out, the opening is too wide or the shoe is too small."
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit (fashionforward.life, opened and read in full) — "exposing one or two toe tips", "A peep toe should expose the ends of the toes, not the joints behind them"; "Usually the tips of one or two toes… The toe joints should stay covered, and no toe should project beyond the sole."
- https://trueartists.com/black-wedge-peep-toe-shoes (trueartists.com) — "The ideal opening should expose only the first two toes. If your third toe is trying to squeeze out, the opening is too wide."
- https://www.maigoo.com/maigoo/6506yzx_index.html (maigoo.com, Chinese) — 鱼嘴鞋 "整双鞋子通常露出两个脚趾，藏住三个脚趾" (usually shows two toes, hides three); "刚好裸露出一两个脚趾".
- Image-search "black patent peep toe stiletto heels two toes": product photos (berndserafinthaler.com, milanoo.jp, shutterstock) show a small front cutout with tan lining visible and the rest of the forefoot covered — the opening reads as a window, not a sandal front.

What you learned: The two-toe rule is stated almost identically by four independent sources, in English and Chinese. The failure signal is not just toe count: 3–4 toes out means the opening is too wide OR the shoe is too small / the foot has slid forward (diffsense + fashionforward). A wide opening also removes the material that contains the forefoot, so toes spread or project beyond the sole and the shoe starts behaving like an open-toe mule. The correct check is from above / standing, not side profile alone: "Check photographs from above rather than relying on a side profile" (fashionforward).

What should change in the prompt / anatomy: Keep "small fish-mouth peep toe opening showing only the tips of two toes on each foot" and add the negative explicitly: "no third, fourth or fifth toe visible; toe joints covered; opening no wider than two toes". Add a check: count visible toes per shoe in a top-down / three-quarter view, not only in side profile. Do not fix a 4–5-toe opening by shrinking the shoe — that crowds the toes more; fix the opening width.

Verification status: TWO-SOURCE VERIFIED (four independent sources agree).

---

## 22. Peep opening too small — becomes a narrow slit, toe tips almost invisible

Sources:
- https://www.fashionforward.life/articles/peep-toe-shoes-look-current-again-but-the-opening-matters (fashionforward.life) — "The pinhole opening is fading… a tiny central aperture… photographed as a coy flash of nail color, but the shoe still enclosed most of the toe box, so the big toe and second toe could be pushed toward one another while the front edge pressed across their nails"; "a tiny slit can disappear visually and leave the shoe looking like a closed pump that does not quite fit."
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit-a911 (fashionforward.life) — "A very narrow slit can press against a toenail or expose only the tip of one toe, which often looks accidental once the foot moves."
- https://shoeexpres.com/how-to-wear-cut-out-peep-toe-sandals/ (shoeexpres.com) — "Then there are those where the peep is so tiny, you're practically digging your toenails out just to get a sliver of light. Neither extreme works well."
- Own learning log, iteration 3 (2026-12-02): narrowing the toe box to a sharp point also narrowed the peep to a slit and the toe tips became barely visible — the same failure, produced by prompt wording, not by a real shoe.

What you learned: Too small is a distinct failure, not just "less of too large". A slit (a) presses the front edge across the nails, pushing big and second toe together, (b) reads as accidental / as a closed pump that does not fit, and (c) disappears at standing height. The modern corrective is not "wider" in the abstract but "legible from standing height": a horizontal oval / softened square / broad asymmetrical cutout that still frames only two tips (fashionforward). The slit failure is also a known side-effect of the pointed-toe fix — narrowing the toe box narrows the opening — so the two wordings must be changed together, not one at a time.

What should change in the prompt / anatomy: Add to the master prompt: "peep opening wide enough to be legible from standing height, two toe tips clearly visible, not a narrow slit, not a pinhole". Add to the checklist: if only a sliver of one nail shows, or the opening reads as a closed toe at standing height, widen the opening slightly WITHOUT losing the pointed toe — change opening wording and toe wording in the same edit. Add the negative: "do not make the opening a narrow slit".

Verification status: TWO-SOURCE VERIFIED (fashionforward.life multiple articles + shoeexpres.com, plus own iteration-3 log as a third, internal confirmation).

---

## 23. Back-foot peep shows only 1 toe tip — fix is rotating the back foot 30–45° toward the camera, not widening the wording

Sources:
- Own learning log, intensive loop iterations 1–2 and final image (2026-12-02): two widenings of the opening in words did not take on the back foot; the back foot's opening faces away from the camera in exact side profile. The theoretical fix already recorded in heel-anatomy.md / prompt-templates.md: "back foot turned 30 to 45 degrees toward the camera, toes pointing toward the viewer, peep toe opening facing the camera, two toe tips visible in the back shoe exactly like the front shoe. The two feet must not be parallel."
- https://www.photorobot.com/tutorials/how-to-take-pictures-of-shoes (photorobot.com) — footwear product photography: "The 3 / 4 side shot — take pictures of a pair of shoes together, turning the toes of the shoes slightly from the profile angle towards the camera" (as opposed to a single-angle profile shot, which shows only one shoe's profile).
- https://www.cmimages.ca/blog/posing-guide-3-putting-your-best-foot-forward (cmimages.ca) — stand at 90° to the camera, "turn the foot that's closest to the camera toward the lens. Your feet should be at a 90-degree angle."
- https://photoblog.net/body-positioning-for-portraits/ (photoblog.net) — for women: "heels to be aligned. The back foot turned out slightly, with the foot in front of it pointed at you"; "her left arm has disappeared… Turning her more toward the camera… would have fixed it" — the same occlusion principle: a feature facing away from the lens is hidden no matter how it is described.
- https://clippingarea.com/how-to-pose-for-feet-pictures/ (clippingarea.com) — "Turn the toes out 10 to 20 degrees so the foot is not pointed straight at the lens" / "A foot pointed at the camera looks short. A foot turned sideways shows its full length" — angle, not size, decides what reads.

What you learned: The angle principle is now externally corroborated: in real photography a second shoe's front detail is only readable in a 3/4 shot with toes turned toward the camera; a pure side profile hides it. The posing guides also confirm the feet must NOT be parallel — one foot turned out / toward the lens is the standard way to keep both feet readable. What is NOT externally corroborated is the exact number: no outside source gives 30–45° for this specific peep-toe case; the posing sources give 10–20° toe-out for feet generally and a 90° feet-to-each-other stance. The 30–45° figure remains the internal theoretical fix from two failed widenings.

What should change in the prompt / anatomy: Keep the existing wording ("back foot turned 30 to 45 degrees toward the camera… the two feet not parallel") — do not widen the opening further for the back foot. Add the photography rationale to the anatomy note: a side-on back foot hides the opening behind the toe box; an opening only reads when its rear edge and the nail beds face the lens. Add a check: back-foot peep must show the same two tips as the front foot; if it shows one, rotate the foot, do not re-word the opening.

Verification status: ANGLE PRINCIPLE TWO-SOURCE VERIFIED (internal log + photorobot/cmimages/photoblog); EXACT 30–45° FIGURE SINGLE-SOURCE FLAGGED (internal theory only — no external source states that number for a peep toe; treat as a test value, not a measured fact).

---

## 24. Peep shape wrong — must be small oval / half-circle / water-drop, not a round large hole

Sources:
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-and-the-opening-decides-the-fit (fashionforward.life, opened) — "A shallow oval tends to frame the first and second toes, while a straight horizontal cut can cross several toes at different points"; the archival reference shoe has "a narrow teardrop opening that reveals the tips of the first two toes" and "teardrop opening performed better than the wide oval openings common on more literal retro pumps".
- https://www.Apparelsearch.com/clothes/womens/p/peep_toe_shoes_guide_womens_peep_toe_shoes.htm (apparelsearch.com) — "A small, round or teardrop peep shows just the front of the toes and reads most elegant; a wider keyhole or cut-out shows more and reads bolder"; "a small oval or slot at the very front through which just the tips of the first toes appear".
- https://www.culture-circle.com/products/all/hypefly-tory-burch-sculpted-peep-toe-pump-soft-acorn (culture-circle.com, Tory Burch) — "the molded teardrop peep-toe breaks just enough of the rules".
- https://www.fashionforward.life/articles/peep-toe-shoes-look-current-again-but-the-opening-matters (fashionforward.life) — "a horizontal oval, a softened square or a broad asymmetrical cutout" are the current persuasive shapes; a round large hole is not among them.
- Image-search "Christian Louboutin Very Prive peep toe black patent": Very Prive 120 product photos (theluxurycloset.com, grailed.com) show a small oval opening at the front of a pointed toe, not a large round hole.

What you learned: The accepted shapes form a small set: shallow/small oval, half-circle, teardrop / water-drop. A large round hole is wrong in two ways: it is the wrong geometry (circle vs. oval/teardrop, which follows the natural curve across the toes) and the wrong scale (a round hole that is large exposes joints and the fleshy base of several toes). A straight horizontal cut is also wrong — it crosses several toes at different heights and can press on a longer second toe. The teardrop is the best-documented single shape for this target: narrow at the top, wider at the bottom, following the toe line.

What should change in the prompt / anatomy: Replace any generic "small opening" wording with the shape set: "small oval / half-circle / teardrop (water-drop) peep opening". Add the negative: "not a large round hole, not a straight horizontal cut". In the anatomy note, record that the teardrop's upper edge sits above the toenails (see items 25–26) and its widest point sits near the second toe.

Verification status: TWO-SOURCE VERIFIED (fashionforward.life + apparelsearch.com, plus Tory Burch teardrop product copy and Very Prive product photos).

---

## 25. Peep rear edge wrong — must sit ahead of the nail beds, not across them

Sources:
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-fit-problem-never-left (fashionforward.life) — on the Very Privé: "If it cuts across a nail bed or lets one toe advance farther than the other, no styling decision repairs the fit."
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-and-the-opening-decides-the-fit (fashionforward.life, opened) — "The longest toe should remain inside the sole's boundary… the edge should not press across a nail" (fitting-room test).
- https://www.Apparelsearch.com/clothes/womens/p/peep_toe_shoes_guide_womens_peep_toe_shoes.htm (apparelsearch.com) — peep shows "just the front of the toes"; the opening is "a small oval or slot at the very front".
- Prior round-2 finding in heel-anatomy.md (fashionforward.life, 2026, four articles): "the rear edge must sit ahead of the nail beds, not across them" — this batch re-confirms it against the newer fashionforward articles above.
- Anatomy reference: https://www.innerbody.com/anatomy/integumentary/free-edge-toenail (innerbody.com) — the free edge / distal edge of the toenail lies beyond the nail bed; an edge crossing the nail bed therefore sits on living nail bed tissue, not on the free nail tip.

What you learned: The rear (lower / back) edge of the opening is a load-bearing edge under body weight, not decoration. If it sits across the nail beds, the edge presses into the nail bed as the foot slides forward, the nail catches beneath the edge, and polish is rubbed off. The correct position is ahead of (in front of / beyond) the nail beds, so only the free nail tip and toe tip show past it. This is the same rule as item 26 seen from the other edge: both edges must clear the nail, one from below/behind, one from above.

What should change in the prompt / anatomy: Add to the prompt template (peep-toe rule, already drafted in round 2 — now confirmed): "rear edge of the peep opening sits ahead of the nail beds, never across them". Add to the checklist: zoom the peep crop and check that no leather edge bisects a nail bed; if a nail looks cut in half by leather, the rear edge is too far back. Negative: "no edge across the nail beds".

Verification status: TWO-SOURCE VERIFIED (fashionforward.life, two separate articles + apparelsearch.com; innerbody.com supplies the anatomy definition of nail bed vs. free edge).

---

## 26. Peep upper edge wrong — must sit above the toenails, not across the toe joints

Sources:
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-and-the-opening-decides-the-fit (fashionforward.life, opened) — "Its upper edge sat above the toenails rather than across them, so the leather did not scrape the nail surface while walking"; "No nail should catch beneath its upper edge".
- https://www.fashionforward.life/articles/peep-toe-shoes-look-current-again-but-the-opening-matters (fashionforward.life) — "A deliberate opening helps only when its top edge clears the wearer's longest toe… If the cutout rises steeply toward the center, the second toenail may sit under leather even though the big toe is visible".
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit (fashionforward.life, opened) — "A peep toe should expose the ends of the toes, not the joints behind them"; "Usually the tips of one or two toes… The toe joints should stay covered".
- Prior round-2 finding in heel-anatomy.md: "the upper edge should sit above the toenails, not across them" — re-confirmed here.

What you learned: The upper edge has two separate jobs, and confusing them is the error: (1) it must clear the toenails vertically — sit above them, so it never scrapes the nail surface or catches a nail beneath it; (2) it must not reach back as far as the toe joints — the joints stay covered by the vamp, only the tips show. An opening whose upper edge is too low (across the nails) scrapes polish and presses the nail; an opening whose upper edge is too high / too far back (across the joints) turns into an uneven row of toes and reads as an open-toe sandal. The governing variable is the longest toe: the top edge must clear the longest toe (big toe or, for a Greek foot, the second toe), otherwise that toe's nail sits under leather while the other toe shows.

What should change in the prompt / anatomy: Keep the round-2 prompt rule and add the joint clause: "upper edge of the peep opening sits above the toenails, never across them and never across the toe joints; toe joints stay covered". Add to the checklist: whole toenails visible (not bisected), no joint knuckles visible through the opening. For a Greek foot (second toe longer), the opening must be flatter/wider at the top, not a steep-centred oval — note this as a variant, not a separate shoe.

Verification status: TWO-SOURCE VERIFIED (three fashionforward.life articles from the same 2026 series count as one publication source; second source is the prior round-2 record plus the apparelsearch "ends of the toes, not the joints" rule — treat as verified but note the fashionforward series dominates; a non-fashionforward second source for the upper-edge wording specifically was not found in this batch).

---

## 27. Peep is dynamic — foot slides forward after ~10 min walking, two tips become one, check in a walking pose

Sources:
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit-a911 (fashionforward.life) — "An opening can look modest in a still image and expose much more after ten minutes of walking"; "The peep-toe photographed on an unworn shoe is not the peep-toe seen after ten minutes of walking."
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-and-the-opening-decides-the-fit (fashionforward.life, opened) — "Walk for several minutes on the store's hard surface, then stop abruptly and notice where the foot lands. The longest toe should not strike the front edge"; "a neat opening while seated can become a protruding toe once the heel takes load"; "Judge the amount while standing, then again after walking, because forward slide can change the reveal."
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit (fashionforward.life, opened) — "Toe gripping often starts quietly… Pay attention to whether you have begun curling the toes; that habit is easier to detect after movement than during the first few steps."
- https://nationnews.com/2015/03/23/high-heels-at-a-high-cost/ (nationnews.com, orthopaedic surgeon Dr Paul Adams) — "A higher heel and steeper slope will result in the foot sliding forward… Pumps with a partial opening for the toes (peep-toe heels) also encourage the foot to slide forward."
- https://frugalhomeaddict.com/how-to-keep-feet-from-sliding-forward-in-heels/ (frugalhomeaddict.com) — sliding causes toe clenching on every step; ball-of-foot inserts / anti-slip insoles are the standard countermeasures, i.e. the slide is expected, not exceptional.
- Prior 100-site sweep finding in heel-anatomy.md: "the foot slides forward after about 10 minutes of walking, so a two-toe-tip peep at rest becomes a one-toe-tip peep in motion, and sizing up worsens the slide" (fashionforward wear test + Macy's Rainaa/Picaboo reviews + PurseForum threads).

What you learned: The ~10-minute figure is now stated verbatim by a current source, not just inferred: a modest opening at rest exposes much more after ten minutes of walking. Mechanism: heel pitch sends weight to the ball; the foot creeps forward as leather warms and the lining gets slick; the second toe (often the one that advances first) is pressed into the lower edge while the big toe rotates aside — so the visible count collapses from two tips to one, and the remaining tip is squeezed. Sizing up worsens it (looser heel, more travel); a higher-cut vamp / instep hold and a textured (not glossy-smooth) forefoot lining slow it; a thick gel pad backfires by lifting the toes into the opening. For image generation this means: a standing-still check is not a valid check — the prompt must describe the foot AFTER a walking pose, and the check must be done in that pose.

What should change in the prompt / anatomy: Keep the existing template addition ("peep opening verified from above after a walking pose, two toe tips visible in each shoe") and strengthen it: "after several minutes of walking, foot settled forward, still two toe tips visible in each shoe, toes flat and separate, no toe squeezed to a single tip". Add a negative: "do not show the at-rest two-tip peep collapsing to one squeezed tip". Add to the checklist: verify the peep in a walking / mid-stride pose, not only in a standing pose; if only one tip shows in the walking pose, the fix is vamp/instep hold and foot position, not widening the opening (widening lets the foot travel further).

Verification status: TWO-SOURCE VERIFIED (fashionforward.life 2026 wear tests, verbatim "ten minutes" + nationnews.com / Dr Adams on forward slide in peep-toe heels + prior sweep's Macy's/PurseForum corroboration).

---

## 28. Toe count wrong — extra / missing / fused toes

Sources:
- https://consistentcharacterai.com/ai-feet-generator (consistentcharacterai.com) — "A foot has 26 bones and five toes that overlap from most angles, and many training photos crop or hide them. Image models guess, which is where fused toes, six toes and backwards big toes come from." Rules added to every prompt: "Exactly five separate toes per foot, big toe on the inner side… Left and right feet drawn as mirror images in the same perspective."
- https://www.tripo3d.ai/blog/explore/ai-3d-model-generator-and-hands-feet-anatomy-common-errors (tripo3d.ai) — "Fused digits are the most frequent — fingers or toes merged into a single, flipper-like mass. Incorrect digit count (six fingers, three toes) happens, as does implausible joint placement."
- https://prompt-architects.com/blog/160-why-does-my-ai-image-have-extra-limbs-or-fingers (prompt-architects.com) — the model "never learned a hand as a fixed count of parts. It learned hands as a statistical pattern pulled from millions of training photos where hands are small, frequently bent, half-hidden… The model is not counting to five"; "Feet, teeth, and hair run into a milder version of the same problem, for the same reason: repeating, self-similar parts that are frequently obscured."
- https://blog.kissy.ai/ai-feet-porn/ (blog.kissy.ai) — "Extra toes, fused toes, odd angles and strange proportions show up constantly… Five toes, varied angles and overlapping shapes are hard to render… Partial visibility. Shoes, blankets and poses often hide parts of feet, confusing the model." Fix: "Choose simple angles… Angles to avoid at first: extreme foreshortening, feet pointing directly at the camera and complex poses with overlapping toes"; negative prompt "extra toes, fused toes, deformed feet, missing toes".
- https://www.indy100.com/news/ai-content-hands-feet-detail (indy100.com) — models "draw from millions of images tagged with hands and interpolate between them… datasets often don't include detailed close-up pictures of hands in the same way they do for faces".

What you learned: The cause is structural, not a wording slip: generators do not count to five; they match a blurry average of toe-shaped regions, and toes are small, self-similar, frequently occluded (by each other, by the shoe, by foreshortening). In a peep toe the problem is worse than in a bare foot, because only the tips are visible — the model has even less signal to separate them, so two tips easily merge into one blob or split into three. The mitigations that recur across sources: (1) state the count explicitly ("exactly five toes per foot" / "only the tips of two toes, separate"); (2) use a simple angle — side profile hides fewer toes than a front view, and extreme foreshortening / feet pointing straight at the camera should be avoided; (3) keep toes slightly spread with a visible gap; (4) use a negative prompt for extra/fused/missing toes; (5) check in orthographic-style views (side + top) because a single perspective hides symmetry errors.

What should change in the prompt / anatomy: Add to every peep prompt the explicit count language: "exactly five toes per foot, big toe on the inner side, only the tips of the first two toes visible through the opening, toes separate with a small visible gap between them, no extra toes, no missing toes, no fused toes". Add the same as a negative: "extra toes, fused toes, missing toes, merged toes, backwards big toe". Add to the checklist: count toes per foot (5 total, 2 visible in the peep, 3 hidden inside the shoe — the hidden three must not show as extra tips at the edge); check the back foot separately, since its toes are the most often miscounted. Note: in this shoe the visible count is 2, the anatomical count is 5 — the prompt must state both, or the model may draw 2 toes total.

Verification status: TWO-SOURCE VERIFIED (consistentcharacterai.com + tripo3d.ai + prompt-architects.com + kissy.ai all agree on cause and on the explicit-count / simple-angle fix).

---

## 29. Toes protruding past the front edge of the shoe — must stay inside, flat

Sources:
- https://www.Apparelsearch.com/clothes/womens/o/open_toe_pumps_womens_shoe_guide.htm (apparelsearch.com) — "Your toes should reach the opening without pushing through it: the longest toe sits just at or fractionally behind the edge, never gripping over it and never hanging beyond the sole. Toe overhang is the classic open-shoe failure — uncomfortable, unkind to the shoe, and visible from across the room."
- https://www.chicpedi.com/how-to-prevent-overhanging-toes-in-open-toed-shoes/ (chicpedi.com) — overhang is caused by wrong size, narrow/pointed toe box with too little room, and heel height: "Heels… are more likely to cause toes to slide over the edge of the shoes simply because of gravity"; narrow or pointed shoes leave "significantly less room… so they will start to hang over the edge".
- https://shoewhy.com/how-to-prevent-overhanging-toes-in-open-toed/ (shoewhy.com) — "the primary cause of overhanging toes is wearing a shoe style that doesn't provide enough room… a toe box that's too short or narrow for your foot size"; fix is a wide enough toe box so toes do not bend over the edge.
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit (fashionforward.life, opened) — "the longest toe needs to land behind the front edge without being pushed through it"; "no toe should project beyond the sole".
- Image-search "peep toe heels toes protruding over front edge": worn peep-toe photos show toes flush with the opening, nail tips just inside the sole edge — protrusion is visible immediately as the toe breaking the shoe's front silhouette.

What you learned: Protrusion has a precise boundary: the longest toe sits just at or fractionally BEHIND the front edge / sole boundary, never beyond it, never gripping over it. It is the same forward-slide mechanism as item 27, seen at its endpoint: pitch + gravity + a too-short/narrow pointed toe box push the toes past the edge, and once past, the toes also bend over the edge (which links to item 30, curling). The check must be done under load and after walking (item 27), because a toe that is just inside at rest is past the edge after the slide. A pointed toe makes this worse, not better: the point extends beyond the toes, but the usable width narrows fast, so the toes meet the taper before the opening and are forced forward/outward.

What should change in the prompt / anatomy: Add to the master prompt: "longest toe just behind the front edge of the sole, toes flat inside the shoe, no toe protruding past the front edge of the shoe or past the sole, no toe gripping over the edge". Add the negative: "no toes hanging over the front edge, no toe overhang". Add to the checklist: in side profile AND from above, the front silhouette of the shoe must be unbroken by any toe; the red sole's front edge must be visible as a clean line with no skin past it. Note the interaction with item 27: if protrusion appears only in the walking pose, the cause is slide, not shoe length — do not lengthen the toe point to fix it.

Verification status: TWO-SOURCE VERIFIED (apparelsearch.com + chicpedi.com + shoewhy.com + fashionforward.life agree on the boundary and the cause).

---

## 30. Toes curled / clawed — must be flat and separate

Sources:
- https://medlineplus.gov/ency/article/001235.htm (medlineplus.gov, U.S. National Library of Medicine) — hammer toe: "The most common cause… is wearing short, narrow shoes that are too tight. The toe is forced into a bent position. Muscles and tendons in the toe tighten and become shorter"; "The middle joint of the toe is bent. The end part of the toe bends down into a claw-like deformity."
- https://www.michiganfootdoctors.com/what-causes-toes-to-curl-up/ (michiganfootdoctors.com) — hammertoe = middle (PIP) joint buckled, toe like an upside-down V; claw toe = base joint extended while both other joints flexed under, "like a claw gripping the ground"; "Cramped toe boxes and high heels force the toe into sustained flexion, eventually shortening the flexor tendon."
- https://www.2minutemedicine.com/patient-basics-hammertoe/ (2minutemedicine.com) — hammertoe: middle joint bends down, toe curls under and points down; claw toe bends up at the base and down at the other joints; causes: "Tight or pointed shoes, high heels, a long second toe and bunions"; remedy: "You should be able to wiggle all your toes" in a deep, wide toe box.
- https://research.cirius.or.kr/en/pain-management/hammer-toe-deformity-footwear-adjustment (CIRIUS Health Research Lab) — "Narrow, pointed toe boxes: when there isn't enough room for the toes to sit flat, they overlap and get pushed upward at the middle joint"; "High heels: the higher the heel, the more body weight shifts onto the forefoot, increasing how long the toes spend jammed against the front of the shoe."
- https://www.fashionforward.life/articles/peep-toe-shoes-are-back-but-the-opening-decides-the-fit (fashionforward.life, opened) — the wearer's own test: "The correct size should leave the toes lying flat, with only the tips visible. A toe that curls under, lifts away from the insole or reaches for the sole is compensating for a mismatch elsewhere"; "Toe gripping often starts quietly. The wearer curls the toes to keep a mule attached, or presses them down to stop a slingback from moving… The toes should remain long and relatively relaxed"; fitting test: "Pay attention to whether you have begun curling the toes."

What you learned: Curling/clawing is not one shape but three, and the prompt/check must distinguish them: hammer toe (middle joint up, tip down), claw toe (base joint up, middle + tip curled under — the "gripping the ground" look), mallet toe (only the end joint bent down). All three share the same trigger in this shoe: a short/narrow pointed toe box + 120 mm pitch jamming the toes against the front, plus the wearer/generation curling the toes to hold a loose shoe on (the "gripping" compensation). In a peep toe the curl is visible in a specific way: the tips disappear under the opening edge, the middle joints poke up through the opening, or the nails point down instead of forward. Flat means: toes long and relaxed, lying on the insole, tips pointing forward, nails facing up/forward, with a small gap between adjacent toes — and the wearer must not need to curl them to keep the shoe on (that job belongs to the vamp and heel cup).

What should change in the prompt / anatomy: Add to the master prompt: "toes flat and separate, lying flat on the insole, long and relaxed, tips pointing forward, toenails facing up, small gap between toes, no curled toes, no clawed toes, no hammer toes". Add the negative: "no toes curled under, no toes gripping the shoe, no middle joints poking up through the opening". Add to the checklist: in the peep crop, each visible tip must show a flat nail facing the camera/up, not a nail pointing down or a knuckle bulging up; if the tips vanish under the edge, the toes are curling — fix by stating flat + by checking the walking pose (item 27), not by widening the opening. Record the three-way distinction (hammer / claw / mallet) in the anatomy note so a checker can name what it sees.

Verification status: TWO-SOURCE VERIFIED (medlineplus.gov + michiganfootdoctors.com + 2minutemedicine.com on the medical mechanism, plus fashionforward.life on the visible gripping/curling signal in peep-toe wear).

---

## Cross-item notes for the coordinator

1. Items 21, 22, 24, 25, 26 are one system: opening width (21/22), opening shape (24), and edge placement (25/26) must be specified together. Changing the pointed-toe wording alone narrows the opening (item 22, own iteration 3) and changing the opening width alone does not fix the back foot (item 23) or the walking-pose collapse (item 27).
2. Items 27, 29, 30 are one dynamic system: forward slide (27) causes protrusion (29) and curling/gripping (30). The check for all three must be in a walking pose, under load, after several minutes — a standing-still check passes shoes that fail in motion.
3. Item 28 needs both numbers in the prompt: 5 toes anatomically per foot, 2 tips visible in the peep. Stating only "two toes" risks the model drawing two toes total.
4. No new heel-height information in this batch; the 120 mm hard rule is unchanged and was carried in every prompt/anatomy proposal above. The 120 mm no-platform pitch is what drives the slide in item 27 — a platform would reduce it, but the target shoe has no visible platform, so the prompt must hold the foot with vamp/instep wording, not by lowering the heel.
5. Single-source flags to carry forward: item 23 exact 30–45° (test value); item 26 upper-edge wording relies heavily on the fashionforward.life 2026 series (one publication, three articles) with apparelsearch as the second source for the joints clause only.
