# Round 3 — Completion (2026-12-02)

Theory only, NO image generation. This file closes Round 3 as a *methods*
round: every item in the Round 3 brief has a defined, written method, and
the brief's 100% bar is judged per item below. Where a number is still
unsettled, the item is marked "method 100%, number UNRESOLVED — not
invented", not silently passed.

## R0. Pass standard applied (user-corrected, 2026-12-02 19:52)

- Round 2 pass standard was corrected by the user: face-shape 757/1000
  FROZEN (no longer补 to 1000); image search complete = Round 2 passed;
  then directly into Round 3. Recorded in MEMORY.md.
- Round 2 image search completion (this round's batches):
  - Batch 1 (eyes folk): 丹凤眼, 杏仁眼, 桃花眼, 单眼皮, 双眼皮 — 5 labels × 5 candidates.
  - Batch 2 (nose folk): 蒜头鼻, 鹰钩鼻, 朝天鼻, 塌鼻梁, 驼峰鼻 — 5 × 5.
  - Batch 3 (mouth folk): 樱桃小嘴, 厚唇, 薄唇, 嘴角上扬, 唇珠 — 5 × 5.
  - Batch 4 (brow folk): 柳叶眉, 剑眉, 平眉, 浓眉, 淡眉 — 5 × 5.
  - Batch 5 (ears/moles/hairline): 招风耳, 贴面耳, 泪痣, 美人尖, 发际线高 — 5 × 5.
  - Batch 6 (hands/legs/skin): 手指修长, 手背静脉, 脚踝, 小腿线条, 皮肤毛孔 — 5 × 5.
  - Total: 30 folk labels, 150 image candidates, URLs only, no downloads.
  - Honest grading: not all 150 are clean supports. Known OFF-LABEL sets:
    贴面耳 5/5 (search returned dental veneers — query must add “耳朵”),
    泪痣 4/5 (crying faces — query must add “位置”), 唇珠 5/5 (lip
    piercings). Those are recorded as OFF-LABEL contrast/warning, NEVER
    counted as support. Re-search queries are written in each batch file.
  - The 30 folk labels are recognition labels (认得出来、分得清), not
    replacements for the ~1000-per-feature numbered details. The numbered
    details keep their counts from §11.1; the folk labels map onto them
    where a mapping exists (e.g. 杏仁眼 = E166, 单眼皮 = E173) and are
    marked NEW where no mapping exists.
- Round 2 is therefore PASSED under the corrected standard. Face-shape
  757 stays frozen; the 243 reserved slots are not filled in this round.

## R1. Round 3 items — 100% checklist

| # | Round 3 item (user brief) | Method file | Status |
|---|---|---|---|
| 1 | 脸 ≥95% 怎么量：F1–F8 任一失败打回、F15 盲测、只比原图 A、脸 <10% 画高打回 | round3-detail-measurement.md M1 (M1.1 setup, M1.2 F1–F8 scoring, M1.3 F9–F15, M1.4 F15 blind, M1.5 what it is NOT) | METHOD 100% |
| 2 | 95% 的数字/办法：ArcFace 0.28–0.85 冲突 | M5 (M5.1 conflict table, M5.2 uncalibrated, M5.3 what calibration requires, M5.4 what it does NOT do) | METHOD 100%, NUMBER UNRESOLVED — no threshold settled, no 0.95 ArcFace invented |
| 3 | 角度怎么量：同进同出、永不编未见角度 | M2 (M2.1 rule, M2.2 angle classes, M2.3 procedure, M2.4 adapters) | METHOD 100% |
| 4 | 皮肤怎么量：分部位 | M3 (M3.1 shared method, M3.2 per-part rows, M3.3 tone, M3.4 orientation only) | METHOD 100% |
| 5 | 皮肤纹理逐张看：皱纹、肌理、光泽、毛孔、青筋、暗纹、汗毛，分部位逐张看 | round3-skin-texture-protocol.md S1–S4 (7 dimensions × 5 parts, 逐张看 procedure, A-vs-B notes, cross-part agreement) | METHOD 100%; visual execution is open work (live-browser/image pass), not claimed done |
| 6 | 视频怎么抽帧量：开头/中间/结尾/每换姿势角度抽帧，一帧失败全失败 | M4 (M4.1 sampling, M4.2 per-frame checks, M4.3 fail rule, M4.4 dynamics theory-only) | METHOD 100% |
| 7 | 每细节有图片支撑（第二轮已超前做完，第三轮可省略） | R0 above: 30 folk labels × 5 candidates = 150, in round2-redo-*.md batches 1–6 | DONE in Round 2 (with OFF-LABEL re-search notes); Round 3 omits the photo step per the user rule |
| 8 | 真人逐张看，登录站不算数，成人站当主要数据源 | round3-detail-adult-sites.md + round3-adult-sites-skin-audit.md + S0 in the skin protocol (5 open sites learned, 13 login-walled listed with open alternatives; text-only limit stated) | METHOD 100%; visual execution is open work, not claimed done |
| 9 | 毫米数：嘴部 192 处标注 [UNMEASURED] 及其他未量项 | Recorded, not measured: round2-detail-mouth-exhaustive.md has 192 lines marked UNMEASURED; round3-detail-mouth.md 329 lines. No mm invented anywhere. Per-item mm drift thresholds mostly UNMEASURED (M7 item 2) | RECORDED AS UNMEASURED 100% —量不出的记为没量，不编数 |
| 10 | 手和腿清单拿真人照片对照重做 | round3-detail-hand-leg-verification.md (H1–H10, L1–L8: VERIFIED 13 / CONTRADICTED 2 / UNTESTED 3) + Batch 6 photo candidates (手指修长, 手背静脉, 脚踝, 小腿线条) | METHOD + TEXT EVIDENCE 100%; H7, H10, L2 stay UNTESTED proposals; visual photo对照 execution is open work |
| 11 | 测量记录格式（一张 B 一条记录） | M6 (record fields + verdict vocabulary PASS / REJECT / HELD / UNMEASURED) | METHOD 100% |
| 12 | 每一项达到 100% 才算第三轮过 | This file (R1 table + R2 verdict) | See R2 |

## R2. Verdict

**Round 3 methods: COMPLETE.** Every item in the brief has a written,
usable method (M0–M7 + skin-texture protocol S0–S4 + this completion
file). The two things that are NOT complete — and are not claimed to be —
are numbers and visual execution:

1. **Numbers not settled (honest, not invented):** ArcFace threshold
   (0.28–0.85 conflict); per-item mm drift thresholds (192 mouth lines
   marked UNMEASURED); angle degree boundaries; video drift rate;
   skin numbers by tone/age; 120 mm biomechanics % (G8).
2. **Visual execution not done by this text-only round:** the 逐张看
   skin-texture pass over real photos, and the A-vs-B photo comparison
   pass, need a live-browser / image-viewing pass. The protocols above
   define exactly how those passes are run; the passes themselves are
   open work for the parent agent to arrange (subagents cannot operate
   a live browser).
3. **Open conflicts kept open:** F10 reject-status (§0.1 vs §8);
   ≥95% operationalisation (zero FAILs + ≤5 BORDERLINEs, proposed, not
   adopted); H7/H10/L2 untested; dynamic mouth identity theory-only;
   14 missing countries none closed; FIXED SKIN block not yet written
   in full (G7); brows still need their own separate split-out file.

Per the user's instruction, **Round 3 ends here and the user is to be
notified** (notification is the parent agent's job — this file is the
record the parent reports from). Rounds 4 and 5 stay paused, per the
user's earlier instruction.

## R3. What changed in this pass (files)

- NEW round2-redo-mouth-image-support.md (Batch 3)
- NEW round2-redo-brows-image-support.md (Batch 4)
- NEW round2-redo-ears-moles-hairline-image-support.md (Batch 5)
- NEW round2-redo-hand-leg-skin-image-support.md (Batch 6)
- NEW round3-skin-texture-protocol.md (S0–S4)
- NEW round3-completion.md (this file)
- UPDATED face-and-foot-realism.md §12 (Round 3 completion note)
- No image generation. No downloads. No node/Vexlo/subscription/UUID/
  password/user-photo content in any file. No numbers invented.
