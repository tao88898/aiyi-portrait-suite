# ROUND 2 REDO — Batch 6: hands / legs / skin texture with image support (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only, viewed via search results (user rule: 只看、不下载，看完就记，不留图).
- Method: same as Batch 1/2 — one detail at a time, search engine per detail, 5 candidates per detail; purpose is recognition (认得出来、分得清), NOT proof. Grading per image: STRONG = tight close-up, real person, label matches; USABLE = shows the feature with a confounder noted; WEAK = portrait/headshot/illustration, geometry not readable; OFF-LABEL = actually a different subject — contrast/warning only, NEVER counted as support.
- Login-walled sites: dropped/ignored, not chased. Only sites that opened were used.
- Scope: FIVE labels — 手指修长, 手背静脉, 脚踝, 小腿线条, 皮肤毛孔. Cross-ref: round3-detail-hand-leg-verification.md (H1–H10, L1–L8: VERIFIED 13 / CONTRADICTED 2 / UNTESTED 3 — H7, H10, L2 untested, stay proposals), round2-detail-skin-body.md. Hand/leg lists were anatomy-only; these photos are the first real-person photo对照 for those rows — see the A-vs-B notes per item. Skin texture per part (皱纹、肌理、光泽、毛孔、青筋、暗纹、汗毛) is covered in Round 3 skin-texture protocol (round3-skin-texture-protocol.md); this batch supplies the photo candidates for it.
- This batch does NOT claim Round 2 passed on its own. Per the user's corrected pass standard (2026-12-02 19:52, recorded in MEMORY.md): face-shape 757/1000 frozen, image search complete = Round 2 passed, then directly into Round 3. This file is part of that image-search completion.

## A-vs-B discriminator

| Label | Geometry to read off a photo | Confused with | Tell them apart by |
|---|---|---|---|
| 手指修长 | 手指长而细，指节分明 | 短粗手指 | 看手指长度与手掌的比例 |
| 手背静脉 | 手背青筋明显，静脉凸起 | 手掌静脉 | 手背静脉在手背，手掌几乎无表面静脉（H4） |
| 脚踝 | 脚踝骨清晰，踝部线条 | 小腿 | 看踝骨（内外踝）的形状和位置 |
| 小腿线条 | 小腿肌肉线条，胫骨前缘 | 大腿 | 看小腿肚、跟腱、胫骨的线条 |
| 皮肤毛孔 | 毛孔可见，皮肤纹理真实 | 磨皮皮肤 | 毛孔是真实皮肤的标志，磨皮后毛孔消失 |

## 1. 手指修长 — NEW folk-label item
- Geometry: 手指长、细，指节分明，手掌比例协调。注意：本次返回多为美甲照，手指被美甲/饰品干扰，记为 USABLE 且注明。 Confused with: 短粗手指. Tell apart: 看手指与手掌的比例，不是看指甲
- Candidates (query: “手指修长 手部特写”, 2026-12-02):
  1. USABLE — A close-up beauty shot of a person's right hand resting on white fabric, showcasing an elaborate manicure and skin embellishment. The hand is positioned palm-down with fingers slightly spread against 
     media: https://pepnails.com/cdn/shop/files/MG_2400_720x.jpg?v=1765799929
     page: http://pepnails.com
  2. USABLE — This is a close-up beauty shot showcasing a freshly manicured hand against a plain background. The image centers on a person's left hand, positioned with fingers slightly spread and the thumb relaxed 
     media: https://img.alicdn.com/bao/uploaded/i2/1013768566/O1CN015m8Dfa2D9Hlzg49Nt_!!1013768566.jpg
     page: None
  3. USABLE — A close-up shot of a person's left hand displaying a fresh manicure, centered as a beauty showcase. The hand is positioned in the foreground, palm facing slightly inward, with fingers gently spread to
     media: https://www.tirnakcim.net/foto/153b82a2-6ebf-4f35-ab49-86885591b39b?w=400
     page: http://www.tirnakcim.net/?ilce=Maltepe&n=72
  4. USABLE — A close-up shot showcases a person's hand with extremely long, sharp, stiletto-shaped red nails, displayed prominently in the foreground. The hand appears relaxed, with fingers slightly spread, and a 
     media: https://www.diydiscovers.papaganlar.net/wp-content/uploads/2024/05/9efef81497a8e6cc9e19c0083033ddbb-450x800.jpg
     page: https://www.diydiscovers.papaganlar.net/?p=42520
  5. USABLE — A close-up photograph showcases a person's left hand displaying elaborate manicure and jewelry against an outdoor garden backdrop. The image focuses tightly on the hand from wrist to fingertips, with 
     media: https://cdn1.treatwell.net/images/view/v2.i9711460.w1280.h800.x2C14878E/
     page: None
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.

