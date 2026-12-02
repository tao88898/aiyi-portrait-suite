# Round 4 — 第4–5项：全身统一、鞋与图搭配两种办法的稳定性 (2026-12-02)

- Status: THEORY ONLY. No image generation. No images downloaded — URLs only, viewed via search results (只看、不下载，看完就记，不留图).
- File: `~/workspace/custom-skills/realistic-stiletto-heels/references/round4-unity-shoe.md`
- Scope: Round 4 items 4–5 only. Item 4 = 全身统一 (Task A). Item 5 = 鞋搭配稳定性，两种办法 (Task B).
- Cross-refs: `round3-detail-skin-body.md` (items 147–1146, What / Normal / Drift / Check 四槽格式，本文件沿用); `round3-skin-texture-protocol.md` (S1 七维 T-a–T-g: 皱纹/肌理/光泽/毛孔/青筋/暗纹/汗毛; S3 逐张看、一人一光); `round2-detail-skin-body.md`; `round2-redo-hand-leg-skin-image-support.md` (Batch 6,  grading STRONG / USABLE / WEAK / OFF-LABEL, 本文件沿用); `heel-anatomy.md` §17 D'Orsay; `prompt-templates.md` (D'Orsay 85 mm 模板 + guard: 提到 120 mm).

## Reference A — 模型爱意 (fixed)

素颜、长直黑发、肤色白、棕色大眼、直鼻、薄唇，右眉上方有一颗小痣，脸 ≥95% 不漂移 (§0)。
**Drift** = A 的稳定、个人特异性状在没有姿势 / 光 / 压迫 / 季节 / 修饰解释的情况下变了：基础肤色 / 底色 (undertone)、痣 / 雀斑 / 晒斑图、静脉分支图、皱褶图、毛发颜色 / 密度图、疤痕、妊娠纹图、关节色素、甲形 / 甲半月可见度。
**NOT drift** = 姿势 / 光 / 鞋 / 季节 / 修饰本应引起的变化：跖屈时足背皮肤被拉伸变白、跟杯 / 鞋口处发白或发红、手下垂时静脉更饱满、冷时鸡皮疙瘩、夏天雀斑加深、一次拍腿毛、一次剃掉。
Rule: 同一部位、同一姿势族、 comparable 光、同一季节 / 修饰状态下比较，才叫 drift；任一不同先记 "incomparable — re-check"，不记 drift。

## §0.2 鞋死底线 (fixed shoe block, 每次顺手核对)

默认鞋 = 黑漆皮尖头鱼嘴露趾、跟 ≥120 mm (EU 37/38)、红底、无防水台、跟四面全黑。
细则：鞋头尖、鱼嘴开口只露脚趾尖；细跟针一样细、直、跟尖黑色小橡胶帽约 5 mm、跟在后跟杯正下方；鞋底鲜红为沿底缘的细条、从头到尾连续、只在底缘，绝不上鞋面、不上跟杆、不成大红块；无防水台 (0 mm)；漆皮只有一条干净高光带、跟鞋面曲线走，不映房间 / 窗户、不出爆点；内里浅色皮面，在开口、鱼嘴内、跟部可见。
**鞋块固定、不能被挤掉**：鞋块在提示词里位置固定、单独一段、每次逐字核对 (见 B4 八项检查)。任何一次生成里鞋块被挤掉 = 该次鞋检查 fail，不管图其余部分多好。

## Method

- 每细节 5 张图片支撑 (URL 链接，不下载)，目的认得出来、分得清，不是证明。搜索引擎逐细节搜 (`/opt/hatch/bin/image-search`，每查询 `--max-results 5`，2026-12-02)。
- Grading (沿用 Batch 6): STRONG = 紧特写、真人、标签吻合；USABLE = 展示该特征、有 confounder 注明；WEAK = 肖像 / 无描述 / 占位链接、几何不可读；OFF-LABEL = 实际是另一主体 (如 AI 生成图)——只作对照 / 警示，**绝不计入支撑**。
- 只用能打开的网站，登录墙直接去掉忽略。本轮 image-search 返回结果均来自公开可索引页面，未用登录墙站点；Shutterstock 占位链接 (media_url 为搜索页而非图片文件) 记 WEAK，不伪装成 STRONG。
- 毫米数、阈值量不出的如实记为没量、不编数。本文件出现的唯一毫米数是已定的鞋跟 ≥120 mm、跟尖约 5 mm、无防水台 0 mm (来自既有技能文件，非本轮新量)；皮肤厚度 "足背约 2 mm / 足底 4–5 mm" 沿用 round 3 已有记录，未在本轮重新量出，仍标 [UNMEASURED — 沿用]。
- 每细节格式：What / Normal variation / Drift from A / Check against A (沿用 round3-detail-skin-body.md 四槽)。

## 文字来源 (text sources, 2026-12-02 搜索)

- 全身肤色并非处处相同、随部位与季节变：Springer, "Exploratory study on the body distribution of skin color, pigmentation and degree of tan in Central European Caucasian Women", 20 名中欧白人女性、18 个身体部位、L*a*b* 测量；结论：肤色在冬季已明显随部位不同，相邻部位也可辨出颜色不同；夏天晒黑程度手、臂、足背最明显，其次是脸。https://link.springer.com/article/10.1007/s43630-024-00533-6
- 脸常比身体白的原因：日晒防护不均、脸部表皮更薄 (血流与底色更透)、亮肤产品过度使用、室内工作。https://www.alibaba.com/product-insights/why-is-my-face-paler-than-my-body-and-how-to-achieve-even-tone.html
- 均匀肤色定义：皮肤在脸或身体各部位保持同一颜色；底色分暖 / 冷 / 中性三类，腕部静脉颜色是判断线索之一。https://www.provenskincare.com/skin-tones/even-skin-tone/
- 内侧上臂是皮肤科测基线肤色的标准参照点：几乎不晒太阳，最接近无 UV 历史的本色；与脸 / 手 / 前臂的差值即 UV 历史造成的偏移量。https://kojiecare.com/blogs/blog/inner-arm-lighter-skin-tone-spf-meaning?srsltid=AYCX9vLnEMBWi-P9RdONwc6MehR9rJMxyEwmB1gaKUjxBLimDem8otHJ
- D'Orsay 定义：鞋侧 (一侧或双侧) 沿足弓切掉、露出足弓，鞋头与后跟包住；尖头 + 包住后跟时从正面看像经典 pump，侧面才见切口。https://www.fashiongonerogue.com/articles/types-of-heels/ ；另见 http://highheelher.com/blog/dorsay-pumps-styling-guide (切口在足弓、内侧单侧或双侧均可) 与 https://www.ApparelSearch.com/clothes/brands/womens/d/dorsay_womens_fashion_label.htm (两片式：鞋头与后跟盖住、足弓露出；无侧面材料固定，全靠鞋头与后跟合脚)。
- 注意：市售 D'Orsay 常见跟高 85 mm (如 Badgley Mischka Baylee 85 mm)，低于本项目死底线；作本项目主款时必须提到 120 mm，85 mm 款只作款式参照、不作主款。见 prompt-templates.md D'Orsay guard。

