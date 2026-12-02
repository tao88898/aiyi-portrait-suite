# Round 3 — Measurement methods (2026-12-02)

Theory only, NO image generation. This file defines HOW the checks in
`face-and-foot-realism.md` are performed. It does not add new checks and
does not change any reject rule: §0 (face ≥95% identical to A) and §0.2
(shoe block fixed, heel ≥120 mm) still govern. It operationalises §0.1,
§1.6, §5.2–§5.3, §6, §7, §8, and closes gaps G4 (numeric harness) and
G5 (video sampling) as *methods*, not as settled numbers.

Conventions carried over: `[SINGLE-SOURCE]` = found in only one source in
this pass; treat as provisional, never promote to a template rule.
`[CONFLICT]` = sources disagree; keep both values, do not merge.
`[UNMEASURED]` = no source in this pass gives a number. Numbers that
conflict across sources are kept as conflicts, not merged.

---

## M0. What this file is and is not

- **It is:** the procedure for running the F1–F15 face check, the angle
  check, the per-part skin check, and the video frame check, plus the
  definition of "calibrated" vs "uncalibrated" for the numeric harness.
- **It is not:** a pass/fail number. No ArcFace threshold is settled in
  this file (see M5). No per-item mm drift threshold is settled for most
  items (see §10.4: per-item thresholds mostly UNMEASURED, 192 in mouth
  alone). Until calibration is done, the human item check + blind check
  is the method; the numeric harness is a recording method, not a verdict.
- **One measurement record per B.** Every check below produces a record
  (see M6). A B with no record is not "passed" — it is unmeasured.

---

## M1. The 95% face identity check — method

§0.1 and §1.6 define *what* is checked. This section defines *how* the
check is run, step by step, so two runs of the same check give the same
verdict.

### M1.1 Setup — before any item is scored

1. **Anchor A is fixed and named.** Record the exact A file
   (e.g. `character_anchor_v1.png`). Never overwrite A. If A is a set
   (front + three-quarter + profile), record every file in the set and
   which angle each one covers (see M2). A B is always measured against
   the original A, never against a previous B, a "better" B, or a
   previous generation (§0, §1.4 seed/sampling, §7 rule 4).
2. **Side by side, same scale, unflipped.** Place A and B side by side
   at the same displayed scale, both unflipped. Never flip A or B —
   a mole, parting, or raised eyebrow switching sides is drift, not a
   mirror (§0.1 item 1, §1.4 mirror flip). If either image is
   horizontally flipped by the generator, that is itself a fail on F8
   (marks on the wrong side) and F9 (asymmetry reversed) — do not
   "correct" it by flipping back; record it as drift.
3. **Face fully in frame and large enough to judge.** Face must be
   fully in frame (not cropped at forehead/chin) and face height
   ≥~10% of frame height. If the face is <~10% of frame height, mark
   **"cannot verify"** — that is NOT a pass, it is a reject for the
   identity check (§0.1 item 2, §1.6 item 14, §8 X6). Use a
   face-detailer / regional re-check pass for full-body shots where
   the face is small; do not verify identity from the wide shot alone
   (§1.2 ADetailer, §7 rule 6–7). The check is run on the crop where
   the face is large enough — the hero crop for the face, the detail
   crop(s) for hands/feet — and the crop used is recorded.
4. **Same shot conditions or a recorded difference.** The check is
   only an identity check when the locked shot conditions hold
   (§1.5: ~1.5 m, eye level, 50–85 mm, soft slightly-above-and-front
   light, neutral expression). If B differs from A in distance, camera
   height, lighting direction, or expression, record the difference
   first — a difference in those variables is a confounder, not an
   identity verdict (§1.4). Do not score F1–F8 as "fail" for a
   difference caused by a known confounder; re-test with the
   confounder removed (§0.1 item 7, one variable at a time).
5. **One variable at a time.** If B fails the 95% check, change only
   one thing (identity block, adapter, CFG, seed, shot conditions)
   and re-test against A. Never change face and skin wording in the
   same test (§0.1 item 7, §7 rule 5). The record states which single
   variable changed since the previous B.

### M1.2 Scoring the F1–F8 item check

Score each of F1–F8 (full definitions in §1.6 / §3.3) as
**Pass / Fail / Uncertain / Cannot verify**:

- **F1** face outline/shape — jaw width, chin shape/point, cheekbone
  width, forehead height; face not slimmer, rounder, or longer in B.
- **F2** eye spacing & shape — inter-eye distance, eye size,
  almond/round shape, eyelid fold, inner/outer corner angle; eyes
  not enlarged or symmetrised.