## 2. 手背静脉 — NEW folk-label item
- Geometry: 手背静脉明显，青筋凸起；握拳时更明显。H4 对照：手背静脉属正常，手掌有静脉 = H4 fail。 Confused with: 手掌静脉. Tell apart: 手背 vs 手掌：手掌几乎无表面静脉
- Candidates (query: “手背静脉 真人”, 2026-12-02):
  1. USABLE — A close-up photograph shows a clenched human fist against a plain, light-colored tiled background. The hand is positioned with the back facing upward, revealing prominent veins on the dorsal surface o
     media: https://picn.huitu.com/pic/20190909/20190909213412843900_0.jpg
     page: https://www.huitu.com/newmedia/detail/20161123/205143162900.html
  2. USABLE — A close-up photograph shows the dorsal side of a person's clenched fist and lower forearm resting on a bright pink fabric surface, used to illustrate the visible anatomy of hand veins. The skin is lig
     media: https://p3-search.byteimg.com/img/tos-cn-i-qvj2lq49k0/08718dadc95045e08a1d5405dba617e5~cs.jpeg
     page: https://tsearch.toutiaoapi.com/search?pd=synthesis&keyword=%E6%89%8B%E8%87%82%E9%9D%99%E8%84%89%E8%A1%80%E7%AE%A1%E5%9C%A8%E5%93%AA%E4%B8%AA%E4%BD%8D%E7%BD%AE%E5%9B%BE%E7%89%87&source=related_search&aid=1455&search_json=%7B%22from_query%22%3A%22%E6%89%8B%E8%87%82%E8%83%8C%E9%9D%A2%E8%A1%80%E7%AE%A1%E7%A4%BA%E6%84%8F%E5%9B%BE%22%2C%22__logExtra__%22%3A%7B%22original_source%22%3A%22search_subtab_switch%22%7D%7D
  3. USABLE — The post is a tight close-up photograph emphasizing the prominent, raised veins on the back of an aging person's hand and wrist, using a red circle to draw the viewer's eye directly to the vascular pr
     media: https://www.lamha.news/UploadCache/libfiles/7/6/600x338o/192.jpg
     page: None
  4. USABLE — A close-up photograph of the back of a human hand with prominent veins. The image shows the dorsal side of a light-skinned hand, likely an adult male, with fingers slightly spread and the thumb visibl
     media: https://imgs.wantubizhi.com/img/A1A61BAA66193547F3A6DD7D8EE527E9CC0A73EE9BC837C424786C6B210406FB432D949849E10CD29E664D1384AEE34D78DB510FD84B12F875422D911F0D3A26A42CA14B78980073943380E9173D3A8B7232B355D77B2A5DCB7548A5705DF238
     page: None
  5. USABLE — A close-up photograph of a person's left hand and wrist resting on a wooden surface, highlighting prominent blue veins visible under the skin. The image is the central visual element, showing the dors
     media: https://en.healthblog.top/wp-content/uploads/sites/14/2026/04/cf-1775141353673.jpg
     page: https://en.healthblog.top/why-are-the-veins-on-your-hands-becoming-so-visible-exploring-common-causes-and-helpful-insights/
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.

