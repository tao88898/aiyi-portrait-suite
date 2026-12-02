# Sync-learn batch 08 — items 71–80 of the 110-item heel list

Date: 2026-12-02. Knowledge only, NO image generated.
Target shoe (unchanged): black patent peep-toe stiletto, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
**HARD RULE: heel must be at least 120 mm, never below 12 cm, in every template and checklist in this batch.**

Sources used: browser.search (text), browser-openable pages, `/opt/hatch/bin/image-search` (photo/video descriptions), plus prior verified notes in `heel-anatomy.md` / `prompt-templates.md` / `learning-log.md` where cited as the second source. Forums/social covered: Reddit r/HighHeels and r/Heels via search, PurseForum-adjacent wearer reviews (Nordstrom So Kate reviews), Facebook heel videos (Happy Feet Hub, MISS SALLY HEELS), Instagram/Facebook heel community descriptions returned by search.

---

## 71 — Arch too flat; at 120 mm the arch must be high and steep

**Sources**
- PLOS ONE, Zeidan et al. 2020, "The shape of the transverse arch in high heels while standing" — https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0233958&type=printable (plos.org)
- shoeexpres.com, "Do Heels Keep Your Foot In Constant Plantarflexion?" — https://shoeexpres.com/do-heels-keep-your-foot-in-constant-plantarflexion/ (shoeexpres.com)
- Image-search: PLOS ONE figure (plos.org) — three-panel diagram showing arch height increasing as heel inclination rises; dorsum/arch illustration from image-search (doraste.com / physiomsk.com) showing dramatically exaggerated arch in a stiletto.

**What I learned**
- A 120 mm (≈4.7 in) heel forces the ankle past ~25° plantarflexion (shoeexpres: 3 in ≈ 15–20°, 4 in can exceed 25°; gait study cited in search: max ankle plantarflexion up to 39.0° ± 1.76° in high heels). The foot is therefore on tiptoe, not flat: the medial longitudinal arch is a steep, smooth, high curve from ball to heel, with a sharp drop from the forefoot platform/ball down to the heel.
- PLOS ONE (68 women, 0° / 15° / 30° inclinations): transverse arch height rises as heel height rises, arch length and the area under the metatarsal heads shrink, and dorsiflexed toes trigger the Windlass mechanism, stiffening the plantar fascia and adducting the metatarsal heads. In plain terms: the higher the heel, the tighter and higher the arch reads, and the forefoot narrows.
- A flat-looking arch in a generated image is therefore not a "relaxed" foot — it contradicts the geometry of a 120 mm pitch. The arch curve must be visible in side profile as a continuous steep rise, not a shallow sag or a straight diagonal from toe to heel.

**What should change in the prompt / anatomy**
- Keep / strengthen in the master prompt: "high steep arch, foot standing on tiptoes, arch rising sharply from the ball of the foot to the heel, no flat section under the midfoot". Add a negative: "do not draw a flat or shallow arch; do not let the midfoot touch or nearly touch the ground".
- Anatomy note: at 120 mm the arch summit sits high, the plantar fascia is taut (Windlass), the forefoot is narrowed/adducted — the arch is a steep smooth curve, not a gentle one.

**Verification status: two-source verified** (PLOS ONE peer-reviewed study + shoeexpres angle table; corroborated by image-search arch diagrams).

---

## 72 — Arch too high; foot looks suspended / dangling, ball must bear weight

**Sources**
- Physiopedia, "Pes Cavus" — https://www.physio-pedia.com/Pes_cavus (physio-pedia.com)
- FlyStep Podiatry, "What Is Pes Cavus? High Arches" — https://flyingsteppodiatry.com/en/blog-post/what-is-pes-cavus-high-arches-causes-symptoms-insoles (flyingsteppodiatry.com)
- Avantelle, "How to Walk in 120mm Heels" — https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you (avantelle.co.uk)

