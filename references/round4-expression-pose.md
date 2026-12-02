# Round 4 item 1 — 表情/姿势变脸仍 ≥95% (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only,
  viewed via search results (user rule: 只看、不下载，看完就记，不留图).
- Scope: 6 项 — 笑 / 不笑 / 侧脸 / 回头 / 低头 / 抬头。每一项：What /
  Normal variation / Drift from A / Check against A，F1–F8 逐项判定，
  每细节 5 张图来源 URL + 搜图关键词，诚实分级。
- Anchor（任务给定，不含用户原图内容）：模型叫爱意，素颜、长直黑发、肤色白、
  棕色大眼、直鼻、薄唇，右眉上方有一颗小痣，脸 ≥95% 不漂移。
- Shoe block（死底线，本文件不碰鞋）：默认鞋为黑漆皮尖头鱼嘴露趾、
  跟 ≥120mm（EU 37/38）、红底、无防水台、跟四面全黑；表情/姿势测试绝不改鞋，
  鞋块不能被挤掉；B 改了鞋是鞋块失败，另记，不混进脸的判定。
- Method (user instruction, round 2/3 沿用)：每细节用搜索引擎搜图，一次搜图
  能看到很多照片，5 张支撑一次填满；5 张图的目的不是证明，是认得出来、
  分得清（只看文字 A 不知道长什么样，拿图片分析才能判断一张照片是文字 A
  还是文字 B，作图时指到文字 A 才知道做成什么样）。只用能打开的网站，
  登录墙直接去掉忽略。毫米数、阈值量不出的如实记为没量、不编数。
- Grading (honest, per image, not per detail): STRONG = 紧凑面部特写、真人、
  标签与照片内容相符、无妆容/隐形眼镜/水印扭曲。USABLE = 能看清该细节但有
  已注明的 confounder（妆容、手入镜、闭眼、黑白、水印、缩略图 fallback）。
  WEAK = 能看清姿势大类但脸不够大/不正对镜头/不是该细节的干净例子，
  不能单独支撑该细节。OFF-LABEL = 照片实际是另一个细节——记为对比例，
  永不计入本细节支撑。
- HEAD checks done 2026-12-02 19:57–20:10 (Asia/Shanghai) on every selected URL,
  with a browser User-Agent and a google.com referer: 200 = 可直取，
  403 = 防盗链（按 round 2 惯例保留 URL + thumbnail_cdn_url fallback 并标注，
  不悄悄丢掉），000 = 本机连不上（超时/拒绝），404/502 = 死链/网关错。
  200 以外的 URL 一律在条目里写明状态，不冒充可直取。

## §0. Governing rules (from round 3 measurement file, not re-decided here)

- **只比原图 A，永不与上一张 B 比。** 每一张 B 都对原图 A 并排、同比例、
  不翻转比对。翻转过的 B 本身就是 F8（痣换边）+ F9（不对称反转）失败，
  不许翻回来“修正”。
- **脸须完整且够大。** 脸完整入镜、脸高 ≥~10% 画高；脸 <~10% 画高 =
  无法核实 = 打回（§8 X6：reject 项上的“无法核实”= 打回，不是放过）。
- **F1–F8 任一失败即打回。** F1 脸轮廓 / F2 眼距与眼形 / F3 眉 / F4 鼻 /
  F5 唇/口 / F6 颏与下颌线 / F7 耳 / F8 痣/斑/印记。Uncertain 不是放过：
  放大重看仍不确定就记 Uncertain、不放行。
- **F15 盲测最后判定。** 遮住标签问“是同一个人吗？”，原话记录；
  “same person”= Pass，“sisters/cousins/looks similar but different”= Fail。
  F15 Pass 救不了 F1–F8 失败；F1–F8 全过但 F15 Fail = 漏了东西，找出来，
  不许用清单推翻盲测。
- **ArcFace 阈值冲突保留、未定。** 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 /
  0.75–0.85 / ≥0.90 互不一致，harness 未校准（M5）；**不编造 0.95 cosine
  阈值**。95% 由 F1–F8 item check + F15 盲测判定，不是 ArcFace 数。
- **角度规则（M2）：同角度进、同角度出。** B 只有在参考集里有该角度时才是
  身份测试；角度不在参考集 = “angle not in reference set — cannot verify
  identity”，不评分、不叫通过、不叫失败，先补该角度的已审核参考再测。
  角度本身不是漂移的借口：角度对上了、F4 还失败，就是鼻子漂了。
- **表情变化是独立测试（M4.4）。** 表情/姿势变化永远单变量测试：一次只变
  一个变量（表情或角度），不许表情+角度+服装+背景一起变；混在一起失败了
  不知道是谁的错。先记录与 A 的拍摄条件差（距离、机位、光向、表情），
  差本身是 confounder，不是身份 verdict。
- **F10 冲突保留。** §0.1（F9–F15 失败 = 记录、隔离重测）vs §8
  （F10 失败 = 打回）措辞不一致，未解决；按 M1.3，F10 失败按 §8 记打回
  并标注冲突。

## §1. Shared method for all six items

### §1.1 Test order — 不笑先行

1. **先测不笑（§3）。** 不笑是基线/控制条件：不笑 B 对 A 的 F1–F8
   必须先过，不过就说明 identity block / adapter / 拍摄条件本身有问题，
   后面五项测了也白测。
2. **一次只变一项。** 不笑过关后，每次只变一个变量（笑，或侧脸，或回头，
   或低头，或抬头），其他全部锁死（距离 ~1.5 m、眼平、50–85 mm、柔光微高
   前置、素颜、同一发型、同一鞋）。
3. **先记 confounder 再评分。** 表情/角度变了，先写下它带来的正常变化
   （§1.2），再逐项评 F1–F8；把 confounder 造成的变化评成“失败”是错判，
   把漂移说成“角度造成的”也是错判。

### §1.2 The one distinction that runs the whole file

每项都只有一条分界线：**肌肉/角度造成的可逆变化 = 正常；身份结构变了 =
漂移。** 表情是肌肉拉动皮肤，角度是透视缩短——两者都不该改变骨骼结构、
五官比例、痣的位置。凡是“变漂亮/变瘦/变年轻/变对称”的一律是漂移，
不管它发生在笑还是侧脸。

### §1.3 F1–F8 verdict vocabulary (same in every item)

- **Pass** — 该项与 A 一致（计入该项允许的正常变化后）。
- **Fail** — 该项漂移。任一 Fail = 整张 B 打回。
- **Uncertain** — 放大/裁切重看仍定不了，记下、不放行。
- **Cannot verify** — 该项在该角度/表情下看不见（远眼被遮、痣在远侧、
  闭眼看不见眼形、脸太小）。Reject 项上的 Cannot verify = 打回该次检查
  （held，不是 pass）；解法是补该角度参考或放大裁切，不是猜。

