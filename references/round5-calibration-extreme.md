# Round 5 — 真人校准 + 极端情况（第 3–4 项，2026-12-02）

理论学习阶段，**不作图**。只写文字校准清单与极端规则，不生成、不下载图片。
文件：`~/workspace/custom-skills/realistic-stiletto-heels/references/round5-calibration-extreme.md`

## §0 锚点、死底线与判定标准（本轮沿用，不改）

### §0.1 锚点 A（只用文字特征描述，不引用用户原图路径/内容）

模型名：爱意。素颜；长直黑发；肤色白；棕色大眼；直鼻；薄唇；
右眉上方有一颗小痣；鹅蛋脸、脸型偏长、下巴尖、颧骨不高。
**脸 ≥95% 不漂移。核对只与原图 A 并排比**（同比例、不翻转），
不与上一张生成图比，不与审美标准（脸型三庭五眼等）比。
F1–F8 任一失败打回；F15 盲测（原话问“是同一个人吗？”并逐字记录答案）；
脸高 < 画幅高约 10% 时为“无法核验”= 打回，不是过关。
F1 脸型、F2 眼距眼形、F3 眉、F4 鼻、F5 唇/嘴、F6 下巴下颌线、F7 耳、F8 痣/斑点
（定义与打分法见 `round3-detail-measurement.md` M1；F9–F15 见 M1.3–M1.4）。

### §0.2 鞋死底线（默认鞋，全轮通用）

默认鞋 = **黑漆皮、尖头、鱼嘴露趾（只露脚趾尖）、细跟 ≥120mm（EU 37/38 量）、
红底（仅沿底边一条细红线、从头到尾连续）、无防水台（0mm）、跟四面全黑**
（跟身约 5mm 粗、跟尖为另配的小黑橡胶帽约 5mm 宽、跟在后跟杯正下方、直而不弯、
微向后倾；鞋面深弯弧线、亮面漆皮单条干净高光；内里浅色皮面）。
凡出现粗跟、弯跟、跟发红、红底缺失/断开/上鞋面/上跟身、有防水台、
鱼嘴露 2–3 个脚趾尖或 0 个脚趾，均为鞋失败，打回。

### §0.3 数字诚实规则

- 毫米数、阈值**量不出的如实记为 [UNMEASURED]，不编数**。
  本轮校准全部毫米数均为 [UNMEASURED]（未对 A 做实测），只做文字比对。
- ArcFace 阈值**未定**：0.28 / 0.30 / 0.40 / 0.6 / 0.75–0.85 / ≥0.90 互冲突
  （见 `round3-detail-measurement.md` M5），**不要编造 0.95**。
  本轮不用任何 ArcFace 数值作判定；判定只用 F1–F8 目视并排比 + F15 盲测。
- 角度分界、视频漂移率、肤色按部位深浅梯度数值均为 [UNMEASURED]；
  唯一引用的角度数字是 yaw >15° 时配对比对至少低 0.05 [SINGLE-SOURCE]（M2.2），
  它是警告不是分界线、不是过关线。

## §1 方法与来源

- 方法：用 `/opt/hatch/bin/image-search` 按文字特征搜公开图片，
  **只记 URL 链接，不下载图片**；每细节 5 张。
- 只用能打开的网站：**登录墙直接去掉、忽略**。本轮排除：
  Patreon 帖子页（登录墙，token 链接已过期）、带 token 的 etalenta 图片链接
  （token 已打码/会过期，不可作 durable 引用）、Shutterstock 记为“页面链接、
  非图片直链”（见 A10/A12 标注）。
- 诚实分级（沿用 Round 2/3 做法）：`支撑` = 图中特征与 A 该项一致，可作认读对照；
  `对照/离标` = 图中某处与目标不一致，仅作“认得出这不是目标”的反例，
  **永不计为支撑**；`AI 疑似` = 文件名/来源显示疑似 AI 生成，不作真人支撑。
- 校准对照方法（每项通用）：A 与 B 并排、同比例、不翻转；
  先在 A 的 ≥2 张真人照片之间看该项的 A↔A 自然变化范围（单张 A 时该项记 Uncertain），
  再看 B 是否落在该范围内；超出范围 = Drift，见各项目“Drift from A”栏。
  皮肤另按 `round3-skin-texture-protocol.md` 七维（皱纹、肌理、光泽、毛孔、青筋、暗纹、汗毛）
  分部位逐项看。

---

## 任务 A — 真人校准清单（13 项 × 每项 5 张图）

每项格式：What（A 的该项是什么）/ Normal variation（A 真人照片内允许的自然变化）/
Drift from A（超出自然变化即漂移，打回方向）/ Check against A（怎么核对）/ 图片支撑 5 张。

### A1 脸型（F1）

- **What：** 鹅蛋脸、脸型偏长、下巴尖、颧骨不高；下颌线收紧、无双下巴。
- **Normal variation：** 镜头距离/角度造成的轻微长短感；表情放松时下颌线略松；
  发型遮挡两侧时脸显窄——以上只在同角度 A↔A 对比中出现才算自然变化。
- **Drift from A：** 脸变圆、变短、变宽；下巴变圆/变短/变钝；颧骨变宽变高；
  下颌被“美化”收窄成 V 形过度。任一出现 = F1 失败，打回。
- **Check against A：** 正面 + 微侧面各并排比一次；量下巴尖度与颧骨宽度时
  只比 A，不比标准脸型；脸高 <10% 时不判，先放大裁切再判。