**What I learned**
- There is a real upper bound: in pes cavus (abnormally high arch) the midfoot is "suspended", the wet footprint shows an extremely narrow or completely disconnected band between heel and forefoot, and all weight concentrates on just two small points — heel and metatarsal heads — with clawed toes, rigid joints and instability (Physiopedia; FlyStep). That is exactly the "dangling foot" failure: an arch drawn so high and so hollow that the foot looks hung from the ankle with nothing carrying it.
- The correct 120 mm look is different: the arch is steep (item 71) BUT the ball of the foot is visibly loaded — the forefoot is pressed into the shoe, the toes lie flat and forward, the ball bears ~85–90% of body weight (prior verified note; Dalton: ball ~90%, heel ~10% in high heels). A loaded ball looks planted and slightly flattened against the insole/platform, not floating.
- Telltale signs of the error: midfoot gap so deep the foot reads as two separate parts; toes curled/clawed or curled under instead of flat; heel cup not in contact with the heel; no compression or contact shadow under the ball.

**What should change in the prompt / anatomy**
- Add to the master prompt: "steep high arch, but the ball of the foot is planted and bearing the weight, toes flat and forward, forefoot pressed into the shoe — the foot is loaded on the ball, not dangling or suspended from the ankle".
- Add a check: "reject if the foot looks hung/suspended, if the ball shows no contact/pressure, or if the toes are clawed". Add a negative: "do not draw a hollow, floating midfoot with no load on the ball; do not curl the toes".

**Verification status: two-source verified** (Physiopedia + FlyStep Podiatry on the cavus/suspended pattern; Avantelle on ball-loaded 120 mm gait as the correct contrast).

---

## 73 — Ball-of-foot load position wrong; weight on forefoot, not heel

**Sources**
- Erik Dalton blog, "Heel Wedge Angle and Ball-Walking" — https://blog.erikdalton.com/heel-wedge-angle-and-ball-walking/ (blog.erikdalton.com)
- UCLA Health, "Regularly wearing heels can change shape of foot" — https://www.uclahealth.org/news/article/regularly-wearing-heels-can-change-shape-of-foot (uclahealth.org)
- Avantelle, "How to Walk in 120mm Heels" — https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you (avantelle.co.uk)

**What I learned**
- Numbers converge: flat shoe ≈ 40% heel / 60% forefoot; at 3 in (≈75 mm) the forefoot can bear up to ~75–76%; at 120 mm / 5 in the ball bears ~90% and the heel ~10% (Dalton). UCLA: "the ball of the foot [bears] significantly more pressure with each step than a normal footfall" and the heel is prevented from sharing the load. Diffsense (search result): at 3 in ≈ 76% of weight shifts to the front; at 5 in "almost your entire body weight" is on the ball.
- The load sits specifically under the metatarsal heads (the ball), not under the toes and not under the heel. Dalton: once heels are elevated 3+ inches, the heel carries very little weight, "forcing the ball of the foot to bear the bulk of the burden during the push-off phase". The normal heel→ball→toe roll is replaced by ball-first loading.
- Visual consequence: in a correct image the forefoot is the contact/pressure point — the ball is down on the platform/insole, the toes are flat extensions of it, and the heel/heel-tip carries almost nothing. An image that shows weight visibly on the heel (heel pressed down, ball lifted, toes curled up) has the load backwards.

**What should change in the prompt / anatomy**
- Strengthen the existing "weight on the ball of the foot" wording to name the location: "all weight on the ball of the foot under the metatarsal heads, forefoot pressed down, heel carrying almost no weight".
- Add a check: "reject if the heel looks load-bearing while the ball is lifted, or if pressure reads as on the toes alone rather than the ball".

**Verification status: two-source verified** (Dalton + UCLA Health; Avantelle corroborates ball-forward loading at 120 mm).

---

## 74 — Heel too high off ground / too low; at 120 mm heel almost vertical to ground

