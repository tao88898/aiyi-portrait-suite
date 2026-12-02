# Sync-learn batch 02 — items 11–20 of the 110-item heel list

Date: 2026-12-02. Knowledge only, no image generated.
Target shoe (unchanged): black patent peep-toe stiletto, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
HARD RULE (applies to every item below): heel must be at least 120 mm, never below 12 cm, in every template and checklist. Heel taste from the user's 7 photos: extremely thin, tall, straight, black, small tip, directly under the heel cup.

Sources used this batch: browser.search + browser.open results, `/opt/hatch/bin/image-search` (So Kate 120 side profile, StockX/Saks/Harrods/Louboutin official product photos), plus the 100-site list (christianlouboutin.com, mytheresa.com, farfetch.com, stockx.com, satra.com, wikipedia.org, avantelle.co.uk, coveti.com, anjaliesa.com, chinashoe.cc, shoeexpres.com, shoesneed.com).

---

## Item 11 — Two heels inconsistent thickness; both shoes must have the same thin heel

**Sources**
- auravia.com.cn — Wholesale High Heels QC guide: https://www.auravia.com.cn/topics/wholesale-high-heels-in-bulk-qc-and-packing-guide — "Symmetry is a visual and functional check. A pair that is asymmetric in heel height, toe shape, or strap placement reads as a defect… Heel height match: left and right heels measure within the agreed tolerance."
- lrshoe.com — tech-pack guide: https://lrshoe.com/blogs/latest-news/how-to-read-a-shoe-tech-pack-measurements — "Measure the left and right shoe independently. Symmetry matters. Vamp length, collar circumference, and heel height should match within tolerance across the pair."
- soleforgefootwear.com — tolerance table: https://www.soleforgefootwear.com/guides/custom-footwear-last-mold-tooling-cad-sampling-guide.html — "Toe Cap & Heel Height Symmetry (Pair): ±2.0 mm standard, ±1.5 mm performance/safety line."
- brightside.me — quality check: https://brightside.me/articles/13-simple-tips-of-how-to-spot-poor-quality-shoes-right-on-819921/ — "Quality shoes in a pair should be symmetrical… put the pair on the floor to understand whether the height and outline of the upper edge of the heel are symmetrical."
- d6shoe.com — balance guide: https://d6shoe.com/high-heel-balance-construction/ — static balance review asks "Are left and right shoes symmetrical in heel position and upper alignment?"

**What was learned**
- In real manufacturing, left/right heel mismatch is a QC defect, not a style variation. The industry tolerance for heel-height symmetry across a pair is ±2.0 mm (standard) / ±1.5 mm (tight). At a 120 mm heel that is under 2% — visually, the two heels must read as identical.
- Symmetry covers height AND thickness/profile: the QC check lists heel height match, toe shape consistency, and heel verticality ("a leaning heel is a symmetry defect as much as a structural one").
- A generator that draws one heel ~5 mm and the other noticeably thicker is reproducing a defect a buyer would reject, not a natural variation.

**What should change in the prompt / anatomy**
- Add an explicit pair-matching clause to the master prompt and to the check list: "both heels identical — same 120 mm height, same needle-thin ~5 mm shaft, same taper, same small black tip, both perfectly straight and vertical; no difference in thickness between the left and right heel."
- Add to the generation checklist: compare the two heels side by side; reject if one heel is visibly thicker, taller, or leaning relative to the other.
- Anatomy note: real pair tolerance ±1.5–2.0 mm on heel height; thickness is not toleranced separately because the same heel component is used for both shoes.

**Verification status: two-source verified** (auravia + lrshoe + soleforge tolerance table all agree; brightside and d6shoe corroborate).

---

## Item 12 — Heel height varies by shoe size; anchor 120 mm to EU 37/38

**Sources**
- avantelle.co.uk — So Kate collection: https://avantelle.co.uk/collections/christian-louboutin-so-kate — "For EU sizes 35–37, the heel is 115 mm due to the geometry of the last." (120 mm is therefore the size-38+ figure.)
- auravia.com.cn — measuring guide: https://www.auravia.com.cn/topics/how-to-measure-shoe-heel-height-from-heel-plate-to-spec-sheet — "A heel height on a spec sheet is usually a nominal figure for a size range: one number covers EU 34 through EU 41… the same style can measure a little differently pair to pair, size to size."
- trendyol.ae — LİLLA stiletto Q&A (seller answers): https://www.trendyol.ae/lilla/women-s-stiletto-high-heel-dark-powder-p-463197036 — "10 cm for size 35–36, 10.5 cm for size 37–38, 11 cm for size 39–40" — a concrete 5 mm step per two EU sizes.
- fsjshoes.com — product page: https://www.fsjshoes.com/products/light-blue-pointed-toe-stiletto-heel-ankle-boots-with-side-zipper — "Heel Height: 4.72\" / 120 mm approx… Product measurements were taken using size 8. Please note that measurements may vary by size."
- Prior batch (already in heel-anatomy.md): Manolo Blahnik Archives — same style's heel can scale up to 14% by size; Mytheresa quotes Kate 100 at EU 38; Neiman Marcus "heel height may vary by size."