- **图片支撑（5 张，第二批搜图；第一批 5 张为脸型示意图/油画/插画，已排除、不计）：**
  1. https://dessertrecipester.com/wp-content/uploads/2026/05/effortless-natural-makeup-enhance-your-beauty-not-hide-it-1778747878341.webp
  2. https://plugins-media.makeupar.com/smb/blog/post/2026-03-06/webp_cd5f9d75-f605-4776-80e7-e0da7fc3801c.jpg
  3. https://www.twssc.org/wp-content/uploads/2024/11/up-close-face-shots-beautful-woman-4-768x512.jpg
  4. http://esthetique-tremoille.com/app/uploads/2022/09/vignette-ovale-visage-tremoille-paris.jpg
  5. https://www.prettyyourworld.com/images/oval-face-real-woman.jpg

### A2 眼睛（F2）

- **What：** 棕色大眼、杏仁形；双眼皮褶、内外眼角角度固定；眼白干净、无美瞳感。
- **Normal variation：** 光线强弱致瞳孔大小变化；视线方向致眼白露出量变化；
  眨眼/半闭时眼形暂变——以上不作漂移，只在同视线方向比。
- **Drift from A：** 眼睛放大、变圆、对称化；眼距拉宽/收窄；眼角上扬/下垂改变；
  虹膜颜色变浅/变灰/变绿；双眼皮变宽变深。任一出现 = F2 失败，打回。
- **Check against A：** 眼睛特写裁切并排比；比眼距（约为一只眼宽的量级关系只作相对看，
  毫米数 [UNMEASURED]）、比眼角角度与虹膜棕色；左右眼不对称要保留，不许“修正”对称。
- **图片支撑（5 张）：**
  1. https://static.vecteezy.com/system/resources/thumbnails/054/010/849/small/a-close-up-of-a-woman-s-face-with-brown-eyes-photo.jpg
  2. https://cloudfront.slrlounge.com/wp-content/uploads/2017/01/DSC_1510-2-4-W2-crop-smpl-Screen-Crvs.jpg
  3. https://images.pexels.com/photos/13156200/pexels-photo-13156200.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940
  4. https://www.theodysseyonline.com/media-library/image.jpg?id=56015020&width=980&quality=50
  5. https://myvision.org/wp-content/uploads/2022/07/brown-eyes.jpg

### A3 鼻子（F4）

- **What：** 直鼻；鼻梁直、鼻尖形状固定、鼻翼宽度固定；鼻长与脸长比例固定。
- **Normal variation：** 侧面光致鼻梁高光强弱变化；微侧面时鼻尖投影略变；
  呼吸/表情致鼻翼极轻微张合。
- **Drift from A：** 鼻子变小变窄（最常见“美化”漂移）；鼻梁变弯/驼峰/塌；
  鼻尖变尖变翘或变圆变大；鼻孔形状/宽度改变。任一出现 = F4 失败，打回。
- **Check against A：** 正面比鼻翼宽、侧面比鼻梁直度与鼻尖；必须同角度比
  （正面 A 只比正面 B，侧面 A 只比侧面 B）；侧面无参照时不判该角，记“角度不在参照集”。
- **图片支撑（5 张；第 5 张为水彩画，仅作轮廓对照、不作真人支撑）：**
  1. https://d2xsxph8kpxj0f.cloudfront.net/310519663673435086/nCqiRFMPK8ghDXBXrckKyT/wellness_face_1-aaHKfzpUWWxReFCLGRKRQE.webp
  2. https://www.dr-roger.fr/assets/img/page/93/large/fr/rhinoplastie-medicale-limoges.webp
  3. https://www.rockmoreplasticsurgery.com/content/uploads/2025/12/Blog-Image-How-Much-Does-Rhinoplasty-Cost-in-Albany-1024x536.jpg
  4. https://www.datocms-assets.com/106672/1698075307-rhinoplasty.jpg?auto=format
  5. https://avatars.mds.yandex.net/get-shedevrum/20640003/img_492fb5e28d9b11f19a1816a68bca2d39/orig

### A4 嘴（F5）

- **What：** 薄唇；上唇略薄于下唇；唇峰（Cupid's bow）形状固定；嘴宽固定；
  中性表情时嘴闭合、嘴角放松。
- **Normal variation：** 唇色随光/血色轻变；说话/微笑阶段嘴形暂变（属表情测试，不属身份测试）；
  唇纹深浅随干燥程度轻变。
- **Drift from A：** 唇变厚变满；嘴变宽/变窄；唇峰被抹平或夸大；嘴角上扬成固定微笑；
  下唇比例反转。任一出现 = F5 失败，打回。
- **Check against A：** 嘴部特写裁切并排比；只在中性闭嘴表情下判身份，
  笑/说话帧另按视频换姿势规则抽帧判（见 §3 B4）；唇厚毫米数 [UNMEASURED]。
- **图片支撑（5 张）：**
  1. https://pbs.twimg.com/media/D8GFgDtWwAMVtjh.jpg
  2. https://media.baamboozle.com/uploads/images/114277/1630577905_315414.jpeg
  3. https://drajanielliassis.com.br/wp-content/uploads/2026/01/labial_1x.webp
  4. https://i.f1g.fr/media/madame/1000x/sites/default/files/img/2017/07/backstage-defile-af-vandevorst-automne-hiver-2017-2018-paris-coulisses-17.jpg
  5. https://www.laskinmd.com/wp-content/uploads/2018/05/thin-lips.jpg

### A5 眉（F3）

- **What：** 自然眉形；眉毛粗细、眉峰位置、眉高固定；左右眉不对称保留
  （一边略高是本人特征，不许修对称）。
- **Normal variation：** 光线致眉色深浅轻变；眉毛毛流方向随梳理轻变；
  表情致一侧眉略抬。
- **Drift from A：** 眉形改平/改弯/改挑；眉变粗变浓或变细变淡；眉峰移位；
  左右眉被对称化；眉距改变。任一出现 = F3 失败，打回。