### §1.4 What this file does NOT measure (honest list, counted in §8)

本文件不产生任何毫米阈值、角度阈值、ArcFace 数。以下 15 项全部记为
[UNMEASURED]，见 §8 清单 U1–U15。

---

## 1. 笑 (smile) — AU6 + AU12

- 搜图关键词：`女性 自然微笑 面部特写 真人照片`
- 掉落候选（不计入）：quanjing QJ7109064502 / QJ6911401888 两条 HEAD 000
  （本机连不上），已用 xpccdn 两条 200 替换；shutterstock 首条 media_url
  是搜索页不是图片，未采用。

### What

笑是两块肌肉：**AU12 颧大肌**（zygomaticus major）把嘴角向上向外拉，
**AU6 眼轮匝肌**（orbicularis oculi）抬颧、收窄眼裂、外眼角起鱼尾纹。
两者同在 = Duchenne 笑（真笑、眼睛参与）；只有 AU12、没有 AU6 = 礼貌/
强迫笑（嘴笑、眼睛不笑）。张口露齿是 AU25（唇分开），可与 AU12+AU6
并存。来源：en.cognitivepsychology.com/Smiling；
Cell iScience AU 表（AU12 拉动嘴角向后斜向上、鼻唇沟横向向上拉伸，
AU12 恒伴 AU6，眼裂缩小；AU25 唇分开可露齿）；
PMC5388439（AU12 颧大肌斜拉嘴角，AU6 眼轮匝肌抬颧、外眼角鱼尾纹，
两者同在即 Duchenne 笑）。

### Normal variation （笑时允许变，且只允许这些变）

- 嘴角上提、外拉；嘴变宽（拉伸所致）；上唇被拉薄（拉伸所致，不是变薄）。
- 面颊抬起、颧骨处饱满；鼻唇沟加深、横向向上拉伸。
- 眼裂收窄（AU6 抬颧挤压所致）；外眼角细纹出现。
- 嘴唇分开、露上齿（AU25）；齿可露，不可变齿形/齿数。
- 下半脸视觉上略宽（颧肌拉动所致），脸长视觉上略短。

### Drift from A （笑时出现以下任一 = 漂移，F 项见表）

- 嘴变宽的同时唇变厚/变饱满（拉伸只会让唇变薄，变厚是重画）。
- 齿形/齿数/齿列变了，或露齿量大到嘴形结构变了。
- 眼形变了：杏仁变圆、眼距变了、内外眼角角度变了（眼裂收窄是正常，
  眼形改变是漂移）。
- 眉形/眉位变了（笑不该动眉；眉上扬是 AU1/AU2，是另一个表情）。
- 鼻翼外扩超出肌肉牵拉（鼻变宽）。
- 右眉上方那颗痣移位、变大、消失（F8：皮肤拉伸，痣的相对位置不变）。
- 脸变瘦/变圆/变年轻（F1/F13：笑不是瘦脸术）。

### Check against A

- 同角度、同比例并排：笑 B 对不笑 A 比之前，先承认 F12 变了——
  本项**有意改变 F12**，所以 F12 不参与本项的打回判定；F1–F8 照常，
  任一失败即打回。
- F5 分开评两件事：嘴宽（可变大）与唇厚（不可变厚）、丘比特弓（不可变）。
- F2 只评眼形（杏仁、内外角角度、眼距），不评眼裂大小（笑时眼裂缩小
  是正常）。
- F8 单独核对痣：右眉上方，同一侧、同一相对位置；翻转过的 B 痣换边 =
  F8 Fail。
- F15 最后盲测：遮标签问“是同一个人吗？”；笑 B 常被误判为“姐妹”，
  盲测 Fail 而 F1–F8 全过 = 清单漏了东西，找出来再测。

### F1–F8 逐项判定 — 笑

| F | 正常变化（可变） | 漂移 = Fail | 无法核实 |
|---|---|---|---|
| F1 脸轮廓 | 下半脸视觉略宽、脸视觉略短 | 脸变瘦/变圆/变长，下颌宽变了 | 脸 <10% 画高、裁切 |
| F2 眼距与眼形 | 眼裂收窄、外眼角细纹 | 眼形变圆/变大、眼距变、内外角角度变 | 闭眼大笑（眼形看不见） |
| F3 眉 | 无（笑不该动眉） | 眉形/眉位/眉高变了 | 眉被刘海/手遮住 |
| F4 鼻 | 鼻翼轻微牵拉 | 鼻变宽、鼻梁变直/变窄、鼻尖变 | 鼻被遮挡 |
| F5 唇/口 | 嘴变宽、上唇拉薄、露齿 | 唇变厚、丘比特弓变、口角位置变、齿形变 | 嘴被手/物遮住 |
| F6 颏与下颌线 | 无 | 颏突出度变、下颌线变瘦、双下巴增减 | 下颌被遮挡 |
| F7 耳 | 无 | 耳大小/形状/外张变了 | 耳被头发遮住（A 本身遮耳则 F7 在 A 里即无法核实） |
| F8 痣/斑 | 无（痣相对位置不变） | 痣移位/变大/消失/新增、换边 | 痣在笑纹里看不清 → 放大重看，仍不清 = Uncertain |

### 5 张图来源

1. STRONG — 大笑露上齿、双眼眯起（AU6+AU12 齐全），直视镜头，淡妆。
   media: https://img.lanniuzai.com/img/1M/bji01510064.jpg (HEAD 200)
   page: https://www.bluejeanimages.com/bji01510063
2. STRONG — 大笑露上齿、直视镜头，长深棕发，粉色上衣。
   media: https://pic.huitu.com/pic/20161026/851091_20161026175057236060_0.jpg (HEAD 200)
   page: https://www.huitu.com/photo/show/20160830/154306412400.html
3. USABLE — 大笑露上齿，但视线向上偏右离镜（视线 confounder；笑形本身可用）。
   media: https://img.shetu66.com/2025/08/04/175427167135075645.png?x-oss-process=image/resize,h_900/format,webp (HEAD 200)
   page: https://www.shetu66.com/so-sucai/biaoqingrenwu/0-0-0-0-3/
4. USABLE — 暖笑、深色卷发，图库水印处理（URL 含 stock_photo_watermark）。
   media: https://oss-vcg6.xpccdn.com/prod/demo/photo/no_water/I2ExzJn1CL1t0Cg-%E9%82%A3%E8%87%AA%E7%84%B6%E7%9A%84%E5%85%89%E8%8A%92.jpg?uid=493&timestamp=1701085190&sign=98d9697e5c9875b20f1fdc47b53bf8e4&x-oss-process=style%2Fstock_photo_watermark (HEAD 200)
   page: https://stock.xinpianchang.com/similar/photo/NKAMVZmu26BGyTJ