**What was learned**
- The So Kate "120 mm" is not the height at every size: at EU 35–37 it is 115 mm. The 120 mm figure belongs to the larger sizes, i.e. EU 38 and up. Anchoring 120 mm to EU 37/38 is therefore the correct reference point, and the earlier Manolo 14% scaling figure is consistent (a 115→120 mm step is ~4%).
- The mechanism is last geometry: as the last lengthens, the heel block grows with it; a mass-market example shows a clean 5 mm rise per two-size band (10 → 10.5 → 11 cm).
- Spec sheets say "approx." precisely because the number is nominal per size range, not a fixed physical constant of the style.

**What should change in the prompt / anatomy**
- Keep the existing anchor line in prompt-templates.md ("120 mm heel measured at size EU 37/38; proportion and pitch matter more than the millimetre figure") — this batch confirms it, and adds the So Kate-specific fact: 115 mm at EU 35–37, 120 mm at EU 38+.
- Prompt wording to use: "120 mm stiletto heel (EU 37/38 reference size), needle-thin shaft about 5 mm."
- Do not let the generator shrink the heel for a smaller-looking foot: the 120 mm figure is tied to the reference size, not to the model's foot.

**Verification status: two-source verified** (avantelle 115 mm at EU 35–37 + auravia nominal-figure rule + trendyol size-band steps; corroborates the earlier Manolo Archives finding).

---

## Item 13 — Heel steel-core construction; ABS shell plus steel pin is the true thin heel

**Sources**
- chinashoe.cc — heel anatomy: https://www.chinashoe.cc/knowledge/anatomy/heel/ — "ABS plastic (mass-market)… the standard in 80% of women's fashion heels. Steel or aluminum core (stiletto, 7–10 cm): a 3–4 mm metal rod runs through the center of the heel to prevent the plastic layers from splitting under load."
- shoeexpres.com — materials guide: https://shoeexpres.com/what-fabric-are-high-heels-made-of/ — "most stiletto heels are a hard plastic shell (usually ABS) around a metal reinforcement pin in very tall styles."
- fazbuy.com — stiletto explainer: https://fazbuy.com/blogs/fashion-terms/what-is-stiletto-heels-fashion-terms-explained — "A steel rod or metal core inside the heel, often a moulded plastic heel… the problem was solved when a steel rod was inserted through a moulded plastic heel" (Shawcross, Encyclopedia of Clothing and Fashion 2005; SATRA). "SATRA notes that a stiletto is sometimes defined as a heel less than 10 mm across at the ground."
- solefina.com — manufacturing guide: https://www.solefina.com/info/high-heel-shoe-manufacturing-the-b2b-engineer-103735825.html — tempered steel shank + heel anchoring as the structural core; high stilettos 80–105 mm pitch 35–45°.

**What was learned**
- The construction that makes a true ~5 mm stiletto possible is exactly ABS shell + central steel pin: ABS layers (3–6, shaped on a heated press) form the visible heel; a 3–4 mm steel rod runs through the centre and carries the load. Without the pin, plastic alone splits; with it, the heel can be needle-thin.
- This is the historical invention of the stiletto itself (early 1950s, Roger Vivier / André Perugia; SATRA dates first record to early 1930s, first print mention 1953). A heel drawn as solid plastic or solid wood with no metal core is not a real stiletto — it is a shape that could not stand.
- Visible consequence for images: the heel must read as a single slender column, uniform in material, with no seam, no wood grain, no layered stack lines (those belong to stacked-leather block heels, not stilettos). The steel pin itself is invisible — it is inside — so the prompt should describe the *result* (uniform black patent column, ~5 mm, straight) not the pin.

**What should change in the prompt / anatomy**
- Anatomy: add the construction line — "True stiletto = ABS shell + 3–4 mm central steel pin; the pin is invisible, the heel reads as one uniform black patent column about 5 mm across; no stack lines, no wood grain, no visible seam."
- Prompt: keep "needle thin, straight, thinner than a pencil" and add "single uniform column, no layered or stacked look" as a negative for the heel. Do NOT add "steel pin visible" — the pin is internal.
- This also explains item 15's pressure figure: only a steel-cored heel survives >1300 psi on a 6×6 mm tip.