- **Check against A：** 眉眼区裁切并排比；先定哪侧眉高，再比眉峰位置；
  痣在右眉上方，眉位一动痣位必跟著动——眉痣联动检查（见 A7）。
- **图片支撑（5 张）：**
  1. https://i.pinimg.com/originals/c6/4a/b7/c64ab7a11d825c5a13e33f9ae1e05e12.png
  2. https://static.hiamag.com/styles/312x462/public/2021-09/1%20%D8%A8%D9%84%D8%A3%D8%B3%D9%8A%D8%A9%20%D8%B7%D8%B1%D9%8A%D9%82%D8%A9%20%D8%AA%D9%83%D8%AB%D9%8A%D9%81%20%D8%A7%D9%84%D8%AD%D9%88%D8%A7%D8%AC%D8%A8%20%D8%B7%D8%A8%D9%8A%D8%B9%D9%8A%D8%A7%20%D8%A8%D8%A7%D8%B3%D8%AA%D8%AE%D8%AF%D8%A7%D9%85%20%D9%82%D8%B4%D9%88%D8%B1%20%D8%A7%D9%84%D9%84%D9%8A%D9%85%D9%88%D9%86%20%D9%88%D8%A7%D9%84%D8%A7%D9%84%D9%88%D9%81%D9%8A%D8%B1%D8%A7.jpg?h=82f92a78
  3. https://cdn.outrank.so/c20bac18-1ace-4c8a-9ef0-5b2232026454/4ff07737-c26d-4573-a960-9f69215777fd/how-to-edit-hair-in-pictures-natural-hair.jpg
  4. https://www.belledecouture.com/wp-content/uploads/2025/12/straight-eyebrows.png
  5. https://opulencemag.co.uk/wp-content/uploads/2023/07/Natural-Eyebrow-Shape-1024x481.jpg

### A6 耳（F7）

- **What：** 耳廓大小、形状、外翻程度固定；长直发常遮耳，耳可见时才判。
- **Normal variation：** 角度致耳显隐变化；头发遮挡量变化；光致耳廓阴影轻变。
- **Drift from A：** 耳被“修正”变小/贴合/对称化；耳廓结构画错（耳轮、对耳轮、耳垂错位）；
  无耳/多耳。出现 = F7 失败，打回。
- **Check against A：** **限制：A 若头发遮耳，F7 在 A 本身即为“无法核验”，
  永不为被遮住的 A 编造详细耳形**（M1.2 F7）；耳可见的 A 才比耳，
  不可见时该项记 Held，不判过关。
- **图片支撑（5 张，耳廓结构认读用）：**
  1. https://tokaiaesthetic.com/wp-content/uploads/2023/07/ear-closeup-1024x1024.jpg
  2. https://cdn.prod.website-files.com/6745a2274161df8af945841a/677b919eb2b7a9e0a47d33c4_1.png
  3. https://pub-30c9ec4cb83c4c57a7e58bf2d2d94871.r2.dev/2025/03/female-human-ear-without-accessory-and-hair.webp
  4. https://pbs.twimg.com/media/ErcjCBBXMAE0_W5.jpg
  5. https://symmetryclinic.es/wp-content/uploads/2023/06/vista-cercana-oido-mujer.webp

### A7 痣（F8）

- **What：** 右眉上方有一颗小痣；位置（右眉上方、眉上皮肤）、大小、颜色固定，
  是最强的身份锚点之一。
- **Normal variation：** 光线/妆容致痣显隐轻变；角度致痣与眉的相对投影轻变。
  痣本身大小颜色不随表情变。
- **Drift from A：** 痣消失；痣移到左眉/眉间/别处；痣变大变黑变多；新增别的痣/斑。
  任一出现 = F8 失败，打回。**翻转图痣换边即 F8 失败，不许翻回来“纠正”。**
- **Check against A：** 眉上区放大裁切并排比；左右必须显式核对；
  痣位用“右眉上方”文字定位，不编毫米坐标（[UNMEASURED]）。
- **图片支撑（5 张；第 4 张为眉间痣，位置离标，仅作位置对照）：**
  1. https://i2.ex-cdn.com/xahoi.com.vn/files/f1/news/2020/11/29/not-ruoi-2911-xahoi.com.vn-w420-h252.jpg
  2. https://ss-images.saostar.vn/2017/11/17/1798723/3.jpg
  3. https://image.popmama.com/post/20190221/arti-tahi-lalat-6-728443cf1d324e1565d25df3733c284c.jpg?tr=w-1200,f-webp,q-75&width=1200&format=webp&quality=75
  4. https://www.upsocl.com/wp-content/uploads/2026/06/2-80.avif
  5. https://gcs.tripi.vn/public-tripi/tripi-feed/img/480828YMh/anh-mo-ta.png

### A8 发际线（F11）

- **What：** 发际线形状固定；长直黑发；中分/分线侧固定；额头露出量固定；
  素颜、无美人尖夸大。
- **Normal variation：** 风/动作致碎发位置轻变；分线梳开程度轻变；光致发色黑亮程度轻变。
- **Drift from A：** 发际线升高/降低/变平/变尖；分线换边；发变棕/变卷/变短；
  额头露出量大变。任一出现 = F11 失败（记下并隔离变量重测；若同时带 F1/F3 漂移则按 F1/F3 打回）。
- **Check against A：** 额头发际区裁切并排比；头发不遮住痣时痣眉发三者联动核对。
- **图片支撑（5 张；仅作“长直黑发长度/直度”认读，不作身份支撑——图中人物与 A 不同人）：**
  1. https://hairaddicts.com/wp-content/uploads/sites/93/2019/01/slide-2.jpg
  2. https://es.placidway.com/cdn-cgi/image/quality=90,fit=contain,width=1200/images/article_thumb/1685524031Top-10-Hair-Transplant-Clinics-in-the-World.png
  3. https://ramacarepolyclinic.com/wp-content/uploads/2024/03/hair-growth-Benefits-scaled.jpg.webp
  4. https://img77.uenicdn.com/image/upload/v1692991613/business/ca37e148d6d14e519de35027a1b37ade.jpg
  5. https://aestheticshairrestoration.com/wp-content/uploads/2016/02/Black-woman-long-straight-hair.jpg