- **F3** eyebrows — shape, thickness, arch position, height, and any
  left/right asymmetry.
- **F4** nose — bridge width/straightness, tip shape/size, nostril
  shape and width, nose length; nose not smaller/narrower (the common
  "beautified" drift).
- **F5** lips/mouth — lip thickness (upper vs lower), mouth width,
  Cupid's bow, mouth-corner position; mouth not fuller or more
  symmetrical than A.
- **F6** chin & jawline — chin prominence, jaw angle, under-chin/neck
  transition; no added/removed double-chin or jaw slimming.
- **F7** ears — size, shape, protrusion, visibility where visible;
  ears not "corrected" or omitted. **Limit:** if A has hair covering
  the ears, F7 is "cannot verify" in A itself — never invent a
  detailed ear for a hair-covered A (§10.2). A "cannot verify" on F7
  does not pass F7; it holds the check until an ear-visible A exists.
- **F8** moles/freckles/marks — every mole/freckle/scar present in A
  is present in B, on the correct side, in the correct position and
  size; no new marks added, none erased. Check left/right explicitly
  — never compare a flipped image.

**Verdict rule (unchanged from §0.1/§1.6/§8): fail any one of F1–F8
= reject B, regardless of the other items.** "Uncertain" on an F1–F8
item is not a pass: re-examine at larger scale / in the detail crop;
if still uncertain, record "Uncertain" and treat the check as
unresolved — do not promote the image. "Cannot verify" on any F1–F8
item (face too small, face cropped, ear covered in A) = reject for
that check (§8: "Cannot verify" on a reject item = reject for that
check; do not pass what cannot be judged).

**What "Uncertain" is for.** Uncertain is a holding state for items
where A itself is ambiguous (single-photo A: pupil, puffiness, pores,
flare are uncertain — §10.2: record the A↔A range across ≥2 photos
of A per item first). It is not a soft pass. An item scored Uncertain
because A is single-photo is resolved by adding a second real photo
of A, not by guessing.

**Proposed operationalisation (from Round 2 mouth file, NOT settled):**
≥95% operationalised as zero FAILs + ≤5 BORDERLINEs — proposed, NOT
an ArcFace cosine, and NOT adopted as the rule here until tested.
Recorded here so the proposal is not lost; do not quote it as the
standard. The standing rule remains: any F1–F8 fail = reject.

### M1.3 Scoring F9–F15 — recorded, not reject-on-fail

Score F9–F15 as Pass / Fail / Uncertain / Cannot verify, and record
each:

- **F9** asymmetry preserved (one eyebrow higher, smile pull,
  eye-size difference) — not averaged into symmetry.
- **F10** skin tone & texture realistic (pores, fine lines), not
  plastic-smoothed or over-sharpened by restoration. Note: F10 is
  the face's skin item; a fail on F10 is a reject under the merged
  checklist §8 ("fail it on the face (F10) … = reject"), while §0.1
  item 4 treats F9–F15 fails as "note and re-test with that variable
  isolated". **Kept as a conflict in method:** the two wordings
  disagree on whether an F10 fail alone rejects. Until resolved, an
  F10 fail is recorded as a reject under §8, and the conflict is
  flagged in the record — do not silently apply one wording.
- **F11** hairline & hairstyle — hairline shape, forehead exposure,
  parting side, hair length/texture/colour match the fixed identity
  block.
- **F12** expression — neutral, mouth closed, relaxed brow, same as A.
- **F13** age & makeup — apparent age and makeup level match A; no
  younger/beautified shift.
- **F14** framing / face size — face fully in frame, large enough to
  judge (the ≥~10% rule; see M1.1 item 3).
- **F15** blind "same person?" check — see M1.4.

A fail on F9–F15 (other than the F10 conflict above) is noted and
re-tested with that variable isolated; it is not an immediate reject
(§0.1 item 4). But a fail on F9–F15 that is also a symptom of an
F1–F8 drift (e.g. F13 "younger" caused by a slimmer jaw = F1 fail)
is recorded under the F1–F8 item as well — do not let a soft item
hide a hard fail.

### M1.4 The F15 blind check — method

F15 is the only item that does not compare features; it compares the
whole-person judgement. Run it as follows:

1. **Fresh viewer or a break.** Show A and B side by side to a
   viewer who has not scored F1–F8 on this pair (a fresh viewer), or
   to the same scorer after a break long enough that the F1–F8
   scores are not in working memory. Scoring F1–F8 first and then
   immediately answering F15 is not a blind check — the scorer
   already knows what they decided.
