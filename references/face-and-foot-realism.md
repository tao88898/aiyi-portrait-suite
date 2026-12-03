# Face and foot realism — fused branch (2026-12-02)

## §0 CORE RULE — NON-NEGOTIABLE, FIRST, ABOVE ALL OTHER RULES

**When the user gives image A, output image B — whether image or video — the
face must NOT drift. The output face must be at least 95% identical to the
original face.**

- This is the core rule of this whole skill. It outranks every other rule in
  this file, including the heel rule below. If a shot cannot hold the face to
  ≥95%, the shot is rejected, no matter how good the shoes, the pose, or the
  skin look.
- "95% identical" means: same person, same face shape, same eyes, same nose,
  same mouth, same chin/jaw, same ears where visible, same moles/freckles/
  marks on the correct side, same natural asymmetry, same hairline, same
  apparent age and makeup level. It does NOT mean "looks similar", "same
  style", "a pretty face like A's", or "a cousin/sister of A".
- It applies to every output: still image and video, hero shot and detail
  crop, full body and close-up. A video frame that drifts is a failed frame,
  even if the first frame passed.
- It applies to A only. Never measure B against a previous B, a previous
  generation, or a "better" version. Every B is measured against the original
  A, every time.

### §0.1 How 95% is checked (verification — theory only, no generation)
1. **Side-by-side against A, never against a previous B.** Put A and B side
   by side, same scale, unflipped. Never flip A or B — a mole, parting, or
   raised eyebrow switching sides is drift, not a mirror.
2. **Face fully in frame and large enough to verify.** Face must be fully
   in frame (not cropped at forehead/chin) and large enough to judge the
   F1–F8 items. If the face is <~10% of frame height, mark "cannot verify"
   — that is NOT a pass, it is a reject for the identity check. Use a
   face-detailer / regional re-check pass for full-body shots where the
   face is small; do not verify identity from the wide shot alone.
3. **Item check F1–F8 = reject on any fail.** F1 face outline/shape, F2 eye
   spacing & shape, F3 eyebrows, F4 nose, F5 lips/mouth, F6 chin & jawline,
   F7 ears, F8 moles/freckles/marks (correct side, position, size; none
   added, none erased). Fail any one of F1–F8 = reject B, regardless of
   the other items. See §1.6 and §3.3 for the full F1–F15 list.
4. **F9–F15 must also be recorded.** F9 asymmetry preserved, F10 skin tone
   & texture realistic, F11 hairline & hairstyle, F12 neutral expression,
   F13 age & makeup, F14 framing/face size, F15 blind "same person?"
   check with the verbatim answer. A fail on F9–F15 is noted and re-tested
   with that variable isolated; a fail on F1–F8 is an immediate reject.
5. **95% is a human + measurement judgement, not a single number.** No
   ArcFace threshold is settled in this file (see §1.6 and Q39: sources
   conflict 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85). Until a
   threshold is calibrated on real A↔A pairs (ceiling) and A↔other-women
   pairs (floor) with one named embedder + alignment, 95% is judged by
   the F1–F8 item check above plus the F15 blind check — NOT by quoting
   any ArcFace number as a pass line. Do not invent a 0.95 ArcFace
   threshold: "95% identical" is the user's identity standard, it is not
   an ArcFace cosine value.
6. **Video:** check identity on multiple frames (start, middle, end, and
   any pose/angle change), not only the first frame. Any frame failing
   F1–F8 fails the video.
7. **One variable at a time.** If B fails the 95% check, change only one
   thing (identity block, adapter, CFG, seed, shot conditions) and
   re-test against A. Never change face and skin wording in the same test.

## §0.2 SECOND DEAD RULE — SHOE BLOCK IS FIXED (choice made at generation time)

**Rule 2, also dead, alongside §0:** the shoe block is fixed in the prompt and never dropped or softened. Default shoe: black patent leather, pointed toe, peep-toe showing only the toe tips, stiletto heel ≥120 mm (EU 37/38), red sole, no platform, heel entirely black on all four sides. Shoe choice — match the shoe to the image/outfit, or keep the default shoe — is decided at generation time, not during learning, and whichever is chosen is then fixed for that shot.
- §0 (face ≥95%) and this shoe rule are the two dead bottom rules. Skin realism (§5–§6) is the icing on top: it makes a 100-point image, but it never overrides either dead rule.
- If a shot cannot hold both dead rules, the shot is rejected, no matter how good the skin looks.

Hard rule: heel ≥ 120 mm, never below 12 cm, measured at size EU 37/38.
Theory only — no image generation in this branch. Research date 2026-12-02.
User instruction (2026-12-02 17:22): two branches to learn, fused into one thing —
(1) face identity: output B must keep the same face as reference photo A;
(2) foot realism: the foot in the peep-toe stiletto must look like a real human foot —
skin state, wrinkles, texture, veins, lustre, pores, fine hairs — as close to a real
person as possible.

User correction (2026-12-02 17:24): the foot is only ONE EXAMPLE of skin state.
The second branch is WHOLE-BODY SKIN: face, hands, feet, legs, torso/arms — the
same skin rules (wrinkles, texture, lustre, pores, veins, dark marks, fine hairs,
tone/whiteness) apply everywhere, with each part's own anatomy added on top.
Framework round (2026-12-02, this file §5–§9): build the underlying framework
first — standards, per-part template, fusion rules, merged checklist, open gaps —
theory only, NO image generation. The foot sections (§2) stay as the worked
example; they are not the whole of branch 2.

This file fuses both branches. The face and the foot are checked in the SAME image,
with the SAME discipline: one fixed anchor, one variable at a time, no generic
beauty words, no chaining B→B, verify against the original, never the previous output.

Sources are dated 2026-12-02. `[SINGLE-SOURCE]` = found in only one source in this
pass; treat as provisional, never promote to a template rule. Numbers that conflict
across sources are kept as conflicts, not merged.

---

## 1. Branch 1 — Face identity preservation

### 1.1 Core idea: identity is an embedding, not a text description
Text alone cannot identify one person. "Long brown hair, brown eyes, oval face"
describes a category; reusing those words still produces different eye spacing,
nose shapes, or jawlines.
- Source: https://imastudio.com/blog/ai-character-face-consistency — 2026-12-02

### 1.2 Mechanisms (strongest → most flexible)
- **IP-Adapter / FaceID** — training-free. Standard IP-Adapter conditions on CLIP
  image embeddings (what the image looks like). FaceID replaces CLIP with a
  face-recognition embedding from InsightFace (buffalo_l), a 512-dim ArcFace vector
  encoding facial geometry. Ships a companion LoRA (typical strength 0.5–1.0 in one
  source; ~0.8 in another). Without it FaceID is inconsistent across poses.
  FaceID Plus V2 adds CLIP-Vision: "who is this person" + "what does this image
  look like". Strongest on SD1.5; SDXL ports widely reported weaker; no native
  Flux FaceID model as of the sources checked. FaceID gives a stylized,
  recognizable likeness, not a photoreal replica **[SINGLE-SOURCE for the
  "not photoreal replica" phrasing]**.
  Sources: https://comfy.icu/node/IPAdapterFaceIDV2 ;
  https://artificialguy.com/blog/character-consistency-reference-based-vs-lora/ ;
  https://aiofm.info/en/guides/pulid-vs-instantid-vs-faceid ;
  https://theneuralbase.com/multimodal-generation/learn/intermediate/face-consistency-across-images/ — all 2026-12-02
- **InstantID** — highest raw similarity, pose-locked. Identity injection plus a
  ControlNet fed by 5 face keypoints (eye centres, nose tip, mouth corners).
  The keypoint path is what gives the highest similarity — and why it locks
  pose/expression/angle from the reference. Skipping the ControlNet half loses
  ~0.06 similarity **[SINGLE-SOURCE]** but recovers pose flexibility. SDXL only
  in the stable ComfyUI node; repo in maintenance-only mode since 2025-04-14.
  Sources: https://aiofm.info/en/guides/pulid-vs-instantid-vs-faceid ;
  https://github.com/mohamedabdallah-14/prompt-to-asset/blob/HEAD/docs/research/15-style-consistency-brand/15a-consistent-character-and-mascot.md ;
  https://eastondev.com/blog/en/posts/ai/20260821-comfyui-face-identity-consistency/ — 2026-12-02
- **PuLID** — best identity-vs-flexibility trade-off (per 2024–2026 comparisons).
  ArcFace (identity) + CLIP-Vision (visual context), trained with a contrastive
  alignment loss that punishes style leakage, so identity transfers without
  dragging the reference's lighting, pose, or aesthetic along. Supports SDXL and
  Flux.1 [dev/schnell]; only one of the three with a mature Flux build. Method
  parameter: `fidelity` / `style` / `neutral`.
  Sources: https://aiofm.info/en/guides/pulid-vs-instantid-vs-faceid ;
  https://github.com/mohamedabdallah-14/prompt-to-asset/blob/HEAD/docs/research/15-style-consistency-brand/15a-consistent-character-and-mascot.md — 2026-12-02
- **PhotoMaker** — multi-reference stacked ID. Encodes 1–4 ID images into a single
  stacked ID embedding. PhotoMaker v2 adds a dedicated ID encoder, closing much
  of the gap with InstantID while preserving text editability better.
  **[SINGLE-SOURCE for the v2 claim]**.
  Source: https://github.com/mohamedabdallah-14/prompt-to-asset/blob/HEAD/docs/research/15-style-consistency-brand/15a-consistent-character-and-mascot.md — 2026-12-02
- **LoRA / DreamBooth** — training-based, strongest fidelity, highest cost.
  Rank 16–32, 10–30 images, rare trigger token, captions describing everything
  *except* the subject's identity so identity collapses onto the token.
  Reported workflow: 15–30 curated photos, 1,000–3,000 steps, lr ~1e-4
  **[SINGLE-SOURCE]**. LoRAs capture likeness more accurately than embeddings
  (embeddings "merely activate pieces of existing information", LoRAs "bring new
  information into the network"), but they constrain expression variety: they
  encapsulate the most common expressions in training data, typically
  neutral/smiling. Hardest expressions across all methods: biting lip, pouting,
  puppy-dog eyes, kissing with closed eyes.
  Sources: https://github.com/mohamedabdallah-14/prompt-to-asset/blob/HEAD/docs/research/15-style-consistency-brand/15a-consistent-character-and-mascot.md ;
  https://artificialguy.com/blog/character-consistency-reference-based-vs-lora/ ;
  https://kahma.io/knowledge/what_are_the_most_effective_ai_headshot_consistency_techniques_for_professional_results.php — 2026-12-02
- **ControlNet** — pose/structure, not identity by itself. Guides spatial
  structure/pose; IP-Adapter guides facial identity; they compose. When
  ControlNet guidance is applied, faces often drift/change identity unless an
  identity adapter is also present. IP-Adapter scale and ControlNet scale
  interact multiplicatively in practice, not additively (0.5 × 0.5 = 0.25
  effective influence) **[SINGLE-SOURCE]**.
  Source: https://theneuralbase.com/controlnet/learn/intermediate/face-preservation-with-ip-adapter/ — 2026-12-02
- **Face-swap post-processing (ReActor / inswapper)** — repair, not generation.
  Detects the target face, lifts identity from the source via ArcFace embedding,
  paints it over with `inswapper_128`. Community workflow: "IP-Adapter gets you
  80% there, ReActor gets you the rest of the way" **[SINGLE-SOURCE for the 80%
  figure]**. Ceiling: open inswapper model is 128×128, frozen/unmaintained for
  years; raw swap looks soft on a large image, hence face restoration
  (CodeFormer/GFPGAN) + upscaling matter. Good for portraits/one face; mediocre
  on profile angles or unusual lighting. Best use here: a *repair pass* after
  generation, not the primary identity method — especially for full-body shots
  where the face is small.
  Sources: https://comfy.icu/node/ReActorFaceSwap ;
  https://eastondev.com/blog/en/posts/ai/20260821-comfyui-face-identity-consistency/ ;
  https://www.charmloop.ai/learn/pro/face-identity — 2026-12-02
- **Small faces lose identity — ADetailer / face-detailer pass.** In SDXL
  wide/full-body compositions the head may occupy only a fraction of the
  1024×1024 canvas (often <64×64 latent pixels); SDXL's highest-resolution level
  lacks cross-attention, so facial micro-geometry is under-sampled → smoothed
  contours, asymmetrical eyes, plastic skin. Fix: automated face detection +
  regional re-denoising (ADetailer) after the main generation. This directly
  explains the project's "face cropped out / face too small to judge" failure:
  if the face is small in B, identity cannot be verified or preserved,
  regardless of the adapter used. **[SINGLE-SOURCE for the <64×64 latent-pixel
  figure]**.
  Source: http://yiha.ai/blogs/sdxl-ai-image-generator-adetailer-setup-for-consistent-characters — 2026-12-02
- **Licensing — unresolved.** FaceID / InstantID / PuLID / ReActor all inherit
  InsightFace's non-commercial/research-only terms through the ArcFace embedder,
  per a 2026 research doc; PhotoMaker-V1 is claimed commercial-safe because it is
  CLIP-only, but that claim was itself corrected once in the same doc. Treat
  licensing as *unresolved — verify per weight file before any commercial use*.
  **[SINGLE-SOURCE]**.
  Source: https://github.com/aspros18/remove-ai-watermarks/blob/HEAD/docs/synthid-robust-identity-research.md — 2026-12-02

### 1.3 Comparative similarity numbers — do not quote as fact without re-testing
One comparison (ArcFace cosine, **[SINGLE-SOURCE]**, figures attributed there to
the InstantID paper benchmark — not independently verified): InstantID ~0.78,
PuLID-Flux ~0.72, PuLID v1.1 (SDXL) ~0.69, IP-Adapter FaceID Plus V2 ~0.62.
Conflicting ranges elsewhere: prompt-only reference workflows 60–75%
face-similarity vs well-trained LoRA 85–95% **[SINGLE-SOURCE]**; SD1.5+InstantID
~0.35–0.45, LoRA DreamBooth 0.25–0.38, single-image diffusion 0.18–0.26
**[SINGLE-SOURCE]**. Do not use any of these numbers as a pass/fail line until
measured on A vs B with one fixed harness.
Source: https://aiofm.info/en/guides/pulid-vs-instantid-vs-faceid — 2026-12-02