### A9 皮肤（F10，脸部皮肤）

- **What：** 肤色白、素颜；毛孔鼻/颊处较明显、额/下巴较细；T 区略亮于颊，
  颧骨柔光、下颌哑光；细绒毛只在近裁切侧光下可见；年轻脸静止时无表情纹。
- **Normal variation：** 光线方向致 T 区光泽强弱变化；日晒致面/手/足背渐变深于躯干
  （渐变，不是色块错位）；轻微泛红随温度/运动出现。
- **Drift from A：** 塑料磨皮（毛孔全无）、过度锐化；全脸均匀高光；
  脸比手/脚白出一个色阶且无光线理由（= 拼贴感）；肤色被提亮“变干净”。
  F10 失败按 §8 记打回（§0.1 与 §8 对 F10 打回地位的冲突仍开放，见 M1.3，记录时标注冲突）。
- **Check against A：** 脸部 100% 裁切看七维：毛孔、细纹、光泽、青筋、暗纹、汗毛、色调；
  跨部位比色调（脸 vs 手 vs 脚，同光下应为同一人同一底色加晒痕渐变）。
  毛孔大小、汗毛密度数值 [UNMEASURED]，不写入提示词作精确毫米数。
- **图片支撑（5 张；第 4–5 张文件名含 ChatGPT_Image，疑似 AI 生成，仅作纹理对照、不作真人支撑）：**
  1. https://www.puravidamedspa.com/_astro/oily_skin_enlarged_pores_5_8a13ebd4fd_ZIl5az.webp
  2. https://res.cloudinary.com/stills-website/image/private/t_2xl,f_auto/v1/files/images/9fe83e6b-7e5b-47ca-b6ca-6bca229348a2.jpg
  3. https://myezbeauty.com/wp-content/uploads/2026/08/enlarged-pores-featured-image.webp
  4. https://femmekin.com/cdn/shop/files/ChatGPT_Image_Apr_27_2026_10_28_41_PM.png?v=1777344315&width=832
  5. https://cdn.shopify.com/s/files/1/0987/6537/3814/files/ChatGPT_Image_18_mag_2026_17_45_29-2.png?v=1779119596&width=570

### A10 手（H1–H10）

- **What：** 手指修长、指节比例固定；手背皮肤薄可滑动、掌心皮肤厚系牢；
  全部较大静脉在手背，掌心几乎无表面静脉；指甲短、自然、无夸张甲形；
  惯用手略大/静脉略显/茧略多，双手不是镜像克隆。
- **Normal variation：** 握姿致指节皱纹深浅变化；温度致静脉显隐变化；
  左右手大小/静脉轻微不对称。
- **Drift from A：** 手指多/少/顺序错/长短错；指节皱纹缺失或错位；
  掌心出现静脉；手背/掌心皮肤质地互换；指甲变形/多甲；双手画成镜像克隆。
  H1–H5 任一失败 = 打回（§8）。
- **Check against A：** 手部细节裁切、大到能数清手指才判；数不清 = 无法核验 = 打回；
  先定 H 行（H1 手指数 → H4 静脉位置）再定修复，不许凭印象修。
- **图片支撑（5 张；第 1 张为 Shutterstock 页面链接、非图片直链，仅作来源记录）：**
  1. https://www.shutterstock.com/image-photo/2457191175
  2. https://cdn.prod.website-files.com/65573cb23ea1835cc68d9a51/6865304638607ab3a2f61194_raikhan_ph_simone%20passeri_7-min.jpg
  3. https://cdn.syngency.com/681/models/412096/galleries/763608/large/15847727.jpg?1647634560
  4. http://www.greens-modelagentur.de/models/big1080/FayN0_2030_04.jpg
  5. https://i.pinimg.com/originals/a9/a8/63/a9a863a098932b65529d64d2eb610f59.jpg

### A11 脚 / 鞋内脚（T1–T15）

- **What：** 足背皮肤薄约 2mm（方位值，非 A 实测）、可移动、静脉常可见；
  足底厚 4–5mm、无毛、无表面静脉；横纹锚定于跖趾/趾间关节；
  尖头鞋内脚趾并拢、无均匀间隙；鱼嘴只露脚趾尖；左右脚不同、不是镜像克隆；
  鞋见 §0.2 死底线。
- **Normal variation：** 负重致足背静脉显隐、鱼嘴缘/后跟杯/趾节上轻微泛红；
  行走相位致足弓/跟腱张弛变化；左右脚趾长短本就不对称。
- **Drift from A：** 脚趾多/少/顺序错；鱼嘴露 0 个或 2–3 个脚趾尖；
  脚趾间出现均匀间隙；足底出现静脉/毛发；鞋跟变粗/变弯/发红；
  红底缺失/断开/上鞋面；出现防水台。T1–T5 任一失败 = 打回；T8 皮肤纹理失败按 §8 打回。
- **Check against A：** 足/鞋细节裁切（85–135mm、约 1m、踝高视角，§7 规则 6）；
  先数脚趾、再看鱼嘴、再看跟、再看红底、最后看皮肤纹理行。