---

# Task A — 全身统一 (U0–U5)

## U0. 全局规则 (所有部位共用，先于分部位检查)

- **一人、一光、一底色。** 同一张图里所有可见部位共用一个人的基础肤色 + 同一个底色 (暖 / 冷 / 中性) + 同一束光。底色以 A 的内侧上臂为基线锚点 (该处最接近无 UV 本色，见上文文字来源)；其余部位的色差只能是日晒梯度 (见 U0-b)，不能是底色翻转。
- **U0-a 底色不翻转。** 脸冷底色、手暖底色、腿中性底色同框 = 分裂，fail。正常：同一底色在不同部位因血流 / 厚度看起来略有冷暖偏向 (脸薄透血色、足背静脉透青)，但静脉色、唇色、耳廓色要同向。
- **U0-b 日晒梯度，不是色块。** 真实色差是渐变：常晒部位 (手、臂外侧、足背、肩) 略深于少晒部位 (内侧上臂、躯干遮盖处)，且按季节整体移动 (夏天整体略深、雀斑加深)。色块式跳变 (脸白、手黄、脚灰、腿粉红，无光照理由) = 拼接，fail。Springer 研究支持：色差随部位不同，但相邻部位是渐变可辨、非跳变。
- **U0-c 纹理七维跨部位一致 (S1)。** 同一张图里 T-a–T-g 每一维必须跨部位自洽：脸有毛孔、脚无毛孔 = 磨皮拼接；脸光泽局部、脚全身均匀油光 = 光泽分裂；手掌有静脉、足底有汗毛 = 解剖错误。任一维跨部位冲突即 fail 融合检查 (§7 X2 / §8 X5)，即使各部位单看都 pass。
- **U0-d 压迫与姿势只解释局部。** 120 mm 跟只解释：足背拉伸变白、跟杯 / 鞋口发红、跖骨头受压、小腿缩短方向 (未量出百分比，不编数)。它不解释脸变白、手变黄、躯干变色。拿鞋解释全身色差 = 误用，fail。
- **U0-e 检查顺序。** 先看底色 (U0-a) → 再看日晒梯度 (U0-b) → 再看七维 (U0-c) → 最后看单部位细节 (U1–U5)。底色错了不必再看毛孔。

## U1. 脸部 (A1)

- **What:** A 的脸：肤色白、素颜，毛孔鼻翼 / 面颊最大、额头 / 下巴较细；T 区光泽高于面颊、颧骨柔光、下颌哑光；表情纹只随肌肉走、静止的年轻脸无纹；右眉上方一颗小痣位置固定。
- **Normal variation:** 夏天雀斑略深；运动 / 热后脸颊泛红；T 区在暖光下略亮；笑时眼角 / 嘴角纹出现、静止消失；素颜仍有细绒毛 (侧光特写才见)。
- **Drift from A:** 底色翻转 (冷变暖或反之)；痣移位 / 消失 / 增多；毛孔全脸同等大小或全脸消失 (塑料感)；T 区与面颊光泽颠倒 (面颊油亮、T 区哑光)；脸比脖子 / 手白出一个色阶且无防晒 / 修饰解释。
- **Check against A:** 同光同姿势并排放 A 与 B：先对痣 (右眉上方) → 再对底色 (脸 vs 内侧上臂) → 再对毛孔分布 (鼻翼 > 额头) → 再对光泽分布 (T 区 > 面颊)。任一错记 drift，注明行号 (如 "脸 — T-c：光泽颠倒")。
- Images (query: "fair skin woman face close up natural skin texture pores", 2026-12-02):
  1. STRONG — A tight close-up portrait of a young woman's face, cropped to show the right side from forehead to chin against a plain gray background. The image is a clinical...
     media: https://www.puravidamedspa.com/_astro/oily_skin_enlarged_pores_5_8a13ebd4fd_ZIl5az.webp
     page: https://www.puravidamedspa.com/concerns/dilated-pores-treatment/
  2. STRONG — A close-up portrait shows a woman with her eyes closed, presented as a beauty or skincare showcase. The image is a tight crop of her face from just above the ey...
     media: https://images.squarespace-cdn.com/content/v1/696dd30d625d1279d151fa87/1471b4c7-d174-4ae6-bf1c-870c8efde07a/Clean+and+beauty.jpeg?format=500w
     page: -
  3. STRONG — This is a tight close-up portrait of the right side of a person's face, focusing on skin texture, likely for beauty or skincare purposes. The image shows a woma...
     media: https://static.tildacdn.com/tild6534-3336-4237-b138-336230373064/close-up-portrait-wo.jpg
     page: -
  4. STRONG — An extreme close-up photograph focuses tightly on the right side of a person's face, filling the frame from eyebrow to mouth. The image shows a blue eye with da...
     media: https://res.cloudinary.com/stills-website/image/private/t_2xl,f_auto/v1/files/images/9fe83e6b-7e5b-47ca-b6ca-6bca229348a2.jpg
     page: https://www.stills.com/stock-images/makeup?page=5
  5. USABLE — A tight cropped close-up of a person's right facial profile emphasizes healthy-looking skin. The image shows the right side of a face from just above the eye to...
     media: https://rossenkosmetik.de/cdn/shop/files/freepik__use-the-img1-as-the-exact-reference-photokeep-the-__81280.jpg?v=1773835780&width=1500
     page: https://rossenkosmetik.de/products/vitamin-c-set
     note: tight profile crop; pore detail less explicit
- Tally: 4 STRONG, 1 USABLE, 0 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 5/5。

## U2. 手部 (A2)