2. **Verbatim question, verbatim answer.** Ask exactly: "Are these
   the same person?" Record the answer verbatim — "same person",
   "sisters", "cousins", "looks similar but different", etc.
   (§1.6 item 15, §0.1 item 4). Do not paraphrase the answer into
   "pass" in the record; keep the words, then record the verdict
   separately.
3. **Verdict.** "Same person" = F15 Pass. "Sisters/cousins/similar
   but different" = F15 Fail. Any other answer = record verbatim and
   score Uncertain.
4. **F15 does not override F1–F8.** A B can pass F15 ("same person")
   and still fail F1–F8 (e.g. a mole moved side — a viewer may still
   say "same person" while F8 fails). F15 Pass never rescues an
   F1–F8 fail. Conversely, an F15 Fail with all F1–F8 passing means
   the item check missed something — record it, do not dismiss it,
   and re-examine the pair at larger scale before re-testing.

### M1.5 What the 95% check is NOT

- **Not an ArcFace number.** "95% identical" is the user's identity
  standard; it is not an ArcFace cosine value. Do not invent a 0.95
  ArcFace threshold (§0.1 item 5, §1.6). See M5 for the conflict.
- **Not a canon.** Never score A against a canon (facial thirds,
  fifths, 1.5× nose-width mouth, etc.). Canons fail in real people
  (§10.2: Saudi sample — eye gap wider than fissure in 55.9% M /
  74.7% F; nose wider than gap in 92% M / 56% F; facial thirds
  unequal, p<0.0001; mouth-width canon fails in ~half of people,
  Farkas). Score B against A, always.
- **Not a single-photo judgement where A is ambiguous.** Record the
  A↔A range across ≥2 photos of A per item first; single-photo A
  leaves pupil, puffiness, pores, flare uncertain (§10.2).
- **Not a comparison against a previous B.** Every B is measured
  against the original A, every time (§0, §7 rule 4).

---

## M2. The angle check — same angle in, same angle out

### M2.1 The rule

**A B shot is only an identity test at an angle that exists in the
reference set.** Same angle in, same angle out: front reference →
front B; three-quarter reference → three-quarter B; profile reference
→ profile B. Never invent an unseen angle: a B at an angle with no
reference photo is not a failed identity test, it is not an identity
test at all — mark it **"angle not in reference set — cannot verify
identity"** and do not score F1–F8 on it as a pass/fail.

Basis: §1.4 pose/yaw — non-frontal pose: source selfie at yaw >15°
starts a pair comparison at least 0.05 lower before diffusion begins
**[SINGLE-SOURCE]**; §1.5 reference-image rules — add front /
three-quarter / profile only when those angles are needed, and check
each new view against the original anchor before adding it; §1.6
drift table — "Side/profile views fail, front works: reference set
lacks that angle" → first fix is "add reviewed side-view reference;
test angles separately"; §1.2 InstantID — pose-locked by the
keypoint ControlNet, which is why it gives the highest similarity
and why it locks pose/expression/angle from the reference.

### M2.2 Angle classes (qualitative — no invented degree boundaries)

Use these classes; do not assign degree numbers to them beyond the
one sourced figure below:

- **Frontal** — both eyes fully visible, nose bridge seen head-on,
  both ears (where visible) roughly symmetric in the frame.
- **Slight three-quarter** — head turned so one side of the face is
  foreshortened but both eyes remain visible; the far eye is
  narrower in projection, not hidden.
- **Profile / near-profile** — one eye only (or one eye dominant),
  nose seen in silhouette, one ear dominant.

The only sourced yaw figure in this file: yaw >15° starts a pair
comparison at least 0.05 lower **[SINGLE-SOURCE]** (§1.4). That figure
is a warning that angle change costs similarity before generation
begins — it is not a class boundary, and it is not a pass line.
**[UNMEASURED]:** no source in this pass gives a degree boundary
between "slight three-quarter" and "profile", or a per-angle
ArcFace penalty table. Do not invent one.

### M2.3 Procedure

1. **Record the reference angle(s).** For each A file, record its
   angle class. The anchor A should be frontal or slight
   three-quarter (§1.4); add reviewed side-view references only
   when side views are actually needed (§1.4, §1.5).
2. **Record the B angle.** For each B, record its angle class from
   the image itself (head turn, eye visibility, nose projection) —
   not from the prompt that asked for it. A prompt that asked for
   "profile" and produced a three-quarter B is a three-quarter B.