- **图片支撑（5 张；全部 5 张图中的鞋均带防水台，与目标鞋“无防水台”不符——
  仅作尖头/鱼嘴/细跟/红底形状对照，防水台一项为离标反例，永不作目标模板）：**
  1. https://i.pinimg.com/originals/6a/52/a9/6a52a93b3e494629809f890cd1bcc402.jpg
  2. https://i.pinimg.com/736x/9c/84/79/9c8479697c72a15f10782907b1036887.jpg
  3. https://i.pinimg.com/originals/38/2f/61/382f618dc2867f67f79c0da22526f923.jpg
  4. https://i.pinimg.com/736x/a9/72/19/a9721973d3bf54804d4df003d88a2d5b.jpg
  5. https://cdn.media.amplience.net/i/frasersdev/23002603_o_a2?fmt=auto&upscale=true&w=1536&h=1536&v=20251210163555&sm=scaleFit&$h-ttl$

### A12 腿（L1–L8）

- **What：** 胫前皮肤薄贴骨、小腿较厚；大隐静脉沿腿内侧、小隐静脉在小腿后/踝后，
  为淡蓝蜿蜒细线、不是隆起紫网；膝纹只在屈膝时、踝前纹在跖屈时；
  120mm 跟时小腿 visibly 收短/收缩、跟腱按相位绷紧或放松、踝不在 90°。
- **Normal variation：** 光/温度致静脉显隐；站姿/行走相位致小腿肌形变化；
  袜口/裤袜带痕淡、横向、恰在带子位置。
- **Drift from A：** 腿变粗变细失真；静脉画成紫网/错位；膝/踝纹在伸直腿上出现；
  120mm 跟下小腿仍如平底般松弛、踝呈 90°；左右腿画成镜像克隆。
  120mm 生物力学百分比 [UNMEASURED]，不编数（G8）。
- **Check against A：** 全身裁切 100% 看；跨部位比色调（腿 vs 脚 vs 脸，同光）；
  腿纹只在屈曲帧判，不在伸直帧判。
- **图片支撑（5 张；第 4–5 张为 Shutterstock 页面链接、非图片直链，仅作来源记录；
  第 2 张图注称跟高约 10cm，低于 120mm 死底线，仅作腿形对照、不作鞋支撑）：**
  1. https://img.myloview.com/stickers/sexy-legs-700-11690677.jpg
  2. https://img.joomcdn.net/e2b97629d029cb52197093dd87b930bfbfb4cb02_original.jpeg
  3. https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/i/23c8e91c-f47e-46df-9641-b0f5f05e401b/dbgd6dg-18fda0a7-1c99-4ada-b239-169816698d51.jpg
  4. https://www.shutterstock.com/image-photo/2281930017
  5. https://www.shutterstock.com/image-photo/80926981

### A13 躯干 / 手臂（L1–L8，躯干行）

- **What：** 胸/臂内侧皮肤薄、背最厚；前臂可见静脉（头静脉/贵要静脉）、腹几乎无；
  颈纹源于屈曲、腰褶在坐/弯时、肘纹在屈肘时、平展放松的背无皱纹；
  毛孔胸/背大于臂；锁骨/肩/上胸较亮、腹/背较哑光；
  带/腰带压痕淡、横向、恰在带子位置。
- **Normal variation：** 呼吸/姿势致躯干褶皱出现/消失；光致锁骨高光强弱；
  日晒致躯干比面/手浅（渐变）。
- **Drift from A：** 躯干皮肤全脸式磨皮；静脉画到腹部；平展背出现皱纹；
  压痕位置与衣服带子对不上；躯干色调与脸/手脱节（拼贴感）。
- **Check against A：** 全身裁切 100% 看；只判画面内可见部位，不可见部位不判、不编；
  跨部位行一致性检查（脸亮手哑 = 融合失败，§8 X5）。
- **图片支撑（5 张；etalenta 带 token 链接已排除、不计）：**
  1. https://img.goodfon.com/wallpaper/nbig/9/9e/cute-model-person-53.webp
  2. https://legacy.freerangestock.com/sample/140945/beautiful-model-with-bare-shoulders-looking-at-camera.jpg
  3. https://dev4.sagapixel.net/wp-content/uploads/2024/11/natural-beauty-attractive-young-woman-with-bare-fa-2024-05-07-17-19-11-utc-e1732306111925-683x1024.jpg
  4. https://d39l2hkdp2esp1.cloudfront.net/img/photo/149532/149532_tt.jpg?20180806074028
  5. https://img4.r3-it.storage.cloud.it/uploads/3128034_l.jpg

---

## 任务 B — 极端情况（4 大类 × 4 小类 = 16 种）

通用守住规则（所有极端共用，先于各小类执行）：

1. **角度不在参照集 = 无法核验 = Held，不判过关、不判失败。**
   同进同出：正面 A 只验正面 B，三分面 A 只验三分面 B，侧面 A 只验侧面 B
   （M2）。无该角度参照时不评分 F1–F8，不许凭正面 A 目测侧面 B。
2. **脸 <10% 或脸被裁 = 无法核验 = 打回**（M1.1 第 3 条）；极端角度/姿势不是脸小的借口。
3. **一次只变一个变量。** 极端角度、极端光、极端姿势、换装、换背景不同时测；
   失败时只改一个变量重测（M1.1 第 5 条）。
4. **鞋在任何极端下都不松底线**（§0.2）：跟 ≥120mm、四面全黑、红底细线连续、
   无防水台、鱼嘴只露脚趾尖；光/角度致跟或红底“看不见”时记“无法核验”，不记过关。
5. **皮肤跨部位一致**：同一光下脸/手/脚/腿/躯干为同一底色 + 晒痕渐变；
   某一部位单独变亮/变塑即融合失败（§8 X5）。
6. **F15 盲测在极端下仍要做**，且 F15 通过永不 rescue F1–F8 失败（M1.4 第 4 条）。

每种格式：守住规则 / 失败模式 / 打回条件。

### B1 极端角度（4 种）