- **What:** 手背皮肤薄、可滑动，静脉与肌腱在手背可见；掌心厚、紧贴、无表面静脉、无毛；指节皱褶浅 (手背) vs 掌纹深而固定 (掌心)；指甲形 / 甲半月稳定。
- **Normal variation:** 惯用手略大、静脉略多、茧略厚；手下垂时静脉更饱满、抬高后回落；冷时手背略白、热时略红；年龄增长静脉更显。
- **Drift from A:** 掌心出现表面静脉 (= H4 fail)；手背静脉在一张图里消失、下一张暴起，无姿势解释；手比脸白 / 黄出一个色阶；左右手互为镜像克隆 (大小、静脉、皱褶完全相同)；指甲形 / 甲半月变了。
- **Check against A:** 对手背 (不是手掌)：静脉只在手背 → 指节皱褶图 → 手 vs 脸底色 (同光) → 左右手不对称性 (惯用手略大)。掌心有静脉直接 fail，不必再看其余。
- Images (query: "woman hand back close up fair skin veins natural", 2026-12-02):
  1. STRONG — A close-up photograph centers on the back of a human hand, filling most of the frame with skin texture and prominent veins. The image is shot in tight macro, sh...
     media: https://images.pexels.com/photos/7479558/pexels-photo-7479558.jpeg?auto=compress&w=1260&h=750&dpr=1
     page: https://www.pexels.com/photo/extreme-close-up-of-a-hand-7479558/
  2. STRONG — The image is a tightly cropped photograph of the back of a person's right hand, presented as a study in skin texture and anatomical detail under soft light. The...
     media: https://assets.st-note.com/production/uploads/images/257127751/rectangle_large_type_2_eebf2566b98b3472c87620040d979140.jpg?width=297&dpr=2
     page: https://note.com/ot_k/archives/2026/03
  3. USABLE — A close-up photograph shows a person's hands and lower forearms, emphasizing prominent, raised veins on the backs of both hands. The image is tightly cropped fr...
     media: https://thekimmelinstitute.com/wp-content/uploads/2026/06/woman-displaying-prominent-hand-veins.webp
     page: https://thekimmelinstitute.com/category/vein-health/
     note: veins very prominent — age/body confounder; use only for vein location (dorsal yes, palm no)
  4. USABLE — This is a close-up photograph that centers entirely on the back of a person's hand highlighting prominent veins and a light pink manicure against a soft pink ba...
     media: https://i.makeup.com.ua/bc/h/hc/hcxw0pejl592.jpg
     page: https://beautycrowd.com:443/uk/post/48512/
     note: pink manicure confounds nail judgement
  5. USABLE — A clinical close-up photograph shows the back of a pale human hand with prominent veins and detailed skin texture, presented in a style typical of medical or we...
     media: https://createursante.fr/images/decouvrez-comment-le-collagene-verisol-combat-efficacement-le-vieillissement-600.webp
     page: https://createursante.fr/bien-etre/
     note: clinical style; veins emphasised
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 5/5。Confounders: A2-3 静脉极度凸起 (年龄 / 体质因素)；A2-4 粉色美甲干扰指甲判断；A2-5 临床风格、静脉偏重——三者只用于认静脉位置 (手背有、掌心无)，不用于认 A 的静脉粗细。

## U3. 脚部 (A3)

- **What:** 足背皮肤薄约 2 mm [UNMEASURED — 沿用]、可滑动，足底厚 4–5 mm、无毛、无表面静脉；足背静脉多人可见；横纹固定在跖趾 / 趾间关节处；120 mm 跟时足背拉伸变白、鱼嘴口 / 跟杯处微红、跖骨头受压。
- **Normal variation:** 跖屈时足背更白、肌腱更显；站立负重时足底纹加深；跟杯摩擦处微红、脱鞋后消退；足背静脉在热 / 下垂时更显。
- **Drift from A:** 足底出现静脉或汗毛；足底纹理与足背纹理相同 (同等毛孔 / 同等光泽)；足比腿白 / 灰出一个色阶；脚趾数、趾甲形变了；鱼嘴口红晕变成整片红斑或完全消失 (与鞋口压迫位置对不上)。
- **Check against A:** 对足背 (不是足底)：静脉只在足背 → 足底无毛无静脉 → 足 vs 腿底色 (同光) → 鞋口红晕位置 (鱼嘴口、跟杯、趾节处三点)。足底有静脉 / 有毛直接 fail。
- Images (query: "woman bare feet dorsum close up real photo skin texture" 重搜，2026-12-02；首搜混入 AI 生成图，见 OFF-LABEL 注):
  1. USABLE — A close-up photograph shows a person's bare feet resting on a textured gray fabric surface, likely a couch or cushion. The image is tightly cropped, with the ma...
     media: https://www.ktk567.com/wp-content/uploads/2023/12/09085352329.jpg
     page: https://kkshe.top/69197.html
     note: sole close-up on fabric; use for sole texture (thick, no hair/veins)
  2. USABLE — The post is a tight close-up photograph of the sole of a bare human foot held up toward the camera, serving as a detailed view of foot skin texture.

The image ...
     media: https://www.unpluggedbeauty.co.za/cdn/shop/files/After.avif?v=1773477596&width=832
     page: https://www.unpluggedbeauty.co.za/products/urea-foot-cream-moisturizer
     note: sole held to camera; use for sole texture
  3. USABLE — A minimalist studio close-up of a woman's bare lower legs and feet posed against a pure white background, clearly intended as a stock-style image for foot care,...
     media: https://begma.ru/wp-content/uploads/beautiful-women-feet-isolated-on-white-close-up-scaled.jpg
     page: -
     note: studio feet on white; use for dorsum/leg tone continuity
  4. WEAK — The post is a close-up photograph focused on a pair of bare feet presented soles-up to the camera. Two human feet dominate the frame from the balls to the heels...
     media: https://www.shutterstock.com/?mase_doc_id=5159136805652606841
     page: -
     note: media_url is a Shutterstock search placeholder, not an image file; description is a real soles-up photo
  5. OFF-LABEL — A close-up, overhead view of a person's bare feet, with the individual's face blurred in the background.
     media: https://ideogram.ai/assets/image/balanced/response/tfdC1mesTEqR-tKT11JXRQ@2k
     page: https://ideogram.ai/g/YJL-OQXmT_W1TjPufRRSWQ/1
     note: AI-generated image (Ideogram) — contrast only, NEVER counted as support
- Tally: 3 USABLE, 1 WEAK, 1 OFF-LABEL, 0 STRONG. 5/5 填满，**有效支撑 3/5** (OFF-LABEL 与 WEAK 均不计)。A3-4 为 Shutterstock 占位链接 (media_url 为搜索页而非图片文件)，描述为真人足底特写，记 WEAK；A3-5 首搜第 1 条为 Ideogram AI 生成图，OFF-LABEL，只作对照 (AI 足常把足底纹理画成足背纹理)，绝不作支撑。A3 需补 2 张 (1 张真人足背特写 STRONG + 1 张替换占位链接) 才能算 5/5 有效支撑——列为 open gap，不虚报填满。

