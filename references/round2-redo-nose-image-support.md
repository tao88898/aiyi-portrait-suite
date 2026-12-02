# ROUND 2 REDO — Batch 2: folk nose-shape labels with image support (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only, viewed via
  search results (user rule: 只看、不下载，看完就记，不留图).
- Method (user instruction, 2026-12-02 18:36–18:38 Asia/Shanghai): do NOT go and log into
  login-walled sites — drop them, ignore them, reuse the sites that opened in the shoe
  rounds. For each detail, search the search engine for that detail, one detail at a
  time; one search shows many photos, so five supporting photos per detail can be filled
  in one pass. Purpose of the five photos is NOT proof — it is recognition: knowing only
  the name (文字 A) you do not know what it looks like; with five photos you can analyse
  whether a photo is 文字 A or 文字 B, tell them apart, and know what to generate when a
  prompt names 文字 A.
- Consequence the user stated: filling five photos per detail in Round 2 pre-completes
  Round 3's photo step, so Round 3 can skip photos and only do measurement methods +
  skin texture, one photo at a time. This batch follows that: five candidates per detail.
- Scope of this batch: FIVE folk nose-shape labels only — 蒜头鼻, 鹰钩鼻, 朝天鼻,
  塌鼻梁, 驼峰鼻. These are folk labels, not clinical terms. The existing nose file
  (round2-detail-nose-exhaustive.md) has N-§1–N-§15 by anatomy (bridge, tip, nostrils,
  columella, ratios) but NO entry mapping these Chinese folk labels to geometry. That
  is the gap this batch fills, same as Batch 1 did for eye folk labels.
- Grading (honest, per image, not per detail — same scale as Batch 1): STRONG = tight
  close-up, real person, label matches what the photo shows, no makeup/contact-lens/
  watermark distortion. USABLE = shows the feature but with a confounder noted (surgery
  before/after page, labelled selfie, comparison graphic, thumbnail-sized). WEAK =
  illustration / diagram, not a real-person close-up; cannot support the detail on its
  own. OFF-LABEL = the image actually shows a different label or a different subject —
  recorded as a contrast / warning example, NEVER counted as support for this detail.
- HEAD checks done 2026-12-02 19:52–19:57 (Asia/Shanghai) on the strongest candidates
  only, with a browser User-Agent and a google.com referer: 200 = fetched as an image,
  403 = hotlink-protected, 405/000 = refused / timed out. A failed URL is kept with its
  thumbnail_cdn_url as fallback and flagged, not silently dropped.
- This batch does NOT claim Round 2 passed. Round 2 still has open items outside this
  file: face-shape gap 243 (757/1000), mouth mm numbers 192 unmeasured, hand/leg lists
  still anatomy-only, and the rest of the ~1000-per-feature details still without photo
  support. This is batch 2 of the redo, nothing more.

## A-vs-B discriminator (read before the photos — this is what the five photos are for)

| Label | Geometry to read off a photo | Confused with | Tell them apart by |
|---|---|---|---|
| 蒜头鼻 (garlic / bulbous tip) | Tip wide and round like a garlic bulb; alar lobules prominent, nostrils flared; bridge can be normal — the TIP is the tell, not the bridge | 肉鼻头 (fleshy tip, milder), 塌鼻梁 | 蒜头 tip is WIDE + ROUND + flared nostrils together; 肉鼻头 is fleshy but narrower; 塌鼻梁 is a low BRIDGE, tip can be normal |
| 鹰钩鼻 (hawk-hook / aquiline) | Side profile: bridge convex, tip hooks DOWN past the columella; nose looks beaked from the side | 驼峰鼻, 直鼻 | 鹰钩 hooks at the TIP (downturned); 驼峰 bumps in the MIDDLE of the bridge, tip can be straight |
| 朝天鼻 (upturned / skyward) | Tip points UP; nostrils prominently visible from the front; nose looks short; columella shows | 塌鼻梁, 短鼻 | 朝天 is judged by tip ANGLE + visible nostrils; 塌鼻梁 is a low bridge with a normal/down tip — front view alone cannot settle 朝天鼻, need side profile |
| 塌鼻梁 (low / flat bridge) | Bridge low and flat from radix to tip; profile line almost straight, little projection; tip usually low too | 朝天鼻, 蒜头鼻 | 塌鼻梁 is a BRIDGE-height problem; 蒜头鼻 is a TIP-width problem — check the bridge line in profile, not the tip width |
| 驼峰鼻 (dorsal hump) | Side profile: a bump/hump on the MIDDLE of the bridge; profile line rises then falls; tip usually straight, not hooked | 鹰钩鼻 | 驼峰 bumps MID-bridge; 鹰钩 hooks at the TIP — a nose can have both, judge bridge and tip separately |