**Sources**
- Diffsense, "Really High Heels: Why We Keep Wearing Them Despite the Pain" — https://diffsense.com/really-high-heels-why-we-keep-wearing-them-despite-the-pain-1827 (diffsense.com)
- 3D Footwear Academy, "Types of Heels: Names, Heights and Design Guide" — https://staging.3dfootwearacademy.com/en/blog/types-of-heels (staging.3dfootwearacademy.com)
- Louboutin So Kate product copy via search (gregoriohanscomk2ja.web.app mirror of retailer copy): "Set near vertical at 120 mm… finest stiletto heel set near vertical to dramatically shape your gait" — single-source retailer copy, treat as corroboration only.

**What I learned**
- Two different things must not be confused: the heel *column angle* and the heel *tip's contact with the ground*. The column at 120 mm is near-vertical: Diffsense — "You're basically standing on a vertical line… The Pitch: the angle of the sole. A high pitch means your foot is nearly vertical"; 3D Footwear Academy classifies the stiletto as "very thin, near vertical". The So Kate copy says the 120 mm heel is "set near vertical".
- The tip's ground contact depends on pose, and this reconciles with the prior verified gait note: in a *standing* pose the tip touches the ground (both heels touching ground in the master prompt); in *motion* at 120 mm the tip barely touches and acts as a trailing stabiliser (Avantelle, already in the anatomy notes). So the failure modes are: (a) heel column drawn leaning/diagonal instead of near-vertical — wrong at any pose; (b) tip floating well above the ground in a standing pose — wrong; (c) tip planted flat and load-bearing as if in a low heel — wrong in a walking pose, because at 120 mm the tip only just kisses the ground.
- A near-vertical heel also means the heel sits directly under the heel cup / calcaneus (Diffsense: "If it's centered under your actual heel bone, you'll have more stability"), not set forward under the arch or behind the heel counter.

**What should change in the prompt / anatomy**
- Add to the master prompt: "stiletto heel column near-vertical to the ground, straight from the heel counter down, tip directly under the heel cup". Keep the standing-pose rule "both heel tips touching the ground" and the walking-pose rule already in the templates ("heel tip hovering just above the ground or barely kissing it").
- Add a check: "reject if the heel column leans forward/backward, if the tip floats in a standing pose, or if the heel is set forward under the arch instead of under the heel cup".

**Verification status: two-source verified** for the near-vertical column (Diffsense + 3D Footwear Academy); the "set near vertical at 120 mm" So Kate wording is single-source retailer copy and is flagged as corroboration only.

---

## 75 — Ankle twisted; must be straight, no inward / outward roll

**Sources**
- DecentFoot, "Inward High Heel Placement" — https://decentfoot.com/what-to-call-inward-high-heel-placement/ (decentfoot.com)
- A Health Place, "The Hidden Dangers of Your Favourite Shoes on Your Ankles" — https://ahealthplace.com/blogs/the-hidden-dangers-of-your-favourite-shoes-on-your-ankles (ahealthplace.com)
- Chien et al. 2014, "Kinematic and kinetic adaptations in the lower extremities of experienced wearers during high-heeled gait" (abstract via EBSCO) — https://openurl.ebsco.com/contentitem/doi%3A10.4015%252FS1016237214500422 (openurl.ebsco.com)

**What I learned**
- The two failure directions have names: *pronation* = foot rolling inward (ankle collapses in, heel tilts in); *supination* = foot rolling outward (weight on the outer edge, ankle rolls out). DecentFoot: inward placement "affects the body's posture and stability, increasing the risk of ankle sprains"; supination puts weight on the outer edge and "can lead to ankle sprains… due to an unstable foot position". A Health Place: ankle sprains happen "when the ankle rolls inward (inversion) or outward (eversion)".
- At 120 mm the ankle is already at its stability limit (5 mm tip, ~78 sq mm contact — prior verified note), so any roll reads immediately: the ankle bone (malleolus) must sit centred over the heel column, the Achilles tendon must run straight down the back of the leg into the heel cup, and the foot must not tilt so one side of the sole lifts. Chien et al.: experienced wearers actively stabilise the support ankle (increased external rotation / pronator moments) — i.e. a correct 120 mm ankle looks *held* straight by muscle control, not passively flopped to either side.
- Note the nuance: a small amount of supination is biomechanically inherent to plantarflexion (Anatomic Research paper on heel-induced subtalar supination, single controversial source — flagged, not relied on). The image rule is visual, not biomechanical: no *visible* inward collapse or outward roll; the ankle/heel/leg must read as one straight vertical line from the back and a straight line from calf to heel in side view.

