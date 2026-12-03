## Hard rule — heel floor, user 2026-12-02

Heel ≥ 120 mm, never below 12 cm, measured at size EU 37/38, in every prompt template and every checklist. Below 12 cm is not a reference and not a main model. So Kate is 115 mm at EU 35-37 and 120 mm at EU 38+. Kind templates whose natural height is below the floor carry a guard note and are never the main model.

## Face first — identity block (2026-12-03 fix, outranks the shoe section)

Order is face first, shoe second. The face block below is round5-failure-prompt.md §B.1, quoted verbatim; copy it word for word, never shorten or paraphrase it:

FIXED IDENTITY — do not change in any shot. Preserve this exact person from Image 1 (the original reference photo A). Face ≥95% identical to A: same face shape, same eye spacing and eye shape, same nose, same lips and mouth, same chin and jawline, same ears where visible, same moles and marks on the correct side, same natural asymmetry, same hairline, same apparent age and makeup level. Never beautify, never slim, never symmetrise. Traits (verbatim every time): bare face, no makeup; long straight black hair; fair skin; large brown eyes; straight nose; thin lips; one small mole above the right eyebrow. Expression: neutral, mouth closed, relaxed brow — unless the scene block explicitly asks for a smile, in which case a genuine Duchenne smile only (eye-corner crinkles plus lifted cheeks), with all identity traits unchanged. No generic beauty words anywhere: never write beautiful, gorgeous, pretty, stunning, flawless, or perfect face. Never flip the image. Never use a generated image as the reference for the next generation; always return to A. Face must be fully in frame, not cropped at forehead or chin, and large enough to judge F1–F8; if the face is under ~10% of frame height, mark Cannot verify — that is a reject, not a pass. For full-body shots, run a face-detailer / regional re-check pass on the face before judging identity.

Best A ranking (2026-12-03, user-agreed, confirmed again 02:05 by direct A/B test vs 1F76): single model c031c626 only (in-car front face, cleanest, no stickers/watermark, natural light, most bare-face). 1F76 is a backup only, no longer the primary. Do not switch A per image. 66c63142 and 7b27063b are the same food clip, not a face reference.

A admission rule: a valid A must be a clean front face, no player UI, no watermark, no stickers, eyes open, face large enough to judge F1–F8. Excluded: video screenshots with player UI (EEF596EB is a Kuaishou screenshot, 00:44, 279 views, progress 32:26/40:04 — do not use it as A), cat-ear / pixel-sticker frames, half-face crops, closed eyes, overexposed frames.

Face-first workflow: any new look starts with one half-body close-up (face ≥30% of frame height). Only when F1–F8 all pass AND the user confirms it looks like A do you make a full-body shot. A close-up that fails is never fixed by doing a full body. Full-body framing fix (FB-21, 2026-12-03): full-body shots use a 3/4-body framing with the face ≥15% of frame height and the feet and heels still in frame; head-to-toe shots where the face is under ~10% of frame height are not attempted, not judged, and not delivered — that is a reject. ID-photo likeness does not rank A: every A looks alike at large face size, so A ranking must come from full-body application, not ID photos.

No-canvas rule (FB-19, proven 2026-12-03 01:38–01:39): NEVER pass a photo of a different person as a second / canvas image. A canvas that contains another person's face overrides A and the model copies the canvas face (root cause C, not B). The working method is: single A only + text-only scene description. Do not pass the original look's photo, do not pass a generated B. This one change turned 16 straight REJECTs into the first user-confirmed "looks like her" (c031 white-jacket reshoot).

No-shoe rule: when the shoes are not visible in the shot (long dress to the floor, etc.), the shoe block is N/A — do not force it in, do not check S1–S12, check only the face. When the shoes are visible, §0.2 is a dead rule as written.

Current generation standard (2026-12-02, user-set): heel 140 mm, shaft about 4 mm, still 15号 side-open D'Orsay, red sole. 120 mm is the floor, never the current standard. Peep toe: 1 or 2 toe tips per foot are both acceptable, 3 or more do not pass (user 2026-12-02, replaces the old fixed-2 rule everywhere in this skill).

## Learn the real shoe first

- Study a real product photo before you generate a new heel image.

- Search with `/opt/hatch/bin/image-search` for the exact shoe type the user wants, such as black patent peep toe stiletto heels with a red sole.

- Read the returned descriptions and keep the details that make the shoe real, such as material, toe shape, opening, platform, heel shape and sole colour.

