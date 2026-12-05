# Learning queue — single place for open gaps (proposal, sync-110 item 109, 2026-12-02)

Hard rule: heel ≥ 120 mm, never below 12 cm, measured at size EU 37/38. This line governs every queue intake; a kind test or a favourite style below the floor is recorded as a reference only, never as the main model.

Rule: a gap is hunted only when it has a queue entry. No entry, no hunt — this is what stops the same gap (e.g. spool mm) being hunted three times.

## Stages (7-stage continuous evolution loop, proposal)
1. Intake — one item per day from this queue (daily cron ~09:38).
2. Research — 2-source rule; single-source items are flagged, never promoted.
3. Log — learning-log.md entry with date, item, source, what was learned, what changed, and a root-cause label A-E.
4. Promote / drop — a fix is promoted to the template after it works twice, dropped after it fails twice, with the reason recorded.
5. Kind-test queue — kind-test-matrix.md; a kind template is tested only with user authorisation.
6. Weekly merge — anatomy + templates updated only with two-source-verified details.
7. Final-image gate — no image is shown to the user until the full checklist (static + walking-pose) passes.

## Approved theory directions (user approved 2026-12-02, to be folded into the 5 rounds; deficiency lists themselves stay internal and are not shown to the user)
- T1 Shoemaking theory: how lasts are made and relate to the foot; how heel core, steel shank, sole and upper are bonded and carry load; why a 120 mm heel does not break; leather/patent/suede structure, coating thickness, cracking, care.
- T2 Foot and walking theory: podiatry/biomechanics of the foot in 120 mm (metatarsals, Achilles, calf loading over time); gait cycle (ball lands first, heel tip trailing); sizing (foot length/width/arch height to shoe size, why pointed toes need a half size up).
- T3 Colour and light theory: red sole Pantone 18-1663 TPX, three-coat application, how it shifts under light; patent highlight (large soft source vs hard light, no mirror/window reflection); skin, stockings and hem colours under different light, matching shoe to leg and outfit.
- T4 Photography and video theory: focal length, aperture, shutter for shooting a 120 mm heel without distortion; 120–240 fps slow motion and what happens in the 200–300 ms of heel-tip contact; why full-body-with-face and shoe close-up cannot share one frame.
- T5 Product-line theory: each brand's design language (Louboutin, Manolo, Jimmy Choo, Gianvito Rossi — last, toe, heel differences); each model's history (So Kate, Youpi, Very Privé, Lady Z, Pigalle — year, revisions, platform changes); authentication (sole stamp, insole print, half-size, origin — which count as evidence and which do not).