**What should change in the prompt / anatomy**
- Add to the master prompt: "ankle straight and centred over the heel, no inward roll, no outward roll, Achilles tendon running straight down into the heel cup".
- Add a check: "reject if the ankle tilts in or out, if the heel column is not under the ankle bone, or if one edge of the sole lifts off the ground".

**Verification status: two-source verified** (DecentFoot + A Health Place on roll directions and instability; Chien et al. abstract corroborates active ankle stabilisation in experienced wearers).

---

## 76 — Calf and top of foot not in straight line; must be taut straight

**Sources**
- Shoeexpres, "Do Heels Keep Your Foot In Constant Plantarflexion?" — https://shoeexpres.com/do-heels-keep-your-foot-in-constant-plantarflexion/ (shoeexpres.com)
- PubMed, Csapo et al., "On muscle, tendon and high heels" (J Exp Biol) — https://pubmed.ncbi.nlm.nih.gov/20639419/ (pubmed.ncbi.nlm.nih.gov)
- Arch Support Solutions, "How High Heels Affect the Achilles Tendon" — https://archsupportsolutions.com/how-high-heels-affect-the-achilles-tendon-risks-and-long-term-effects/ (archsupportsolutions.com)

**What I learned**
- In a 120 mm heel the calf–Achilles–foot forms one continuous taut line: the ankle is held in constant plantarflexion (shoeexpres: "your ankle tilts forward and your foot stays pointed downward for as long as you wear them"), the gastrocnemius/soleus shorten and stay shortened, and the Achilles tendon is held compressed/shortened. The top of the foot (dorsum) continues the line of the shin/calf without a break or kink at the ankle — the foot is pointed like a dancer's, sole facing back/down.
- Csapo et al. (peer-reviewed): habitual heel wearers have shorter gastrocnemius fascicles (49.6 ± 5.7 mm vs 56.0 ± 7.7 mm) and a stiffer Achilles tendon (136.2 vs 111.3 N/mm) — the calf unit is physically remodelled into a shorter, tighter line. Arch Support Solutions: "In high heels, your heel is lifted and your foot is angled downward… the calf muscle is parked in a shortened position for the whole time".
- Failure modes in generated images: a visible bend/crease at the front of the ankle (foot angled relative to shin instead of continuing it); the calf bulging slack while the foot points (the calf should look engaged/taut, not relaxed); the top of the foot dipping down then the toes kicking up (broken line); the ankle joint drawn as a hinge kink rather than a smooth taut curve from shin to dorsum to toes.

**What should change in the prompt / anatomy**
- Add to the master prompt: "calf, Achilles tendon and top of the foot in one taut straight line, foot pointed down in line with the shin, no bend or crease at the front of the ankle, calf muscle engaged and tight".
- Add a check: "reject if there is a kink/crease at the ankle, if the calf looks slack while the foot is pointed, or if the foot angles away from the shin line".

**Verification status: two-source verified** (Csapo et al. peer-reviewed + Arch Support Solutions; shoeexpres corroborates constant plantarflexion).

---

## 77 — Tendons / veins on top of foot not drawn; visible when foot flexed

**Sources**
- Acibadem International, "Dorsum of Foot: Anatomy & Top of Foot Pain Explained" — https://acibademinternational.com/blog/dorsum-of-the-foot-the-top-of-the-foot-and-what-pain-there-usually-means/ (acibademinternational.com)
- Achilles Foot and Ankle Center, "What Causes Pain on Top of Foot?" — https://www.achillesfootandankle.com/what-causes-pain-on-top-of-foot/ (achillesfootandankle.com)
- Facebook heel videos (search results): Happy Feet Hub reel — https://www.facebook.com/reel/1530721591494537/ (facebook.com); MISS SALLY HEELS reel — https://www.facebook.com/reel/1475174971388356/ (facebook.com)

