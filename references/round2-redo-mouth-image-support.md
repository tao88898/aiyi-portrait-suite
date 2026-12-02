# ROUND 2 REDO — Batch 3: folk mouth labels with image support (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only, viewed via search results (user rule: 只看、不下载，看完就记，不留图).
- Method: same as Batch 1/2 — one detail at a time, search engine per detail, 5 candidates per detail; purpose is recognition (认得出来、分得清), NOT proof. Grading per image: STRONG = tight close-up, real person, label matches; USABLE = shows the feature with a confounder noted; WEAK = portrait/headshot/illustration, geometry not readable; OFF-LABEL = actually a different subject — contrast/warning only, NEVER counted as support.
- Login-walled sites: dropped/ignored, not chased. Only sites that opened were used.
- Scope: FIVE folk mouth labels — 樱桃小嘴, 厚唇, 薄唇, 嘴角上扬, 唇珠. Cross-ref: round2-detail-mouth-exhaustive.md (192 lines marked UNMEASURED for mm numbers — no mm invented here).
- This batch does NOT claim Round 2 passed on its own. Per the user's corrected pass standard (2026-12-02 19:52, recorded in MEMORY.md): face-shape 757/1000 frozen, image search complete = Round 2 passed, then directly into Round 3. This file is part of that image-search completion.

## A-vs-B discriminator

| Label | Geometry to read off a photo | Confused with | Tell them apart by |
|---|---|---|---|
| 樱桃小嘴 | 小、圆、唇形饱满，嘴角收紧 | 厚唇 | 看嘴的整体大小和轮廓，不是看唇厚 |
| 厚唇 | 上唇和下唇都厚，唇红面积大 | 樱桃小嘴 | 厚唇是厚度，樱桃小嘴是大小+轮廓 |
| 薄唇 | 上唇和下唇都薄，唇线细 | 厚唇 | 薄唇唇红窄，闭嘴时唇线几乎是一条线 |
| 嘴角上扬 | 嘴角自然向上，静止也像微笑 | 微笑表情 | 嘴角上扬是嘴角位置，微笑是表情——静止照也要上扬才算 |
| 唇珠 | 上唇中央一颗小珠，唇峰明显 | 厚唇 | 唇珠是上唇中央的点，不是整唇厚 |

## 1. 樱桃小嘴 — NEW folk-label item
- Geometry: 小嘴，唇形圆润饱满，嘴角收紧，嘴宽窄。 Confused with: 厚唇. Tell apart: 看嘴的整体大小和轮廓，不是看唇厚
- Candidates (query: “樱桃小嘴 真人”, 2026-12-02):
  1. WEAK — A young woman with dark hair holds a bouquet of delicate, light-colored wildflowers outdoors amidst lush greenery.
     media: https://img.walltu.com/d/file/meinv/2016-11-30/108282-QL1IwMd.jpg
     page: https://www.walltu.com/tuku/201611/185586_8.html
  2. USABLE — A close-up portrait of a young woman with dark hair and bangs, wearing a white, ruffled collar.
     media: https://imgs.wantubizhi.com/img/A1A61BAA66193547F3A6DD7D8EE527E925967767502B848645CB7B357F2AB2163D676196AF8D8BC044A04977801B95A55CC220C3F28DE2E214C94F2EE8534C89D6C9E69B13F48B501D50FC526B00C65EC7597256A79AFFFAD14D73129DA91EBB
     page: https://wantubizhi.com/pic/%e6%a8%b1%e6%a1%83%e5%a5%b3%e6%bc%94%e5%91%98/
  3. WEAK — A young woman in a white sundress poses indoors near large windows, with lush greenery visible outside.
     media: https://img.walltu.com/d/file/meinv/2016-11-30/108282-zhlGL6J.jpg
     page: https://www.walltu.com/tuku/201611/185586_8.html
  4. WEAK — A woman with long dark hair, wearing a light blue, flowing garment, is pictured against a white background, holding a light blue object.
     media: https://pic.rmb.bdstatic.com/bjh/b2f9815409fe42368a3718dfa72548f94748.jpeg@h_1280
     page: https://ecywang.com/pic/%e5%b0%8f%e5%b7%a7%e7%8e%b2%e7%8f%91%e7%9a%84%e5%a5%b3%e6%98%8e%e6%98%9f/
  5. WEAK — A young woman in a white dress stands by a large window, looking out at lush greenery and natural light.
     media: https://img.walltu.com/d/file/meinv/2016-11-30/108282-twJKjxD.jpg
     page: http://www.walltu.com/tuku/201611/185586_11.html
- Tally: 0 STRONG, 1 USABLE, 4 WEAK, 0 OFF-LABEL. Five clean supports: NO — needs re-search with a tighter query (e.g. 特写/close-up) to replace WEAK/OFF-LABEL.