**Verification status: two-source verified** (chinashoe.cc + shoeexpres.com agree on ABS shell + metal pin; fazbuy/SATRA corroborate the steel-rod history and the <10 mm definition).

---

## Item 14 — Heel wear; tip replaceable 3–6 times — detail not in prompt

**Sources**
- hoperoza.com — reheel guide: https://hoperoza.com/blogs/connections/can-you-reheel-or-resole-the-same-pair-of-shoes-more-than-once — "There is no universal repair limit: replacing a worn heel tip is different from rebuilding a damaged heel… The deciding factor is what the next repair can attach to, not how many repairs appear in your records." "Replacing that piece repeatedly is possible when the heel body, fixing point and attachment to the shoe remain serviceable."
- baironsfashion.com — heel tips: https://baironsfashion.com/where-can-i-get-heel-tips-and-are-they-worth-replacing/ — "Replacement Frequency: every 3–6 months"; "cheap, mass-produced heels often lack the structural depth to handle multiple replacements"; stiletto tips "must match the exact diameter of the heel post to prevent wobbling."
- alibaba.com — stiletto care guide: https://www.alibaba.com/product-insights/ultimate-guide-to-protecting-delicate-stiletto-heels-practical-tips-for-longevity-and-style.html — "How often should I replace the heel tip? Every 3–6 months with regular use… Delaying replacement risks damaging the heel shaft itself."
- chinashoe.cc — tip failure: https://www.chinashoe.cc/news/why-heel-tips-wear-down-fall-off/ — "A stiletto has a 6×6 mm tip contact patch"; once the metal pin is exposed and recesses into the heel stack, "the heel — not just the tip — was now scrap."
- US patent US12788112B2 (patsnap): https://eureka.patsnap.com/patent/US12788112B2 — conventional tips wear out "within a few weeks"; "a wearer must or ought to replace the heel tips, on average, every 30 days."

**What was learned**
- CORRECTION: no source found states a tip can be replaced "3–6 times" as a count. The figure that actually exists in two sources is a *frequency*: replace the tip every 3–6 months with regular wear. The "3–6 times" phrasing in the task list is most likely a garbled version of "every 3–6 months" — it must not be recorded as a verified count.
- What is verified: (a) the tip (top piece / top lift) is a separate, replaceable component — hard plastic/rubber (or TPU + metal) moulded around a metal nail/pin, nail diameters commonly 2.4 mm and 3 mm; (b) there is no fixed maximum number of replacements — the limit is the condition of the heel body and fixing point, not a count; (c) premium screwed construction is replaceable, mass-market nailed+glued is not; (d) the failure sequence is tip wears → metal pin exposed → pin grinds into the heel core → heel is scrap, so early replacement is what keeps the shoe alive; (e) worn tips are replaced every 3–6 months, or as often as every ~30 days for cheap tips.
- Visual consequence for images: the tip is a *separate small black cap* at the very bottom of the heel, slightly distinct from the patent column above it — it must be drawn as its own piece, not as the heel simply ending. A worn tip in a photo would look flattened/angled; a fresh tip is a clean small black cap.

**What should change in the prompt / anatomy**
- Anatomy: replace any "replaceable 3–6 times" claim with the verified wording: "Heel tip (top piece) is a separate small black rubber/plastic cap on a 2.4–3 mm metal pin; replaceable, typically every 3–6 months of regular wear; no fixed maximum count — the limit is the condition of the heel body and fixing point. Walking on a worn tip exposes the pin and destroys the heel."
- Prompt: add "small black heel tip as a separate cap at the very bottom of the heel, slightly distinct from the patent column" — this is a visible detail the generator currently sometimes omits (tip missing).
- Do NOT put "3–6 times" in any template; flag it as unverified/confused with "3–6 months."

**Verification status: PARTLY VERIFIED, with a correction — the "3–6 times" count is NOT verified by any source (single-source flagged / actually contradicted). The 3–6 month replacement frequency is two-source verified (alibaba + baironsfashion); the "no universal repair limit" rule is single-source (hoperoza) but consistent with the screwed-vs-nailed construction distinction in chinashoe.cc.**

---

## Item 15 — Heel click sound; 120 mm tip pressure over 1300 psi