5. USABLE — 大笑、手在脸旁（手 confounder），长棕发，图库水印处理。
   media: https://oss-vcg6.xpccdn.com/prod/demo/photo/no_water/NiLDSr9MfiW6fs6-%E5%A5%B3%E4%BA%BA%E7%9A%84%E8%82%96%E5%83%8F.jpg?uid=493&timestamp=1709654127&sign=e4b47c085793f80c4a55143632f87bb0&x-oss-process=style%2Fstock_photo_watermark (HEAD 200)
   page: （本条搜图结果未返回 page_url）
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL。5 张填满。

---

## 2. 不笑 (neutral / no smile) — 基线

- 搜图关键词：`女性 面无表情 中性表情 面部特写`
- OFF-LABEL 对比例（不计入）：lanniuzai bji06680104（担忧/不悦、手托脸、
  噘嘴——不是中性）；paixin staff_1024（夸张噘嘴——不是中性）。

### What

不笑 = F12 基线：嘴闭合、唇放松、眉平展、无 AU 激活。这是 A 的默认
表情，也是全部六项的控制条件。F12 在 round 3 里的定义就是“中性、
嘴闭合、眉放松、与 A 相同”。本项不变表情，只测“同一张脸、不笑时
还认不认得出来”。

### Normal variation （不笑时允许变，且只允许这些变）

- 唇闭合放松、自然唇色、无齿。
- 眉平展、无皱眉、无上扬。
- 视线直视镜头或自然平视（视线方向本身不是身份项，但离镜太远会
  影响 F2 可读性，见 Check）。
- 允许轻微的嘴角自然不对称（A 本身的不对称，F9 保留，不许磨平）。

### Drift from A （不笑时出现以下任一 = 漂移）

- 任何 F1–F8 变化：脸变瘦/变圆、眼变大/变对称、眉变细/变拱、鼻变小/
  变窄（最常见的“美化”漂移）、唇变丰满/变对称、颏变尖、下颌变瘦。
- “比 A 漂亮”是失败（§1.6：prettier than A is a fail），不是加分。
- 妆感加重（F13：A 素颜；粉底/眼线/唇色加重 = 妆容漂移）。
- 痣移位/消失/新增（F8）。

### Check against A

- 本项是校准项：先过不笑，再测其他五项。不笑不过，后面全停，先修
  identity block / adapter / 拍摄条件，一次只改一个变量。
- F5 重点：唇闭合时唇厚（上 vs 下）、嘴宽、丘比特弓、口角位置四项
  全对 A；闭口时唇厚最容易被“丰唇化”。
- F4 重点：鼻梁宽/直、鼻尖形/大小、鼻孔形/宽、鼻长四项；不笑时鼻子
  没有任何肌肉牵拉可解释变化，变了就是漂移。
- F13 联动：不笑 B 看起来更年轻/妆更重，即使 F1–F8 勉强过，也要记
  F13 Fail 并追查是哪一项 F1–F8 在背后变了（F13 常是 F1/F4/F5 漂移
  的症状，不许用软项藏硬失败）。

### F1–F8 逐项判定 — 不笑

| F | 正常变化（可变） | 漂移 = Fail | 无法核实 |
|---|---|---|---|
| F1 脸轮廓 | 无（基线，零容忍） | 下颌宽、颏形、颧宽、额高任一变 | 脸 <10% 画高、裁切 |
| F2 眼距与眼形 | 无 | 眼距、眼大小、杏仁/圆、眼褶、内外角角度任一变 | 视线严重离镜、闭眼 |
| F3 眉 | 无 | 眉形/粗细/拱位/高低/左右不对称任一变 | 眉被遮住 |
| F4 鼻 | 无 | 鼻梁宽/直、鼻尖形/大小、鼻孔形/宽、鼻长任一变 | 鼻被遮挡 |
| F5 唇/口 | 无 | 唇厚（上 vs 下）、嘴宽、丘比特弓、口角位置任一变 | 嘴被遮住 |
| F6 颏与下颌线 | 无 | 颏突出度、下颌角、颏下/颈过渡任一变 | 下颌被遮挡 |
| F7 耳 | 无 | 耳大小/形状/外张/可见度任一变 | 耳被头发遮住（A 本身遮耳则 F7 在 A 里即无法核实） |
| F8 痣/斑 | 无 | 痣/斑/疤任一移位/变大/消失/新增/换边 | 痣处反光/模糊 → 放大重看 |

### 5 张图来源

1. STRONG — 紧凑特写、中性偏沉思、长直黑发、唇闭合放松、棕色眼，
   与 A 的发型/眼色/唇态最接近。
   media: https://img.redocn.com/sheji/20260717/yazhounvxingmianbutexie_13862104.jpg.400.jpg (HEAD 200)
   page: https://so.redocn.com/tupian/c6a3c0cd.htm
2. STRONG — 紧凑特写、中性不笑、直视镜头、自然皮肤纹理（毛孔可见、
   额颊微光泽、口周细纹），无妆感。
   media: https://img.redocn.com/sheji/20260303/yazhounvxingmianbutexie_13776620.jpg.400.jpg (HEAD 200)
   page: https://so.redocn.com/texie/c9e3cff1cdb7ccd8d0b4.htm
3. USABLE — 中性表情、直视镜头，但为图库小缩略图（URL 含 thumbnails/
   small，细节分辨率低）。
   media: https://static.vecteezy.com/system/resources/thumbnails/081/038/286/small/a-woman-with-brown-hair-and-green-eyes-looking-directly-at-the-camera-with-a-neutral-expression-on-her-face-in-a-studio-setting-free-photo.jpeg (HEAD 200)
   page: https://www.vecteezy.com/free-photos/neutral-face?page=2
4. USABLE — 东亚女性、白背心，但手托下巴（手压下颌，F1/F6 读数受扰）。
   media: https://images.pexels.com/photos/13573318/pexels-photo-13573318.jpeg?auto=compress&cs=tinysrgb&dpr=1&w=500 (HEAD 200)
   page: https://www.pexels.com/search/neutral%20expression%20woman/
5. USABLE — 中性偏不悦、嘴闭成平线、直视镜头，但面颊腮红明显
   （妆感 confounder）。
   media: https://img.redocn.com/sheji/20250813/nvxingmianbutexiesucai_13640463.jpg.400.jpg (HEAD 200)
   page: https://so.redocn.com/renwu/beabd6c2c9fabbeec8cbceef.htm
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL。5 张填满。

---

## 3. 侧脸 (side profile / near-profile)