3. **Match or hold.** If B's angle class matches a reference angle
   class, run the F1–F8 check against the reference at that angle
   (not against the frontal anchor if a three-quarter reference
   exists — compare like with like). If B's angle class has no
   reference, mark "angle not in reference set — cannot verify
   identity" and stop: do not score F1–F8, do not call it a pass,
   do not call it a fail. The fix is to add a reviewed reference at
   that angle (checked against the original anchor first), then
   re-test — not to score the unseen angle by eye against the
   frontal anchor.
4. **Angle change is a separate test.** A B that changes angle AND
   changes pose/outfit/background in the same test confounds the
   result. Test a new angle with everything else locked (§1.4,
   §7 rule 5).
5. **Angle is not an excuse for drift.** "B is at a different angle"
   does not explain away an F1–F8 fail at the matched angle. If the
   angle matches and F4 (nose) fails, the nose drifted — the angle
   did not cause it. Conversely, a B at a matched angle that fails
   only on an item the angle itself hides (e.g. F7 ears in a
   three-quarter view where the far ear is not visible) is scored
   "cannot verify" on that item, not Fail — and "cannot verify" on
   a reject item is a reject for that check (§8), so the image is
   held, not passed.

### M2.4 Angle and the adapters (method note)

- InstantID's keypoint ControlNet locks pose/expression/angle from
  the reference (§1.2). A B that must turn the head away from A's
  angle while using InstantID with KPS ControlNet is testing the
  adapter's lock, not identity — drop/disable the KPS ControlNet
  or switch to PuLID/FaceID for that test, and record which was
  used (§1.6 drift table).
- ReActor / face-swap repair is mediocre on profile angles or
  unusual lighting (§1.2) — a profile B repaired by ReActor is
  scored with that limitation recorded, not assumed fixed.

---

## M3. The skin check — method per body part

### M3.1 The shared method (all parts)

Skin is ONE system (§5.2): the same seven dimensions apply to face,
hands, feet, legs, and torso/arms; each part then adds its own
anatomy (§6). The check method is the same for every part; only the
anatomy rows change.

**The unified skin test (§5.3), run per visible part.** For every
visible part, ask the same four questions:
(a) is the texture visible at close crop,
(b) is the sheen localised,
(c) are veins/marks/hairs where anatomy puts them and nowhere else,
(d) does the tone match the rest of the body under this light?
Fail any one question on any visible part = note it; fail it on the
face (F10) or the foot (T8) = reject under the merged checklist (§8).

**Procedure per part:**
1. **Crop to the part.** Check the part on a crop where it is large
   enough to judge — the detail crop for hands/feet, the hero crop
   at 100% for torso/legs (§7 rule 6). A part too small to judge is
   "cannot verify", not Pass (§7 rule 6, §8 X6). Record which crop
   was used for each part.
2. **Compare against real skin, never against a previous B.**
   Compare each visible part against the same model's real skin in
   A / the real reference photos (§7 rule 4). If A does not show the
   part (e.g. A is a headshot and B shows hands), the comparison is
   against real-skin anatomy (§6 rows) and against real reference
   photos of the same model if any exist — record which. Never
   compare B's skin against the previous generation's skin.
3. **Score by row, not by impression.** Use the §6 template rows for
   the part (skin thickness, veins, wrinkles/creases, pores/hairs,
   sheen, pressure/compression, asymmetry) and score each row
   Pass / Fail / Uncertain / Cannot verify. When a part looks fake,
   name the ROW first (e.g. "hand — veins: palm shows veins")
   before naming a fix (§6.6). A fix that changes the wrong row
   wastes a generation.
4. **The same row must agree across parts.** If the face sheen is
   localised and the foot sheen is uniform gloss, the image fails
   the fusion check (§7 X2 / §8 X5), even if each part passes alone.
   Record the cross-part row comparison explicitly (§8 X5).
5. **A part not visible in the shot is NOT checked and NOT invented.**
   Do not write torso skin detail into a foot close-up prompt, and
   do not score a part that is not visible (§6.6, §7 rule 2).

### M3.2 Per-part method

**Face — skin (F10 + §6.1 rows).**
Check on the face crop at 100%. Rows: pores largest on nose/cheeks,
finer on forehead/chin; fine vellus hairs visible only at close crop
in side light; T-zone shinier than cheeks, soft glow on cheekbones,
matte on jawline; temporal veins subtle, no blue network across the
cheek; expression lines follow muscle direction, none at rest in a
young face. Reject rule: F10 fail = reject under §8 (see the M1.3
conflict note — the §0.1 vs §8 wording conflict on F10 is kept open
and flagged in the record). Tone is checked against A under the same
light (§5.2 rule 8); "whiteness" is not a target — do not lighten
skin to make it "cleaner".

