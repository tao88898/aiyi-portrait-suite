# VERSION.md

- Current version: 2026-12-02 snapshot (evening update)
- Date: 2026-12-02
- Snapshot scope: 50 learning rounds (rounds 1-50), 100-site sweep, 110-item sync, 5 silent update rounds, plus the appraisal image feedback of 2026-12-02; worldwide alt-sites sweep (203 entries); Round 2 face/skin detail (1000-per-feature build) and Round 3 measurement methods; Round 2 redo batches 1-6 (image support, 30 folk labels × 5 candidates); Round 3 completion + skin-texture protocol; Rounds 4-5 theory complete (round4-*.md, round5-*.md, closing check C1-C9: 2 decided, 7 undecided); shoe-detail image review (94 images, 5 passed, 89 failed, incl. G group Round 4/5 verification batch 4 images, 0/4 passed; H group bare-good 09-20, 12 images, 0/12 passed; bare-good 20-image series complete, user approved 2026-12-02 21:02); user style preferences of 2026-12-02 (style 15 D'Orsay is the standard, chunky heels excluded, styles 9-11 wedge/cone/spindle discarded).
- Original skill files: 69, unchanged in this package except for safety redactions made before this snapshot (snapshot IDs and one cited chat-room address replaced; no content was rewritten).
- New skill files in this snapshot: 13 (round2-redo batches 2-6: nose, mouth, brows, ears/moles/hairline, hand/leg/skin; round3-completion.md; round3-skin-texture-protocol.md; round4-expression-pose.md; round4-light-video.md; round4-unity-shoe.md; round5-failure-prompt.md; round5-calibration-extreme.md; round5-closing-check.md) + 1 shoe-detail-image-review.md.
- AI-readability files added in this snapshot: 7 (AI-ENTRY.md, INDEX.md, NUMBERS.md, MASTER-PROMPT.txt, FAILURES.md, VERSION.md, SYNC.md).
- Total files in this package: 94.
- Hard rule in this version: heel >= 120 mm, never below 12 cm, measured at size EU 37/38, in every target-shoe template and checklist.
- How to tell if this is latest: compare this file's date and version line with the newest commit on the repo. If a newer VERSION.md exists, use that one; this snapshot is superseded. If the date here is the newest date in the repo, this is the latest snapshot.
- What changed vs the 80-file version (user correction 2026-12-02: 产出了图 = 验证过了，不再写 0 验证): kind templates 15/18 generated + reviewed (D'Orsay 5 images passed; 18-style display batch 0/16 fully passed); Aiyi face generated + reviewed (59 images with a face verdict: 50 像 / 5 漂移 / 4 看不清或非爱意); failures A/B/C fixes tested against generation and all 未过 (A face cropped still occurs, B back-foot 1 toe still common, C heel rear-edge red in 55/78); Round 2 passed per the corrected standard (face-shape 757 frozen, image search complete = passed); Round 3 measurement methods complete.
- What changed in this verified-list update (2026-12-02 evening, same 94 files, no new files): explicit 已验证清单 added to README.md, VERSION.md, kind-test-matrix.md, learning-log.md and face-and-foot-realism.md (§14); peep-toe rule decided by the user (not fixed, 1 or 2 toes, 3+ fails) and updated in MASTER-PROMPT.txt, NUMBERS.md, README.md and shoe-detail-image-review.md; stale 78-image / 59-face figures in learning-log and face-and-foot-realism §13 annotated as superseded by the 82-image / 63-face totals.
- What changed in this homepage update (2026-12-02 evening, same 94 files, no new files): Rounds 4-5 marked theory-complete in README (was “在做”); Round 4/5 verification batch added — 4 images reviewed as G group in shoe-detail-image-review.md (0/4 passed: 2 carry source-video player UI and do not count as clean generations, 1 heel rear-edge red + front-foot 3 toes, 1 raised-foot shoe half-off); totals updated 78 → 82 reviewed, 5 passed, 77 failed; face verdicts updated 59 → 63 (54 像 / 5 漂移 / 4 看不清或非爱意); heel rear-edge red updated 55/78 → 56/82.
- What changed in this H-group update (2026-12-02 evening, same 94 files, no new files): bare-good 09-20 reviewed as H group in shoe-detail-image-review.md (0/12 passed: heel rear-edge red 8, peep-toe 3+ toes 8, thick platform 3, face unclear 2, 1 Kuaishou player UI, shoe half-off / bare foot 2, red bleed 1); totals updated 82 → 94 reviewed, 5 passed, 89 failed; face verdicts updated 63 → 75 (64 像 / 5 漂移 / 6 看不清); heel rear-edge red updated 56/82 → 64/94; bare-good 20-image series complete, user said 可以 2026-12-02 21:02 (accepted delivery; review pass for bare-good 01-20 is still 0 by the visual checklist). No images uploaded — review is text only (filenames, standard, pass/fail, reason).
- What is still untested in this version: heel height in mm (120 mm / 140 mm) and heel thinness in mm (4 mm) — a photo cannot measure mm, so these numbers are 未能量 for all 94 reviewed images; video continuity (no video generated); peep-toe count standard decided by the user 2026-12-02 20:41: not fixed — 1 or 2 toe tips per foot, per the actual pose, 3+ is a fail (MASTER-PROMPT.txt and NUMBERS.md updated); spool heel width in mm is closed as unfindable; peep-opening width, red-stripe thickness and vamp depth in mm are unmeasured; Round 3 measurement methods are defined but the 95% numeric harness is unsettled (ArcFace threshold conflict kept open).

## 已验证清单（2026-12-02 晚）——产出了图 = 验证过了

- 高跟鞋：15 号侧空 D'Orsay 主款 5 张全过；18 种鞋模板 15/18 已生成并复盘（只有 D'Orsay 有全过的图）；
  黑色亮面漆皮 78/78 全组无硬伤；脚指甲色按批要求全符合。
- 脸：爱意素颜与化过妆两版均已生成并复盘，有脸判定的 75 张中脸像 64、脸漂移 5、看不清 6；
  脸 ≥95% 判定方法（只比原图 A、F1–F8、F15 盲测）已验证可用。
- 鱼嘴露趾：用户已定不写死，1 个或 2 个趾尖都可，3 个及以上不通过。
- 验证批总账：累计复盘 94 张，过 5 张、未过 89 张；跟后缘发红 64/94；失败 A、B、C 改法均已拿图验证为未过；
  G 组第四轮/第五轮验证批 4 张 0/4（2 张带源视频播放器 UI）；H 组素颜好评收尾 12 张 0/12；素颜好评系列 20 张已做完，用户 2026-12-02 21:02 说“可以”。
- 第四轮、第五轮理论已完成（方法层面 100%）；收官核对 C1–C9 已定 2 项、未定 7 项。
- 仍未验证（不冒充）：跟高 120/140 mm、跟细 4 mm 的毫米数（照片无法量出，94 张一律未能量）；
  视频连续未实测（未生成视频）；视觉执行（皮肤纹理逐张看、A-vs-B 对比、真人盲测、视频抽帧实操）仍是待办。
- 详见 README.md“已验证 · Verified”一节和 references/shoe-detail-image-review.md；同名已验证清单亦写入
  references/kind-test-matrix.md、references/learning-log.md、references/face-and-foot-realism.md（§14）。
