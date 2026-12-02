# ROUND 2 REDO — Batch 1: folk eye-shape labels with image support (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only, viewed via
  search results (user rule: 只看、不下载，看完就记，不留图).
- Method (user instruction, 2026-12-02 18:36–18:38 Asia/Shanghai): do NOT go and log into
  login-walled sites — drop them, ignore them, reuse the sites that opened in the shoe
  rounds. For each detail, search the search engine for that detail (user's example:
  搜“丹凤眼”就出来一张照片), one detail at a time; one search shows many photos, so
  five supporting photos per detail can be filled in one pass. Purpose of the five
  photos is NOT proof — it is recognition: knowing only the name (文字 A) you do not
  know what it looks like; with five photos you can analyse whether a photo is 文字 A
  or 文字 B, tell them apart, and know what to generate when a prompt names 文字 A.
- Consequence the user stated: filling five photos per detail in Round 2 pre-completes
  Round 3's photo step, so Round 3 can skip photos and only do measurement methods +
  skin texture, one photo at a time. This batch follows that: five candidates per detail.
- Scope of this batch: FIVE folk eye-shape labels only — the exact ones the user named
  in chat (丹凤眼, 杏仁眼, 桃花眼, 单眼皮, 双眼皮). These are folk labels, not clinical
  terms. The existing eyes file (round2-detail-eyes-exhaustive.md) already has E166
  almond, E167 round, E173 monolid — but it has NO entry for 丹凤眼 or 桃花眼, and no
  entry that maps the Chinese folk labels to geometry. That is the gap this batch fills.
- Grading (honest, per image, not per detail): STRONG = tight eye close-up, real person,
  label matches what the photo shows, no makeup/contact-lens/watermark distortion.
  USABLE = shows the feature but with a confounder noted (makeup, contact lens, surgery
  photo, watermark, portrait crop). WEAK = page-level illustration, not an eye close-up;
  cannot support the detail on its own. OFF-LABEL = the image actually shows a different
  label — recorded as a contrast example, NEVER counted as support for this detail.
- HEAD checks done 2026-12-02 18:41 (Asia/Shanghai) on the strongest candidates only,
  with a browser User-Agent and a google.com referer: 200 = fetched as an image,
  403 = hotlink-protected, 302 = redirect/unstable. A 403/302 URL is kept with its
  thumbnail_cdn_url as fallback and flagged, not silently dropped.
- This batch does NOT claim Round 2 passed. Round 2 still has open items outside this
  file: face-shape gap 243 (757/1000), mouth mm numbers 192 unmeasured, hand/leg lists
  still anatomy-only, and the rest of the ~1000-per-feature details still without photo
  support. This is batch 1 of the redo, nothing more.

## A-vs-B discriminator (read before the photos — this is what the five photos are for)

| Label | Geometry to read off a photo | Confused with | Tell them apart by |
|---|---|---|---|
| 丹凤眼 (phoenix) | Narrow, long horizontal fissure; outer (lateral) canthus clearly upturned; inner canthus hooks downward; lid shows little platform | 杏仁眼, 狐狸眼 (fox eye) | 丹凤 is NARROWER and LONGER than 杏仁, inner corner hooks down; 狐狸眼 is a makeup/ surgery look, not a natural shape — do not use it as a label |
| 杏仁眼 (almond) | Pointed at both canthi, widest at centre, moderate PFH, slight positive tilt; = E166 | 丹凤眼, 桃花眼 | 杏仁 is wider/rounder than 丹凤 (higher PFH relative to length); vs 桃花眼 the outer corner is pointed, not rounded |
| 桃花眼 (peach blossom) | Large, double-lidded, rounded outer corner, slight upward tilt, fuller upper lid; reads "smiling eye" even at rest | 杏仁眼 | 桃花 outer corner is ROUNDED, 杏仁 outer corner is POINTED; 桃花 PFH larger, eye looks bigger/rounder |
| 单眼皮 (monolid) | No visible crease; upper-lid skin runs smooth to the lash line; = E173 / E078 no-crease | 内双 (inner double) | 内双 has a FAINT crease near the inner corner only; 单眼皮 has NO crease anywhere — check the inner corner, not the middle of the lid |
| 双眼皮 (double eyelid) | Visible crease across the lid (parallel / tapered / fan-shaped); = E078 crease present | 内双, 术后双眼皮 (post-surgery) | 内双 crease is hidden when eyes open; post-surgery crease is unnaturally even/deep with no scarring visible at this resolution — flag surgery photos, do not treat them as natural norms |