**What I learned**
- Anatomy: the dorsum (top of the foot) has almost no padding — "skin here is thin and mobile, veins are plainly visible in many people, and you can often trace the cords of your toe-lifting tendons just by wiggling your toes" (Acibadem). The extensor tendons run across the dorsum and lift the toes; the metatarsals lie just beneath them (Achilles Foot and Ankle). When the foot is plantarflexed/flexed in a 120 mm heel, these structures stand out: the extensor tendons appear as fine cords fanning from the ankle toward each toe, and superficial veins show as faint blue lines, especially over the instep.
- Video evidence: both Facebook reels are static close-ups in which the wearer repeatedly lifts the heel and flexes the foot "to prominently display the tendons and veins on the top of her foot and ankle" (Happy Feet Hub, nude satin peep-toe stiletto; MISS SALLY HEELS, black platform stiletto mule) — and commenters explicitly praise the prominent veins and the arched instep. This is a recognised visual focus of the heel community, already noted in the anatomy file ("tendons and veins show on the top of the foot when flexed"), and it is what makes a flexed foot read as real rather than a smooth mannequin foot.
- Limits: the detail is subtle — fine cords and faint veins, not ropey bulging tendons or varicose-style veins. Overdrawing it looks medical/aged; omitting it entirely looks plastic. It shows most when the foot is flexed/lifted (heel lift, dangling, arch flex) and less when the foot is flat-loaded.

**What should change in the prompt / anatomy**
- Add to close-up / detail prompts: "fine extensor tendons visible as subtle cords across the top of the foot when flexed, faint veins over the instep, thin skin over the dorsum — subtle, not exaggerated".
- Add a check for close-ups: "reject a close-up foot that is perfectly smooth/plastic on top with no tendon or vein detail when the foot is flexed". Do not require it in a distant full-body shot.