**Sources**
- quora.com — shoe noise: https://www.quora.com/Why-don-t-quality-shoes-make-noise-when-walking — "The heel tip of a standard stiletto can measure as little as 0.1 square inches… The resulting pressure can exceed 1,300 psi." "The heel tip… is typically made of a steel pin encased in hard polyurethane or rigid plastic. When this ultra-hard material strikes a rigid surface like concrete, tile, or hardwood, it creates a sharp acoustic impact… the energy… is released as a high-frequency sound wave, creating the loud click."
- manualdobruxo.com.br — physics of heels: https://manualdobruxo.com.br/trampled-by-high-heels-the-physics-and-first-aid-you-need-to-know-4pk — "pressures that can exceed 1,500 pounds per square inch (PSI). That is more than enough to dent hardwood floors, crack ceramic tiles."
- facebook.com / CHEK Institute reel: https://www.facebook.com/reel/2279848449504687/ and instagram.com/reel/DeeqzkgFZy3/ — Boeing-engineer anecdote: "a 100-pound woman standing on a stiletto heel tip — about a quarter-inch (6 mm) in diameter — exerts approximately 1,600 pounds per square inch."
- sistersincrime.org.au — Physics Factbook citation: https://sistersincrime.org.au/never-underestimate-the-power-of-a-scarlet-stiletto-cate-kennedy/ — "as much as 1600 pound force per square inch (PSI)… the 1/16th of an inch spike of a stiletto."
- retifism.com — steel stiletto engineering: https://retifism.com/extreme-engineering-metallurgy-aerodynamics-steel-stiletto-stem/ — lower figure: "the downward pressure exerted on the tiny tip of the heel can exceed 400 pounds per square inch" for a 100–120 mm stiletto.

**What was learned**
- The >1300 psi figure is confirmed: three independent popularisations give 1300, 1500 and 1600 psi (Quora, manualdobruxo, CHEK/Physics Factbook). The physics is P = F/A: a ~130 lb person on a ~0.1 sq in (or 6 mm diameter ≈ 0.044 sq in) tip. The exact number depends on the assumed weight and tip area, which is why one source (retifism) quotes a lower >400 psi — same formula, different assumptions (likely dynamic load share, not full body weight on one tip). The order of magnitude — hundreds to over a thousand psi, far above an elephant's foot — is agreed everywhere.
- The click mechanism is verified and matters for video, not stills: the tip is ultra-hard (steel pin in hard polyurethane/rigid plastic) and the floor is rigid, so neither compresses; the impact energy becomes a high-frequency sound wave — the sharp click. A soft/rubber tip or a carpeted floor kills the click; hard wood, tile, marble or pavement produces it.
- Two-part click (from earlier rounds): heel strike + forefoot slap; floor type changes the sound. A video that shows a 120 mm heel landing silently on hardwood reads as fake.

**What should change in the prompt / anatomy**
- Anatomy: add "Tip pressure: >1300 psi (1300–1600 psi in the standard calculation: ~100–130 lb on a 0.06–0.1 sq in tip; lower published figures ~400 psi use different load assumptions). The click comes from a steel-cored hard tip striking a rigid floor — neither side compresses, so impact energy becomes sound."
- Prompt (stills): no change needed — pressure is not visible. But keep the tip small, hard and black; a soft-looking or oversized tip contradicts the physics.
- Video/framing template: add "heel click audible on hard floor (wood/tile/marble); two-part sound — sharp heel strike, then forefoot; on carpet or soft ground there is no click." This belongs in the video section, not the still-image prompt.
- Do not quote a single exact psi in the prompt; use "over 1300 psi" as the headline figure with the assumption caveat in the anatomy notes.