- 搜图关键词：`女性 侧脸 面部特写 真人照片`
- 掉落候选（不计入）：xingzuoyunshi 644098479630ad79ccd2b5986bb0e9c5.jpg
  HEAD 404（死链），已用 kuiju 200 替换。

### What

侧脸 = yaw 转到近 90°（near-profile）：只见一只眼、鼻呈剪影、一耳为主。
按 M2，侧脸 B 只有在参考集里有侧脸 A 时才是身份测试；没有侧脸 A，
侧脸 B 是“angle not in reference set — cannot verify identity”，不评分。
姿势研究的共识方向：偏离正脸越大，识别越难——Vazgecen et al. 2026
（Neuromorph. Comput. Eng. 6, 044015）基线系统在 Multi-PIE 上从 ±15°
35.13% 跌到 ±90° 7.44% **[SINGLE-SOURCE；基线分类器数据，只作方向
证据，不作本文件的通过线]**；传统方法在 ±30° 至 ±90° 准确率掉
20–40%（MSAP-Net 引述，IJSAT 2025）；超过 ~60° yaw 显著更难
（facesearching 指南，非同行评审，只作方向）。本文件不从这些数推
任何阈值。

### Normal variation （侧脸时允许变，且只允许这些变）

- 远眼被遮、近眼为主；远眼在投影里变窄（透视所致，不是眼变小）。
- 鼻呈剪影：鼻梁线、鼻尖、鼻孔在侧面轮廓里读，不再是正面宽窄。
- 唇呈侧面：上下唇前后位置关系可读，唇厚仍按侧面读。
- 近耳为主、远耳被遮；发丝垂落方向随转头变。
- 近侧颧骨/下颌线呈侧面轮廓；额头斜度在侧面读。

### Drift from A （侧脸时出现以下任一 = 漂移）

- 鼻梁直度/鼻尖形/鼻尖突出度在剪影里变了（F4：侧脸是 F4 最严的测试，
  正面能藏的鼻梁弯、鼻尖圆，侧面全露出来）。
- 颏突出度/下颌角在侧面变了（F6：下颌线变瘦是最常见的侧脸漂移）。
- 额头斜度变了（F1：额头在侧面变陡/变平）。
- 近眼眼形变了（F2：只剩一只眼可评，这只眼必须与 A 同侧眼一致）。
- 唇前后突出度变了（F5：侧面唇突变了就是唇变了）。
- 耳形/外张变了（F7）；右眉上方痣若在近侧可见，移位即 F8 Fail。

### Check against A

- **只对侧脸 A 比，永不对正面 A 比。** 没有侧脸 A 就先补已审核的侧脸
  参考（新参考先对原始锚点审过再入库），再测；不许拿正面 A 目测侧脸 B。
- F2 只评可见的那只眼；被遮的远眼记 Cannot verify，不许“推测”它，
  也不许因为看不见就给 Pass——Reject 项上的 Cannot verify = 打回该次
  检查（held），解法是补角度参考或换可评角度，不是猜。
- F8：痣在远侧（被转过去了）= Cannot verify，held；痣在近侧可见 =
  必须对上位置。
- F7：A 本身长发遮耳的，F7 在 A 里即无法核实，永不为遮耳的 A 编一
  只细节耳。
- F15 盲测：侧脸盲测更难，盲测 Fail 而 F1–F8 全过 = 清单漏了东西
  （常是 F4 鼻剪影或 F6 下颌线漏评），找出来。

### F1–F8 逐项判定 — 侧脸

| F | 正常变化（可变） | 漂移 = Fail | 无法核实 |
|---|---|---|---|
| F1 脸轮廓 | 额斜度/颧/下颌以侧面轮廓读 | 额变陡/变平、颧宽、下颌宽变了 | 脸 <10% 画高、头顶裁切 |
| F2 眼距与眼形 | 远眼被遮、近眼投影变窄 | 可见眼的眼形/大小/内外角变了 | 双眼都被遮/闭眼 |
| F3 眉 | 眉以侧面读（拱形仍可见） | 眉形/粗细/拱位变了 | 眉被发遮住 |
| F4 鼻 | 鼻呈剪影读 | 鼻梁直度、鼻尖形/突出、鼻孔形变了 | 鼻尖出画 |
| F5 唇/口 | 唇以侧面前后位置读 | 唇突出度、唇厚、口角位置变了 | 唇被遮挡 |
| F6 颏与下颌线 | 下颌线以侧面读 | 颏突出度、下颌角、颏下过渡变了 | 下颌出画 |
| F7 耳 | 远耳被遮 | 可见耳大小/形状/外张变了 | 双耳都被遮（A 遮耳则 F7 本身无法核实） |
| F8 痣/斑 | 无 | 近侧可见的痣移位/消失/新增 | 痣在远侧 → Cannot verify，held |

### 5 张图来源

1. STRONG — 紧凑侧脸、右侧面、黑发束起、中性、纯白底，鼻/颏/下颌
   剪影干净可读。
   media: https://stat.ameba.jp/user_images/20191128/20/ba-consulting/60/07/j/o1199174814652188258.jpg?caw=800 (HEAD 200)
   page: https://ameblo.jp/ba-consulting/entry-12549824110.html?frm=theme
2. USABLE — 右侧面特写、长直黑发、肤色白、中性、唇微张；但头顶在画
   框边缘被裁（脸不完整 confounder）。
   media: https://img.redocn.com/sheji/20260717/changfanvzicemiantexie_13865133.jpg.400.jpg (HEAD 200)
   page: https://sucai.redocn.com/13865242.html
3. USABLE — 侧脸、黑发、若有所思；头像裁切（1080x1080 平台头像 CDN）。
   media: https://p26.douyinpic.com/aweme/1080x1080/aweme-avatar/tos-cn-avt-0015_6ea13ac0fe33bdc738a5b494a5e15af3.jpeg?from=2956013662 (HEAD 200)
   page: https://www.cpcp.ltd/video/detail?id=7548992390750260539&anchorId=66844858202
4. USABLE — 侧脸特写、平滑皮肤、中性、灰底；sohucs CDN、http 链接
   （既往轮次该 CDN 有 403 防盗链记录，本次 HEAD 200，仍注来源风险）。
   media: http://5b0988e595225.cdn.sohucs.com/images/20190815/ff660b732a06432a9f64ccf4fe21cd1e.png (HEAD 200)
   page: http://www.shadafang.com/c/zj0Q9155I92019.html
5. USABLE — 侧脸特写、发式优雅、若有所思；图带“© 东方IC”水印。
   media: https://www.kuiju.cn/uploads/allimg/250708/1115491A6-3.jpg (HEAD 200)
   page: https://www.kuiju.cn/shuoshuo/30976.html