## 1. 丹凤眼 (phoenix eye) — NEW folk-label item, no E-number yet

- Geometry (from the sohu/ecywang feature page): narrow elongated eye, outer corners
  angled upward, inner corners hooking downward. Existing file cross-ref: E171/E172
  (upturned vs downturned tilt), E153 (canthal tilt sign) — 丹凤 = strong positive
  lateral tilt + downturned medial corner in the SAME eye.
- Candidates (query: “丹凤眼 真人”, 2026-12-02):
  1. USABLE — close-up of one eye with makeup, grey-green contact lens, long lashes.
     Shows the elongated upturned shape but makeup + coloured lens distort iris/crease.
     media: https://imgs.wantubizhi.com/img/735A5D1F980B52A636CC46F12F2D1A73CD90A2C189758FBDC309F4EE57287FE60F7C18CBE5CBA01520AFF48E03EEE90AF0A1BC5D84571CB6A7FEC2AF7A3E91E24442B967A5BB53C0BBCE73E71F5B455844C04AA0BED07C8629D8F33A7ECE9D0A
     page: https://ecywang.com/pic/%e5%90%8a%e7%9c%bc%e4%b8%b9%e5%87%a4%e7%9c%bc/
  2. WEAK — tight close-up of both eyes, reddish-brown hair, large earring; description
     matches 丹凤 (narrow, elongated, outer up, inner hooks down) but the host CDN
     returns 403 on a direct HEAD check (hotlink-protected) — thumbnail fallback only.
     media: https://5b0988e595225.cdn.sohucs.com/images/20191027/e515e266b7344ef89901feee3f17c62f.jpeg (HEAD 403 text/html)
     page: https://ecywang.com/pic/%e4%b8%b9%e5%87%a4%e7%9c%bc%e7%9a%84%e7%89%b9%e5%be%81/
  3. STRONG (contrast) — phoenix vs fox comparison photo, both shapes in one frame,
     plain white background, hazel-green irises, small watermark “天赐生活”.
     Use it to learn 丹凤 vs 狐狸眼, not as a pure 丹凤 example.
     media: https://www.miaig.com/uploads/meirong/2022/12/21/63a1f62309fef.jpg (HEAD 200 image/jpeg)
     page: https://www.miaig.com/meirong/400.html
  4. WEAK — young man portrait, black shirt, hands near face; page is about 丹凤眼
     celebrities but the photo is a headshot, not an eye close-up. Cannot read fissure
     geometry off it.
     media: https://picx.zhimg.com/v2-ddee04ff0be054f340f74ff712f26696_r.jpg?source=1940ef5c
     page: https://ecywang.com/pic/%e4%b8%b9%e5%87%a4%e7%9c%bc%e6%98%8e%e6%98%9f%e7%94%b7/
  5. WEAK — woman portrait, long wavy hair, necklaces; page about 丹凤眼 celebrities,
     photo is a headshot, eye geometry not readable at this crop.
     media: https://q2.itc.cn/images01/20250331/f9a78f9514f847d99da60e622eaeba3d.jpeg
     page: https://ecywang.com/pic/%e5%93%aa%e4%ba%9b%e6%98%8e%e6%98%9f%e6%98%af%e4%b8%b9%e5%87%a4%e7%9c%bc/
- Tally: 1 STRONG (contrast), 1 USABLE, 3 WEAK. NOT yet five clean supports — needs a
  re-search with “丹凤眼 特写” to replace the three headshots.

## 2. 杏仁眼 (almond eye) — maps to E166