### 1.4 What changes face shape / appearance (A→B)
| Factor | Effect | Implication for A→B |
|---|---|---|
| Camera distance (perspective) | Close selfie enlarges nose/central features; substantial apparent nasal enlargement at ~12 in / 30.5 cm; ~1.5 m portrait essentially no meaningful difference. A clinical-photography study measured ~18% increase in selected midface dimensions at 8 in, ~12% at 12 in. | Keep A and B at the same implied distance: ~1.5 m, eye level, 50–85 mm full-frame equivalent. Do not compare a close selfie A against a distant full-body B. |
| Focal length | From the same camera position, changing focal length mainly changes framing; changing *distance* changes perspective. Wide-angle is associated with distortion mainly because it encourages close shooting. | Specify lens + distance together, e.g. "85 mm, shot from 1.5 m". Focal length alone is not a fix. |
| Camera height / angle | Slightly above eye level (10–15° down): eyes larger, face narrower, jaw more defined. Below eye level: chin/nostrils/underside emphasised. Head turn changes projected widths of forehead/cheekbones/jaw. | Lock camera at eye level (or the same slight-above angle in A and B). A high/low angle in B is a *different face*, not a failure of the adapter. |
| Lighting direction / quality | Harsh overhead light: deep shadows under brow/nose/chin, one cheek sunken. Side light emphasises contours/asymmetry. Soft diffused front light evens skin tone and minimises harsh contrast. | Lock soft, slightly-above-and-front light (window at ~45° is the cited sweet spot). Do not change lighting and pose in the same test. |
| Expression | Smiling lifts/spreads cheeks, changes lower-face outline; jaw clench, lip pose, brow lift all move landmarks. InstantID overfits the reference expression; LoRA training data biases to neutral/smiling. Attribute editing (even with InstantID) measurably degrades ArcFace matching. | Lock neutral, mouth-closed, relaxed-brow expression in both A and the identity anchor. Treat expression change as a separate, later test. |
| Age / makeup / hairstyle | Age, makeup, hairstyle are *appearance* changes that ArcFace is trained to be invariant to — but generators are not: they leak them into identity. Hair/age/build are identity anchors in prompt practice. Face-recognition embeddings deliberately collapse hairstyle/makeup/age variation into one cluster, so a high ArcFace score does **not** prove hairstyle/makeup match. | Fix hairstyle, makeup (natural/minimal), and apparent age verbatim in the identity block. Verify them by eye, not by ArcFace score. |
| Resolution / face size in frame | Small face = under-sampled micro-geometry (§1.2 ADetailer). Upscalers/restorers (GFPGAN/CodeFormer) smooth micro-texture and subtly alter landmark geometry. | Face must be large in frame for the identity check; generate at high resolution; use a face-detailer pass for full-body shots. |
| Cropping / framing | Cropping or zooming into a close selfie does not remove the perspective created at capture. Aggressive centre-cropping introduces alignment noise in ArcFace measurement. | Never crop A tightly to "fix" it; use the full, aligned face crop for measurement and a separate full-frame view for human review. |
| Pose / yaw | Non-frontal pose: source selfie at yaw >15° starts a pair comparison at least 0.05 lower before diffusion begins **[SINGLE-SOURCE]**. | Anchor A should be frontal or slight three-quarter; add reviewed side-view references only when side views are actually needed. |
| Seed / sampling randomness | Each seed starts from a different noise map; changing seed, prompt, or reference shifts cross-attention / embedding → face changes. "First image looks like the client, the tenth looks like a cousin." Regenerating from a generated image (img2img on B) injects artefact-laden latents and accelerates degradation. | Lock seed, sampler, scheduler, CFG, steps for a test batch; change one variable at a time; always regenerate from the original anchor A, never from B. |
| CFG scale | High CFG (7–12) pulls the latent trajectory off the identity manifold toward prompt-conditioned style directions; each regeneration away from the original seed typically drops cosine by ~0.02–0.05 **[SINGLE-SOURCE]**. CFG >10 in SDXL can introduce severe saturation artefacts. Recommended working ranges: CFG 4–7 for headshots; 4.5–5.5 for video DiTs. | Keep CFG low-moderate and fixed within a test; do not raise CFG to "force" the prompt — it trades identity for prompt adherence. |
| Denoising strength (img2img) | 0.4–0.6 cited as the variation range for headshots **[SINGLE-SOURCE]**. Higher = more drift from A. | For edits/variations, stay at the low end; verify after each step. |
| Mirror flip | A mirror reverses left/right; a mole, parting, or raised eyebrow appears to switch sides. Flipping makes normal asymmetries newly conspicuous. | Never flip A or B for comparison. Check mole/asymmetry side explicitly. |
Sources: https://thatpainter.com/reflections-and-reality-why-you-look-different-in-the-mirror-and-camera/ ;
https://facefy.com/blog/face-shape-ai-how-find-understand-face-shape/ ;
https://dailyphototips.com/portraits/flattering-photos/ ;
https://www.alibaba.com/product-insights/why-does-my-face-look-uneven-in-photos-is-it-lighting-or-camera-distortion.html ;
https://kahma.io/blog/choosing-an-arcface-verifier-thresholds-030-and-035.php ;
https://kahma.io/knowledge/what_are_the_most_effective_ai_headshot_consistency_techniques_for_professional_results.php ;
https://arxiv.org/html/2403.08092v1 ; https://arxiv.org/pdf/2605.07766 — all 2026-12-02

### 1.5 How to prompt for identity preservation
Structure — separate fixed identity from scene (do not rewrite the whole prompt
per shot). Template adapted from IMAStudio:
```
REFERENCE ROLES
Image 1: Character identity reference. [A — the anchor, never overwritten]

FIXED IDENTITY — do not change in any shot
Preserve the person's facial identity from Image 1.
Keep the face shape, eye shape, nose, skin tone, and hairline.
[Specific, concrete traits — see below]
[Hairstyle, makeup, apparent age — verbatim every time]

FIXED SHOT CONDITIONS — do not change within a test batch
Medium shot, camera at eye level. 85mm lens look, shot from ~1.5 m.
Soft window daylight, realistic photographic texture.
Neutral expression, mouth closed, relaxed brow.

SCENE AND ACTION — only this block changes
[Pose / outfit / shoes / background — one variable at a time]
```
Source: https://imastudio.com/blog/ai-character-face-consistency — 2026-12-02.
Supporting: https://www.timtis.com/blog/how-to-keep-ai-character-consistent/ (Character
DNA: fixed vs flexible columns; reuse the fixed block verbatim);
https://pict.ai/blog/how-to-keep-same-face-in-ai-images/ (change only one variable
per batch; keep face large, well lit, not hidden) — 2026-12-02.

What to write — specific, geometric, checkable: write the fixed block as if
briefing a portrait artist who will never see the person. Example form (values
are illustrative, not A's traits): "Age: 29. Face: oval, soft jaw, high
cheekbones, straight narrow nose. Eyes: almond-shaped, hazel-green. Skin: warm
medium tan, freckles across the nose. Hair: shoulder-length copper-auburn,
natural wave, centre part. Distinctive: small mole above left lip." Always name
the distinctive markers: moles, freckles, scars, dimples, asymmetry (e.g. one
eyebrow slightly higher, smile pulls to one side), hairline shape, ear
shape/visibility. Name the *shot* concretely: "50mm lens look, soft studio
lighting, neutral skin texture, consistent facial proportions". For SD/ComfyUI,
one cited pattern: `closeup of woman facing viewer, [hair, neck, eyes, lips:
neutral face expression: 0.2], RAW photo, 1girl` — 20% of steps to composition,
80% to expression **[SINGLE-SOURCE]**.
Sources: https://www.timtis.com/blog/how-to-keep-ai-character-consistent/ ;
https://pict.ai/blog/how-to-keep-same-face-in-ai-images/ ;
https://artificialguy.com/blog/character-consistency-reference-based-vs-lora/ — 2026-12-02

What NOT to write:
- Never generic beauty words as identity: "beautiful face", "gorgeous woman",
  "pretty girl", "stunning model" — these describe a category and actively pull
  the model toward its generic attractive-face prior. This is the direct cause
  of "B looks like a different, prettier person."
- Never rewrite the identity block per shot — rewriting invites accidental
  changes to hair, age, makeup, styling.
- Never stack conflicting descriptors ("same face" repeated + a long list of new
  face adjectives): length alone does not help; conflicting descriptions make
  the prompt harder to follow.
- Never ask for expression/age/makeup change in the same prompt as an identity
  test — expression is a flexible variable; changing it in the identity test
  confounds the result.
- Never use a generated image B as the reference for the next generation — drift
  compounds (see §1.4, seed/sampling).
- Avoid in negative prompt (per cited SD example): `naked, illustration, 3d,
  drawing, cartoon, anime, 2girls` — style negatives that keep the output
  photographic and single-subject **[SINGLE-SOURCE]**.
Sources: https://imastudio.com/blog/ai-character-face-consistency ;
https://www.timtis.com/blog/how-to-keep-ai-character-consistent/ ;
https://pict.ai/blog/how-to-keep-same-face-in-ai-images/ — 2026-12-02

Reference-image rules (the prompt is secondary; the anchor is primary):
- One clear anchor: one person, facing forward or slight angle, clearly visible
  features, even lighting, natural expression, no hands/hair/accessories covering
  the face, simple background, no heavy beauty filter or blur. Save as
  `character_anchor_v1.png`; never overwrite it.
- More references help only when they agree about who the person is; a set of
  subtly different faces introduces conflicting instructions. Add front /
  three-quarter / profile only when those angles are needed, and check each new
  view against the original anchor before adding it.
- For multi-reference tools, 3–4 source faces from different angles give a
  stronger identity than one image alone **[SINGLE-SOURCE]**.
Sources: https://imastudio.com/blog/ai-character-face-consistency ;
https://www.charmloop.ai/learn/pro/face-identity — 2026-12-02

### 1.6 How to verify identity — measurable checks + human checklist
ArcFace cosine similarity: ArcFace (Deng et al., CVPR 2019) projects each detected
face into a 512-dim vector normalised to the unit hypersphere; identity is cosine
similarity between two embeddings. Training uses additive angular margin s=64,
m=0.5.
**Conflicting thresholds — do not pick one without calibration:**
- Kahma (2026-09-02): 0.30 is the pass line for ID-verification pipelines;
  ≥0.30 clears social/LinkedIn, ≥0.35–0.40 for passport/visa; single-image
  diffusion 0.18–0.26, multi-image fine-tune (15+) 0.32–0.45; 31% of AI headshots
  in a 200-prompt sweep scored below 0.30 **[SINGLE-SOURCE for the sweep]**.
- Kahma headshot article: "above 0.6 usable, above 0.75 strong, above 0.85
  excellent" and "practical target ≥0.90" **[SINGLE-SOURCE — inconsistent with
  the 0.30 article from the same publisher; different harness/model presumably]**.
- Ikomia UniFace: default similarity threshold 0.6, score range −1 to 1.
- BaseTruth KYC doc: ArcFace cosine >0.40 = PASS.
- BioSignature API: threshold 0.28 = same person.
- A small ResNet50+ArcFace model card: verification accuracy 90.60% @ cosine
  threshold 0.1838 on its own LFW split — model-specific, not transferable.
**Conclusion:** the number is meaningless without naming the embedder
(InsightFace buffalo_l / antelopev2 vs other), the alignment (112×112
five-point-aligned crop vs raw resize — up to 0.04 shift **[SINGLE-SOURCE]**),
and the threshold calibrated on *real A-vs-A* pairs. Calibrate first: score A
against other real photos of the same woman (should be high) and against
different women (should be low); only then set a B-pass line.
ArcFace is deliberately invariant to hairstyle, makeup, and age — a high score
does NOT prove those match. Human review must cover them separately. And a
portrait can clear cosine ≥0.30 yet fail on pose, glare, or illumination.
Sources: https://kahma.io/blog/choosing-an-arcface-verifier-thresholds-030-and-035.php ;
https://kahma.io/knowledge/what_are_the_most_effective_ai_headshot_consistency_techniques_for_professional_results.php ;
https://app.ikomia.ai/hub/algorithms/infer_uniface_verification/ ;
https://github.com/maluskarhrishikesh-afk/basetruth/blob/HEAD/docs/IDENTITY_VERIFICATION.md ;
https://biokyc.tech4life.pro/ ; https://huggingface.co/yashMaini/face-verification-resnet50 — 2026-12-02

Measurement protocol (draft, to be validated in testing):
1. Detect + 5-point-align both faces (InsightFace `face_align` style); use
   identical landmark grid for A and B; do not auto-crop differently.
2. Compute ArcFace cosine A↔B; record embedder name/version, crop size, and
   threshold used.
3. Run the check *after* any upscaler/restorer (GFPGAN/CodeFormer can shave
   0.02–0.06 cosine **[SINGLE-SOURCE]**) — or record pre- and post-restoration
   scores separately.
4. Also score A↔A (different real photos) as the ceiling, and A↔unrelated woman
   as the floor.
5. Human side-by-side review is mandatory — cosine alone misses drift humans
   see, and humans miss drift cosine catches.

Identity-verification checklist (A vs B, side by side, same scale, unflipped).
Score each Pass / Fail / Uncertain. Fail on any of 1–8 = reject B; fail on 9–15
= note and re-test with that variable isolated.
1. Face outline / shape — jaw width, chin shape/point, cheekbone width,
   forehead height match A; face not slimmer, rounder, or longer in B.
2. Eye spacing & eye shape — inter-eye distance, eye size, almond/round shape,
   eyelid fold, inner/outer corner angle match; eyes not enlarged or symmetrised.
3. Eyebrows — shape, thickness, arch position, height, and any left/right
   asymmetry match A.
4. Nose — bridge width/straightness, tip shape/size, nostril shape and width,
   nose length match; nose not smaller/narrower (the common "beautified" drift).
5. Lips / mouth — lip thickness (upper vs lower), mouth width, Cupid's bow,
   mouth-corner position match; mouth not fuller or more symmetrical than A.
6. Chin & jawline — chin prominence, jaw angle, under-chin/neck transition
   match; no added/removed double-chin or jaw slimming.
7. Ears — size, shape, protrusion, and visibility match where visible; ears not
   "corrected" or omitted.
8. Moles / freckles / marks — every mole/freckle/scar present in A is present in
   B, on the correct side, in the correct position and size; no new marks added,
   none erased. (Check left/right — never compare a flipped image.)
9. Asymmetry — A's natural asymmetry (one eyebrow higher, smile pull, eye-size
   difference) is preserved, not averaged into symmetry.
10. Skin tone & texture — skin tone/undertone matches A under the same lighting;
    texture is realistic (pores, fine lines) not plastic-smoothed or
    over-sharpened by restoration.
11. Hairline & hairstyle — hairline shape, forehead exposure, parting side, hair
    length/texture/colour match the fixed identity block; hair not restyled.
12. Expression — neutral, mouth closed, relaxed brow, same as A; no smile, pout,
    or brow raise introduced.
13. Age & makeup — apparent age and makeup level match A; no younger/beautified
    shift, no heavier makeup.
14. Framing / face size — face is fully in frame, not cropped at forehead/chin,
    and large enough to judge (if the face is <~10% of frame height, mark
    "cannot verify" rather than Pass).
15. Overall "same person?" blind check — show A and B side by side to a fresh
    viewer (or after a break): do they name them as the same person, or as
    sisters/cousins? Record the verbatim answer.
Checklist basis: IMAStudio's still-approval table (identity = eye spacing, nose,
jaw, hairline) + Timtis Character DNA fixed traits + Pict's proportion list (eye
spacing, nose bridge, jaw width, cheek structure, mouth shape, brow position,
skin texture, head geometry) + the ArcFace/measurement cautions above.
Sources: https://imastudio.com/blog/ai-character-face-consistency ;
https://www.timtis.com/blog/how-to-keep-ai-character-consistent/ ;
https://pict.ai/blog/how-to-keep-same-face-in-ai-images/ ;
https://kahma.io/blog/choosing-an-arcface-verifier-thresholds-030-and-035.php — 2026-12-02

Common drift failures and first fixes:
| Symptom in B | Likely cause | First fix |
|---|---|---|
| Every image a different person | Text-only description, no identity reference | Reuse the same anchor A + identity adapter |
| "Cousin, not her" — close but off | FaceID alone (soft/micro-detail averaged); face too small in frame | Add LoRA or ReActor repair pass; enlarge face / ADetailer pass |
| Face prettier / younger / slimmer | Generic beauty words in prompt; high CFG; beautifying restorer/upscaler | Remove "beautiful/gorgeous"; lower CFG; verify before/after restoration |
| Expression changed (smile, pout) | Expression not locked; InstantID overfitting reference expression, or LoRA training bias | Lock neutral expression in fixed block; test expression separately |
| Face cropped out / too small to judge | Full-body framing without face-detailer; no minimum face-size rule | Require face large in frame or a face-detailer pass; reject "cannot verify" |
| Side/profile views fail, front works | Reference set lacks that angle; yaw >15° penalty | Add reviewed side-view reference; test angles separately |
| New background changes the face | Lighting/camera wording changed too; style leakage (FaceID Plus CLIP channel) | Keep shot conditions fixed, change only background; lower FaceID weight / use PuLID |
| Drift grows across a batch / video | Reusing B as reference; seed/prompt changes; high CFG compounding | Always return to original anchor A; lock seed/CFG; change one variable at a time |
| Skin plastic / texture flattened | Overused face-swap or restoration pass | Reduce restoration weight; check texture in checklist item 10 |
| Pose locked to A (cannot turn head) | InstantID KPS ControlNet | Drop/disable KPS ControlNet or switch to PuLID/FaceID |

Theory-level priority for this portfolio (no testing done yet):
1. Anchor first: one sharp, frontal, evenly lit, neutral-expression A; never
   overwrite it; never chain B→B.
2. Adapter choice to test first: PuLID (flexibility across poses/lighting,
   Flux+SDXL) vs InstantID (max similarity for hero close-ups, pose-locked) vs
   FaceID Plus V2 (mature, SD1.5/SDXL). LoRA (15–30 photos) only if the adapter
   route cannot hold identity across the full portfolio.
