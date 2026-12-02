# Round 4 — Items 2–3: 光变脸与皮肤不变 / 视频连续全身程 ≥95% 不断裂 (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only, viewed via search results (user rule: 只看、不下载，看完就记，不留图).
- Model anchor: 爱意 — 素颜、长直黑发、肤色白、棕色大眼、直鼻、薄唇，右眉上方有一颗小痣。脸 ≥95% 只与原图 A 并排比；F1–F8 任一失败打回；F15 盲测。核对只比原图 A，永不比上一个 B。
- Shoe hard baseline (unchanged): 默认鞋为黑漆皮尖头鱼嘴露趾、跟 ≥120mm、红底、无防水台、跟四面全黑。红底只是沿底边的一条细红线，绝不涂到跟柱或鞋面；漆皮只有一条干净的高光带，不映出房间或窗户。
- Method base: round3-detail-measurement.md M1 (F1–F8 / F9–F15 / F15 盲测 / M1.1 setup), M4 (视频抽帧 M4.1–M4.4), M5 (ArcFace 阈值未定), M3 (皮肤分部位); round3-skin-texture-protocol.md S1–S4 (七个纹理维度 T-a–T-g，分部位逐张看)。本文件是 Round 4 第 2–3 项的方法 + 图片支撑，不声称视觉执行已完成。
- Image support method: 与 Round 2 redo 批次一致 — 一个细节一次搜，5 个候选；目的认得出来、分得清，不是证明。分级：STRONG = 紧特写、真人、标签吻合；USABLE = 特征可见、有混杂因素已注明；WEAK = 几何不可读 / 无描述 / 疑似 AI；OFF-LABEL = 实际是别的主题（插画、AI 图、空白图）— 只作对照/警示，永不计为支撑。登录墙站点直接去掉忽略；只用能打开的网站。
- Honest numbers rule: 毫米数、阈值量不出的如实记为没量、不编数；ArcFace 阈值未定，不要编造 0.95。本文件引用的 lux / K / 识别率数字全部来自外部文献（见 §0.3），是别人的实验数字，不是本项目的阈值。

## §0.1 判定标准总纲（两项共用）

1. **光是混杂变量，不是身份 verdict (M1.1 item 4)。** B 与 A 在距离、机位、光向、表情上的差异先记录为 confounder；由已知 confounder 造成的差异不记为 F1–F8 fail；去掉 confounder 后重测（一次只变一个变量，M1.1 item 5）。
2. **换光测试 = 单变量测试。** 只变光；脸、姿势、角度、表情、衣服、鞋全部锁定与 A 一致。一次变了光又变了角度，失败无法归因，重测。
3. **F1–F8 任一失败 = 打回**（M1.2 verdict rule），与光无关；F15 盲测在每种光下都要过（M1.4：先评 F1–F8 再立刻答 F15 不算盲测，要换 fresh viewer 或隔足够久）。
4. **"Cannot verify" 不是 pass。** 脸 <~10% 帧高、脸被裁、光把关键部位吞掉（弱光下痣看不见、强光下鼻翼过曝）= cannot verify = 该项检查失败，不放行（M1.1 item 3, §8 X6）。
5. **视频：一帧失败全失败**（M4.3）。没有“平均分”、没有“多数帧过了”。抽帧单位是姿势/角度段，不是时钟（M4.1）。

## §0.2 光的参考数字（外部文献，非本项目阈值）

- ResNet50 + DeepFace 实测（bright / normal / dim 三档）：bright ≈1000 lux 识别率 98%，dim ≈150 lux 识别率 84%，normal ≈500 lux 居中；光强、光向、阴影改变像素分布，使关键特征更难识别。来源：intechbiz.polbeng.ac.id（见 §0.4 链接 1）。
- CNN 优化研究：正常光/左光/右光识别率高达 90%，弱光与强光 >80%；弱光与强光失败主因是特征点位置不清与采集图像质量差。来源：citedrive.com（链接 3）。
- 光源方位角：LBPH/OpenFace 对比研究中，光源方位角超出 ±25° 时识别率低，±25° 以内较高。来源：mdpi.com（链接 2）。
- 色温与皮肤：暖白 2700–3500K 增强红/橙/黄波长，与血红蛋白和表面黑色素作用强， perceived 毛孔可见度降低（引用的 2022 年研究称 IV–VI 型皮肤毛孔可见度降 up to 22%，唇颊红晕饱和度 +17%）；冷白 5000–6500K 强调蓝波段，提高 I–II 型皮肤雀斑与纹理清晰度，但会减饱和红色底色、额头鼻梁高光需 +0.8–1.3 档曝光补偿。来源：alibaba.com product-insights（链接 4–6）及 commercialtoolry.com（链接 7）。这些是厂商文章引用的数字，只作方向性参考，不作本项目阈值。
- 视频漂移（外部）：AI 视频逐帧去噪、无持久身份记忆；痣会迁移、虹膜颜色随光色温变化、发色在中景与特写之间变化；帧内漂移在快速转头、正侧面切换、大幅运镜时最严重，在锁定中景+缓慢动作时最轻；长视频（>10s）出现 identity decay，高频特征（痣、纹身）先退化/闪烁。来源：domer.io（链接 8、9）、Temporal-ID 论文（链接 10）、alibaba.com（链接 11）。

## §0.3 本文件未解决的数字（诚实记为未定，不编数）

- ArcFace 余弦阈值：未定（M5：0.28–0.85 冲突）。**不要写 0.95。**
- 每种光下脸/皮肤允许漂移的毫米数：[UNMEASURED]。光造成的表观变化（阴影造成的鼻梁显窄、高光造成的颧骨显高）没有毫米阈值，靠并排比 + F1–F8 条目判定。
- 视频漂移率 / 每秒抽帧数：[UNMEASURED]（M4.1 已标：没有每秒帧数规则、没有每帧漂移率数字，不编）。
- 连续全身程 ≥95%：用户定的生成目标；本文件给出可执行的方法是抽帧检查（V-R1–V-R10）+ 断裂分类（C1–C6）+ 一帧失败全失败（M4.3）。**95% 本身没有已校准的计数方法**，在本轮记为目标值，不声称为已测量的通过率。
- 鞋跟 ≥120mm 的生物力学百分比（G8）：未量，方向性描述而已。

## §0.4 文字来源（只用能打开的页面；登录墙已去掉）

1. ResNet50 不同光照人脸识别：https://intechbiz.polbeng.ac.id/eprosiding/index.php/intechbiz/article/download/767/526/
2. LBPH 环境光人脸识别：https://www.mdpi.com/2079-9292/12/1/166
3. CNN 光照优化识别率：https://www.citedrive.com/en/discovery/the-optimization-of-face-recognition-technology-based-on-convolutional-neural-network/
4. 暖白 vs 冷白与肤色：https://www.alibaba.com/product-insights/warm-white-vs-cool-white-string-lights-which-flatter-skin-tones-in-photos.html
5. 暖金 vs 冷白与肤色：https://www.alibaba.com/product-insights/warm-gold-vs-cool-white-tree-lights-which-enhances-skin-tone-in-photos.html
6. 暖琥珀 vs 日光白与肤色：https://www.alibaba.com/product-insights/warm-amber-vs-daylight-white-string-lights-which-flatters-skin-tones-in-photos.html
7. 冷暖灯比与肤色：http://commercialtoolry.com/home/christmas-tree-lighting-ratios-for-portrait-photography-how-many-warm-vs-cool-bulbs-for-flattering-skin-tones
8. AI 视频角色一致性工作流：https://domer.io/blog/ai-video-character-consistency-workflow-532d740b
9. AI 视频角色一致性实操指南：https://domer.io/blog/ai-character-consistency-video-workflow-guide-b3f73515
10. Temporal-ID 长视频身份保持论文：https://nsh423.github.io/assets/publications/paper_2_video_gen_consistency.pdf
11. AI 视频角色脸跨场景不一致的原因：https://www.alibaba.com/product-insights/why-do-ai-video-generators-struggle-with-consistent-character-faces-across-scenes-temporal-coherence-explained.html

---

# 任务 A — 光变：六种光，脸和皮肤不变

每种光的固定写法：What / Normal variation / Drift from A / Check against A；再加皮肤分部位表（脸/手/脚/腿/躯干 × 光泽/毛孔）。光泽/毛孔的基准是 S1：T-c 光泽只在骨性高点局部（脚踝、足背脊、颧骨、锁骨），肉多的地方哑光；T-d 毛孔鼻翼/面颊最大，额头/下巴较细；胸背毛孔大于手臂。

## L1. 强光 (strong / harsh light)