## 2. 厚唇 — NEW folk-label item
- Geometry: 上唇+下唇都厚，唇红面积大，嘴唇饱满。 Confused with: 樱桃小嘴、丰唇手术. Tell apart: 厚唇是天然厚度；手术后唇肿胀发红、边缘不自然，记为 USABLE 且注明
- Candidates (query: “厚嘴唇 真人”, 2026-12-02):
  1. WEAK — A woman with long dark hair wears a vibrant red satin top and a blue and white embellished necklace against a bright, cloudy sky.
     media: https://p8.itc.cn/images01/20230201/1a91e2aeb018409886c567358f42bdd8.jpeg
     page: https://ecywang.com/pic/%e5%8e%9a%e5%98%b4%e5%94%87%e5%a5%b3%e6%98%8e%e6%98%9f/
  2. WEAK — A young woman with dark hair wears a long-sleeved, dark blue embroidered blouse while leaning against a tree trunk outdoors.
     media: https://i.ecywang.com/upload/1/img2.baidu.com/it/u=3329618638,2803239935&fm=253&fmt=auto&app=120&f=JPEG?w=515&h=500
     page: https://ecywang.com/pic/%e5%98%b4%e5%94%87%e5%8e%9a%e7%9a%84%e5%a5%b3%e6%98%8e%e6%98%9f%e6%bc%94%e5%91%98/
  3. USABLE — A close-up selfie shows a woman with grotesquely swollen, bright-red lips after apparent cosmetic lip work, presenting a distressing image of a medical complication gone wrong. The frame is dominated 
     media: https://2sao.vietnamnetjsc.vn/images/2022/01/11/11/16/phun-moi-1.jpg?width=0&s=e2_G1hWJNUf1VzcrUQLHaQ
     page: https://2sao.vn/gai-xinh-phun-moi-don-tet-va-cai-ket-meo-mo-sung-nhu-bi-dam-n-292226.html
  4. USABLE — A close-up portrait of a woman with long, voluminous brown hair, looking directly at the camera against a neutral beige background.
     media: https://statics.huangli.com/uploads/image/20251107/29b94b492390ee817dcf6aa42580a979b6a13609.webp
     page: https://www.huangli.com/xiangxue/1596.html
  5. USABLE — A close-up portrait of a woman with dark hair, wearing simple jewelry, looking towards the viewer indoors near a window.
     media: https://p6.itc.cn/images01/20230326/c242d18fb1184b9a9509928e0a22f872.jpeg
     page: https://ecywang.com/pic/%e6%98%8e%e6%98%9f%e5%98%b4/
- Tally: 0 STRONG, 3 USABLE, 2 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.

## 3. 薄唇 — NEW folk-label item
- Geometry: 上唇+下唇都薄，唇线细，唇红窄。 Confused with: 厚唇. Tell apart: 闭嘴时唇线几乎是一条线，唇红窄
- Candidates (query: “薄嘴唇 真人”, 2026-12-02):
  1. WEAK — A close-up portrait of a woman with long, dark hair, looking directly at the camera with a gentle expression.
     media: https://5b0988e595225.cdn.sohucs.com/images/20171215/70e44aa0b19e4bc7b0a5196a02bf4d32.jpg
     page: https://ecywang.com/pic/%e8%96%84%e5%98%b4%e5%94%87+%e5%a5%b3%e6%98%9f/
  2. USABLE — A close-up portrait of a young woman with dark hair, wearing hoop earrings and looking directly at the camera.
     media: https://n.sinaimg.cn/sinakd20220318ac/574/w978h1196/20220318/dd26-80166fa3dee7d7f7749d3b8f7f49c582.png
     page: https://ecywang.com/pic/%e8%96%84%e5%98%b4%e5%94%87+%e5%a5%b3%e6%98%9f/
  3. WEAK — A woman in traditional attire, adorned with delicate jewelry, stands beneath a parasol, looking towards the viewer.
     media: https://n.sinaimg.cn/sinakd20220318ac/293/w1080h813/20220318/ab9f-9bb9aa87298d99fe24a02dec74e09fd7.png
     page: https://ecywang.com/pic/%e4%b8%8a%e5%98%b4%e5%94%87%e8%96%84%e7%9a%84%e6%98%8e%e6%98%9f/
  4. WEAK — A young woman with long, dark hair is pictured outdoors, looking off to the side. She is wearing a dark top and holding a purple object in her hand.
     media: https://pic4.zhimg.com/80/v2-1e9d838b277c8f57d47a1933548eb0de_720w.jpg?source=1940ef5c
     page: https://ecywang.com/pic/%e4%b8%8a%e5%98%b4%e5%94%87%e8%96%84%e7%9a%84%e6%98%8e%e6%98%9f/
  5. WEAK — A young woman with long dark hair is pictured wearing a black top and a pearl necklace. The image includes the visible text "B612".
     media: https://img.yuerguanjia.com/topic/118/022/06/86a4bc3ed9814824be6add0e1215d487.jpg
     page: https://www.huaiyunguanjia.com/topic/searchtopic/58-%e6%b0%b4%e6%9e%9c%e7%9b%b8%e5%85%8b.html
- Tally: 0 STRONG, 1 USABLE, 4 WEAK, 0 OFF-LABEL. Five clean supports: NO — needs re-search with a tighter query (e.g. 特写/close-up) to replace WEAK/OFF-LABEL.