## U4. 腿部 (A4)

- **What:** 胫前皮肤薄、贴骨、比小腿肚亮；膝盖比大腿亮；膝纹只在屈膝时、踝前纹只在跖屈时；大隐静脉在腿内侧、 小隐静脉在小腿后 / 踝后，为 faint 蓝色蜿蜒线；袜 / 丝袜带痕 faint、水平、正在带子坐过的位置。
- **Normal variation:** 夏天手、臂、足背晒黑最明显、其次是脸 (Springer)；腿毛一次有、一次剃掉 (修饰解释)；120 mm 跟时小腿缩短、跟腱绷紧或放松随步态相位变——方向性，未量出 120 mm 百分比，不编数；久站后小腿静脉略显。
- **Drift from A:** 大隐 / 小隐静脉变成凸起紫色网；膝纹在伸直腿上出现、踝纹在放松脚上出现；腿的毛孔与脸同等大小；腿比脚 / 比躯干跳变一个色阶；袜痕无带子可解释、或左右腿对称复制。
- **Check against A:** 对胫前光泽 (胫 > 腓肠肌) → 对静脉位置 (内侧 / 后侧，不在腹前) → 对腿 vs 脚底色 (同光、渐变) → 对膝 / 踝纹 (只在屈曲时)。静脉成网直接 fail。
- Images (query: "woman bare legs full length fair skin natural light", 2026-12-02):
  1. STRONG — A bright, minimalist stock photo shows a woman sitting on the floor to display her smooth bare legs and feet, implying promotion of leg skin aesthetics. The ima...
     media: https://www.mcaestheticsclinic.com/_next/image?url=%2Fimages%2Foptimized%2FsmoothLegs.webp&w=640&q=90&dpl=dpl_3WKV1ofMVa4Qjiovp6d1YMpRwCBa
     page: https://www.mcaestheticsclinic.com/sclerotherapy
  2. WEAK — [no description returned]
     media: https://essential-beauty-needs.com/images/legs-close.jpg
     page: https://essential-beauty-needs.com/prehana-mukumi.html
     note: no description returned; geometry cannot be verified
  3. STRONG — A close-up photograph emphasizes slender bare female legs bathed in sunlight beside a window. The image shows the lower half of a person sitting on a white wind...
     media: https://d22ku65k4a4snt.cloudfront.net/17BD363EA/nNoF8RQQ3dlH/aflo_228369924.jpg
     page: https://www.afloimages.com/search/chakra.html
  4. STRONG — A minimalist studio photograph shows the lower half of a person's body, cropped at the upper thighs, with bare legs extended straight upward against a plain whi...
     media: https://www.datocms-assets.com/38546/1675719343-adobestock_500324128.jpeg?auto=format&dpr=0.55&w=3648
     page: https://qa.airsculpt.com/airsculpt-daily/29/
  5. WEAK — [no description returned]
     media: https://www.shutterstock.com/?mase_doc_id=8926777823860623103
     page: -
     note: no description returned; geometry cannot be verified
- Tally: 3 STRONG, 0 USABLE, 2 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 3/5。A4-2、A4-5 无描述返回，无法核验几何，记 WEAK，不虚报为 USABLE；A4 需补 2 张带描述的真人腿部特写才能算 5/5 有效支撑——列为 open gap。

## U5. 躯干 / 手臂 (A5)

- **What:** 胸 / 上臂内侧皮肤薄，背部最厚；毛孔胸 / 背大于臂；锁骨 / 肩 / 上胸较亮、腹 / 背较哑；前臂可见头静脉 / 贵要静脉，腹部几乎无表面静脉；内侧上臂 = 本色基线锚点 (几乎不晒太阳)。
- **Normal variation:** 肩部晒黑比内侧上臂明显 (日晒梯度最大的一对)；颈纹随屈颈出现；坐 / 弯时腰部折纹；妊娠纹线性分布于髋 / 大腿 / 腹 / 胸，新纹红紫、成熟纹白银 [SINGLE-SOURCE]。
- **Drift from A:** 躯干底色与脸底色翻转；腹部出现表面静脉网；背部毛孔消失 (磨皮) 而脸保留毛孔；妊娠纹图移位 / 增减；锁骨光泽与腹部光泽颠倒。
- **Check against A:** 先对内侧上臂基线 (全身最白处应是它，不是脸) → 再对锁骨 / 腹光泽 (锁骨 > 腹) → 再对毛孔 (胸 / 背 > 臂) → 再对妊娠纹图 (位置固定)。脸比内侧上臂白得多且无解释 = 可疑，先记 incomparable 再查光 / 修饰。
- Images (query: "woman bare shoulders arms fair skin natural light studio", 2026-12-02):
  1. STRONG — A studio portrait of a young woman posed with her arms crossed over her chest against a plain neutral background. The image shows a close-up of a young woman wi...
     media: https://cdn.fstoppers.com/photos/68229/06/02/007d049f705b2ac8a4baee8dd687da37.jpg
     page: https://d7.fstoppers.com/media/928061
  2. STRONG — This is a studio portrait of a woman against a plain light gray background, presented as a beauty or fashion image. The woman has dark brown hair pulled back fr...
     media: https://images.squarespace-cdn.com/content/v1/6327a21bbb51d91b8aef232a/5b54f5e5-e496-44f1-a9d5-d23988f424f9/Ora+Edited+Selects-6649.jpg?format=2500w
     page: https://www.alexandramartin.co/portfolio/ora-rebrand
  3. WEAK — A studio portrait of a woman posed topless against a plain light background. The image shows a woman from the mid-torso up, turned over her left shoulder to fac...
     media: https://www.shutterstock.com/?mase_doc_id=1471840387285804551
     page: -
     note: media_url is a Shutterstock search placeholder, not an image file
  4. USABLE — A close-up studio portrait of a young woman with long wavy brown hair, shown from the shoulders up against a plain gray background. She is topless and covering ...
     media: https://dr-katjawendl.de/images/sexy-young-woman-with-long-hair.jpeg
     page: https://dr-katjawendl.de/profhilo-structura.html
     note: implied-nude studio portrait; arms crossed obscure part of torso
  5. USABLE — A studio beauty portrait of a young woman with her bare shoulders and upper chest visible against a plain light background, posing with both hands raised near h...
     media: https://beauty-guide.de/wp-content/uploads/2026/03/Motiv_G_FS26_Credit_ZV-Friseurhandwerk_Erwin-Wenzel-760x510.jpg
     page: https://beauty-guide.de/
     note: beauty portrait; bare shoulders/upper chest visible
