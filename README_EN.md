# AI Portrait Combo Skill Library

> A learning library for AI. Read it once, and an AI can immediately work at this version's learning level, generating, checking, and fixing images to the same standard.
>
> The Chinese version is [README.md](README.md). The Chinese and English versions cover the same content, each written as a standalone document, never mixed.

---

## What This Is

This is not a single high-heel skill. It is four things: one combo plus three independent skills. Each one works on its own, and together they form complete portrait generation.

| # | Name | What it is | What it does on its own | Entry point |
| --- | --- | --- | --- | --- |
| 1 | **Full Portrait** (the combo) | Face + shoes + skin, three in one | The same face, the same shoes, the same skin, head to toe in a single image; the three skills evolve independently and never override each other when combined: face >= 95% and the shoe block are two parallel hard rules, and failing either one means reject | `SKILL.md` |
| 2 | **FaceLock** (face and features) | Identity lock, features do not drift | Given one reference face, the face in generated images or video stays >= 95% identical; works for images and for video | `references/face-and-foot-realism.md` §0, `references/face-self-evaluation.md` |
| 3 | **TrueSkin** (full-body skin) | Full-body skin like a real person | Texture, light, skin tone, finish; skin folds and redness on the dorsum, ankle, and arch under load are all sourced | `references/face-and-foot-realism.md` §2, `references/round3-skin-texture-protocol.md`, `references/round2-detail-skin-body.md`, `references/round3-detail-skin-body.md` |
| 4 | **TrueStiletto** (shoes) | Realistic stiletto heel models | Black patent leather, pointed toe, peep toe, needle-thin straight heel, red sole; 18 shoe-type templates, heel >= 120 mm | `references/heel-anatomy.md`, `references/prompt-templates.md` |

The skin skill is real, not an empty label: Branch 2 of the face-and-foot realism file is foot and skin realism, with 1,702 lines of round-2 full-body skin detail, 2,242 lines in round 3, 2,780 lines of unnamed skin detail, and a standalone skin-texture review protocol. So there are four sets in total: one combo, three single skills.

---

## Hard Rule

> **Heel >= 120 mm, never below 12 cm, measured at EU 37/38.**
>
> Styles below 12 cm are not references and not main models. Every template and every checklist follows this rule.

Target shoe: black glossy patent leather, pointed toe, peep toe (1 or 2 toe tips per foot, decided case by case, never fixed; 3 or more fails), needle-thin straight heel, vivid red sole (Pantone 18-1663 TPX), no platform (0 mm).

---

## Quick Start

Read in this order, do not skip:

1. [`AI-ENTRY.md`](AI-ENTRY.md) — 10-line entry: reading order, master prompt, acceptance checklist, failure library
2. [`SKILL.md`](SKILL.md) — skill rules: face first, shoe block, check order, delivery gate
3. [`MASTER-PROMPT.txt`](MASTER-PROMPT.txt) — final master prompt, copy-paste ready
4. [`NUMBERS.md`](NUMBERS.md) — numbers and rules table
5. [`FAILURES.md`](FAILURES.md) — failure library FB-01–FB-21; read before generating, do not repeat recorded mistakes
6. [`references/face-and-foot-realism.md`](references/face-and-foot-realism.md) — face lock and skin realism, §0 face >= 95%, §0.2 shoe block
7. [`references/heel-anatomy.md`](references/heel-anatomy.md) — shoe anatomy, 18 shoe types, foot and arch, materials, camera angles
8. [`references/prompt-templates.md`](references/prompt-templates.md) — master prompt, base descriptions, type templates, camera angles, acceptance checklist
9. [`references/learning-log.md`](references/learning-log.md) — full learning log: the whole process, including failures and fixes
10. [`INDEX.md`](INDEX.md) — full file index

---

## Learning Process

- **50 learning rounds**: real-shoe anatomy, models, materials, feet and gait, color and light, photography and video
- **100 websites surveyed**: brand sites, department stores, second-hand, forums, social, video, Chinese shopping, references
- **110 gap items synced**: learned one by one and merged into templates, conflicts kept visible, never hidden
- **5 silent update rounds**: shoemaking theory, leather, foot biomechanics, color and light, photography and video, product lines
- **5 face-and-skin rounds**: round 2 passed, round 3 measurement methods complete, rounds 4–5 theory complete
- **Generation verification**: 94 images actually generated and reviewed one by one, 5 passed, 89 failed, see [`references/shoe-detail-image-review.md`](references/shoe-detail-image-review.md)

---

## FaceLock

- **Face >= 95%**: given photo A, the face in output B, image or video, must not drift; it must stay at least 95% identical to the original face. Compare only against original A side by side, never against a previous B; any F1–F8 failure means reject; a face under ~10% of frame height means cannot verify, which is a reject; F15 blind test decides. The 95% comes from F1–F8 item checks plus the F15 blind test, not an ArcFace number — the ArcFace threshold is unsettled (0.28–0.85 conflict), never invent a 0.95 cosine threshold.
- **Self-evaluation**: 20 facial features / 100 points, delivery only at >= 95 points; any key item (face shape, eye distance, mole) scored 0–1 caps the total at 89, an automatic fail.
- **Framing**: lock the face first (half-body close-up, face >= 30% of frame height), then do full body; full body uses 3/4-body framing with the face >= 15% of frame height; full-body shots with the face under 10% of frame height are not attempted, not judged, not delivered (FB-21).
- **Model Aiyi**: bare face, long straight black hair, fair skin, big brown eyes, straight nose, thin lips, one small mole above the right eyebrow; oval face, slightly long, pointed chin, low cheekbones.
- **Face-model comparison (2026-12-03, ranked by the user by similarity)**: 12 candidates each made one front ID photo, then a full-body application; the ID photos all looked alike, only the full-body shots separated them. Ranking: No. 6 E3D2 first, No. 1 c031 second, No. 4 7c94a461 third, No. 8 DDE3 third-from-last, No. 7 859E second-from-last, No. 2 9a7727d7 last; No. 3 7d42550f, No. 5 1F76, No. 9 3fad9981, No. 10 443d78a0 discarded and excluded from future evaluation. The restore point is No. 1 c031: when the user says "还原" (restore), return to c031.
- This repo contains no images and no original user photos. Aiyi's face is described in text only, never uploaded.