- Tally: 1 STRONG, 4 USABLE, 0 WEAK, 0 OFF-LABEL。5 张填满。

---

## 4. 回头 (look back / over-shoulder)

- 搜图关键词：`女性 回头 回眸 照片` + `女性 回头看镜头 过肩 回眸`
- 掉落/重复（不计入）：best-wallpaper 两档尺寸（2560x1600 与 1600x900）
  HEAD 均为 000（本机连不上），同一张图不重复计；25bhq 条 media_url
  是 HTML 页不是图片，未采用。
- OFF-LABEL 对比例（不计入）：jianshu（低头侧脸，不是回头）；
  hh.photo8.site（照镜子侧脸）；zcool（ plain 侧脸）；mac89（戴帽黑白
  肖像）；snapimageuse（只有后脑勺，无脸）。

### What

回头 = 躯干/背对镜头、头越肩转向镜头：颈部扭转可见，发丝垂向转侧，
脸呈三-quarter（两眼可见但一侧前缩）。它是“角度 + 颈部扭转”的复合
项，不是单纯的侧脸：转的角度决定脸的可评性，扭转本身不改变身份。
回头 B 的脸必须朝向镜头到两眼可见的程度，否则它退化成侧脸（按 §5
评）或后脑勺（不是身份测试）。

### Normal variation （回头时允许变，且只允许这些变）

- 脸呈三-quarter：近侧颊前缩、远眼投影变窄（透视所致）。
- 鼻转向：鼻梁在三-quarter 里读，不再是正面宽窄。
- 颈部肌肉/肌腱可见、颈纹随扭转出现；发丝垂落、压向转侧肩。
- 转侧耳可能被发遮住；肩/背入镜。

### Drift from A （回头时出现以下任一 = 漂移）

- 下颌线/颏在扭转里变了（F6：不许拿“扭着脖子”当下颌变瘦的借口）。
- 鼻在三-quarter 里变了（F4：鼻梁直度、鼻尖形仍须对上）。
- 近眼眼形变了（F2）；眉形/拱位变了（F3）。
- 唇厚/口角变了（F5）；痣移位（F8）。
- 脸变瘦/变年轻（F1/F13：回头不是瘦脸术）。

### Check against A

- **先定角度类，再评分。** 脸两眼可见 = 三-quarter，按三-quarter A 比
  （有三-quarter A 才可评）；只见一只眼 = 侧脸，按 §5 评；脸完全不朝
  镜头（后脑勺/望窗侧面）= 不是身份测试，不评分、不叫通过。
- F7：转侧耳被发遮住 = Cannot verify，held；可见耳必须对上。
- F8：痣在转侧若可见必须对上；被转过去看不见 = Cannot verify，held。
- 脸大小规则照常：回头全身/半身照里脸常偏小，脸 <~10% 画高 =
  无法核实 = 打回；用面部裁切重验，不许拿全身照目测身份。
- F15 盲测：回头盲测易把“同一个人回头”判成“另一个人”，盲测 Fail
  而 F1–F8 全过 = 清单漏了东西（常是 F6 下颌线或 F1 脸宽在扭转里
  漏评），找出来。

### F1–F8 逐项判定 — 回头

| F | 正常变化（可变） | 漂移 = Fail | 无法核实 |
|---|---|---|---|
| F1 脸轮廓 | 三-quarter 透视前缩 | 脸变瘦/变圆/变长、下颌宽变了 | 脸 <10% 画高、脸不朝镜头 |
| F2 眼距与眼形 | 远眼投影变窄 | 可见眼眼形/大小/眼距变了 | 只见一只眼 → 按侧脸评；双眼不见 → 不是身份测试 |
| F3 眉 | 眉以三-quarter 读 | 眉形/粗细/拱位/高低变了 | 眉被发遮住 |
| F4 鼻 | 鼻以三-quarter 读 | 鼻梁直度、鼻尖形、鼻孔形变了 | 鼻出画/被遮 |
| F5 唇/口 | 唇以三-quarter 读 | 唇厚、嘴宽、丘比特弓、口角变了 | 嘴被遮住 |
| F6 颏与下颌线 | 颈纹随扭转出现 | 颏突出度、下颌角变了 | 下颌被肩/发遮住 |
| F7 耳 | 转侧耳被发遮 | 可见耳大小/形状/外张变了 | 双耳被遮 → Cannot verify，held |
| F8 痣/斑 | 无 | 可见痣移位/消失/新增 | 痣在远侧 → Cannot verify，held |

### 5 张图来源

1. STRONG — 越左肩回头、直视镜头、口微张、中性偏惊讶，户外公园，
   头发被风带起（回头 + 直视镜头的干净例子）。
   media: https://d303.paixin.com/thumbs/16890788/277598630/staff_1024.jpg?imageView2/2/w/500/h/360/format/webp/interlace/1/q/90/ignore-error/1 (HEAD 200)
   page: https://www.paixin.com/media/photo/standard/彩画/1?f=_vertical_____f2cda4_
2. USABLE — 长深波浪发、背/侧面、越肩看向观者；壁纸站，无页面上下文。
   media: https://img.goodfon.com/original/540x960/4/c2/beautiful-asian-model-woman-back-cute-behind-pretty-petite-c.jpg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
3. WEAK — 背对镜头、白色低领上衣、脸偏向一侧（脸不朝镜头，越肩程度
   不够，只能认“背影 + 偏脸”大类，不能支撑越肩直视）。
   media: http://mmbiz.qpic.cn/mmbiz_jpg/1cPTkQNcKHnJ8CvwA9RaTchPLowicKP2bniaKPQiblssGWLnmXkYt0d4I7Dibwl7NkIeF6mV42Ch7icDkYiayQLGtlnQ/640?wx_fmt=jpeg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
4. WEAK — 背对镜头、脸朝窗呈侧面（脸不朝镜头，是“背影 + 侧面”，
   不是越肩回头）。
   media: https://tiemchupanh.com/wp-content/uploads/2021/11/m0q2p5rrlgrwm7yhk2n1633907423238-683x1024.jpg (HEAD 200)
   page: https://tiemchupanh.com/top-cac-kieu-chup-anh-sau-lung-dep/
5. WEAK — 商品图（耳环），描述称越肩看向镜头，但内容除描述外未经核实
   （波兰首饰店商品默认图）。
   media: https://www.kulkabransoletki.pl/60457-home_default/kolczyki-kola-klasyczne-perly.jpg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
- Tally: 1 STRONG, 1 USABLE, 3 WEAK, 0 OFF-LABEL。5 张填满，但本细节
  质量最弱——干净的越肩直视镜头例只有 1 张 STRONG；下一轮补搜
  `回眸一笑 女性 真人` 替换 2 张 WEAK。