- Tally: 2 STRONG, 2 USABLE, 1 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 4/5。A5-3 为 Shutterstock 占位链接，记 WEAK；A5-4 为 implied-nude 棚拍 (手臂交叉遮挡)，肩 / 锁骨可见但构图有遮挡 confounder，记 USABLE。

---

# Task B — 鞋搭配稳定性：两种办法 (B0–B4)

## B0. 两种办法总表

| 办法 | 一句话 | 默认 | 稳定性 | 最大风险 |
|---|---|---|---|---|
| (1) 按图搭配 | 每张图按服装 / 姿势 / 场合另选合适的鞋 | 否 | 低—中：每换一次鞋就多一个 drift 面 | 鞋块被挤掉、跟高滑落 <120 mm、平台混入 |
| (2) 默认固定 15 号侧空 D'Orsay | 每张图同一只鞋：15 号侧空 D'Orsay (黑漆皮、尖头、鱼嘴露趾、跟 ≥120 mm、红底、无防水台、跟四面全黑)，选定后该次固定 | **是** | 高：鞋是常量，只有图变 | 与个别服装 / 姿势冲突时显得不搭；足弓露出在长阔腿裤下被遮住 |

**总规则：默认用办法 (2)。办法 (1) 只在 B3 触发条件满足时用，且一次只定一只鞋、定后该次固定，不许中途换鞋。**

## B1. 办法 (1) 按图搭配

- **What:** 读图定鞋：服装正式度 (晚礼 / 日常 / 运动)、颜色 (黑鞋配深色、与浅色服装的对比度)、腿露出程度 (裙长 / 裤型)、姿势 (站 / 走 / 坐)、地面 (室内光面 / 户外)。在 §0.2 死底线内选：黑漆皮、尖头、鱼嘴露趾、跟 ≥120 mm、红底、无防水台、跟四面全黑——**死底线内的选，不是死底线外的选**。参考图里的鞋若带防水台 (如 Very Prive 15–20 mm 平台)，只取其鱼嘴 / 漆皮 / 红底作参照，平台必须去掉；带平台的鞋不是 "搭配"，是违规。
- **适用场景：** 服装本身就是主体、需要鞋与服装对话的编辑图；同一组图里服装跨度大、固定一只鞋会明显抢戏或失礼的场合；用户当次明确点名要换鞋。
- **不适用场景：** 作品集连贯性为主的组图；鞋本身就是主体的图；上一张刚用办法 (2) 且无触发条件 (见 B3)；时间 / token 紧、需要一次过关的图。
- **Normal variation (允许变)：** 同一只鞋在不同光下高光位置移动；鱼嘴露趾尖 1 个 vs 2 个 (姿势致)；红底在侧光下亮度变。**不允许变：** 鞋型、跟高、平台有无、红底有无、漆皮 / 哑光。
- **Drift from A (鞋的 drift)：** 同一组图里鞋头尖变圆、鱼嘴变封闭、跟高目测缩水、红底时有时无、平台时有时无——任一即鞋 drift，该次 fail。
- **Check against A (鞋的 A = §0.2 鞋块)：** 每张 B 对鞋块八项 (B4)：尖头、鱼嘴只露趾尖、跟 ≥120 细直黑四面 + 5 mm 跟尖、红底细条连续、无平台、漆皮单高光、浅色内里、接地按姿势。任一错记鞋 drift。
- Images (query: "black patent peep toe stiletto heels red sole product photo" 重搜，2026-12-02；首搜多为社交 / 论坛图，鞋型难核验，改用产品图认鞋):
  1. USABLE — A studio product photograph of a single women's high-heeled shoe against a plain white background. The shoe is a Christian Louboutin black patent leather peep-t...
     media: https://www.louboutinforcheapoutlet.com/media/catalog/product/cache/1/thumbnail/600x600/9df78eab33525d08d6e5fb8d27136e95/1/1/1150600bk01-1150600bk01-additional_2-ecommerce-christianlouboutin-newveryprive-1150600_bk01_4_1200x1200.jpg
     page: https://www.louboutinforcheapoutlet.com/review/product/list/id/10044/category/591/
     note: Very Prive platform peep-toe — platform confounder: recognise peep/patent/red sole only, subtract platform
  2. USABLE — A single black patent leather high-heeled shoe is displayed in profile against a plain white background. The shoe is a peep-toe pump with a platform sole, a sti...
     media: https://cdn-images.farfetch-contents.com/38/04/53/09/38045309_71012311_1000.jpg
     page: -
     note: peep-toe platform — same platform confounder
  3. USABLE — A studio product shot of a single black patent-leather high-heeled pump against a plain white background, presented for commercial display. The shoe is shown in...
     media: https://brandsblogger.com/christianlouboutin-newveryprive-3170637_bk01_2_1200x1200_1511946478/
     page: -
     note: Very Prive platform — same platform confounder
  4. USABLE — A product photograph of a single black patent leather high-heeled shoe against a plain white background. The shoe is a peep-toe platform pump with a very high s...
     media: https://www.picclickimg.com/QsUAAOSwGmpjnRSe/Christian-Louboutin-New-Very-Prive-Patent-Leather-Peep.webp
     page: https://picclick.ca/Christian-Louboutin-Black-Patent-Leather-Very-Prive-Peep-404919767108.html
     note: Very Prive platform — same platform confounder
  5. USABLE — A product photo of a single black patent leather high-heeled shoe against a stark white background. The shoe is a peep-toe pump with a very high stiletto heel a...
     media: https://a.1stdibscdn.com/christian-louboutin-black-patent-leather-hyper-prive-pumps-size-38-for-sale/v_13101/v_215141721704790816329/v_21514172_1704790816824_bg_processed.jpg?disable=upscale&auto=webp&quality=60&width=960
     page: https://www.1stdibs.com/buy/black-patent-shoes-womens-heels/
     note: Hyper Prive platform — same platform confounder; 1stDibs listing
- Tally: 0 STRONG, 5 USABLE, 0 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 5/5。Confounder 全员：5 张均为带防水台的 Very Prive 系鱼嘴款 (平台 15–20 mm)，与目标鞋 (无防水台 0 mm) 的差别必须在认图时主动减掉——只认鱼嘴 / 漆皮 / 红底 / 尖头，不认平台。B1-1 来源为折扣站 (louboutinforcheapoutlet.com)，只作款式参照，不作真伪 / 购买依据。