- Geometry: E166 — pointed at both canthi, widest at centre, moderate PFH, slight
  positive tilt. Judge by E149–E156 numbers, never by the label alone.
- Candidates (query: “杏仁眼 真人”, 2026-12-02):
  1. USABLE — before/after makeup tutorial, single eye, heavy makeup + false lashes +
     coloured lens; shape is almond but makeup exaggerates the wing. Flag makeup.
     media: https://img.3dmxku.com/uploads/thumb/2023/61d1766170496m4198028831x253.jpg
     page: https://www.3dmxku.com/daquan/zonghe/9737281.html
  2. USABLE — real photo + schematic side by side, light blue-green iris, winged liner;
     the DRAWING is not a photo (do not count the drawing), the photo half is usable.
     media: https://exp-picture.cdn.bcebos.com/dccb47de450788012cca2bf6b18ca608a40f8211.jpg
     page: https://www.xiaoduwenda.com/article/d5a880ebc658d652f147ccbc.html
  3. STRONG — portrait labelled “杏仁眼” in the image itself, large dark-brown eyes,
     distinct double lids, rounded almond shape, soft even light. Best of this set.
     media: https://m.638300.com/zb_users/upload/2023/18/1674015145487_2.jpg (HEAD 200 image/jpeg)
     page: https://m.638300.com/p/15867.html
  4. USABLE — social-media graphic, lavender eyeshadow + winged liner, banner text
     “杏仁眼：谨慎” (physiognomy claim — ignore the claim, use only the eye shape).
     media: https://i1.jonygame.com/imgs/a/67/large/pgc-image/4933ec9832c64c6b8f3c8f34abc62367.jpg
     page: https://jonygame.com/a/yZBzkxzZ.html
  5. OFF-LABEL — the photo in this result is captioned 桃花眼, not 杏仁眼 (almond
     shape, slightly upturned, double lids, black lace top, banner reads “桃花眼”).
     Do NOT count as almond support. Moved to §3 as a 桃花眼 candidate.
     media: https://tse4-mm.cn.bing.net/th/id/OIP-C.eZG08LNQr9-x55rgll3jeAHaI4
     page: https://www.yuerzhishi.com/72-324538.html
- Tally: 1 STRONG, 3 USABLE, 1 OFF-LABEL (reassigned). Four usable supports; one more
  clean photo needed for a full five.

## 3. 桃花眼 (peach-blossom eye) — NEW folk-label item, no E-number yet

- Geometry: large, double-lidded, ROUNDED outer corner (vs 杏仁 pointed), slight upward
  tilt, fuller upper lid; eye reads smiling even at rest. No existing E-item; closest
  is E166/E167 (almond/round) — 桃花 sits between them and is NOT either.
