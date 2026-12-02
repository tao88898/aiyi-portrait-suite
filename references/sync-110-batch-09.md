# Sync-110 batch 09 — items 81–90, knowledge only, no image generated

Date: 2026-12-02. Researcher: subagent batch 09.
Target shoe (all items): black patent peep-toe stiletto, pointed toe, small fish-mouth opening showing only the tips of the first two toes, vivid red sole as a thin stripe, light tan lining.
**HARD RULE: heel must be at least 120 mm, never below 12 cm, in every template and checklist in this file.**
Heel taste from the user's 7 photos: extremely thin, tall, straight, black, small tip, directly under the heel cup.
Sources: browser.search, browser.open-equivalent search results, and `/opt/hatch/bin/image-search` across the 100-site list (brands, retailers, forums, social, video, Chinese shopping, shoemaking/encyclopaedia groups). No live browser used. No image generated.

---

## 81. Weight transfer not drawn — video must show ball loading before lift-off

**Sources**
- blog.erikdalton.com — "Heel Wedge Angle and Ball-Walking" (https://blog.erikdalton.com/heel-wedge-angle-and-ball-walking/)
- mysimulator.uk — "The Gait Cycle: The Biomechanics of Walking" (https://www.mysimulator.uk/articles/gait-cycle-biomechanics/)
- Springer systematic review/meta-analysis, "Effects of high-heeled shoes on lower extremity biomechanics and balance in females" (link.springer.com/article/10.1186/s12889-023-15641-8)
- Image-search: runway mid-stride photo (Pinterest) — one foot forward bearing weight, the other behind lifting off; side-profile photo of a foot lifted with heel off the ground, ball visible, arch defined, tendons showing (pinterest.fr / i.pinimg.com)

**What I learned**
- Normal barefoot gait runs heel → ball → toe → push-off. In heels of 3 inches / ~75 mm and up the heel carries very little weight and the ball of the foot bears the bulk of the load during push-off (Erik Dalton).
- The gait cycle splits into stance (~60%) and swing (~40%). Inside stance: terminal stance / heel-off runs ~30–50% of the cycle — the heel rises and body weight shifts forward onto the ball of the foot in preparation for push-off; pre-swing / toe-off (~50–60%) is the final push of the toes against the ground (mysimulator.uk).
- The meta-analysis confirms the mechanism: walking in high heels produces greater ground reaction forces earlier, with an anterior (forward) shift in plantar pressure versus flats/barefoot, and the changes concentrate in the knee and foot–ankle complex (Springer).
- In the image-search results the readable walking moment is always the same: front foot flat on the ball with the heel just leaving the ground, back foot already lifted with toes still in contact, arch flexed, tendons visible on top of the foot. A still that shows both heels planted flat reads as standing, not walking, even if the pose is a stride.
- This matches the existing anatomy note ("a video cannot fake the weight transfer, and the eye reads a fake when the foot does not load the ball of the foot before lift-off") and gives it a citable gait-phase basis.

**What should change in the prompt / anatomy**
- Add a video shot-list rule to `prompt-templates.md` (video framing template): every walking shot must include the terminal-stance frame — heel rising, weight visibly on the ball of the foot, toes still in contact, arch flexed — before the toe-off frame. Do not accept a walking clip whose only frames are both heels planted or both feet airborne.
- Add to `heel-anatomy.md` (video framing section): gait order in 120 mm heels is ball-load → toe push-off; heel strike is minimal because the heel tip barely touches the ground (already recorded for the 120 mm ball-forward gait). The ball-load frame is the authenticity test for video.
- Prompt wording for a video brief: "walking slowly, show the heel lifting off the ground while the ball of the foot stays loaded, arch flexing, then the toes pushing off; heel tip barely kisses the ground, it does not plant flat."

**Verification status: two-source verified** (Erik Dalton + mysimulator.uk gait phases, corroborated by the Springer meta-analysis and by image-search walking photos).

---

## 82. Left/right foot size difference — one foot slightly longer/wider, use real feet

**Sources**
- restonyc.com — "Which foot is usually bigger?" (https://www.restonyc.com/which-foot-is-usually-bigger/), summarising Krauss et al. 2018 (920 adults), Chhiber et al. 2018 (200 adults), Smith et al. 2021 (513 children)
- scienceinsights.org — "Why Are My Feet Two Different Sizes" (https://scienceinsights.org/why-are-my-feet-two-different-sizes-causes-fixes/), citing SATRA Technology and PubMed
- researchgate.net — "Morphometric analysis of bilateral variations in the anatomy of foot" (Int J Anat Res 2017, 400 females aged 5–21)

**What I learned**
- Foot asymmetry is the normal human pattern, not a defect: only ~15% of adults have feet of precisely the same dimensions; ~60% of people have one foot slightly larger than the other (restonyc.com, across ~2,000 participants in three studies).
- Which side is larger: Krauss 2018, Chhiber 2018 and Smith 2021 all found the right foot larger in ~58–62% of people, the left larger in ~25%, equal in ~15%. The morphometric study likewise found the right foot longer and wider than the left in both sexes, with statistically significant bilateral asymmetry in foot length in nearly all age groups.
- Magnitude: SATRA data (via scienceinsights.org) — only ~1 in 100 people have left and right feet the same length to within 0.1 mm; ~19 in 100 in the UK differ in length by more than 4 mm (roughly half a shoe size); ~2 in 100 differ by 8 mm or more (close to a whole size). Length and width must be judged separately — one foot can be wider without being longer.
- Nuance / conflict to flag: scienceinsights.org cautions that the larger foot is "not reliably the right or the left" and handedness does not predict it, while the pooled studies above do show a right-foot majority (~60%). Treat "right foot usually larger" as a tendency, not a rule; the safe prompt fact is "the two feet differ" not "the right foot is bigger."
- Practical consequence already in the log: shoes are bought to fit the larger foot, and a size too big on the smaller foot makes it slide forward and crowds the toes more — which connects directly to the peep-toe failure mode (item 84 / earlier peep work).

**What should change in the prompt / anatomy**
- Add to `heel-anatomy.md` (foot anatomy section): real feet are asymmetric — ~85% of people have one foot slightly longer or wider, typically by a few mm up to half a size; only ~1% match within 0.1 mm. A generated pair of feet that are perfect mirror images reads as artificial.
- Prompt wording: "two real feet, not mirror images — one foot very slightly longer and wider than the other, a few millimetres only, the difference visible in how each foot sits in its shoe, not exaggerated." Never specify which side is larger; let it vary.
- Checklist addition: in the shoe-detail shot, check that the two feet are not identical clones (same toe length, same arch, same peep fill on both sides). A subtle difference is a pass signal, not an error.

**Verification status: two-source verified** for the asymmetry itself (restonyc.com pooled studies + SATRA via scienceinsights.org + morphometric study). **Single-source flagged:** the exact "right foot larger in ~60%" figure rests on restonyc.com's summary of three studies; scienceinsights.org disputes the side rule — keep the side unspecified in prompts.

---

## 83. Toes curled inside the shoe, not visible through the peep

**Sources**
- goodrx.com — "Claw Toe: Symptoms, Causes, and Treatments" (https://www.goodrx.com/conditions/musculoskeletal/claw-toe)
- bonefix.co.nz — "Claw Toes and Hammertoes" (http://bonefix.co.nz/portals/160/files/Claw%20Toe.pdf)
- sarkarimirror.com — "High Heels and tight shoes can lead to Claw Toes" (https://sarkarimirror.com/high-heels-and-tight-shoes-can-lead-to-claw-toes/)
- thefreelibrary.com — "Managing deformities of the toes" (https://www.thefreelibrary.com/Managing+deformities+of+the+toes-a0479299891)

**What I learned**
- In a pointed toe box the toes cannot lie flat: the joint where the toe meets the foot (MTP) bends upward while the middle (PIP) and end (DIP) joints bend downward, so the toes curl down into the sole of the shoe — the claw position (GoodRx; bonefix.co.nz). High heels plus a narrow toe box are the classic cause; the foot is constantly pushed downhill into the toe wall, "toes squished like an accordion" (bonefix.co.nz).
- The curl is functional, not just deformity: wearers grip/curl the toes to keep balance and to keep the shoe on, especially in backless or loose-fitting heels; people with high arches curl the toes more to maintain balance when walking (GoodRx). Long-term, toes held curled can stay curled even out of the shoe; in elderly women toes can end up permanently folded across one another (already in round-2 log).
- Consequence for the peep opening: curled toes withdraw from the opening. What shows through a small fish-mouth peep is the tip/nail of a toe that is bent downward at the end joint — the visible tip is short, the toe does not extend straight out toward the viewer, and the knuckle line sits back inside the shoe. A generator that draws long straight toes poking out of the peep is drawing the opposite of the real mechanics.
- Hammer toe (single-toe bend, usually the 2nd toe, often the longer toe) differs from claw toe (multiple toes, MTP up + PIP/DIP down); in a pointed 120 mm pump the second toe, if longer than the big toe (Greek foot), is the one most likely to be bent to fit (thefreelibrary.com; bonefix.co.nz).

**What should change in the prompt / anatomy**
- Add to `heel-anatomy.md` (toe cleavage / peep section): inside a pointed 120 mm pump the toes are curled down at the end joints, gripping the sole; only the short, flat nail tips show through the peep. The visible tips must look like the ends of curled toes, not straight toes extended out of the shoe.
- Prompt wording: "toes curled down inside the shoe, gripping the sole, only the short tips of the first two toes visible through the peep opening, nails flat, toes not poking out past the shoe."
- Checklist addition: reject when toes look straight, extended, or splayed out of the opening; reject when a toe tip sticks out past the front edge of the shoe (already a rule — this is the mechanism behind it).

**Verification status: two-source verified** (GoodRx + bonefix.co.nz on the claw mechanism; corroborated by sarkarimirror.com and thefreelibrary.com).

---

## 84. Sweat, friction, insole pressure marks — real wear details not in knowledge

**Sources**
- heelsman.com — "Daily Foot Care for High Heel Wearers: Cracks and Calluses" (https://heelsman.com/daily-heel-care/)
- patient.info — "Blisters on Feet: Causes, Treatment, and Prevention" (https://patient.info/foot-care/foot-blisters)
- thepodiatrycentre.com.au — "Tips to Avoid Blisters in High Heels" (https://www.thepodiatrycentre.com.au/five-tips-avoid-blisters-high-heels/)
- buckeyefootcare.com — "What You Should Know About High Heels and Foot Blisters" (https://www.buckeyefootcare.com/blog/what-you-should-know-about-high-heels-and-foot-blisters)
- Image-search (3 results): worn black heels with tan insole discoloured/peeling at the heel and a turquoise insole heavily stained with dark sweat marks at heel and arch (x.com / pbs.twimg.com); worn white heels with insoles heavily stained dark brown/black with sweat marks and debris (flickr); nude patent heel with a dark foot-shaped sweat stain marking the ball and arch area, fainter toward the heel (finncdn.no)

**What I learned**
- Where wear shows, in order: (1) the insole — a dark, foot-shaped sweat stain centred on the ball and arch, fainter toward the heel; discolouration and peeling of the insole near the heel cup; (2) the heel-cup lining — fraying, moisture darkening, adhesive patches/tape where the lining has worn; (3) the skin — red pressure marks after wear, blisters at the ball of the foot, the back of the heel and the toes, calluses/corns from the narrow toe box (heelsman.com; patient.info).
- Mechanism: blisters are friction + heat + moisture — hot or moist feet are more vulnerable to friction, and high heels force pressure onto a small area, often the ball of the foot; shoes worn without socks (as here) make it worse (patient.info). A slightly loose heel rubs from constant movement; an overly tight upper presses one concentrated spot; the wrong pitch increases forward slide, which increases toe-box friction (heelsman.com).
- The image-search photos confirm the text exactly: the sweat stain is foot-shaped and darkest under the ball/arch — the same place the load data (item 85) says the weight sits. A worn shoe's insole tells the same story as the gait data.
- Important scope note: these are wear details, and the user's target images are product-style shots of shoes that read as new. Wear marks are a realism layer for "worn/real" renders, not a default. A brand-new shoe with a stained insole would read as dirty, not realistic. The check is: *if* the brief says worn/real, the wear must follow this pattern; if the brief says new, the insole stays clean light tan.

**What should change in the prompt / anatomy**
- Add a short "worn-shoe realism (optional layer, not default)" section to `heel-anatomy.md` (materials/insole): foot-shaped dark sweat stain on the insole, darkest at the ball and arch, fainter at the heel; slight darkening/peeling at the heel cup; faint red pressure mark on the skin at the ball and at the back of the heel after wear; callus at the ball from repeated load. Never a uniformly dirty insole, never stains on the patent upper.
- Prompt wording (only when a worn look is asked for): "lightly worn: faint dark foot-shaped sweat mark on the light tan insole, darkest under the ball of the foot, slight darkening inside the heel cup, clean black patent upper."
- Checklist addition: if wear is shown, it must sit where the load sits (ball/arch first) — a stain under the heel only, or on the upper, is wrong.

**Verification status: two-source verified** (heelsman.com + patient.info + podiatry centre on friction/blister/pressure marks; image-search photos independently show the same foot-shaped insole sweat stain at ball/arch).

---

## 85. Forefoot load data not in prompt: 75% at 75 mm, ~85–90% at 120 mm

**Sources**
- michiganfootdoctors.com — "High-Heeled Footwear and Foot Health" (https://www.michiganfootdoctors.com/high-heel-footwear-biomechanics-foot-pathology/) and "High Heel Foot Damage 2026" (https://www.michiganfootdoctors.com/high-heel-foot-damage-podiatrist/)
- blog.erikdalton.com — "Heel Wedge Angle and Ball-Walking" (https://blog.erikdalton.com/heel-wedge-angle-and-ball-walking/)
- pubmed.ncbi.nlm.nih.gov — "The effects of increasing heel height on forefoot peak pressure" (https://pubmed.ncbi.nlm.nih.gov/10063777/; MDPI full text https://www.mdpi.com/1930-8264/89/2/75)
- itmedicalteam.pl — Jabbar et al. 2020, "Prevalence of Forefoot Pain among High Heel Wearing Female Teachers and Students" (https://www.itmedicalteam.pl/articles/prevalence-of-forefoot-pain-among-high-heel-wearing-female-teachers-and-students-of-different-universities-in-faisalabad-106162.html)
- UMC Utrecht — Speksnijder et al. 2005, "The higher the heel the higher the forefoot-pressure in ten healthy women" (researchinformation.umcutrecht.nl)

**What I learned**
- Baseline (flat shoe): ~40% forefoot / ~60% heel in quiet standing (Michigan Foot Doctors; matches the anatomy file's "40 percent heel and 60 percent forefoot" — note the file states it heel-first, same numbers).
- The rule of thumb, two sources: every inch (~25 mm) of heel height shifts ~25% more body weight onto the forefoot. At a 3-inch (~75 mm) heel, 75–80% of body weight is borne by the metatarsal heads (Michigan Foot Doctors). Erik Dalton states the same endpoint differently: in high heels the ball bears ~90% of body weight and the heel ~10%.
- Measured peak pressure (not load share): F-Scan in-shoe study, 35 women — peak forefoot pressure rose 63% from sneaker to 2-inch heel, +30% from 2-inch to 3-inch, +110% from sneaker to 3-inch heel; pressure shifts toward the first metatarsal and the hallux (PubMed/MDPI). Utrecht study (10 women): +30% peak pressure central forefoot, +34% medial forefoot, high vs low heels (Speksnijder 2005). Jabbar 2020 cites the same 75% figure: at 2.5 inches, forefoot pressure is increased by 75%.
- The 120 mm figure: 120 mm ≈ 4.7 inches. Extrapolating the ~25%-per-inch rule from the 75 mm / 75–80% anchor gives ~85–90% of body weight on the forefoot at 120 mm, with the heel tip carrying only ~10–15% as a trailing stabiliser. **This is an extrapolation, not a directly measured value** — no study in this search measured load share at 120 mm / 4.7 in. The direction and the 75 mm anchor are verified; the 120 mm number is a reasoned estimate. It is consistent with the anatomy file's already-recorded "ball-forward gait, heel tip barely touches the ground" and with the earlier "85–90%" note in the 100-site sweep summary.
- Terminology care: "75% at 75 mm" means ~75% of body weight carried by the forefoot (load share). Some sources phrase the same data as "forefoot pressure increased by 75%" (a relative increase vs flats) — these are different numbers that happen to coincide near 75 mm. In prompts use the load-share phrasing only, and never quote a pressure-increase percentage as a load share.

**What should change in the prompt / anatomy**
- Add to `heel-anatomy.md` (foot and arch anatomy section), replacing the single "75% at 75 mm" line with the anchored ladder: flat ~40% forefoot; 75 mm (~3 in) ~75–80% forefoot; 120 mm (~4.7 in) ~85–90% forefoot (extrapolated from the ~25%-per-inch rule, not directly measured); heel tip ~10–15% at 120 mm, a trailing stabiliser, barely touching the ground.
- Prompt wording (pose/gait, not numbers — generators do not need the percentages, they need the visible consequence): "weight almost entirely on the balls of the feet, about nine tenths of the weight forward, heel tips barely kissing the ground, body slightly forward, short stride, arches fully loaded and flexed." Keep the numbers in the anatomy notes and out of the image prompt itself.
- Add the terminology warning to the anatomy file so a future merge does not mix "75% load share" with "75% pressure increase".

**Verification status: two-source verified for the 75 mm anchor** (Michigan Foot Doctors + Erik Dalton + Jabbar 2020, plus the F-Scan measured study). **Single-source flagged / extrapolation:** the ~85–90% figure at 120 mm is extrapolated from the per-inch rule, not directly measured at 120 mm — label it as an estimate in the anatomy file.

---

## 86. Face cropped out — split into two shots: full-body with face, and shoe detail shot

**Sources**
- trygoodside.com — "How to Take Full Body Pictures of Yourself With Your Phone" (https://www.trygoodside.com/guides/full-body-pictures-of-yourself/)
- framecoach.runyardlabs.com — "How to Take Good Pictures of Someone on iPhone" (https://framecoach.runyardlabs.com/guides/how-to-take-good-pictures-of-someone/) and "Full Body Photo on iPhone: Distance, Height and Zoom" (https://framecoach.runyardlabs.com/guides/full-body-photo-iphone/)
- debbiephotos.com — "How to Take Full-Body Self-Portraits Alone" (https://www.debbiephotos.com/how-to-take-full-body-self-portraits-alone/)
- Image-search: studio full-length portraits, body angled three-quarters, head turned to camera, smiling, entire figure in frame (shutterstock.com results)

**What I learned**
- The failure is a framing conflict, not a prompt-wording failure: a low camera close to the feet (which the shoe detail needs) and a full face in the same frame fight each other. The photography guides all solve it the same way — change the camera, not the subject: step back instead of tilting (debbiephotos.com: "when your entire body will not fit, try increasing the camera-to-subject distance first; backing up changes the framing while keeping the camera more level").
- Full-body numbers, consistent across all three guides: camera at waist height (~100 cm for a ~170 cm adult), level or tilted up only ~5–7°; distance ~2 m at 1× phone zoom, ~3.5 m at 2×; head near the upper grid line with space above it, feet just above the bottom edge with a sliver of ground underneath. "Leave extra room around your intended position — above your head, below your feet, beside both arms" (debbiephotos.com); cropping slightly afterwards is easy, recreating a shot because a shoe was cut off is not.
- The task's 2.5–3 m distance sits between the 1× (2 m) and 2× (3.5 m) figures — it is the right distance for a moderate telephoto / 2× framing, or for a taller subject. The existing round-2 template ("camera about 2.5 to 3 metres away at waist height") is therefore consistent with these guides, and this batch confirms it rather than changing it.
- The two-shot split is already in `prompt-templates.md` (round-2 corrections: hero shot + shoe detail shot). This batch adds the external confirmation and the numbers behind it. Never crop at the ankles or knees (framecoach: "never cut at the ankles or the knees"); a feet-only crop is a legitimate second shot, never the hero shot.

**What should change in the prompt / anatomy**
- No change to the split itself — it is already in the templates. Add the numbers as the rationale in `prompt-templates.md` (hero shot section): waist-height camera, 2.5–3 m distance (≈2× zoom framing), space above the head and below the shoes, never crop at ankles/knees.
- Add a hard checklist rule: the hero shot fails if any of these is true — face cut at forehead/chin, shoes cut at ankle, no space above the head, no ground visible under the shoes. The shoe detail shot fails if the face is expected in it at all — it is feet-only by design.
- Prompt wording to keep (already in templates): hero — "full body shot from head to feet, entire figure in frame with space above the head and below the shoes, face fully visible"; detail — "low camera close to the feet, feet only, no face in frame."

**Verification status: two-source verified** (trygoodside.com + framecoach.runyardlabs.com + debbiephotos.com all agree on waist height, ~2 m at 1× / ~3.5 m at 2×, space above head and below feet). The split itself was already in the templates from round 2; this batch confirms it.

---

## 87. Face changed — must be the same face as the original photo, unchanged

**Sources**
- pict.ai — "How to Keep the Same Face Across AI Images" (https://pict.ai/blog/how-to-keep-same-face-in-ai-images/)
- ud.hk — "AI Character Consistency: Same Face in Every Image" (https://www.ud.hk/en-US/resources/ai/ai-character-consistency-2026-09-02)
- theneuralbase.com — "Face consistency across images" (https://theneuralbase.com/multimodal-generation/learn/intermediate/face-consistency-across-images/)
- linkedin.com — Joe Apfelbaum, "How to make character sheets for consistent AI characters" (https://www.linkedin.com/pulse/how-make-character-sheets-consistent-ai-characters-joe-apfelbaum-ycsac)

**What I learned**
- Identity is a reference problem, not a prompting problem: "Text alone cannot describe a face precisely enough, so consistency comes from feeding the model an image of the subject on every generation" (ud.hk). "AI faces change because most image generators sample a new image from noise every time they run" (pict.ai). No wording, however detailed, can carry a face; only the reference image can.
- The working discipline, consistent across all four sources: (1) designate one canonical reference image and feed it back on every single generation; (2) never generate from a generation — "if you use output number four as the reference for number five, small errors compound and by image twelve you have a different person" (ud.hk); (3) change only one variable per generation (outfit, pose, background, or framing — never the face and the shoes in the same step); (4) keep the face large, well lit, and not hidden by extreme angles, glasses, heavy makeup or strong shadows (pict.ai).
- What to check: facial proportions, eye spacing, nose bridge shape, jaw width, cheek structure, mouth shape, brow position, skin texture, overall head geometry (pict.ai). Check likeness again after retouching and upscaling, since finishing tools can alter features too (pict.ai).
- The multi-angle reference matters: front, three-quarter and profile give the model geometry, and "geometry is what survives a change of pose" (ud.hk). A single front reference is weaker when the target pose turns the head.
- This is exactly the failure mode in this project's own log: iteration 2 lost the front face when the pose changed to side profile, and the fix was to resume from the earlier snapshot and change only the head — i.e. change one variable, keep the reference.

**What should change in the prompt / anatomy**
- Add to `prompt-templates.md` (hero shot section) a face-identity rule: "same face as the reference photo, unchanged — same face shape, eye spacing, nose, jawline, cheekbones, lips, eyebrows, skin tone; do not beautify, slim the face, enlarge the eyes, or change the age. Edit the original photo; do not regenerate the face. Change only the shoes and the pose in this step."
- Add a workflow rule to the skill (for the coordinator to place): always resume/edit from the original photo snapshot for face work; never use a generated image as the face reference for the next generation; check the face against the original after every step, including after upscaling.
- Checklist addition: face check compares eye spacing, nose bridge, jaw width and cheek structure against the original photo — a "pretty similar" face is a fail; it must be recognisably the same person.

**Verification status: two-source verified** (pict.ai + ud.hk + theneuralbase.com + LinkedIn character-sheet guide all agree: reference image every time, one variable at a time, never generate from a generation).

---

## 88. Face angle wrong — must be three-quarter face smiling

**Sources**
- adorama.com — "A Photographer's Guide To Face Angles" (https://www.adorama.com/alc/a-photographers-guide-to-face-angles/)
- hsmuniversity.org — "The face: angles, eyes and expression" (https://www.hsmuniversity.org/us/course/phot-220-portrait-photography/lesson-5-the-face-angles-eyes-and-expression)
- remote-expeditions.com — "How to Use Facial View, lighting, focal length and Camera Angle to take Flattering Portraits" (https://remote-expeditions.com/photography-guide/how-to-use-facial-view-lighting-focal-length-and-camera-angle-to-take-flattering-portraits/)
- mariyaharley.com — "The best angles for photos, and why they work" (https://mariyaharley.com/best-angles-for-photos)

**What I learned**
- Three-quarter view defined: the face turns partly away so the far ear disappears and the far cheek narrows, while both eyes remain visible. It is "the most common and generally most flattering portrait angle, adding depth and shape" (hsmuniversity.org); "the crowd-favorite angle… the ¾ view" (adorama.com).
- The angle in degrees: head turned 30–45° away from the camera, face returning to the lens, chin forward and slightly down (mariyaharley.com); 15–30° off-centre also cited for a gentler version. The boundary test: if the tip of the nose crosses or touches the outline of the far cheek, or the far eye nearly disappears behind the nose, the turn has gone too far for three-quarter — turn back slightly so some cheek shows beyond the nose, or go fully to profile (hsmuniversity.org). Adorama: "make sure the tip of the subject's nose doesn't break the plane of their far cheek."
- Technique: start facing the camera fully, turn the head to one side just until the far ear is no longer visible, then bring the eyes back to look at the lens (remote-expeditions.com). Forehead slightly forward toward the camera, chin very slightly down — the "turtle" technique — defines the jawline and avoids a soft/double chin (hsmuniversity.org; remote-expeditions.com).
- Smiling: a genuine (Duchenne) smile involves the muscles around the eyes as well as the mouth — crinkled eye corners, lifted cheeks — while a forced smile is mouth-only and reads as polite rather than happy; viewers distinguish them reliably. A held smile freezes and looks forced, so capture it as it arrives (hsmuniversity.org). For this project the target is the original photo's smile, reproduced — not a new expression invented by the model.
- This confirms and sharpens the existing template ("head turned toward the camera for a three-quarter face, same smiling face") and the iteration-3 log entry, which already recorded a passing three-quarter smiling face.

**What should change in the prompt / anatomy**
- Sharpen the hero-shot wording in `prompt-templates.md` from "three-quarter face smiling" to: "three-quarter face: head turned 30 to 45 degrees away from the camera, far ear not visible, both eyes visible and looking at the lens, nose tip not crossing the far cheek line, chin slightly down, same smiling face as the reference photo, genuine smile with crinkled eye corners and lifted cheeks."
- Checklist addition: reject a hero shot when the face is full frontal (flat, both ears visible — wrong angle, not a failure of identity), full profile (one eye only), or when the nose tip touches/crosses the far cheek outline (turned too far); reject when the smile is mouth-only with flat eyes (forced smile).
- Note for the coordinator: the face-angle rule and the face-identity rule (item 87) are separate checks — angle can be right while identity is wrong, and vice versa. Check both.

**Verification status: two-source verified** (adorama.com + hsmuniversity.org + remote-expeditions.com + mariyaharley.com agree on the 30–45° turn, far ear hidden, both eyes visible, nose-not-crossing-cheek boundary).

---

## 89. Camera too low, only feet, head cropped — full body 2.5–3 m, waist-height camera

**Sources**
- trygoodside.com — "How to Take Full Body Pictures of Yourself With Your Phone" (https://www.trygoodside.com/guides/full-body-pictures-of-yourself/)
- framecoach.runyardlabs.com — "Full Body Photo on iPhone: Distance, Height and Zoom" (https://framecoach.runyardlabs.com/guides/full-body-photo-iphone/) and "How to Take Good Pictures of Someone on iPhone" (https://framecoach.runyardlabs.com/guides/how-to-take-good-pictures-of-someone/)
- debbiephotos.com — "How to Take Full-Body Self-Portraits Alone" (https://www.debbiephotos.com/how-to-take-full-body-self-portraits-alone/)
- stunna-app.com — "How to Look Taller in Photos: 5 Camera Tricks" (https://stunna-app.com/blog/how-to-look-taller-in-photos)

**What I learned**
- The failure mechanism: a camera at ground/floor level pointed up can only fit a whole person by tilting steeply, which stretches the legs, shrinks the head, shows a lot of sky, and — when the model tightens the frame to keep the feet large — crops the head. Ground-level camera is a shoe-detail position, not a full-body position. The guides are explicit: "leaning the phone against something on the ground means it points up at you, so the photo shows you from below with a lot of sky behind" (trygoodside.com); "a strong tilt starts to stretch the legs, shrink the head and show a lot of sky, which looks odd" (stunna-app.com).
- The correct full-body setup, all sources agreeing: camera at waist height (~100 cm for a ~170 cm adult, ~59% of height), level or tilted up only ~5–7°; distance ~2 m at 1× zoom, ~3.5 m at 2×; head near the top of the frame with space above, shoes near the bottom with a sliver of ground under them; never crop at the ankles or knees (framecoach; trygoodside.com; debbiephotos.com).
- The task's 2.5–3 m: consistent with the 2× framing (3.5 m) for a standard adult, and with 1× for a taller subject or a wider frame with more headroom. Keep 2.5–3 m as the hero-shot distance; do not shorten it to 2 m without also widening the lens, or the head/feet margins vanish.
- Waist height matters because it is roughly halfway down the body, so the head and feet are about the same distance from the lens and neither end dominates (trygoodside.com). Eye-level camera tilted down has the opposite fault: head larger, legs shorter, bottom half of the photo fills with ground.
- Relation to item 86: same fix, different symptom. Item 86 is the crop itself; item 89 is the camera height that causes it. Both are solved by the two-shot split — the low camera belongs to the shoe detail shot only.

**What should change in the prompt / anatomy**
- Already in the templates (round-2 hero shot: 2.5–3 m, waist height). Add the mechanism note so the rule is not lost in a future merge: "a ground-level camera cannot hold a full body and a face in one frame; it forces a steep upward tilt, stretched legs, a small head, and a cropped face. Full body = waist-height camera. Low camera = shoe detail shot only, feet only, no face expected."
- Prompt wording to keep: hero — "camera about 2.5 to 3 metres away at waist height, level, slight upward tilt only"; detail — "low camera close to the feet" (separate shot).
- Checklist addition: hero shot fails if the camera reads as ground-level (visible sky behind the head, legs stretched, head small) even when the face happens to be in frame — the proportions are the tell.

**Verification status: two-source verified** (trygoodside.com + framecoach.runyardlabs.com + debbiephotos.com + stunna-app.com agree on waist height, 2–3.5 m distance by zoom, and the ground-level failure mode).

---

## 90. Camera too high, shoe becomes small dot at bottom — camera at ankle height, close to floor

**Sources**
- reviewstook.com — "How Camera Height Affects Photos: High, Eye Level and Low" (https://reviewstook.com/how-camera-height-affects-photos/)
- glass.photo — "High Angle and Low Angle" (https://glass.photo/photography-terms/high-angle-and-low-angle)
- popphoto.com — "Quick Tip: Get on the Same Level as your subject" (https://www.popphoto.com/how-to/2012/01/quick-tip-get-same-level-your-subject-0/)
- openhousepictures.co.uk — "8 Types Of Camera Angles & How to Use Them in Your Photography" (https://www.openhousepictures.co.uk/8-types-of-camera-angles-and-how-to-use-them-in-your-photography)
- Image-search: low-angle shoe photos — legs and feet filling the frame against a dark background, heel shape and red sole readable (vecteezy.com); tight rear view at ankle height, red sole in sharp focus (pinterest / messagu.ru)

**What I learned**
- The failure mechanism: a high angle makes the subject look smaller and swaps the background for the ground (reviewstook.com; glass.photo). From standing height, the feet are the farthest part of the body from the lens, so perspective shrinks them; the shoe ends up a small shape at the bottom of the frame with the floor as its background. PopPhoto's rule is "get on the same level as your subject" — for a shoe, that means the lens at the shoe's own height.
- The fix, already in the anatomy file from round 2 (SwainUK: "lens a few centimetres off the road, ankle height"): camera a few centimetres off the floor, at ankle height, never standing height. "From standing height a shoe is a small shape at the bottom of the frame, from ankle height it becomes the subject and the background falls away." This batch confirms that with general photography sources: a low angle makes the subject larger and stronger in the frame (reviewstook.com: "a low camera makes subjects tower against the sky"; glass.photo: "a low angle does the reverse — the subject grows against the frame").
- The image-search results confirm the visual: ankle-height shots fill the frame with the shoe, heel and sole readable, background falling away; the standing-height equivalent would show the same shoe as a small detail at the bottom.
- Scope warning — do not over-apply: ankle height is the rule for the shoe detail shot only. The hero full-body shot uses waist height (items 86/89). A full-body shot taken at ankle height would stretch the legs, shrink the head and risk the item-89 crop failure. The two shots have opposite camera heights by design; the prompt must never ask for both heights in one image. Also keep the camera level at ankle height — tilting up steeply from the floor distorts the shoe (wide-lens + low-angle distortion, popphoto.com).

**What should change in the prompt / anatomy**
- Already in the templates (video framing template: "camera a few centimetres off the road, ankle height, never standing height"). Add the still-photo version to the shoe detail shot wording in `prompt-templates.md`: "camera at ankle height, a few centimetres off the floor, level, close to the feet, shoe filling the frame, heel shape and red sole stripe readable; do not shoot from standing height — from standing height the shoe becomes a small shape at the bottom of the frame."
- Checklist addition: shoe detail shot fails if the shoe occupies only a small area at the bottom of the frame, or if the floor dominates the background (both are standing-height tells). Pass = shoe large in frame, background fallen away, heel/sole readable.
- Add the scope note to the anatomy file: ankle height = shoe detail shot; waist height = hero shot; never mix the two heights in one prompt.

**Verification status: two-source verified** (reviewstook.com + glass.photo + popphoto.com agree a high angle shrinks the subject; the ankle-height shoe rule was already in the anatomy file from SwainUK and is confirmed here, plus image-search low-angle shoe photos).

---

## Cross-item notes for the coordinator

- Items 86, 89 and 90 are one system, not three fixes: hero shot = waist-height camera, 2.5–3 m, full body with face; shoe detail shot = ankle-height camera, a few cm off the floor, feet only. Any prompt that asks for a low camera AND a full face, or a high camera AND a readable shoe, is internally contradictory and will fail the way the final image did.
- Items 87 and 88 are separate checks on the same face: identity (same person as the original photo — reference problem, never regenerate from a generation) and angle (three-quarter, 30–45°, both eyes visible, nose not crossing the far cheek, genuine Duchenne smile). A shot can pass one and fail the other.
- Items 81 and 85 are the same physics from two sides: the 120 mm heel (≥120 mm, never below 12 cm) puts ~85–90% of body weight on the forefoot (extrapolated — flag it as such), so the ball-load frame is the video authenticity test and the curled-toe / sweat-stain details (items 83, 84) are where that load shows up on the foot and the insole.
- Item 82's asymmetry is subtle (a few mm) and must never be exaggerated into visibly mismatched shoes; the two shoes stay the same style and size pair, the feet inside them differ slightly.
- Item 84's wear details are an optional realism layer for worn renders only; the default product-style shot keeps the light tan insole clean.