3. Repair pass: ReActor + light restoration as a post-step for full-body shots,
   with pre/post ArcFace scores recorded.
4. Face-size rule: no B is accepted if the face cannot be judged at checklist
   scale; use a face-detailer pass for full-body/high-heel shots where the face
   is small.
5. One-variable testing: lock identity block + shot conditions + seed + CFG;
   change only pose/outfit/background per batch.

---

## 2. Branch 2 — Foot realism in high heels

Shoe in question: black patent peep-toe stiletto, pointed toe, heel ≥120 mm,
EU 37/38, red sole. Foot inside must read as real human, not mannequin/plastic.

### 2.1 Dorsum anatomy — bones, veins, tendons
- Each foot has 26 bones: 7 tarsals, 5 metatarsals, 14 phalanges. Dorsum rises
  over midfoot because of the longitudinal arch; higher arch = more prominent
  instep / more shoe pressure on dorsum.
  Sources: https://acibademinternational.com/blog/dorsum-of-the-foot-the-top-of-the-foot-and-what-pain-there-usually-means/ ;
  https://easyanatomylab.com/human-anatomy/foot-anatomy — 2026-12-02
- Dorsal skin is thin and mobile, with very little fat/padding between skin and
  bone, unlike the sole's thick fat pad. Veins are plainly visible in many
  people; toe-lifting tendons can be traced by wiggling toes.
  Source: https://acibademinternational.com/blog/dorsum-of-the-foot-the-top-of-the-foot-and-what-pain-there-usually-means/ — 2026-12-02
- Dorsal venous arch lies over the heads of the metatarsals, draining medially/
  laterally into great/small saphenous veins. Subcutaneous layer of dorsum
  contains little fat in most people, so veins are easily seen when distended.
  **[SINGLE-SOURCE]**.
  Source: https://doctorlib.org/anatomy/lasts-anatomy-regional-and-applied/23.html — 2026-12-02
- Extensor tendons: tibialis anterior (lifts whole foot), extensor hallucis
  longus (big toe), extensor digitorum longus (other four) cross under extensor
  retinaculum at ankle, then fan out across dorsum. Extensor digitorum brevis /
  hallucis brevis form a soft mound on the outer dorsum just in front of ankle.
  Source: https://acibademinternational.com/blog/dorsum-of-the-foot-the-top-of-the-foot-and-what-pain-there-usually-means/ — 2026-12-02
- Dorsalis pedis artery runs roughly in line with gap between 1st-2nd toes —
  not normally visible as a vessel in a portfolio shot, but its line is a useful
  landmark for where tendons/veins converge. **[SINGLE-SOURCE]**.
  Source: https://acibademinternational.com/blog/dorsum-of-the-foot-the-top-of-the-foot-and-what-pain-there-usually-means/ — 2026-12-02
- Implication: a realistic dorsum is *not* smooth. Expect faint longitudinal
  tendon cords (stronger when toes lift/grip), a visible venous arch / branching
  veins in many feet, and bony relief of metatarsals — especially 2nd/3rd —
  under thin skin. Completely flat, vein-free dorsum = mannequin tell.

### 2.2 Skin state — thickness, texture, pores, hairs, creases, sheen
- Dorsal skin: ~2 mm thick, flexible/unspecialized, contains hair follicles,
  sweat glands, scanty sebaceous glands. Plantar skin: 4–5 mm thick, thickest
  over heel/distal metatarsals, no hair follicles or sebaceous glands, numerous
  sweat glands.
  Sources: https://www.sciencedirect.com/sdfe/pdf/download/eid/3-s2.0-B9780323041454500259/first-page-pdf ;
  https://s3.ap-south-1.amazonaws.com/calcutta-university/medical-dissertations/MD5013/08_Chapter%204.pdf ;
  corroborated in general terms: https://dermaclub.it/en/podology/the-biology-of-the-skin-of-the-feet/ — 2026-12-02
- Dorsal skin is softer, more fragile, reddens more easily than plantar skin;
  plantar skin is rough/dry, unlikely to redden.
  Source: https://dermaclub.it/en/podology/the-biology-of-the-skin-of-the-feet/ **[SINGLE-SOURCE]** — 2026-12-02
- Skin is relatively fixed at creases overlying metatarsophalangeal (MTP) and
  interphalangeal (IP) joints; elsewhere dorsal skin glides 2–3 cm, plantar skin
  ≤1 cm. That is why knuckle creases are anchored lines, not random wrinkles.
  Source: https://www.sciencedirect.com/sdfe/pdf/download/eid/3-s2.0-B9780323041454500259/first-page-pdf — 2026-12-02
- Foot photography: high-resolution close-ups show ridges, wrinkles and pores;
  soft diffused light reveals fine lines without harsh shadows; small
  imperfections — calluses, scars, freckles — add authenticity.
  Source: https://www.thesixtyone.com/footography/ — 2026-12-02
- Lighting for texture: hard light accentuates every wrinkle/blemish with sharp
  shadows; soft light wraps and smooths; side/top light emphasizes texture,
  light near camera flattens it; fill light softens wrinkle contrast.
  Source: https://fstoppers.com/lighting/how-photograph-wrinkles-tips-effective-lighting-676844 — 2026-12-02
- Sheen physics: skin has diffuse (colour-carrying, scattered) + specular
  (mirror-angle, colour of light source) reflection. Fine relief breaks specular
  into many small highlights = healthy sheen. Sebum/sweat/oil levels relief and
  merges them into one large highlight = shine. Dry skin is very matte; wet
  skin is much more reflective.
  Sources: https://revelika.com/glossary/specular-reflection ;
  https://www.lighting-essentials.com/06-subject-properties-part-two/ — 2026-12-02
- Glow vs oil on camera: glow = broad, soft-edged highlight on high planes,
  fading at edges; oil = hard-edged, spread to wrong place, stronger than
  surrounding tone, pores disappear under sheen. Large soft source = diffuse
  glow; small hard source = sharp spot reading as oil. **[SINGLE-SOURCE for the
  glow/oil distinction as stated]**.
  Source: https://www.yellowcloudstudio.in/journal/glowy-skin-vs-oily-skin — 2026-12-02
- Implication: real foot skin in a heel shot should have visible pores/fine
  lines at close crop, fine vellus hairs on dorsum (not on sole), transverse
  creases at toe knuckles and ankle, and *localised* sheen — shinier over bony
  ankle / dorsum high points, more matte on fleshy areas — not uniform gloss or
  uniform matte. Uniform plastic gloss is a key fake tell.

### 2.3 Skin folds under load — ankle, arch, ball
- Soft tissue deforms under weight, creating specific fold patterns around
  ankle, across plantar fascia, and between toes. Most important folds are
  load-bearing: transverse folds across ball of foot, wrinkles around compressed
  heel, fanning lines from Achilles tendon. **[SINGLE-SOURCE — practitioner 3D
  guide, not peer-reviewed]**.
  Source: https://www.tripo3d.ai/blog/explore/hd-model-feet-and-skin-folds-high-detail-guide — 2026-12-02
- Same source: sculpt/check the foot in a posed, weight-bearing state even if
  final pose is neutral — this captures accurate skin compression; ankle bones
  (malleoli) should be *felt, not just seen* — low bump with stretched skin
  around it; toe knuckle wrinkles + soft padded underside of toes; turn symmetry
  OFF for these details to avoid mirrored look. **[SINGLE-SOURCE]**.
  Source: https://www.tripo3d.ai/blog/explore/hd-model-feet-and-skin-folds-high-detail-guide — 2026-12-02
- Skin shader note from same guide: subsurface scattering is critical for waxy,
  light-penetrating quality especially on heel/toe pads; specular roughness map
  should make bony areas (ankles) shinier and fleshy areas (sole) more matte;
  micro pore/bump detail breaks perfect smoothness. **[SINGLE-SOURCE]**.
  Source: https://www.tripo3d.ai/blog/explore/hd-model-feet-and-skin-folds-high-detail-guide — 2026-12-02
- Implication: in a 120 mm heel, expect deepened transverse creases at front
  ankle when plantarflexed, stretched/taut skin over Achilles and dorsum,
  compressed skin at heel cup and at ball, and fanning lines from Achilles.
  No folds at all under load = floating / non-weight-bearing look.

### 2.4 Toenails — shape, colour, cuticle, peep-toe visibility
- Peep-toe pump: typically tip of big toe and possibly second toe only. Narrow
  peep-toe: only a sliver of nail is on display, so fine nail art gets lost /
  looks cut off; chipped polish on big toe is first thing seen. Short nails suit
  peep-toe so tip does not press against opening. **[SINGLE-SOURCE]**.
  Source: https://www.nailcarespasalon.com/articles/pedicure-ideas-for-open-toe-heels-how-to-pair-colour-shape-and-shoe/ — 2026-12-02
- Nail anatomy: nail plate = hardened keratin; root in nail fold, body = visible
  part, free edge may project beyond toe; eponychium (cuticle) is narrow band
  sealing proximal fold to plate; lunula is pale crescent at base visible
  through plate; nail bed underneath gives pinkish tone.
  Sources: https://www.readkong.com/html/page/toe-nails-function-and-management-by-john-1159700/1?clickable=1&115741 ;
  https://app.us.lifeology.io/viewer/lifeology/dermatology-month/what-are-nails-en-US — 2026-12-02
- Healthy toenail: smooth or lightly ridged, firmly attached, fairly even
  colour/thickness, gentle natural curve, no pain/swelling/redness/crumbling.
  Plate is partly translucent, so colour seen is nail bed through it — pinkish,
  beige, pale, light brown depending on skin tone/lighting; free edge looks
  whiter (no bed underneath). Fine lengthwise ridges may be normal, especially
  with age.
  Source: https://nailprime.com/normal-toenail-look-like/ — 2026-12-02
- Ideal length (pedicure guidance): nail level with tip of toe, cut straight
  across (not rounded at corners — rounding raises ingrown risk), thin strip of
  white free edge left showing. Source itself notes 1–2 mm white is a rough
  visual only, and *no major medical body sets one exact rule*. **[SINGLE-SOURCE
  for the 1–2 mm figure; treat as guide, not standard]**.
  Source: https://www.vibrantsalonandspa.com/post/how-short-should-toenails-be-cut-during-a-pedicure — 2026-12-02
- Implication for this shoe: in the peep opening, expect *at most* big-toe tip +
  maybe 2nd toe tip, with short, straight-cut nails, visible cuticle line,
  lunula only if nail is long/unpolished enough, and polish (if any) as a single
  saturated glossy colour — not elaborate art, not long/pointed nails, not
  identical cloned nails on both visible toes. Nail should curve over toe pulp,
  not sit flat like a sticker.

### 2.5 Toes — spacing, alignment, length variation, compression in pointed toe
- Natural foot splays/spreads with every step for balance/shock absorption/
  propulsion. Narrow/pointed toe box forces toes together into unnatural
  position, can alter alignment, strain ligaments, compress nerves.
  Sources: https://organizertone.com/en/beyond-the-pinch-subtle-signs-your-shoes-are-too-tight-2434865/?hl=en&s1=698ed3408809997af1b681c1 ;
  https://www.michiganfootdoctors.com/toe-spacers/ — 2026-12-02
- Pointed toe: visible point extends past where toes stop; internal forefoot
  room is what matters. Sharper taper = more squeeze toward centre line. Every
  toe should be able to lie flat/wiggle without rubbing top/sides/front; ~½ inch
  beyond longest toe is a commonly cited fitting allowance, but fit to larger
  foot and to actual toe-box width/depth, not tip length alone.
  Sources: https://tacticalgearguy.com/comfortable-pointed-toe-boots/ ;
  https://www.onfeetinlove.com/blog/pointed-heels-how-much-toe-room/ — 2026-12-02
- Toe-length patterns are normal variation, not deformity: Egyptian (big toe
  longest, descending slope, ~70% of people), Greek / Morton's toe (2nd toe
  longer than big toe, ~20%), Roman/square (first three roughly equal, ~9%).
  Names are art labels, not ancestry. Percentages are from one podiatry site —
  **[SINGLE-SOURCE for the 70/20/9 split]**; the existence of the three patterns
  is corroborated.
  Sources: https://www.michiganfootdoctors.com/foot-shape-ancestry-evolution/ ;
  https://www.ancestry.com/c/traits-learning-hub/longer-second-toe ;
  https://funwithfeet.com/blog/types-of-feet/ — 2026-12-02
- Do not default to identical, evenly spaced, straight toes. Real toes are
  asymmetric, slightly overlapping/crowded in a pointed box, with the little toe
  often pressed/curled and the big toe angled inward under load. Toes remaining
  clumped in shoe shape after removal is a sign of compression.
  Source: https://organizertone.com/en/beyond-the-pinch-subtle-signs-your-shoes-are-too-tight-2434865/?hl=en&s1=698ed3408809997af1b681c1 **[SINGLE-SOURCE for the post-removal clumping test]** — 2026-12-02
- Implication: choose *one* toe-length pattern per model and keep it consistent
  across shots (Egyptian is the statistical norm; Greek changes which toe shows
  most in peep-toe). In the shoe, toes should press together with no even gaps,
  skin compressed between them, and the forefoot widened/spread at the ball —
  not five separate, parallel, evenly spaced digits.

### 2.6 Pressure, redness, blisters, calluses, corns
- Red marks/indentations on sides of big/pinky toe, tops of toe knuckles, that
  take several minutes to fade = direct sign of compression. Faint sock-seam
  lines are normal; distinct pressure marks are not. **[SINGLE-SOURCE]**.
  Source: https://organizertone.com/en/beyond-the-pinch-subtle-signs-your-shoes-are-too-tight-2434865/?hl=en&s1=698ed3408809997af1b681c1 — 2026-12-02
- Callus = localised hyperkeratosis, thickened skin from chronic pressure/
  friction, flat/broad, usually over weight-bearing zones (metatarsal heads,
  heel). Corn = smaller, focal, central horny core, over bony prominence such as
  toe joint; causes point tenderness. Blister = fluid-filled bubble from
  friction, in narrow shoes often on big/little toe, or between toes when toes
  rub each other.
  Sources: https://lmdpodiatry.com/how-do-you-fix-a-callus-that-hurts/ ;
  https://shellycare.com/blogs/blog/calluses-corns-blisters-on-feet ;
  https://polyclinic.singhealth.com.sg/patient-care/Documents/Corns%20and%20Callouses_v3_re2.pdf — 2026-12-02
- High heels + narrow toe box are listed as causes of corns/calluses; common
  sites include side/balls of feet, over toe joints, between toes.
  Sources: https://polyclinic.singhealth.com.sg/patient-care/Documents/Corns%20and%20Callouses_v3_re2.pdf ;
  https://www.podiatryquest.sg/2024/08/the-impact-of-high-heels-on-foot-health/ — 2026-12-02
- High-heel problems linked to this mechanism: metatarsalgia (burning/aching
  under 2nd–4th metatarsal heads), bunions (bony bump at big-toe base, often
  red/sore), hammer/claw toes (curled/stiffened from crowding), Morton's neuroma
  (nerve between 3rd–4th toes compressed in narrow box).
  Sources: https://www.podiatryquest.sg/2024/08/the-impact-of-high-heels-on-foot-health/ ;
  https://www.michiganfootdoctors.com/high-heels-foot-pain/ — 2026-12-02
- Implication: for realism, *subtle* pressure signs are more credible than heavy
  pathology: faint redness at peep-toe rim, at heel cup, over knuckles, and
  slight thickening/dryness at ball — not open blisters or dramatic corns unless
  the brief explicitly wants a worn-in foot. A portfolio model would normally
  have minimal callus; overdoing it reads as a different story.

### 2.7 Arch at 120 mm — standing vs walking
- **No source in this pass tested 120 mm exactly.** The numbers below are for
  lower heels; 120 mm is beyond them, so do not extrapolate a % for 120 mm.
- Flat standing: ~60% hindfoot / 40% forefoot. 2-inch (5 cm) heel: forefoot
  plantar pressure +~75% vs flat shoes. 3.5-inch (9 cm) heel: forefoot pressure
  +>100% — more than doubling load under metatarsal heads. **[SINGLE-SOURCE for
  these % figures]**.
  Source: https://www.michiganfootdoctors.com/high-heeled-shoes-foot-complications-biomechanics-podiatry/ — 2026-12-02