- Compare the search results with the last generated image and write down every difference before you write a new prompt.

- Keep the anatomy notes in `references/heel-anatomy.md` and update that file when a new detail proves useful.

## Build the prompt

- Describe the face/identity first (face block above, verbatim), then the shoe as a real object, then the wearer.

- Name the toe as pointed and the opening as a small peep toe that shows only the tips of the toes.

- Name the heel as needle thin and straight, with a small black heel tip, and give its height in the prompt: 140 mm current standard (floor 120 mm, never below 12 cm), measured at size EU 37/38. Heel shaft about 4 mm, tip a separate small black rubber cap about 5 mm wide, heel directly under the heel cup, straight and unbent with a slight rearward rake, black patent on all four sides.

- Name the platform under the forefoot only when the shoe has one, and name its thickness in plain words. The target shoe has no platform (0 mm); the Very Prive platform is 15 to 20 mm depending on version and belongs to that separate template.

- Name the upper as glossy black patent leather with a deep curved vamp and visible stitching along the topline. Patent shows one single clean highlight band following the curve, no mirrored room or window, no blown hotspot.

- Name the sole as vivid red Pantone 18-1663 TPX as a thin red stripe along the bottom edge only, continuous heel to toe, never a large red block, never red on the heel stem or the upper.

- Name the lining as light tan matte leather that is visible at the opening, inside the peep and at the heel.

- Add the foot position in plain words, such as weight on the ball of the foot under the metatarsal heads, arch raised and heel lifted. Ground contact by pose: standing, both heel tips touching; walking, heel tip hovering or barely kissing, ball lands first.

- Keep the face, clothes and pose from the user request unchanged unless the user asks for a change.

## Check the result like a product photo

- Read the generated image with the read tool before you show it to the user.
- Face first, before shoes: check the face against the original A side by side, F1–F8, any fail = reject. Face <~10% of frame height = cannot verify = reject. New look: lock the face with a half-body close-up (face ≥30% of frame height) and get the user to confirm it looks like A before doing any full-body shot; a close-up that fails is not fixed by doing a full body.
- Changing the reference A alone does not fix a locked-out face: 2026-12-03, five different As (c031 / 7d / 9a / 1F76 / E3D2) produced the same generic face in 14 rejected images. If two different As fail the same way, stop rewording the face block and change the pipeline/adapter, not the prompt.

- Check in this order, stop at the first failure (round5 §B.0, fixed 2026-12-03): F14 face large enough → face F1–F8 → shoe S1–S12 → foot T1–T5 → hand/leg → fusion. Face before shoe — the old shoe-first order in this section was wrong and is replaced. Check the heel first within the shoe block and reject the image in your own notes when the heel looks thick, bent, merged with the leg or missing a tip.

- Check the toe next and reject the image in your own notes when the toe looks round, closed, square or melted into the shoe.

- Check the peep toe opening next and reject the image in your own notes when it shows too much of the foot, no toes at all or toes that look fused.

- Check the sole next and reject the image in your own notes when the red sole is missing, pale, only on part of the shoe, painted on the upper, or painted on the heel stem; the red is a thin stripe along the bottom edge only.

- Check the platform next and reject the image in your own notes when it is missing, uneven or floating above the ground. The target shoe has no platform; a platform on the target shoe is a fail, not a fix.

- Check the count of toes, the count of heels and the contact with the ground, and note any extra or missing part. Ground contact is judged by pose: standing, both heel tips touching; walking, heel tip hovering or barely kissing.

- Check the image against the walking-pose checklist in `references/prompt-templates.md` (8 checks) when the pose is a walk, not only the static checks.

- Tell the user only the checks that failed and what you will change, in one short sentence each.

## Keep learning and iterating

- Log every generation in `references/learning-log.md` with the date, the prompt used, the checks that passed and the checks that failed, and a root-cause label A to E: A framing/geometry conflict, B wording too weak or vague, C cross-model confusion, D model prior or default, E physically impossible in one frame. Same failure twice with the same fix wording means the cause is A or C, not B.

- Change one variable at a time after a failure — one variable category (A, framing, pipeline, shoe, scene), not one word — so you know which change fixed it. Changing the wording of the same block twice is not a new variable.

- When a fix works twice, move it into the prompt template in `references/prompt-templates.md` and into the anatomy notes.