---

## TrueSkin

- Full-body skin like a real person: texture, pores, sheen, skin tone, finish; dorsum bones, veins, and tendons, and skin folds, redness, blisters, and calluses at the ankle, arch, and metatarsal heads under load, all grounded in anatomy.
- Skin-texture review protocol: see [`references/round3-skin-texture-protocol.md`](references/round3-skin-texture-protocol.md); full-body skin detail is 1,702 lines in round 2 and 2,242 lines in round 3, plus 2,780 lines of unnamed skin detail.
- Skin never overrides the two hard rules: face >= 95% and the fixed shoe block; failing either one means reject.

## TrueStiletto

- No. 15 side-open D'Orsay, the main model: **5 images, all passed**.
- 18 shoe-type templates: **15/18 generated and reviewed** (kitten heel has no compliant 120 mm form, chunky heels excluded by the user, spindle heel not generated; of the 18-style display batch, 16 generated, 0/16 fully passed). Only D'Orsay has fully passing images.
- Black glossy patent leather: **94/94 with no hard defect**.
- Heel spec is a user requirement, written in the prompt: 140 mm heel, about 4 mm shaft (previously 120 mm). **Millimeters are unverified**: a photo cannot measure millimeters, so all 94 images record "unmeasurable", never invented, never judged by eye.
- Poses come only from the pose library: `anhao/ai-pose-gallery-zh` (1,439 poses); the action must match the library's original pose exactly, no changes, no improvisation, no mixing; a mismatched action means reject and redo.

---

## Failure Labels

Full causes and fixes in [`FAILURES.md`](FAILURES.md).

| Label | Failure | One-line fix | Status |
| --- | --- | --- | --- |
| **A** | Face cropped out of frame | Split the full-body hero shot and the shoe close-up into two images; do not ask for both a close-up and a full face in one shot | Verified with images: not fixed |
| **B** | Back-foot peep toe shows only 1 toe tip | Turn the back foot 30–45° toward the camera; change the angle, do not widen the opening | Verified with images: not fixed |
| **C** | Rear edge of the heel turns red | Heel black on all four sides, red only on the sole; write "do not paint the heel rear edge red" and explicitly exclude Lady Z | Verified with images: not fixed, the top systematic problem, 64/94 images |
| **D** | Peep toe narrows into a slit | Change only one element at a time; when narrowing a pointed toe, do not narrow the peep toe at the same time | Front foot fixed, back foot still B |
| **E** | Platform thins out and loses shape | A platformed style must read "thick at the front, thin at the back, full-length ground contact"; the target shoe has no platform, adding one is a failure | Recorded |
| **FB-19** | Original photo used as canvas swaps the face | Pass single A + text scene only, never the original photo as canvas | Verified effective |
| **FB-20** | Self-evaluation too lenient | Scrap the 8/8 binary, use the 20-item / 100-point scale, delivery only at >= 95 points | Fixed |
| **FB-21** | ID photos all look alike, full-body does not | A face too small in frame loses identity; full body now uses 3/4-body framing, face >= 15% of frame height; full-body shots with the face under 10% are not attempted, judged, or delivered | Verified: No. 6 E3D2, P004, 3/4 framing, user said "像" (looks like her) |

---

## Key Numbers

Full table in [`NUMBERS.md`](NUMBERS.md). The most-used items:

| Item | Value |
| --- | --- |
| Heel (target shoe) | >= 120 mm, EU 37/38, never below 12 cm |
| Platform (target shoe) | 0 mm |
| Heel shaft diameter | About 5 mm (single-source lineage) |
| Heel tip | Separate small black rubber cap, about 5 mm wide, ground-contact diameter < 1 cm |
| Pointed-toe extension | 15–20 mm beyond the toes |
| Peep toe | 1 or 2 toe tips per foot (decided case by case, never fixed; 3 or more fails) |
| Red sole | Pantone 18-1663 TPX, glossy Italian red lacquer, 3 coats; only a thin red line visible from the side |
| Back-foot turn angle | 30–45° toward the camera (project test value) |
| Face self-evaluation | 20 items / 100 points, delivery only at >= 95 points |
| Failure library | 21 items (FB-01–FB-21) |

---

## Sync Rules

- Log the round in the learning log → anatomy and prompt templates only take content verified from two or more sources → when a number changes, sync `NUMBERS.md` → when the prompt changes, sync `MASTER-PROMPT.txt` → new failures go into `FAILURES.md` → added or renamed files update `INDEX.md` and `VERSION.md`.
- Learning content only: no uploaded images, no original user photos, no node, subscription, UUID, password, or email content.
- Local total file count must equal remote: compare git blob SHA + size per path.

---

## Version

Current version in [`VERSION.md`](VERSION.md). Total files: 95 (94 + the new English version `README_EN.md` in this update).