**Hands — H1–H10 (§8, §6.2 rows).**
Check on a hand detail crop large enough to count fingers — a hand
too small to count fingers is "cannot verify" (§7 rule 7). Reject
items H1–H5 (finger count, finger order/length, knuckle creases,
dorsal-vs-palmar skin, nails); fail any H1–H5 = reject (§8).
H6–H10 (texture, sheen, veins, asymmetry, pose-phase) are
note-and-retest. Key rows: ALL larger veins are dorsal; palm shows
almost no surface veins — a veiny palm = H4 fail (reject). Dorsal
skin glides freely, so dorsal creases are shallow; palmar creases
are tethered. No hair on palm. Dominant hand slightly larger/more
veined/more callused; hands are not mirror clones.

**Feet — T1–T15 (§2.9/§3.3, §6.3 rows).**
Check on the foot/shoe detail crop (85–135 mm, ~1 m, ankle height —
§7 rule 6). Reject items T1–T5 (toe count, toe order/length, toe
spacing in pointed box, peep-toe visibility, arch/heel geometry at
≥120 mm); fail any T1–T5 = reject (§8). T6–T15 (contact, dorsum
relief, skin texture T8, creases, sheen, pressure signs, ankle
bones, asymmetry, walking-vs-standing, nail/skin colour) are scored
and recorded; T8 (skin texture) fail = reject under §8 (§5.3).
Key rows: dorsal skin ~2 mm, thin/mobile, veins plainly visible in
many people; plantar 4–5 mm, no hair, no surface veins; transverse
creases anchored at MTP/IP joints; sheen shinier on bony high
points (ankle, dorsum ridge), matte on fleshy areas; faint redness
at peep-toe rim, heel cup, over knuckles; toes pressed together in
the pointed box, no even gaps; left/right feet differ — never
mirror clones.

**Legs — L1–L8 (§8, §6.4 rows).**
Check on the hero crop at 100%. Rows: shin skin thin over bone,
calf thicker; great saphenous vein along the inner leg, small
saphenous behind calf/ankle — faint blue winding lines, not a raised
purple network; knee creases only when bent, ankle creases at front
in plantarflexion; hair follicles as small dark dots at close crop;
shin shinier than calf, knee shinier than thigh; sock/stocking band
lines faint, horizontal, exactly where the band sat; in a 120 mm
heel the calf is visibly shortened/contracted, Achilles taut or
slack by phase, ankle not at 90°. No 120 mm % is quoted (§2.7, G8).

**Torso / arms — L1–L8 (§8, §6.5 rows).**
Check on the hero crop at 100%. Rows: chest/inner arms thin, back
thickest; forearms show veins (cephalic/basilic), abdomen almost
none; neck lines from flexion, waist folds when seated/bent, elbow
creases when bent, no wrinkles on a flat relaxed back; pores larger
on chest/back than arms; collarbones/shoulders/upper chest shinier,
abdomen/back more matte; strap/waistband lines faint, horizontal,
exactly where the strap sat; stretch marks linear, on hips/thighs/
abdomen/breasts, red-purple when new, white-silvery when mature
**[SINGLE-SOURCE]**.

### M3.3 Tone check — method (one person, one light)

§5.2 rule 8 / §7 rule 9 / §8 X6: skin tone and undertone are the SAME
person across face, hands, feet, legs, and torso in the same image,
under the same light. Method:

1. Compare tone part-to-part inside the same image (face vs hands,
   hands vs feet, feet vs legs) under the one light of the shot —
   not against a remembered "correct" tone.
2. A face lighter than the hands, or feet darker than the legs with
   no lighting reason, = composited, not photographed (§5.2 rule 8).
3. Tone varies by sun exposure (face/hands/dorsal feet more exposed
   than torso) — but as a gradient, not as mismatched patches
   (§5.2 rule 8).
4. **Gap G6 is still open:** no source in this pass quantifies how
   much lighter/darker face vs hands vs torso should be. Do not
   write a number. Judge by eye against A; record "tone gradient
   judged against A, no number" in the record.

### M3.4 Skin numbers — orientation only

Skin-thickness figures in §5.2/§6 are orientation ranges from
Korean-adult samples and a systematic-review summary
**[SINGLE-SOURCE]**; they are NOT calibrated to this model's age,
tone, or body sites (G1). No pore-size, hair-density, or
vein-visibility range by tone/age exists in this file. Method rule:
**do not write any skin figure into a prompt as a precise mm.**
Use the figures only to order parts (eyelid thinnest, palm/sole
thickest, face thinner than back, dorsal hand/foot thin and mobile,
plantar/palmar thick and bound down).