- Candidates (query: “桃花眼 真人”, 2026-12-02):
  1. STRONG — close-up portrait, large double-lidded eyes, rounded outer corner, slight
     upward tilt; page text explicitly contrasts peach-blossom vs almond eyes.
     media: https://www.851w.com/wp-content/uploads/2022/05/9135136f1ea005af26837cb495832401.jpg (HEAD 200 image/jpeg)
     page: https://www.851w.com/?query-27-page=4489&cst
  2. USABLE (carried from §2 #5) — captioned 桃花眼 in the image banner itself,
     almond-shaped with slightly upturned outer corners, visible double lids.
     media: https://tse4-mm.cn.bing.net/th/id/OIP-C.eZG08LNQr9-x55rgll3jeAHaI4
     page: https://www.yuerzhishi.com/72-324538.html
  3. WEAK — young man headshot, white shirt; page about 男生桃花眼, photo is a portrait,
     eye geometry not readable.
     media: https://pic.rmb.bdstatic.com/ca7a1a410a07ac986c695df996522c00.jpeg
     page: https://ecywang.com/pic/%e7%94%b7%e7%94%9f%e6%a1%83%e8%8a%b1%e7%9c%bc/
  4. WEAK — young man headshot, black t-shirt, microphone visible; page about 桃花眼男明星.
     media: https://i.ecywang.com/upload/1/img1.baidu.com/it/u=386144629,3600900941&fm=253&fmt=auto&app=120&f=JPEG?w=475&h=845
     page: https://ecywang.com/pic/%e6%a1%83%e8%8a%b1%e7%9c%bc%e7%94%b7%e6%98%9f/
  5. WEAK — young woman in coral blazer, smiling, full portrait; page is the “4 eye
     types” article, photo does not isolate the eyes.
     media: https://i-h2.pinimg.com/564x/d2/2e/2a/d22e2a79aeaf514c0b362db1e6f4d9e7.jpg
     page: http://www.tagsis.com/article/8920/%E5%A4%A9%E7%94%9F%E6%A1%83%E8%8A%B1%E7%9C%BC%E7%9C%9F%E7%9A%84%E7%95%B0%E6%80%A7%E7%B7%A3%E6%9C%83%E8%AE%8A%E5%A5%BD%E6%9C%80%E5%B8%B8%E8%A6%8B%E7%9A%844%E7%A8%AE%E7%9C%BC%E5%9E%8BSIS%E6%93%81%E6%9C%89%E6%A1%83%E8%8A%B1%E7%9C%BC%E5%97%8E
- Tally: 1 STRONG, 1 USABLE, 3 WEAK. Same problem as 丹凤眼 — re-search with
  “桃花眼 特写” to replace the three portraits.

## 4. 单眼皮 (monolid) — maps to E173 / E078 (no crease)

- Geometry: E173/E078 — no crease at all; upper-lid skin smooth to the lash line.
  Confuser: 内双 (inner double) — faint crease near the inner corner only.
- Candidates (query: “单眼皮 真人 眼睛”, 2026-12-02):
  1. STRONG (contrast) — split comparison, top half 单眼皮 (no crease, labelled in
     image), bottom half 内双 (faint inner crease, labelled 内双). One image teaches
     the A-vs-B distinction itself. Small watermark “什么值得买”.
     media: https://qnam.smzdm.com/201808/03/5b63fcc9cf6693382.jpg_e1080.jpg (HEAD 200 image/jpeg)
     page: https://post.smzdm.com/p/741534/
  2. USABLE — close-up of small monolid eyes, no visible crease, dark brown eyes,
     small mole on left cheek; Zhihu-user watermark; tight crop, no makeup distortion.
     media: https://i.ecywang.com/upload/1/img1.baidu.com/it/u=3227721446,2628573499&fm=253&fmt=auto&app=138&f=JPEG?w=720&h=382 (HEAD 302 — redirect, unstable; thumbnail fallback kept)
     page: https://ecywang.com/pic/%e7%9c%bc%e5%b0%8f/
  3. WEAK — single eye, heavy winged liner + mascara + pink eyeshadow; makeup draws a
     false crease line, so it cannot prove “no crease”. Do not use as monolid evidence.
     media: http://images.dappei.com/uploads/article_image/image/27182/medium_311c3ec10c90d251.jpg
     page: http://dappei.com/articles/1882
  4. WEAK — extreme close-up, heavy pink-mauve eyeshadow + winged liner + mascara;
     makeup, not bare lid. Cannot judge crease state.
     media: http://inews.gtimg.com/newsapp_bt/0/8466067059/640
     page: https://tsearch.toutiaoapi.com/search?pd=synthesis&keyword=%E5%A5%BD%E7%9C%8B%E7%9A%84%E5%8D%95%E7%9C%BC%E7%9A%AE%E7%9C%BC%E7%9D%9B&source=related_search&aid=1455
  5. WEAK — young woman portrait, black top, pearl earrings; page about 单眼皮 advantages,
     photo is a headshot, lid not readable.
     media: https://cfcdn.she.com/media/she.com/2019/08/443105-443105-CHAO.jpg
     page: https://www.she.com/beauty/%E5%A7%90%E6%89%8D%E7%AE%97%E6%99%82%E5%B0%9A-%E5%96%AE%E7%9C%BC%E7%9A%AE4%E5%A4%A7%E5%A4%A9%E7%94%9F%E5%84%AA%E5%8B%A2/
- Tally: 1 STRONG (contrast), 1 USABLE, 3 WEAK. The smzdm comparison image is the
  most valuable single image in this batch — it shows A and B side by side.

## 5. 双眼皮 (double eyelid) — maps to E078 (crease present)

- Geometry: E078 — visible crease across the lid. Confusers: 内双 (crease hidden when
  eyes open) and post-surgery crease (unnaturally even/deep).
- Candidates (query: “双眼皮 真人 眼睛特写”, 2026-12-02):
  1. WEAK — split before/after image, description too thin to judge which half is
     natural double lid; page context unclear.
     media: https://img.8682.cc/uploadfile/2026/0331/20251119145159019.jpg
     page: https://www.8682.cc/content/202603/31_280031.shtml
  2. USABLE — single eye, defined double-lid fold, but heavy makeup + coloured contact
     lens + winged liner. Crease is visible; iris colour is not natural.
     media: https://cdn.crowdpic.net/list-thumb/thumb_l_52C4CAAAC8526FDC56679A8F8D47FEAF.jpeg?
     page: https://www.crowdpic.net/en/photos/Eyelids
  3. USABLE — both eyes, defined crease, bright even light; page is a cosmetic-surgery
     results page — flag as POST-SURGERY, not a natural norm.
     media: http://www.csfjf.com/uploads/allimg/220830/4-220S013004MX.png (HEAD 200 image/png)
     page: http://www.csfjf.com/a/csbjfanli/3635.html
  4. OFF-LABEL — composite about DOUBLE EYELASHES (distichiasis, 双睫症), not double
     eyelids. Two stacked views of one eye with multiple lash rows. Do NOT count as
     double-eyelid support; kept here only so the next pass does not re-count it.
     media: https://ci.xiaohongshu.com/01026d01ke7rxsuculg0115e1031ic9pix?imageView2/2/w/540/format/jpg
     page: https://wantubizhi.com/pic/%e5%a6%82%e4%bd%95%e5%88%a4%e6%96%ad%e5%8f%8c%e7%9d%ab%e7%97%87/
  5. USABLE — both eyes, subtle well-defined crease, symmetrical; surgery-results page,
     watermark “名品导购 www.MPdaogou.com” — flag as POST-SURGERY.
     media: https://www.mpdaogou.com/caijiimg/2024/05/05/20240505042401148822.jpg (HEAD 200 image/jpeg)
     page: https://www.mpdaogou.com/article/170787.html
- Tally: 0 STRONG, 3 USABLE (2 post-surgery), 1 WEAK, 1 OFF-LABEL. Weakest set in this
  batch — natural (non-surgery) double-lid close-ups still need a re-search, e.g.
  “双眼皮 自然 素颜 特写”.

## Batch tally (honest)

- 25 candidates collected, 5 per detail, search-engine method only, no logins, no
  downloads, no adult sites used in this batch.
- STRONG: 3 (杏仁眼 #3; 桃花眼 #1; 单眼皮 #1 contrast). USABLE: 11 (incl. 2
  post-surgery 双眼皮, 1 phoenix-vs-fox contrast). WEAK: 9 (portraits / heavy makeup).
  OFF-LABEL: 2 (杏仁眼 set's 桃花眼 photo — reassigned to §3; 双眼皮 set's 双睫症
  photo — excluded).
- Net usable support: 丹凤眼 2/5, 杏仁眼 4/5, 桃花眼 2/5, 单眼皮 2/5, 双眼皮 3/5
  (counting post-surgery with flag). No detail reaches five CLEAN supports yet.
- Method finding: a plain “X 真人” query returns mostly portraits and makeup
  tutorials, not eye close-ups. Next pass should use “X 特写” / “X 素颜” queries and
  reject any result whose description shows makeup, contact lens, surgery page, or a
  headshot crop — those three filters alone would have removed most WEAK results here.
- Next batch (not started): nose folk labels the same way (e.g. 蒜头鼻, 鹰钩鼻, 朝天鼻),
  then mouth, then the face-shape 243 gap — each detail five photos, same grading.