- **What:** 直射强光（正午阳光、直射闪光灯、硬光源近距离）。特点：高光区过曝发白、阴影区死黑、明暗交界硬；鼻梁、额头、颧骨、肩、足背最先出现高光溢出；阴影可把半边脸吞掉（逆光时脸成剪影是曝光问题，不是身份问题）。
- **Normal variation （不算漂移）:** 高光区毛孔被“洗掉”看不见；阴影侧毛孔、痣、细纹暂时不可见；鼻梁在强光下显窄、显直（阴影收边）；唇色在强光下显淡；手背静脉在强光直射下对比度下降；脚背高光一条亮带（漆皮鞋面同理：只有一条干净高光带）；腿部胫骨前缘一条亮线、小腿肚相对暗。
- **Drift from A （算漂移，光解释不了）:** 鼻梁形状变了（变小变窄是 F4 fail，不是光的问题——光只改明暗，不改鼻翼宽度）；下颌线被阴影“削”出一个 A 没有的形状且换柔光后仍在；右眉上方痣在光照充足的眉区消失或换边（F8 fail）；眼睛间距/大小变了（F2 fail）；嘴唇变厚/对称（F5 fail）；痣移位（F8 fail）。**区分办法：** 同一张 B 换柔光重测——光造成的随光走，真漂移不随光走。
- **Check against A:** A 与 B 并排、同比例、不翻转；先确认 B 的光向与 A 是否一致，不一致先记 confounder；只在眉区、鼻区、唇区受光充足的帧上评 F1–F8，过曝/死黑区记 cannot verify 不放行；F15 盲测用强光版 B 问 fresh viewer；鞋：强光下红底可能被照得发白、跟柱可能被反光染红——红底仍须是沿底边细线、跟四面全黑，红色漫到跟柱 = fail。
- **皮肤分部位（光泽/毛孔）:**
  - 脸：光泽 — 额头/鼻梁/颧骨高光溢出成片，T 区亮于面颊（T-c 局部性被放大，不是全脸油光）；毛孔 — 高光区毛孔不可见，阴影侧毛孔仍应可见；全脸毛孔消失 = 磨皮（F10 fail）。
  - 手：光泽 — 指节/手背骨点亮，掌心哑光；毛孔 — 手背毛孔细，强光下更难见，但手背静脉应仍在（H4：手背有静脉正常，手掌有静脉 = fail）。
  - 脚：光泽 — 足背脊/脚踝骨点亮，足底哑光无光泽；毛孔 — 足背毛孔细，强光下难见；足底无毛孔、无静脉（T8 相关）。
  - 腿：光泽 — 胫骨前缘/膝盖亮，小腿肚哑光；毛孔 — 小腿毛孔在强光侧面光下更易见（侧光显纹理），正面强光下难见。
  - 躯干：光泽 — 锁骨/肩亮，腹背哑光；毛孔 — 胸背毛孔大于手臂，强光下胸前毛孔可见度上升。
- Candidates (query: “强光 人像 面部特写” + “woman portrait bright direct sunlight face harsh light”, 2026-12-02):
  1. USABLE — Chiaroscuro 窄束暖金光照亮右半脸，左半脸入深影；中性表情直视镜头，面部纹理与头发光泽可见。
     media: https://www.ahwuqing.cn/zb_users/upload/2025/02/20250203125753173855867353422.jpg
     page: https://www.xslhz.cn/page_1106.html
  2. USABLE — 斑驳阳光落在脸上、手上，六角形亮斑与阴影高对比；带水印（右下角紫色圆标 + “紫微府”网址），认图时忽略水印。
     media: https://xingzuo.ziweifu.com/zb_users/upload/2020/08/20200823020125159811928549960.jpeg
     page: https://xingzuo.ziweifu.com/77749.html
  3. USABLE — 强阳光下面部特写，明暗阴影横切面部；Pinterest 收藏页图片，源头未注明摄影师。
     media: https://i.pinimg.com/736x/53/da/5b/53da5b5d6f2ca38254c304cf993dbe2e.jpg
     page: https://www.pinterest.co.uk/pin/closeup-of-glowing-orange-light--25825397855406322/
  4. STRONG — 长直黑发女性户外强阳光，面部戏剧性阴影；真人摄影师作品页（Snappr），光向、阴影边缘都可读。
     media: https://img.snappr.com/qDXTZZT9JlzcBLnfZiHqWkN1G1o=/fit-in/600x0/efebb8b9-1ed1-4bd9-b468-cb5d66636d8e
     page: https://www.snappr.com/photographers/maxence-s
  5. USABLE — 户外 harsh sunlight，皮肤与头发强高光；手抬至头发，肩臂可见。
     media: https://d39l2hkdp2esp1.cloudfront.net/img/photo/164105/164105_tt.jpg?20190124122154
     page: https://www.youworkforthem.com/photo/202307/female-florist-standing
- Tally: 1 STRONG, 4 USABLE, 0 WEAK, 0 OFF-LABEL. Excluded, not counted: “强光”首搜 #1（mj02.com AI 生成图，WEAK/OFF-LABEL）、首搜 #3（暖金侧面像，已列入 L3 #2，不重复计）、首搜 #5（圆点投影光，已列入 L6 讨论范围，光型更接近室内投影，不作强光主支撑）。
- A-vs-B note: 强光最容易把 F4（鼻显窄）与 F1（下颌被阴影削）误判为漂移；核对时必须先问“换柔光还在吗”，再打分。

## L2. 弱光 (low / dim light)

- **What:** 光量不足（昏暗室内、黄昏后、夜灯）。特点：整体曝光不足、噪点、细节丢失、暗部并块；特征点位置不清（CNN 研究：弱光失败主因就是特征点不清 + 采集质量差）；ResNet50 实测 dim（≈150 lux）识别率 84%，低于 bright 的 98%。
- **Normal variation （不算漂移）:** 毛孔、细纹、痣在暗部看不见；唇色显深、唇形轮廓糊；眼睛在暗部显小（瞳孔放大是生理反应，不是 F2 漂移）；手背静脉在弱光下更显（蓝静脉对比上升）；脚踝、足背在暗部轮廓糊；皮肤整体显暗、显冷（白平衡未跟上时）。
- **Drift from A （算漂移，光解释不了）:** 在受光充足的那一小块区域里，鼻形/唇形/眉形与 A 对不上；痣在眉区受光时仍缺失或换边；脸型在暗部“变瘦”且提亮后仍瘦（F1 fail）；两眼大小不对称的方向与 A 相反（F9/F2）。
- **Check against A:** 弱光 B 的 F1–F8 只评受光可读区；不可读区记 cannot verify，不放行；**不允许用“弱光看不清”当 pass 的理由**——看不清 = 不能判 = 打回重拍/重生成（M1.1 item 3）；F15 盲测时如 viewer 说“太暗看不清”，记 F15 cannot verify，不记 pass；鞋：弱光下红底与黑鞋面可能糊成一片，须在提亮/补光重测中确认红底细线与跟四面黑，不能凭暗图放行。
- **皮肤分部位（光泽/毛孔）:**
  - 脸：光泽 — 几乎无高光，T 区与面颊差别消失；毛孔 — 暗部毛孔不可见是正常，但亮部仍应有毛孔纹理，全脸塑料感 = F10 fail。
  - 手：光泽 — 无镜面高光；毛孔 — 手背毛孔不可见，静脉反而更显（暗环境 + 静脉蓝）。
  - 脚：光泽 — 无；毛孔 — 足背毛孔不可见；足背静脉在弱光下可能显蓝线，属正常（T-e：足背静脉 many people 可见）。
  - 腿：光泽 — 无；毛孔 — 不可见；大隐静脉内侧、小隐静脉小腿后/踝后在弱光下可能成 faint 蓝线，不是紫色凸起网。
  - 躯干：光泽 — 锁骨高光消失；毛孔 — 不可见；暗纹（腰带/肩带压痕）在弱光下更难见，不可因此判无。
- Candidates (query: “弱光 昏暗 人像 面部”, 2026-12-02):
  1. STRONG — 低调光（low-key）人像，窄束斜光只照亮右半脸一只眼、鼻梁、颧骨，其余入黑；受光区毛孔、细毛可见，唇闭合中性表情。
     media: https://img.yituyu.com/pic/14114/04_k60tmjmc_1200.jpg
     page: https://www.yituyu.com/gallery/14114/
  2. USABLE — 黑白近全黑人像，中央面部微光；黑白丢失肤色信息，只能认明暗与轮廓，不能认肤色。
     media: https://imgproxy.teia.rocks/Q59_ukz0DUO7zuRoZSJx9HVKnTWl5JzJaMcRVf2P5aI/rs:fit:640:0:false/format:webp/plain/http://168.119.141.125:8080/ipfs/QmZSW2eK4sxTj7YiqetgbbDB6BUoBGeRi4PmRrUK2xZ12E
     page: https://nft.sergioaguirrre.com/tags/retrato
  3. WEAK — 黑白仰拍底光，眼睛被阴影吞掉、额头入黑；脸不可读，只能作“光把脸吞掉 = cannot verify”的反面教材，不计为支撑。
     media: https://images.fineartamerica.com/images/artworkimages/medium/3/556-experimental-les-classics.jpg
     page: https://fineartamerica.com/featured/556-experimental-les-classics.html?product=duvet-cover
  4. USABLE — 黑白侧面剪影（低光人像教程图），面部轮廓线可读、肤色不可读。
     media: https://www.iphotography.com/wp-content/uploads/2021/11/low-light-portraits-3.jpg
     page: https://www.iphotography.com/blog/low-light-portraits/
  5. USABLE — 面部被强条纹阴影切割的低调人像；条纹是遮挡物造成的，不是弱光本身，认图时区分“光量不足”与“光被挡”。
     media: https://jiaocheng.chazidian.com/Images/jiaocheng/2015-04-0721/4161863838.jpg
     page: https://jiaocheng.chazidian.com/news39931/