## 1. 蒜头鼻 (garlic / bulbous tip) — NEW folk-label item, no N-number yet

- Geometry: wide round tip, prominent alar lobules, flared nostrils; bridge can be
  normal. Cross-ref: N-§3 tip shape, N-§5 alar base — 蒜头 = tip width + alar flare
  in the SAME nose.
- Candidates (queries: “蒜头鼻 特写” and “蒜头鼻 真人”, 2026-12-02):
  1. WEAK — medical illustration, cartoon lower face, wide rounded tip with prominent
     alar lobules, vertical label “蒜头鼻”. Teaches the geometry, is not a real person.
     media: https://file.fh21static.com/fhfile1/M00/9D/98/ooYBAGfuWQmAKo1qAAAjGf5Hak0994.jpg (HEAD 200 image/jpeg)
     page: https://s.fh21.com.cn/beauty/view/456586.html
  2. WEAK — minimalist illustration, pale oval face outline, only the nose drawn,
     label “蒜头鼻” to the right. Same geometry, no real person.
     media: https://img.jasve.com/2025-3/6f3eb74b861484e20cc5a3184764a71b.webp (HEAD 403)
     page: https://www.atoomu.net/woman/bfc9a7085c9e58bd5c95afa1c41eba5f.html
  3. WEAK — simple illustration, cartoon front face, only nose + head outline, label
     “蒜头鼻”, small watermark “小陈聊答配”.
     media: http://image.uc.cn/s/wemedia/s/upload/2024/5c85fd1a353a916da97f1643b125a7b3.jpg
     page: https://www.dcwnkz.com/new/5eb83bcca65140bf80ddb9e980133c62
  4. USABLE — side-by-side instructional close-up comparing a man's nose, labelled
     garlic nose; real-person comparison, but served as a small search thumbnail
     (368×270), description truncated in the result — treat as a lead, not a clean
     support.
     media: https://p3-search.byteimg.com/img/labis/64a00f107a0ac4b7d894b867c9d1616d~tplv-26tn0yjwph-cspd-v1:368:270.jpeg (HEAD 200 image/jpeg)
     page: https://tsearch.toutiaoapi.com/search?aid=1455&traffic_source=undefined&keyword=%E9%BC%BB%E5%AD%90%E5%86%85%E9%83%A8%E7%AB%8B%E4%BD%93%E5%9B%BE&source=search_subtab_switch&pd=synthesis&from=synthesis&original_source=undefined&offset=10&start_index=10&search_id=20260630030720FCF6C15B9628785E1545
  5. OFF-LABEL — a photo of an actual bulb of garlic, papery layers and cloves. Not a
     nose at all. Kept only so the next pass does not re-count it.
     media: https://suchao.ren/public/uploads/imgs-pic/6756a4fe/6756a4fe86.gif
     page: https://suchao.ren/wei-sushi-17135
- Tally: 0 STRONG, 1 USABLE, 3 WEAK, 1 OFF-LABEL. Weakest set in this batch — real-person
  蒜头鼻 close-ups still need a re-search, e.g. “蒜头鼻 真人 侧面”.

## 2. 鹰钩鼻 (hawk-hook / aquiline) — NEW folk-label item, no N-number yet

- Geometry: side profile only — convex bridge, tip hooks down past the columella.
  A front photo cannot prove it. Cross-ref: N-§1 bridge line, N-§3 tip, N-§9 profile view.