#### E-A1 仰拍低角度（相机低于眼平线、向上看）

- **守住规则：** 下巴/下颌线仍按 A 的尖下巴判，不因仰拍透视把下巴判成圆/双下巴；
  鼻孔、鼻尖在仰拍下可见度提高，但鼻梁直度、鼻翼宽度仍以同角度 A 为准；
  痣仍在右眉上方，不许因透视移位；发际线露出量以同角度 A 为准。
- **失败模式：** 下巴被透视拉长成“长脸”假漂移；鼻孔画大/鼻尖上翘；
  额头被压缩致发际线“升高”假象；脖子拉长致脸型判错。
- **打回条件：** 无仰拍参照 A 时记 Held；有参照时 F1/F4/F6 任一真漂移 = 打回；
  把透视变形当成身份漂移来“修脸”的，先补仰拍参照再判，不直接打回身份。

#### E-A2 俯拍高角度（相机高于眼平线、向下看）

- **守住规则：** 额头/发际线不因俯拍放大而判“发际线高”；眼睛不因俯拍显大而判 F2 放大；
  下巴在俯拍下显短是透视，不是 F1 变短；鞋在俯拍下跟显短是透视，
  跟长仍以侧面/鞋细节裁切核验，不以俯拍全景判跟高。
- **失败模式：** 眼睛被画成俯拍娃娃眼（放大 + 对称化）；下巴被削尖过度；
  鞋跟在俯拍下画成粗短跟；足背静脉在俯拍强光下消失成塑料面。
- **打回条件：** 无俯拍参照 A 时记 Held；有参照时 F1/F2/F5 任一真漂移 = 打回；
  跟在俯拍全景中无法核验时，须另附鞋细节裁切，否则鞋项记 Held。

#### E-A3 侧面 / 近侧面（一眼为主、鼻剪影）

- **守住规则：** 只判侧面可见项：鼻梁直度、鼻尖、下巴尖、唇薄、发际线侧缘；
  远侧眼、远侧耳不可见时该项记“无法核验”，不判、不编；
  痣在侧面转过去不可见时 F8 记“无法核验”，不记消失。
- **失败模式：** 侧面鼻被画弯/驼峰/塌；下巴在侧面被削平；唇在侧面变厚；
  头发遮耳却凭空画出详细耳廓；侧面脸被“正面化”（双眼都画出来）。
- **打回条件：** 无侧面参照 A 时记 Held（M2.3）；有参照时 F4/F5/F6 任一失败 = 打回；
  侧面出现双眼 = 角度结构错，打回。

#### E-A4 回头 / 背面转头（身体背向、头转回镜头）

- **守住规则：** 脸为三分面/侧面，按 E-A3 规则判可见项；脖子扭转角度合理，
  不出现脖子断裂/过长；长直黑发在转头时发流方向一致，不遮住痣后又凭空移痣；
  肩/背皮肤纹理按 A13 行判。
- **失败模式：** 脸转回角度与脖子/肩方向脱节；痣随头发遮挡“跳”到另一侧；
  背部皮肤磨皮而脸部有纹理（跨部位不一致）；发际线在转头时画成假发套边缘。
- **打回条件：** 无回头参照 A 时记 Held；有参照时 F1/F4/F8 任一失败 = 打回；
  脖子/肩结构错 = 打回；痣换边 = F8 打回。

### B2 极端光（4 种）

#### E-L1 强逆光 / 剪影（脸大部在影里、只剩轮廓光）

- **守住规则：** 剪影帧**不作身份判定**：F1–F8 全部记“无法核验”，不判过关；
  只判轮廓结构：脸型剪影、下巴尖、鼻剪影、发形轮廓与 A 同角度剪影一致；
  鞋在逆光下红底不可见时记“无法核验”，不记红底缺失。
- **失败模式：** 把剪影帧当成身份通过；剪影鼻梁变弯、下巴变圆；
  逆光下脸部强行提亮成塑料假面；鞋跟在逆光下画成发光/发红。
- **打回条件：** 剪影帧单独出现即 Held（须另有同角度正常光帧作身份判定）；
  轮廓结构错 = 打回；跟发红/发光 = 鞋打回。
- 参考图（轮廓光认读用，非身份支撑）：
  1. https://dizihaberleri.org/wp-content/uploads/2026/02/light-against-the-dark.webp
  2. https://woman.mozcrew.com/wp-content/uploads/2026/02/light-finding-the-edge-of-her.webp
  3. https://woman.mozcrew.com/wp-content/uploads/2026/02/light-drawn-against-the-dark.webp
  4. https://haber724.org/wp-content/uploads/2026/03/shadow-and-light-in-profile-15-768x1152.webp

#### E-L2 顶光 / 硬光（正午顶光、硬阴影）

- **守住规则：** 眼窝/鼻下/下巴下硬阴影是光，不是脸型改变；
  T 区高光强是光，不是全脸油光；毛孔在硬光下更显是正常，不判“皮肤粗糙”；
  鞋漆皮在硬光下只一条干净高光带，不许出现镜面房间/窗户倒影、不过曝热点。
- **失败模式：** 硬阴影被画成脸部色斑/胡茬感；鼻下阴影画成鼻孔变形；
  漆皮高光画成多条杂光或整面过曝；皮肤在硬光下磨皮到无毛孔。
- **打回条件：** F1–F8 在硬光下仍按同光 A 比，真漂移 = 打回；
  漆皮多高光带/过曝热点 = 鞋打回；毛孔全无 = F10 打回。

#### E-L3 弱光 / 夜景 / 低照度

- **守住规则：** 弱光帧身份判定降级：脸细节不足时 F2/F5/F8 记“无法核验”，不硬判；
  噪点是光线产物，不判成皮肤纹理；肤色在弱光下整体压暗是光，不判“肤色变深”；
  红底在弱光下呈暗红仍算连续，须在同帧内头尾都可见才算连续。