---

## 5. 低头 (look down / pitch down)

- 搜图关键词：`女性 低头 面部照片` + `女生 低头沉思 面部特写 写真` +
  `女性 垂眸 面部特写`
- 掉落候选（不计入）：4j4j 两条（2020_0115/145851462 与 20130411/
  0cdfae5896）HEAD 均为 000（本机连不上）；52guzhuang HEAD 502；
  bapao.cn HEAD 000；tqqa HEAD 000；shutterstock 首条 media_url 是
  商品页不是图片，未采用。
- 备用（HEAD 200，未计入）：jj20 200619115455-7-1200（浅棕发低头、
  柔和表情）https://lmg.jj20.com/up/allimg/1113/061920115455/200619115455-7-1200.jpg ；
  monijiang eqmfj0kvbuw（头枕交叠手臂低头——手臂姿势 confounder）
  https://img.monijiang.org/hct/2023/09/01/eqmfj0kvbuw.jpg 。

### What

低头 = pitch 向下（收颏）：额头透视缩短、上睑盖住更多虹膜、眉视觉
位置下移、颏收向颈、颏下阴影/褶出现、鼻尖相对下移、发丝向前垂落。
低头改变的是“看得见多少”，不是“长什么样”：眼裂变小是遮盖，鼻变短
是透视——结构本身不动。

### Normal variation （低头时允许变，且只允许这些变）

- 眼裂变小（上睑下盖）；虹膜上部被盖住；视线向下。
- 额头视觉变短；眉视觉下移（位置变，形状不变）。
- 颏收向颈、颏下阴影或浅褶；鼻在投影里变短。
- 发丝向前垂落，可能轻遮额侧。

### Drift from A （低头时出现以下任一 = 漂移）

- 眼形变了（F2：眼裂小是正常，眼变圆/眼距变/内外角变是漂移）。
- 眉形/拱位/粗细变了（F3：眉视觉下移是正常，眉形变是漂移）。
- 鼻梁/鼻尖形变了（F4：投影变短是正常，鼻尖变圆/变翘是漂移）。
- 唇厚/口角变了（F5）；颏突出度变了（F6）；痣移位（F8）。
- 低头被画成“双下巴”或“脸变圆”（F1/F6：收颏的阴影不是多一块肉）。

### Check against A

- F2 只评眼形（杏仁、内外角角度、可见虹膜部分的眼褶），不评眼裂大小；
  闭眼低头（本节 #4）F2 记 Cannot verify，held——闭眼不是“眼形对上了”。
- F3 只评眉形/拱，不评眉的画面高度（低头眉必然下移）。
- F4 只评鼻尖/鼻梁形状，不评鼻的投影长度。
- 低头角度（pitch 度数）[UNMEASURED]（U10）；不编度数，只记角度类
  （轻低 / 深低）+ 与 A 的拍摄条件差。
- 手托腮/手枕臂的低头照（本节多条搜图结果都是这个姿势）手会压下颌、
  改脸轮廓读数——手入镜的低头照只能认姿势大类，不能单独支撑 F1/F6。

### F1–F8 逐项判定 — 低头

| F | 正常变化（可变） | 漂移 = Fail | 无法核实 |
|---|---|---|---|
| F1 脸轮廓 | 额视觉变短、下半脸视觉略长 | 脸变瘦/变圆/变长、下颌宽变了 | 脸 <10% 画高、发遮大半脸 |
| F2 眼距与眼形 | 眼裂变小、虹膜上部被盖 | 眼形变圆/变大、眼距变、内外角变 | 闭眼 → Cannot verify，held |
| F3 眉 | 眉视觉下移 | 眉形/粗细/拱位变了 | 眉被发遮住 |
| F4 鼻 | 鼻投影变短 | 鼻梁直度、鼻尖形/大小变了 | 鼻尖出画 |
| F5 唇/口 | 无 | 唇厚、嘴宽、丘比特弓、口角变了 | 嘴被手/臂遮住 |
| F6 颏与下颌线 | 颏下阴影/浅褶 | 颏突出度变、双下巴增减、下颌线变 | 下颌被手/臂压住 |
| F7 耳 | 无 | 耳大小/形状/外张变了 | 耳被发遮住 |
| F8 痣/斑 | 无 | 痣移位/消失/新增 | 痣被垂发遮住 → Cannot verify，held |

### 5 张图来源

1. USABLE — 低头沉思、长黑发、无手入镜；但 HEAD 403（duitang 防盗链），
   按 round 2 惯例保留 URL + thumbnail fallback 并标注，不冒充可直取。
   media: https://c-ssl.dtstatic.com/uploads/item/202006/02/20200602210649_ndEzX.thumb.1000_0.jpeg (HEAD 403)
   thumbnail fallback: https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQNevKY9iLCRLkW4MqD71pglm8MGdzgwSUbZjaR3WzVEg16U_JZG8_bO3J5bPEn1kfMIdB6aCiEPbKOx7bsNzKQtw4Ex?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXq5J_VxpMYjfTahAxuQkCihnxG-ByTHRTrAC0_SmGpog&oe=6B11E127
   page: https://www.duitang.com/blog/?id=1248451138
2. USABLE — 特写、长棕发、低头沉思表情；http 链接。
   media: http://image.uczzd.cn/8221478296172470196.jpg?id=0 (HEAD 200)
   page: http://fnet6.cinoxi.com/baike/022e690862.html
3. USABLE — 长黑发、低头、手轻触脸颊（手 confounder，F1/F6 读数受扰）。
   media: https://assets.91bee.top/Uploads/newsallpic/2024-09-08/gKS30170754.webp (HEAD 200)
   page: https://91bee.top/artdetail/guomoxiewendachidusipaiDISK3414P-20/
4. USABLE — 侧脸特写、闭眼低头（闭眼 → F2 无法核实，记为“收颏 + 闭眼”
   变体，不作眼形支撑）。
   media: https://img.58tg.com/up/allimg/1111/0P61Q14236/1PP6114236-1-1200.jpg (HEAD 200)
   page: https://www.58tg.com/bz/nxxz/nxmt/23571.html
5. USABLE — 特写、黑发、低头沉思；本条搜图结果未返回 page_url。
   media: http://image.uc.cn/s/wemedia/s/upload/2023/cEbmCp1gsoja0l4/834d3cbcf6d4723d8a4457411603a334.png (HEAD 200)
   page: （本条搜图结果未返回 page_url）
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL。5 张填满，但无 STRONG——
  干净无手的低头特写只有 #1 一张且 HEAD 403；下一轮补搜 `低头看书 女性`
  找无手 STRONG。

---

## 6. 抬头 (look up / pitch up)

