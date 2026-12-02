# Realistic Stiletto Heels Learning · 真实细高跟学习库

> 一句话：这是一个给 AI 读的学习库 —— 读完这一套，AI 就能立刻达到 2026-12-02 这一版的学习水平，直接按同一套标准做图、核图、改图。
>
> One line: a learning library for AI — read it once, and an AI can immediately work at the 2026-12-02 learning level, generating, checking and fixing images to the same standard.

---

## ⚠️ Hard Rule · 硬线

> **鞋跟 ≥ 120 mm，永远不低于 12 cm，按 EU 37/38 码量。**
>
> **Heel ≥ 120 mm, never below 12 cm, measured at size EU 37/38.**
>
> 低于 12 cm 的款不作参考、不作主款。所有模板、所有验收清单都以这条为准。

目标鞋：黑色亮面漆皮、尖头、鱼嘴露趾（每只脚只露 2 个脚趾尖）、针一样细的直跟、鞋底鲜红（Pantone 18-1663 TPX）、无防水台（0 mm）。

---

## What This Repo Is · 这是干什么的

这不是成品图库，也不是给人看的说明书。它是 2026-12-02 一整天学习的全过程记录：

- **50 轮学习**（Rounds 1–50）：真鞋解剖、型号、材质、脚与步态、颜色与光、拍照与视频
- **100 个网站调研**：品牌官网、百货、二手、论坛、社交、视频、中文购物、参考资料
- **110 条不足同步**：逐条学完、逐条并进模板，冲突保留、不藏着
- **5 轮静默更新**：制鞋理论、皮料、足病生物力学、颜色与光、拍照与视频、产品线理论
- **失败与纠正全过程**：每一次做坏了的图、为什么坏、怎么改、改完灵不灵，都记在里面

别的 AI 接入后，不用再走一遍 50 轮、不用再自己乱试 —— 按下面的入口读一遍，就能立刻上手，达到这一版的标准。

---

## Quick Start for AI · AI 快速上手

按这个顺序读，不要跳：

| 步骤 | 先读什么 | 读它干什么 |
| --- | --- | --- |
| 1 | [`AI-ENTRY.md`](AI-ENTRY.md) | 10 行入口：阅读顺序、主提示词、验收清单、失败库 |
| 2 | [`SKILL.md`](SKILL.md) | 技能规则：硬线、先学真鞋、怎么写提示词、怎么核图、怎么迭代 |
| 3 | [`MASTER-PROMPT.txt`](MASTER-PROMPT.txt) | 最终主提示词，直接复制就用，不要用缩写版做终图 |
| 4 | [`FAILURES.md`](FAILURES.md) | 失败库 A–E：做图之前先看，别重犯已经记过的错 |
| 5 | [`references/heel-anatomy.md`](references/heel-anatomy.md) | 鞋的解剖：鞋头、鞋面、跟、鞋底、脚、材质、机位 |
| 6 | [`references/learning-log.md`](references/learning-log.md) | 完整学习日志：全过程，包括失败和纠正 |
| 7 | [`references/learning-queue.md`](references/learning-queue.md) | 未决缺口 Q1–Q30：没关的缺口在这里，别无据重猎 |

**工作铁律（Working Rules）**