## B2. 办法 (2) 默认固定 15 号侧空 D'Orsay

- **What (15 号定死)：** 侧空 D'Orsay 款：鞋侧沿足弓切掉、露出足弓，鞋头与后跟包住；黑漆皮、尖头、鱼嘴露趾 (只露脚趾尖)、跟 ≥120 mm (EU 37/38)、红底 (底缘细条、从头到尾连续)、无防水台、跟四面全黑、跟尖黑色约 5 mm、跟在后跟杯正下方、直而略后倾；内里浅色皮面。款式来源：18 种款式中主人强推 15 号 (2026-12-02)；D'Orsay 定义见文字来源 (侧切露足弓、头尾包住)。
- **适用场景 (默认)：** 作品集组图、鞋为主体的图、需要跨图对比脸 / 皮肤的图、用户未点名换鞋的一切情况。鞋是常量，脸与皮肤的变化才读得出来。
- **不适用场景：** 服装明确要求封闭鞋面 (如极正式全封闭场合，按 B3 触发才换)；足弓露出会被长阔腿裤完全遮住且用户要点名看鞋的图 (此时换办法 (1) 选露趾更多的款，或改裤型——改裤型优先于换鞋)；脚踝 / 足弓有伤 / 纹身需遮盖的图 (遮盖需求优先)。
- **Normal variation (允许变)：** 侧空切口在行走 / 跖屈时露出足弓多一点、站立时少一点；鱼嘴露 1 个趾尖为主；高光随光走。**不允许变：** 切口变成全侧空 (脚要掉出来)、切口消失变普通 pump、跟高、红底、平台。
- **Drift from A (鞋的 drift)：** 切口时有时无、切口深浅跳变、足弓露出变成脚背全露、跟高目测缩水、红底消失。任一即鞋 drift。
- **Check against A：** 除 B4 八项外，加 D'Orsay 两项：侧切存在且只露足弓 (不露脚背、不露脚趾侧面)；后跟包住、行走时跟不脱 (跟杯贴合)。切口消失 = 鞋型 drift，直接 fail。
- Images (query: "black patent D'Orsay pump pointed toe stiletto heel", 2026-12-02):
  1. USABLE — This is a studio product photograph of a single black high-heeled pump shoe against a plain white background, designed to showcase the shoe's shape and finish. ...
     media: https://cdn.dahlialabs.dev/fotomancer/_/rs:fit:960:0/plain/products://resized/products/63449df2-915e-d02e-dabf-4882b082bd62/4ba96d40-346d-758d-cc83-cf0f62e705c8@webp?resized=v2
     page: -
     note: glossy patent stiletto pump, shape-compatible; not labelled D'Orsay in description
  2. USABLE — This is a studio product photograph of a single black stiletto high-heeled pump, isolated on a plain white background, presented to showcase its design. The sho...
     media: https://gomez.ro/assets/photo/margin-25/upload/product/761/le235w000005001003732-trim-800-800.jpg.webp
     page: https://www.istoric-preturi.info/pd/53899205/3090861306/le-silla-de-piele-tenisi-andrea-alb-39?utm_source=istoric-preturi&utm_medium=site&utm_campaign=product&utm_content=samebrand_full
     note: black stiletto pump, shape-compatible; not labelled D'Orsay in description
  3. STRONG — A product photo shows a single black patent leather high-heeled pump against a plain white background, presented in side profile with the toe pointing left. The...
     media: https://cdn.media.amplience.net/i/frasersdev/23192703_o_a1?fmt=auto&upscale=true&w=2880&h=2880&v=20260108170327&sm=scaleFit&$h-ttl$
     page: -
     note: explicitly described as a d'Orsay style with pointed toe — the kind reference for B2
  4. USABLE — This is a product image of a single black high-heeled pump. The shoe is presented in profile against a plain, light gray or off-white background, isolated with ...
     media: https://lamodeindex.com/media/658474/?image=0&width=900&format=avif
     page: -
     note: black pump profile; not labelled D'Orsay in description
  5. USABLE — A product photograph of a single black high-heeled pump against a plain white background. The shoe is a Tom Ford patent leather D’Orsay pump with a pointed toe,...
     media: https://hrd-live.cdn.scayle.cloud/images//69058c0538cea97469ca50e521ad3e6b.jpg?brightness=1&width=960&height=1280&quality=75&bg=ffffff
     page: https://www.harrods.com/en-gb/partywear/womens/shoes
     note: Tom Ford patent D'Orsay, pointed toe — BUT heel approx 105 mm in description, BELOW the 120 mm floor; kind reference only, guard to 120 mm
- Tally: 1 STRONG, 4 USABLE, 0 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 5/5。注：只有 B2-3 在描述中明确标为 D'Orsay 款；B2-1/2/4 为形状相容的黑漆皮尖头 pump，未在描述中标 D'Orsay，认款式时以 B2-3 为准、其余为形状参照。B2-5 为 Tom Ford D'Orsay，描述跟高约 105 mm——**低于 120 mm 死底线**，只作款式参照，作主款时必须提到 120 mm (guard)，105 mm 数值不进提示词。

## B3. 切换规则与稳定性判定