- Tally: 1 STRONG, 3 USABLE, 1 WEAK, 0 OFF-LABEL. 弱光 5 支撑中 4 个可用、1 个 WEAK（#3 眼睛不可见）；弱光下“看不清”本身就是检查结论，不补搜一张亮图来冒充弱光支撑。
- A-vs-B note: 弱光最容易把 cannot verify 误写成 pass；本项的纪律是：暗部不判，亮部才判。

## L3. 暖光 (warm light, 2700–3500K)

- **What:** 低色温光（钨丝灯、烛光、日落、黄金时刻）。特点：整体偏黄橙，红色底色被增强，阴影偏暖；皮肤峰值反射约在 580–650nm，暖光正好落在这个区间，所以暖光下皮肤显亮、显润。
- **Normal variation （不算漂移）:** 毛孔 perceived 可见度下降（暖光柔化纹理，引用研究称可降 up to 22%）；唇颊红晕饱和度上升（+17% 方向）；雀斑、痣在暖光下对比度下降、显淡；白皮肤在暖光下显黄调、显暖，不再是冷白；手背静脉显淡（蓝被暖黄压住）；足背、腿部皮肤显暖黄，静脉淡；高光偏金黄不刺眼。
- **Drift from A （算漂移，光解释不了）:** 痣在暖光下彻底消失且换冷光仍无（F8 fail——暖光只让痣显淡，不让痣消失）；唇变厚/变红超出 A 的唇形（F5 fail）；鼻翼在暖光下变宽/变窄（F4）；眉毛颜色变浅到像换了眉形（F3）；脸显圆/显长（F1）。**区分办法：** 暖光只改颜色与对比度，不改几何；几何变了就是漂移。
- **Check against A:** 并排比时先做白平衡对齐（把 B 的色温向 A 靠，或两张都转成同一白平衡再比几何）；几何（F1–F8）只看形状不看颜色，颜色只看肤色是否整体偏暖而不发花；F15 盲测：暖光 B 与 A 同一人，viewer 不应因“气色变好”而改判；鞋：暖光下红底显橙红、黑漆皮显暖黑，仍须是细线红底 + 跟四面黑；暖光不能把红底“暖”到跟柱上。
- **皮肤分部位（光泽/毛孔）:**
  - 脸：光泽 — 暖金高光柔和，T 区亮而不刺，面颊有暖晕；毛孔 — 鼻翼/面颊毛孔 perceived 变小，是暖光正常效果，不是磨皮；毛孔全无 + 皮肤蜡感 = F10 fail。
  - 手：光泽 — 手背暖晕，指节微亮；毛孔 — 手背毛孔显细，静脉淡。
  - 脚：光泽 — 足背暖晕，脚踝骨点微亮；毛孔 — 足背毛孔显细；鱼嘴处脚趾尖皮肤暖亮，趾甲色偏暖是光，不是甲油变色。
  - 腿：光泽 — 胫骨暖亮线，小腿肚暖晕；毛孔 — 腿部毛孔显细，汗毛在暖侧光下可见（T-g：侧光才见绒毛）。
  - 躯干：光泽 — 锁骨/肩暖亮，腹背哑光；毛孔 — 胸背毛孔显细；唇颊红晕上升是暖光特征，全身不应同时均匀发红（均匀发红 = 晒伤妆/漂移）。
- Candidates (query: “暖光 人像 面部 暖色调” + “golden hour portrait woman face warm sunlight”, 2026-12-02):
  1. STRONG — Pexels 真人暖侧光，右半脸暖橙金光、左半脸冷绿影，暖冷对比同框；红唇、面部纹理可读。
     media: https://images.pexels.com/photos/33018395/pexels-photo-33018395.jpeg?auto=compress&cs=tinysrgb&w=600&loading=lazy
     page: https://www.pexels.com/sv-se/@hungngo24/
  2. USABLE — 暖金光侧面像，鼻梁/面颊/唇暖亮、左半帧深影；与 L1 候选池重复出现（同图曾作强光候选），此处只认其暖色温一面。
     media: https://oss.artdesign.org.cn/Upload/article/20211103/56666-9d828b417911de4686b5edf5903f72a1.jpeg
     page: https://www.artdesign.org.cn/article/view/id/56666
  3. USABLE — 暖光近景，面部柔光 + 前景一只手；手与脸同暖色，可作“暖光下手脸同色”的对照。
     media: https://img.walltu.com/d/file/shutu/2019-10/1570782890WjkV.jpg
     page: http://www.walltu.com/tuku/201910/304104.html
  4. USABLE — 黄金时刻草地，闭眼仰脸迎暖阳，头发光晕、皮肤暖亮；摄影博客真人作品（Julia Trotti）。
     media: https://images.squarespace-cdn.com/content/v1/5264f7c9e4b0a3247c641860/1534062503856-E4GQ6XVYOLCIXJFCMXQ5/julia+x+kristina_40.jpg?format=2500w
     page: https://www.blog.juliatrotti.com/pictures/tag/editorial
  5. USABLE — 暖调戏剧阳光，橙色背景、面部强阴影；与 L1 交叉列出（同图：既是强光也是暖光），此处只认暖色一面。
     media: https://miro.medium.com/v2/da:true/resize:fit:1200/0*tXmvU5WVJvhL2QGw
     page: https://medium.com/@adamoro_26942/seen-through-my-eyes-31558ceb8dc5
- Tally: 1 STRONG, 4 USABLE, 0 WEAK, 0 OFF-LABEL. Excluded, not counted: 首搜 #2（数字油画插画，OFF-LABEL）、首搜 #5（lalals S3 img-gen-pipeline，AI 生成嫌疑，WEAK/OFF-LABEL）、补搜 #1（media.io AI 特效页，WEAK）、补搜 #2（godofskills AI 人像风格指南，OFF-LABEL）、补搜 #3（lummi.ai AI 图库，WEAK）、补搜 #4（genur.art AI 艺术站，OFF-LABEL）。
- A-vs-B note: 暖光最容易把“气色变好”误读为“变了一个人”；F15 盲测前先提醒 viewer 只看几何、不看气色。

## L4. 冷光 (cool light, 4500–6500K)

- **What:** 高色温光（正午阴天、日光白 LED、蓝调影棚光）。特点：整体偏蓝白，蓝色波段能量高；皮肤吸收蓝光多、反射红黄少，所以冷光下皮肤显苍白、显透、静脉显蓝，红色底色被压暗。
- **Normal variation （不算漂移）:** 毛孔、雀斑、纹理清晰度上升（冷光显纹理，I–II 型皮肤尤甚）；唇色显淡、显紫调；颊红晕消失；眼下阴影显灰青；手背静脉显蓝、显粗（冷光 + 白皮肤散射蓝光）；足背静脉显蓝；黑发在冷光下显蓝黑；阴影带青灰色。
- **Drift from A （算漂移，光解释不了）:** 痣在冷光下变大、变黑、移位（F8——冷光只让痣显清楚，不让痣变大）；鼻梁变窄（F4）；眼睛显大/显圆（F2）；唇变薄到唇形消失（F5）；眉毛变粗黑（F3）；脸显长（F1）。**区分办法：** 冷光只改颜色对比与纹理可见度，不改几何；几何变了就是漂移。
- **Check against A:** 并排比时先做白平衡对齐；几何只看形状；冷光下 F10（皮肤纹理）最容易误判——冷光显毛孔是正常，不是“皮肤变差”，也不能反过来把冷光下的毛孔缺失判为 pass；F15 盲测：冷光 B 不应因“显苍白、显憔悴”而被判另一个人；鞋：冷光下红底显暗红、黑漆皮显蓝黑，仍须细线红底 + 跟四面黑；冷光不能把红底“冷”没了。
- **皮肤分部位（光泽/毛孔）:**
  - 脸：光泽 — 额头/鼻梁高光偏白偏冷、偏硬，面颊哑光；毛孔 — 鼻翼/面颊毛孔最清楚（冷光显纹理），是正常；毛孔均匀粗大到全脸 = 夸张纹理/漂移。
  - 手：光泽 — 手背冷亮，指节骨点白；毛孔 — 手背毛孔显，静脉蓝线清晰（H4：手背静脉正常）。
  - 脚：光泽 — 足背冷亮，脚踝骨点白；毛孔 — 足背毛孔显，足背静脉蓝线清晰；足底仍无静脉、无毛。
  - 腿：光泽 — 胫骨冷亮线；毛孔 — 腿部毛孔显，汗毛毛囊小黑点在冷光近景下可见（T-g）。
  - 躯干：光泽 — 锁骨冷亮；毛孔 — 胸背毛孔大于手臂，冷光下更显；腹部几乎无静脉（T-e），冷光下腹部出现蓝网 = fail。