- 一次只改一个提示词要素；改对两次进模板，改错两次淘汰。
- 生成前先查失败库，生成后先自己读图核对，全项通过才给用户看。
- 单一来源的结论要标出来，不能升成定论；测不出来的数不能编，只能写比例或“未测”。
- 每天学习是补充，每学一轮就同步一轮（见 [Sync · 同步](#sync--同步)）。

---

## File Map · 文件地图

共 80 个文件：原来 69 个技能文件 + 7 个 AI 可读文件 + README.md、LICENSE、CONTRIBUTING.md、.gitignore。

| 文件 | 用途 |
| --- | --- |
| `README.md` | 本页：仓库门面、入口、数字、失败标签、版本 |
| `AI-ENTRY.md` | AI 阅读顺序，10 行 |
| `SKILL.md` | 技能规则 |
| `MASTER-PROMPT.txt` | 最终主提示词，可直接复制 |
| `NUMBERS.md` | 数字与规则结构表 |
| `FAILURES.md` | 失败库，标签 A–E |
| `VERSION.md` | 当前版本、快照范围、怎么判断是不是最新 |
| `SYNC.md` | 每轮 / 每天学习的同步步骤 |
| `INDEX.md` | 全部文件索引表 |
| `skill.yaml` | 技能元数据 |
| `references/heel-anatomy.md` | 鞋解剖、18 种鞋型、脚与足弓、材质、机位 |
| `references/prompt-templates.md` | 主提示词、基础描述、种类模板、机位、验收清单 |
| `references/learning-log.md` | 完整学习日志 |
| `references/learning-queue.md` | 未决缺口 Q1–Q30、七阶段循环 |
| `references/kind-test-matrix.md` | 18 种鞋型测试状态（本版：0/18 已验证） |
| `references/100-learning-sites.md` | 100 个学习网址清单，10 组 × 10 |
| `references/iteration-plan.md` | 迭代计划 |
| `references/round-batch-A.md` – `round-batch-F.md` | 50 轮学习，Rounds 3–50 |
| `references/site-batch-01-brands-a.md` – `site-batch-10-reference.md` | 100 站调研，10 组 |
| `references/sync-110-batch-01.md` – `sync-110-batch-11.md` | 110 条同步，Items 1–110 |
| `references/silent5-batch-01.md` – `silent5-batch-05.md` | 5 轮静默更新 |

完整索引见 [`INDEX.md`](INDEX.md)。

---

## Key Numbers · 关键数字

完整结构表见 [`NUMBERS.md`](NUMBERS.md)。这里只列最常用的几条：

| 项目 | 数值 |
| --- | --- |
| 鞋跟（目标鞋） | ≥ 120 mm，EU 37/38，永不低于 12 cm |
| 防水台（目标鞋） | 0 mm |
| 防水台（Very Privé 120） | 15–20 mm，按版本不同，无单一确切值 |
| 有效落差 | 跟高 − 防水台高 |
| 跟轴直径 | 约 5 mm（单来源谱系） |
| 跟尖 | 独立小黑橡胶帽，约 5 mm 宽，落地直径 < 1 cm |
| 尖头延长 | 超出脚趾 15–20 mm |
| 鞋楦宽（So Kate） | 约 78 mm |
| 鱼嘴 | 每只脚露 2 个脚趾尖；开口宽（mm）未测，不可编造 |
| 红底 | Pantone 18-1663 TPX，亮面意大利红漆，3 层；侧面只见一条细红线 |
| 后脚转角 | 向镜头转 30–45°（项目测试值） |
| 步幅（120 mm vs 低跟） | 短约 13 cm；“短约 25%”已证伪，不用 |
| 前掌承重（120 mm） | 约 90% 前掌 / 10% 跟（外推，非实测） |

**没测出来的，不要编：**鱼嘴开口宽、红线厚度、鞋面深度（mm）均为未测；纺锤跟宽度（mm）已确认找不到，按腰约 60% 顶/底宽的比例 + 照片比例法。

---

## Failures · 失败标签

完整原因与改法见 [`FAILURES.md`](FAILURES.md)。标签 A–E 仅用于本失败库，不要和 `SKILL.md` 里的根因分类 A–E 混淆。

| 标签 | 失败 | 一句话改法 | 状态 |
| --- | --- | --- | --- |
| **A** | 脸被裁出画面 | 全身英雄照和鞋特写拆成两张，别在一张里既要特写又要全脸 | 理论，未在新图验证 |
| **B** | 后脚鱼嘴只露 1 个脚趾尖 | 后脚向镜头转 30–45°，改角度不是把开口写大 | 理论，未在新图验证 |
| **C** | 前跟后缘发红 | 跟四面全黑，红只在鞋底；写死“不要把跟后缘涂红”，并点名排除 Lady Z | 理论，未在新图验证 |
| **D** | 鱼嘴变窄缝 | 一次只改一个要素；尖头收窄时别同时收鱼嘴 | 前脚已修，后脚仍是 B |
| **E** | 防水台变薄失形 | 有防水台的款要写回“前厚后薄、通长触地”；目标鞋无防水台，加防水台是失败 | 已记录 |

---

## Version · 版本

- **当前版本：** 2026-12-02 快照
- **范围：** 50 轮学习 + 100 站调研 + 110 条同步 + 5 轮静默更新 + 品鉴图反馈 + 全世界 203 站 + 第二轮脸/皮肤细节 + 第三轮衡量方法
- **文件数：** 80（含本 README、LICENSE、CONTRIBUTING.md、.gitignore）
- **怎么判断是不是最新：** 看 [`VERSION.md`](VERSION.md) 的日期和版本行，和仓库最新提交对照；有更新的 `VERSION.md` 就以那个为准。

**本版仍未验证的：** 18 种鞋型模板 0/18 拿图验证过；失败 A、B、C 的改法还是理论；部分价格仍有冲突（见 `NUMBERS.md`，冲突保留、不隐藏）。

---

## Sync · 同步

- 每学一轮，同步一轮；每天自主学习完，当天同步一轮。
- 同步时：学习日志记一笔 → 解剖和提示词只进已验证两处以上的内容 → 数字变了就同步 `NUMBERS.md` → 提示词变了就同步 `MASTER-PROMPT.txt` → 新失败进 `FAILURES.md` → 文件增减就更新 `INDEX.md` 和 `VERSION.md`。
- 同步整套文件夹原样推送，不拆、不重写、不挑干净版 —— 乱七八糟的过程也是记录的一部分。
- 详细步骤见 [`SYNC.md`](SYNC.md)。

---

## Scope · 范围

- 只含高跟鞋学习内容。本仓库不含任何图片、不含用户原图、不含节点部署内容。
- 7 张鞋跟参照图只在文字里描述，不上传原图。