- **切换规则 (办法 2 → 办法 1)：** 须同时满足三条才换：(a) 触发条件真实存在——服装 / 姿势 / 场合与 15 号 D'Orsay 明确冲突 (列出冲突点，如 "全封闭礼服 + 侧空露足弓显得失礼")，不是 "想换个新鲜感"；(b) 换鞋方案已定——新鞋的八项 (B4) 已写清、跟 ≥120 mm 已确认；(c) 该次已记录——在学习日志里记 "本次用办法 (1)，原因 X，新鞋 Y"，换鞋决定在生成前锁定。**缺任一条不换。**
- **切换规则 (办法 1 → 办法 2)：** 下一张图无触发条件即自动回办法 (2)，不用另行决定；办法 (1) 不延续到下一张图，除非下一张图也独立满足三条。
- **禁止切换：** 因为一次生成失败就换鞋 (失败原因先按 A–E 分类：A 构图 / 几何冲突、B 措辞太弱、C 跨模型混淆、D 模型先验、E 一帧内物理不可能；同失败两次且措辞相同 = A 或 C，不是 B，更不是鞋的问题)；因为鞋块被挤掉就换鞋型 (应恢复鞋块，见 B4)；在同一张图的多次重试之间换鞋。
- **稳定性判定 (每张 B，五项全过才算稳)：** S-1 鞋块逐字在提示词里 (位置固定)；S-2 鞋八项全 present (B4)；S-3 鞋型与上一张同办法的图一致 (办法 2 时与 15 号一致；办法 1 时与本次锁定的鞋一致)；S-4 跟高目测不缩水、无平台混入；S-5 红底连续、不上鞋面 / 跟杆。**Pass = 5/5；Borderline = 仅 1 项轻微 (如高光多一条) 且其余全过；Fail = 任一鞋八项缺失、或 ≥2 项不过、或跟 / 鞋头 / 红底任一 fail。** 判定写进学习日志，不口头算过。
- **跨图稳定性 (组图)：** 同一组图用同一办法；办法 (2) 的组图里鞋的切口深度、跟高、红底亮度允许随光 / 姿势微变，不允许跳变。组图里任一张鞋 fail，该张重做，不换全组办法。
- Images (query: "woman legs feet black stiletto heels standing full body" 重搜，2026-12-02；用于认 "穿着状态下的鞋与服装 / 腿的搭配关系"，不是认鞋单体):
  1. STRONG — A person wearing a black skirt and black high-heeled pumps stands against a plain gray background, showcasing the footwear.
     media: https://images.freeimages.com/images/large-previews/9f6/woman-with-high-heels-1428329.jpg?fmt=webp&w=500
     page: https://www.freeimages.com/search/heels
     note: full-body, black skirt + black heels on plain grey — outfit/shoe/leg relation readable
  2. USABLE — A studio product-style photo shows a woman from the chest down wearing a tight black dress and holding up one of her high-heeled shoes. The image is cropped at ...
     media: https://images.pexels.com/photos/8625526/pexels-photo-8625526.jpeg?auto=compress&cs=tinysrgb&w=750
     page: https://favipic.com/photos-vectors/stiletto-heels
     note: chest-down, black dress, holding one heel — shoe/leg relation readable, face cropped out
  3. WEAK — A promotional triptych image for a beginner heels dance class featuring a woman in high-heeled shoes, presented with stylized lighting and sensual posing. The i...
     media: https://img.evbuc.com/https%3A%2F%2Fcdn.evbuc.com%2Fimages%2F1175803128%2F450261219100%2F1%2Foriginal.20260126-014647?crop=focalpoint&fit=crop&w=640&auto=format%2Ccompress&q=75&sharp=10&fp-x=0.489&fp-y=0.363&s=9caf1ea888824cdba80954d4d5a91ea0
     page: https://www.eventbrite.at/d/tx--dallas/90\\'s-and-00\\'s-hip-hop/?page=26
     note: promotional triptych for a heels dance class; stylised, not a single full-body shot
  4. USABLE — A person wearing a black skirt and black high heels is captured in a full-body shot against a dark background.
     media: https://images.assetsdelivery.com/thumbnails/falaterphotog/falaterphotog1202/falaterphotog120200021.jpg
     page: https://www.everypixel.com/q/skirt-and-low-heels
     note: full-body, black skirt + black heels on dark background
  5. WEAK — A grid of studio portraits presents a woman in a black bodysuit and sheer tights in a series of provocative, highly sexualized poses designed to emphasize her b...
     media: https://i.pinimg.com/originals/b6/28/17/b62817f5604c825c9d8a98d4dc9ab3b6.jpg
     page: https://www.pinterest.info/ssv_sh/
     note: Pinterest grid collage, multiple sexualised poses — not a single full-body outfit shot
- Tally: 1 STRONG, 2 USABLE, 2 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 3/5。B3-3 为舞蹈课三联宣传图 (风格化、非单张全身)，记 WEAK；B3-5 为 Pinterest 网格拼图 (多姿势拼贴、性化摆拍)，记 WEAK。B3 需补 2 张单张全身、服装与鞋同框的真人图才能算 5/5 有效支撑——列为 open gap。

## B4. 鞋块不被挤掉的检查

- **What:** 鞋块 = §0.2 的固定文字块，在提示词里单独一段、位置固定 (鞋描述段首位)，每次生成前逐字核对。挤掉 = 提示词变长 / 服装 / 姿势 / 脸描述扩张后，鞋块被模型忽略或改写：鞋变通用黑 pump、跟变粗 / 变弯、红底消失或扩散、平台出现、鱼嘴闭合。
- **挤掉的信号 (任一即报警)：** 鞋头变圆 / 变方；鱼嘴露 3 个以上趾尖或全无脚趾；跟目测 <120 mm、变粗、变弯、与腿融为一体、跟尖缺失；红底缺失、发白、只在局部、上了鞋面 / 跟杆、成大红块；出现防水台；漆皮出现房间 / 窗户倒影或爆点；内里变黑 / 消失。
- **八项检查 (每张 B 必查，顺序固定)：** 1 尖头 · 2 鱼嘴只露趾尖 · 3 跟 ≥120 mm、细、直、四面黑、跟尖约 5 mm、跟在后跟杯正下方 · 4 红底细条、底缘、从头到尾连续 · 5 无防水台 (0 mm) · 6 漆皮单条高光、跟鞋面曲线 · 7 内里浅色皮面可见 · 8 接地按姿势 (站立双跟尖着地；行走跟尖悬空或轻触、跖骨先着地)。**任一 fail 记鞋 fail；跟 / 鞋头 / 红底 fail 直接整张 fail。**
- **恢复办法 (挤掉后)：** 恢复鞋块逐字原文，不加新形容词补偿；一次只改一个提示词元素 (改了哪个、为什么、结果如何记日志)；修两次仍挤掉 = 原因 A (构图 / 几何冲突) 或 C (跨模型混淆)，改构图 / 减服装描述、不是加鞋形容词；绝不通过 "换一只更简单的鞋" 来绕过挤掉 (那是换办法，须走 B3 三条)。
- **Normal variation (不是挤掉)：** 高光随光移动；鱼嘴露 1 个趾尖为主、姿势致 2 个；红底在侧光下亮度变；侧空切口露出足弓随步态微变。以上不记 fail。
- Images (query: "black patent stiletto heel close up red sole side view", 2026-12-02；用于认鞋块八项中的跟 / 红底 / 漆皮三项):
  1. USABLE — This is a high-resolution studio product photograph of a single women's stiletto high-heeled pump, presented to emphasize its design, material sheen, and luxury...
     media: https://imgproxy.gamma.app/resize/quality:80/resizing_type:fit/width:2400/https://cdn.gamma.app/ymvm8pcedbjve2f/edited-images/WAzNyJxVTLHCrkze.png
     page: https://hidden-cost-index-volume-001-exit-observations.captivatingambitionllc.net
     note: studio stiletto product shot; use for heel/patent, branding cues ignored
  2. STRONG — This is a close-up product photograph of a black patent-leather stiletto pump designed to showcase its iconic red sole. The image is tightly cropped on the rear...
     media: https://media-assets.grailed.com/prd/listing/96332068/16bb242af4984be888dd919f3c169319?w=700
     page: -
     note: close-up on rear/side profile showing iconic red sole — heel + red sole readable
  3. USABLE — A close-up product photograph of a single black patent leather stiletto pump displayed on a reflective surface against a plain light background. The shoe is pos...
     media: https://herheelsofficial.com/cdn/shop/files/1F5A7577.jpg?v=1781170668
     page: https://herheelsofficial.com/products/paris-pumps-black
     note: side profile on reflective surface; heel + red sole readable
  4. USABLE — This is a product-style close-up photograph of a pair of black high-heeled pumps with distinctive red soles, presented against a red fabric background. The imag...
     media: https://down-br.img.susercontent.com/file/br-11134207-7r98o-m9hff3ja3ozdfb@resize_w640_nl
     page: -
     note: pair with red soles on red fabric background — red background confounds red-sole judgement
  5. STRONG — A product shot of a single black high-heeled pump against a white background, highlighting the shoe’s design and signature red outsole. The high-resolution imag...
     media: https://cdn11.bigcommerce.com/s-mqq1i1xa2c/images/stencil/640w/products/98786/5707307/879837_BLAC_2__88003.1726662369.jpg?c=1
     page: -
     note: single pump, glossy black patent, signature red outsole — heel + red sole readable
