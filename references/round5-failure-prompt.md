# 第五轮第 1–2 项：失败库系统整理 + 提示词块定稿

日期：2026-12-02。理论学习阶段，**没有作图**。本文件只做两件事：
（A）把此前全部已记录失败系统整理成库；（B）脸块、鞋块、皮肤块定稿，给出最终版提示词块全文。

模型名：爱意。脸：素颜、长直黑发、肤色白、棕色大眼、直鼻、薄唇，右眉上方有一颗小痣，脸 ≥95% 不漂移。
鞋主款：黑色亮面漆皮、尖头、露趾开口只露趾尖、鞋面深弯弧线、针细跟（轴直径 ≤ 约 5 mm）、跟尖黑色、
鞋底鲜红、内里浅色、无防水台、跟四面全黑、跟 ≥120 mm；15 号侧空 D'Orsay 为标准。

## §0 来源与方法

### §0.1 来源（本文件新写内容以外的事实出处）

- 失败现象与修复措辞的事实来源：`references/learning-log.md`（2026-12-02 全部迭代记录：初版、密集循环、
  最终图、鉴赏图反馈）、`references/prompt-templates.md`（最终主提示词、Round 2 修正、Sync-110、Silent 5 回合）、
  `references/heel-anatomy.md`（18 种款式、Round 2、100 站、Sync-110 全部已验细节）、
  `references/face-and-foot-realism.md` §0–§9（脸 F1–F15、足 T1–T15、手 H1–H10、腿/身 L1–L8、融合 X1–X6、
  七维皮肤框架）、`references/round3-detail-measurement.md`（M1–M7 量法）、
  `references/round3-completion.md`（第三轮方法 100% 的结论与未决数字清单）。
- 本文件没有引入上述文件之外的新的鞋/脸事实；凡与上述文件冲突处，以本文件 §0.3 的未决清单为准，不擅自调和。
- 图片支撑：用 `/opt/hatch/bin/image-search`（image-search 技能）按失败现象检索，URL 原样取用，
  **只存 URL，不下载图片**。每条 5 张，目的按用户 2026-12-02 定法：认得出来、分得清，不是证明。

### §0.2 方法

1. 归并：把学习日志里同一现象在不同迭代的多次出现归并为一条（如“后脚鱼嘴 1 趾尖”在密集循环 2 次 + 最终图 + 鉴赏图共出现 4 次，
   只记一条，出现次数写进该条）；把“防水台”按款拆成两条（FB-12 目标鞋不应有台、FB-13 有台款不应丢台），不把正反两条混成一条。
2. 每条五栏固定：失败现象 / 原因（附根因标签 A–E）/ 判定（编号）/ 修复方法（一次只改一个变量）/ 复发检查。
3. 图片验通：全部 85 条 URL 在 2026-12-02 用 HEAD 逐条验过——返回 200 且 Content-Type 为 image/jpeg、image/png、
   image/webp、image/avif 的才保留；403/404/526/000 及非图片响应的 10 条已替换为同类可开链接并重验为 200。
   登录墙（须登录才看的页面）直接去掉：本文件只留图片直链，不留须登录的页面链接；
   其中 Pinterest 图只用其图片 CDN 直链（`i.pinimg.com`，HEAD 200），不留 pinterest.com 页面链接。
4. 视觉内容未逐张目视核对：本次为文本轮次，未下载、未逐张看图；每张图下标注“看什么”，是按检索词与来源页标题定的认图指引，
   不是已目视确认的图注。使用前须目视复核一次：图与“看什么”对不上时，换图不换条，条的判定与修复不变。
5. 毫米数诚实记法：量得出的写数并注来源/条件；量不出的记 [UNMEASURED]，不编数（见 §0.4）。

### §0.3 判定标准（编号体系）

沿用 `face-and-foot-realism.md` §1.6 / §3.3 / §8 的编号，本文件新增鞋块编号 S1–S12：

- **脸 F1–F15**：F1 脸型、F2 眼距眼形、F3 眉、F4 鼻、F5 唇、F6 下巴下颌、F7 耳、F8 痣/斑点（正确侧）、F9 不对称、
  F10 脸部皮肤、F11 发际发型、F12 表情、F13 年龄妆容、F14 取景/脸大小、F15 盲测“同一个人？”（原话记录）。
  **F1–F8 任一失败即 REJECT**；F9–F15 失败记下、隔离变量重测。
- **鞋 S1–S12（本文件新定）**：S1 跟高 ≥120 mm 且轴 ≤ 约 5 mm；S2 跟柱直、四面全黑、在跟杯正下方；S3 跟尖独立小黑帽；
  S4 尖头（直线收敛、尖与底齐平）；S5 鱼嘴计数（每脚恰好 2 趾尖）；S6 两鞋成对一致；S7 红只在底面/底边细线；
  S8 防水台按款有无；S9 鞋面深弯弧线 + 趾缝；S10 内里浅色哑光皮；S11 漆皮单条干净高光；S12 地面接触（按姿势）。
  **S1–S12 任一失败即 REJECT**（鞋块是 §0.2 死底线，见任务 B）。
- **足 T1–T15**：T1 趾数 5、T2 趾长顺序、T3 趾挤压、T4 鱼嘴可见性、T5 ≥120 mm 足弓/跟几何、T6 接触、T7 足背起伏、
  T8 足皮肤、T9 褶纹位置、T10 局部光泽、T11 轻微压痕、T12 踝骨、T13 左右不对称、T14 站/走一致、T15 甲/肤色一致。
  **T1–T5 任一失败即 REJECT**。
- **手 H1–H10**：H1 指 5、H2 指长顺序、H3 指节纹、H4 手背/掌肤有别、H5 指甲；**H1–H5 任一失败即 REJECT**；H6–H10 记下重测。
- **腿/身 L1–L8**：L1 各部位近景有纹理、L2 局部光泽、L3 静脉只在解剖位置、L4 褶纹只在关节/受力处、L5 痣斑一致、
  L6 全身肤色同一人同一光、L7 压痕只在受压处、L8 左右不对称。失败记下重测（L 项无单独 REJECT 线，随 §8 记下重测）。
- **融合 X1–X6**：X1 同一人同身、X2 同光同距、X3 同姿势阶段、X4 各部位无美貌词漂移、X5 七维皮肤各部位答案一致、
  X6 任一 REJECT 项都须可验证（不可验证 = 不通过，留待细节裁切）。
- **根因标签 A–E**（沿用学习日志）：A 取景/几何冲突、B 措辞太弱或含糊、C 跨模型混淆、D 模型先验/默认、E 单帧物理不可能。
  同一失败用同一修复措辞出现两次，根因是 A 或 C，不是 B。
- **步态 8 项**（行走姿势专用，见任务 B §B.5）：任一失败即行走图 REJECT。

### §0.4 未决与未量清单（不编数）

- **ArcFace 阈值未定**：来源冲突 0.28 / 0.30 / 0.35–0.40 / 0.40 / 0.6 / 0.75–0.85 / ≥0.90（另有模型专属 0.1838）。
  **不要编造 0.95 的 ArcFace 阈值**——“脸 ≥95%”是用户身份标准，不是 ArcFace 余弦值。95% 以 F1–F8 项检 + F15 盲测判定。
  校准办法见 `round3-detail-measurement.md` M5：须先测 A↔A（上限）与 A↔他人（下限），定 embedder + 对齐方式后才定线；未校准前不设线。
- **F10 拒收状态冲突未决**：§0.1 说 F9–F15 失败 = 记下重测；§8 说 F10 失败 = REJECT。未决期间按 §8 记录为 REJECT，并标注冲突。
- **毫米数未量**：鱼嘴开口宽/高（mm）[UNMEASURED]；红底细线厚度“约 2–3 mm”为侧视估计，非实测；
  鞋面深度（mm）[UNMEASURED]；嘴部 192 处标注 [UNMEASURED]（见 round2 嘴部文件）；
  120 mm 前掌负重约 85–90% 为外推估计，非 120 mm 实测；后脚转 30–45° 为本项目实测范围，非发表数字；
  spool 跟宽（mm）全网无发表数，用腰 ≈ 顶/底宽 60% 的比例代替，绝不编毫米数；
  Very Prive 防水台无统一精确数，按版本记 15 / 17 / 20 mm，不编一个通用数。
- **脸型 757 项冻结**：用户 2026-12-02 19:52 定，脸型 757 个不动，不补到 1000；本文件不改该数。

---

## 任务 A · 失败库（17 条）