- 搜图关键词：`女性 抬头 仰头 面部照片` + `女性 抬头向上看 睁眼 看镜头`
- 掉落候选（不计入）：wmyg.cn 164JVZ2-0.png HEAD 000；bcebos
  e076d77622bc7dc55d4bf0eb5e460596b9142981.jpg HEAD 403；hi168 webp
  HEAD 000。
- 对比例（不计入）：首轮 7 条里除 lisimg 外全部闭眼（birthandmother、
  plastic-surgeon、goodreads、squarespace、myloview、meitulu）——闭眼抬头
  F2 无法核实，证明市面“抬头” stock 照大多不能用于身份核验；
  taotu 2021101611dyirmpojr1i.jpg 是侧脸平视不是抬头，OFF-LABEL。

### What

抬头 = pitch 向上（扬颏）：鼻孔可见度上升、下睑盖住更多虹膜下部、
颏下/颈部拉伸暴露、额头视觉变长、下颌底面暴露、耳在画面里相对下移。
抬头最容易失真的两处是鼻孔（可见度上升 ≠ 鼻孔变大）和下颌（底面
暴露 ≠ 下颌变宽）——可见度变是正常，形状变是漂移。

### Normal variation （抬头时允许变，且只允许这些变）

- 鼻孔可见度上升（看得见鼻孔了，不是鼻孔变大）。
- 下睑上抬、虹膜下部被盖；视线向上。
- 颏下/颈部拉伸、颈纹拉开；额头视觉变长。
- 下颌底面暴露；耳相对下移。

### Drift from A （抬头时出现以下任一 = 漂移）

- 鼻孔形/大小变了（F4：可见度上升是正常，鼻孔变圆/变大是漂移）。
- 鼻尖形/鼻梁直度变了（F4）。
- 眼形变了（F2：下睑上抬是正常，眼变圆/眼距变是漂移）。
- 唇厚/口角变了（F5）；颏突出度变了（F6：底面暴露不是颏变尖）。
- 眉形/拱位变了（F3）；痣移位（F8）。
- 抬头被画成“鼻孔朝天 + 脸拉长”（F1/F4：扬颏的透视不是拉长脸）。

### Check against A

- F4 分开评两件事：鼻孔可见度（可上升）与鼻孔形/大小（不可变）、
  鼻尖形（不可变）；先记 pitch 差这个 confounder，再评分。
- F6：颏突出度在仰视里透视缩短，有仰视 A 才可评；没有仰视 A，
  F6 记 Cannot verify，held，不许拿正面 A 目测仰视颏。
- F2：闭眼抬头（市面 stock 照主流）F2 记 Cannot verify，held——
  闭眼不是“眼形对上了”。本项的 STRONG 必须睁眼向上看。
- 抬头角度（pitch 度数）[UNMEASURED]（U11）；不编度数，只记角度类
  （轻抬 / 深仰）+ 与 A 的拍摄条件差。
- 高机位俯拍“她抬眼看镜头”（本节 #5）是相机角度不是头 pitch：
  脸是仰视、头未必后仰——记为“视线向上”变体，不与“扬颏”混用。

### F1–F8 逐项判定 — 抬头

| F | 正常变化（可变） | 漂移 = Fail | 无法核实 |
|---|---|---|---|
| F1 脸轮廓 | 额视觉变长 | 脸变瘦/变圆/变长、下颌宽变了 | 脸 <10% 画高、头顶裁切 |
| F2 眼距与眼形 | 下睑上抬、虹膜下部被盖 | 眼形变圆/变大、眼距变、内外角变 | 闭眼 → Cannot verify，held |
| F3 眉 | 无 | 眉形/粗细/拱位变了 | 眉被发遮住 |
| F4 鼻 | 鼻孔可见度上升 | 鼻孔形/大小、鼻尖形、鼻梁直度变了 | 鼻孔过曝/反光看不清 → 放大重看 |
| F5 唇/口 | 无 | 唇厚、嘴宽、丘比特弓、口角变了 | 嘴被遮住 |
| F6 颏与下颌线 | 颏下/颈拉伸、颈纹拉开 | 颏突出度变、下颌角变了 | 无仰视 A → Cannot verify，held |
| F7 耳 | 耳相对下移 | 耳大小/形状/外张变了 | 耳被发遮住 |
| F8 痣/斑 | 无 | 痣移位/消失/新增 | 痣在额侧反光里看不清 → 放大重看 |

### 5 张图来源

1. STRONG — 头后仰、向上看、神情安详、睁眼；本条搜图结果未返回
   page_url。
   media: https://dayu-img.uc.cn/columbus/img/oc/1002/f1ef67677e12a085e462462ef86c78dd.jpg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
2. STRONG — 特写、向上看、沉思/惊奇表情、棕发、睁眼；本条搜图结果
   未返回 page_url。
   media: https://picn.huitu.com/pic/20161110/20161110101658038900_0.jpg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
3. USABLE — 黑白特写、头后仰向上看、黑发；黑白 → 肤色/色调无法核验
   （F10/F13 读数受限）。
   media: https://p3-luna.douyinpic.com/img/tos-cn-v-2774c002/osIOIABAZGJBCFDowFAQf3FuI32thEAgQTweBc~tplv-b829550vbb-crop-center:720:720.jpg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
4. USABLE — 侧脸特写、只取眼与上半脸、向上看、明亮光线；半脸裁切
   （F1/F5/F6 读不全）。
   media: https://images.madouyuepai.com/Fk0CaWG86hkkpoA-oqZYKK-3q6Qt-midimg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
5. USABLE — 高机位俯拍、她抬眼直视镜头；相机角度变体（视线向上、
   头未必后仰），不与扬颏混用。
   media: https://ocdn.eu/images/pulscms/NTU7MDA_/1073111b633c9f1d5341851e47735728.jpeg (HEAD 200)
   page: （本条搜图结果未返回 page_url）
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL。5 张填满。

---

## §7. Cross-item notes （六项共用的判定提醒）

1. **笑与不笑是一对。** 笑 B 必须先过不笑 B：同一张脸，不笑时认不出，
   笑时更认不出。笑测试的 F12 豁免只豁免 F12 本身，不豁免 F1–F8。
2. **侧脸、回头、低头、抬头是四种角度，不是一回事。** 侧脸是 yaw，
   低头/抬头是 pitch，回头是 yaw + 颈扭转 + 三-quarter 脸；四项的
   参考角各不相同，不许用一张三-quarter A 覆盖全部四项。
   角度不在参考集 = cannot verify，held——这是 M2 的原话，不是本文件
   的新规则。
