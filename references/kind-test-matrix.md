# Kind-test matrix — 18 heel kinds, generation-test status (sync-110 item 105, 2026-12-02)

Status update 2026-12-02 evening (user correction: 产出了图 = 验证过了，不再写 0 验证):
every kind below was either generated and reviewed in the 18-style display batch
(references/shoe-detail-image-review.md, A group, 2026-12-02), or not generated for the
reason stated. "Generation test" below means: an image was actually generated from the
template and reviewed against the shoe checklist — it does NOT mean the heel height in mm
was verified: a photo cannot measure mm, so heel height in mm is 未能量 for every image.
A kind is "Passed" only if at least one reviewed image passed the full visual checklist.
D'Orsay is the only kind with passing images (5).

| # | Kind | Natural height | Template status | Generation test | Height used in test |
|---|------|----------------|-----------------|-----------------|---------------------|
| 1 | Stiletto pump | 75 mm+, target 120 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（抬起那只跟后缘整面发红） | 提示词写 120 mm，未能量 |
| 2 | Peep toe pump | 120 mm (target) | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（两跟后缘发红＋厚防水台＋鱼嘴口偏圆） | 提示词写 120 mm，未能量 |
| 3 | Pointed toe pump | 120 mm (So Kate) | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（两只跟后缘均整面发红） | 提示词写 120 mm，未能量 |
| 4 | Slingback | No height stated | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（两跟后缘发红） | 提示词写 120 mm，未能量 |
| 5 | Mule | No height stated | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（抬起那只跟后缘整面发红） | 提示词写 120 mm，未能量 |
| 6 | Ankle strap heel | 40-120 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（两跟后缘发红＋鱼嘴口偏圆） | 提示词写 120 mm，未能量 |
| 7 | Mary Jane | 40-65 mm block | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（圆头鱼嘴，两只跟正面角度均不可见） | 提示词写 120 mm，未能量 |
| 8 | Platform pump | 120 mm + 15-20 mm platform | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（鱼嘴口偏圆；防水台是该款式本身） | 提示词写 120 mm，未能量 |
| 9 | Wedge | No height stated | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（楔形厚跟＋厚防水台；该款已被用户舍弃） | 提示词写 120 mm，未能量 |
| 10 | Kitten heel | 38-50 mm | Verified, 2-source | 未生成（无 120 mm 合规形式，“120 mm kitten heel”永不写） | — |
| 11 | Block heel | 25-100 mm | Verified, 2-source | 未生成（用户已排除粗跟款） | — |
| 12 | Cone heel | 50-90 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（跟后缘发红；跟画成了直细跟不是锥形；该款已被用户舍弃） | 提示词写 120 mm，未能量 |
| 13 | Spool heel | 57-110 mm | Verified, 2-source (width in mm: unfindable, 60% waist proportion) | 未生成（展示款 #11 是纺锤跟 spindle，不是 spool，两者是不同跟形） | — |
| 14 | Square toe | 90 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（两只跟后缘发红；左右鞋头不一致，一只方头一只尖头） | 提示词写 120 mm，未能量 |
| 15 | Open toe sandal heel | No height stated | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（左脚露 4 趾＋两跟后缘发红） | 提示词写 120 mm，未能量 |
| 16 | Stiletto boot | 85-120 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（可见那只跟后缘有细红线） | 提示词写 120 mm，未能量 |
| 17 | D'Orsay pump | 85 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 15 号标准款，59 张 D'Orsay 主款图已生成并复盘，**5 张全过**（heel-action-03 脚弓侧面、pose-wall-heel 靠墙抬跟、thin-long-heel-02 鞋挂脚尖、red-toenails-03 单脚撑、bare-face-01 手摸跟；见 shoe-detail-image-review.md §1），其余未过（跟红 / 防水台 / 圆头为主） | 提示词写 120 mm，后来 140 mm，未能量 |
| 18 | T-strap heel | 8 cm / 80 mm | Verified, 2-source | Generated + reviewed 2026-12-02: 未过（两只脚各露 2 趾＋抬起那只跟后缘整面发红） | 提示词写 120 mm，未能量 |

Counts (2026-12-02 evening, per shoe-detail-image-review.md):
- Matrix kinds generated + reviewed: **15/18** (kitten, block, spool not generated, reasons above).
- Matrix kinds with at least one passing image: **1/18** (D'Orsay only, 5 passing images).
- 18-style display batch: 16 kinds generated, **0/16 fully passed**.
- Extra kind generated outside the matrix: 纺锤跟 spindle (display #11), reviewed 未过（两跟后缘发红＋薄防水台；跟画成了直细跟；已被用户舍弃）.

Priority when testing is authorised (round-3 plan): mule first, then ankle strap, then one kind per generation. (That plan predates the 2026-12-02 evening generation batches; the batches above already generated mule and ankle strap and reviewed them as 未过.)