总计 17 条。每条 5 张图，共 85 张图（URL 直链，HEAD 200 已验，见 §0.2 方法 3–4）。
出现次数指学习日志里该现象被记录的次数（含重复出现）。

### FB-01 · 脸漂移：B 不是 A，是“表妹/表姐”

- **失败现象**：B 的脸与原图 A 对不上：眼距、鼻形、唇形、下巴、脸型中至少一项变了；整体仍像个漂亮女人，但不是同一个人。
- **原因**：根因：D（模型通用漂亮脸先验）+ B（身份词太笼统，如 beautiful/gorgeous）为主；也可能是 C（身份适配器与风格通道互相漏）。同一修复措辞失败两次，根因按 A 或 C 复核，不再只改措辞。
- **判定**：判定：F1–F8 任一失败即 REJECT；F15 盲测“表姐/表妹”即 Fail。F1（脸型）、F2（眼距眼形）、F4（鼻）、F5（唇）为本条高发项。
- **修复方法**：只改一个变量：恢复原图 A 作唯一锚点（绝不用上一张 B 作参考），身份块逐字复用，删掉全部通用美貌词，CFG 固定在低—中段；全身照加脸部细节重绘（ADetailer 类区域重绘）后再验。脸小到无法判断时不判通过，判“无法验证”= REJECT。
- **复发检查**：复发检查：每张 B 都与原图 A 并排、同比例、不翻转对照 F1–F8；F15 换新鲜视角盲测；连续两张 B 都漂移即停下，改适配器（PuLID / InstantID / FaceID 路线只换其一），不连改提示词+适配器。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 两张相似但不同人的脸并排：认“像但不是同一个人”的感觉 — [tvovermind.com](https://tvovermind.com/wp-content/uploads/2025/11/69172c65028be-unrelated-look-alikes-15-5eac113c1b950__700.jpg)
  2. 同上：无关长相相似者对照 — [www.pickchur.com](https://www.pickchur.com/wp-content/uploads/2014/01/Doppelgangers-4.jpg)
  3. 同上：双胞胎/替身式相似对照 — [enlightio.com](https://enlightio.com/wp-content/uploads/2023/04/doppelganger-definition-examples.png)
  4. 同上：相似脸对照 — [www.lavamind.com](https://www.lavamind.com/wp-content/uploads/2022/02/brunelle-og.jpg.jpg)
  5. 同上：相似脸对照 — [cloudfront.slrlounge.com](https://cloudfront.slrlounge.com/wp-content/uploads/2013/11/Unrelated-Doppelgangers-5.jpg)

### FB-02 · 脸被裁出画面 / 脸太小无法验证

- **失败现象**：B 里脸在额头/下巴处被切掉一半，或全身照里脸占画面高度 < 约 10%，F1–F8 根本量不了。
- **原因**：根因：A（取景几何冲突：低机位近拍脚 + 全脸同框互相打架）。模型越想拍清鞋越收紧画框，头先出画。
- **判定**：判定：F14 Fail / Cannot verify = REJECT（不是“放过”）。脸 < 约 10% 画高即无法验证，同样判 REJECT。
- **修复方法**：拆成两张拍：Hero 全身照（2.5–3 m、腰高机位、头顶与鞋底都留空）；鞋细节照（踝高低机位、只拍脚）单独拍。绝不在同一张图里同时要“低机位近拍脚 + 全脸”。
- **复发检查**：复发检查：出图先量脸占画高比例与头顶/下巴是否完整；全身照脸小必须走脸部细节重绘后再验 F1–F8，不直接用宽幅图验身份。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 取景失误、主体被切出画面的示例 — [pic-chan.net](https://pic-chan.net/c/license/images/0226c7.jpg)
  2. 同上：画面裁切失误对照 — [wl-brightside.cf.tsp.li](https://wl-brightside.cf.tsp.li/resize/728x/jpg/166/908/6af25c535c8364c6a508a905c4.jpg)
  3. 同上：裁切失误对照 — [static.boredpanda.com](https://static.boredpanda.com/blog/wp-content/uploads/2026/03/328327263_9076193322421443_2703501721266771998_n-69afd2e0963ff__700.jpg)
  4. 同上：裁切失误对照 — [www.walsworthyearbooks.com](https://www.walsworthyearbooks.com/wp-content/uploads/2024/04/3-768x307-1-480x192.png)
  5. 同上：裁切失误对照 — [tvovermind.com](https://tvovermind.com/wp-content/uploads/2025/11/691568eb0926c-IMG_20180420_223308-5adacf06b240d__700.jpg)

### FB-03 · 后脚鱼嘴露 0 个或 3+ 个趾尖（已修正 2026-12-03：只露 1 个趾尖不再是失败，用户 2026-12-02 定 1–2 个都可；两脚趾尖数不一致见 FB-05）

- **失败现象**：前脚鱼嘴露 2 趾尖，后脚鱼嘴只露 1 趾尖（被挤成一个尖）。在最终图与鉴赏图里反复出现，加宽开口的措辞改了两次仍不生效。
- **原因**：根因：A（几何遮挡：侧面站姿下后脚开口朝向背离镜头，再宽的开口措辞也照不到）+ 动态滑移（走约 10 分钟后脚前滑，2 趾尖变 1 趾尖）。不是 B（措辞不够强）。
- **判定**：判定：S5（鱼嘴计数）Fail；T4（鱼嘴可见性）Fail。两脚鱼嘴趾尖数不一致同时触 FB-05。
- **修复方法**：只改一个变量：后脚向镜头转 30–45°（项目实测范围，非发表数字；< 约 30° 开口仍藏，> 约 45° 脚掌透视缩短、鞋头变钝），两脚不平行；另加前后脚半步错开，防后鞋被前鞋挡住。不再只加宽开口。
- **复发检查**：复发检查：站姿与行走姿势各验一次鱼嘴计数；行走中验（10 分钟滑移规则）；后脚开口后缘与甲床是否朝向镜头。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 鱼嘴开口只露趾尖的近景：认“开口小、只见趾尖”的形态 — [i.pinimg.com](https://i.pinimg.com/736x/f6/f1/7d/f6f17d9f23da37a163e7e2a0710eb482--camps-peep-toe.jpg)
  2. 同上：鱼嘴开口形态对照 — [i.pinimg.com](https://i.pinimg.com/originals/da/6a/c5/da6ac55d7fda3918b6185181a1eacae5.jpg)
  3. 同上：鱼嘴开口形态对照 — [us.v-cdn.net](https://us.v-cdn.net/6025126/uploads/editor/qq/mmjl5kwfq3ku.jpg)
  4. 同上：鱼嘴开口形态对照 — [i.pinimg.com](https://i.pinimg.com/originals/a1/bf/2e/a1bf2e02e89a6d5ff0768dd3a005ebf7.jpg)
  5. 同上：鱼嘴开口形态对照 — [www-s.mlo.me](https://www-s.mlo.me/upen/v/2020/202005/20200508/202005081700568423099.jpg)

### FB-04 · 前脚鱼嘴露 2–3 个趾尖（开口过大）

- **失败现象**：前脚鱼嘴一次露出 2–3 个趾尖，超出“只露趾尖、恰好 2 个”的标准；开口过宽时脚还会前滑，趾尖顶出鞋口。
- **原因**：根因：B（开口措辞“小”被模型理解为“半圆大开口”）+ D（模型默认鱼嘴=凉鞋式大开口）。开口有两个量：宽与高/边缘位置，只写“小”不够。
- **判定**：判定：S5 Fail；T4 Fail。3–4 趾尖露出 = 开口过宽，或鞋小/脚前滑。
- **修复方法**：只改一个变量：开口定形为“小椭圆/半圆/水滴形，后缘在甲床之前、上缘在趾甲之上，恰好露出第 1、2 趾尖”；趾尖数与总趾数同时写明（每脚 5 趾、只见 2 趾尖）。
- **复发检查**：复发检查：数每只脚可见趾尖数（=2 才过）；看趾甲是否被开口上缘横切、趾尖是否顶出前缘；行走姿势复验一次。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 鱼嘴鞋多趾尖露出的形态：认“开口大、趾尖多”的样子 — [chicevolve.com](https://chicevolve.com/cdn/shop/products/1135476586590.jpg?v=1681534688)
  2. 同上：鱼嘴多趾露出对照 — [down-ph.img.susercontent.com](https://down-ph.img.susercontent.com/file/sg-11134201-82595-mumm8fd764n866)
  3. 同上：鱼嘴多趾露出对照 — [img.kilimall.com](https://img.kilimall.com/kenya/shop/store/goods/6364/2020/09/6364_06533299692338495.jpg?x-image-process=image/format,webp/resize,w_720)
  4. 同上：鱼嘴多趾露出对照 — [img.kilimall.com](https://img.kilimall.com/c/obs/seller/100009759/goods_image/251017044149_55a1a3c538783944f41b380796c8ad8a.jpg)
  5. 同上：鱼嘴多趾露出对照 — [s11.badu.bg](https://s11.badu.bg/photos/2350966/800x800_69f2afb7bdeec.jpg)

### FB-05 · 两脚鱼嘴不统一 / 左右鞋不成对

- **失败现象**：两只鞋开口大小、形状、位置不一样，或左右鞋根本不是同一款（异色、异形、一只尖头一只圆头）。
- **原因**：根因：C（模型把两只脚当两个独立物体画）+ A（后脚被前脚遮挡，模型补画了一只“大概像”的鞋）。真鞋是同一楦的镜像对，失配是品控缺陷类。
- **判定**：判定：S6（成对一致）Fail；X1（同一人、同一双鞋）Fail。任一 S 项失配即 REJECT。
- **修复方法**：只改一个变量：写死“两只鞋同一楦的镜像对，开口大小、形状、位置完全相同”；后脚转 30–45° + 半步错开，让两只开口都看得见再验。
- **复发检查**：复发检查：并排比对两只鞋的鞋头、开口、跟形、红底四项，逐项打勾；脚不对称（约 60–80% 的人双脚不等）不等于鞋不对称，分开记。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 左右脚穿不同鞋的示例：认“不成对”的样子 — [substackcdn.com](https://substackcdn.com/image/fetch/$s_!YDqo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F55912d8d-114c-40e0-9e19-e5d1430cb00c_5712x4284.jpeg)
  2. 同上：左右鞋不一致对照 — [www.allaboutlean.com](https://www.allaboutlean.com/wp-content/uploads/2019/02/Two_different_shoes_on-1024x819.jpg)
  3. 同上：左右鞋不一致对照 — [www.wordsjournal.com](https://www.wordsjournal.com/wp-content/uploads/2020/02/bigstock-Two-different-types-of-shoes-o-343784368-1024x606.jpg)
  4. 同上：左右鞋不一致对照 — [media.didyouknowfacts.com](http://media.didyouknowfacts.com/wp-content/uploads/2021/05/two-different-shoes-39189.jpeg)
  5. 同上：左右鞋不一致对照 — [wl-sympa.cf.tsp.li](https://wl-sympa.cf.tsp.li/resize/728x/jpg/643/7d6/0d51b75f8c89e6037c6ca5cdec.jpg)

### FB-06 · 前跟后缘发红 / 跟柱沾红

- **失败现象**：前脚跟柱后缘有一道红色，整条跟不是全黑。最终图与鉴赏图都出现过。
- **原因**：根因：C（跨模型混淆：把 Lady Z 跟背红色的真实款细节漏进了目标鞋）。红底只在鞋底底面，跟柱四面都应是黑漆皮。
- **判定**：判定：S2（跟柱四面全黑）Fail；S7（红只在底边）Fail。见红在跟柱上即 REJECT，不论多细。
- **修复方法**：只改一个变量：鞋块写死“跟柱前、后、左、右四面全黑漆皮，跟柱上任何位置都没有红色；鲜红只在鞋底底面，侧视只是一条细红线；不要把跟背涂红（Lady Z 款除外）”。
- **复发检查**：复发检查：侧视 + 后视各看一次跟柱四面；后视图专门验跟背后缘与跟帽；红底线是否只在底边、连续不断。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. Lady Z 款实物：跟背带红是该款的真实特征——认清它，分清它不是目标鞋 — [cms.brnstc.de](https://cms.brnstc.de/product_images/1122x1536_retina/cpne/media/images/product/26/1/100304742013000_0_1768521600000.jpg)
  2. 同上：Lady Z 跟背红对照 — [images.vetirapp.com](https://images.vetirapp.com/vetirapp-images/products/69749c4d9c190969c35a6d60/3.webp)
  3. 同上：Lady Z 跟背红对照 — [n.nordstrommedia.com](https://n.nordstrommedia.com/it/214f18e9-93f2-479c-b265-f4ab5276fd9c.jpeg?trim=color&w=350&h=536)
  4. 同上：Lady Z 跟背红对照 — [image-raw.reversible.com](https://image-raw.reversible.com/raw_images/cd8b9c9a7de674050c8c6e82cecf0bae1149373298d27f44199fbca524a474b9.webp)
  5. 同上：Lady Z 跟背红对照 — [images.vetirapp.com](https://images.vetirapp.com/vetirapp-images/products/6a089142a6e9fb1a0d18b67a/main.webp)

### FB-07 · 跟不够针细：跟轴粗、跟像楔形/柱子

- **失败现象**：跟轴画得比约 5 mm 粗得多，像粗跟、楔形跟或小方柱；鞋头再尖也救不回来，一眼就不是针细跟。
- **原因**：根因：D（模型默认细跟≈8–10 mm 量产跟）+ B（只写 thin 不写数字）。真品意式细跟轴 ≤ 约 5 mm、内藏钢芯，低于此模型画不出来。
- **判定**：判定：S1（跟高 ≥120 mm 且轴 ≤ 约 5 mm）Fail。跟轴毫米数量不出时记 [UNMEASURED]，不编数；但“明显粗于铅笔”可直接判 Fail。
- **修复方法**：只改一个变量：鞋块写死“针细跟，轴直径 ≤ 约 5 mm、比铅笔细、钢芯、从跟座到地面一根均匀黑柱、无层叠纹”；正面图验不出粗细时改侧面图验，不在正面图上空判。
- **复发检查**：复发检查：侧视量跟轴与鞋底厚度之比；跟座最宽、向下急剧收细、地面处 <1 cm；跟尖是独立小黑胶帽，不是跟柱本身变红变粗。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 粗跟/ chunky 跟实物：认“粗、方、墩”的跟形，与针细跟分清 — [i.pinimg.com](https://i.pinimg.com/originals/a7/be/5d/a7be5d3b9dafc587010cd4a4fb825e9f.jpg)
  2. 同上：粗跟对照 — [m.media-amazon.com](https://m.media-amazon.com/images/I/51X1ahcctnL.jpg)
  3. 同上：粗跟对照 — [m.media-amazon.com](https://m.media-amazon.com/images/I/61GBGrMYzWL.jpg_BO30,255,255,255_UF750,750_SR1910,1000,0,C_QL100_.jpg)
  4. 同上：粗跟对照 — [down-tw.img.susercontent.com](https://down-tw.img.susercontent.com/file/sg-11134201-22110-k1zdvh0kyvjv61@resize_w1920_nl.webp)
  5. 同上：粗跟对照 — [cdn.shopify.com](https://cdn.shopify.com/s/files/1/0249/9520/1127/products/20170107091008463121_750.jpg?v=1671089977)

### FB-08 · 跟弯曲 / 前倾 / 与腿粘连 / 断裂感

- **失败现象**：跟柱弯了、前倾了、跟与小腿后侧粘成一片没有空隙，或看起来像要折断。
- **原因**：根因：A（几何：跟柱必须在跟杯正下方、近垂直，跟与腿之间须有可见空隙；模型常把跟画成腿的延长线）+ E（单帧里又要高跟又要腿直的透视矛盾）。
- **判定**：判定：S2 Fail。跟不直、跟不在跟杯正下方、跟腿无空隙，任一即 REJECT。
- **修复方法**：只改一个变量：写死“跟柱笔直不弯、略向后斜、位于跟杯正下方，跟柱与小腿后侧之间有可见空隙；踝居跟上、跟腱直入跟杯”。
- **复发检查**：复发检查：侧视画一条跟柱中线，看是否直、是否落在跟杯正下方；看跟腿之间有无空隙；行走中验跟柱全程不弯、不晃（步态 8 项第 8 条）。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 跟断裂/弯折的实物：认“跟柱不直、受力断点”的样子 — [www.walkjogrun.net](https://www.walkjogrun.net/wp-content/uploads/2017/01/heel-break3.jpg)
  2. 同上：跟弯折对照 — [akiramirai-english.com](https://akiramirai-english.com/wp-content/uploads/2025/09/412-1024x515.avif)
  3. 同上：跟弯折对照 — [i.pinimg.com](https://i.pinimg.com/736x/5e/12/3b/5e123b4d54592bdd4eda972a960697ac.jpg)
  4. 同上：跟弯折对照 — [extrim.vn](https://extrim.vn/_next/image?url=%2Fimages%2Fblog%2Fmeo-sua-giay-cao-got-huong-dan-tu-chuyen-gia-cover.webp&w=828&q=75)
  5. 同上：跟弯折对照 — [cdn.administrace.tv](https://cdn.administrace.tv/2021/11/02/medium/dcb2835c569333ed02d659fa0fda1ce4.jpg)

### FB-09 · 跟尖缺失 / 跟尖不是小黑帽（发红、发亮金属色）

- **失败现象**：跟尖画没了、跟柱直接戳地，或跟尖是红色/银色金属（磨掉露出钢芯的样子）。
- **原因**：根因：D（模型默认跟尖=跟柱末端，不画独立帽）+ 磨损混淆（银色=磨穿露钢芯，是旧鞋状态，不是新鞋）。
- **判定**：判定：S3（跟尖）Fail。跟尖缺失或变色即 REJECT。
- **修复方法**：只改一个变量：写死“跟尖是独立小黑橡胶帽、约 5 mm 宽、哑光黑、装在金属销上，与亮面跟柱有材质分界”。新鞋默认不用磨损层。
- **复发检查**：复发检查：放大看跟底：有无独立黑帽、有无哑光/亮面分界；跟尖是否触地（站姿）或轻触/悬空（行走）；磨损款另走“旧鞋变体”提示词，不混入主提示词。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 跟尖维修/更换的实物：认“跟尖是独立小帽”的结构 — [grainedeshoes.com](https://grainedeshoes.com/wp-content/uploads/2026/08/Reparer-un-embout-de-talon-casse-sur-escarpins-Eden-Shoes-768x512.jpg)
  2. 同上：跟尖结构对照 — [sapateiromanaus.opolo.com.br](https://sapateiromanaus.opolo.com.br/images/sapateiro-realizando-troca-de-salto-em-um-calcado-em-manaus-o-polo-sapateiro-manaus-7.webp?v=376aac8d-d22d-4e61-bf1a-cfdc19aeeab7)
  3. 同上：跟尖结构对照 — [m.media-amazon.com](https://m.media-amazon.com/images/I/61sQEbzNDlL.jpg)
  4. 同上：跟尖结构对照 — [m.media-amazon.com](https://m.media-amazon.com/images/I/71gBcBdr0ML.jpg)
  5. 同上：跟尖结构对照 — [a.storyblok.com](https://a.storyblok.com/f/57003/970x630/7addeac09a/mister_minit__untitled_design_2.png)

### FB-10 · 红底缺失 / 发淡 / 只剩一段 / 被画成大红块

- **失败现象**：侧视看不到红底，或红发淡、发粉，或只有前掌一段，或红底画成一大块红侧墙。
- **原因**：根因：B（只写 red sole 不写位置与厚度）+ D（模型默认黑鞋配黑底）。真品红底 Pantone 18-1663 TPX 三层亮漆，侧视是一条连续细线。
- **判定**：判定：S7 Fail。红底缺失、发淡、不连续、成块，任一即 REJECT。
- **修复方法**：只改一个变量：写死“鲜红亮漆 Pantone 18-1663 TPX，只在鞋底底面，侧视沿底边从鞋头到跟尖连续一条细红线（约 2–3 mm，侧视估计），绝不大块红、绝不涂上鞋面或跟柱”。
- **复发检查**：复发检查：侧视从鞋头到跟尖追踪红线是否连续；红是否只在底边；红是否鲜亮带蓝调、无橙/粉调。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 黑底黑漆皮鞋实物：认“没有红底”的样子，与目标鞋分清 — [i.pinimg.com](https://i.pinimg.com/736x/a8/e9/83/a8e98307fc183a8d82fc2fcd6834bd8a.jpg)
  2. 同上：无红底对照 — [content.rozetka.com.ua](https://content.rozetka.com.ua/goods/images/original/356978024.jpg)
  3. 同上：无红底对照 — [www.jessicalondon.com](https://www.jessicalondon.com/dw/image/v2/BBKT_PRD/on/demandware.static/-/Sites-masterCatalog_Roamans/default/dwb2389cfa/images/hi-res/0050_21545_mc_8629.jpg?sw=653&sh=940&sm=fit&q=90&strip=false)
  4. 同上：无红底对照 — [jcpenney.scene7.com](https://jcpenney.scene7.com/is/image/JCPenney/DP0117202507051046M?wid=450&hei=450&op_sharpen=1)
  5. 同上：无红底对照 — [derimod.com.tr](https://derimod.com.tr/cdn/shop/files/d366a2dcca0fefd6d85b064218097458_0d7b3735-9e2a-4fa7-8909-a78f79111be6_2048x2048.jpg?v=1732915969)

### FB-11 · 红色漫出：整只跟/鞋面/鞋帮被涂红

- **失败现象**：整只鞋或整条跟被涂成红色（红跟、红鞋面），或红底漫上鞋帮侧墙。
- **原因**：根因：C（红色位置混淆：模型把“红底鞋”理解成“红鞋”）+ B（没写红的边界）。真品红只在底面与底边极窄一线。
- **判定**：判定：S7 Fail；S2 Fail（跟柱沾红时）。红出现在鞋面或跟柱上即 REJECT。
- **修复方法**：只改一个变量：鞋块加否定句“红色只在鞋底底面与底边，鞋面、鞋帮、跟柱四面一律黑色；不要画红跟、红鞋面”。
- **复发检查**：复发检查：逐区验红：鞋面无红、跟柱无红、侧墙无红、底边红线连续；与 FB-06（跟背红）分开记——FB-06 是跟背一道红，FB-11 是大面积漫红。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 整只红漆皮细跟鞋：认“红在鞋面/跟身”的样子，与“红只在底边”分清 — [cdna.lystit.com](https://cdna.lystit.com/photos/ruelala/137abfed/christian-louboutin-Red-Kate-100-Patent-Pump.jpeg)
  2. 同上：红色漫出对照 — [i.pinimg.com](https://i.pinimg.com/originals/4b/1d/c0/4b1dc0e819a637f50ea8f5421737b40f.jpg)
  3. 同上：红色漫出对照 — [i.pinimg.com](https://i.pinimg.com/474x/7e/18/bb/7e18bbcfa87cf27d342c460d3e7e7f76.jpg)
  4. 同上：红色漫出对照 — [i.pinimg.com](https://i.pinimg.com/originals/81/d7/0a/81d70a93388f7d2a62583c8ef8fbffed.png)
  5. 同上：红色漫出对照 — [img.staticdj.com](https://img.staticdj.com/6566a680d1c2c2488f957a1bfdce08bd_1080x.jpg)

### FB-12 · 目标鞋出现防水台（应为无防水台）

- **失败现象**：目标鞋（So Kate 式无台款）前掌下画出厚厚的防水台，鞋变成 Very Prive 式有台款；有效坡度从 120 mm 掉到约 100–105 mm。
- **原因**：根因：C（跨模型混淆：Very Prive 的隐藏防水台漏进无台款）+ D（模型默认 120 mm 高跟必配防水台）。
- **判定**：判定：S8（无防水台）Fail。目标鞋前掌下出现任何厚度平台即 REJECT。
- **修复方法**：只改一个变量：鞋块写死“无防水台（0 mm），前掌鞋底 1.8–2.5 mm 薄底，足弓下方镂空、没有填充物”。有台款另用 Very Prive 变体块，不混入主块。
- **复发检查**：复发检查：侧视看前掌底厚与足弓下方是否镂空；算有效坡度 = 跟高 − 台高（目标 120 − 0 = 120 mm）；台高数字按版本写（原版 15–17 mm、新版 20 mm），不编统一数。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 厚防水台鱼嘴高跟鞋实物：认“前掌有厚台”的样子，与无台款分清 — [img.staticdj.com](https://img.staticdj.com/ac2346492f28bf447b36b1fca762aad0_650x.jpg)
  2. 同上：厚防水台对照 — [cdn.img.yiiall.com](https://cdn.img.yiiall.com//20230811/fea/d5e/fead5e3c5aee719041c8fe160f5c09b7.jpg)
  3. 同上：厚防水台对照 — [hotttrendz.com](https://hotttrendz.com/cdn/shop/files/516adBz4f5L_7b526d1a-9bd6-4308-b153-24e5afee68ed.jpg?v=1773019390&width=1600)
  4. 同上：厚防水台对照 — [i.pinimg.com](https://i.pinimg.com/originals/99/39/ba/9939ba6ea4f04f10343219f5afe8eeb0.jpg)
  5. 同上：厚防水台对照 — [i5.walmartimages.com](https://i5.walmartimages.com/seo/Danielle-Women-s-Classy-Elegant-Peep-Toe-Pumps-with-6-Stiletto-High-Heels-1-5-Platform-Handmade-to-perfection-Size-5_7fddd449-8597-412c-877d-bfa811f5ef6a.f8e8762e3505d8d2a3ee89c860e4dbea.jpeg?odnHeight=573&odnWidth=573&odnBg=FFFFFF)

### FB-13 · 防水台丢了（有台款画成无台款）

- **失败现象**：Very Prive 式有台款画成了无台薄底款：前掌平台消失，鞋头贴地、坡度变陡，与该款实物不符。
- **原因**：根因：C（反向混淆：无台款的“无防水台”措辞漏进有台款）+ B（只写 platform 不写位置与厚度）。
- **判定**：判定：S8（有台款须有台）Fail——仅适用于明确指定有台款的生成；目标无台款不适用本条。
- **修复方法**：只改一个变量：有台款变体块写死“隐藏式防水台 15–20 mm（按版本：原版 15–17 mm、新版 20 mm），只在前掌下、最厚在前方向腰部收薄、黑色、底边只一条细红线；足弓仍镂空”。
- **复发检查**：复发检查：侧视看前掌是否垫高、台体是否只在前掌；有效坡度 = 120 − 台高；绝不把 FB-12 与 FB-13 的修复措辞同时写进同一提示词。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. So Kate 无台款侧面实物：认“前掌薄底、足弓镂空”的样子，与有台款分清 — [editorialist.com](https://editorialist.com/thumbnails/600/ml/2026/3/041/322/786/41322786~black_1786901484474_0.webp)
  2. 同上：无台款对照 — [editorialist.com](https://editorialist.com/thumbnails/600/ml/2026/6/043/558/714/43558714~black_1782767890956_0.webp)
  3. 同上：无台款对照 — [www.picclickimg.com](https://www.picclickimg.com/fhQAAOSwMC5l3iAh/Christian-Louboutin-So-Kate-120-Pointed-Toe-Stiletto.webp)
  4. 同上：无台款对照 — [editorialist.com](https://editorialist.com/thumbnail/600/ml/2026/3/041/349/366/41349366~black_1786912419904_0.webp?width=600&quality=60)
  5. 同上：无台款对照 — [editorialist.com](https://editorialist.com/thumbnails/600/ml/2025/12/039/844/060/39844060~nude_1792180405291_0.webp)

### FB-14 · 鞋头形状不对：圆头 / 香蕉弯 / 鹰嘴钩

- **失败现象**：鞋头画成圆头、方头，或尖头向上弯成香蕉、向下钩成鹰嘴；或尖头过长成针。
- **原因**：根因：D（模型默认圆头/杏仁头）+ B（只写 pointed 不写收敛线）。真品 So Kate 尖头是直线收敛、尖与鞋底齐平、尖前约 1 cm 为空。
- **判定**：判定：S4（尖头）Fail。圆头、方头、香蕉弯、鹰嘴钩、尖头不对称，任一即 REJECT。
- **修复方法**：只改一个变量：写死“细长针尖鞋头、直线收敛、尖与鞋底齐平、不上翘不下钩，趾尖在鞋头宽处平放、尖前为空（约 1 cm 空隙）”。
- **复发检查**：复发检查：侧视看鞋头中线是否直、尖是否与鞋底齐平；左右鞋头形状是否镜像一致；鱼嘴开口是否切在长尖顶部的曲线上、不是横切鞋尖。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 圆头高跟鞋实物：认“圆头”的样子，与针尖头分清 — [media.kohlsimg.com](https://media.kohlsimg.com/is/image/kohls/7602786?wid=1000&hei=1000&op_sharpen=1)
  2. 同上：圆头对照 — [godomall-storage.cdn-nhncommerce.com](https://godomall-storage.cdn-nhncommerce.com/3edd97a27fd548ead455e4c470a74819/goods/1000000197/image/main/1000000197_main_12.jpg)
  3. 同上：圆头对照 — [cdnimg.dreampairs.com](https://cdnimg.dreampairs.com/thumbnail/600x600/dreampairs/product/product/2025-12-22/1245/05:36--04fe4e74a2546f5a2dd50358bf6dc30d.jpg)
  4. 同上：圆头对照 — [www.picclickimg.com](https://www.picclickimg.com/ZXUAAOSwcplmD7hU/Women-s-Shoes-Round-Toe-High-Heels-Pumps-Party.webp)
  5. 同上：圆头对照 — [cdn.shopify.com](https://cdn.shopify.com/s/files/1/0267/3737/7324/products/PG.WNDYLAN3-BLKLL.PZ_5000x.jpg)

### FB-15 · 鞋面太高 / 无趾缝（Vamp 过高、开口闭合）

- **失败现象**：鞋面盖住脚趾根部、看不到趾缝，鞋变成闭口高帮泵；或鞋面弧线太平，没有深弯弧线。
- **原因**：根因：B（只写 deep vamp 不写弧线与趾缝位置）+ D（模型默认高鞋面=更合脚）。趾缝来自低开深弯鞋面，不是开口大小。
- **判定**：判定：S9（鞋面/趾缝）Fail。无趾缝、鞋面压趾节、鞋面与脚背有空隙或勒出肉棱，任一即 Fail。
- **修复方法**：只改一个变量：写死“深弯低开鞋面、一条平滑深弧线、露出第 1、2 趾根部趾缝；鞋面贴合脚背、无空隙、无肉棱；鞋面是唯一固定装置（无带、无拉链、无扣）”。
- **复发检查**：复发检查：看趾缝是否在第 1、2 趾根部、是否只露趾根不露趾节；鞋面弧线是否一根平滑深弧；鞋面与脚背是否贴合。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 闭口高鞋面高跟鞋实物：认“鞋面盖住脚趾、无趾缝”的样子 — [m.media-amazon.com](https://m.media-amazon.com/images/I/51liXSy8GkS.jpg)
  2. 同上：高鞋面对照 — [cdn.shopify.com](https://cdn.shopify.com/s/files/1/0716/8504/6562/products/1845524197170.jpg?v=1679150469)
  3. 同上：高鞋面对照 — [shoefreaks.ca](https://shoefreaks.ca/cdn/shop/products/dagger-12-b05.jpg?v=1622087186)
  4. 同上：高鞋面对照 — [images.squarespace-cdn.com](https://images.squarespace-cdn.com/content/v1/5c791cb44d546e505ef2624c/1551713632269-W46CXHUDP4O5VLDC5VMV/ke17ZwdGBToddI8pDm48kFQQgP34qnCpeHaeAOzTt7pZw-zPPgdn4jUwVcJE1ZvWQUxwkmyExglNqGp0IvTJZamWLI2zvYWH8K3-s_4yszcp2ryTI0HqTOaaUohrI8PICHnXC1b9smDvYLPdL-DS7U1pkhCtl83kemXd5r3C5ngKMshLAGzx4R3EDFOm1kBS/OffWhite_Curved_Side.jpg)
  5. 同上：高鞋面对照 — [di2ponv0v5otw.cloudfront.net](https://di2ponv0v5otw.cloudfront.net/posts/2018/07/04/5b3dba6307003a0b79fce301/m_5b3dba65df0307a8063be4a7.jpeg)

### FB-16 · 地面接触错：鞋悬空 / 跟尖不触地（站姿）/ 前掌不贴地

- **失败现象**：站姿下跟尖悬空、鞋浮在地面上，或前掌底面不贴地；或行走姿势里跟尖像低跟鞋一样实踩地面。
- **原因**：根因：A（姿势与接触矛盾：120 mm 站姿须双跟尖触地、行走须跟尖轻触/悬空；模型常混用）+ E（单帧同时要“脚尖点地 + 跟尖实踩”）。
- **判定**：判定：S12（地面接触）Fail；T6（足/鞋接触）Fail。站姿跟尖悬空即 REJECT；行走跟尖实踩（硬阴影+承重）即 Fail。
- **修复方法**：只改一个变量：按姿势写死接触句。站姿：“双跟尖触地、短硬接触影”。行走：“跟尖悬空或轻触、影子淡短、鞋底前掌先着地、跟是后随稳定器”。绝不在行走提示词里写“双跟尖触地”。
- **复发检查**：复发检查：站姿验双跟尖触地+前掌全贴；行走验悬空（有空隙、无影）与轻触（触地、淡短影、跟柱不受力）二分法；步态 8 项全过才放行走图。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 悬浮鞋展示图：认“鞋底不贴地、没有接触影”的样子 — [m.media-amazon.com](https://m.media-amazon.com/images/I/518UIOhyqxL._UF894,1000_QL80_.jpg)
  2. 同上：悬空对照 — [cdn.shopify.com](https://cdn.shopify.com/s/files/1/0807/7053/1606/files/9A5E6C3C-2567-4C7B-AFA9-8F9953669355.jpg?v=1691713936)
  3. 同上：悬空对照 — [cbu01.alicdn.com](https://cbu01.alicdn.com/img/ibank/O1CN0173OCuW23g7uvvRUDq_!!2216981967284-0-cib.jpg)
  4. 同上：悬空对照 — [khdisplay.com](https://khdisplay.com/wp-content/uploads/2024/04/shoe-display-4-768x768.jpg)
  5. 同上：悬空对照 — [cbu01.alicdn.com](https://cbu01.alicdn.com/img/ibank/O1CN01cW1NII1rvtxWVGs1v_!!2212755485694-0-cib.jpg)

### FB-17 · 皮肤塑料化：全脸/全身磨皮、无毛孔、无光泽分区
- **失败现象**：脸与脚、手、腿的皮肤被磨成无毛孔塑料：无细纹、无毛孔、无静脉、无绒毛，光泽均匀一片（或全哑光一片）。
- **原因**：根因：D（模型默认美颜磨皮先验）+ 修复/放大过度（ReActor、GFPGAN、CodeFormer 磨掉微纹理）。脸与脚同时塑料化时，是同一通用先验拉的，不是两个独立失败。
- **判定**：判定：F10 Fail（脸部皮肤，§8 下记为 REJECT，§0.1 冲突未决见 §0.3）；T8 Fail（足部皮肤）；L1 Fail（全身皮肤）。任一部位塑料化即该部位 Fail。
- **修复方法**：只改一个变量：皮肤块写死七维（见任务 B 皮肤块），删掉 smooth/flawless/perfect skin 类词；降低修复权重，修复前后各验一次 F10/T8。
- **复发检查**：复发检查：近景验毛孔细纹、足背静脉与肌腱、趾节横纹、局部光泽（骨点亮、肉处哑）；脸=手=脚=腿的皮肤须是同一套七维答案（X5）。
- **图片支撑（5 张，URL 直链，不下载；看什么 = 认图指引，使用前目视复核）**：
  1. 过度磨皮/塑料感皮肤示例：认“无毛孔、无纹理、均匀发亮”的样子 — [i.pinimg.com](https://i.pinimg.com/originals/a4/a6/07/a4a607d321cee1d8e80d1c0c0be2dbab.jpg)
  2. 同上：塑料皮肤对照 — [cdn.myportfolio.com](https://cdn.myportfolio.com/8f875c0f-2e71-4af2-912c-31899f9c654b/ece03a62-74e4-4ac5-87a8-ca8d9bc8ea75_carw_16x9x640.jpg?h=9ee73404823e3c1b5cb9f3d11bc54b2b)
  3. 同上：塑料皮肤对照 — [1.prplcdn.com](https://1.prplcdn.com/i/p/482/48238-a1573504176806.jpg?1573504211)
  4. 同上：塑料皮肤对照 — [archive.smashing.media](https://archive.smashing.media/assets/344dbf88-fdf9-42bb-adb4-46f01eedd629/6c3da08c-6edf-45c9-843a-6e4bbfa37a06/beauty58b.jpg)
  5. 同上：塑料皮肤对照 — [www.shefinds.com](https://www.shefinds.com/cdn-cgi/image/quality=80,format=auto,onerror=redirect,metadata=none/https://www.shefinds.com/files/2023/05/Kim-Kardashian.jpg)

### FB-18 · 脸锁不住：换 A 也出同一个通用脸（2026-12-03 孕妇白蕾丝裙，14 张全 REJECT）

- **失败现象**：孕妇白蕾丝长裙爱意版，v1 全身 4 张、v2 全身 4 张、v3 半身特写 2 张、换 A 测试 4 张（7d / 9a / 1F76 / E3D2），共 14 张，脸全是同一个通用漂亮脸，不是爱意。用户三次说“没有一个像的 / 不像 / 一个都不像”。
- **原因**：根因 D 模型先验 + C 跨模型混淆，不是 B 措辞弱。换 A 无效（c031 / 7d / 9a / 1F76 / E3D2 五个 A 出来的脸几乎一样），双参考（EEF+c031）也无效，脸块原文重复两次也无效。
- **判定**：F1 脸型、F2 眼、F4 鼻、F5 唇漂移；F8 痣错位（额头中间、或变两颗）；F14 全身脸 <~10% 画高，无法验证 = REJECT。任一失败即整图 REJECT。
- **修复方法**：只改一个变量，且按顺序改：1) 先锁脸、再做全身 — 新造型先做半身大头（脸 ≥30% 画高），F1–F8 全过、用户认像，才做全身；大头不过绝不做全身。2) 单 A、单变量，双参考禁用。3) 换 A 测试必须做完（本批剩余 859E / DDE3 / EEF 特写待测）。4) 同一失败、同一修复措辞出现两次，停下，改取景/角度/管线，不得重复措辞。5) 若换 A 全测完仍不过，下一变量是换生成管线/适配器，不是再改提示词。
- **复发检查**：每次新造型先交一张大头给用户认脸；全身图先验 F14，不够大不交。
- **图片支撑**：无 URL，本条由 2026-12-03 实际生成的 14 张图逐张复盘支撑，见 face-and-foot-realism.md §15 与 learning-log.md 2026-12-03 条目。

---

## 任务 B · 提示词块定稿（最终版）

### §B.0 定稿规则（全块通用）

- **死规则两条，不可挤掉、不可软化**：§0 脸 ≥95%（F1–F8 任一失败即 REJECT）；§0.2 鞋块固定（S1–S12 任一失败即 REJECT）。
  皮肤块是锦上添花，绝不凌驾于两条死规则之上；两条死规则保不住的图，无论皮肤多好都 REJECT。
- **三块分工**：脸块只管身份；鞋块只管鞋；皮肤块只管皮肤质感。三块逐字复用，不按镜头重写；改镜头只改“场景与动作”块。
- **核对顺序**（每次出图按此顺序验，前面不过不往后验）：
  1) 死规则门：脸在框内且够大（F14）+ 鞋块完整写进提示词（S1–S12 逐条在场）；
  2) 鞋 S1→S12（先跟、再鞋头、再鱼嘴、再红底、再防水台、再鞋面内里、再漆皮、最后地面接触）；
  3) 脸 F1→F8（任一失败即停），再记 F9–F15；4) 足 T1→T5（任一失败即停），再记 T6–T15；
  5) 手 H1→H5、腿/身 L1–L8；6) 融合 X1–X6；7) 行走姿势加验步态 8 项。
- **一次只改一个变量**：鞋、姿势、背景、取景、脸角度，每次只改其一；改完从原图 A 与完整主提示词重新生成，绝不用上一张 B 作参考。
- **同一失败同一修复措辞出现两次**：停下，根因按 A 或 C 复核（改取景/角度，或拆分模型混淆），不再重复措辞。
- **修复两次有效的措辞**才进主模板；**修复两次无效的措辞**丢弃并在学习日志写清为什么无效。
- **Hero 与细节拆分**：全脸全身照与低机位鞋细节照是两张图，绝不在同一张图里同时要“低机位近拍脚 + 全脸”。
  Hero：2.5–3 m、腰高（约 100 cm）、约 50 mm、f/4–f/5.6；细节：约 1 m、踝高、85–135 mm、f/8–f/11。

### §B.1 脸块（最终版，全文）

```text
FIXED IDENTITY — do not change in any shot. Preserve this exact person from Image 1 (the original reference photo A).
Face ≥95% identical to A: same face shape, same eye spacing and eye shape, same nose, same lips and mouth,
same chin and jawline, same ears where visible, same moles and marks on the correct side, same natural asymmetry,
same hairline, same apparent age and makeup level. Never beautify, never slim, never symmetrise.
Traits (verbatim every time): bare face, no makeup; long straight black hair; fair skin; large brown eyes;
straight nose; thin lips; one small mole above the right eyebrow.
Expression: neutral, mouth closed, relaxed brow — unless the scene block explicitly asks for a smile, in which case
a genuine Duchenne smile only (eye-corner crinkles plus lifted cheeks), with all identity traits unchanged.
No generic beauty words anywhere: never write beautiful, gorgeous, pretty, stunning, flawless, or perfect face.
Never flip the image. Never use a generated image as the reference for the next generation; always return to A.
Face must be fully in frame, not cropped at forehead or chin, and large enough to judge F1–F8;
if the face is under ~10% of frame height, mark Cannot verify — that is a reject, not a pass.
For full-body shots, run a face-detailer / regional re-check pass on the face before judging identity.
```

- **死规则**：F1–F8 任一失败即 REJECT；F15 盲测“表姐/表妹”即 Fail；F14 无法验证即 REJECT。
- **核对顺序**：F1 脸型 → F2 眼 → F3 眉 → F4 鼻 → F5 唇 → F6 下巴 → F7 耳 → F8 痣（右眉上方那颗，侧、位、大小三对）→ F9–F15 记录。
- **一次只改一个变量**：身份块、适配器、CFG、种子、镜头条件，每次只动其一；动表情、动角度、动光线都算一次变量。

### §B.2 鞋块（最终版，全文；§0.2 死底线，任何情况下不得被挤掉）

```text
FIXED SHOE — do not drop, shorten, or soften this block in any shot. This block is fixed at generation time.
Black patent leather peep-toe stiletto pump, 15号侧空 D'Orsay standard: sides cut away to reveal the arch,
pointed toe, enclosed back with a discreet internal elasticated band, no strap, no buckle, no bow, no zip, no logo.
HARD RULE: heel 120 mm, never below 12 cm, measured at size EU 37/38 (So Kate is 115 mm at EU 35–37, 120 mm at EU 38+).
Numeric core: 140 mm heel current standard (floor 120 mm); no platform (0 mm); heel shaft about 4 mm in diameter, thinner than a pencil,
solid steel core inside; heel tip a separate small black rubber cap about 5 mm wide, matte black, on a metal dowel;
pointed toe extending 15–20 mm beyond the toes; narrow last about 78 mm.
Heel: extremely thin, straight and unbent with a slight rearward rake, black patent on all four sides
(front, back, left, right), small black tip, directly under the heel cup, widest at the seat tapering sharply
to under 1 cm at the ground, one uniform column with no stack lines, no wood grain, no joint or gap where heel meets sole,
a visible air gap between the heel column and the back of the leg; never any red anywhere on the heel stem;
do not paint the back of the heel red (that is the Lady Z model, not this shoe).
Toe: elongated needle-sharp pointed toe, straight converging taper lines, tip level with the sole, never banana,
never beak, never round; toes lie flat in the wider ball area, about 1 cm clearance past the longest toe,
the point is empty space ahead of them.
Vamp: deep sculpted low-cut vamp, one smooth deep curved arc, showing toe cleavage at the base of the first two toes;
vamp kisses the instep, flush, no gap, no skin ridge, heel lift at most a quarter inch;
no seams, zips, bows, buckles or logos except topline stitching.
Peep toe: small fish-mouth opening, small oval / half-circle / teardrop, rear edge ahead of the nail beds,
upper edge above the toenails, showing only the tips of one or two toes on each foot (1 or 2 acceptable, 3+ do not pass — user 2026-12-02), 5 toes per foot anatomically,
toes flat and separate with light pink or classic red nail polish, pinky tucked in, no toe past the front edge,
no curled or clawed toes, no cotton, tape or pads visible. Both openings identical in size, shape and position;
both shoes mirror images from one last.
Sole: vivid glossy Italian Red lacquer Pantone 18-1663 TPX as a thin red stripe along the bottom edge only,
continuous heel to toe, about 2–3 mm thick in side view (side-view estimate, not a measured value),
never a large red block, never red on the heel stem, never red on the upper;
sole 1.8–2.5 mm leather, clean flush feather-line seam to the upper, no Goodyear welt.
Lining: light tan matte leather lining visible at the topline opening, inside the peep and at the heel.
Patent: one single clean highlight band following the curve from a large soft diffused source,
no mirrored room or window, no blown white hotspot.
Foot: high steep arch, weight on the ball of the foot under the metatarsal heads, heel column near-vertical,
ankle centred over the heel, Achilles straight into the cup, calf–Achilles–dorsum one taut straight line,
ball planted and bearing weight, not dangling.
Ground contact by pose — standing: both heel tips touching the ground with a hard short contact shadow;
walking: heel tip hovering just above the ground or barely kissing it, ball lands first, heel is a trailing
stabiliser, short stride, body slightly forward. Never write both heel tips touching the ground into a walking prompt.
```

- **死规则**：S1–S12 任一失败即 REJECT；跟 <120 mm、跟轴明显粗于约 5 mm、跟柱沾红、前掌出现防水台、鱼嘴趾尖数 ≥3，
  出现任一即整图 REJECT，不论脸与皮肤多好。鞋块不得为省字数被删、被缩写、被“美貌词”挤掉。
- **核对顺序**：S1 跟高/跟粗 → S2 跟直/四面黑/跟杯正下方 → S3 跟尖 → S4 鞋头 → S5 鱼嘴计数（先前脚后脚）→
  S6 两鞋一致 → S7 红底细线 → S8 防水台按款 → S9 鞋面/趾缝 → S10 内里 → S11 漆皮高光 → S12 地面接触（按姿势）。
- **一次只改一个变量**：只改跟、只改鞋头、只改鱼嘴角度、只改红底措辞，每次其一；后脚鱼嘴只改角度（30–45°），不只加宽开口。
- **变体块（不混入主块）**：有台款（Very Prive）变体——“隐藏式防水台 15–20 mm（原版 15–17 mm、新版 20 mm），只在前掌下，
  有效坡度 = 120 − 台高”；旧鞋变体——红漆磨至棕黄（前掌与跟尖）、鞋面横纹、跟尖斜磨露芯、鞋垫脚形汗渍（仅旧鞋图用，主块永远新鞋）。
- **禁用混淆**：绝不写“So Kate peep toe”（So Kate 是闭口款；120 mm 鱼嘴款是 Youpi）；Lady Z 的圆头、防水台、跟背红三项不取；
  Paris Texas Lidia 的绑带、棕黄底、闭口三项不取；缎面红玫瑰后空款不取（7 张图只作跟的参照）。

### §B.3 皮肤块（最终版，全文）

```text
FIXED SKIN — same skin system on every visible part (face, hands, feet, legs, torso, arms).
Real human skin, same model as the face reference, one person, one light, one tone.
Seven dimensions, same answer on every part:
1. Texture: pores and fine lines visible at close crop; fine vellus hairs where anatomy puts them (dorsum of foot and hand,
   legs, arms), none on palms or soles; never poreless, airbrushed, waxy, or plastic-smooth skin.
2. Sheen: localised, not uniform — shinier on bony high points (ankle, shin, collarbone, knuckles), more matte on fleshy
   areas; broad soft glow on high planes, never one large hard mirror highlight, never uniform gloss, never uniform matte.
3. Veins: only where anatomy puts them — dorsal foot veins and extensor tendon cords on the dorsum, faint veins on
   shin, calf, forearm and chest, almost none on abdomen or back; vein pattern differs left from right; no random blue lines,
   no mirrored vein maps, no veiny or hairy palms.
4. Creases and folds: only where joints bend or load folds skin — transverse creases anchored at toe and finger knuckle
   joints (MTP/IP, MCP/IP), front ankle in plantarflexion, folds across the ball under load, fanning lines from the Achilles,
   knee, elbow, waist, neck; no random wrinkles on a straight relaxed limb or a flat back.
5. Marks: every mole, freckle, scar and stretch mark in A present, correct side, position and size; none added, none erased;
   subtle pressure signs only — faint redness or indentation at the peep-toe rim, heel cup and over the knuckles,
   slight thickening or dryness at the ball only for a worn foot; no open blisters, no dramatic corns unless asked for.
6. Tone: face = hands = feet = legs = torso under this light, one undertone with a sun-exposure gradient only;
   fair skin as in the identity block; never a generic beige stocking tone that reads as a separate colour.
7. Nails: short, straight-cut, curved over the pulp, cuticle line visible, lunula only if the nail is long enough;
   one solid glossy polish colour if polished (light pink or classic red for the peep toe), no nail art, no chipped edge,
   no cloned identical nails; toenail level with the toe tip, free edge whiter where there is no nail bed beneath.
Foot at 120 mm: strongly plantarflexed, heel clearly lifted, sole steeply inclined, arch following the metatarsal and
tarsal line, ankle not at 90 degrees, calf shortened and contracted; toes pressed together in the pointed box with no even
gaps, little toe compressed against the shoe wall, skin compressed between toes, forefoot widened at the ball;
ankle bones as low bumps with stretched skin, medial higher and forward of lateral, not symmetric dots.
Legs and arms: calf–Achilles–dorsum one taut line in plantarflexion; knee and elbow creases only when bent;
no beauty words for skin anywhere: never write smooth, flawless, perfect skin, airbrushed, or porcelain skin.
Default leg treatment: bare skin or sheer nude stocking matched to the skin tone; black stocking is a separate variant
that must not cover the peep toes, and the walking-pose peep state (two tips) must be re-checked for that variant.
```

- **死规则**：皮肤块绝不凌驾于脸块与鞋块之上；F10 / T8 / L1 失败按 §0.3 记（F10 在 §8 下为 REJECT，冲突未决见 §0.4）。
- **核对顺序**：先脸 F10 → 再足 T7–T11 → 再手 H6–H9 → 再腿/身 L1–L8 → 最后融合 X5（七维各部位答案一致）。
- **一次只改一个变量**：皮肤只改一维（如只改光泽分区）或只改一个部位；绝不同时改脸皮肤措辞与足皮肤措辞。

### §B.4 场景与动作块（每次唯一可变块，全文模板）

```text
SCENE AND ACTION — only this block changes per shot.
Hero shot: full body, head to feet, entire figure in frame with space above the head and below the shoes,
camera about 2.5–3 m away at waist height (~100 cm), about 50 mm lens, f/4–f/5.6;
three-quarter face toward the camera; [pose / outfit / background — one variable at a time].
Shoe detail shot (separate image): feet in side profile, low camera close to the feet at ankle height,
lens a few cm off the floor level with the middle of the shoe, 85–135 mm lens, f/8–f/11;
front foot in exact side profile, back foot turned 30–45 degrees toward the camera, toes pointing toward the viewer,
peep-toe opening of the back shoe facing the camera, two toe tips visible in the back shoe exactly like the front shoe,
the two feet not parallel, half-step stagger so the back shoe is not occluded.
Lighting for both shots: one large soft diffused source at about 45 degrees to one side, other lights off;
soft window daylight, realistic photographic texture; no hard or bare light.
```

### §B.5 行走姿势 8 项核对（只用于行走图）

1. 中段承重帧在场：重心 visibly 在前掌，离地前先压实前掌。2. 跟尖轻触或悬空，不实踩（站姿才要求双跟尖触地）。
3. 后随跟抬起、鞋挂在趾尖上（将离地/离地瞬间）。4. 走一步后鱼嘴仍见 2 趾尖（10 分钟滑移规则）。
5. 跟杯无空隙、跟部贴合，提跟 ≤1/4 英寸。6. 踝直、步幅短、身体微前倾。7. 抬脚时红底闪现，只一条细红线（产品项）。
8. 跟柱全程笔直，不弯、不晃。另加第 9 项（建议，未定）：前脚落点约在身体正下方，不过度跨步。
快门 ≥1/250 s（中段 1/500 s 更稳）；视频 120–240 fps；行走仍帧须像 240 fps 序列里截出的一帧，不可把落地与离地拼成一帧。

### §B.6 否定块（每次附在主提示词末尾，全文）

```text
NEGATIVE: no platform on the target shoe; no red anywhere on the heel stem, front, back, left or right;
no red on the upper; no round toe, no banana tip, no beak tip; no extra toes, no fused toes, no missing toes;
no cropped face, no half-cropped face at chin or forehead; no generic beauty words; no smooth, flawless,
perfect, airbrushed or porcelain skin; no mirrored room or window in the patent highlight;
no bow, no buckle, no zip, no strap, no logo except topline stitching; no cotton, tape or pads visible;
no floating shoe, no heel planted flat in a walking pose; no So Kate peep toe; no satin rose slingback.
```

---

## 数字汇报


### FB-19 · 原图当画布导致换脸失败：传了另一个人的照片当第二张图（2026-12-03 白外套，1 张 REJECT）
- **现象**：单 A c031 + 原图（短发另一人）当画布，出来的脸是原图那个人，不是爱意；头发一边短一边长，F1–F8 全漂。
- **根因**：C 跨模型混淆，不是 B 措辞弱。画布里的人脸压过了 A。
- **修复（已验证有效）**：不传画布，只传单 A，场景用文字描述重拍。同一方法 c031 半身重拍，用户 01:39 说“这个像了”；1F76 同方法自评 8/8。
- **规则**：以后任何“按这张做爱意版”，一律单 A + 文字场景，不传原图当画布。违反即按本条记失败。


### FB-20 · 自评过松：8/8 二进制把不到 95% 的脸判成 PASS 并交付（2026-12-03 01:44–01:46）
- **现象**：1F76 白外套全身，自评 F1–F8 7/7 PASS 并交付；用户重新评价：脸不像，仍低于 95%，不交付。
- **根因**：E 评估方法错，不是 B 措辞弱。8/8 二进制没有粒度，“差不多”被记成 1 分；全身脸小（>10% 但远小于半身），细节看不清却照样打满分；自评系统性偏高约 15–18 分（自评约 100 分 → 按 20 项重评 82 分）。
- **修复（已做）**：8/8 二进制作废，改成 20 项五官 / 100 分制（references/face-self-evaluation.md），通过线 ≥95 分；全身图不单独判通过——脸必须先在半身大头（≥30%）里 ≥95 分，全身只继承半身的脸分，不重新打高分；自评分数写进统计表，接受用户推翻。
- **模型学习**：以后自评先问一句“这张脸要是缩小到全身，我还敢不敢给 95 分？”不敢就按半身分打折，不直接给通过。

### FB-21 · 证件照都像、全身都不像：脸在画面里一小就不保真（2026-12-03 12:09，用户指出）
- **现象**：12 个 A 各做一张正面证件照（脸占画面大），个个都像；同一批 A 做全身/实际运用（脸只占画面一小块），脸就漂成通用脸，不像了。1 号 c031 全身那张直接被工具拦下，6/4/11/12 号全身脸都漂。
- **根因**：D 模型先验 + 帧面占比。身份参考只在脸够大时压得住；脸一小，模型就按自己的通用脸补。证件照的“都像”不能证明 A 好，只能证明大脸好认——用证件照给 A 排名是弱证据，排名必须以全身实际运用为准。
- **修复（写死）**：全身图一律按 3/4 身取景，脸 ≥15% 画高，脚和高跟鞋仍在画面内；从头到脚、脸 <10% 画高的全身图不拍、不判、不交付；脸 <10% = 无法验证 = 打回，不重新打分。先锁脸（半身大头 ≥30%）再做全身的老规则不变，全身只继承半身的脸分。
- **模型学习**：以后再有“证件照像、全身不像”，先查脸占画高多少，不改 A、不改措辞，先改取景。

- 失败条数：21 条（FB-01–FB-21）。
- 提示词块数：3 块定稿（§B.1 脸块、§B.2 鞋块、§B.3 皮肤块）+ 2 块附属（§B.4 场景与动作块、§B.6 否定块）+ 1 套核对（§B.5 行走 8 项）；
  其中死底线 2 条：脸 ≥95%（§0）与鞋块固定（§0.2）。
- 每细节 5 张图填满数：17 / 17 条填满，每条 5 张，共 85 张 URL；
  全部 85 条 URL 在 2026-12-02 HEAD 验通为 200 + 图片 Content-Type，其中 10 条为替换后重验通过。
- 未量数字：ArcFace 阈值未定（不编 0.95）；鱼嘴开口宽/高、鞋面深度、嘴部 192 处记 [UNMEASURED]；
  spool 跟宽无发表毫米数；Very Prive 台高按版本 15 / 17 / 20 mm；脸型 757 项冻结不动。
- 理论学习，未作图；本文件只含鞋/脸/皮肤学习内容，不含其他项目内容，不含用户原图内容。

## 遗留与下一步

- 图片“看什么”须目视复核一次再当作通过/不通过的例证；对不上的换图不换条。
- F10 拒收冲突、ArcFace 校准、H7/H10/L2 未验三项，仍为开放项，见 §0.4 与 round3 文件。
- 第五轮第 3 项起（若继续）：按本文件 §B.0 的一次一变量法，用完整主提示词做一次授权生成，验 FB-03、FB-06、FB-02 三条的修复是否生效。