- **Conflict flagged:** a second page from same clinic says a 3-inch heel
  increases forefoot pressure by ~75% vs *barefoot* (different baseline,
  different number). Do not quote either as a universal constant.
  Source: https://www.michiganfootdoctors.com/high-heels-foot-pain/ — 2026-12-02
- Peer-reviewed direction (not %): increasing heel height increased maximum peak
  pressure under metatarsal heads in forefoot, decreased time to maximum peak
  pressure, and increased rate of loading to metatarsals during early support in
  walking; distribution under forefoot became more uniform.
  Source: https://pubmed.ncbi.nlm.nih.gov/1572591/ — Snow et al., *Foot Ankle*
  1992;13(2):85-92 — 2026-12-02
- Plantarflexion = pointing toes down at talocrural joint. Normal active range
  40–50°, passive 50–70°, dorsiflexion ~20° for comparison; push-off in walking
  requires 20–30° active plantarflexion. **[SINGLE-SOURCE for the 20–30°
  push-off figure; 40–50° range corroborated by a second source]**.
  Sources: https://www.michiganfootdoctors.com/plantar-flexion/ ;
  https://bodyripple.com/en/wiki/plantar-flexion-66a27db354 — 2026-12-02
- In heels, ankle is held in mostly fixed toes-down position, calf works at
  shortened length, increased activity in soleus, tibialis anterior, medial
  gastrocnemius, peroneus longus; shorter calf fascicles observed in frequent
  heel wearers; knees may bend slightly, pelvis tilt forward, lumbar lordosis
  increase to compensate for forward centre-of-gravity shift. **[SINGLE-SOURCE
  for the muscle-activity summary]**.
  Source: https://bodyripple.com/en/wiki/shoe-heel-height-7a5fb05dc4 — 2026-12-02
- Chronic wear: adaptive shortening of gastrocnemius/soleus and Achilles,
  reduced dorsiflexion range in women wearing heels ≥5 days/week vs controls.
  Source: https://www.michiganfootdoctors.com/high-heeled-shoes-foot-complications-biomechanics-podiatry/ — 2026-12-02
- Standing vs walking: standing = sustained forefoot load, heel essentially
  unloaded at high heel height; walking = heel lifts, toes push off, forefoot
  peak arrives earlier and loads faster, with more uniform forefoot distribution.
  Toe flexors (flexor hallucis longus, flexor digitorum longus) contribute to
  push-off power.
  Sources: https://pubmed.ncbi.nlm.nih.gov/1572591/ ;
  https://www.michiganfootdoctors.com/plantar-flexion/ — 2026-12-02
- **Toes gripping to stabilise in heels: NOT sourced in this pass.** No source
  quantified grip, curl, or clawing in a 120 mm stiletto. Treat any "toes
  gripping" claim as untested inference, not a finding.
- Implication: at 120 mm the arch is at/near maximal plantarflexion for
  standing: heel is high and clearly off ground, sole of shoe is steeply
  inclined, forefoot bears almost all load, calf is visibly shortened/
  contracted, Achilles is slack/taut line depending on phase. A foot that looks
  flat-arched, with heel low, ankle at 90°, or calf relaxed in a 120 mm
  stiletto is anatomically wrong. Walking shots must show heel lift + toe
  push-off phase, not a flat-footed mid-stance.

### 2.8 Common AI-generation failures for feet in heels — and causes
- Formal taxonomy (Muhr et al. 2024, 240 images, DALL-E 3 / SDXL / Stable
  Cascade): five error types — missing components, extra digits, improper
  configuration, orientation errors, scale/proportion mismatches — across five
  anatomical regions, with severity grading. DALL-E 3 performed consistently
  better than Stable Diffusion in that study.
  Source: https://pubmed.ncbi.nlm.nih.gov/?term=%22Parmaksiz%20HK%22%5BAuthor%5D — PubMed record for *Evaluating Text-to-Image Generated Photorealistic Images of Human Anatomy* (2024); full PMC text via https://pmc.ncbi.nlm.nih.gov/articles/PMC11898475/ — 2026-12-02
- Related foot-specific AI study (2025, *Diagnostics*): Adobe Firefly vs
  Microsoft Designer Image Creator vs Sobotta atlas, judged by five anatomists.
  Both struggled to reflect anatomical reality; Firefly slightly better on
  phalanx/ankle bones but lower on tarsal/metatarsal; Designer better on
  metatarsals, worse on tarsal/phalanx; tarsal bones had low realism in both;
  aesthetic appeal dominated at first glance.
  Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11898475/ — 2026-12-02
- Distortion benchmark (Ma et al., arXiv:2503.00811, 2025): ~50% of generated
  human images contained at least one distortion in their 500-prompt benchmark;
  taxonomy = proliferation (extra fingers/toes), absence (missing thumb/foot),
  deformation (wrong shape/size/orientation), fusion (fused body parts).
  **[SINGLE-SOURCE for the ~50% figure]**.
  Source: https://arxiv.org/abs/2503.00811 — 2026-12-02
- Why it happens — practitioner consensus across sources: models learn
  statistical likelihoods of form, not anatomy; hands/feet have many small
  articulated parts with huge combinatorial variation, are small/half-hidden in
  most training photos, and overlapping/contact poses confuse the model.
  Poor/low-poly training assets teach conflicting structure. Beauty words push
  toward an airbrushed average.
  Sources: https://www.tripo3d.ai/blog/explore/ai-3d-model-generator-and-hands-feet-anatomy-common-errors ;
  https://www.theaipornlist.com/blog/why-ai-porn-looks-fake ;
  https://loveforever.ai/ai-feet — 2026-12-02
- Plastic skin tell: poreless, airbrushed, mannequin-like skin; cause = model
  drifting to airbrushed average, worsened by prompt words like *perfect /
  flawless / smooth / glowing / airbrushed*. Fix cited in sources: ask for
  visible texture/pores/freckles/natural skin, drop beauty adjectives.
  **[SINGLE-SOURCE for the specific prompt-word list]**.
  Source: https://www.theaipornlist.com/blog/why-ai-porn-looks-fake — 2026-12-02
- Floating heel / non-physical bending: omitting contact/weight terms yields
  floating limbs or rubber-like bending; fix cited is to specify foot structure,
  toe count, arch elevation, heel position, weight distribution and surface
  contact, and to name skeletal landmarks (heel, arch, metatarsals, toes,
  ankle). **[SINGLE-SOURCE]**.
  Source: https://hypeart.ai/glossary/ai-feet-generator/ — 2026-12-02
- Fused toes are reported as the most frequent 3D failure, followed by wrong
  digit count and implausible joint placement.
  Source: https://www.tripo3d.ai/blog/explore/ai-3d-model-generator-and-hands-feet-anatomy-common-errors — 2026-12-02
- Implication: the checklist in §2.9 is designed to catch exactly these five
  formal categories plus the plastic-skin and floating-heel tells. A single
  close crop at the peep-toe is the highest-risk area: toe count, toe
  separation, nail placement, and shoe-contact are all in a few cm².

### 2.9 Foot-realism verification checklist (for image review — theory only)
Score each Pass / Fail / Uncertain at 100% crop. Fail on any of 1–5 = reject.
1. Toe count: exactly 5 toes per visible foot; no extra, missing, or fused toes.
   Each toe has its own knuckle, nail (where visible), and toe pulp.
2. Toe order/length: one consistent pattern (Egyptian / Greek / Roman) across
   both feet and across shots; big toe is thickest, little toe smallest; no two
   toes identical in length/shape.
3. Toe spacing in pointed box: toes press together with no even gaps; little toe
   compressed/curled against shoe wall; skin compressed between adjacent toes;
   forefoot visibly widened at ball.
4. Peep-toe visibility: only big-toe tip (+ at most 2nd toe tip) shows; nails
   short, straight-cut, curved over pulp, with cuticle line; polish (if any) is
   one solid glossy colour, no nail art, no chipped edge on the visible nail.
5. Arch / heel geometry at ≥120 mm: foot is strongly plantarflexed; heel is
   clearly lifted, shoe sole steeply inclined; arch curve follows
   metatarsal/tarsal line, not a smooth banana curve; ankle is not at 90°; calf
   shows shortened/contracted shape.
6. Ground / shoe contact: heel (stiletto tip) and forefoot sole actually touch
   the ground/shoe insole with no gap, shadow gap, or floating; shoe upper meets
   skin with compression, not a halo.
7. Dorsum relief: faint extensor tendon cords, metatarsal ridges, and (where
   lighting allows) dorsal venous arch/branching veins visible; dorsum is not a
   flat smooth sheet.
8. Skin texture: pores, fine lines, and knuckle creases visible at close crop;
   fine hairs on dorsum; no poreless, airbrushed, waxy uniformity.
9. Creases in correct places: transverse creases anchored at MTP/IP joints and
   at front ankle in plantarflexion; transverse folds across ball under load;
   fanning lines from Achilles; no random wrinkles elsewhere.
10. Sheen is localised, not uniform: shinier on bony high points (ankle, dorsum
    ridge), more matte on fleshy areas; no single large mirror highlight covering
    the whole foot, and no completely matte plastic look.
11. Pressure signs (subtle): faint redness/indentation at peep-toe rim, heel
    cup, and over knuckles; slight thickening/dryness at ball only if the brief
    wants a worn foot — otherwise clean but not pressure-free.
12. Ankle bones: medial/lateral malleoli present as low bumps with stretched
    skin, at different heights (medial higher/forward), not symmetric dots or
    absent.
13. Left/right asymmetry: two feet are not mirror clones — slight differences in
    toe length, vein pattern, crease depth, and pressure redness.
14. Walking vs standing consistency: standing = heel unloaded, weight on
    forefoot, toes flat; walking push-off = heel lifted, toes bent at MTP joints,
    forefoot loaded. Pose must match phase; no flat-footed mid-stance in a
    120 mm heel.
15. Nail/skin colour consistency: nail bed pinkish through translucent plate,
    free edge whiter; skin tone, vein colour, and redness are consistent with
    lighting (no grey/green cast, no detached nail colour).

---

## 3. Fusion — one image, one anchor, one discipline

The two branches fuse because they share the same failure mode: the generator
drifts toward a generic attractive average — a prettier face, a smoother foot —
unless it is anchored to a specific real person and a specific real foot, and
checked against the original every time.

### 3.1 Fused working rules
1. **One fixed anchor per person, never overwritten.** Face anchor A
   (`character_anchor_v1.png`, frontal, even light, neutral expression) and one
   foot reference (same model's real foot in the same shoe, same toe-length
   pattern) are fixed together. Never chain B→B for either face or foot.
2. **Fixed blocks, verbatim, every shot.** One FIXED IDENTITY block (face) and
   one FIXED FOOT block (toe pattern, nail, skin, arch) are copied word for word
   into every prompt. Only the SCENE AND ACTION block changes, one variable at
   a time.
3. **No generic beauty words anywhere.** "Beautiful face", "flawless skin",
   "perfect toes", "smooth / glowing / airbrushed" are banned in both blocks:
   they pull the face toward a generic prior and the foot toward plastic skin.
   Replace with checkable geometry and texture: eye spacing, nose bridge,
   knuckle creases, tendon cords, pores, localised sheen.
4. **Same shot conditions for face and foot.** Camera distance, lens, height,
   lighting, and expression are locked within a test batch. A high/low angle or
   a lighting change is a *different face and a different foot*, not a failure
   of the adapter. Soft, slightly-above-and-front light (window at ~45°) serves
   both: it evens the face and turns foot sheen into a broad soft glow instead
   of a hard oily spot.
5. **Two crops, one image.** Hero (full body with face, ~50 mm, 2.5–3 m,
   waist-height) and detail (shoe/foot close-up, 85–135 mm, ~1 m, ankle height)
   cannot share one frame — the six-parameter proof in learning-log.md round 5
   applies to face + foot as well. Check the face on the hero crop and the foot
   on the detail crop; a face too small to judge is "cannot verify", not Pass.
6. **Face-detailer + foot-detailer.** In full-body shots the face is small
   (ADetailer) and the peep-toe is a few cm² (highest-risk area for toe count,
   separation, nail placement, shoe contact). Both need a regional re-check
   pass; neither is verified from the wide shot alone.
7. **Asymmetry is identity.** Face asymmetry (one eyebrow higher, smile pull)
   and foot asymmetry (toe length, vein pattern, crease depth, pressure
   redness differing left/right) are both preserved, never averaged into
   symmetry. Mirrored feet or a symmetrised face = fail.
8. **Standing vs walking must agree across face, foot, and body.** Standing =
   heel unloaded, weight on forefoot, toes flat, calf shortened, neutral face.
   Walking push-off = heel lifted, toes bent at MTP joints, forefoot loaded,
   ball-first contact. A flat-footed mid-stance in a 120 mm heel fails the
   foot check even if the face passes.
9. **Verify against the original, never the previous generation.** Face: ArcFace
   cosine A↔B (calibrated, see §1.6) + the 15-item human checklist. Foot: the
   15-item checklist at 100% crop. A single failed check in either list blocks
   showing the image.
10. **One variable at a time, one prompt element changed per fix.** If the face
    drifts, change only the identity block. If the foot goes plastic, change
    only the skin-texture wording. Never change face and foot wording in the
    same test.

### 3.2 Fused prompt blocks (draft — untested, promote only after two passes)
```
FIXED IDENTITY — do not change in any shot
Preserve the person's facial identity from Image 1.
Keep the face shape, eye shape, nose, skin tone, and hairline.
[Specific, concrete traits: face shape, eye spacing/shape, nose bridge/tip,
lip thickness, chin, moles/freckles with side, asymmetry, hairline, hairstyle,
makeup natural/minimal, apparent age — verbatim every time]
Neutral expression, mouth closed, relaxed brow.

FIXED FOOT — do not change in any shot
Real human foot, same model as the face reference.
Toe pattern: [Egyptian / Greek / Roman — pick one, keep it in every shot].
Five toes per foot, toes pressed together in the pointed box, no even gaps,
little toe compressed against the shoe wall, skin compressed between toes.
Peep toe shows only the big-toe tip (+ at most the 2nd toe tip); nails short,
straight-cut, curved over the pulp, cuticle line visible, one solid glossy
polish colour if polished.
Dorsum: faint extensor tendon cords, metatarsal ridges, dorsal veins visible
where light allows; transverse creases anchored at toe knuckles and front
ankle; fine vellus hairs on the dorsum; pores and fine lines visible at close
crop; sheen localised on bony high points, matte on fleshy areas — never
uniform gloss, never poreless plastic skin.
Arch: strongly plantarflexed at 120 mm, heel clearly lifted, calf shortened;
faint redness at the peep-toe rim, heel cup, and over the knuckles.

FIXED SHOT CONDITIONS — do not change within a test batch
Camera at eye level, 85mm lens look, shot from ~1.5 m for the face;
hero full body ~50 mm at 2.5–3 m, detail close-up 85–135 mm at ~1 m.
Soft window daylight at ~45°, realistic photographic texture.
```
Note: this draft combines §1.5 and §2.9. It has NOT been tested in any
generation. Do not promote it into prompt-templates.md until it passes twice.

### 3.3 Merged verification checklist (one image, face + foot)
Score each Pass / Fail / Uncertain. Fail on any FACE 1–8 or FOOT 1–5 = reject
the image. Fail on any other item = note and re-test with that variable isolated.