- Candidates (queries: “鹰钩鼻 特写” and “鹰钩鼻 真人”, 2026-12-02):
  1. USABLE — close-up side-profile photograph of a person with an aquiline nose,
     presented as an example of 鹰钩鼻. Real photo, correct view; host timed out on
     HEAD (000), so keep the thumbnail fallback.
     media: https://img.3dmxku.com/uploads/thumb/2023/12d3821189764m3935917541x253.jpg (HEAD 000)
     page: https://www.3dmxku.com/daquan/zonghe/8116434.html
  2. USABLE — before/after cosmetic-surgery comparison, woman's nose profile, split
     vertically, plain grey background. Real photo; flag as POST-SURGERY page, not a
     natural norm.
     media: https://www.zhengxing6.com/uploads/allimg/180108/1852-1FS0162642425.jpg (HEAD 200 image/jpeg)
     page: http://www.zhengxing6.com/al/19676.html
  3. USABLE — before/after rhinoplasty comparison for a hooked nose, side profile,
     split vertically. Real photo; flag as POST-SURGERY.
     media: https://img.miyanlife.com/mnt/timg/171223/155Q32R1-1.jpg (HEAD 200 image/jpeg)
     page: https://www.miyanlife.com/news/25870
  4. WEAK — medical illustration comparing two nose shapes with angles marked:
     tip 30°–45°, columella-lip angle 95°–100°; left outline labelled 朝天鼻, middle
     鹰钩鼻. Useful as a contrast + angle reference, not a real person.
     media: https://p26.toutiaoimg.com/large/pgc-image/81084154daf94dd89aa8bbe968b01296?from=article.detail&_iz=31825&index=2 (HEAD 405)
     page: (search result, no page_url returned)
  5. WEAK — simple medical illustration, side-profile line drawing, label “鹰钩鼻”,
     faint watermark. Geometry correct, no real person.
     media: https://img.aigexing.com/uploads1/3/pgc-image/SbchVIdIwMVmNx.jpg (HEAD 000)
     page: https://web.aigexing.com/shenghuo/1131403.html
- Tally: 0 STRONG, 3 USABLE (2 post-surgery), 2 WEAK. All usable supports are
  surgery pages or a timed-out host — a natural, non-surgery side-profile close-up
  is still missing.

## 3. 朝天鼻 (upturned / skyward) — NEW folk-label item, no N-number yet

- Geometry: tip points up, nostrils prominently visible from the front, nose looks
  short. Needs BOTH views: front for nostril visibility, side for tip angle.
  Cross-ref: N-§3 tip, N-§6 columella, N-§7 basal view.
- Candidates (queries: “朝天鼻 特写” and “朝天鼻 真人”, 2026-12-02):
  1. STRONG — close-up side-profile photograph of a young woman with an upturned nose,
     presented as an example of 朝天鼻. Tight crop, real person, correct view.
     media: https://pic.rmb.bdstatic.com/bjh/events/9e11ac28cd28042275860005d9c7d8d88121.jpeg@h_1280 (HEAD 200 image/jpeg)
     page: http://m.guangdong800.com/hairstyle/chaotianbidetupian-25153508.html
  2. USABLE — six-panel grid of before/after nose-procedure results, left “Before”,
     right “After”. Real photos; flag as SURGERY page.
     media: https://www.ikeup.com/statics/gc/page/532.jpg (HEAD not checked)
     page: https://www.ikeup.com/upturnednose/
  3. USABLE — close-up portrait of a young woman, long dark hair, black-and-white
     striped shirt, shoulders up, used to illustrate an upturned nose. Real person,
     but a front portrait — tip angle is hard to judge front-on.
     media: https://www.dadaojiayuan.com/static/upload/image/2024/0503/erqiqwps5vz.jpg (HEAD 200 image/jpeg)
     page: http://www.dadaojiayuan.com/jiajufs/466856.html
  4. WEAK — medical illustration, cartoon side profile, soft peach tones, vertical
     label “朝天鼻”. Geometry correct, no real person.
     media: https://file.fh21static.com/fhfile1/M00/A6/B3/oYYBAGf_b62ARLEYAAAfzGZUefc284.jpg (HEAD 200 image/jpeg)
     page: https://www.fh21.com.cn/meirong/view/357200.html
  5. WEAK — close-up selfie, young woman, short dark hair and bangs, looking directly
     at the camera. Real person, but front-on selfie — upturned tip cannot be read
     from this angle; keep as a front-view contrast only.
     media: https://i.ecywang.com/upload/1/img1.baidu.com/it/u=2853835158,2915952729&fm=253&fmt=auto&app=138&f=JPEG?w=523&h=500 (HEAD not checked)
     page: https://ecywang.com/pic/%e6%9c%9d%e5%a4%a9%e9%bc%bb%e5%9b%be%e7%89%87/