## Open items (status 2026-12-02)
| # | Gap | Status | Next step |
|---|-----|--------|-----------|
| Q1 | Spool heel width in mm | CLOSED — unfindable after 3 rounds; keep 60% waist proportion + photo-ratio method | None. Do not re-hunt without a new source type. |
| Q2 | Peep-opening width in mm | Unmeasured, do not invent | Measure off Lady Z / Youpi / Hot Chick Alta product photos. |
| Q3 | Red-stripe thickness in mm | Unmeasured, do not invent | Measure off product photos (side view, ~2-3 mm estimate only). |
| Q4 | Vamp depth in mm | Unmeasured, do not invent | Measure off product photos. |
| Q5 | Heel rake angle in degrees / centreline offset in mm | Not published, describe qualitatively only | None unless a last-design source appears. |
| Q6 | Patent reflection wording (soft highlight vs hard specular) | RESOLVED 2026-12-02 (silent-5 rounds 1, 3, 4): roughness 0.05-0.15 is the material; one large diffused source turns that mirror into a single clean highlight band | Keep reconciled rule; revisit only with a PBR source that addresses lighting setup directly. |
| Q7 | Youpi platform status | Unconfirmed | Check an official or authenticated Youpi listing. |
| Q8 | Kind templates 15/18 generated + reviewed 2026-12-02 evening (D'Orsay 5 passed; kitten/block/spool not generated) | PARTLY CLOSED — heel height in mm still unmeasured | Test remaining kinds only when authorised; heel mm still unmeasurable from photos. |
| Q9 | Lady Z / Lidia composite generation test | BLOCKED — needs user authorisation | One generation, hero + detail split. |
| Q10 | Three final-image failure fixes (face crop, back-foot peep, red heel back) | Tested against generation 2026-12-02 evening: all 未过 (A face cropped still occurs, B back-foot 1 toe still common, C red heel back 55/78) | Rework fix wording per shoe-detail-image-review.md §10. |
| Q11 | Live-browser checks: Zhihu, Douyin, Weibo, full Instagram/X threads, JD full reviews, HHPlace threads | PARTIALLY SOLVED 2026-12-02 (worldwide-alt-sites-batch, 203 sites): open alternatives found in 29 countries for most login-walled sources; Zhihu, Douyin, Weibo, full Instagram/X threads, JD full reviews still need live browser/in-app check | Open Jenny's Forum, Zhihu, Douyin, Weibo directly; do not re-run general search. Many batch sites were search-snippet only (browser.open 429) and need live re-check for price/stock. |
| Q12 | Round-47 combined framing setup | Untested | Test with Q10. |
| Q13 | Root-cause taxonomy A-E | PROMOTED 2026-12-02 (silent-5 round 4): predicted the right fix 3/3 on logged failures; dual labels recorded as dual | Apply to the next logged failures; keep only if it keeps predicting. |
| Q14 | "4-6 wears to learn" (walking in 120 mm) | PROMOTED 2026-12-02 (silent-5 round 4) as a range: 3-6 short wears, 4-6 at 120 mm | None. |
| Q15 | Sole-stamp ~3x groove ratio | Single-source (LegitGrails measured only) — groove-vs-hairline distinction corroborated, ratio not | Cross-check with a second photographed guide. |
| Q16 | Back-foot turn exact 30-45° | Project test value, not published; bounds (<30° hidden, >45° foreshortens) two-source verified | Keep bounds; do not cite the figure as published. |
| Q17 | Walking-checklist check 9 (front foot lands under the body, no overstride) | Proposal (silent-5 round 5) | Wording test in an authorised generation; promote only if it discriminates a good walk from a bad one. |
| Q18 | Stride "~25% shorter" figure CONTESTED | STRUCK 2026-12-03: "~25% shorter" struck — source never found, contradicted by BOTH studies. Stride direction at 120 mm now CONTESTED between two peer-reviewed studies: Tanigawa 2025 −13.46 cm vs Totorean et al. 2026 +6.2% at 12 cm (1.55 vs 1.46 m, self-selected speed, own shoes, N=75). Third data point 2026-12-04: Egwuonwu et al. 2012 (J Paramed Sci 3(3), N=80, 11 cm, tape+stopwatch over 10 m) stride 115.28→99.83 cm — on the shorter side, weaker method. Fourth data point 2026-12-05: Buddhadev et al. 2023 (Int Biomech 10(1):10–17, N=14, 10.8 cm, FIXED speed 1.3 m/s) stride 1.34 vs 1.34 m, no difference — but at fixed speed stride is constrained by speed/cadence, so it does not settle direction. Do not write any stride-length fact into a prompt; "~13 cm shorter" survives only as Tanigawa's figure, flagged. | None until a standardised-footwear study settles direction. |
| Q19 | Ball-first contact-order footage at exactly 120 mm | Unmeasured (load evidence exists, contact-order footage does not) | Find a high-heel motion-capture or slow-motion study showing which part contacts first at 120 mm. |
| Q20 | Terminal-stance 30-50% band in 120 mm gait | PARTLY ANSWERED 2026-12-03: total stance at 12 cm measured 61.7% of cycle (Totorean et al. 2026, N=75) vs 61.5% barefoot — essentially unchanged; swing 38.3%. Terminal-stance sub-phase split (30-50% band) still unmeasured — the band stays a normal-gait figure. | Find a high-heel gait study reporting sub-phase percentages at 3+ inches. |
| Q21 | Hovering vs kissing prompt wording | Proposal, untested (silent-5 round 5) | Test in an authorised generation; keep only if the checker can tell the two states apart. |
| Q22 | One-variable-at-a-time face rule | Proposal (silent-5 round 5) | Test in an authorised generation with the original photo re-fed. |
| Q23 | Kind-template inline guard notes | Merge task, no research needed (silent-5 round 5) | Coordinator adds one guard line per below-floor kind template. |
| Q24 | learning-queue.md floor line | Merge task — DONE 2026-12-02 (silent-5 merge): floor line added to this file's header | None. |
| Q25 | Worn-variant skin pressure marks | PROMOTED to two-source 2026-12-02 (worldwide batch V20): FashionForward — shallow red line where upper ends after ~30 min, 2nd toe farther through opening after walking — second source for red pressure marks as a visible detail | Keep as worn-variant detail; do not use as a fit measurement. |
| Q26 | Full-body lens note: 2.5-3 m needs ~50 mm, 85 mm needs ~5 m | Two-source verified, merge task (silent-5 round 5) | Add the lens line to the hero-shot template. |
| Q27 | Taste-tracking rule | Proposal (silent-5 round 5) | Merge the rule into the skill; first live test is the next user taste correction. |
| Q28 | Appraisal-image failures retest | BLOCKED — needs user authorisation | One authorised generation, hero + detail split, full master prompt with numeric core, static + walking checklists. |
| Q29 | Patent reflection conflict reconciliation | Proposal (silent-5 round 5): roughness as material property vs clean highlight as lighting outcome | Record the reconciliation at merge; revisit only with a PBR source that addresses lighting setup directly. |
| Q30 | Walking shutter-speed floor for the video template (1/250 s walking, reciprocal rule) | Two-source verified, merge task (silent-5 round 5) | Add to the video template. |
| Q31 | Worldwide alternative-sites batch (203 sites, 29 countries) | DONE 2026-12-02 — references/worldwide-alt-sites-batch.md, 17 researchers, site-by-site country-by-country, adult + non-adult | None. Do not re-hunt the same 203 sites without a new source type. |
| Q32 | Very Privé platform 17mm vs ~20mm vs 0.5"=12.7mm | CONFLICT — ARHC 17mm single-source, Avantelle/Poshmark CA ~20mm, Poshmark US 0.5" | Keep range 15-20mm; do not collapse to one number. |
| Q33 | Pleaser Sexy-42 platform 0.6cm vs 1.3cm | CONFLICT — Pleaser official 0.6cm (1/4"), French retailer 1.3cm | Keep both, flagged; do not cite one as settled. |
| Q34 | EU37/38 foot-length charts conflict by model | CONFLICT — Anjaliesa 24/24.5/25cm, Charles & Keith 23.7/24.3cm, Naked Wolfe 23.5/24.16cm, Wiaps 23.5/24.2cm, Zaful 23.66/24.32cm, Simmi 23.8/24.5cm, sexyboty 24.4/25.3cm, Mi Piaci 23.5/24.2cm | Use chart belonging to specific model; never merge charts. |
| Q35 | True pitch = nominal − platform | PROMOTED 2026-12-02 (worldwide batch V7): verified 3 sources — Avantelle, Anjaliesa, Le Bianco; Locondo 12.0−2.5=9.5cm and 12.0−2.0=10.0cm FAIL, hitomi-shock 12−2=10cm, sexyboty 12.1−2.5=9.6cm | Apply in every template/check: a platformed 120mm is not a true 120mm pitch. |
| Q36 | Ball-forward gait at 120mm vs heel-to-toe general advice | CONFLICT — Avantelle 120mm-specific says heel-to-toe fails at 120mm, lead ball of foot; FeminizationSecrets general beginner advice says heel-to-toe | Keep Avantelle for 120mm poses; general advice only below 120mm. |
| Q37 | Adult video sites as measurement sources | CLOSED 2026-12-02: FetLife login-walled, OnlyFans video/paid-only, PediStudio/Fantia/FANZA/DCInside/Instagram video/community-only — no mm, no fit text | Do not re-hunt adult video sites for measurements; only text-verified shoe/fit/wear counts. |
| Q38 | No-result countries: Israel, Iran, Morocco (local), Qatar (black), Portugal, Norway, Finland, Sweden, Hungary, Thailand, Singapore, Greece (retail), Croatia, Russia | NO-RESULT 2026-12-02 — no local retailer with 120mm figure found, only mirrors/generic | Re-check only with a new source type (local language retail, live browser). |
| Q39 | Face identity: ArcFace pass threshold for this woman/toolchain | UNRESOLVED 2026-12-02 (face-and-foot-realism.md §1.6) — sources conflict: 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85 | Calibrate on A↔A (ceiling) and A↔other-women (floor) with one named embedder + alignment; only then set a B-pass line. Do not quote any threshold as settled. |
| Q40 | Face identity: which adapter holds this face best (PuLID vs InstantID vs FaceID vs LoRA) | UNTESTED 2026-12-02 — literature only; distinctive faces sometimes only land on InstantID [SINGLE-SOURCE] | One authorised generation per adapter, same anchor A, same shot conditions, identity checklist + ArcFace; promote only after two passes. Also check whether the project's actual generator even exposes these controls — if prompt+reference-only, fallback is reference discipline + face-size + repair pass. |
| Q41 | Face identity: ReActor 128×128 inswapper ceiling at portfolio display size; ADetailer remedy for small faces in full-body shots | UNTESTED 2026-12-02 — literature only | Test repair pass on a full-body shot, record pre/post ArcFace; check whether the 128×128 softness is visible at display size. |
| Q42 | Foot realism: toes gripping / curling in a 120 mm pointed box at EU 37/38; EU 37/38 last specifics (toe-box width/depth, peep-opening size, which toe shows) | UNTESTED 2026-12-02 — no source quantified grip/curl; "big toe + possibly 2nd" is generic peep-toe guidance, not this last | Find a last-design / fitting source for this last, or a real-photo comparison; do not write a gripping claim or a peep mm into a prompt. |
| Q43 | Foot realism: no 120 mm biomechanics; sweat sheen on dorsal foot; skin-tone/age variation range for vein/hair/crease visibility | PARTLY FILLED 2026-12-03: first 12 cm spatiotemporal dataset (Totorean et al. 2026, N=75, Life 16(6):977) — stride/speed/cadence/stance/double-support/propulsion at 12 cm now measured. Still unmeasured: plantar pressure at exactly 120 mm (PolyU FE only to 4 in / ~10 cm, Speksnijder ~5.9 cm); joint-level kinematics; contact order (Q19 still open); dorsal-foot sweat sheen; variation range by tone/age. Do not quote a 120 mm pressure %. Pressure % conflict (Michigan 2-inch +75% vs flat vs 3-inch +75% vs barefoot) needs a primary source. | Find a 120 mm pressure study; a dorsal-foot sweat/sebum source; a variation range by tone/age. |
| Q45 | Face ≥95% core rule: no numeric harness yet (G4) — 95% judged by F1–F8 + F15, NOT by an ArcFace number | OPEN 2026-12-02 — §0 defines 95% by item check; ArcFace thresholds still conflict 0.28–0.85 (Q39) | Calibrate A↔A (ceiling) and A↔other-women (floor) with one named embedder + alignment; decide whether a numeric line can sit alongside the item check without replacing it. Do NOT invent a 0.95 cosine threshold. |
| Q46 | Whole-body skin numbers uncalibrated (G1) — thickness/pore/hair/vein ranges by tone/age | OPEN 2026-12-02 — §5.2/§6 figures are orientation ranges from Korean-adult samples + review summary [SINGLE-SOURCE] | Find a variation range by tone/age, or mark each figure "orientation only, do not write into a prompt as a precise mm". |
| Q47 | Hand checklist H1–H10 untested (G2) — reject line fail H1–H5 is a framework proposal | UNTESTED 2026-12-02 — §8 | One authorised generation with visible hands, scored against H1–H10; promote reject line only after two passes. |
| Q48 | Leg/torso checklist L1–L8 untested (G3) | UNTESTED 2026-12-02 — §8 | Score one full-body image against L1–L8 in an authorised generation. |
| Q49 | Video identity drift unmeasured (G5) — 95% rule applies to video, no frame data | OPEN 2026-12-02 — §0 | Define frame sampling (start/middle/end/angle change) and the fail rule for a single bad frame. |
| Q50 | Skin-tone sun-exposure gradient unquantified (G6) | OPEN 2026-12-02 — §5.2 rule 8 | Find a measured gradient or mark "judge by eye against A, do not write a number". |
| Q51 | FIXED SKIN block not yet written in full (G7) — fused prompt blocks still draft | DRAFT 2026-12-02 — §7 | Write the FIXED SKIN block in full (visible parts only), keep draft, promote only after two passes. Do NOT promote §3.2 blocks into prompt-templates.md yet. |
| Q52 | 120 mm biomechanics still missing (G8) — leg/calf rows rely on lower-heel direction | PARTLY FILLED 2026-12-03 (see Q43): first 12 cm spatiotemporal dataset (Totorean et al. 2026, N=75). Still missing: plantar pressure at exactly 120 mm, joint-level kinematics, contact order. | Find a 120 mm gait/pressure study; do not quote a 120 mm %. |
| Q44 | Fused face+foot: draft fused prompt blocks (§3.2) and merged checklist F1–F15 + T1–T15 + X1–X4 | UNTESTED 2026-12-02 — theory only, in references/face-and-foot-realism.md | One authorised generation, hero + detail split, full fused prompt; promote into prompt-templates.md only after two passes. Fail any FACE 1–8 or FOOT 1–5 = reject. |

## GitHub backup scope (user instruction, 2026-12-02)

Pack EVERYTHING, not only the final prompt. Include: all user instructions (verbatim where they change a rule, with date), all shortcomings and how each was updated, all polishing experience, all failures and corrections, all iteration logs, all prompts and their changes, and why each change was made. The point is that another AI reading the repo should get the full polishing process, not only the final answer, so it can reach the same standard in one step and avoid the same mistakes. Concretely the repo must contain: MEMORY.md preferences and corrections, SKILL.md, references/heel-anatomy.md, references/prompt-templates.md, references/learning-log.md (the full record), references/learning-queue.md (this file), references/kind-test-matrix.md, references/100-learning-sites.md, all round-batch-*.md and site-batch-*.md and sync-110-batch-*.md and silent5-batch-*.md files, references/iteration-plan.md, and the generated images with their check results — not a cleaned-up final-prompt-only snapshot.

## Done (closed in sync-110, 2026-12-02)
- Youpi name: verified (Fashionphile + ThredUp + TikTok).
- So Kate EU price: €745 patent / €695 leather (same Net-a-Porter page).
- Opyum price: $1,050 sale / $1,450 earlier full retail.
- "Tip replaceable 3-6 times": struck, not verified; correct is every 3-6 months.
- Very Prive platform: version-dependent 15/17/20 mm, never one figure.
- Chinese baseline ¥52.5 / 393+ sales: two-source verified; gap ~130x, not ~100x.
- Authentication: half-size is a format tell, Made-in-Italy is a spacing tell.
- ≥120 mm floor: synced into every target-shoe template and checklist.

## Done (closed in the silent 5 rounds, 2026-12-02)
- Patent reflection conflict: RESOLVED — roughness 0.05-0.15 is the material; one large diffused source turns that mirror into a single clean highlight band.
- Root-cause taxonomy A-E: PROMOTED — predicted the right fix 3/3 on logged failures.
- "4-6 wears to learn": PROMOTED as a range, 3-6 short wears, 4-6 at 120 mm.
- "Made in Italy" spacing tell: DEMOTED to contested/weak — never decide on spacing alone, and never use it for So Kate.
- Price gap: corrected ~130× → ~120× at ¥6.66/$1 on 2026-12-02; record rate and date with the figure.
- Stride "~25% shorter": CONTESTED by Tanigawa 2025 (~9.4%) — do not use; keep "~13 cm shorter".
- Half-size format tell (fraction 38½ vs decimal 38.5): PROMOTED, three guides. Plastic authenticity card = fake: PROMOTED, four guides + brand FAQ. No serial/date system: PROMOTED, three guides.
- Lady Z red heel-back: PROMOTED with corrected wording — red SOLE wraps up the heel counter, heel stem stays black.
- Dewu authentication process (~27 cameras / 30+ photos / two-blind-authenticator): two-source verified; certificates have no legal force.
- HHPlace threads: fetchable by text-fetch without login; Reddit and X downgraded to needs live browser/app.

## Round 2 follow-ups (2026-12-02)
- Q53 — Approach ~1000 checkable details per feature: eyes (325 now), nose (401), mouth (420) need another pass each.
- Q54 — Per-item mm drift thresholds: mostly UNMEASURED (192 in mouth alone); do not invent.
- Q55 — Visual live-browser pass over the model-photo pool (300+ URLs): text fetch cannot see photographs; needs an image-viewing agent.
- Q56 — 95% numeric harness (G4): calibrate A↔A ceiling / A↔other-women floor with one named embedder before quoting any threshold.
- Q57 — Video drift: frame sampling / fail rule for face identity across frames (G5); dynamic mouth identity (smile stages, speech visemes) theory-only.
- Q58 — FIXED SKIN block: write in full (G7).
- Q59 — 120mm biomechanics still unmeasured (G8); do not extrapolate from 3-inch data.
- Q60 Round 3 un-named face: fill 243 reserved slots against a real A (forehead UN-581-620, temple UN-661-700, Round 2 slots).
- Q61 Visual live-browser pass over real-person photos (adult sites §1 + model-photo pool): one-by-one comparison, face A1-A10, hands, feet, legs, torso — needs live browser, subagents cannot do it.
- Q62 F10 reject-status conflict: §0.1 vs §8 — resolve before use as pass/fail.
- Q63 Brows as a separate 1000-detail split-out file (ears file is ears only).
- Q64 Per-item mm drift thresholds: mostly UNMEASURED — calibrate on A↔A pairs, do not invent.
- Q65 95% numeric harness: calibrate A↔A ceiling / A↔other-women floor with one named embedder+alignment.
- Q66 Hand/leg UNTESTED items H7, H10, L2 + untested sub-clauses inside VERIFIED items.
- Q67 Missing countries: no verified 120mm black patent peep retail in any of the 14 — keep open, do not count snippet-only.
- Q68 FIXED SKIN block: write in full (G7). 120mm biomechanics: unmeasured (G8).
- Q69 Totorean 2026 single-source items needing a second source before promotion: cadence unchanged at 120 mm (117.4 vs 118.6 steps/min) — PROMOTED 2026-12-04 to TWO-SOURCE VERIFIED (Cronin 2014 review, J Electromyogr Kinesiol 24(2):258–63, "cadence is generally unchanged" across 6 studies; same direction Tanigawa 2025, Annoni 2014; conflicts flagged: Egwuonwu 2012 rise 99.2→109.2 steps/min at 11 cm, tape+stopwatch; Mahidol thesis fall at 3-inch); propulsion DIRECTION (demand rises with height) — PROMOTED 2026-12-05 to TWO-SOURCE VERIFIED (Totorean propulsion index 8.20→10.11 + Cronin 2014 review citing Stefanyshyn 2000, peak propulsive GRF rises with heel height), but the +23.3% NUMBER stays SINGLE-SOURCE (only Totorean measured the G-WALK index); mechanism CORRECTED 2026-12-05: ankle A2 push-off power/work FALL in high heels, hip H1 / knee K2 / hip flexor H3 compensate (Buddhadev et al. 2023, Int Biomech 10(1):10–17, N=14, 10.8 cm, force plates, fixed 1.3 m/s) — never write "ankle push-off stronger"; pelvic obliquity symmetry disrupted at 12 cm (93.66 vs 95.17) while tilt unaffected; gait symmetry falls with height (89.5 vs 92.9). Status: cadence PROMOTED; propulsion direction PROMOTED, number single-source; pelvic / symmetry still SINGLE-SOURCE 2026-12-05 — logged, not promoted. Next step: corroborate each remaining item with a second 120 mm study before writing into templates.