- **失败模式：** 弱光下脸被降噪磨成塑料；弱光下眼睛被提亮成发光眼；
  噪点被画成毛孔/雀斑；红底在弱光下直接画没。
- **打回条件：** 细节不足的弱光帧记 Held，须补正常光帧；塑料磨皮 = F10 打回；
  发光眼 = F2 打回；红底整段缺失 = 鞋打回。

#### E-L4 闪光灯直打 / 彩色光（红/蓝/霓虹）

- **守住规则：** 闪光灯致眼红/瞳孔反光是光，不判虹膜变色；
  彩色光下肤色整体染色是光，跨部位染色必须一致（脸染红时手/脚同染红）；
  彩色光下红底与光色混淆时，须以正常光帧核验红底，不以彩色光帧判红底有无。
- **失败模式：** 彩色光只染脸不染手/脚（拼贴感）；闪光灯下皮肤全脸均匀高光；
  红光下红底“消失”被误判为缺失，或蓝光下红底被画成蓝色。
- **打回条件：** 跨部位染色不一致 = 融合失败，打回；全脸均匀高光 = F10 打回；
  红底只在彩色光帧判错时记 Held、补正常光帧，不直接打回鞋。

### B3 极端姿势（静态，4 种）

#### E-P1 行走中（迈步相位、跟尖离地/轻触）

- **守住规则：** 按相位判：站立双跟尖触地；行走跟尖悬空或轻触、足前掌先落地；
  行走时小腿收缩、跟腱绷紧、踝不在 90°；鱼嘴只露脚趾尖，行走时脚趾在尖头内并拢；
  脸在行走时仍中性、嘴闭合（表情变化另测，不混入身份测试）。
- **失败模式：** 行走帧画成站立触地（相位错）；跟尖离地却画成平底脚；
  行走时脚趾散开/多趾；小腿如平底般松弛；脸在行走时变表情致 F5/F12 误判。
- **打回条件：** 相位与触地矛盾 = 打回；T1–T5 任一失败 = 打回；
  脸表情变时该帧不作身份判定，另抽中性帧。

#### E-P2 坐姿 / 屈膝（膝屈、腰褶、踝前纹出现）

- **守住规则：** 膝纹只在屈膝时出现、踝前纹在跖屈时出现；腰褶在坐/弯时出现；
  坐姿时鞋跟仍 ≥120mm、跟尖触地/悬空按坐姿相位判，不按站立判；
  坐姿脸仍按 F1–F8 同角度比，不因低头判脸变圆。
- **失败模式：** 伸直腿上画膝纹；坐姿腰无褶却躯干僵直；坐姿鞋跟画成平底；
  低头致下巴“双下巴”被当成 F6 漂移。
- **打回条件：** 纹路出现在错误相位 = 该部位打回；鞋跟 <120mm 或变粗 = 鞋打回；
  脸真漂移仍按 F1–F8 打回，透视假象先补同姿势参照再判。

#### E-P3 弯腰 / 转身（躯干扭转、背部可见）

- **守住规则：** 背部皮肤按 A13 行判（平展放松的背无皱纹）；转身时左右脚不对称保留；
  转身时痣/眉/发际线按可见侧判，不可见侧记“无法核验”；
  弯腰时腰褶、颈纹按屈曲出现，不在伸直时出现。
- **失败模式：** 转身时脸与肩方向脱节；背部磨皮而脸有纹理；
  弯腰时鞋跟离地角度与身体重心矛盾（人要倒却鞋稳）；左右脚画成镜像克隆。
- **打回条件：** 结构脱节/重心矛盾 = 打回；跨部位纹理不一致 = 融合失败，打回；
  鞋跟结构错 = 鞋打回。

#### E-P4 抬腿 / 伸展（腿抬高、足弓极展）

- **守住规则：** 抬腿时足弓极展、跟腱绷紧、小腿收缩；鞋跟仍直、四面黑、红底连续；
  鱼嘴在极展时仍只露脚趾尖；脸在伸展时仍中性，不因用力判表情漂移。
  **注意：** 抬腿/伸展只作鞋与腿的极限结构测试，不作“妖娆度”判定；
  任何抬腿帧脸 <10% 时脸项记 Held，不硬判身份。
- **失败模式：** 抬腿时跟变弯/变粗/发红；足弓断裂感；脚趾在鱼嘴里散开；
  腿拉长失真；脸在用力时被画成另一表情并当成 F12 通过。
- **打回条件：** 跟弯/粗/红、红底断、鱼嘴露趾超标 = 鞋打回；
  腿结构失真 = 该部位打回；脸 <10% 时脸项 Held。

### B4 视频换姿势（动态，4 种；抽帧法见 M4）

视频通用规则：抽帧 = 开头 + 中间 + 结尾 + **每换姿势/角度后第一帧**；
**一帧 F1–F8 失败 = 全视频失败**，无“多数帧通过”；“无法核验”帧亦使视频失败（Held），
不许用好帧平均掉坏帧。采样单位是姿势/角度段，不是每秒帧数（帧率数字 [UNMEASURED]）。

#### E-V1 视频转头（正面 → 三分面 → 侧面）

- **守住规则：** 每段角度各有参照才判；转头中间帧（运动模糊帧）不作身份判定，
  只判转头后停稳的第一帧；痣在转头过程中不可见时不记消失，停稳后复核；
  转头时发流、耳显隐按角度自然变化。
- **失败模式：** 转头后脸变另一人（F1–F8 在新角度漂移）；转头中间模糊帧被当成通过帧；
  痣在转头后换边；侧面停稳帧出现双眼。