FACE (from §1.6):
- F1 Face outline / shape matches A (jaw, chin, cheekbones, forehead).
- F2 Eye spacing & eye shape match A (distance, size, fold, corner angle).
- F3 Eyebrows match A (shape, thickness, arch, height, asymmetry).
- F4 Nose matches A (bridge, tip, nostrils, length; not beautified narrower).
- F5 Lips / mouth match A (thickness, width, Cupid's bow, corners).
- F6 Chin & jawline match A (prominence, angle, under-chin transition).
- F7 Ears match A where visible (size, shape, protrusion).
- F8 Moles / freckles / marks: every mark in A present in B, correct side,
  position, size; none added, none erased; image not flipped.
- F9 Asymmetry preserved, not averaged into symmetry.
- F10 Skin tone & texture realistic (pores, fine lines; not plastic-smoothed).
- F11 Hairline & hairstyle match the fixed identity block.
- F12 Expression neutral, mouth closed, relaxed brow, same as A.
- F13 Age & makeup match A (no younger/beautified shift).
- F14 Face fully in frame and large enough to judge (<~10% of frame height =
  "cannot verify").
- F15 Blind "same person?" check — verbatim answer recorded.

FOOT (from §2.9):
- T1 Toe count: exactly 5 toes per visible foot; no extra, missing, fused toes.
- T2 Toe order/length: one consistent pattern across both feet and shots; big
  toe thickest, little toe smallest; no two toes identical.
- T3 Toe spacing in pointed box: toes pressed together, no even gaps; little toe
  compressed/curled; skin compressed between toes; forefoot widened at ball.
- T4 Peep-toe visibility: only big-toe tip (+ at most 2nd toe tip); nails short,
  straight-cut, curved over pulp, cuticle line; one solid glossy polish, no
  nail art, no chipped edge.
- T5 Arch / heel geometry at ≥120 mm: strongly plantarflexed, heel clearly
  lifted, sole steeply inclined, arch follows metatarsal/tarsal line, ankle
  not at 90°, calf shortened/contracted.
- T6 Ground / shoe contact: stiletto tip and forefoot sole actually touch, no
  gap or floating; shoe upper meets skin with compression, not a halo.
- T7 Dorsum relief: faint tendon cords, metatarsal ridges, dorsal veins where
  light allows; dorsum not a flat smooth sheet.
- T8 Skin texture: pores, fine lines, knuckle creases at close crop; fine hairs
  on dorsum; no poreless, airbrushed, waxy uniformity.
- T9 Creases in correct places: transverse creases at MTP/IP joints and front
  ankle in plantarflexion, folds across ball under load, fanning lines from
  Achilles; no random wrinkles elsewhere.
- T10 Sheen localised, not uniform: shinier on bony high points, matte on
  fleshy areas; no single large mirror highlight, no matte plastic look.
- T11 Pressure signs (subtle): faint redness/indentation at peep-toe rim, heel
  cup, over knuckles; thickening/dryness at ball only for a worn foot.
- T12 Ankle bones: medial/lateral malleoli as low bumps with stretched skin,
  at different heights (medial higher/forward), not symmetric dots or absent.
- T13 Left/right asymmetry: two feet are not mirror clones.
- T14 Walking vs standing consistency: standing = heel unloaded, weight on
  forefoot, toes flat; walking push-off = heel lifted, toes bent at MTP
  joints, forefoot loaded; no flat-footed mid-stance in a 120 mm heel.
- T15 Nail/skin colour consistency: nail bed pinkish through translucent plate,
  free edge whiter; skin tone, vein colour, redness consistent with lighting.

FUSION (both must hold in the same image):
- X1 Same person, same foot: face identity and foot toe-pattern/skin belong to
  the same model in every shot; a new face or a new foot pattern in one shot
  fails the image even if each passes alone.
- X2 Same light, same distance: the light that makes the face even is the light
  that makes the foot sheen a soft glow, not an oily spot; if the face light
  and the foot light disagree, the image is composited, not photographed.
- X3 Same pose phase: face expression, body lean, foot contact, and calf shape
  all belong to the same standing or walking phase; a neutral face with a
  mid-stride foot, or a relaxed calf with a 120 mm arch, fails.
- X4 No beauty-word drift in either half: if the face is prettier than A or the
  foot is smoother than a real foot, both halves were pulled by the same
  generic prior — fix the prompt wording, not the adapter alone.

### 3.4 Common fused failures (face + foot together)
| Symptom | Likely cause | First fix |
|---|---|---|
| Face is a cousin, foot is plastic | Generic beauty words in both blocks; high CFG | Remove beauty words from both blocks; lower CFG; verify before/after restoration |
| Face passes, foot has 6 toes | Peep-toe close crop is the highest-risk area; foot not checked at 100% | Detail crop at 100%, toe count first; name skeletal landmarks in the foot block |
| Foot passes, face cropped out | Full-body framing without face-detailer; no minimum face-size rule | Face-detailer pass; reject "cannot verify" |
| Both drift across a batch | Reusing B as reference for face and foot | Always return to original anchor A and original foot reference |
| Face pose locked, foot pose free (or vice versa) | InstantID KPS ControlNet locks face pose only | Drop KPS ControlNet or switch to PuLID/FaceID; test angles separately |
| Skin plastic on face and foot | Overused face-swap / restoration pass | Reduce restoration weight; check F10 and T8 together |

---

## 4. What is still untested / unknown
- No generation was run in this branch; **no method above has been validated
  on the actual reference A or the actual model's foot** — all recommendations
  are literature-based.
- The correct ArcFace pass threshold for this woman/toolchain is unknown
  (sources disagree: 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85).
  Calibration on A↔A and A↔other-women pairs has not been done.
- Which adapter (PuLID vs InstantID vs FaceID vs LoRA) holds *this* face best
  across full-body high-heel poses is unknown; distinctive faces sometimes only
  land on InstantID **[SINGLE-SOURCE]**.
- Whether ReActor's 128×128 inswapper ceiling is visible at portfolio
  print/display size is untested.
- Whether the project's actual generator (closed tool vs ComfyUI/SDXL/Flux)
  even exposes FaceID/InstantID/PuLID/LoRA controls is unknown — if it is
  prompt+reference-only, the adapter advice does not apply and the fallback is
  reference discipline + face-size + repair pass.
- No measurement of how much the high-heel full-body framing (small face)
  degrades identity on this toolchain; the ADetailer remedy is literature-based
  only.
- Licensing for any published/sold portfolio use of InsightFace-derived weights
  is unresolved (see §1.2).
- No 120 mm-specific biomechanics found: all pressure % figures are for 5 cm /
  9 cm heels; no source gives forefoot load, plantarflexion angle, or arch
  height at exactly 120 mm. Do not quote a 120 mm %.
- Toes gripping / clawing in a stiletto: no source quantified this; whether toes
  curl, grip, or stay flat in a 120 mm pointed box at EU 37/38 is untested.
- EU 37/38 last specifics: no source gives toe-box width/depth, peep-opening
  size, or which toe shows for this exact last — the "big toe + possibly 2nd"
  rule is generic peep-toe guidance.
- Sweat sheen on dorsal foot specifically: sheen sources are general skin /
  face photography; no source measured sweat/sebum on the dorsum of the foot
  in heels.
- Skin-tone, age, and individual variation: vein visibility, hair, crease depth,
  and callus vary by person/age/tone; no source in this pass gives a range to
  calibrate against.
- Conflicting pressure numbers: Michigan 2-inch +75% vs flat vs 3-inch +75% vs
  barefoot — unresolved; needs a primary source before any % is used in a
  prompt or caption.
- Prevalence figures (70/20/9 foot shapes, ~50% AI distortion rate) are each
  single-source; do not present as settled facts without a second source.
- Redness fade time / pressure-mark duration: "several minutes to fade" is
  single-source, anecdotal; no timed measurement found.
- The fused prompt blocks in §3.2 and the merged checklist in §3.3 have NOT
  been tested in any generation. Promote only after two passes.

---

## 5. FRAMEWORK — Standards (round 1, 2026-12-02, theory only)

The framework sits above §1–§4. §1–§2 are the research; §5–§9 are the
system that turns that research into one checkable skill. Nothing in §5–§9
overrides §0: face ≥95% identical to A, always, image or video.

### 5.1 What "face unchanged" means
"Unchanged" is defined by the F1–F8 reject items (§0.1, §1.6, §3.3), not by
a feeling of similarity. A face is unchanged when ALL of these hold in B
against A:
- MAY change (scene only): pose angle within the tested range, background,
  outfit, shoes, lighting intensity within the locked shot conditions.
  Expression, age, makeup, hairstyle may change ONLY in a separate,
  explicitly labelled test — never inside an identity test.
- MAY NOT change: face outline/shape, eye spacing/shape, eyebrow shape/
  thickness/arch/height/asymmetry, nose bridge/tip/nostrils/length, lip
  thickness/width/Cupid's bow/corners, chin prominence/jaw angle, ear
  size/shape/protrusion, every mole/freckle/scar (side, position, size),
  natural asymmetry (one eyebrow higher, smile pull, eye-size difference),
  hairline shape/parting side, apparent age, makeup level, skin tone/
  undertone under the same light.
- A face that is slimmer, rounder, longer, younger, prettier, more
  symmetrical, or with a narrower/smaller nose than A has DRIFTED, even if
  it is attractive. "Prettier than A" is a fail, not a pass.
- Identity is an embedding, not text (§1.1): text alone cannot hold one
  face. The anchor A + a fixed identity block verbatim + an identity
  mechanism (adapter/LoRA/repair pass, §1.2) are all required; text alone
  is not a method.

### 5.2 What "skin looks real" means — one rule for the whole body
Skin is ONE system, not five different skins. The same seven dimensions
apply to face, hands, feet, legs, and torso/arms; each part then adds its
own anatomy (§6). A part that breaks the shared rule breaks the image,
even if every other part passes.
1. **Wrinkles/creases — anchored, not random.** Creases sit where skin is
   fixed over a joint or where load folds it: face expression lines,
   knuckle creases at MTP/IP and finger MCP/IP joints, palm creases,
   wrist/ankle creases, knee/elbow folds, neck lines. Random wrinkles
   elsewhere = fake. No creases at all under load = floating/plastic.
2. **Texture — pores and fine lines visible at close crop.** Real skin
   shows pores, fine lines, and a fine surface relief at close crop.
   Poreless, airbrushed, waxy uniformity = plastic. Over-sharpened
   texture (every pore a black dot) = fake in the other direction.
3. **Lustre/sheen — localised, not uniform.** Fine relief breaks specular
   light into many small highlights = healthy sheen; sebum/sweat levels
   relief into one large highlight = shine/oil (§2.2). Sheen is shinier
   on bony high points (cheekbone, knuckles, ankle, dorsum ridge,
   shin, collarbone) and more matte on fleshy areas. Uniform gloss OR
   uniform matte across a whole part = fake.
4. **Pores — size and density vary by site, never identical everywhere.**
   Larger/more visible on nose/cheeks, finer on arms/legs, largest on
   palm/sole where they are sweat pores, not oil pores. A single pore
   size stamped over face, hand, and foot = fake.
5. **Veins — visible where skin is thin, hidden where it is thick.**
   Dorsal hand/foot, inner wrist, temples, neck, shin, and forearm show
   veins in many people; palm/sole almost never show surface veins.
   Veins follow anatomy (dorsal venous arch on hand and foot, great
   saphenous vein along the leg) — they do not wander randomly, and they
   do not appear as identical blue lines on both sides.
6. **Dark marks — moles, freckles, spots, scars, stretch marks.**
   Every mark in A must be present in B, correct side/position/size,
   none added, none erased (§0.1 F8). Freckles cluster on sun-exposed
   sites (nose, cheeks, shoulders, dorsal hands); stretch marks are
   linear, on torso/hips/thighs, red-purple when new, white-silvery
   when mature [SINGLE-SOURCE — torso stretch-mark description from
   the 2026-12-02 body-site search]. Scars and calluses are local,
   not spread evenly.
7. **Fine hairs — present on hair-bearing skin, absent on glabrous skin.**
   Fine vellus hairs on dorsum of hand/foot, arms, legs, face (peach
   fuzz); NO hair on palm or sole. Hairs follow growth direction and
   vary in density; a uniformly hairy or uniformly hairless body = fake.
   Sources for the shared skin rule: Columbia skin-appearance taxonomy
   (micro/meso/macro scale, pores, freckles/moles, fine wrinkles) —
   https://cave.cs.columbia.edu/old/publications/pdfs/Igarashi_CUTR05.pdf ;
   body-site map (face thinner than back/palms/shins; chest/inner arms
   thin, outer thigh/back thicker; chest/upper back more oil glands,
   arms/legs fewer and prone to dryness) —
   https://www.skindoctor.ai/post/the-body-site-map-why-your-arms-chest-neck-and-legs-each-need-their-own-skincare-plan — 2026-12-02.
   Skin-thickness frame (Korean-adult samples, method-dependent, use as
   orientation not precision): total skin eyelid ~0.5–0.6 mm, back ~2 mm
   (thickest total skin in that sample); epidermis eyelid ~0.05 mm,
   cheek ~0.08 mm, palm ~0.17 mm, sole ~0.60 mm; dermis eyelid ~0.6 mm,
   back ~4 mm [SINGLE-SOURCE — search summary of Lintzeri et al.
   systematic review + Korean-adult study, via
   https://scienceinsights.org/human-skin-thickness-chart-measurements-by-body-site/
   and https://quantumorbitlabs.com/en/blog/what-is-the-epidermis —
   2026-12-02]. Rule of thumb for this skill: eyelid thinnest, palm/
   sole thickest, face thinner than back, dorsal hand/foot thin and
   mobile, plantar/palmar thick and bound down.
8. **Tone / whiteness — one person, one tone, under one light.**
   Skin tone and undertone are the SAME person across face, hands,
   feet, legs, and torso in the same image, under the same light.
   A face lighter than the hands, or feet darker than the legs with
   no lighting reason, = composited, not photographed. "Whiteness"
   is not a target: do not lighten skin to make it "cleaner" — that
   is the same generic-prior drift as "prettier face" (§5.1).
   Tone varies by sun exposure (face/hands/dorsal feet more exposed
   than torso) — but as a gradient, not as mismatched patches.

### 5.3 The unified skin test (one sentence per part)
For every visible part, ask the same four questions: (a) is the texture
visible at close crop, (b) is the sheen localised, (c) are veins/marks/
hairs where anatomy puts them and nowhere else, (d) does the tone match
the rest of the body under this light? Fail any one question on any
visible part = note it; fail it on the face (F10) or the foot (T8) =
reject under the merged checklist (§8).

## 6. FRAMEWORK — Per-body-part template (one template, five parts)

Every part below uses the SAME seven rows: skin thickness, veins,
wrinkles/creases, pores/hairs, sheen, pressure/compression, asymmetry.
Read a part by its rows; compare parts by the same row. The foot rows
repeat §2 in compressed form — §2 is the full worked example, this
section is the framework that makes foot, hand, face, leg, and torso
checkable the same way.

### 6.1 Face (identity + skin — see §1 for the full identity research)
- **Skin thickness:** thinnest at eyelids (~0.05 mm epidermis), thickest
  on face at nose sidewall / upper lip; cheek epidermis ~0.08 mm
  [SINGLE-SOURCE — Lintzeri review summary, see §5.2]. Thin skin =
  veins and redness show more easily; thick nose/chin skin shows
  larger pores.
- **Veins:** temporal veins at temples, small veins at inner eye
  corners and nose sides; NOT a blue network across the cheek. Visible
  veins on the face are subtle; a prominent blue vein map on the cheek
  = wrong part (that belongs to dorsal hand/foot).
- **Wrinkles/creases:** expression lines (forehead, crow's feet, smile
  lines) follow muscle direction; they deepen with expression and do
  not appear at rest in a young face. No random wrinkles on the cheek.
- **Pores/hairs:** pores largest on nose/cheeks, finer on forehead/
  chin; fine vellus hairs (peach fuzz) on cheeks/jawline, visible only
  at close crop in side light. No terminal hairs on the face except
  eyebrows/lashes (and the model's own facial hair, if any — fixed
  in the identity block).
- **Sheen:** T-zone (forehead/nose) shinier than cheeks; soft glow on
  cheekbones, matte on jawline. One large mirror highlight across the
  whole face = oil, not glow (§2.2).
- **Pressure/compression:** glasses/sunglasses marks on nose bridge,
  hat band line on forehead, pillow creases after sleep — local and
  temporary only. No shoe-style pressure redness on the face.
- **Asymmetry:** one eyebrow higher, smile pull to one side, eye-size
  difference — preserved, never averaged (§0.1 F9). This asymmetry IS
  part of identity.

### 6.2 Hands (dorsal + palmar — the face's twin for identity)
- **Skin thickness:** dorsal hand epidermis ~0.14–0.19 mm, thin and
  mobile, loosely connected, freely movable; palmar skin thick,
  glabrous (hairless), firmly bound down by fibrous septa, with a
  thick cuticle and fine ridges (fingerprints) [sources:
  https://bookdome.com/health/anatomy/Surgical-Anatomy/The-Wrist-And-Hand-Surface-Anatomy-Part-2.html ;
  https://www.cosmeticsandtoiletries.com/research/literature-data/article/22937933/the-flip-sides-of-hand-skin-aging-how-dorsal-differences-present-a-novel-market-opportunity ;
  https://jaypeedigital.com/eReader/chapter/9781907816321/ch1 — 2026-12-02].
  Dorsal hand full-thickness skin ~2.3 mm (female mean, one study)
  [SINGLE-SOURCE — Aesthetic Medicine 2025 hand dorsum review, via
  search result]. Palm: ~2,800 sweat glands per square inch, no
  sebaceous glands, no hair.
- **Veins:** ALL larger veins of the hand are dorsal; most blood
  returns dorsally. Dorsal venous arch on the back of the hand,
  convexity down, draining to radial (outer) and ulnar (inner) veins.
  Palm shows almost no surface veins. A veiny palm = wrong anatomy.
- **Wrinkles/creases:** knuckle creases anchored at MCP/IP joints
  (tethered to deep fascia — if a flexion crease is absent, the joint
  has not been moving); three palmar creases + wrist creases, also
  tethered; fine papillary ridges (fingerprints) on palm/fingers.
  Dorsal skin glides freely, so dorsal creases are shallow and move
  with the joint.
- **Pores/hairs:** fine hairs on dorsum, especially over the first
  bones of the fingers; NO hair on palm. Pores visible on dorsum at
  close crop; palm shows ridges and sweat pores, not oil pores.
- **Sheen:** knuckles and dorsal ridges shinier; palm more matte and
  slightly damp-looking from sweat, never glossy. Uniform gloss on
  the whole hand = plastic.
- **Pressure/compression:** ring indentation, watch/bracelet line on
  wrist, grip pressure on palm, pen/callus on fingers — local, faint,
  and consistent with what the hand is doing. A hand holding a heel
  strap shows strap pressure; a relaxed hand shows none.
- **Asymmetry:** dominant hand slightly larger/more veined/more
  callused; left/right hands are not mirror clones — finger length,
  vein pattern, and crease depth differ.

### 6.3 Feet (worked example — full detail in §2)
- **Skin thickness:** dorsal ~2 mm, thin/mobile, little fat; plantar
  4–5 mm, thickest over heel/distal metatarsals, no hair, no sebaceous
  glands, numerous sweat glands (§2.2).
- **Veins:** dorsal venous arch over metatarsal heads, plainly visible
  in many people; plantar sole shows almost no surface veins.
- **Wrinkles/creases:** transverse creases anchored at MTP/IP joints
  (dorsal skin glides 2–3 cm, plantar ≤1 cm); transverse folds across
  the ball under load, wrinkles around the compressed heel, fanning
  lines from Achilles (§2.3).
- **Pores/hairs:** fine vellus hairs on dorsum, NOT on sole; pores and
  fine lines at close crop; callus/dryness on plantar weight-bearing
  zones only.
- **Sheen:** shinier on bony high points (ankle, dorsum ridge), matte
  on fleshy areas; localised, never uniform (§2.2).
- **Pressure/compression:** faint redness at peep-toe rim, heel cup,
  over knuckles; toes pressed together in the pointed box, little toe
  compressed/curled, skin compressed between toes (§2.5–2.6).
- **Asymmetry:** toe-length pattern is one per model but left/right
  feet differ in toe length, vein pattern, crease depth, and pressure
  redness — never mirror clones (§2.9 T13).

### 6.4 Legs (shin, calf, knee, ankle — the bridge between foot and torso)
- **Skin thickness:** shin skin thin over bone, calf skin thicker with
  more subcutaneous fat; knee skin thick and creased. Face is thinner
  than shins; shins are thinner than back (body-site map, §5.2).
- **Veins:** great saphenous vein along the inner leg, small saphenous
  vein behind the calf/ankle; surface veins visible on shin/calf in
  many people, faint blue winding lines, NOT a raised purple network
  unless the brief is varicose veins (a medical sign, not a portfolio
  default). Ankle veins converge toward the dorsal foot arch.
- **Wrinkles/creases:** knee creases (front, when bent; back of knee,
  when straight), ankle creases at front in plantarflexion (§2.3),
  fine horizontal lines on the shin when the leg is bent. No wrinkles
  on a straight, relaxed calf.
- **Pores/hairs:** hair follicles visible as small dark dots on shin/
  calf/thigh at close crop; pores finer than on the face, larger than
  on the torso. Shaving stubble, if present, is uniform in direction
  and length — not patchy.
- **Sheen:** shin (bony, front) shinier than calf (fleshy, back);
  knee shinier than thigh. Sweat sheen after walking concentrates on
  shin/calf, not as one mirror patch.
- **Pressure/compression:** sock/stocking band lines at calf/ankle,
  shoe-strap lines at ankle, knee pressure when kneeling — faint,
  horizontal, and exactly where the band/strap sat. In a 120 mm heel:
  calf visibly shortened/contracted, Achilles taut or slack by phase,
  ankle not at 90° (§2.7).
- **Asymmetry:** one calf slightly larger (dominant leg), vein pattern
  and hair density differ left/right; knee crease depth differs.

### 6.5 Torso / arms (chest, back, shoulders, abdomen, upper arms, forearms)
- **Skin thickness:** chest and inner arms thin; outer thigh and back
  thickest (~2 mm total skin on back, dermis up to ~4 mm); abdomen
  varies with fat. Back is the thickest total skin in the body-site
  sample (§5.2).
- **Veins:** chest/shoulders show faint veins in thin skin; upper back
  rarely shows surface veins; forearms show veins (cephalic/basilic)
  along their length, more visible when the arm hangs or grips.
  Abdomen shows almost no surface veins in a normal portfolio shot.
- **Wrinkles/creases:** neck lines from flexion, chest fine horizontal/
  vertical creasing (sun damage), waist folds when seated/bent,
  elbow creases (inner arm, when bent), shoulder creases with arm
  raised. Stretch marks: linear, on hips/thighs/abdomen/breasts,
  red-purple when new, white-silvery when mature [SINGLE-SOURCE].
  No wrinkles on a flat, relaxed back.
- **Pores/hairs:** chest/upper back have a reasonable density of oil
  glands (acne can appear there); arms/legs have far fewer oil glands
  and are prone to dryness. Fine hairs on arms/torso; keratosis
  pilaris (rough, bumpy, sandpaper feel from keratin around follicles)
  on upper arms/thighs in many people [SINGLE-SOURCE — torso skin
  source, 2026-12-02]. Pores larger on chest/back than on arms.
- **Sheen:** collarbones, shoulders, and upper chest shinier (bony
  high points); abdomen and back more matte. Sweat sheen concentrates
  on chest/back after exertion, as a broad soft glow, not a hard spot.
- **Pressure/compression:** bra/underwear strap lines on shoulders/
  back, waistband lines, watch/bracelet lines on wrist — faint,
  horizontal, exactly where the strap sat. No pressure redness
  without a cause.
- **Asymmetry:** shoulder height, arm size, and vein pattern differ
  left/right; stretch marks and moles are not mirrored.

### 6.6 How to use the template (framework rule)
- One part, one row at a time. When a part looks fake, name the ROW
  (e.g. "hand — veins: palm shows veins") before naming a fix. A
  fix that changes the wrong row (e.g. adding pores when the fault
  is uniform sheen) wastes a generation.
- The SAME row must agree across parts in one image: if the face
  sheen is localised and the foot sheen is uniform gloss, the image
  fails the fusion check (§7 X2), even if each part passes alone.
- A part not visible in the shot is NOT checked and NOT invented:
  do not write torso skin detail into a foot close-up prompt.

## 7. FRAMEWORK — Fusion rules (one image, one person, one light)

These rules replace and extend §3.1. §3.1 stays as the face+foot fusion;
§7 is the face+whole-body fusion. Where they overlap, §7 governs.
1. **One image, one light, one distance, one pose phase.** The light
   that evens the face is the light that makes hand/foot/leg sheen a
   soft glow, not an oily spot. The distance that keeps the face at
   ~1.5 m / 50–85 mm keeps the hands and feet at the same perspective.
   Face expression, body lean, hand grip, foot contact, and calf shape
   all belong to the SAME standing or walking phase. A neutral face
   with a mid-stride foot, or a relaxed calf with a 120 mm arch, fails.
2. **Fixed blocks, verbatim, every shot.** One FIXED IDENTITY block
   (face, §1.5) + one FIXED SKIN block (whole-body skin, §5.2 + the
   per-part rows in §6 that are visible in this shot) + one FIXED
   FOOT/SHOE block (§3.2). Copy all three word for word into every
   prompt. Only the SCENE AND ACTION block changes, one variable at
   a time. A part not visible in the shot is left OUT of the skin
   block for that shot — do not describe invisible skin.
3. **No generic beauty words anywhere.** Banned in every block:
   "beautiful, gorgeous, pretty, stunning, perfect, flawless, smooth,
   glowing, airbrushed, silky, porcelain". Replace with checkable
   geometry and texture: eye spacing, nose bridge, knuckle creases,
   tendon cords, pores, localised sheen, vein placement. Beauty words
   pull the face toward a generic prior AND the skin toward plastic
   in the same generation — that is why face drift and plastic skin
   appear together (§3.4).
4. **Verify against original A, never against previous B.** Face:
   §0.1 (95%, F1–F8). Skin: compare each visible part against the
   same model's real skin in A / the real reference photos, never
   against the previous generation's skin. Chaining B→B compounds
   drift in face and skin together.
5. **One variable at a time, one prompt element changed per fix.**
   Face drift → change only the identity block. Plastic skin → change
   only the skin-texture wording. Floating heel → change only the
   contact/weight wording. Never change face and skin wording in the
   same test.
6. **Two crops, one image.** Hero (full body with face, ~50 mm,
   2.5–3 m, waist-height) and detail (shoe/foot close-up, 85–135 mm,
   ~1 m, ankle height) cannot share one frame. Check the face on the
   hero crop, the hands/feet on the detail crop(s), and the torso/legs
   on the hero crop at 100%. A part too small to judge is "cannot
   verify", not Pass.
7. **Face-detailer + skin-detailer passes.** Full-body shots make the
   face small (ADetailer, §1.2) and the peep-toe a few cm². Both need
   a regional re-check pass; neither is verified from the wide shot
   alone. The same applies to hands in a full-body shot: a hand too
   small to count fingers is "cannot verify".
8. **Asymmetry is identity, everywhere.** Face asymmetry, hand
   asymmetry, foot asymmetry, leg/calf asymmetry — all preserved,
   never averaged into symmetry. Mirrored hands, mirrored feet, or a
   symmetrised face = fail.
9. **Tone is one person.** Skin tone/undertone is the same person
   across all visible parts under one light (§5.2 rule 8). A tone
   mismatch between face and hands, or hands and feet, fails the
   fusion check even if each part looks real alone.

## 8. FRAMEWORK — Merged checklist (face + whole-body skin + shoe)

Score each Pass / Fail / Uncertain / Cannot verify. **Fail any F1–F8
or T1–T5 = reject the image. Fail any H1–H5 (hand reject items) =
reject. "Cannot verify" on F14 or on any reject item = reject for
that check (do not pass what cannot be judged).** Fail on any other
item = note and re-test with that variable isolated. Full F1–F15 in
§1.6, full T1–T15 in §2.9/§3.3; this section adds the hand/body items
and the fusion items, and states the reject rules in one place.

FACE — F1–F15 (from §1.6 / §3.3, unchanged):
F1 outline/shape, F2 eye spacing & shape, F3 eyebrows, F4 nose,
F5 lips/mouth, F6 chin & jawline, F7 ears, F8 moles/freckles/marks,
F9 asymmetry, F10 skin tone & texture, F11 hairline & hairstyle,
F12 expression, F13 age & makeup, F14 framing/face size,
F15 blind "same person?" check. **Reject: fail any F1–F8.**
Core standard (§0): the face must be ≥95% identical to A.

FOOT — T1–T15 (from §2.9 / §3.3, unchanged):
T1 toe count (exactly 5), T2 toe order/length (one pattern),
T3 toe spacing in pointed box, T4 peep-toe visibility (big-toe tip
+ at most 2nd), T5 arch/heel geometry at ≥120 mm, T6 ground/shoe
contact, T7 dorsum relief, T8 skin texture, T9 creases in correct
places, T10 sheen localised, T11 pressure signs (subtle), T12 ankle
bones, T13 left/right asymmetry, T14 walking vs standing consistency,
T15 nail/skin colour consistency. **Reject: fail any T1–T5.**

HAND — H1–H10 (new in this framework round):
- H1 Finger count: exactly 5 digits per visible hand (4 fingers +
  thumb); no extra, missing, or fused fingers; each finger has its
  own knuckle and nail where visible. **Reject on fail.**
- H2 Finger order/length: index/ring length pattern consistent
  across both hands and across shots; thumb thickest at base,
  little finger smallest; no two fingers identical. **Reject on fail.**
- H3 Knuckle creases anchored at MCP/IP joints; palm creases
  (three) present and tethered; no random wrinkles on the dorsum.
  **Reject on fail.**
- H4 Dorsal vs palmar skin correct: dorsum thin, veins/tendons/
  fine hairs visible; palm thick, glabrous, ridged, no hair, no
  surface veins. A veiny or hairy palm = fail. **Reject on fail.**
- H5 Nails: short, clean, curved over fingertip pulp, cuticle line
  visible; polish (if any) one solid colour, no art, no cloned
  nails. **Reject on fail.**
- H6 Skin texture: pores/fine lines on dorsum at close crop; no
  poreless plastic; no over-sharpened pore dots.
- H7 Sheen localised: knuckles/dorsal ridges shinier, palm matte;
  no uniform gloss.
- H8 Veins follow anatomy: dorsal venous arch, radial/ulnar
  drainage; veins differ left/right; no random blue lines.
- H9 Left/right asymmetry: hands are not mirror clones (size,
  vein pattern, crease depth, callus).
- H10 Hand pose matches the phase: grip, touch, or rest is
  consistent with standing/walking and with what the hand is
  holding; no floating or rubber-bent fingers.

LEG / TORSO / ARMS — L1–L8 (new in this framework round):
- L1 Skin texture visible at close crop on every visible part
  (pores, fine lines, fine hairs where anatomy puts them); no
  poreless plastic anywhere.
- L2 Sheen localised per part (shin/collarbone/shoulder shinier,
  calf/abdomen/back more matte); no uniform gloss, no uniform matte.
- L3 Veins where anatomy puts them (shin/calf/forearm/chest faint;
  abdomen/back almost none); no random or mirrored vein maps.
- L4 Creases/folds only where joints bend or load folds skin
  (knee, elbow, waist, neck, ankle); no random wrinkles on a
  straight, relaxed limb or a flat back.
- L5 Marks consistent: every mole/freckle/scar/stretch mark in A
  present, correct side/position/size; none added, none erased.
- L6 Tone matches the rest of the body under this light (face =
  hands = legs = torso, as one person, one light).
- L7 Pressure/compression only where something pressed (strap,
  band, shoe, grip) — faint, horizontal, exactly where it sat.
- L8 Left/right asymmetry preserved (calf size, vein pattern,
  hair density, crease depth differ).

FUSION — X1–X6 (extends §3.3 X1–X4):
- X1 Same person, same body: face identity, hand pattern, foot
  toe-pattern, and skin all belong to the same model in every shot.
- X2 Same light, same distance: face light = hand light = foot
  light = torso light; one distance/perspective for the whole body.
- X3 Same pose phase: face, body lean, hand grip, foot contact,
  and calf shape all belong to the same standing or walking phase.
- X4 No beauty-word drift in any part: if the face is prettier
  than A or any skin is smoother than real skin, both were pulled
  by the same generic prior — fix the prompt wording, not the
  adapter alone.
- X5 Same skin system: the §5.2 seven dimensions give the same
  answer on every visible part (texture visible, sheen localised,
  veins/marks/hairs in the right places, tone matched). One part
  breaking the shared rule fails the image.
- X6 No part is "cannot verify" on a reject item: face, hands,
  and feet must each be large enough in some crop to judge their
  reject items. If a reject item cannot be judged, the image is
  not passed — it is held for a detail crop.

## 9. FRAMEWORK — Open gaps (what is still missing for the next round)

Carried forward from §4 (unchanged, still open): ArcFace threshold
conflict (Q39), adapter choice untested (Q40), ReActor 128×128
ceiling / ADetailer remedy untested (Q41), toes-gripping and EU 37/38
last specifics untested (Q42), no 120 mm biomechanics / dorsal-foot
sweat sheen / skin-tone-age variation range unmeasured (Q43), fused
prompt blocks + merged checklist untested (Q44, now extended by §8
H1–H10 and L1–L8 — also untested), InsightFace licensing unresolved,
no generation run in this branch at all.
New gaps opened by this framework round:
- **G1 Whole-body skin numbers uncalibrated.** Skin-thickness figures
  in §5.2/§6 are orientation ranges from Korean-adult samples and a
  systematic review summary [SINGLE-SOURCE]; they are NOT calibrated
  to this model's age, tone, or body sites. No pore-size, hair-density,
  or vein-visibility range by tone/age exists in this file. Next round:
  find a variation range by tone/age, or mark each figure as
  "orientation only, do not write into a prompt as a precise mm".
- **G2 Hand checklist H1–H10 untested.** No hand generation has been
  checked against H1–H10; the reject line (fail H1–H5 = reject) is a
  framework proposal, not a tested rule. Next round: one authorised
  generation with visible hands, scored against H1–H10.
- **G3 Leg/torso checklist L1–L8 untested.** Same status as G2; the
  L-items are anatomy-grounded but have no generation evidence.
  Next round: score one full-body image against L1–L8.
- **G4 Face ≥95% has no numeric harness yet.** §0 defines 95% by
  F1–F8 + F15, explicitly NOT by an ArcFace number, because no
  threshold is settled (Q39). That leaves 95% as a human judgement
  until calibration is done. Next round: calibrate A↔A (ceiling) and
  A↔other-women (floor) with one named embedder + alignment, then
  decide whether a numeric line can sit alongside the item check —
  without replacing it.
- **G5 Video identity drift unmeasured.** §0 applies the 95% rule to
  video, but no frame-by-frame drift data exists in this file.
  Next round: define the frame sampling (start/middle/end/angle
  change) and the fail rule for a single bad frame.
- **G6 Skin-tone gradient by sun exposure unquantified.** §5.2 rule 8
  says tone is one person with a sun-exposure gradient, but no
  source in this pass quantifies how much lighter/darker face vs
  hands vs torso should be. Next round: find a measured gradient
  or mark it as "judge by eye against A, do not write a number".
- **G7 Fused prompt blocks still draft.** §3.2 blocks are untested;
  the §7 fixed skin block (whole-body, visible parts only) is also
  a draft and has not been written out in full. Next round: write
  the FIXED SKIN block in full, keep it draft, promote only after
  two passes.
- **G8 120 mm biomechanics still missing.** No source tested 120 mm
  exactly (§2.7, Q43); the framework's leg/calf rows (§6.4) rely on
  lower-heel direction, not 120 mm numbers. Do not quote a 120 mm %.

---

## §10 ROUND 2 — EXHAUSTIVE DETAIL, ITEM BY ITEM (2026-12-02)

Theory only, no image generation. User instruction: more detailed is better; ~1000 details per feature if possible; proactively add details the user did not name; go online, find real people, compare one by one, walk the previous-round sites (100-site list, worldwide 203-site batch, all learning files) one by one, same methods/flow as before, for face identity and whole-body skin.

Dead rules unchanged: §0 face ≥95% identical to A, §0.2 shoe block fixed, heel ≥120 mm.

### §10.1 Where the detail lives

Round 2 detail is in 11 batch files in this same references/ folder (15,698 lines total), not pasted in full into this file — this section is the index, the key corrections, and the merged-checklist additions. Each batch file follows What / Normal variation / Drift from A / Check against A per item, with [SINGLE-SOURCE] / [UNMEASURED] / [CONFLICT] flags, no invented numbers.

- `round2-detail-eyes-exhaustive.md` — eyes, E001–E325 (809 lines). Iris/pupil/catchlight, upper lid + MRD1/ptosis, lower lid, lashes, spacing/geometry, eye shape, corners + epicanthal fold 4 types, asymmetry as signed L–R differences, under-eye, tear duct, sclera, brow bone/socket, gaze/dynamics incl. video, makeup as master confounder. Sourced: pupil 2–4 mm bright / 4–8 mm dim; HVID 11.64±0.49 mm; IPD ~63 mm; Korean PFL 27.0±1.8 / PFH 8.0±1.0 mm (Park 2008, n=498); MRD1 4–5 mm; lashes upper 7–8 mm typical; heterochromia 0.063% photo-counted; makeup +6% perceived eye size (liner/mascara). 47 open gaps listed in-file.
- `round2-detail-eyes-nose.md` — eyes + nose, real-person comparison walk (1,445 lines). Supplement S1–S6. Audited 1,266 distinct URLs / 703 domains.
- `round2-detail-nose-exhaustive.md` — nose, N-001–N-401 (622 lines). Bridge, tip (TDP 6–10 mm [SS]), nostrils (axis 30–45°), alar wings, columella (2:1 columella:lobule), basal view, ratios, views/asymmetry, skin (3 thickness zones, zone conflict), age/expression/light/camera. 37 [SS], 18 [UNMEASURED], 10 conflicts.
- `round2-detail-mouth-exhaustive.md` — mouth/lips, M001–M420 (687 lines). Thickness, shape, Cupid's bow, border/vermilion, width, corners, colour, texture/lip print, teeth, smile lines, chin crease, expression/FACS AUs 10–28, profile/3D, asymmetry. 192× UNMEASURED, 119× [SS], 12 conflicts. ≥95% operationalised as zero FAILs + ≤5 BORDERLINEs (proposed, NOT an ArcFace cosine).
- `round2-detail-mouth-brows-ears.md` — mouth/brows/ears/chin/marks/hairline/asymmetry (631 lines). Brows are the top recognition cue (Sadr 2003; Zhang 2024). Lip axes independent. Ear protrusion ≤2 cm / <25° with conflicting 20–30°/35° boundaries kept. Gonial angle ~120–130° (sex-difference conflict). Asymmetry baseline RMS ~0.80 mm (Taylor 2014). 28 [SINGLE-SOURCE], 15 [CONFLICT].
- `round2-detail-brows-ears-exhaustive.md` — brows B-000–B-231, ears E-000–E-178, 411 items (679 lines). 43 single-source, 15 unmeasured.
- `round2-detail-chin-face-exhaustive.md` — chin/jaw/face shape, 338 entries / 410 slots (2,559 lines). Chin cleft/crease, jawline/gonial/masseter, 7-class face shape, thirds/fifths, cheekbones, forehead, 50 confounders X-001–050, 30 sourced number rows, 17 topics UNMEASURED, 14 conflicts, 143 [S1], 20 real-person pairs.
- `round2-detail-moles-hairline-exhaustive.md` — moles MO 108, freckles FR 87, scars SC 81, hairline HL 123, cross-cutting XF 40; 439 items (733 lines). 16 [SINGLE-SOURCE], 15 [CONFLICT], 19 [UNMEASURED]. Cindy Crawford mole above left upper lip corroborated; Marilyn Monroe mole side CONTESTED — never use her as a side exemplar.
- `round2-detail-unamed-face.md` — details the user did not name, UN-001–UN-520 (3,051 lines). Philtrum, teeth, tongue, neck, masseter, earlobes, nostrils, tear ducts, under-eye, crow's feet, nasolabial folds, chin crease, oil/sweat sheen, pigmentation, facial hair, redness/capillaries, cross-cutting age/sex/ancestry/weight.
- `round2-detail-unamed-skin.md` — whole-body skin the user did not name (2,780 lines). Sebum/sweat, pigmentation, stretch marks, scars, body hair, joints (knuckles/elbows/knees/ankles/wrists), collarbones/shoulders/back/abdomen, folds, cellulite, veins, nail beds/cuticles, tone gradients, age spots, dryness, goosebumps. 54 single-source, 20 unmeasured, 8 conflicts.
- `round2-detail-skin-body.md` — whole-body skin per part, hands dorsal vs palm, feet dorsum vs sole, legs, torso/arms, 120 mm stiletto context (1,702 lines). 30+ sources.

Total numbered checkable items across the exhaustive files: eyes 325 + nose 401 + mouth 420 + brows/ears 411 + chin/face 338 + moles/hairline 439 + un-named face 520 ≈ 2,854 numbered items, plus the un-numbered skin-body / eyes-nose / mouth-brows-ears drafts. This is hundreds per feature, not ~1000 per feature — the ~1000-per-feature target was not reached in one round; see §10.4.

### §10.2 Key corrections from Round 2 (do not use the old versions)

- Canons fail in real people: Saudi sample — eye gap wider than fissure in 55.9% M / 74.7% F; nose wider than gap in 92% M / 56% F; facial thirds unequal (p<0.0001). Never score A against a canon; score B against A.
- Malay vs Chinese double eyelid: 100% vs 70.1%; crease height 8.33 vs 4.91 mm; intercanthal 34.21 vs 35.85 mm — a third point between the draft's conflicting 30–31 / ~38 mm values.
- Pupil asymmetry: transient anisocoria ≥0.4 mm in 19% at any exam, 41% at least once in 5 days, only 3% in all 10 sessions (Lam 1987). Score pupil asymmetry only if ≥~1 mm, same direction, repeated, matched light.
- Nose skin: thickest at tip, but soft-tissue envelope thickest at nasion, thinnest at rhinion (MRI, n=325). 3-zone skin model.
- Heterochromia: 0.063% by two direct counts 50 years apart — not "~1%". Central heterochromia vs hazel has no agreed boundary.
- Nasal deviation 54–68% figures are rhinoplasty-seeker clinic rates only, not population rates.
- Record A↔A range across ≥2 photos of A per item first; single-photo A → pupil, puffiness, pores, flare are uncertain.
- Ears: most retail/fashion sites show small faces with hair covering ears — ears are usually CANNOT VERIFY there; never invent a detailed ear for a hair-covered A.
- Mouth: mouth-width canon (1.5× nose width) fails in ~half of people (Farkas). Interlabial gap boundary conflict 3 vs 4 mm kept.
- Face-similarity % scales are irreconcilable across sources; ≥95% is judged by item check + blind check, not by any cosine number.

### §10.3 Site-walk method — honest limit (applies to all Round 2 batches)

All batches inventoried the learning files by script: 1,266–1,270 distinct URLs / 703 domains / 1,728 mentions (counts differ slightly by extraction method; the worldwide batch contains 279 unique URLs in-file, not 203 — discrepancy kept in the files). Representative pages were opened by text fetch; targeted real-person searches were run (Farkas n=1,470; Park n=498; ANSUR II n=6,068; Tamir 1,793 photographed real people; Korean n=2,229; Gujarati n=250; Saudi n=400; Brazilian CBCT n=430; etc.).

The 100/203 sites are a shoe corpus, not a face corpus: their text contains almost no eye/nose/mouth description, and text fetch cannot see model photographs. No face/skin claim in Round 2 rests on a heel site. Literal one-by-one opening of all 1,266 URLs was not achieved in one turn (rate limits: browser.open 429s; reddit policy-blocked; Instagram/TikTok/Facebook/YouTube login/video-walled; adult sites not opened, no pornographic media downloaded). A visual one-by-one pass over the model-photo pool — live browser / image viewing — is still open work (Round 3, see §10.4).

### §10.4 Still coarse — what needs Round 3

- Count: hundreds per feature, not ~1000 per feature. Each feature needs another pass to approach 1000 distinct checkable details, especially eyes (325) and nose (401).
- No numeric A↔B drift threshold for most items; per-item mm drift thresholds mostly UNMEASURED (192 in mouth alone).
- ArcFace / 95% numeric harness still unsettled (G4); video drift unmeasured (G5); dynamic mouth identity (smile stages, speech visemes) theory-only.
- Hand checklist H1–H10 and leg/torso L1–L8 still anatomy-grounded proposals, zero generation evidence.
- Visual pass still open: model-photo pool (300+ URLs) unexploited for visual face/skin comparison; login-walled social/video sites unopened.
- FIXED SKIN block not yet written in full (G7); 120 mm biomechanics still unmeasured (G8).

## §11 Round 3 — 1000 per feature, type-first splitting, measurement methods (2026-12-02)

Theory only, no image generation. Target corrected by the user: 2000-5000 was exaggerated; 1000 numbered details per feature is enough. Measurement methods are Round 3 only, NOT Round 2. Round 2 polish points applied in Round 3: (1) ears as a separate 1000-detail feature, (2) eyes/nose/mouth from hundreds to 1000 each, type-first, (3) proactively added un-named details made more detailed, (4) whole-body skin per part with the same template, hand/leg checklists verified against real-person photos, (5) adult sites as a MAIN data source for face/skin, (6) login-walled sites removed from counts — only actually opened sites count.

Dead rules unchanged: §0 face >=95% identical to A, §0.2 shoe block fixed, heel >=120 mm.

### §11.1 Counts per feature (cumulative, Round 2 + Round 3)

| Feature | Round 2 | Round 3 new | Cumulative | Target 1000 |
|---|---|---|---|---|
| Eyes | 325 | 1000 (E326-E1325) | 1325 | MET |
| Nose | 401 | 599 (N-402-N-1000) | 1000 | MET |
| Mouth/lips | 420 | 580 (M421-M1000) | 1000 | MET |
| Brows + ears (combined) | 411 | 590 | 1001 | MET |
| Ears alone (split out) | 179 | 290 + 531 | 1000 (E-000-E-999) | MET |
| Chin/jaw + face shape | 338 | 1000 | 1338 | MET |
| Moles/freckles/scars + hairline | 439 | 1000 (R3-001-R3-1000) | 1439 | MET |
| Un-named face | 357 written | 400 | 757 written / 1000 numbering | BELOW — 243 slots reserved |
| Whole-body skin | 146 section items | 1000 (items 147-1146) | 1000 new | MET |
| Adult sites (new details) | — | 40 (AS-001-AS-040) | 40 | — |

Splitting method (user's): type-first, then sub-part, then sub-sub-part; outline only at the top, details underneath. Nose: type → bridge/wings/tip/nostrils/sides. Eyes: type → left/right separately → pupil (black, purple, brown, etc.)/whites/corners/lashes. Eyebrows: direction/head/tail. Same method for mouth, ears, chin/jaw, face shape, whole-body skin.

### §11.2 Measurement methods (Round 3 focus)

File: references/round3-detail-measurement.md (M0-M7). 95% face identity check (F1-F8 fail = reject, F15 blind check, side-by-side vs A only, face >=~10% frame height or "cannot verify" = reject). Angle check: same angle in, same angle out — never invent an unseen angle (front->front, side->side). Skin check per body part. Video frame sampling: start/middle/end/every pose-angle change; any sampled frame failing F1-F8 fails the video. Calibrated vs uncalibrated: ArcFace conflict kept (0.28 / 0.30 / 0.35-0.40 / 0.40 / 0.6 / 0.75-0.85 / >=0.90, model-specific 0.1838) — NO threshold settled, NO 0.95 ArcFace threshold invented. Newly surfaced conflict: F10 reject-status — §0.1 says F9-F15 fail = note and re-test, §8 says F10 fail = reject; kept open, F10 fail recorded as reject under §8 with conflict flagged.

### §11.3 Adult sites as MAIN source (face/skin)

Files: references/round3-detail-adult-sites.md (40 AS items; 5 open sites actually learned: GlamFap CZ, Babelynx NL, Pixlust JP, IPORN Espacia Korea, AdultRankly directory; 13 login-walled listed separately with open alternatives) and references/round3-adult-sites-skin-audit.md (502 lines; batch's "51 adult sites" mostly NOT nude-model sites — ~24 fetish shoe shops, ~12 fit/wear blogs, only ~9-12 adult-content sites; 36 open-text, 1 age-wall, 1 paywall, 4 login-walled, 6 video-only, 9 snippet-only; open alternatives: Wikimedia Commons Category:Nude women verified open, Line of Action/Quickposes/SketchDaily, Croquis Cafe, EroticBeauties/PornPics/Erome/Gallery of Nudes; MetArt/Hegre/Femjoy/Zishy paid, not open). Honest limit, stated in both files: text-only round — NO nude-model photograph was viewed, no pornographic media downloaded. "Learned" means page text was fetched. One-by-one visual comparison of real people still needs a live-browser/image pass — that is open work, not claimed as done. New gaps: hosiery state, hard/flash light.

### §11.4 Missing countries (14, none closed)

File: references/round3-detail-missing-countries.md. No verified open retail product simultaneously black patent + peep-toe + 120mm + EU 37/38 in any of Israel, Iran, Morocco, Qatar, Portugal, Norway, Finland, Sweden, Hungary, Thailand, Singapore, Greece, Croatia, Russia. Peep width / red-stripe thickness / vamp depth remain [UNMEASURED] everywhere.

### §11.5 Hand/leg verification

File: references/round3-detail-hand-leg-verification.md. H1-H10, L1-L8 vs real-person text evidence: VERIFIED 13, CONTRADICTED 2, UNTESTED 3. CONTRADICTED as worded, rewordings required: H8 "dorsal venous arch" -> "dorsal venous network/plexus, variable pattern"; L6 flat tone "=" -> one person, one undertone, WITH a sun-exposure gradient. UNTESTED: H7, H10, L2. VERIFIED means supported by real-person text evidence, NOT confirmed by looking at a photo — only 2 pages actually opened; live-browser visual pass still open.

### §11.6 Still missing

- Un-named face: 243 reserved slots unfilled (forehead, temple, plus Round 2 slots) — held for fill against a real A.
- Per-item mm drift thresholds mostly UNMEASURED (192 in mouth alone).
- 95% numeric harness unsettled; video drift unmeasured; dynamic mouth identity theory-only.
- H1-H10 / L1-L8: no generation evidence (G2/G3 open).
- FIXED SKIN block not yet written in full (G7); 120mm biomechanics unmeasured (G8).
- Brows still need their own separate split-out file (ears file is ears only).
- Visual live-browser pass over real-person photos: open work for the parent agent to arrange (subagents cannot operate a live browser).

### §12 Round 3 completion (2026-12-02) — methods complete, user to be notified

- Pass standard corrected by the user (2026-12-02 19:52, in MEMORY.md): face-shape 757/1000 FROZEN, image search complete = Round 2 passed, then directly into Round 3. Round 2 image search: 30 folk labels × 5 candidates = 150 image candidates, batches 1–6 in round2-redo-*.md (eyes, nose, mouth, brows, ears/moles/hairline, hands/legs/skin). Honest grading: 贴面耳 5/5, 泪痣 4/5, 唇珠 5/5 OFF-LABEL (wrong search results), recorded as contrast/warning, never counted as support; re-search queries written in the batch files.
- Round 3 methods complete: face ≥95% (M1), ArcFace conflict kept unresolved — no threshold settled, no 0.95 invented (M5), angle same-in same-out (M2), skin per part (M3), skin texture 逐张看 7 dimensions × 5 parts (round3-skin-texture-protocol.md S0–S4), video frame sampling start/middle/end/every pose-angle change, one failed frame fails the video (M4), measurement record format (M6). Full checklist + verdict in references/round3-completion.md (R1–R2).
- NOT claimed as done: ArcFace number, per-item mm thresholds (mouth 192 lines marked UNMEASURED), angle degree boundaries, video drift rate, skin numbers by tone/age, 120 mm biomechanics %; and the visual 逐张看 / A-vs-B photo passes themselves, which need a live-browser/image pass (subagents cannot operate a live browser). Protocols define how those passes are run.
- Rounds 4 and 5 stay paused. Round 3 ends here; user to be notified by the parent agent.

## §13 Rounds 4 and 5 — closing check (2026-12-02) — methods complete, numbers honestly open

Theory only, no image generation. Full closing checklist in
`references/round5-closing-check.md` (C1–C9 + closing procedure + totals table).

- Round 4 (5 items, method level): 表情/姿势变脸仍 ≥95% (C1); 光变脸与皮肤不变 (C2);
  视频连续全身程 ≥95% 不断裂 (C3); 全身统一 (C4); 鞋与图搭配两种办法稳定性 (C5).
  Round 5 first 4 items (method level): 失败库系统整理 (C6); 提示词块定稿 (C7);
  真人校准 (C8); 极端情况 (C9). Round 5 item 5 is this closing check itself.
- Dead rules unchanged: §0 face ≥95% identical to A (F1–F8 any fail = reject),
  §0.2 shoe block fixed, heel ≥120 mm, heel black on all four sides, red sole only.
- Closing procedure: 逐项核对 → 一项失败全失败 → 修正后重核（一次只改一个变量，
  重测一律对原图 A） → 全部 100% 才算收官。收官只证明方法层面 9 项 100% + 未定数字如实挂账。
- Numbers: 核对项总数 9；已定项数 2（C5 鞋搭配办法、C6 失败库整理）；
  未定项数 7（C1–C4、C7–C9）。方法三要素（判定方法 / 通过条件 / 打回条件）齐全 9/9。
- NOT claimed as done (honestly retained, no numbers invented):
  ArcFace threshold (0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85 / ≥0.90 conflict,
  no 0.95 invented); per-item mm drift thresholds (mouth 192 lines [UNMEASURED]);
  angle degree boundaries (yaw >15° is a single-source note, not a boundary);
  video drift rate / frame-sampling density / motion-blur tolerance;
  light angle/intensity and glow-vs-oil numeric boundaries; skin numbers by tone/age;
  first-choice adapter unsettled (PuLID / InstantID / FaceID Plus V2);
  CFG and denoising strength are cited ranges, not final values;
  H7 / H10 / L2 still UNTESTED; dynamic mouth identity theory-only;
  FIXED SKIN block not yet written in full (G7); 120 mm biomechanics % unmeasured (G8);
  brows still need their own separate split-out file.
- Visual execution not done by this text-only round: the 逐张看 skin-texture pass,
  the A↔B photo comparison pass, and the A↔A / A↔other-women calibration run need
  a live-browser / image-viewing pass (subagents cannot operate a live browser).
  The protocols define how those passes are run; the passes themselves are open work.
- No image generation in Rounds 4–5. No credentials, subscription data, or user-photo content
  in any file. User to be notified by the parent agent.

## §13 Generation validation — 2026-12-02 evening (user correction: 产出了图 = 验证过了)

- User correction 2026-12-02: 之前说“理论上没有实际弄过”，现在实际上也产出了图，就代表验证过了。
  The face/skin checklist is therefore no longer "untested against generation".
- What was generated and reviewed on 2026-12-02 evening: Aiyi's face (bare-faced and
  made-up versions) in 59 reviewed images with a face verdict, all wearing the 15号
  side-open D'Orsay as the default shoe. Full shoe review in
  references/shoe-detail-image-review.md (78 images, 5 passed, 73 failed).
- Face verdicts (59 images with a face verdict; A-group 19 full-body distant shots did
  not score the face): **脸像 50 / 脸漂移 5 / 看不清或非爱意 4**.
  Drift cases: portfolio-foot-01 (tilt + heavy red lipstick), bare-face-03, bare-face-04,
  bare-good-03, bare-good-08; unclear: thin-face image (not Aiyi, face cropped),
  red-toenails-04, white-toenails-04, bare-good-07 (distant small face).
- This does NOT validate: video continuity (no video generated, still untested);
  ArcFace threshold (still unsettled, no 0.95 invented); per-item mm drift thresholds
  (still UNMEASURED); heel height in mm (photo cannot measure mm — 未能量 for all 78).
- §12's "Rounds 4 and 5 stay paused" is superseded: the user said GO on 2026-12-02
  evening. Round 4 and Round 5 files (round4-*.md, round5-*.md) are written; see
  round5-closing-check.md for the closing checklist. Notification of completion is the
  parent agent's job.
- No user photos, node / subscription / UUID / password content in any file.

## §14 已验证清单（2026-12-02 晚）——产出了图 = 验证过了


用户纠正（2026-12-02）：理论知识扎实以后，已经经过验证的东西，仓库里也要写明。以下各项都不是理论，
都是 2026-12-02 实际产出图并逐张复盘的结果，详见 references/shoe-detail-image-review.md（94 张逐张复盘）。本节更新 §13 里的旧数字（78 张、脸 59 张）为最新总账（94 张、脸 75 张）；§13 历史原文不动。

“过”= 视觉清单全过；“未过”= 已验证为未过，不是没验证。

### 高跟鞋——已验证
- 15 号侧空 D'Orsay 主款：**5 张全过**（heel-action-03 脚弓侧面、pose-wall-heel 靠墙抬跟、
  thin-long-heel-02 鞋挂脚尖、red-toenails-03 单脚撑、bare-face-01 手摸跟）。
- 18 种鞋模板：**15/18 已生成并复盘**（猫跟无 120 mm 合规形式、粗跟用户已排除、纺锤跟 spool 未生成；
  18 款展示批 16 款已生成，0/16 全过）。只有 D'Orsay 有全过的图。
- 黑色亮面漆皮：**78/78 全组无硬伤**（后附 G 组 4 张同样漆皮无硬伤）。
- 脚指甲色按批要求**全符合**：牡丹红批鲜红、白批白色、无指定批为自然色。
- 鞋跟要求是用户要求、提示词里写了：跟 140 mm、更细 4 mm（之前 120 mm）。**毫米数未验证**：
  照片本身量不出毫米数，94 张一律记“未能量”，不编数、不凭视觉判毫米数通过。

### 脸——已验证
- 爱意素颜与化过妆两版均已生成并复盘。有脸判定的 **75 张中：脸像 64、脸漂移 5、看不清 6**。
- 脸 ≥95% 的判定方法已验证可用：只与原图 A 并排比、F1–F8 任一失败打回、脸 <~10% 画高打回、F15 盲测；
  ArcFace 阈值仍未定（0.28–0.85 冲突），不得编造 0.95 cosine 阈值——这是方法未定，不是脸没验证。
- 视频连续仍**未验证**（未生成视频）。

### 鱼嘴露趾——用户已定（2026-12-02 20:41）
- **不写死，按实际情况来写：每只脚露 1 个或 2 个趾尖都可，3 个及以上不通过。**
  之前仓库写死 2 个、待用户定一个数的说法已作废。复盘判定不变：1 趾本就记“偏少、可接受”，
  2 趾为目标值，3+ 判未过；本次复盘鱼嘴露 3+ 共 18/78（首批 78 张口径）。

### 验证批总账——已验证
- 累计复盘 **94 张：过 5 张、未过 89 张**（A–F 组 78 张：过 5、未过 73；G 组第四轮/第五轮验证批 4 张：0/4；H 组素颜好评收尾 bare-good-09 至 20，12 张：0/12）
- 素颜好评系列 20 张已全部做完，用户 2026-12-02 21:02 说“可以”（接受交付）；按复盘标准 bare-good 01–20 视觉清单全过 0 张，H 组 0/12，见 references/shoe-detail-image-review.md §12。
- 主要失败点（已验证为未过）：跟后缘/跟面发红 **64/94**（头号系统性问题）；防水台违规 26/94；
  鱼嘴露 3+ 趾尖 27/94；鞋头偏圆约 27/94。失败 A、B、C 的改法均已拿图验证，均为未过。
- G 组 0/4 原因：2 张带源视频播放器 UI（不能算干净生成图）、1 张跟后缘发红＋前脚露 3 趾、
  1 张抬起脚鞋半脱。生成管线 UI 混入问题未修。

## §15 脸漂移修复 — 2026-12-03 孕妇白蕾丝裙（14 张全 REJECT，用户两次说“不像”）

- 任务：原图孕妇白蕾丝长裙，按原图做爱意版。A 候选全部测过：c031c626 车里正脸、7d 家里正脸、9a 灰毛衣正脸、原图 5 张 1F76 / E3D2 / 859E / DDE3 / EEF。
- 结果（逐张按 §0.1 对 A 并排比）：v1 全身 4 张、v2 全身 4 张（EEF+c031 双参考）、v3 半身特写 2 张（§B.1 脸块原文，脸 ≥30% 画高）、换 A 测试 4 张（7d / 9a / 1F76 / E3D2）——**14 张全 REJECT，0 张通过**。用户 2026-12-03 01:23、01:29、01:31 三次说“没有一个像的 / 不像 / 一个都不像”。
- 系统性失败（不是某一张的偶然）：
  1. F14 全身脸太小：全身照脸 <~10% 画高，无法验证 = REJECT，不是可接受。
  2. F8 痣错位：痣跑到额头中间、或变两颗；A 的痣只在右眉上方一颗。
  3. F1 脸型、F2 眼距眼形、F4 鼻、F5 唇：全部换成同一个通用漂亮脸，与 A 无关。
  4. 换 A 无效：c031 / 7d / 9a / 1F76 / E3D2 五个 A 出来的脸几乎一样，说明不是 A 选错了，是生成管线没有真正锁身份。
- 根因（按 SKILL.md A–E）：**D 模型先验 / C 跨模型混淆**，不是 B 措辞弱。同一脸块措辞重复两次无效，按 §B.0 必须停下，不得再重复刷。
- 修复规则（新增，死规则补充）：
  1. **先锁脸、再做全身**：任何新造型先做一张半身大头（脸 ≥30% 画高），F1–F8 全过、用户认像，才做全身；大头不过，绝不做全身。
  2. **单 A、单变量**：一次只用一张 A、只换一个变量；双参考（EEF+c031）已验证无效，不得再用。
  3. **换 A 测试必须做完**：一个造型换 A 测不完，不得说“换 A 就行”；本批 859E / DDE3 / EEF 特写仍待测，测完再下结论。
  4. **失败两次停刷**：同一失败、同一修复措辞出现两次，停下记根因 A 或 C，改取景/角度/管线，不得重复措辞。
  5. 本节数字只记已验证的：14 张全 REJECT 是已验证；“换个 A 就能像”未验证，不得写进模板。
- 待办：测完剩余 3 个 A（859E / DDE3 / EEF 特写）；若仍全不过，下一变量是换生成管线/适配器，不是再改提示词措辞。

## §16 · 自我判断条件值（2026-12-03 用户要求加）
No image is called a pass on feeling. Score it yourself first, with these fixed condition values, and write the score next to the image:

- **F14 size**: close-up face ≥30% of frame height = 1, 10–30% = 0 (cannot verify), full-body face <10% = 0 (cannot verify = reject, not a pass).
- **F1–F8, one point each, 0 or 1, no half points**: F1 face shape, F2 eye spacing/shape, F3 nose, F4 lips/mouth, F5 chin/jawline, F6 ears (where visible; not visible = N/A, excluded from the total), F7 mole/marks, F8 hairline/asymmetry/age/makeup. A trait that is "close" or "mostly right" = 0.
- **F7 mole, hard condition**: mole present AND above the right eyebrow AND single. Missing, duplicated, on the forehead centre, or on the left side = 0.
- **Pass threshold**: total = 8/8 (or 7/7 when F6 is N/A). 7/8 or below = REJECT. There is no "pass with one fail".
- **95% is a label for this 8/8, not a measured similarity**: do not write an ArcFace / cosine number, do not invent a percentage per image. Write only "F1–F8: x/8, pass/fail".
- **User is the final judge**: your 8/8 only means "submit to the user". If the user says "not like her", the score is overridden to REJECT, and the reason goes into the failure log (FB-18 style).
- **Record format per image**: `image name | A used | F14 % | F1–F8: 8/8 or list of failed items | self-judgment: PASS/REJECT | user: confirmed / not like her`.

## Delivery gate (2026-12-03, user-set)

- Only deliver an image after it meets the self-judgment condition values: F1–F8 8/8 (or 7/7 when F6 is N/A), F14 size met, F7 mole correct. Anything below that is NOT delivered — do not show it as a candidate, do not attach it, do not present it as "see if you like it".
- If an image is wrong, do not deliver it. Report only: what failed (which F items), and what variable changes next (pipeline / framing / A), then retry or stop — no image attached.
- A self-judged PASS is a submission for the user to judge, not a completed delivery. Delivery is complete only when the user confirms it looks like Aiyi.
- If a whole batch has 0 passing images, deliver 0 images and say so plainly.