- Candidates (query: “冷光 人像 面部 冷色调” + “woman portrait cool white light skin”, 2026-12-02):
  1. USABLE — Pexels 影棚斜束冷光横切面部，额头/鼻梁/眼亮、其余柔影；深发后梳、棕色眼、中性表情。
     media: https://images.pexels.com/photos/9769114/pexels-photo-9769114.jpeg?auto=compress&cs=tinysrgb&w=750
     page: https://favipic.com/photos-vectors/female-scientist-portrait
  2. USABLE — Pexels 冷蓝调侧面像，铂金发、苍白皮肤、深蓝背景、头顶青色高光；冷色浓度高，认图时注意这是冷光极端，不是日常冷白光。
     media: https://images.pexels.com/photos/7846261/pexels-photo-7846261.jpeg?auto=compress&cs=tinysrgb&w=750
     page: https://favipic.com/photos-vectors/disabled-portrait-studio
  3. USABLE — 抖音冷蓝调特写，睫毛结霜、皮肤冷蓝；混杂因素：霜/冰晶是极寒造型，不是单纯冷光，认图时只取其冷色调、不取霜。
     media: https://p3-luna.douyinpic.com/img/tos-cn-v-2774c002/oEAAxEAe73UFQW0HLki7CieazBnB6A5a7EfBSl~c5_375x375.jpg
     page: https://www.douyin.com/qishui/song/7672754900229490688
  4. USABLE — 冷蓝背景单只蓝眼特写，强方向光斜切面部；只认冷色与明暗，不认虹膜颜色（爱意是棕色大眼，蓝色是这张图的模特）。
     media: https://p3-luna.douyinpic.com/img/tos-cn-v-2774c002/oQCEe734EG6aEdEClI9DfBmzePFFAAdAAGSVEZ~tplv-b829550vbb-crop-center:720:720.jpg
     page: https://www.douyin.com/qishui/song/7672059038243850303
  5. USABLE — 水/冷凝水后蓝调面部，皮肤湿润水珠；混杂因素：水珠与隔层玻璃，只取冷蓝色调。
     media: https://p3-luna.douyinpic.com/img/tos-cn-v-2774c002/os1VpPzv0uyAibCArEgAar8WQXAEIwDBic4St~tplv-b829550vbb-crop-center:720:720.jpg
     page: https://www.douyin.com/qishui/song/7680722409117485110
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL. 冷光 5 张全部 USABLE、无 STRONG：本轮冷光搜索大量返回“霜/冰”极寒造型（首搜 5 张里 3 张带霜），干净的日常冷白光人像难找；#1、#2（Pexels 重搜）是最干净的两张。重搜排除：pixu.ai（AI 图库，WEAK）、remix.camera（AI 生成，OFF-LABEL）。
- A-vs-B note: 冷光最容易把 F10 误判——冷光显毛孔是正常；反过来，冷光下毛孔全无才是 F10 fail。不要把“冷光显老”当成漂移。

## L5. 室外阳光 (outdoor sunlight)

- **What:** 自然日光直射 + 天空散射光。特点：色温随时间变（正午 ~5500–6500K 冷白、黄昏 ~3000–3500K 暖金）、强度高、方向性强、有天空环境反射；风、树叶、建筑造成斑驳光；紫外线强时皮肤出汗、出油，光泽变化快。
- **Normal variation （不算漂移）:** 正午：高光硬、阴影深、毛孔在直射区被洗掉、眼眯起（F12 表情 confounder：眯眼是光，不是表情漂移）；黄金时刻：暖金、柔和、毛孔 perceived 变小、发丝镶金边；阴影处（树荫、屋檐）：光变柔、色温变冷（天空光主导），皮肤显冷；出汗后 T 区、锁骨、足背光泽上升；风吹发丝遮脸是暂时遮挡，不是 F11 漂移。
- **Drift from A （算漂移，光解释不了）:** 换到阴影里脸型仍与 A 对不上；眯眼之外的嘴形变了（F5）；鼻翼在柔光阴影下仍变窄（F4）；痣在受光区缺失（F8）；发色在阳光下变棕变红（F11——阳光只让黑发显棕调反光，不让发色换色）；肤色在同一个人身上出现补丁式深浅（M3.3：日晒是渐变，不是补丁）。
- **Check against A:** 室外 B 必须注明时间段（正午/黄金时刻/阴影）与光向；与 A 比时只比同时间段同光向的 A，或先记 confounder 再比几何；眯眼帧不评 F12（表情），只评 F1–F8 几何；F15 盲测用同一时间段的 B；鞋：室外阳光下红底在直射下显鲜红、阴影下显暗红，仍须细线 + 跟四面黑；阳光直射漆皮的高光带只有一条，不映出树/天空的镜像。
- **皮肤分部位（光泽/毛孔）:**
  - 脸：光泽 — 正午 T 区高光溢出，黄金时刻暖晕，阴影处哑光；毛孔 — 直射区不可见，阴影区可见；出汗后毛孔周围油光是正常。
  - 手：光泽 — 手背日晒区亮，掌心哑光；毛孔 — 手背毛孔在直射下难见，阴影下可见；手背静脉日晒下显。
  - 脚：光泽 — 足背脊日晒亮，脚踝骨点亮；毛孔 — 足背毛孔直射下难见；鱼嘴处脚趾尖日晒暖亮。
  - 腿：光泽 — 胫骨亮线，小腿肚哑光；毛孔 — 腿毛毛囊在侧光下可见；日晒渐变（小腿比大腿深）是渐变，不是补丁。
  - 躯干：光泽 — 肩/锁骨日晒亮，腹背哑光；毛孔 — 胸背毛孔大于手臂，直射下更显；汗渍只在出汗区，不均匀全身。
- Candidates (query: “室外阳光 人像 面部 自然光” + “woman standing outdoors bright sunshine portrait face”, 2026-12-02):
  1. USABLE — 黑白躺草地斑驳阳光，白色小花点缀；黑白丢失肤色，只能认斑驳光型（Contrastly 自然光教程图）。
     media: https://cdn.contrastly.com/wp-content/uploads/5-natural-light-dappled.jpg
     page: https://contrastly.com/how-to-greatly-improve-your-natural-light-portraits/?utm_source=thedailysnap.beehiiv.com&utm_medium=newsletter&utm_campaign=unlock-the-secrets-to-perfect-natural-light-portraits&_bhlid=e562b315df95d13b16d7e9fdd30ed46a483c9192
  2. STRONG — 金色草丛户外阳光直视镜头，金发、暖光、自然背景；Adorama 户外人像教程图。
     media: https://www.adorama.com/alc/wp-content/uploads/2010/07/sunny-portrait.jpg
     page: https://www.adorama.com/alc/photographing-people-in-the-sun-outdoor-portrait-photography-part-1/?noreact=t
  3. USABLE — 户外阴影处（树荫/遮挡）人像，热带绿叶背景；这是室外阳光的子类——阴影光，不是直射，认图时区分。
     media: https://cdn.contrastly.com/wp-content/uploads/8-natural-light-shade.jpg
     page: https://contrastly.com/how-to-greatly-improve-your-natural-light-portraits/?utm_source=thedailysnap.beehiiv.com&utm_medium=newsletter&utm_campaign=unlock-the-secrets-to-perfect-natural-light-portraits&_bhlid=e562b315df95d13b16d7e9fdd30ed46a483c9192
  4. STRONG — 明亮阳光蓝天近景，暖金光、额头/鼻/颧骨强高光、右侧几何亮斑影；风吹发丝。
     media: https://sahalin.edwica.ru/uploads/images/course/17214/preview-course_cover.png
     page: https://sahalin.edwica.ru/course/view/fotografiya-s-nulya-do-pro
  5. STRONG — 长直黑发女性户外明亮阳光、太阳在背景中；freeimages 真人照片。
     media: https://images.freeimages.com/images/large-previews/bf1/sunlit-profile-portrait-0410-5710006.jpg
     page: https://www.freeimages.com/photo/sunlit-profile-portrait-0410-5710006
- Tally: 3 STRONG, 2 USABLE, 0 WEAK, 0 OFF-LABEL. Excluded, not counted: 首搜 #2（Adorama 日落金发女孩，描述称 young girl，年龄不明，不作成年模特支撑）、补搜 #4（Shutterstock 无描述，WEAK）、补搜 #5（deblock.com 逆光光晕，逆光是 confounder 且主体小，作逆光对照、不作主支撑）。
- A-vs-B note: 室外阳光最容易把眯眼（F12）与脸型漂移（F1）混在一起；眯眼帧只评几何，不评表情。

## L6. 室内灯光 (indoor artificial light)