- Tally: 1 STRONG, 2 USABLE, 2 WEAK. Best set in this batch — the only STRONG in
  Batch 2 — but it still needs a front-view STRONG to pair with the side-profile one.

## 4. 塌鼻梁 (low / flat bridge) — NEW folk-label item, no N-number yet

- Geometry: bridge low and flat from radix to tip, profile line almost straight,
  little projection. Cross-ref: N-§1 bridge line, N-§2 radix, N-§8 ratios.
- Candidates (queries: “塌鼻梁 特写” and “塌鼻梁 真人”, 2026-12-02):
  1. USABLE — close-up selfie of a young woman, eyes pixelated, on-screen labels with
     pointer dots: “鼻背宽” (wide dorsum) on the bridge, “塌鼻梁” on the mid-bridge,
     “肉鼻头” on the tip. Real person, label is ON the image; selfie angle and
     pixelation are confounders. Host timed out on HEAD (000).
     media: https://i1.ttwiki.net/imgs/z/9a/50/v2-73d02a2667e0fb897b8de6d92bf8e3ce_720w.jpg (HEAD 000)
     page: https://ttwiki.net/question/detail?urlid=boDN064X
  2. USABLE — side-by-side comparison illustrating a flat/low nasal bridge. Shows the
     feature by contrast; host returns 403 on HEAD (hotlink-protected), thumbnail
     fallback only.
     media: https://exp-picture.cdn.bcebos.com/974a2f21056104a387c25a1863d7592ae2ef6b86.jpg (HEAD 403)
     page: https://www.zzc1.com/article/2a138328a566fa464b134f3b.html
  3. WEAK — tight side-profile close-up, real nose, pores and vellus hair visible,
     clinical light. A good nose close-up, but nothing in the image or page ties it
     to a LOW bridge — it is a generic nose photo, not a 塌鼻梁 example.
     media: https://pic.nximg.cn/20110114/2457331_190758270002_2.jpg (HEAD not checked)
     page: https://www.nipic.cn/show/4165420.html
  4. WEAK — tightly cropped profile, woman's face nose-to-chin, dramatic side light.
     Real photo, same problem as #3: no label, bridge height not established.
     media: https://img03.tooopen.com/downs/images/2012/1/16/tooopen_sl_145907971283.jpg (HEAD not checked)
     page: https://www.tooopen.com/search/面部表情特写.html
  5. OFF-LABEL — six-panel close-up grid of a person's nose from multiple angles,
     illustrating an UPTURNED nose (朝天鼻), low bridge visible but the label is
     朝天鼻. Do NOT count as 塌鼻梁 support. Moved to §3 as a 朝天鼻 contrast.
     media: https://pic1.zhimg.com/v2-4315e41251a0cca61ea97efb25e83c2c_b.jpg
     page: https://ecywang.com/pic/%e4%bb%80%e4%b9%88%e6%98%af%e6%9c%9d%e5%a4%a9%e9%bc%bb%e5%9b%be%e7%89%87/
- Tally: 0 STRONG, 2 USABLE, 2 WEAK, 1 OFF-LABEL (reassigned). No clean
  side-profile with a labelled low bridge yet.

## 5. 驼峰鼻 (dorsal hump) — NEW folk-label item, no N-number yet

- Geometry: bump/hump on the MIDDLE of the bridge in side profile; tip usually
  straight, not hooked. Cross-ref: N-§1 bridge line, N-§9 profile view.