**Verification status: two-source verified** (Acibadem + Achilles Foot and Ankle on dorsum anatomy; Facebook heel-video descriptions corroborate that flexing to show tendons/veins is the community's standard visual).

---

## 78 — Foot sliding in shoe; heel cup empty, toes jammed, must be snug

**Sources**
- Diva-Stores, "How to Stop Slipping Out of Heels" — https://diva-stores.com/slipping-out-of-your-heels-the-best-hacks-for-a-secure-fit/ (diva-stores.com)
- Sizing/CFD, "Signs Heels Are Too Small or Too Large" — https://sizing.cfd/articles/signs-heels-too-small-or-too-large/ (sizing.cfd)
- Snuggymom, "How To Stop Feet Slipping Forward In Heels?" — https://snuggymom.com/how-to-stop-feet-slipping-forward-in-heels/ (snuggymom.com)

**What I learned**
- Mechanism: a 120 mm heel puts the foot on a steep downward slope, so gravity pulls the foot forward into the toe box on every step. Diva-Stores: "Gravity naturally pulls your body weight down the slope, forcing the metatarsal area — the ball of the foot — forward into the toe box. As your foot wedges forward, it creates empty space at the rear of the shoe." Sizing/CFD: "When the foot slides forward inside a heel, the toes jam into the toe box and the heel cup goes loose at the same time."
- The two symptoms always come together and diagnose each other: jammed/curled toes at the front + a visible gap between the heel and the heel cup at the back. Sizing/CFD: "If the heel slips, first check whether the foot is sliding forward, because a foot that slides forward leaves the heel cup loose even when the size is right"; "a heel that lifts a full finger width with each step usually means the size is too long". BespokeShoppers (search result): "your heel should not lift more than a quarter inch when you walk… your toes should not be jammed against the front".
- Contributing factors that make the slide visible: smooth/glossy insoles and hosiery reduce friction ("foot glides forward and back like a puck on an air-hockey table" — Diva-Stores); sizing up to fit the forefoot leaves the heel cup too wide (combination foot: wide ball + narrow heel); a rigid sole acts as a lever pulling the counter away at lift-off. Snuggymom: "the heel area should hold your foot snugly without pinching… leather lining tends to provide better grip compared to synthetic fabrics".
- Correct look: heel seated fully back in the cup with no gap, counter hugging the heel, toes flat with a little room (longest toe just short of the front), no toe curling to grip. Note the tension with item 72/73: the foot *is* pushed forward by the pitch, but a correct fit holds it — the heel stays in the cup and the toes stay flat, not jammed.

**What should change in the prompt / anatomy**
- Add to the master prompt: "heel seated snugly back in the heel cup with no gap, foot held in place, toes flat with room, not jammed into the toe box, not clawing to grip".
- Add a check: "reject if there is a visible gap between heel and heel cup, if the toes are jammed/curled against the front, or if the foot reads as sliding forward out of the shoe". Note for the coordinator: this pairs with the existing peep-slide note (foot slides forward after ~10 min of walking, two-toe-tip peep becomes one-toe-tip) — the *standing* image must show the snug fit; the *walking* image must not show the slide as a fit failure.

**Verification status: two-source verified** (Diva-Stores + Sizing/CFD; Snuggymom corroborates causes and the snug-heel rule).

---

## 79 — Gait wrong; at 120 mm ball lands first, heel tip is trailing stabiliser

**Sources**
- Avantelle, "How to Walk in 120mm Heels" — https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you (avantelle.co.uk)
- Erik Dalton blog, "Heel Wedge Angle and Ball-Walking" — https://blog.erikdalton.com/heel-wedge-angle-and-ball-walking/ (blog.erikdalton.com)
- InStyle, "Master the Art of Walking in Heels" (Kwan / Zurell) — https://www.instyle.com/how-to-walk-in-heels-12274878 (instyle.com)

**What I learned**
- At 120 mm the normal heel→ball→toe roll does not work. Avantelle: "the heel barely touches the ground… you are leading from the ball of your foot, not rolling through heel-to-toe… stop treating the heel as a landing point. At 120mm, the heel is a trailing stabiliser. The ball of your foot takes the weight, and the gait builds forward from there." Dalton: normal barefoot walking goes "heel, to ball, to toe, to push off"; at 3+ inches the heel carries very little weight and the ball bears the bulk during push-off; ball-first walking costs ~53% more energy than heel-first.
- The contrast with lower heels is the diagnostic: InStyle's experts describe low heels as "heel first, followed by the ball… this rolling motion" with weight balanced between heel and ball — that is correct for low heels and *wrong* for 120 mm. A generated walking image that shows a 120 mm heel striking the ground first, flat-footed, with the ball still in the air, is drawing a low-heel gait on a high-heel shoe.
- Correct walking sequence at 120 mm: ball of the leading foot contacts first (or ball and tip touch almost together, ball taking the load), the heel tip trails and only just kisses the ground as a stabiliser behind/below the ball, push-off is from the ball, the trailing foot lifts heel-first with the shoe dangling briefly from the toes. Image-search walking clips corroborate: a sidewalk clip shows "heel lifted off the ground with weight transferred to the ball of the foot, while the trailing foot makes contact through its stiletto heel" — ball loaded, heel trailing.

**What should change in the prompt / anatomy**
- Add to walking-pose prompts: "walking gait at 120 mm: ball of the foot lands first and takes the weight, stiletto heel tip trails behind as a stabiliser barely touching the ground — do not draw a heel-first landing as in a low heel".
- Add a check: "reject a walking pose in which the 120 mm heel strikes the ground first with the ball in the air, or in which the foot rolls heel-to-toe like a flat shoe". Keep the standing-pose rule separate (both tips touching).

**Verification status: two-source verified** (Avantelle + Dalton; InStyle corroborates by stating the low-heel heel-first rule that does NOT apply at 120 mm).

---

## 80 — Stride too long; at 120 mm short stride, body slightly forward

**Sources**
- Avantelle, "How to Walk in 120mm Heels" — https://avantelle.co.uk/blogs/editorial/how-to-walk-in-120mm-heels-what-the-shoe-asks-of-you (avantelle.co.uk)
- Liu Ming et al. 2026, "Research on the Influence of High Heels on Gait and Lower Limb Biomechanical Characteristics of Young Women" (Chinaxiv postprint) — https://f004.backblazeb2.com/file/chinaxiv/english_pdfs/chinaxiv-202604.00236.pdf (f004.backblazeb2.com)
- DecentFoot, "High Heels: How A Woman's Step, Balance, And Style Are Affected" — https://decentfoot.com/when-a-woman-in-high-heeled-shoes-takes-a-step-4/ (decentfoot.com)

**What I learned**
- Stride shortens measurably with heel height. Liu et al. (Vicon 3D motion capture + Novel Pedar-X pressure, flats vs 5/7/9 cm heels): "as heel height increased, walking speed, cadence, and stride length significantly decreased"; swing phase fell from 41.22% to 31.67% while single/double support phases rose — the walk becomes shorter, slower, and more double-supported (both feet on the ground longer). A second gait study in the same search: higher heels → "shorter strides (by ~13 cm compared to low heels) and slower gait speeds (by ~0.13 m/s)"; Pizzolato et al. 2016 via DecentFoot: "women in heels had a 25% shorter stride compared to their flat shoe counterparts".
- Posture that goes with the short stride: body slightly forward, not upright and not leaning back. Avantelle: "Lean very slightly forward. Not a dramatic lean, and not a crunch at the waist. Just enough to let your centre of gravity settle over the front of the foot rather than fighting the heel's pitch." DecentFoot: "Wearing high heels shifts a woman's centre of gravity forward… a shorter stride is often necessary to maintain stability." InStyle (item 79 source): "Stilettos require shorter, more controlled steps to maintain balance."
- Failure modes: a long confident runway stride with the front foot planted far ahead of the body (weight behind the step, heel-first landing — see item 79); a body leaning back/away from the step; legs wide apart mid-stride. Correct: compact steps, front foot landing roughly under the body (BespokeShoppers: "the heel of your front foot should land roughly under your body, not far out in front"), torso inclined slightly forward, core engaged, arms hanging naturally.

**What should change in the prompt / anatomy**
- Add to walking-pose prompts: "short compact stride, front foot landing roughly under the body not far ahead, body leaning very slightly forward over the front of the foot, not upright and not leaning back, slow deliberate steps".
- Add a check: "reject a walking pose with a long stride, a front foot planted far ahead of the body, or a backward lean". Quantified anchor for the coordinator (not for the image prompt): stride ~25% shorter than in flats, ~13 cm shorter than in low heels at high heel heights.

**Verification status: two-source verified** (Liu et al. 2026 motion-capture study + Avantelle; DecentFoot/Pizzolato corroborate the ~25% stride reduction).

---

## Cross-item notes for the coordinator (merge guidance)

- Items 71–73 and 79–80 form one chain: steep arch → ball bears ~90% → ball lands first → short stride + slight forward lean. Do not apply one without the others; a short stride with a heel-first landing, or a steep arch with a dangling (unloaded) ball, is internally inconsistent.
- Item 74 vs prior gait note: no contradiction once pose is specified — column near-vertical always; tip touches in standing, barely kisses in walking. Keep both rules with the pose attached.
- Item 72's "not too high" and item 71's "high and steep" are bounded by the same test: the ball must be visibly loaded. Use the ball-load test as the arbiter in the checklist.
- Item 77's tendon/vein detail is close-up only; do not add it to the full-body master prompt.
- Item 78's snug fit is a standing-pose rule; the known dynamic slide (peep narrows after ~10 min walking) is a separate walking-pose note already in the templates.
- No new heel-height numbers conflict with the hard rule: every source here treats 120 mm as the extreme no-platform case (4.7 in, >25° plantarflexion, ~90% forefoot load).