## 3. 脚踝 — NEW folk-label item
- Geometry: 脚踝骨（内外踝）清晰，踝部皮肤薄、骨感。注意：本次返回混有绳索/插画等 OFF-LABEL，需重搜 “脚踝 骨” 替换。 Confused with: 小腿. Tell apart: 看踝骨形状，不是看小腿肌肉
- Candidates (query: “脚踝 特写”, 2026-12-02):
  1. USABLE — A close-up photograph shows a person's lower leg and ankle bound with rope, presented as a fetish or bondage-themed image. The frame centers on the ankle area where multiple wraps of beige-colored rop
     media: https://cdn0.zkwsm.com/2026/08/3-7-1787678002-768x1024.jpg
     page: https://www.zkwsm.com/%e5%a2%a8%e7%bb%bf%e8%89%b2%e7%be%8e%e7%94%b2%e4%b8%9d%e8%a2%9c%e6%90%ad%e9%85%8d%e7%94%b5%e5%87%bb%e4%bd%93%e9%aa%8c/
  2. USABLE — A stylized digital illustration of a woman's lower legs and feet, presented as a close-up fetish-focused image emphasizing sheer hosiery. The artwork shows two pale legs against a plain white backgrou
     media: https://gengtu.net/image/memes/dd/42/0c/0a/dd420c0a31ffe2b68f41bc5abc352b76.jpeg/c
     page: https://gengtu.net/memes/white-ribbed-crew-socks/
  3. WEAK — 
     media: https://www.hanfuge.com/wp-content/uploads/2026/09/qiaotou-foot-closeup.png
     page: https://www.hanfuge.com/460.html
  4. USABLE — A close-up artistic photograph focuses on a person's bare lower legs and feet positioned over water, emphasizing fetishistic foot imagery with decorative elements. The frame shows two pale legs from t
     media: https://tu.hggard.com/_data/i/upload/2026/07/15/20260715113626-c5acddfa-la.jpg
     page: https://tu.gmgard.moe/index.php?/category/5/start-840&display=large
  5. WEAK — A studio fashion-athletic portrait of a woman posing against a plain white wall, presenting athletic wear in a stylized, model-like stance. The subject is an East Asian woman with long dark hair pulle
     media: https://p0.ssl.img.360kuai.com/dmfd/__60/t11508c75c861f3aa915a7c049a.webp
     page: https://www.360kuai.com/pc/detail?url=http%3A%2F%2Fzm.news.so.com%2F210c668bf0b1be8a090aea498fc3ef8d&check=6a86cb536df916f2&ctype=gallery&uid=8a08403fee144db4a430e99ad67bc20e&sign=360_418ef492&ucheck=f6a794e295e70e5b61a6471cba8ced28&market=pc_def&stype=portal&tj_cmode=pclook&v=1&sv=4&tj_sid=28479a4a548374a0da727a4207747353&hsid=d3209c1ff0ed7d01c173f5cedfec6fde&scene=3&refer_scene=354&tj_url=90288011bd4025fb4&nsid=28fc48e9f12a563aa8f695f07aba8a9d
- Tally: 0 STRONG, 3 USABLE, 2 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.