## 4. 嘴角上扬 — NEW folk-label item
- Geometry: 嘴角位置自然向上，静止也像在笑。 Confused with: 微笑表情. Tell apart: 静止照嘴角也要上扬，笑起来的嘴角不算
- Candidates (query: “嘴角上扬 真人”, 2026-12-02):
  1. USABLE — A close-up portrait of a smiling man with a red arrow pointing to the corner of his mouth. The image shows a young East Asian man from the shoulders up against a plain light gray background, wearing a
     media: https://5b0988e595225.cdn.sohucs.com/q_70,c_zoom,w_640/images/20181204/fde13f91f52b49c7ad5a961cd7621b7a.jpg
     page: https://ecywang.com/pic/%e5%98%b4%e8%a7%92%e4%b8%8a%e6%89%ac%e7%9a%84%e4%ba%ba%e7%9a%84%e9%9d%a2%e7%9b%b8/
  2. WEAK — A group of diverse adults, including a blonde woman in the foreground, are smiling and laughing together in a bright setting.
     media: http://www.kaiwind.com/resources/kaiwind/image/2020/05/23/1172183_700x700.png
     page: https://www.kaiwind.com/n1790/c307688/content.html
  3. USABLE — A close-up shot shows a person's mouth with their tongue slightly out, and a finger gently touching the side of their lip.
     media: https://assets.xiaobee.top/Uploads/newsallpic/2025-01-11/kco31533469.webp
     page: https://xiaobee.top/artdetail/kuixiaoyexizixiangnannvhollyhock167P-5/
  4. USABLE — A close-up shot focuses on a person's mouth, which is open in a wide smile, framed by long, flowing brown hair.
     media: http://tva1.sinaimg.com/mw690/e979b879ly1ftum58yr8mj20g40mstic.jpg
     page: None
  5. USABLE — A close-up selfie of a young woman making a playful, sexually suggestive face by sticking out her tongue and pointing to her cheek. The woman has long straight black hair with bangs, wearing reddish-b
     media: https://tx-free-imgs2.acfun.cn/bs2/acfun-image/68396826_b87aac65731542e3a4bb5f290ee2c89e.png
     page: https://eo-oraclejp.xuehua.eu.org/v/ac36526296
- Tally: 0 STRONG, 4 USABLE, 1 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.

## 5. 唇珠 — NEW folk-label item
- Geometry: 上唇中央一颗小珠，唇峰明显。 Confused with: 唇钉/穿孔. Tell apart: 唇珠是唇本身的形状；唇钉是饰品，搜图结果多为穿孔照，全部 OFF-LABEL
- Candidates (query: “唇珠 嘴唇 特写”, 2026-12-02):
  1. OFF-LABEL — A tightly cropped, high-gloss close-up of a person's mouth showcases lip and facial piercings with the tongue extended, functioning as a stylized, slightly provocative self-expression or beauty post. 
     media: https://i.pinimg.com/originals/ea/78/92/ea78923a2c03589c5db97710f14bb5d4.jpg
     page: None
  2. OFF-LABEL — A tight close-up photograph focuses on a person's lower face, showing glossy, naturally pink lips that are slightly parted, with the upper teeth visible. The lower lip is pierced in two places: one ve
     media: https://www.piercebling.com/wp-content/uploads/2026/06/O1CN01XMjbAm1sweMKV995d_2208253935831-0-cib-600x600.jpg
     page: https://www.piercebling.com/product-detail/dragon-claw-pointed-titanium-steel-lip_448978.html
  3. OFF-LABEL — A close-up photograph of a person's mouth with an open lip, a tongue piercing visible. The image shows a tight frame centered on glossy, pinkish-red lips slightly parted to reveal the upper front teet
     media: https://i.pinimg.com/736x/18/fd/2e/18fd2e277ff8e5334ee1665367bc1515.jpg
     page: https://www.pinterest.ph/sharondigiorgi/piercings/
  4. OFF-LABEL — A tight close-up of a person's mouth with glossy pink lips and the tongue slightly extended, showcasing decorative dental jewelry. The image focuses entirely on the lower half of a face, cropped from 
     media: https://imggets-1253952653.cos.na-siliconvalley.myqcloud.com/20240821/2012/1724232744565590_2012.jpg
     page: None
  5. OFF-LABEL — An extreme close-up focuses on a person's lower face, showing glossy pink lips slightly parted with the tongue visible between them. The upper lip is shiny with gloss, highlighting its natural texture
     media: https://www.jewelatlas.com/wp-content/uploads/2026/06/O1CN018LhOBR1IZueLo2G8u_2219047250908-0-cib-768x768.jpg
     page: https://www.jewelatlas.com/products/14g-316l-surgical-steel-pink-acrylic-labret-stud-lip-piercing/
- Tally: 0 STRONG, 0 USABLE, 0 WEAK, 5 OFF-LABEL. Five clean supports: NO — needs re-search with a tighter query (e.g. 特写/close-up) to replace WEAK/OFF-LABEL.