- **What:** 人造光源（钨丝灯 ~2700–3200K、日光灯管、LED、台灯、顶灯）。特点：多光源、色温混杂（暖灯 + 冷窗光同框最常见）、光衰减快（离灯越远越暗）、天花板/墙面反射造成漫射；室内光常比室外弱 1–2 档，噪点多。
- **Normal variation （不算漂移）:** 暖灯下同 L3（毛孔显小、唇颊显红）；冷 LED 下同 L4（毛孔显、唇色淡）；混合色温：脸一半暖一半冷（窗光冷 + 灯光暖）是正常，不是肤色补丁；顶灯造成眼窝/鼻下阴影（F2/F4 在阴影里不可读，记 cannot verify）；台灯近距离造成一侧亮一侧暗（同 L1 的明暗交界，但光更柔）；室内光下出汗少，光泽比室外低。
- **Drift from A （算漂移，光解释不了）:** 混合色温下脸的几何仍对不上 A；顶灯阴影移开后鼻形仍窄（F4）；暖灯下痣仍缺失（F8）；室内光下眼睛一大一小且与 A 的不对称方向相反（F9/F2）；室内光下唇形变了（F5）。
- **Check against A:** 室内 B 必须注明光源种类与色温（钨丝/LED/荧光/混合）；与 A 比时先记光源差异为 confounder；多光源造成的双重阴影先记录，不记为脸型漂移；F15 盲测用同一光源的 B；鞋：室内灯下红底显色随灯色温变（暖灯橙红、冷灯暗红），仍须细线 + 跟四面黑；室内镜面/地板可能映出鞋底红光——反射不是红底涂错位置，核对时看鞋本身。
- **皮肤分部位（光泽/毛孔）:**
  - 脸：光泽 — 暖灯 T 区暖晕，冷 LED 高光偏白硬，顶灯眼窝暗；毛孔 — 暖灯下显小、冷灯下显清，混合光下两侧毛孔可见度不同是正常。
  - 手：光泽 — 台灯近处手背亮，远处哑光；毛孔 — 手背毛孔随灯色温显隐，静脉在冷 LED 下更蓝。
  - 脚：光泽 — 地面反射光可能从下方照亮足底（室内地板反光），足底仍哑光、无静脉；毛孔 — 足背毛孔在台灯近光下可见。
  - 腿：光泽 — 胫骨在侧灯下亮线；毛孔 — 腿部毛孔在冷 LED 下显，暖灯下隐。
  - 躯干：光泽 — 锁骨在顶灯下亮，腹背哑光；毛孔 — 胸背毛孔冷灯下显；室内光下躯干与脸的色温应一致（同灯），不一致 = 合成嫌疑（M3.3）。
- Candidates (query: “室内灯光 人像 面部 灯光” + “woman portrait indoor lamp light warm living room”, 2026-12-02):
  1. STRONG — Pexels 暖光室内近景，下巴搁手上、直视镜头，暖方向光照亮左半脸颊/鼻梁/额头，背景深影；手与脸同暖色。
     media: https://images.pexels.com/photos/20193049/pexels-photo-20193049.jpeg?w=600
     page: https://www.pexels.com/ko-kr/photo/5980156/
  2. USABLE — 黑白戏剧侧光半脸，鼻梁/眼/颧骨/唇亮、其余入黑；黑白丢失肤色，只能认明暗。
     media: https://picx.zhimg.com/v2-768e4ff0dbd8afca8221cc64d9064766_480w.jpg
     page: https://www.jzjxue.com/duanyoujiqiao/410497.html
  3. USABLE — 窄束暖金光半脸（与 L1 #1 同图）；此处认其“室内窄束灯光”一面——室内单灯源造成的半脸亮半脸暗。
     media: https://www.ahwuqing.cn/zb_users/upload/2025/02/20250203125753173855867353422.jpg
     page: https://www.xslhz.cn/page_1106.html
  4. USABLE — 夜间客厅暖台灯，女性坐沙发、双灯在后、窗外深蓝夜色；暖灯 + 冷夜窗 = 混合色温同框。
     media: https://wts.oneofpeace.org/storage/blogs/images/69b8617d03ebc.png
     page: https://www.aieco.hk/blog/i-monitor-everything-to-help-you-relearn-human-connection
  5. USABLE — 室内暖灯职业头像，笑容、长直棕发、背景暖台灯光晕；Shutterstock 图库图（经 elitedentalarts 页面引用）。
     media: https://elitedentalarts.com/wp-content/uploads/2025/07/shutterstock_2591500739-1-min-1024x683.jpg.webp
     page: https://elitedentalarts.com/why-choose-us/
- Tally: 1 STRONG, 4 USABLE, 0 WEAK, 0 OFF-LABEL. Excluded, not counted: 首搜 #2（wenxiaobai chat-rag 静态图，来源不明、疑似 AI，WEAK）、首搜 #4（Civitai AI 生成圆点光，OFF-LABEL）、重搜 #1（openpromptlib 提示词库封面，疑似 AI，WEAK）、重搜 #2（Yandex Shedevrum AI 生成，OFF-LABEL）、重搜 #4（kniggasovetov Lucid Origin AI 图，OFF-LABEL）。
- A-vs-B note: 室内灯最容易把混合色温（半脸暖半脸冷）误判为肤色补丁合成；先问光源，再判肤色。

## §A. 光变总表（六种光 × 检查要点速查）

| 光 | 最易误判为漂移的正常变化 | 必须重测的信号 | F15 盲测注意 |
|---|---|---|---|
| L1 强光 | 鼻显窄、下颌被阴影削、毛孔被高光洗掉 | 换柔光后几何仍不对 | 高光过曝区不判 |
| L2 弱光 | 毛孔/痣/细纹看不见、眼显小 | 受光区几何仍不对 | “太暗看不清”= cannot verify |
| L3 暖光 | 毛孔显小、唇颊显红、痣显淡 | 痣彻底消失、唇变厚 | 只看几何、不看气色 |
| L4 冷光 | 毛孔/雀斑显清、唇色淡、静脉蓝 | 痣变大变黑、鼻变窄 | “显苍白”不是另一个人 |
| L5 室外阳光 | 眯眼、斑驳光、发丝遮脸 | 阴影里几何仍不对 | 眯眼帧不评 F12 |
| L6 室内灯光 | 半脸暖半脸冷、顶灯眼窝影 | 移开阴影后几何仍不对 | 先问光源、再判肤色 |

---

# 任务 B — 视频连续：开头/中间/结尾/每换姿势角度抽帧，连续全身程 ≥95% 不断裂

本任务扩展 M4（视频抽帧方法），不改 M4 的 fail 规则：**任何抽帧失败 F1–F8 = 视频失败**（M4.3）。新增的是全身连续性检查（C1–C6）与“连续全身程 ≥95% 不断裂”的可执行定义。

## V-R. 抽帧规则（共 10 条）

| # | 规则 | 说明 |
|---|---|---|
| V-R1 | 开头帧 | 第 1 帧。生成器开头往往保真最好；开头过只证明开头，不证明全程。 |
| V-R2 | 中间帧 | 时间中点帧。漂移累积的中段哨兵。 |
| V-R3 | 结尾帧 | 最后 1 帧。漂移累积最严重处；复合误差（脸 + 身 + 鞋）多在结尾暴露。 |
| V-R4 | 每换姿势抽帧 | 每次换姿势后第 1 帧。站 → 走 → 站、坐 → 起、抬手、转身，姿势变了就抽。 |
| V-R5 | 每换角度抽帧 | 每次换角度后第 1 帧。转头、转身、机位移动、推拉摇移。无该角度参考的帧记“角度不在参考集”、不放行（M2.3）。 |
| V-R6 | 每换表情/口型抽帧 | 笑容展开、说话口型（viseme）每个阶段抽 1 帧；按 F5（唇）+ F12（表情）评分，无逐口型漂移阈值，错了记 F5/F12 fail（M4.4）。表情变化是单独标注的测试，永不混进身份测试。 |
| V-R7 | 评审员标记帧 | 快速 scrub 时看着不对的任何帧都加入抽样；抽样不限于 V-R1–V-R6。 |
| V-R8 | 长片按段抽帧 | 长片段每 distinct 姿势/阶段段至少 1 帧（站 → 步 → 站 = 每段至少 1 帧）。抽样单位是姿势/角度段，不是时钟；**不规定每秒抽几帧**（[UNMEASURED]，M4.1）。 |
| V-R9 | 每抽帧都做全身连续检查 | 每张抽帧除 F1–F8 外，还要过 C1–C6 全身连续分类（见下）；任何 C 项 fail = 该帧 fail = 视频 fail。 |
| V-R10 | F15 盲测至少做三帧 | 开头/中间/结尾三帧做 F15 盲测（M4.2）；换姿势/换角度帧的 F15 在有条件时补做。F15 pass 不能挽救 F1–F8 fail（M1.4）。 |

**抽帧规则数：10 条（V-R1–V-R10）。** 其中 M4.1 已有 5 条（V-R1–V-R5 对应 M4.1 的 1–4 项 + V-R7 对应第 5 项）；本轮新增 V-R6（表情/口型，来自 M4.4）、V-R8（长片按段）、V-R9（全身连续检查）、V-R10（F15 三帧）。

## V-C. 全身连续断裂分类（C1–C6，每抽帧逐项 Pass / Fail）