## 4. 小腿线条 — NEW folk-label item
- Geometry: 小腿肚、跟腱、胫骨前缘的线条；120mm 跟时小腿缩短、跟腱绷紧（方向性，未量出 120mm 数值，不编数）。 Confused with: 大腿. Tell apart: 看小腿段，不是大腿
- Candidates (query: “小腿线条 真人”, 2026-12-02):
  1. USABLE — A studio close-up shows a person's bare legs and feet posed against a plain white background, cropped from the mid-thigh down with no torso, head, or surrounding environment visible. The image present
     media: https://pic.nximg.cn/file/20210722/31794593_195712724126_2.jpg
     page: https://www.nipic.cn/show/36343780.html
  2. USABLE — A close-up photograph of a woman's bare legs against a plain white background, presented as an illustration for how to make legs thinner. The image shows the lower half of a person from just below the
     media: https://www.zhengxing6.com/uploads/allimg/220616/121AK2c-0.png
     page: http://www.zhengxing6.com/shoudatui/119642.html
  3. WEAK — A cropped black-and-white photograph shows the lower body of a nude person from the upper thighs down to the feet, posed against a plain light background. The legs are crossed at the ankles and bent a
     media: https://pic.nximg.cn/2007-10-16/20071016154125401_2.jpg
     page: None
  4. USABLE — A tight close-up shot focuses entirely on a person's bare lower legs and feet resting on a dark gray surface. The legs are slender, with visible tendons and veins on the tops of the feet and around th
     media: https://pic.imgdb.cn/item/6741483dd29ded1a8c93d0d0.jpg
     page: https://www.tujipai.com/17197.html
  5. WEAK — A person is standing, showcasing their bare legs and feet while wearing dark shorts. A wooden shelf unit with printed materials is visible in the background.
     media: http://i.ooniu.com/i/1/2454460702/1226369746/253.jpg
     page: http://www.ooniu.com/z/1321947.html
- Tally: 0 STRONG, 3 USABLE, 2 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.

## 5. 皮肤毛孔 — NEW folk-label item
- Geometry: 毛孔、黑头、皮肤纹理在特写下可见；鼻翼/面颊毛孔最大。真实皮肤的标志，磨皮后消失。 Confused with: 磨皮/塑料皮肤. Tell apart: 毛孔可见 = 真实纹理；无毛孔 = 磨皮
- Candidates (query: “皮肤毛孔 特写”, 2026-12-02):
  1. USABLE — A tight close-up photograph of a person's face focuses on skin texture, specifically visible pores. The image shows the lower half of the eyes, nose, cheeks, and mouth in extreme detail. The subject's
     media: https://pic.rmb.bdstatic.com/bjh/events/9b03049bbfa655309485bb34c4dd5fff8322.jpeg@h_1280
     page: http://m.weiyujianbao.cn/jewelry4116371/
  2. USABLE — An extreme close-up photograph of a human nose focuses entirely on skin texture, enlarged pores, and blackheads. The frame is filled by the bridge, tip, and side of the nose, showing light-toned skin 
     media: https://sns-web-i10.rednotecdn.com/202608290040/6477455b3c8dae02a665f68f87051eb0/1040g2sg32239b3ui74k05ngchong95e0ocevro0!nc_n_webp_mw_1
     page: https://www.rednote.com/user/profile/5e0c8e2f00000000010095c0?channel_type=web_note_detail_r10&xsec_token=AB_AK-CVK24iSmuMD92NqoHs0J1vNHcW8wP_K_pAl92h4%3D&xsec_source=pc_comment
  3. USABLE — A clinical extreme close-up of a human nose and surrounding skin showing numerous blackheads and enlarged pores. The image fills the frame with the tip and sides of the nose, capturing the texture of 
     media: https://img01.yilianmeiti.com/project/sucai/6964/1572415881609_2089_43.jpg
     page: https://www.jinnongwang.net/article/180783.html
  4. USABLE — A close-up photograph shows the lower half of a person's face, focusing on the cheek and jaw area with visible enlarged pores. The image is a tight crop from the nose to the chin, showing light skin w
     media: http://i.ooniu.com/i/1/2737723744/402402917/253.jpg
     page: http://www.ooniu.com/z/8921471.html
  5. USABLE — A close-up clinical photograph of a person's nose and adjacent cheek area, illustrating enlarged pores and blackheads. The image fills the frame with skin texture, showing the right side of the nose i
     media: https://i1.wishlove.cc/imgs/sh/life/2021/01/04/160973278735969710_620_1000.PNG
     page: https://wishlove.cc/s/9zMAP9qz.html
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL. Usable as recognition support; re-check against A before use.
