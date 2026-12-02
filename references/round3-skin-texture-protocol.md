# Round 3 — Skin texture protocol: one photo at a time, per body part (2026-12-02)

Theory only, NO image generation. This file defines HOW the Round 3 skin-texture
pass is done — one real photo at a time, per body part. It does not claim the
visual pass itself is finished: this subagent is text-only and did not view
nude-model photographs (see Honest limit below). The protocol is the Round 3
deliverable; the visual execution against real photos is the open work it
governs, to be done in a live-browser / image-viewing pass.

Dead rules (unchanged): §0 face ≥95% vs A; §0.2 shoe block fixed, heel ≥120 mm.
Skin method base: round3-detail-measurement.md M3 (shared method, per-part
rows, tone check M3.3). This file adds the seven texture dimensions and the
逐张看 procedure.

## S0. Data source rule (user instruction)

- Adult sites are the MAIN data source for face/skin in this round: subjects
  nude, various poses, no clothes blocking, so face, hands, feet, legs and
  whole-body skin are visible, and the lifelike feeling is more direct and
  finer than in clothed photos.
- Login-walled / paywalled / age-gated sites do NOT count. Only sites whose
  page text was actually fetched with no login wall count as learned
  (round3-detail-adult-sites.md: 5 open sites actually learned; 13
  login-walled listed separately with open alternatives).
- Open alternatives that were verified open: Wikimedia Commons
  Category:Nude women, Line of Action / Quickposes / SketchDaily,
  Croquis Cafe, EroticBeauties / PornPics / Erome / Gallery of Nudes.
  Paid, not open: MetArt / Hegre / Femjoy / Zishy.
- Honest limit (stated in round3-detail-adult-sites.md and repeated here):
  text-only round — NO nude-model photograph was viewed, no pornographic
  media downloaded. "Learned" means page text was fetched. The AS-001–AS-040
  items are theory items grounded in fetched text + anatomy, flagged
  [UNMEASURED] / [SINGLE-SOURCE]. No number invented.

## S1. The seven texture dimensions (every part, every photo)

For each visible part, score each dimension Pass / Fail / Uncertain /
Cannot verify. A dimension is judged on a close crop where the part is
large enough — a part too small to judge is "cannot verify", not Pass.

| # | Dimension | What to read off the photo | Fake tell |
|---|---|---|---|
| T-a | 皱纹 (wrinkles / creases) | Lines follow muscle / joint direction; present only where the body bends or the face expresses | Wrinkles on a flat relaxed back; no creases at a bent knee/elbow |
| T-b | 肌理 (texture / grain) | Pores, fine lines, fine hairs visible at close crop; grain differs by site (eyelid finest, palm/sole thickest) | Poreless plastic anywhere; same grain on face and sole |
| T-c | 光泽 (sheen / gloss) | Localised: shinier on bony high points (ankle, dorsum ridge, cheekbone, collarbone), matte on fleshy areas | Uniform gloss over the whole body; matte bone + glossy flesh |
| T-d | 毛孔 (pores) | Largest on nose/cheeks, finer on forehead/chin; larger on chest/back than arms; visible at close crop | No pores at close crop; pores the same size everywhere |
| T-e | 青筋 (veins) | Where anatomy puts them and nowhere else: dorsal hand/foot plainly visible in many people; palm/sole almost none; great saphenous inner leg, small saphenous behind calf/ankle | Veiny palm or sole; raised purple network; veins on the abdomen |
| T-f | 暗纹 (dark lines / marks) | Strap/waistband/sock lines faint, horizontal, exactly where the band sat; stretch marks linear on hips/thighs/abdomen/breasts, red-purple new / white-silvery mature [SINGLE-SOURCE] | Dark lines with no band to explain them; random or mirrored marks |
| T-g | 汗毛 (vellus hair) | Fine vellus hairs visible only at close crop in side light; follicles as small dark dots at close crop; no hair on palm/sole | Hair on palm/sole; no vellus hair anywhere at close crop in side light |

## S2. Per-part texture rows (apply S1 to each part)

- **Face:** T-a expression lines follow muscle, none at rest in a young face.
  T-b pores largest nose/cheeks. T-c T-zone shinier than cheeks, soft glow on
  cheekbones, matte jawline. T-d see T-b. T-e temporal veins subtle, no blue
  network across the cheek. T-f none expected unless a strap sat there.
  T-g vellus hairs only at close crop in side light. Reject: F10 fail = reject
  under §8 (conflict with §0.1 noted in M1.3 — flagged, not resolved).