| # | 断裂类型 | 读法（从抽帧上看） | 假信号 / 易误判 |
|---|---|---|---|
| C1 | 肢体断裂 | 手臂/腿在关节处断开、错位、悬空不连；手腕/脚踝处肢体与身体分离 | 衣服遮挡造成的“看不见”不是断裂——遮挡记 cannot verify，不记 fail；但遮挡处在下一帧露出时仍断 = fail |
| C2 | 肢体消失/多出 | 手/脚/腿少一只、多一只、多一根手指/脚趾；脚趾数不对（鱼嘴只露脚趾尖，数得清） | 透视遮挡（后腿被前腿挡）不是消失——看关节与鞋是否还在 |
| C3 | 躯干断裂 | 腰/胸/腹出现横向错位、腰部折断、上下身不连 | 紧身衣褶皱不是断裂；看身体中线是否连续 |
| C4 | 关节错位 | 肘/膝反向弯曲、腕/踝角度不可能、手腕翻折 | 高跟站姿下膝盖微屈、踝跖屈是正常（120mm 跟时小腿缩短、跟腱绷紧，方向性）；反向弯曲才是 fail |
| C5 | 脚与鞋分离 | 鞋飘离脚、鞋跟不在后跟杯正下方、脚从鱼嘴滑出过多、红底与鞋身分离 | 走路相位：跟尖悬空/轻触是正常（SKILL.md 按姿势判触地）；鞋整体离脚才是 fail |
| C6 | 脸/身接缝 | 脖子处换头感、脸与身体肤色/光向不一致、头发与头皮接缝 | 光向不一致先记 confounder（光变任务 A），几何接缝才是 fail |

**连续全身程 ≥95% 不断裂 — 可执行定义：** 所有抽帧（V-R1–V-R8 抽到的帧）逐帧过 C1–C6，**一帧 fail = 视频 fail**（M4.3 同款规则）。“≥95%”是用户定的生成目标：视频全程应 ≥95% 不断裂；本轮文本方法能执行的是抽帧检查，**95% 本身没有已校准的计数方法**（没有逐帧漂移率数字，M4.1 [UNMEASURED]），所以记为目标值、不声称为已测量的通过率。抽帧之间未抽到的帧不声称已检查——抽帧检查的结论只覆盖抽到的帧。

**每抽帧的检查清单（V-R9 执行顺序）：** ① 脸 ≥10% 帧高且完整入框（否则 cannot verify = fail）；② F1–F8 并排比 A；③ F9–F15 记录；④ C1–C6 全身连续；⑤ 角度记录（M2.3）；⑥ 皮肤分部位（M3 + S1：光泽/静脉/压痕可随光与负重帧间变化，某帧皮肤变塑料 = 该帧 fail）；⑦ 鞋：跟 ≥120mm、跟四面黑、红底细线、无防水台、跟尖触地按姿势判。记录格式用 M6（一张 B 一条记录；视频：抽帧按时间戳/帧号列出，写明失败帧与失败项）。

## B1. 开头帧（V-R1 的识别支撑）

- **What:** 视频第 1 帧。识别要点：全身完整入框、姿势是起始姿势（通常站立中性）、脸朝向与 A 可比、光向与 A 记录一致。开头帧最容易过，也最不能代表全程——开头过 ≠ 视频过。
- **Drift from A:** 开头帧脸已对不上 A（F1–F8 任一 fail）= 视频直接失败，不用看后面；开头帧全身已断裂（C1–C6）= 视频直接失败。
- Candidates (query: “woman video first frame standing full body still” + “woman standing full body video opening frame neutral pose”, 2026-12-02):
  1. STRONG — Pexels 视频海报帧：站立瑜伽平衡式，全身、单腿站立、双臂上举；实际视频缩略图，不是摆拍照。
     media: https://images.pexels.com/videos/6019955/balance-body-female-fitness-6019955.jpeg?auto=compress&cs=tinysrgb&dpr=1&w=500
     page: https://www.pexels.com/search/videos/standing%20pose/
  2. STRONG — archive.org MSNBC 视频第 000001 帧：金发女性白背心全身站立、面向镜头、似在说话；**真实视频首帧**，带时间戳文件名。
     media: https://ia600604.us.archive.org/8/items/MSNBCW_20210728_230000_The_ReidOut/MSNBCW_20210728_230000_The_ReidOut.thumbs/MSNBCW_20210728_230000_The_ReidOut_000001.jpg
     page: https://archive.org/details/MSNBCW_20210728_230000_The_ReidOut
  3. STRONG — Pexels 视频海报帧：室内树式瑜伽，单腿站立、双臂上举合掌；实际视频缩略图。
     media: https://images.pexels.com/videos/6452935/pexels-photo-6452935.jpeg?auto=compress&cs=tinysrgb&dpr=1&w=500
     page: https://www.pexels.com/search/videos/standing%20pose/
  4. USABLE — DeoVR VR 健身视频封面：户外人工草坪全身站立、双臂交叉上举拉伸；商业宣传图，姿势是起始拉伸。
     media: https://cdn-vr.deovr.com/images/458/stefanny-cover-app.jpg
     page: https://deovr.com/videos/premium?page=144
  5. STRONG — Filmsupply 股票视频静帧：侧面全身站立、灰色运动套装、双脚并拢、手臂自然下垂；中性起始姿势，身体对齐可读。
     media: https://cdn.filmsupply.net/fs/files/production/clip_th/3435459/2-h.484.gf067z6A7yGtFQvTHLQUTc1i81ufQCnoBKoYaMLx.jpg
     page: https://www.filmsupply.com/stock-footage/tennis-woman?page=49
- Tally: 4 STRONG, 1 USABLE, 0 WEAK, 0 OFF-LABEL. Excluded, not counted: 首搜 #4（纯白空白图，OFF-LABEL）。
- A-vs-B note: 开头帧只认“起始姿势 + 脸可比 + 全身连续”三件事；开头帧好看不加分。

## B2. 中间帧（V-R2 的识别支撑）

- **What:** 视频时间中点帧。识别要点：动作进行中（走路迈步、转身一半、手在动），全身仍连续，脸仍可比；中间帧是漂移累积的哨兵——脸开始滑、肢体开始断多半先在这里露头。
- **Drift from A:** 中间帧脸滑了（F2 眼距变、F4 鼻变小、F8 痣移位）、肢体断了（C1/C4）、鞋飞了（C5）= 视频失败；中间帧运动模糊到脸不可读 = cannot verify = fail，不用“中间本来就糊”当借口（模糊到不可读就不能判，不能判就不放行）。
- Candidates (query: “woman walking video frame mid stride full body”, 2026-12-02):
  1. USABLE — 室内走路侧面全身，灰 T 恤黑 legging，迈步中、手臂自然摆动；日光条纹影落在水泥地。
     media: https://nochora-info.com/wp-content/uploads/2026/07/2026-07-20T13-05-14-324Z-k5dwh_00001_.jpg
     page: https://nochora-info.com/page/88/
  2. STRONG — Pexels 时装视频静帧：长直黑发女性迎面走来、迈步中，全身从头到脚；实际视频帧。
     media: https://images.pexels.com/videos/7760069/pexels-photo-7760069.jpeg?w=600
     page: https://www.pexels.com/search/videos/jeans%20pant/
  3. USABLE — 绿裙女性过街、动态模糊；混杂因素：运动模糊遮住面部细节，只能认全身轮廓与步态，不能认脸。
     media: https://svgtree.com/preview/preview.20276859.jpeg
     page: https://svgtree.com/index.php?cate1=80&seed=&lang=en&cate2=241679&author_id=240225
  4. STRONG — Pexels 走路视频海报帧：黑夹克白上衣黑裤、边走边打电话，全身侧面；实际视频帧。
     media: https://images.pexels.com/videos/5359283/pexels-photo-5359283.jpeg?cs=tinysrgb&dpr=1&w=500
     page: https://www.pexels.com/fr-fr/chercher/videos/femme%20qui%20marche%20dans%20la%20rue/
  5. USABLE — 斑马线摇摄走路，背景横向拖影、主体相对清晰；混杂因素：摇摄模糊，脸不可细读。
     media: https://svgtree.com/preview/preview.20303244.jpeg
     page: https://svgtree.com/index.php?cate1=80&seed=&lang=en&cate2=240770&author_id=240223
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL.
- A-vs-B note: 中间帧最容易拿“运动模糊”当漂移的借口，也最容易拿“运动模糊”当 pass 的借口；纪律：模糊到不可读 = cannot verify = fail。

## B3. 结尾帧（V-R3 的识别支撑）

