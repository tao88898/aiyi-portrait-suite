# FAILURES.md — failure library, labelled, 2026-12-02

Labels A-E here are failure labels for this file only. They are not the root-cause taxonomy A-E in SKILL.md (A framing/geometry conflict, B wording too weak, C cross-model confusion, D model prior, E physically impossible in one frame); a failure here may carry a root-cause label from that taxonomy in the learning log.

## A — Face cropped out of the frame

- Date: 2026-12-02, final image and rose-slingback iteration 1.
- What happened: tight feet-only crop from the waist down; face cropped at the top of the frame, so the face could not be checked against the original.
- Cause: the prompt asked for close framing on the feet and the model kept tightening it over iterations; a low camera close to the feet and a full face in one frame fight each other.
- Fix: split into two images. Hero shot: full body from head to feet, entire figure in frame with space above the head and below the shoes, face fully visible, three-quarter face smiling, camera about 2.5-3 metres away at waist height. Shoe detail shot: low camera close to the feet. Do not ask for both in one image.
- Status: theory only, untested in a new image, 2026-12-02.

## B — Back-foot peep shows only one toe tip

- Date: 2026-12-02, intensive iterations 1 and 2, final image, appraisal image.
- What happened: front peep shows two toe tips; back-foot peep shows only one toe tip, twice after widening the opening in words, and again in the appraisal image.
- Cause: the back foot's opening faces away from the camera in a side profile; the opening is on the far side of the foot. Widening the opening in words does not help.
- Fix: rotate the back foot 30-45 degrees toward the camera, toes pointing toward the viewer, peep opening facing the camera, two toe tips visible in the back shoe exactly like the front shoe; the two feet must not be parallel. Angle is the fix, not width. Also check dynamically: the foot slides forward after about 10 minutes of walking, turning a two-tip peep into a one-tip peep.
- Status: theory only, untested in a new image, 2026-12-02. The 30-45 degree figure is a project test value; bounds below ~30 degrees hidden and above ~45 degrees foreshortened are two-source verified.

## C — Front heel back edge shows red instead of all black

- Date: 2026-12-02, final image and appraisal image.
- What happened: front heel back edge shows red; the heel stem is painted red instead of black.
- Cause: model confusion with the Lady Z model, where red runs up the heel back / the red sole wraps up the heel counter. The user asked for an all-black heel with red only on the sole.
- Fix: heel entirely black patent on all four sides, front, back, left and right, no red anywhere on the heel stem; vivid red only on the underside of the sole, visible as a thin red stripe along the bottom edge in side view; add the negative "do not paint the back of the heel red". Name the exclusion explicitly.
- Status: theory only, untested in a new image, 2026-12-02.

## D — Peep toe opening becomes a narrow slit

- Date: 2026-12-02, autonomous loop iteration 3.
- What happened: after narrowing the toe box to a sharp point, the peep opening became a narrow slit and toe tips were barely visible on the front foot.
- Cause: narrowing the toe box also narrowed the peep opening; the two were changed together.
- Fix: change one element at a time. Widen the peep opening slightly to show the tips of two toes clearly, while keeping the sharp pointed toe; do not change the head or the side-profile framing at the same time.
- Status: fixed in intensive iteration 1 for the front foot (two toe tips visible); back foot remained failure B.

## FB-19 — Using another person's photo as the canvas overrides the identity reference

- Date: 2026-12-03, white-jacket sitting photo.
- What happened: passing the original photo as the canvas made the output face the original person, not Aiyi.
- Cause: cross-model confusion — the canvas photo overpowers the identity reference.
- Fix: for any "make an Aiyi version of this photo", use single-A (c031) + text scene description only; never pass the original photo as canvas, never pass a generated B as canvas.
- Status: fixed in skill, 2026-12-03.

## FB-20 — Self-evaluation too lenient

- Date: 2026-12-03, 1F76 full-body white-jacket delivery withdrawn by the user.
- What happened: self-evaluation 7/7 PASS was delivered; the user said the face was not like Aiyi, below 95%.
- Cause: evaluation method wrong, not prompt weakness; self-scores ran systematically ~15-18 points high.
- Fix: 20-item / 100-point face self-evaluation, pass >= 95 only, key items cap at 89; face must first pass >= 95 in a half-body close-up (>= 30% of frame height) before a full-body inherits it; user "not like" always overturns self-evaluation.
- Status: fixed in skill, 2026-12-03.

## FB-21 — ID photos all look alike, full-body does not: face too small in frame loses identity

- Date: 2026-12-03, user pointed it out after 12 ID photos vs full-body application.
- What happened: 12 face models each made a front ID photo (face large in frame) and all looked like her; the same models in full-body application (face a small part of the frame) drifted into a generic face.
- Cause: identity reference only holds when the face is large enough; at small face size the model fills in its own generic face. ID-photo likeness is weak evidence for ranking A; ranking must come from full-body application.
- Fix: full-body shots use 3/4-body framing with the face >= 15% of frame height and feet/heels still in frame; head-to-toe shots with the face under ~10% of frame height are not attempted, not judged, not delivered. Verified 2026-12-03: 6号 E3D2, P004, 3/4 framing, user said "像".
- Status: fixed in skill, 2026-12-03.

## E — Forefoot platform becomes thin and loses its shape

- Date: 2026-12-02, autonomous loop iteration 3.
- What happened: platform became thinner and less sculpted than in iteration 2, after the toe and head were changed.
- Cause: the platform wording was dropped when the prompt was edited for the toe and head; the target shoe in the current master prompt has no platform (0 mm), so this failure applies to platform models such as Very Prive, not to the target shoe.
- Fix: for a platform model, restore the thick sculpted platform wording: platform thickest at the front, thinning toward the waist, touching the ground along its full length. For the target shoe, a platform is a fail, not a fix; do not add one.
- Status: recorded, 2026-12-02. Note the scope change: target shoe is 0 mm platform; Very Prive platform is 15-20 mm by version.