- **Hands (H1–H10):** T-a dorsal creases shallow (skin glides), palmar creases
  tethered. T-b dorsal thin/mobile, palmar thick/bound. T-c dorsal sheen
  localised. T-e ALL larger veins dorsal; palm almost no surface veins —
  veiny palm = H4 fail (reject). T-g no hair on palm. Dominant hand slightly
  larger / more veined / more callused; hands are not mirror clones.
- **Feet (T1–T15):** T-a transverse creases anchored at MTP/IP joints.
  T-b dorsal ~2 mm thin/mobile, plantar 4–5 mm, no hair, no surface veins.
  T-c shinier on bony high points (ankle, dorsum ridge), matte on fleshy
  areas. T-e dorsal veins plainly visible in many people. T-f faint redness
  at peep-toe rim, heel cup, over knuckles. T-g no hair on sole. Reject:
  T8 (skin texture) fail = reject under §8.
- **Legs (L1–L8):** T-a knee creases only when bent, ankle creases at front
  in plantarflexion. T-b shin thin over bone, calf thicker. T-c shin
  shinier than calf, knee shinier than thigh. T-e great saphenous inner leg,
  small saphenous behind calf/ankle — faint blue winding lines, not a raised
  purple network. T-f sock/stocking band lines faint, horizontal, exactly
  where the band sat. T-g follicles as small dark dots at close crop.
  In a 120 mm heel the calf is visibly shortened/contracted, Achilles taut
  or slack by phase — direction only, no 120 mm % quoted (G8, unmeasured).
- **Torso / arms:** T-a neck lines from flexion, waist folds when
  seated/bent, elbow creases when bent, no wrinkles on a flat relaxed back.
  T-b chest/inner arms thin, back thickest. T-c collarbones/shoulders/upper
  chest shinier, abdomen/back more matte. T-e forearms show veins
  (cephalic/basilic), abdomen almost none. T-f stretch marks per T-f above.
  T-g pores larger on chest/back than arms.

## S3. 逐张看 procedure (one photo at a time)

1. **One photo, one part at a time.** Open one real photo. Crop to one part
   until it is large enough to judge. Score S1 rows for that part on that
   photo. Then move to the next part in the same photo, then the next photo.
   Never score a part from memory of another photo.
2. **Compare against real skin, never against a previous B.** Compare each
   visible part against the same model's real skin in A / the real reference
   photos. If A does not show the part, compare against real-skin anatomy
   (§6 rows) and real reference photos of the same model if any exist —
   record which. Never compare B's skin against the previous generation's skin.
3. **A-vs-B photo comparison (face and skin, where it changed).** For each
   B, place A and B side by side and write, in words + with the photo
   reference: face — which F1–F8 item moved, and in which direction;
   skin — which S1 dimension on which part looks fake, and which row
   names it (e.g. "foot — T-e: veins on the sole"). Name the ROW first,
   before naming a fix. A fix that changes the wrong row wastes a generation.
4. **Cross-part agreement.** The same S1 row must agree across parts in the
   same image: face sheen localised + foot sheen uniform gloss = fail the
   fusion check (§7 X2 / §8 X5), even if each part passes alone. Record the
   cross-part row comparison explicitly.
5. **Tone, one person, one light (M3.3).** Compare tone part-to-part inside
   the same image under the one light of the shot. Face lighter than hands,
   or feet darker than legs with no lighting reason = composited. Tone varies
   by sun exposure as a gradient, not as mismatched patches. Gap G6 open:
   no number for how much lighter/darker — judge by eye against A, record
   "tone gradient judged against A, no number".
6. **Record per photo.** Photo source (site + URL, only actually-opened
   sites), part, crop used, S1 scores per row, A-vs-B notes, verdict.
   A photo with no record is unmeasured, not passed.

## S4. What this protocol does NOT settle

- No pore-size, hair-density, or vein-visibility range by tone/age
  (G1/G6, uncalibrated, orientation only). Do not write any skin figure
  into a prompt as a precise mm.
- No 120 mm biomechanics number (G8). Direction only.
- H7, H10, L2 remain UNTESTED proposals (round3-detail-hand-leg-
  verification.md). Do not promote them.
- The visual 逐张看 pass itself is open work for a live-browser /
  image-viewing pass. This file defines how it is done; it does not claim
  it was done by a text-only agent.