- When a fix fails twice, drop it, write why it failed in the learning log, and change the variable category — pipeline/adapter, framing/angle, or reference A — not the wording. Same failure with two different As = pipeline failure (FB-18, 2026-12-03: five As gave the same generic face in 14 rejected images); stop rewording the face block.

- Relearn from real photos when the user says the result still looks wrong, and do not repeat the same prompt without a change.

- Keep the user preferences in memory, not in this skill, and read them before each generation.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Self-judgment — condition values (2026-12-03, user-requested)

No image is called a pass on feeling. Score it yourself first, with these fixed condition values, and write the score next to the image:

- **F14 size**: close-up face ≥30% of frame height = 1, below 30% = 0 (cannot verify). Full-body face <10% = 0 (cannot verify = reject, not a pass). A close-up in the 10–30% band is not a pass, it is a reframe-and-retake.
- **F1–F8, one point each, 0 or 1, no half points**: F1 face shape, F2 eye spacing/shape, F3 nose, F4 lips/mouth, F5 chin/jawline, F6 ears (where visible; not visible = N/A, excluded from the total), F7 mole/marks, F8 hairline/asymmetry/age/makeup. A trait that is "close" or "mostly right" = 0.
- **F7 mole, hard condition**: mole present AND above the right eyebrow AND single. Missing, duplicated, on the forehead centre, or on the left side = 0.
- **Pass threshold (replaced 2026-12-03 01:46)**: the 8/8 binary is retired — it was too lenient and let a below-95% face through. Use the 20-feature / 100-point system in `references/face-self-evaluation.md`: 5 points per feature, total 100, pass is >= 95, 90–94 is close but REJECT, below 90 is REJECT. Any critical feature (face shape, eye spacing, mole) scored 0–1 caps the total at 89 = automatic REJECT. Score all 20 features, enter the image in the statistics table, and deliver only at >= 95.
- **95% is a label for this 8/8, not a measured similarity**: do not write an ArcFace / cosine number, do not invent a percentage per image. Write only "F1–F8: x/8, pass/fail".
- **User is the final judge**: your 8/8 only means "submit to the user". If the user says "not like her", the score is overridden to REJECT, and the reason goes into the failure log (FB-18 style).
- **Record format per image**: `image name | A used | F14 % | 20-feature total /100 + lowest 3 features | self-judgment: PASS (>=95) / REJECT | user: confirmed / not like her`. Enter every scored image in `references/face-self-evaluation.md` statistics table.

## Delivery gate (2026-12-03, user-set)

- Only deliver an image after it meets the self-judgment condition values: 20-feature total >= 95, F14 size met, mole correct. Anything below 95 is NOT delivered — do not show it as a candidate, do not attach it, do not present it as "see if you like it". The 1F76 full-body (82/100) was delivered under the old 8/8 rule and retracted 2026-12-03 01:46 on the user's re-evaluation.
- If an image is wrong, do not deliver it. Report only: what failed (which F items), and what variable changes next (pipeline / framing / A), then retry or stop — no image attached.
- A self-judged PASS is a submission for the user to judge, not a completed delivery. Delivery is complete only when the user confirms it looks like Aiyi.
- If a whole batch has 0 passing images, deliver 0 images and say so plainly.

## Model learning — what the model itself must remember (2026-12-03, FB-20)

Learning so much theory does not prevent this error, because the error was in the model's own judgment, not in the prompt. These are model-level lessons, not prompt wording:

- **My own scores run 15–18 points high.** When I score a face 100, the user scores it below 95. Treat my first score as inflated: a face must look identical at a glance, not "close on most items", before I call it >= 95.
- **A small face cannot be scored as a pass.** A full-body face is too small to judge 20 features. Never pass a full-body image on its own face score — the face must first pass >= 95 in a half-body close-up (>= 30% of frame), and the full body only inherits that close-up's score.
- **"Close" is 0, not 1.** In the old 8/8 system, "close" was counted as a pass. In the 20-feature system, a feature that is "close but visibly off" is 3/5, not 5/5, and a 3 on face shape, eye spacing or mole is a fail.
- **The user is the calibration.** Every time the user says "not like her", record the gap between my score and theirs in the statistics table. If the gap happens twice with the same cause, the scoring method itself is wrong — change the method, not the image.
- **Do not deliver on my own confidence.** Delivery requires total >= 95 AND a close-up pass AND the user's confirmation. My confidence alone is never a delivery condition.