---

## M4. Video — frame sampling method

§0 applies the 95% rule to video; G5 (video identity drift
unmeasured) is closed here as a *method*, not as data.

### M4.1 Sampling — which frames

Check identity on **multiple frames: start, middle, end, and any
pose/angle change** (§0.1 item 6). Minimum set:

1. **First frame** (start) — the frame the generator most often
   holds best; passing it proves nothing about the rest.
2. **Middle frame** — the temporal midpoint of the clip.
3. **Last frame** (end) — drift accumulates; the end is where
   compounding shows.
4. **Every pose/angle change** — the first frame after each head
   turn, body turn, camera move, or expression change. A head turn
   is an angle change (see M2): the frame after the turn is checked
   against the reference at the new angle, or held as "angle not in
   reference set" if no reference exists at that angle.
5. **Any frame a reviewer flags** — a frame that looks off on a
   fast scrub is added to the sample; the sample is not limited to
   the four above.

For a long clip, add one frame per distinct pose/phase segment
(e.g. standing → step → standing = at least one frame per segment),
not one frame per second — the sampling unit is the pose/angle
segment, not the clock. **[UNMEASURED]:** no source in this pass
gives a frame-count-per-second rule or a drift-rate-per-frame
number. Do not invent one.

### M4.2 What is checked per sampled frame

- **F1–F8 full item check on every sampled frame**, side by side
  against A, same scale, unflipped (M1.2). The frame must also meet
  the face-size rule (≥~10% of frame height) — a frame where the
  face is too small to judge is "cannot verify" for that frame,
  which fails the video (see M4.3), not a pass.
- **F9–F15 recorded per sampled frame** (M1.3), with F15 blind check
  run on at least the start, middle, and end frames.
- **Angle recorded per sampled frame** (M2.3): a frame whose angle
  has no reference is held, not passed.
- **Skin checked per sampled frame on the visible parts** (M3):
  sheen, veins, and pressure signs can change frame to frame as
  the light and load change; a frame where the skin turns plastic
  is a failed frame even if the face holds.

### M4.3 Fail rule