- **What:** 视频最后 1 帧。识别要点：动作收尾姿势（站定、挥手、转身完成），全身仍连续，脸仍可比；结尾是复合误差暴露处——脸滑 + 肢体断 + 鞋错常同时出现。
- **Drift from A:** 结尾帧脸已不是 A（F1–F8 任一 fail）、肢体断了（C1–C6 任一）、鞋跟不在后跟杯正下方（C5）= 视频失败；结尾帧脸被裁出框 = cannot verify = fail。
- Candidates (query: “woman video final pose ending frame full body” + “woman video ending last frame standing pose full body”, 2026-12-02):
  1. USABLE — trinemay.dk 视频结尾缩略图，女性举臂庆祝、画面左有 “end” 字；字面意义上的结尾帧。
     media: https://trinemay.dk/wp-content/uploads/2024/05/end_thumb-1024x576.webp
     page: https://trinemay.dk/universe/mayeriet/
  2. USABLE — Pexels 全身姿势视频海报帧：亮墙前运动装女性站姿；实际视频帧。
     media: https://images.pexels.com/videos/7148234/africa-african-african-american-art-7148234.jpeg?auto=compress&cs=tinysrgb&dpr=1&w=500
     page: https://www.pexels.com/search/videos/full%20body%20poses/
  3. USABLE — Pexels 身体姿势视频海报帧：深色木地板坐姿女性、浅色背心；实际视频帧，坐姿收尾。
     media: https://images.pexels.com/videos/7896623/pexels-photo-7896623.jpeg?auto=compress&cs=tinysrgb&dpr=1&w=500
     page: https://www.pexels.com/search/videos/body%20pose/
  4. USABLE — Videoblocks 视频缩略图：米色工作室白底、棕发女性挥手微笑、全身；挥手收尾姿势。
     media: https://d2j2uxe7jasn0r.cloudfront.net/thumbnails/video/Hc_TvUoHMjcyusz29/videoblocks-648c6958f8b2823bb0f2dd89_rjxn54py2_thumbnail-1080_02.png
     page: None
  5. USABLE — Shutterstock 视频缩略图：瑜伽垫山式站姿（Tadasana），侧面全身、双脚并拢、手臂自然下垂；站姿收尾。
     media: https://ak.picdn.net/shutterstock/videos/33588637/thumb/1.jpg
     page: https://izobrajeniya.site/i-am-standing-buy
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL. 结尾帧 5 张全部 USABLE、无 STRONG：结尾帧搜索返回大量 AI 卡通与无描述缩略图，干净的真人结尾帧难找。Excluded, not counted: 首搜 #1（Hailuo AI 卡通插画 + MINIMAX/Hailuo AI 水印，OFF-LABEL）、两搜共有的 Filmsupply 3435490 缩略图（无描述，WEAK）。
- A-vs-B note: 结尾帧不要只看脸——结尾最常见的失败是 C5（鞋跟移位）与 C1（手臂断），脸反而可能还像。

## B4. 换姿势抽帧（V-R4 的识别支撑）

- **What:** 每次换姿势后第 1 帧。识别要点：新姿势的第一帧——旧姿势的残影（手臂位置、裙摆、头发）与新姿势是否衔接；同一个人、同一套衣服、同一双鞋；脸在新姿势下仍可比。姿势切换是 AI 视频最容易换人的地方（新姿势 = 新采样，身份锚定最弱）。
- **Drift from A:** 换姿势后脸变了（F1–F8 任一 fail）、衣服/鞋换了、肢体断了（C1–C6）= 视频失败；换姿势后痣移位或消失（F8，外部文献点名：痣是最先迁移的高频特征）= 视频失败。
- Candidates (query: “woman changing pose video frames sequence different poses”, 2026-12-02):
  1. STRONG — Filmora 8 格同模特多姿势：红上衣黑裤白底，惊讶/扶头/指前/托腮/喊叫/大笑/微笑，8 格全是同一人；换姿势后身份不变的正面教材。
     media: https://images.wondershare.com/filmora/article-images/ai-pose-changer-02.jpg
     page: https://filmora.wondershare.com/ai-generation/ai-pose-changer.html
  2. STRONG — Shutterstock 6 连拍同模特：黑无肩带上衣、黑亮 legging、黑高跟鞋，白底 6 种站姿；同一人、同一鞋；media_url 是站内检索地址，缩略图作 fallback。
     media: https://www.shutterstock.com/?mase_doc_id=6366940912858348869
     thumbnail: https://scontent.xx.fbcdn.net/v/t4007.85349-6/526558599_1101650305612928_7153030993004582670_n.jpg?_nc_ht=scontent.xx.fbcdn.net&_nc_cat=108&_nc_ohc=KD9a92ATn2gQ7kNvwGV0gIE&ccb=14-4&oh=00_AQVlNIHhRB2uVp6nrs5h8oY3xDN0R-x6IjMgzf58j4r_tw&oe=6B11D8CE&_nc_sid=d0ad10
  3. USABLE — 手机屏上 3 帧叠放瑜伽序列：平板支撑 → 宽蹲 → 背部伸展，同一人同一场地同一服装；真实的“连续帧”样子。
     media: https://static.tildacdn.one/tild6132-6166-4230-a331-333636653237/noroot.png
     page: None
  4. USABLE — 三联画同红发女性三种硬光姿势：手抚胸/双臂上举/持杂志；姿势变、光变、衣服变——认图时注意：这是三组不同拍摄，不是同一视频的连续帧。
     media: https://videodownloadbot.com/images/video/6ad/fgihn1oh90h7rx8asg4igt3qpaszuzca_standard.jpeg
     page: https://videodownloadbot.com/it/video/model-s-opytom-marketpleysov-kak-snimat-s-zhestkim-svetom-v-studii-pov-927909/
  5. WEAK — Shutterstock 图片页，无描述；只列为候选占位，内容不可读，不计为支撑。
     media: https://www.shutterstock.com/image-photo/2205623129
     page: https://www.shutterstock.com/image-photo/2205623129
- Tally: 2 STRONG, 2 USABLE, 1 WEAK, 0 OFF-LABEL. 换姿势 5 支撑中 4 个可用、1 个 WEAK（#5 无描述）。
- A-vs-B note: 换姿势帧先看痣（F8）——痣是最先迁移的；再看鞋（C5）——换姿势时鞋跟最容易脱离后跟杯；最后看脸。

## B5. 换角度抽帧（V-R5 的识别支撑）

- **What:** 每次换角度后第 1 帧。识别要点：转头/转身/机位移动后的第一帧；新角度的脸与该角度的 A 参考比（M2.3：没有该角度参考的帧记“角度不在参考集”、不放行）；正侧面切换是漂移重灾区（外部文献点名：profile-to-front pivot 帧内漂移最严重）。
- **Drift from A:** 转头后痣换边或消失（F8 fail——翻转图本身就是 F8 fail，M1.1 item 2：永不翻转纠正）；转身后脸变了（F1–F8）；转身后耳朵“被修正”或消失（F7）；转身后头发与头皮接缝（C6）。
- Candidates (query: “woman turning head profile to front video frame”, 2026-12-02):
  1. USABLE — Vecteezy 视频缩略图：长直黑发女性闭眼侧面、暖调虚化背景；转头视频的单帧。
     media: https://static.vecteezy.com/system/resources/thumbnails/002/413/660/original/woman-looking-into-camera-lens-turning-head-and-eyes-video.jpg
     page: https://mavink.com/post/F5F1F6F70FB15A79C1692DEC7BF0D7F2B7AM2F5761/dry-timothy-grass
  2. STRONG — Filmsupply 视频片段缩略图：“女性在风中戏剧性转头”，窗边侧面、卷发、薄纱窗帘；真实转头视频帧。
     media: https://cdn.filmsupply.net/fs/files/production/clip_th/2120796/2-h.484.LKewdmyazDQOBhEBTGPSEUTXKrDhV2JpgKaCBU0d.jpg
     page: https://www.filmsupply.com/clips/a-woman-turns-her-head-in-dramatic-fashion-as-a-breeze-blows-her-hair-and-curtains/554976
  3. STRONG — Filmsupply 视频片段缩略图：黑背景转头、头发飞散；转头瞬间的头发动态可读。
     media: https://cdn.filmsupply.net/fs/files/production/clip_th/1225612/2-h.484.XxS8MUqfOmd3BXggK5xqr8URKG02o8GbMmMvJqdS.jpg
     page: https://www.filmsupply.com/stock-footage/woman-smiling?page=132
  4. USABLE — Shutterstock 视频缩略图：低发髻女性头转向侧面、四分之三面；影棚肖像式转头帧。
     media: https://ak.picdn.net/shutterstock/videos/11162234/thumb/1.jpg
     page: https://anodkatod.ru/turning/heads/
  5. USABLE — Filmsupply 健身视频缩略图：马尾女性头部微转、视线偏左；转头幅度小，可作“小角度切换”的对照。
     media: https://cdn.filmsupply.net/fs/files/production/clip_th/978971/2-h.484.ZPNB1jhvU9yFW53wiel9fAnDUpSSu6sjN8reuDVv.jpg
     page: https://www.filmsupply.com/stock-footage/fitness-couple?page=106
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL.
- A-vs-B note: 换角度帧先看痣在不在正确的一边——转头后痣换边是最常见的翻转漂移；再看 F7（耳朵）：侧面转正时耳朵最容易被“修正”掉。

## B6. 全身连续不断裂（V-R9 / C1–C6 的识别支撑）

