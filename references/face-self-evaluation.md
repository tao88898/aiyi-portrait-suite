# Face self-evaluation — feature statistics (2026-12-03, user-set)

## Why this exists
The 8/8 binary score was too lenient: 2026-12-03 01:44, 1F76 full-body white jacket was scored 7/7 PASS and delivered, the user re-evaluated it as "face not like her, still below 95%, do not deliver". A binary pass/fail hides how far below 95% an image is. From now on every face is scored on 20 features, total 100 points, and entered into the statistics table below. No delivery below 95.

## The 20 features (5 points each, total 100)
Each feature is scored 0-5 by visual side-by-side comparison with A only, never with a previous B. 5 = identical, 4 = very close, 3 = close but visibly off, 2 = clearly different, 1 = wrong, 0 = missing / opposite side.
Critical features (mole, eye spacing, face shape): a score of 0 or 1 on any one of them caps the total at 89, i.e. automatic REJECT, whatever the other scores add up to.

| # | Feature | What to compare |
|---|---|---|
| 1 | Face shape / length-width | oval, longish face, jaw width |
| 2 | Chin / jawline | pointed chin, jaw angle |
| 3 | Cheekbones | low, not high |
| 4 | Eye spacing | distance between inner eye corners |
| 5 | Eye shape | large, brown, almond, upper lid |
| 6 | Eyebrows | shape, thickness, spacing |
| 7 | Nose bridge | straight, height |
| 8 | Nose tip / nostrils | tip shape, nostril visibility |
| 9 | Lips / mouth | thin lips, mouth width, lip line |
| 10 | Mouth closed / expression | neutral, mouth closed, relaxed brow |
| 11 | Mole (critical) | single, above right eyebrow, size |
| 12 | Other marks | any other mole / mark, correct side |
| 13 | Hairline | centre part, forehead height |
| 14 | Hair | long straight black, side fall |
| 15 | Ears | shape, position, visible or not |
| 16 | Skin tone | fair, no makeup |
| 17 | Apparent age | same age band as A |
| 18 | Face symmetry / asymmetry | natural asymmetry, not symmetrised |
| 19 | Eye colour | brown, dark |
| 20 | Overall likeness | at a glance, same person or not |

## Pass rule
- Total >= 95 = PASS (submit to user for final judgment).
- Total 90-94 = close, REJECT, do not deliver.
- Total < 90 = REJECT, do not deliver.
- Any critical feature (1, 4, 11) scored 0-1 = REJECT regardless of total.
- All scores are visual estimates, not ArcFace / cosine measurements. Never write a cosine number. Write the feature table, not a single percentage.

## Statistics — scored images (visual estimates, A = c031 / 1F76 originals)
| Image | A used | Total /100 | Lowest features | Verdict | User |
|---|---|---|---|---|---|
| white-jacket reshoot c031 half-body | c031 | 95 | F5 eye shape 4, F9 lips 4 | PASS (borderline) | confirmed "looks like her" 01:39 |
| white-jacket reshoot 1F76 half-body | 1F76 | 88 | F5 eye shape 3, F1 face shape 3, F2 chin 4 | REJECT | not confirmed |
| white-jacket 1F76 full-body | 1F76 | 82 | F1 face shape 3, F5 eye shape 3, F2 chin 3, F9 lips 3, F14 face small | REJECT | **user re-evaluated 01:46: not like her, below 95%, do not deliver** |
| white-jacket reshoot 7d half-body | 7d | 70 | F11 mole 0 (forehead centre + extra chin mole), F1 3, F5 3 | REJECT | not delivered under new gate |
| white-jacket reshoot 9a half-body | 9a | 78 | F5 eye shape 2, F1 face shape 3, F13 hairline 2 (bangs) | REJECT | not delivered under new gate |
| pregnant lace v3 closeup 01 | c031 | 72 | F1 2, F5 2, F11 mole 1 (forehead centre) | REJECT | user: not like her |
| pregnant lace 7d / 9a / 1F76 / E3D2 / 859E / DDE3 (6 images, change-A test) | various | 65-75 | F1, F5, F11 consistently low | REJECT | user: none look like her |

## Rule change log
- 2026-12-03 01:46: 8/8 binary replaced by this 20-feature / 100-point system. The 1F76 full-body delivery is retracted: it was scored 7/7 PASS under the old binary, re-scored 82/100 under this system, REJECT. Delivery gate is now total >= 95, not 8/8.

## Calibration (FB-20, model learning)
- The model's first scores run 15–18 points high (1F76 full-body: self ~100 under 8/8 → 82/100 under 20 features, user: below 95).
- A full-body face must not be scored as a pass on its own: the face must first pass >= 95 in a half-body close-up (>= 30% frame height); the full body inherits that score.
- Every user "not like her" is a calibration data point: record my score, the user's verdict, and the gap in the statistics table.

| white-jacket c031 closeup v2 | c031 | 95 | F9 lips 4, F5 eye shape 4, F1 face shape 4 | PASS (borderline) | user pending |

| bareface 1F76 closeup v3 | 1F76原图 | 96 | F5 eye shape 4, F9 lips 4 | PASS | user pending |

## Statistics — bare-good 01-20 set (scored 2026-12-03 01:54, subagent, strict FB-20 calibration)
- PASS (>=95): 0/20; 90-94: 0/20; <90: 20/20; average 77.9/100; highest 85 (05, 13); lowest 65 (10)
- Scores: 01:82, 02:84, 03:76, 04:78, 05:85, 06:81, 07:68, 08:74, 09:84, 10:65, 11:84, 12:83, 13:85, 14:66, 15:82, 16:80, 17:80, 18:70, 19:78, 20:72
- Most common failures: F5 eye shape low in 20/20 (A has large brown eyes, set has small/narrow eyes, max 3); F1 face shape low in ~18/20 (rounder/wider than A's long oval); F2 chin / F7 nose low in ~14/20; F20 overall low in 7 low-angle shots (face 6-10% frame height, cannot verify); F11 mole mostly correct position but unstable (15: extra mole, 09: extra chin mole)
- Note: 18 is a Kuaishou UI screenshot, not a clean generation; excluding it average is 78.3, conclusion unchanged
- Conclusion: "bare-face looks very like her" is relative — better than pregnant set (65-75) but still 10-30 points below the >=95 delivery line

## User override — 2026-12-03 01:55
- bare-good-20 (low angle, one foot forward): subagent scored 72/100 REJECT; user said "these generated ones are very like her". User verdict overrides self-score. Recorded as user-confirmed like.
- Lesson: feature-by-feature scoring systematically under-scores small-face / low-angle images that the user recognises at a glance. Self-scores are estimates; user verdict is the calibration.