- Candidates (queries: “驼峰鼻 特写” — MISFIRED — and “驼峰鼻 整形 真人 鼻子”, 2026-12-02):
  1. USABLE — before/after cosmetic-surgery comparison, two close-up profile views of
     the same woman facing right. Real photo; flag as POST-SURGERY.
     media: https://img.236z.com/uploads/2026/0722/20251104192806878.png (HEAD 200 image/png)
     page: https://www.236z.com/article/list-catid-35-page-79
  2. USABLE — before/after cosmetic-surgery comparison, split vertically, close-up
     profile views. Real photo; flag as POST-SURGERY.
     media: https://cdn-ssl.meb.com/image/2018/04/17/1054557117 (HEAD not checked)
     page: https://www.meb.com/zs/148712.html
  3. USABLE — before/after cosmetic alteration, close-up frontal view of the lower
     half of a face, focusing on the nose. Real photo; flag as POST-SURGERY.
     media: https://www.lzqrmyy.com/Upload/ueditor/image/20190117/6368331239752351538062450.png (HEAD not checked)
     page: https://www.lzqrmyy.com/departments/article/2090/4208.html
  4. USABLE — before/after comparison, close-up profile view after a cosmetic
     procedure, split vertically. Real photo; flag as POST-SURGERY, page not returned.
     media: http://mmbiz.qpic.cn/mmbiz_jpg/gHSra6OY9cIZUtNvvpiagI2I34HK3yjvwDhzcMgtA12RH1EiaguQ5a7GKib3oAOy7ZbFLEQjnmkVflzq4gCRyGFXg/640?wx_fmt=jpeg (HEAD not checked)
     page: (search result, no page_url returned)
  5. OFF-LABEL — side-by-side comparison demonstrating a SILICONE FAKE NOSE prosthetic
     to create a fake hump. A product photo, not a real nose. Kept only so the next
     pass does not re-count it.
     media: https://down-ph.img.susercontent.com/file/sg-11134201-7rfhi-m3nk1imy1mtid7@resize_w423_nl.webp
     page: https://shopee.ph/-Ready-Stock-cosplay-Silicone-Fake-Nose-Made-with-Silicone~~2412011-i.1418990915.26520392413
- Tally: 0 STRONG, 4 USABLE (ALL post-surgery), 1 OFF-LABEL. Highest usable count in
  this batch, but every usable support is a surgery before/after — no natural,
  non-surgery hump close-up yet.

## Batch tally (honest)

- 25 candidates collected, 5 per detail, search-engine method only, no logins, no
  downloads, no adult sites used in this batch.
- STRONG: 1 (朝天鼻 #1). USABLE: 12 (incl. 8 post-surgery: 鹰钩鼻 2, 朝天鼻 1,
  驼峰鼻 4, plus 塌鼻梁 labelled selfie + comparison). WEAK: 9 (illustrations /
  diagrams / unlabelled generic close-ups). OFF-LABEL: 3 (蒜头鼻 set's garlic bulb;
  塌鼻梁 set's 朝天鼻 grid — reassigned to §3; 驼峰鼻 set's silicone fake nose).
- Net usable support: 蒜头鼻 1/5, 鹰钩鼻 3/5, 朝天鼻 3/5, 塌鼻梁 2/5, 驼峰鼻 4/5
  (all surgery-flagged). No detail reaches five CLEAN supports yet.
- Method findings (new in this batch, vs Batch 1):
  - Nose folk labels return illustrations / surgery diagrams far more than eye labels
    did; real-person close-ups are rarer, and surgery before/after dominates
    鹰钩鼻 / 驼峰鼻. “特写” alone did not fix this for noses.
  - “驼峰鼻” unqualified misfires to CAMELS (驼峰 = camel hump): the whole first
    “驼峰鼻 特写” pass returned 5 camel photos. Always qualify with 鼻子 / 整形 /
    真人, e.g. “驼峰鼻 整形 真人 鼻子”.
  - Profile-dependent labels (鹰钩 / 朝天 / 驼峰) cannot be judged front-on: next
    pass should use “X 真人 侧面” and keep front-view results only as contrast.
  - “X 真人” gave the batch's only STRONG (朝天鼻 #1, side-profile close-up).
    Next pass: “X 真人 侧面” + “X 素颜”, reject illustrations, surgery pages
    (unless flagged as the only source), headshots and unlabelled generic close-ups.
- Next batch (not started): mouth folk labels the same way (e.g. 樱桃小嘴, 厚唇,
  薄唇, 地包天, 兔牙 — pick 5 the user would name), then the face-shape 243 gap —
  each detail five photos, same grading.