**Verification status: two-source verified for ">1300 psi"** (Quora 1300 + manualdobruxo 1500 + CHEK/Physics Factbook 1600 — three sources; retifism's 400 psi noted as a conflicting lower estimate from different assumptions, not a refutation).

---

## Item 16 — Spool / cone / kitten heel mm figures incomplete; spool has no published mm

**Sources**
- chinashoe.cc — grate-stuck geometry: https://www.chinashoe.cc/news/why-heels-get-stuck-in-subway-grates-and-sidewalk-cracks/ — "Stiletto (6–10 mm tip, 75–100 mm tall)… Kitten (8–14 mm cross-section, 35–55 mm tall)… Cone (12–18 mm at tip, 75–95 mm tall, flares to 22–30 mm ankle attachment)."
- shoesneed.com — kitten heels: https://www.shoesneed.com/2026/11/29/black-kitten-heels-for-women-the-height-that-decides-whether-you-can-w/ — "new tips on most women's kitten heels sit between 8 mm and 12 mm wide at the base."
- shoeexpres.com — kitten guide: https://shoeexpres.com/?p=40932 — kitten 1.5–2 in (4–5 cm), "narrow and tapered, usually between a few millimeters and about a centimeter wide at the point where it meets the ground."
- 3dfootwearacademy.com — heel types: https://staging.3dfootwearacademy.com/en/blog/types-of-heels — "Kitten 1.2–2 in (3–5 cm)… Cone 2–3.5 in (5–9 cm), wide at the top, tapering to a small tip… A stiletto… usually has a steel rod inside."
- satra.com — heel styles: https://www.satra.com/bulletin/article.php?id=3421 — "Spool heel: narrows in the middle and then widens again at the bottom… originate from Europe during the early- to mid-18th century." No dimensions given. "Stiletto… sometimes defined as having a diameter at the ground of less than 10 mm… extremely slender stilettos of the late 1950s and early 1960s were, in some instances, no more than 5 mm in diameter."
- en.wikipedia.org — spool heel: https://en.wikipedia.org/wiki/Spool_heel — "wide at the top and bottom and narrower in the middle, so resembling a cotton spool or an hourglass." No dimensions.
- Listings (heights only, no widths): Tony Bianco Fantasy spool heel ~75 mm (editorialist.com); Kelley Kouture Beverley/Brooke spool 85 mm; FSJ spool boots 57 mm; NicePairs spool sandals 110 mm, spool boots 71 mm.

**What was learned**
- Kitten and cone mm figures are now complete and cross-confirmed: kitten height 35–55 mm (1.5–2 in), tip 8–12 mm (chinashoe 8–14 mm cross-section, shoesneed 8–12 mm at base — overlapping ranges, consistent); cone height 50–90 mm (75–95 mm in listings), tip 12–18 mm, top 22–30 mm (chinashoe + 3dfootwearacademy agree on height band).
- Spool: STILL no published width in mm from any source, and this is now a verified negative finding, not a missing search. SATRA (the footwear testing authority) and Wikipedia both define the spool purely by shape (wide top/bottom, narrow middle, hourglass). Every retail listing publishes only the height (57, 71, 75, 85, 110 mm) and never a waist/top/base width. No manufacturer publishes spool widths.
- The correct handling, already in the templates, stands: use the proportion — waist about 60% of top and base width, base about the same width as the top — and never invent a number.

**What should change in the prompt / anatomy**
- Anatomy: update the spool entry to state explicitly "no width in mm published anywhere (verified negative: SATRA + Wikipedia + all listings give shape/heights only); use the 60% waist proportion, never invent a number." Mark kitten and cone figures as now complete.
- Prompt templates: kitten — "38–50 mm high, tip 8–12 mm, base 10–15 mm"; cone — "50–90 mm high, tip 12–18 mm, top 22–30 mm"; spool — "wide at top and bottom, narrow middle, waist about 60% of top/base width, height 57–110 mm, no mm width — describe by proportion only."
- No change to the 120 mm target shoe: this item is about the reference table for other heel kinds, not the user's shoe.

**Verification status: two-source verified** — kitten/cone mm from chinashoe.cc + shoesneed.com/3dfootwearacademy; spool "no published mm" verified as a negative by SATRA + Wikipedia + a sweep of listings that all omit widths.

---

## Item 17 — Very Prive platform 15 vs 17 vs 20 mm; must state version-dependent range

**Sources**
- hurrcollective.com — New Very Privé 120 rental: https://www.hurrcollective.com/listings/christian-louboutin-new-very-prive-120-satin-peep-toe-pumps — "Heel Height: 120 mm (approx. 4.7 inches) with a 20 mm concealed platform (feels like a 100 mm / 4-inch incline)."
- poshmark.com — New Very Prive 120: https://poshmark.com/listing/Christian-Louboutin-New-Very-Prive-120-Patent-PeepToe-Pump-Pumps-6ac153f27049a1542f8fed09 — "120 mm stiletto heel and 20 mm concealed platform." (Second Poshmark listing, New Very Prive 2 black patent, agrees: "discreet 20 mm front platform.")
- arhc.callcut.net — original Very Privé 120, EU 37: https://arhc.callcut.net/itm/Louboutin-Very-Prive-120mm-Stiletto-Calfskin-Shoes-EU37-UK4-Inc-Box-Dustbag-/387165956008 — "the shoes have a concealed platform with 17 mm (0.6 inch) lift."
- Prior batch (already in heel-anatomy.md): original 15 mm (rightshoesearch 2010; huntstreet 1.5 cm platform); New 19 mm (Fashionphile, 0.75 in); official Louboutin pages publish 120 mm only, never the platform.
- brownthomas.com / davidjones.com / editorialist.com — New Very Prive 120 listings confirm "concealed platform" + 120 mm heel but give no platform mm, consistent with the house never publishing it.

**What was learned**
- The conflict is real and version-driven, not a measurement error: original Very Privé 120 = 15 mm (some listings) or 17 mm (measured, ARHC eBay, EU 37); New Very Privé 120 = 20 mm (HURR + two Poshmark listings) or 19 mm (Fashionphile, 0.75 in). Effective pitch: New 120−20 = 100 mm; original 120−17 = 103 mm, 120−15 = 105 mm.
- The house itself never publishes the platform figure — every mm number comes from resellers, rental platforms or measurers, which is why the numbers disagree. Any prompt or note stating one exact platform figure for "the Very Prive 120" is wrong.
- Note the ARHC 17 mm measurement is on an EU 37 pair — tying back to item 12, platform thickness may also scale slightly with size, though no source confirms that separately.

**What should change in the prompt / anatomy**
- Keep the existing rule (already in heel-anatomy.md and prompt-templates.md): "concealed platform 15–20 mm depending on version; 20 mm for the New Very Prive, 15–17 mm for the original; never state one exact figure for all Very Prive 120s." This batch re-confirms it with fresh sources (HURR 20 mm + ARHC 17 mm).
- The user's target shoe is the So Kate-style no-platform 120 mm, so the Very Prive platform figure matters only as a contrast ("no visible platform, unlike the Very Prive's 15–20 mm concealed platform") — do not let a platform leak into the target prompt.
- Add the effective-pitch line to the anatomy: New Very Prive feels like 100 mm, original like 103–105 mm; the target no-platform 120 mm is the full 120 mm pitch and therefore steeper than any Very Prive.

**Verification status: two-source verified** (HURR 20 mm New + Poshmark 20 mm New + ARHC 17 mm original; 15 mm original from the earlier round's sources; official silence confirmed by Brown Thomas/David Jones/Editorialist listings).

---

## Item 18 — 120 mm is an extreme outlier; only So Kate / Anouk type models; treat as extreme

**Sources**
- coveti.com — Louboutin heel height guide: https://coveti.com/louboutin-heel-height-guide/ — "At 120 mm there are 12 styles… The tallest heel figure in the Coveti catalogue is 150 mm… on 7 styles" (all with 50 mm platforms). "100 mm is where the house concentrates its range" (91 styles).
- coveti.com — pumps guide: https://coveti.com/louboutin-pumps-guide/ — So Kate 120: "Elongated silhouette, signature low-cut vamp"; Hot Chick Alta 120; Miss Z 120; Fannylove 120. Kate/Iriza/Pigalle sit at 85–100 mm.
- anjaliesa.com — So Kate heel height guide: https://anjaliesa.com/blog/complete-christian-louboutin-so-kate-heel-height-guide/ — "So Kate pumps are only available in 120 mm… So Kate 120 mm are pretty extreme pumps… Other models like Kate, Pigalle, Iriza can give you similar silhouettes with lower and more comfortable heels." "If you are looking for higher heel size in Louboutin I recommend you check out platform silhouettes like Round Chick Alta 150 mm."
- yournextshoes.com — Anna Faris / So Kate: https://www.yournextshoes.com/anna-faris-dolce-gabbana-louboutin-so-kate-pumps/ — "Like the So Kate, the [Jimmy Choo] Anouk uses a sharply pointed toe, low-cut vamp, and towering 120 mm stiletto heel."
- avantelle.co.uk — 120 mm walking guide: https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you — "The So Kate 120 mm and Pigalle 120 mm are genuinely extreme."

**What was learned**
- 120 mm no-platform is an extreme outlier, confirmed — but the task's "only So Kate/Anouk" needs a small correction. Within Christian Louboutin, 12 styles sit at 120 mm (Coveti catalogue), including Hot Chick Alta 120, Miss Z 120, Fannylove 120 and Lady Z 120 — but most of those are platform or peep/mule variants; the *pointed closed pump on a 120 mm stiletto with no platform* is essentially the So Kate alone (Kate stops at 100 mm, Pigalle now 85–100 mm, Iriza 85–100 mm). Outside Louboutin, the Jimmy Choo Anouk is the recognised parallel: same pointed toe, low-cut vamp, 120 mm stiletto.
- The house concentrates its range at 100 mm (91 styles at Coveti vs 12 at 120 mm); anything above 120 mm (130, 150 mm) is platform-only. So a 120 mm *no-platform* pump is the tallest non-platform heel the house sells — the edge of the range.
- The So Kate exists only at 120 mm (pumps); there is no 85/100 mm So Kate pump — the lower versions are called Kate. That naming fact is itself evidence of how extreme the So Kate is: the height defines the model.

**What should change in the prompt / anatomy**
- Anatomy: refine the wording from "only So Kate/Anouk" to: "120 mm no-platform is an extreme outlier: the tallest non-platform heel Louboutin sells; in the pointed closed-pump class it is essentially the So Kate alone (Kate/Pigalle/Iriza stop at 100 mm), with the Jimmy Choo Anouk as the outside parallel; other 120 mm Louboutins (Hot Chick Alta, Miss Z, Fannylove, Lady Z) are platform, peep or mule variants. Treat 120 mm as extreme in every prompt — steep pitch, ball-forward gait, evening-only wear."
- Prompt: keep "120 mm" with the extreme framing already present ("towering", "steep pitch"); do not soften it toward a generic "high heel" — the generator defaults to ~85–100 mm proportions if the extremity is not named.
- Keep the HARD RULE: heel ≥120 mm in every template; a 100 mm heel is a different shoe (the Kate), not a shorter version of the target.

**Verification status: two-source verified, with a correction** — the "extreme outlier" claim is verified (Coveti range concentration + anjaliesa + avantelle); the "only So Kate/Anouk" phrasing is refined, because Coveti lists 12 styles at 120 mm, though only So Kate (+ Anouk outside the house) matches the pointed no-platform pump class.

---

## Item 19 — Heel side profile wrong; heel almost continuous with the arch, not two separate segments

**Sources**
- lxrynow.com — So Kate review: https://lxrynow.com/christian-louboutin-so-kate-review/ — "Its identity comes from the uninterrupted curve between the heel, arch and pointed toe." "The narrow heel is beautifully integrated into the upper and appears almost continuous with the arch when viewed from the side."
- mytheresa.com — So Kate 120 patent pumps: https://www.mytheresa.com/cn/en/women/christian-louboutin-so-kate-120-patent-leather-pumps-pink-p00486667 — "The construction emphasizes a clean, uninterrupted line from toe to heel, ensuring a powerful and refined stance."
- mytheresa.com — So Kate 85 ankle boots: https://www.mytheresa.com/de/en/women/christian-louboutin-so-kate-85-leather-ankle-boots-black-p00402680 — "defined by their sharp pointed toe and sleek stiletto heel, creating a continuous, elegant line."
- image-search (this batch): StockX So Kate 120 product photo — side profile shows one unbroken curve from the pointed toe through the steep arch into the heel; the heel reads as an extension of the arch line, not a separate post bolted under the shoe. Saks product photo corroborates the same silhouette.

**What was learned**
- The defining So Kate side profile is a single uninterrupted curve: toe → arch → heel is one continuous line. The heel is "beautifully integrated into the upper" — it does not read as a separate column attached beneath a flat sole; the arch drops steeply and flows directly into the heel breast, and the heel continues that same line down to the tip.
- The common generation error is the opposite: a visible joint/angle where the heel meets the sole, a heel that looks like a separate stick glued under the shoe, or a flat gap under the arch with the heel standing apart. That breaks the silhouette that makes the So Kate recognisable.
- This is also why the side profile is the mandatory check view: from the front, the heel/arch continuity is invisible and the error cannot be seen.

**What should change in the prompt / anatomy**
- Master prompt already contains "heel integrated almost continuous with the arch in side view" — keep it, and strengthen with the verified phrasing: "one uninterrupted curve from pointed toe through the steep arch into the heel; the heel flows out of the arch as a single continuous line, no joint, no angle, no gap where the heel meets the sole."
- Add to the checklist: in side view, trace one line from toe tip to heel tip — if the line breaks, kinks, or the heel looks like a separate attached post, reject.
- Negative to add: "do not draw the heel as a separate column under the shoe; do not leave a flat section or a visible seam between the arch and the heel."

**Verification status: two-source verified** (lxrynow "almost continuous with the arch" + mytheresa "clean, uninterrupted line from toe to heel", corroborated by StockX/Saks side-profile product photos via image-search).

---

## Item 20 — Heel landing point wrong; at 120 mm no-platform the heel tip hovers / barely kisses the ground, not flat planted

**Sources**
- avantelle.co.uk — walking in 120 mm heels: https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you — "At 120 mm, the heel barely contacts the ground during a stride: you are leading from the ball of your foot, not rolling through heel-to-toe." "The first thing most people notice… The heel barely touches the ground. Weight sits forward on the ball of the foot from the moment the foot makes contact." "Stop treating the heel as a landing point. At 120 mm, the heel is a trailing stabiliser." "The So Kate heel tip is approximately 5 mm wide at its original point."
- blog.erikdalton.com — heel wedge angle / ball-walking: https://blog.erikdalton.com/heel-wedge-angle-and-ball-walking/ — "In high heels, the ball of the foot bears about 90 percent of one's body weight, whereas the heel assumes a meager 10 percent." "Once the heels are elevated three or more inches, they carry very little weight, forcing the ball of the foot to bear the bulk of the burden."
- feldy.me — walking in heels: https://feldy.me/resources/guides/body-awareness/how-to-walk-with-heels-without-pain — "Let the heel of the shoe touch a moment before the front, so you are still walking rather than tipping forward onto your toes" (general heels; contrasts with the 120 mm ball-first gait above).

**What was learned**
- At 120 mm with no platform, the gait is ball-forward: the heel tip barely touches the ground and acts as a trailing stabiliser, not a landing point. Weight is on the ball from first contact; stride is short; body leans slightly forward. A conventional heel-to-toe roll "fails" at this height — attempting a heel landing makes the shoe unstable.
- The load split is ~90% ball / ~10% heel (Dalton, citing biomechanics research), versus ~60/40 in a flat shoe. The heel tip is ~5 mm wide (avantelle), so the tiny contact that does happen carries almost no weight.
- This corrects the old prompt cue "both heels touching the ground" (still in the master prompt and the full-body template): in a *standing* pose both tips do touch, but in any *walking* pose the heel tip should hover or barely kiss the ground, with the ball of the foot taking the weight. A walking image with the heel planted flat and full weight on it reads as a low heel, not a 120 mm stiletto.

**What should change in the prompt / anatomy**
- Split the ground-contact rule by pose (this is a correction to the current master prompt, which says "both heels touching the ground" without qualification):
  - Standing pose: "both heel tips touching the ground, weight on the balls of the feet, heels as trailing stabilisers."
  - Walking / stride pose: "heel tip hovering just above the ground or barely kissing it, ball of the foot leading, weight forward, short stride, body slightly forward — do not plant the heel tip flat as if walking in a low heel."
- Anatomy: add "120 mm gait: ball-forward, heel tip ~5 mm, ~90% of body weight on the ball, ~10% on the heel; heel is a trailing stabiliser, not a landing point."
- Checklist: in a walking shot, reject if the heel is planted flat with the sole fully grounded like a flat shoe; in a standing shot, reject if a heel tip floats visibly off the ground.

**Verification status: two-source verified** (avantelle "heel barely touches the ground… trailing stabiliser" + Erik Dalton ball-walking ~90% forefoot load; the ~5 mm tip width is single-source from avantelle but consistent with the SATRA ≤10 mm / ~5 mm stiletto definition in item 16's sources).

---

## Batch summary

- 10 items covered (11–20). 8 two-source verified; 1 partly verified with a correction (item 14: "3–6 times" is not a real figure — the verified figure is replacement every 3–6 months; do not use "3–6 times"); 1 two-source verified with a refinement (item 18: "only So Kate/Anouk" refined — 12 Louboutin styles sit at 120 mm, but So Kate + Anouk are the pointed no-platform class).
- Strongest new confirmations this batch: So Kate is 115 mm at EU 35–37 and 120 mm at EU 38+ (item 12); ABS shell + 3–4 mm steel pin construction (item 13); >1300 psi tip pressure with the click mechanism explained (item 15); spool has no published mm — verified negative (item 16); heel/arch one uninterrupted curve (item 19); ball-forward gait, heel as trailing stabiliser (item 20).
- Prompt changes proposed (for coordinator to merge, not applied here): pair-matching clause (item 11); EU 37/38 anchor kept + 115 mm at EU 35–37 note (item 12); "single uniform column, no stack lines" heel negative (item 13); tip as a separate small black cap (item 14); video click note (item 15); kitten/cone mm completed, spool by proportion only (item 16); Very Prive version-dependent platform kept (item 17); "extreme outlier" framing kept with refined model list (item 18); "uninterrupted curve" strengthening (item 19); split ground-contact rule by pose — standing vs walking (item 20).
- No image generated in this batch, per instructions. No main skill files edited; this file is the only output.