- **打回条件：** 任一停稳抽帧 F1–F8 失败 = 全视频打回；
  新角度无参照时该段 Held，全视频 Held；痣换边 = F8 打回。

#### E-V2 视频转身（正面全身 → 背面/侧面全身）

- **守住规则：** 转身前后脸、鞋、皮肤三项各抽帧；背面帧脸不可见时脸项不判，
  只判背/腿/鞋；转身后鞋跟、红底、鱼嘴仍按 §0.2 逐帧核验；
  转身时衣服/头发摆动不遮住鞋跟判读，遮住时鞋项记 Held。
- **失败模式：** 转身后鞋换款（跟变粗/有防水台/红底消失）；转身后腿纹理突变；
  背面帧凭空画出正面脸；转身前后肤色突变。
- **打回条件：** 任一抽帧鞋失败 = 全视频打回；转身后肤色/纹理突变 = 融合失败，打回；
  背面出现脸 = 结构错，打回。

#### E-V3 视频行走（站 → 迈步 → 站，步态相位段）

- **守住规则：** 按步态段抽帧（每段至少一帧：站立段、迈步段、落脚段）；
  每帧按该相位判触地与跟腱（见 E-P1）；脸在行走全程保持中性、嘴闭合；
  行走时脸大小变化致 <10% 的帧记 Held，不硬判。
- **失败模式：** 步态中鞋跟忽长忽短；某帧脚趾数突变；某帧脸漂移后下一帧又“回来”
  （漂移帧已使视频失败，不因后帧恢复而抵消）；行走时皮肤光泽逐帧跳变。
- **打回条件：** 任一步态抽帧 F1–F8 或 T1–T5 失败 = 全视频打回；
  跟高逐帧不一致 = 鞋打回；光泽逐帧跳变 = 融合失败，打回。

#### E-V4 视频表情/说话（微笑展开、说话口型）

- **守住规则：** 表情/说话是**单独标注的测试**，永不混入身份测试（§5.1）；
  按微笑阶段/说话音位（viseme）分段抽帧，每段只判 F5（唇/嘴）与 F12（表情），
  身份仍以中性帧的 F1–F8 为准；口型阶段漂移阈值 [UNMEASURED]，只作目视记录。
- **失败模式：** 微笑展开时嘴变宽/唇变厚且回不到中性形；说话时牙齿/舌头结构错；
  表情帧被当成身份通过帧；微笑后痣/眉位跟著移位。
- **打回条件：** 任一阶段帧 F5 失败 = 该视频打回；牙齿/舌结构错 = 打回；
  表情帧无对应中性帧作身份基准时，全视频身份项记 Held。

---

## §4 本轮计数与未完成项

| 项目 | 数字 |
|---|---|
| 校准项数（任务 A） | **13 项**（A1 脸型、A2 眼睛、A3 鼻子、A4 嘴、A5 眉、A6 耳、A7 痣、A8 发际线、A9 皮肤、A10 手、A11 脚/鞋内脚、A12 腿、A13 躯干/手臂） |
| 每细节图片支撑 | **每项 5 张，共 65 张 URL**（13×5；不含 §3 B2 参考图 4 张） |
| 每细节 5 张填满数 | **13/13 项填满**（每项均列出 5 条 URL；其中离标/对照项见下行，不计为干净支撑） |
| 干净支撑 vs 离标对照 | 干净支撑约 52 张；离标/对照 13 张：A1 第一批示意图/油画已排除另计；A3 第 5 张水彩画、A7 第 4 张眉间痣、A8 全部 5 张仅发长/直度、A9 第 4–5 张 AI 疑似、A11 全部 5 张带防水台（鞋反例）、A12 第 2 张鞋跟约 10cm 低于底线——以上均已在各项目内标注，**永不计为目标支撑** |
| 极端情况数（任务 B） | **4 大类 × 4 小类 = 16 种**（B1 角度 E-A1–A4、B2 光 E-L1–L4、B3 姿势 E-P1–P4、B4 视频换姿势 E-V1–V4） |
| 登录墙排除 | Patreon 帖子页、etalenta 带 token 链接已去掉；Shutterstock 3 条记为页面链接、非图片直链 |
| 毫米数 / ArcFace | 全部记 [UNMEASURED] / 未定；**未编造 0.95**，未编造任何 per-item 毫米阈值 |

**未完成 / 仍开放（不冒充完成）：**

- 视觉执行未做：本轮为文字理论轮，65 张 URL 未逐张打开目视核验（子代理无 live browser；
  逐张看须由父代理安排 live-browser/看图 pass，按本文件 §1 方法与各项目 Check 栏执行）。
- A↔A 自然变化范围未量：须用 A 的 ≥2 张真人照片逐项先量 A↔A 范围，单张 A 时多项记 Uncertain。
- ArcFace 校准未做（M5.3 七项全缺）；角度分界、视频漂移率、肤色梯度数值、120mm 生物力学 % 仍 [UNMEASURED]。
- F10 打回地位冲突（§0.1 vs §8）仍开放；F7 耳在 A 遮耳时仍 Held。

## 来源

- 方法与判定标准：`round3-detail-measurement.md`（M1 F1–F8/F15、M2 角度、M3 皮肤、M4 视频抽帧、M5 ArcFace 冲突、M6 记录格式）、`round3-skin-texture-protocol.md`（七维分部位）、`face-and-foot-realism.md`（§0/§0.1/§0.2、§1.6、§5–§8）。
- 图片来源：`/opt/hatch/bin/image-search` 2026-12-02 检索结果（media_url 原样引用，未下载、未改写 query 串；token 链接与登录墙已剔除）。
- 锚点 A 特征与鞋死底线：用户 2026-12-02 亲口定（文字描述见 §0；不含用户原图路径/内容）。
- 本文件不含用户原图内容；理论学习，不作图。