**Any sampled frame failing F1–F8 fails the video** (§0.1 item 6).
There is no "average across frames" and no "most frames passed":
one failed frame = failed video. A frame scored "cannot verify"
(face too small, face cropped, angle not in reference set) also
fails the video for that check — do not pass what cannot be judged
(§8 X6). The record lists the failing frame(s) by timestamp/frame
number and the failing item(s), so the fix can target one variable
(e.g. the adapter's behaviour at that angle, not the whole clip).

### M4.4 Dynamics — what is still theory-only

Dynamic mouth identity (smile stages, speech visemes) is theory-only
(§10.4). Method note: if the clip includes speech or a smile
developing, sample the viseme/smile stages as pose-change frames
(M4.1 item 4) and score F5 (lips/mouth) and F12 (expression) on each
stage against A — but there is no per-viseme drift threshold in this
file, so a stage that looks wrong is recorded as a fail on F5/F12
by the item check, not by a number. Expression change is a separate,
explicitly labelled test, never inside an identity test (§5.1).

---

## M5. Calibrated vs uncalibrated — definition and what calibration requires

### M5.1 The conflict (kept as a conflict — do not pick one)

ArcFace cosine thresholds from §1.6, all 2026-12-02, mutually
inconsistent — **no threshold is settled in this file:**

| Source | Threshold / range | Context |
|---|---|---|
| BioSignature API | 0.28 = same person | API threshold |
| Kahma ID-verification article (2026-09-02) | 0.30 pass line; ≥0.35–0.40 passport/visa | ID-verification pipelines |
| BaseTruth KYC doc | >0.40 = PASS | KYC doc |
| Ikomia UniFace | default 0.6 (range −1 to 1) | Verification algorithm default |
| Kahma headshot article | >0.6 usable, >0.75 strong, >0.85 excellent; practical target ≥0.90 | Headshot consistency **[SINGLE-SOURCE — inconsistent with the 0.30 article from the same publisher; different harness/model presumably]** |
| ResNet50+ArcFace model card | 0.1838 (90.60% accuracy on its own LFW split) | Model-specific, not transferable |

Comparative similarity numbers are equally unsettled (§1.3):
InstantID ~0.78, PuLID-Flux ~0.72, PuLID v1.1 (SDXL) ~0.69,
IP-Adapter FaceID Plus V2 ~0.62 in one comparison
**[SINGLE-SOURCE]**; a different source gives SD1.5+InstantID
~0.35–0.45, LoRA DreamBooth 0.25–0.38, single-image diffusion
0.18–0.26 **[SINGLE-SOURCE]**. Do not use any of these numbers as a
pass/fail line until measured on A vs B with one fixed harness.

### M5.2 Uncalibrated — the current state

A check is **uncalibrated** when any of these hold:

- No embedder is named (which ArcFace build, which weights).
- No alignment is named (112×112 five-point-aligned crop vs raw
  resize — up to 0.04 shift **[SINGLE-SOURCE]**).
- No A↔A ceiling has been measured (no score of A against other
  real photos of the same woman).
- No A↔other-women floor has been measured (no score of A against
  different women).
- A threshold is quoted from a source (0.28 / 0.30 / 0.40 / 0.6 /
  0.75–0.85) without showing it was measured on this A with this
  harness.

**Current status: uncalibrated.** Every ArcFace number in this file
is a conflict, not a line. Until calibration is done, 95% is judged
by the F1–F8 item check plus the F15 blind check — NOT by quoting
any ArcFace number as a pass line (§0.1 item 5). Do not invent a
0.95 ArcFace threshold.

### M5.3 Calibrated — what it requires

A numeric harness counts as **calibrated** only when ALL of the
following exist and are recorded together:

1. **One named embedder + version.** e.g. InsightFace buffalo_l or
   antelopev2, with the exact model/version recorded. Changing the
   embedder re-opens calibration — scores from different embedders
   are not comparable.
2. **One named alignment.** e.g. 112×112 five-point-aligned crop
   via InsightFace `face_align` style, identical landmark grid for
   A and B; do not auto-crop differently (§1.6 protocol item 1).
   Alignment choice shifts scores by up to 0.04
   **[SINGLE-SOURCE]** — record it.
3. **A↔A ceiling.** Score A against other real photos of the same
   woman (≥2, ideally more, different days/lighting/angles within
   the tested range). This is the ceiling: the highest similarity
   real photos of her reach. Record the distribution (range, not
   just a mean) and the photos used.
4. **A↔other-women floor.** Score A against different women
   (unrelated, similar age/appearance band). This is the floor:
   what "a different person who looks somewhat like her" scores.
   Record the distribution and the comparison set.
5. **A B-pass line set between floor and ceiling.** The line is
   chosen from the measured gap between the floor distribution and
   the ceiling distribution — not copied from a source. Record the
   line, the floor/ceiling distributions it sits between, and the
   margin on each side.
6. **Measurement protocol followed and recorded** (§1.6):
   detect + 5-point-align both faces; compute ArcFace cosine A↔B;
   record embedder name/version, crop size, and threshold used;
   run the check *after* any upscaler/restorer — or record pre-
   and post-restoration scores separately (GFPGAN/CodeFormer can
   shave 0.02–0.06 cosine **[SINGLE-SOURCE]**); score A↔A as the
   ceiling and A↔unrelated woman as the floor.
7. **Human side-by-side review remains mandatory.** Cosine alone
   misses drift humans see, and humans miss drift cosine catches
   (§1.6 protocol item 5). The numeric line sits *alongside* the
   F1–F8 item check — it never replaces it (G4). A B that clears
   the numeric line but fails F1–F8 is rejected. A B that fails the
   numeric line but passes F1–F8 + F15 is held for re-measurement
   (harness fault is possible), not auto-rejected on the number
   alone — until the harness has proven itself against the item
   check on real A↔B pairs.

### M5.4 What calibration does NOT do

- It does not prove hairstyle, makeup, or age match: ArcFace is
  deliberately invariant to hairstyle, makeup, and age — a high
  score does NOT prove those match (§1.6). Human review must cover
  them separately (F11, F13).
- It does not prove pose/glare/illumination are right: a portrait
  can clear cosine ≥0.30 yet fail on pose, glare, or illumination
  (§1.6).
- It does not transfer across embedders, alignments, or restorers.
  A line calibrated on buffalo_l + 112×112 aligned crops,
  pre-restoration, means nothing on antelopev2, raw resize, or
  post-CodeFormer scores.
- It does not turn "95% identical" into a cosine. The user's 95%
  is an identity standard judged by item check + blind check; the
  calibrated cosine is a supporting measurement, not the standard
  itself.

---

## M6. The measurement record — what to write down per B

Every B gets one record. Minimum fields:

```
B file:            [filename, generation settings: adapter, seed, CFG, steps, sampler]
A file(s):         [anchor file(s) + angle class per file]
Date / round:      [2026-12-02, Round 3]
Shot conditions:   [distance, lens, light, expression — locked or changed, and what changed]
Face size:         [face height as % of frame height; crop used for the check]
Angle:             [B angle class; reference angle matched or "angle not in reference set"]
F1–F8:             [Pass/Fail/Uncertain/Cannot verify per item]
F9–F15:            [Pass/Fail/Uncertain/Cannot verify per item; F15 verbatim answer]
Skin per part:     [per visible part: §6 rows scored; crop used per part; cross-part row agreement]
Video (if video):  [sampled frames by timestamp/number; per-frame F1–F8; failing frame(s)]
Numeric (if run):  [embedder + version, alignment, crop size, pre/post-restoration,
                    A↔B score, A↔A ceiling, A↔floor, threshold used — or "uncalibrated"]
Verdict:           [PASS / REJECT (item + reason) / HELD — cannot verify (item + reason)]
Single variable changed since previous B: [one item only, or "none — first test"]
```

**Verdict vocabulary (do not blur these):**
- **PASS** — all F1–F8 Pass, no reject item failed on any visible
  part, F15 "same person", and (for video) every sampled frame
  passed.
- **REJECT** — any F1–F8 fail, any T1–T5 / H1–H5 fail, F10/T8
  fail under §8, or (for video) any sampled frame failing F1–F8.
  State the item(s).
- **HELD — cannot verify** — any reject item scored "cannot verify"
  (face too small, face cropped, angle not in reference set, ear
  covered in A). Held is not passed; the image waits for a detail
  crop or a reference at that angle.
- **UNMEASURED** — no record exists. An unmeasured B is not a pass.

---

## M7. What is still unsettled (after this round)

1. **ArcFace threshold — still a conflict (Q39/G4, method defined,
   number not settled).** 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 /
   0.75–0.85 / ≥0.90 all appear in sources; the harness is
   uncalibrated until M5.3 items 1–7 are done on real A photos.
   Do not quote any of them as a pass line.
2. **Per-item mm drift thresholds — mostly UNMEASURED.** 192 in
   mouth alone (§10.4). The item check is Pass/Fail by eye against
   A until per-item thresholds are measured.
3. **F10 reject-status conflict — open.** §0.1 item 4 (F9–F15 fail =
   note and re-test) vs §8 (F10 fail = reject). Kept as a conflict;
   until resolved, an F10 fail is recorded as a reject under §8 and
   the conflict is flagged (M1.3).
4. **Angle class degree boundaries — UNMEASURED.** No source gives
   a boundary between slight three-quarter and profile, or a
   per-angle penalty table. Only the yaw >15° / ≥0.05 figure exists
   **[SINGLE-SOURCE]**.
5. **Video drift data — none yet (G5, method defined).** No
   frame-by-frame drift data exists; the sampling method (M4) is
   defined but untested. No frames-per-second rule, no drift-rate
   number.
6. **Skin numbers by tone/age — uncalibrated (G1, G6).** No
   pore-size, hair-density, or vein-visibility range by tone/age;
   no quantified sun-exposure tone gradient. Orientation only.
7. **Hand/leg/torso checklists — untested (G2, G3).** H1–H10 and
   L1–L8 are anatomy-grounded proposals with zero generation
   evidence; the reject lines (fail H1–H5 / T1–T5 = reject) are
   framework proposals, not tested rules.
8. **Dynamic mouth identity — theory-only (§10.4).** Smile stages
   and speech visemes have no per-stage drift threshold.
9. **120 mm biomechanics — still missing (G8).** No source tested
   120 mm exactly; leg/calf rows rely on lower-heel direction.
   Do not quote a 120 mm %.
10. **The ≥95% operationalisation (zero FAILs + ≤5 BORDERLINEs) —
    proposed, not adopted.** From the Round 2 mouth file; recorded
    in M1.2, not the standing rule.
11. **Licensing — unresolved.** InsightFace-derived tools inherit
    non-commercial/research-only terms per one 2026 research doc
    **[SINGLE-SOURCE]**; verify per weight file before any
    commercial use (§1.2).

---

## Sources

All methods in this file operationalise material already sourced in
`face-and-foot-realism.md` §0.1, §1.2–§1.6, §2.9, §3.3, §5–§9,
§10.2–§10.4 (2026-12-02). No new sources were consulted for this
round; no new numbers were introduced. Where this file restates a
number, the flag from the source section travels with it.