- Tally: 2 STRONG, 3 USABLE, 0 WEAK, 0 OFF-LABEL. 5/5 填满，有效支撑 5/5。Confounder: B4-4 为红布背景上的红底鞋对 (红色背景干扰红底判断)，记 USABLE；B4-1 为 Gamma 代理图的鞋 (品牌线索重)，只认跟 / 漆皮，不认品牌。

---

## Tally 总表

| 细节 | 部位 / 办法 | 查询 | 填满 (5 张) | 有效支撑 (STRONG+USABLE) | 缺口 |
|---|---|---|---|---|---|
| A1/U1 | 脸部 | face close up pores | 5/5 | 5/5 | 无 |
| A2/U2 | 手部 | hand back veins | 5/5 | 5/5 | 无 |
| A3/U3 | 脚部 | bare feet dorsum (重搜) | 5/5 | 3/5 | 补 2 张：1 张真人足背特写 STRONG + 1 张替换占位链接 |
| A4/U4 | 腿部 | bare legs full length | 5/5 | 3/5 | 补 2 张带描述的真人腿部特写 |
| A5/U5 | 躯干 / 手臂 | bare shoulders arms | 5/5 | 4/5 | 补 1 张非占位链接的躯干 / 手臂图 |
| B1 | 办法 (1) 按图搭配 | peep toe red sole product (重搜) | 5/5 | 5/5 | 全员带平台 confounder，认图时主动减掉平台 |
| B2 | 办法 (2) 固定 15 号 D'Orsay | D'Orsay pump | 5/5 | 5/5 | 仅 B2-3 明确标 D'Orsay；B2-5 105 mm 低于底线，只作款式参照 |
| B3 | 切换规则与稳定性判定 | legs feet heels full body (重搜) | 5/5 | 3/5 | 补 2 张单张全身、服装与鞋同框真人图 |
| B4 | 鞋块不被挤掉的检查 | stiletto close up red sole | 5/5 | 5/5 | 无 |
| **合计** | **5 部位 + 2 办法 + 切换 + 鞋块检查 = 9 细节** | — | **45/45 填满** | **38/45 有效支撑** | **7 张待补 (A3 2 + A4 2 + A5 1 + B3 2)** |

- 部位数：5 (脸 / 手 / 脚 / 腿 / 躯干与手臂)。
- 鞋搭配办法数：2 (按图搭配；默认固定 15 号侧空 D'Orsay)，另加切换规则与鞋块检查各 1 项，共 B 部分 4 细节。
- 每细节 5 张图填满数：9/9 细节各 5 张，共 45 张 URL；其中 STRONG+USABLE 有效支撑 38 张 (STRONG 15 + USABLE 23)，WEAK 6 张，OFF-LABEL 1 张 (AI 生成图，只作对照，不计支撑)。

## 未量出 / 未解决 (no numbers invented)

- 皮肤色差阈值：脸 vs 手 vs 脚 vs 腿 "差多少算 drift" 无数字——按 U0 目视对 A 判定，记 "tone gradient judged against A, no number" (沿用 round 3 M3.3 / G6)。
- 毛孔大小、汗毛密度、静脉可见度按肤色 / 年龄的范围：未校准，只记方向 (沿用 G1/G6)。
- 120 mm 跟时小腿缩短百分比、跟腱绷紧程度：未量出，只记方向 (沿用 G8)。
- 足背皮肤厚度约 2 mm / 足底 4–5 mm：沿用 round 3 记录，本轮未重新量出。
- D'Orsay 侧空切口深度、鱼嘴开口宽度：未量出，不编数；认图时以 "只露足弓、不露脚背" 为界。
- 逐张看 (S3) 的真人照片视觉执行：本轮为文字 + 搜索结果描述，未在浏览器里逐张放大看原图；A-vs-B 照片并排比较仍为 open work，须由能看图的 pass 执行。
- A3 / A4 / A5 / B3 的 7 张待补图：见上表缺口列，补齐后有效支撑可到 45/45。

## 判定标准 (本文件采用)

- Task A pass：U0 五条全过 + U1–U5 每部位 What / Normal / Drift / Check 四槽齐全 + 每部位 5 张图填满。有效支撑 <5/5 的部位 (A3、A4、A5) 记 "理论完成、图片支撑待补"，不虚报为全过。
- Task B pass：两种办法适用场景 / 切换规则 / 稳定性判定 (S-1–S-5) / 鞋块八项检查齐全 + 每细节 5 张图填满。默认办法为 (2)；任何一次换鞋须满足 B3 三条并记日志。
- 全文件 pass：Task A + Task B 均 pass，且鞋块逐字核对无一缺失。图片支撑待补的 7 张不影响理论 pass，但须在汇报里如实列出。