3. **闭眼 = F2 无法核实。** 低头、抬头搜图里闭眼占多数；闭眼照只能认
   姿势大类，不能支撑眼形。凡是闭眼的支撑图，本文件都已在条目里写明，
   不冒充眼形证据。
4. **手入镜 = F1/F6 读数受扰。** 手托腮、手托下巴、手枕臂都会压改下颌
   轮廓；手入镜的图只认姿势，不单独支撑脸轮廓/下颌线。
5. **黑白照 = 肤色无法核验。** 黑白抬头照（§6 #3）不支撑 F10/F13。
6. **鞋块不受表情/姿势测试影响。** 六项全是脸的测试；B 若为配合表情/
   姿势改了鞋（跟变矮、红底变没、防水台出现），那是鞋块失败，另记，
   不混进脸的 F1–F8。

## §8. 未量清单 [UNMEASURED] — 共 15 项（本轮未量数）

以下每一项都量不出，本文件如实记为没量，不编数；ArcFace 阈值冲突
保留、未定，不编造 0.95 cosine 阈值。

| # | 未量项 | 为什么量不出 |
|---|---|---|
| U1 | 笑时嘴角上提毫米数（AU12 位移） | 无来源给该模型的毫米值；A 只有照片，未量 |
| U2 | 笑时颧骨/面颊抬升毫米数（AU6） | 同上 |
| U3 | 笑时眼裂缩小毫米数 | 同上 |
| U4 | 笑时鼻唇沟加深毫米数 | 同上 |
| U5 | 笑时露齿数量/上齿露出毫米数 | 同上 |
| U6 | 不笑基线各 F1–F8 毫米值（A 本身的量） | A 只有照片，未量；单张照片 A 的瞳孔/浮肿/毛孔本就 uncertain（round 3 §10.2） |
| U7 | 侧脸鼻梁投影/鼻尖突出毫米数 | 无来源给该模型的毫米值 |
| U8 | 侧脸下颌线/颏部轮廓毫米数 | 同上 |
| U9 | 回头颈部扭转角度（度） | 无来源给度数；不编 |
| U10 | 低头俯角 pitch（度） | 同上 |
| U11 | 抬头仰角 pitch（度） | 同上 |
| U12 | 三-quarter 与侧脸的分界角度（度） | round 3 M2 已记 UNMEASURED；本轮仍无来源 |
| U13 | 各角度 ArcFace 惩罚表 | 无来源；harness 未校准（M5） |
| U14 | 笑容阶段（微笑→大笑）逐级漂移阈值 | 动态嘴部身份理论阶段（M4.4）；无逐级阈值 |
| U15 | A↔A 上限 / A↔他人下限 / 校准后 ArcFace 阈值 | 需 M5.3 七项校准，全部未做；阈值冲突保留 |

## §9. Tally （本轮数字）

| 细节 | 搜图关键词 | 5 张填满 | STRONG | USABLE | WEAK | OFF-LABEL（对比例，不计入） |
|---|---|---|---|---|---|---|
| 1 笑 | 女性 自然微笑 面部特写 真人照片 | 5/5 | 2 | 3 | 0 | 0 |
| 2 不笑 | 女性 面无表情 中性表情 面部特写 | 5/5 | 2 | 3 | 0 | 2（担忧噘嘴、夸张噘嘴） |
| 3 侧脸 | 女性 侧脸 面部特写 真人照片 | 5/5 | 1 | 4 | 0 | 0 |
| 4 回头 | 女性 回头 回眸 照片 / 女性 回头看镜头 过肩 回眸 | 5/5 | 1 | 1 | 3 | 5（低头侧脸、照镜、plain 侧脸、戴帽肖像、后脑勺） |
| 5 低头 | 女性 低头 面部照片 / 女生 低头沉思 面部特写 写真 / 女性 垂眸 面部特写 | 5/5 | 0 | 5 | 0 | 0 |
| 6 抬头 | 女性 抬头 仰头 面部照片 / 女性 抬头向上看 睁眼 看镜头 | 5/5 | 2 | 3 | 0 | 1（侧脸平视） |
| **合计** | 6 项，10 次搜图 | **30/30** | **8** | **19** | **3** | **8** |

- 覆盖表情/姿势数：**6**（笑、不笑、侧脸、回头、低头、抬头）。
- 每细节 5 张图填满数：**6/6**（30 张 URL，全部只链接、不下载）。
- HEAD 状态：30 条选中 URL 里 29 条 HEAD 200，1 条 HEAD 403（低头 #1，
  已标 thumbnail fallback）；另有 8 条候选 HEAD 000/404/502 已掉落并
  在各节写明，不冒充可用。
- 未量数：**15**（U1–U15，见 §8）。
- 下一轮补搜（不属本轮任务，记在这里）：回头 `回眸一笑 女性 真人`
  替换 2 张 WEAK；低头 `低头看书 女性` 找无手 STRONG。

## Sources

- 笑 / FACS：https://en.cognitivepsychology.com/Smiling （AU12 颧大肌拉
  嘴角向上向外；Duchenne 笑加 AU6 眼轮匝肌，抬颧、眼裂收窄、外眼角纹）
- 笑 / FACS：https://www.cell.com/cms/10.1016/j.isci.2026.115042/attachment/168c87bf-e19f-4643-b6ec-837e25c3ac57/mmc1.pdf
  （AU12 恒伴 AU6；AU25 唇分开可露齿）
- 笑 / FACS：https://pmc.ncbi.nlm.nih.gov/articles/PMC5388439/ （AU12 颧大肌
  斜拉嘴角；AU6 眼轮匝肌抬颧、外眼角鱼尾纹；两者同在即 Duchenne 笑）
- 姿势 / 识别退化：https://iopscience.iop.org/article/10.1088/2634-4386/aebbeb/pdf
  （Vazgecen et al. 2026；基线系统 ±15° 35.13% → ±90° 7.44%，方向证据，
  非本文件通过线）[SINGLE-SOURCE]
- 姿势 / 识别退化：https://facesearching.com/blog/what-is-face-recognition-pose-variation-complete-guide/
  （yaw/pitch/roll 三轴；>~60° yaw 显著更难；非同行评审，方向证据）
- 姿势 / 表情大角度：https://pmc.ncbi.nlm.nih.gov/articles/PMC12842521/
  （>30° 转角传统 FER 方法准确率骤降；表情-姿势耦合增加难度）
- 判定框架：round3-detail-measurement.md（M1 F1–F8/F15、M2 角度、M4.4
  表情独立测试、M5 ArcFace 冲突未校准）；face-and-foot-realism.md
  §0/§8（F1–F8 任一失败打回、脸 <10% 打回、F10 冲突保留）。
- 图片来源：image-search 搜图结果（2026-12-02），每条 URL 原文见各节，
  HEAD 状态见各节标注。