- **What:** 多帧序列里同一个人全身连续、无断裂。识别要点：同一人、同一服装、同一双鞋跨多帧不变；肢体在关节处始终连接；躯干中线连续；脚与鞋始终贴合；头发、衣服、鞋跟不闪烁、不变形。连续性不是“每帧都像”，是“帧与帧之间没有断点”。
- **Drift from A:** 任一抽帧出现 C1–C6 任一 fail = 视频失败；序列里衣服/鞋/发色逐帧变（外部文献：夹克变卫衣、发色铜变灰）= 连续性失败；序列里痣逐帧移位 = F8 fail。
- Candidates (query: “woman full body dance video frames continuous movement sequence”, 2026-12-02):
  1. STRONG — PIAX 6 连拍跳跃：同一舞者黑衣黑裤、深蓝影棚，从深蹲到腾空到落地，6 个相位全身连续、无断裂；多重曝光式时间线。
     media: https://image.piax.org/images/ai-video-frame-interpolation/before.webp
     page: https://www.piax.org/ko/ai-video-frame-interpolation
  2. STRONG — media.io 4 格舞蹈序列：同一女性黑吊带米色长裤、日光工作室，转身 4 相位；页面明言“无失真、跨帧主体一致”，是 AI 视频连续性的正面示例（但页面本身是 AI 视频工具对比，工具属性已注明）。
     media: https://images.media.io/ai-images/hunyuan-local-video-human-motion.jpg
     page: https://www.media.io/comparison/best-local-ai-video-generators.html
  3. USABLE — Vidrimo 3 格旋转：尘玫色裹身裙女性旋转，中间帧带重影轨迹与旋转箭头；AI 视频工具（Seedance）演示页，工具属性已注明。
     media: https://vidrimo.com/_next/image?url=https%3A%2F%2Fimg.cdance.ai%2Fuploads%2Fcdn%2Fseedance-2-5%2Fabout%2Freference-motion-control.webp&w=3840&q=75
     page: https://vidrimo.com/seedance-2-5
  4. USABLE — veme.ai 重影舞者：白舞裙女性、左右半透明重影、橙色弧线连手；AI 视频工具演示图，工具属性已注明；重影是后期合成，不是真实连续帧，认图时区分。
     media: https://cdn.veme.ai/static-assets/images/guide/text-with-reference/ref-video.png?x-oss-process=image/resize,w_3840/format,webp/quality,Q_75&v=aa6543470e811750
     page: https://www.veme.ai/video/video-create
  5. STRONG — eyrove 4×4 格 16 帧印度舞：淡粉刺绣 lehenga choli、编号 1–16 帧，全身连续、从站姿到旋转到合掌收尾；最完整的“多帧抽检”样子。
     media: https://eyrove.com/media/works/cdraw-3c26fa4716815699794f/thumbnail.webp?v=4364ce47d2d4d77fc624318736be3fad64d33316e8774d8f0f8d02870506df95
     page: https://eyrove.com/app?case=604166
- Tally: 3 STRONG, 2 USABLE, 0 WEAK, 0 OFF-LABEL.
- A-vs-B note: 全身连续检查先看 C5（鞋）与 C1（肢体断）——视频里最常见的断裂是脚踝处与手腕处；再看 C2（多一只手/脚）——多肢体常出现在转身帧。

---

## §B. 图片支撑总统计（12 个细节 × 5 张 = 60 候选）

| 细节 | STRONG | USABLE | WEAK | OFF-LABEL（已排除，不计） | 5 张列出 |
|---|---|---|---|---|---|
| L1 强光 | 1 | 4 | 0 | 0 | 是 |
| L2 弱光 | 1 | 3 | 1 | 0 | 是 |
| L3 暖光 | 1 | 4 | 0 | 0 | 是 |
| L4 冷光 | 0 | 5 | 0 | 0 | 是 |
| L5 室外阳光 | 3 | 2 | 0 | 0 | 是 |
| L6 室内灯光 | 1 | 4 | 0 | 0 | 是 |
| B1 开头帧 | 4 | 1 | 0 | 0 | 是 |
| B2 中间帧 | 2 | 3 | 0 | 0 | 是 |
| B3 结尾帧 | 0 | 5 | 0 | 0 | 是 |
| B4 换姿势 | 2 | 2 | 1 | 0 | 是 |
| B5 换角度 | 2 | 3 | 0 | 0 | 是 |
| B6 全身连续 | 3 | 2 | 0 | 0 | 是 |
| **合计** | **20** | **38** | **2** | **0（排除的另计，见下）** | **12/12** |

- **每细节 5 张填满数：12/12**（12 个细节各列出 5 个候选，共 60 个 URL，只看、不下载）。
- **5 张全为可用支撑（STRONG + USABLE）的细节数：10/12。** 另 2 个细节各有 1 张 WEAK：L2 弱光 #3（黑白仰拍底光，眼睛被阴影吞掉、脸不可读）、B4 换姿势 #5（Shutterstock 无描述页，内容不可读）。WEAK 计为候选、不计为支撑；不补搜亮图/有描述图来冒充——弱光与换姿势的 WEAK 本身就是检查结论的一部分。
- **已排除的 OFF-LABEL / AI 嫌疑（不计入 60，只作警示）：** L1 首搜 #1（mj02 AI 图）；L3 首搜 #2（数字油画）、#5（lalals AI 管道）、补搜 #1（media.io AI 特效）、#2（godofskills AI 风格指南）、#3（lummi.ai AI 图库）、#4（genur.art AI 艺术）；L4 重搜 pixu.ai（AI 图库）、remix.camera（AI 生成）；L5 首搜 #2（年龄不明的 young girl，不作成年模特支撑）；L6 首搜 #2（来源不明疑似 AI）、#4（Civitai AI 生成）、重搜 #1（openpromptlib 疑似 AI）、#2（Yandex Shedevrum AI 生成）、#4（Lucid Origin AI 图）；B1 首搜 #4（纯白空白图）；B3 首搜 #1（Hailuo AI 卡通 + 水印）、Filmsupply 3435490（无描述，WEAK）。
- **重复/交叉列出（已注明，不重复计分）：** L1 #1 = L6 #3（同图：强光半脸 / 室内窄束灯）；L1 候选池图 = L3 #2（暖金侧面）；L1 重搜 #4（Medium 暖调阳光）= L3 #5（交叉列出，只认暖色一面）。
- **登录墙：** 本轮未使用任何登录墙站点；Pinterest / Shutterstock / Douyin 页均以搜索结果文本 + 公开图片 URL 计，未登录查看。

## §C. 本轮未解决、留待下一轮的事

1. **ArcFace 阈值仍未定**（M5 冲突 0.28–0.85）；本轮未编造 0.95，脸 ≥95% 仍以 F1–F8 条目 + F15 盲测为准。
2. **每种光的毫米漂移阈值 [UNMEASURED]**；光造成的表观变化与真漂移的区分方法已写（换柔光重测），数字没有。
3. **视频漂移率 / 每秒抽帧数 [UNMEASURED]**；抽帧单位是姿势/角度段，不是时钟。
4. **连续全身程 ≥95% 的计数方法未校准**；可执行的是抽帧 + C1–C6 + 一帧失败全失败，95% 记为目标值。
5. **视觉执行未做：** 本轮是文本方法轮；逐张看皮肤纹理（S3）、A-vs-B 并排比、F15 真人盲测、视频抽帧实操，仍是待 live-browser / 看图轮次做的 open work。
6. **冷光与结尾帧无 STRONG：** 冷光搜索多为霜/冰极寒造型、结尾帧搜索多为 AI 卡通；干净的日常冷白光人像与真人结尾帧值得下一轮重搜。

## §D. 交叉引用

- 脸 ≥95% 方法：round3-detail-measurement.md M1（M1.1 setup、M1.2 F1–F8、M1.3 F9–F15、M1.4 F15、M1.5 不是什么）、M5（ArcFace 冲突）。
- 视频抽帧方法：round3-detail-measurement.md M4（M4.1 抽样、M4.2 每帧检查、M4.3 fail 规则、M4.4 动态理论）。
- 皮肤纹理：round3-skin-texture-protocol.md S1（七维 T-a–T-g）、S2（分部位行）、S3（逐张看程序）、S4（未解决）。
- 手/脚核对：round3-detail-hand-leg-verification.md（H1–H10、L1–L8：VERIFIED 13 / CONTRADICTED 2 / UNTESTED 3；H7、H10、L2 仍是提案）。
- 鞋死底线：SKILL.md（跟 ≥120mm、黑漆皮尖头鱼嘴露趾、红底细线、无防水台、跟四面全黑、按姿势判触地）。
- Round 3 完成判定：round3-completion.md（R1 表、R2 verdict：方法完成、数字与视觉执行未完成）。

## §E. 变更记录（本文件）

- NEW round4-light-video.md（2026-12-02）：Round 4 第 2 项（光变）+ 第 3 项（视频连续）的方法与图片支撑。
- 理论学习阶段，未作图；未下载图片；未写节点/Vexlo/订阅/UUID/密码/用户原图内容；未编毫米数与阈值。
