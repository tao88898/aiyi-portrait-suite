# 姿势库：ai-pose-gallery-zh 选出的高跟鞋姿势

**死规则（2026-12-03 用户定，写死）：以后作图姿势一律按这个姿势仓库来，不用仓库外的姿势。动作也要和知识库一模一样，作图动作必须和仓库里的原姿势完全一致，不改、不发挥、不混搭，姿势不对就重做。动作不一样就打回：动作和知识库原姿势不一致的图直接打回，不交付、重做。**

来源：https://github.com/anhao/ai-pose-gallery-zh（中文版 AI 姿势参考图库）
学习日期：2026-12-03。本地克隆进行中（~/workspace/pose-gallery-zh，约 1.1GB，含 12,022 张图）；
姿势数据已直接从 data/pose-zh.json 拉取核实（1,439 条，5 视角/姿势：正面 front / 俯视 high / 仰视 low / 侧面 side / 斜侧 diag）。

## 库的结构（已核实）

- 4 大体系：全身单人・标准系 365（前缀 full_single_）/ 全身单人・性感系 399（full_sexy_）/
上半身单人 400 / 双人缠绵 275。单人姿势共 233 个（每个 5 视角 = 1,165 条记录）。
- 26 个分类；单人高跟鞋可用分类：站姿、坐姿、跪立、蹲姿、前倾、后仰・挺背、扭身、趴卧。
- 双人缠绵 275 条一律不用（爱意作品集是单人）。
- 上半身单人 400 条不用（看不到脚和高跟鞋）。
- 服装库 data/costume-zh.json 1,407 套（春季 215 / 夏季 254 / 秋季 244 / 冬季 253 / 内衣睡衣 199 /
性感 140 / 泳装 54 / 礼服 48），只参考夏季小裙子类；不学内衣睡衣类。
- skills/ 有 9 个技能包：pose-reference-all / -standard / -sexy / -upper / -couple、
costume-reference / -anime / -sexy、portrait-reference。只用 pose-reference-standard 与
pose-reference-sexy 的思路（姿势名 + 视角），不用 ComfyUI（我们不用 ComfyUI，
价值在姿势数据本身，不在插件和工作台）。
- 在线演示 https://ai-pose-gallery.anhao.app/ ，只看不部署。

## 选用原则（爱意 + 高跟鞋）

1. 脚/高跟鞋必须在画面里占主体，脸同时清楚可见（F14 半身脸 ≥30% 画高）。
2. 鞋跟朝向镜头或侧面，140mm 超细直黑跟、红底要能看见。
3. 衣服正常（小裙子、露腿露胳膊），姿势稍微妖娆；不选 M 字开腿、劈叉、桥式、
团身仰翻等脚被身体挡住或脸看不清的姿势。
4. 每个姿势固定一个最佳视角，不要 5 个视角全试。

## 选出的 10 个姿势

### 1. 手抚脚踝 — full_single_P010（标准系・坐姿）
- 样子：坐着，一手抚摸自己脚踝，高跟鞋在画面最前面。
- 视角：正面 / 侧面。低机位。
- 为什么适合：用户最喜欢的两种姿势之一（手摸高跟鞋）；脚踝-鞋跟-红底一条线全露。
- 提示词句：sitting and touching her own ankle with one hand, her stiletto heel in the foreground

### 2. 握脚踝・单膝立起 — full_single_P014（标准系・坐姿）
- 样子：坐着，一膝立起，一手握住立起那只脚的脚踝，脚尖朝镜头。
- 视角：正面。
- 为什么适合：脚尖对镜头 + 手握脚踝，鞋面蕾丝、鱼嘴、白指甲、细跟同时入镜。
- 提示词句：sitting with one knee raised, holding the ankle of the raised foot, toes pointing toward the camera

### 3. S形站姿・胯部侧顶 — full_sexy_P001（性感系・站姿）
- 样子：站立 S 形曲线，胯部向一侧顶出，重心在一腿，另一腿微屈、脚尖点地。
- 视角：仰视 low（低机位，从脚往上拍）。
- 为什么适合：低机位把腿和细跟拉长；站姿全身，脸和鞋都在。
- 提示词句：standing in an S-curve pose, hip pushed to one side, one leg slightly bent with toes touching the floor, low camera angle

### 4. 顶胯回眸 — full_sexy_P003（性感系・站姿）
- 样子：站立顶胯，身体侧向、回头看镜头。
- 视角：侧面 side。
- 为什么适合：侧面是细跟最清楚的角度（跟 140mm、4mm、直、黑、跟尖小全看得见）。
- 提示词句：standing with hip pushed out, body turned sideways, looking back over her shoulder at the camera, exact side profile

### 5. 坐姿・单腿高抬・手握脚踝 — full_sexy_P021（性感系・坐姿）
- 样子：坐着，一条腿高抬起来，一手握脚踝，鞋底和细跟正对镜头。
- 视角：正面 front。
- 为什么适合：鞋底红底 + 细跟 + 鱼嘴三者同时正对镜头，冲击最强。
- 提示词句：sitting with one leg raised high, holding the ankle with one hand, the sole and stiletto heel facing the camera

### 6. 单手支撑・双腿斜向前伸 — full_single_P002（标准系・坐姿）
- 样子：坐着，单手在身后支撑，双腿并拢斜向前伸，脚尖绷直。
- 视角：斜侧 diag / 正面。
- 为什么适合：两只鞋并排入镜，方便对比两只鞋的跟和红底；腿线长。
- 提示词句：sitting leaning back on one hand, both legs stretched out diagonally forward, toes pointed

### 7. 站立・踮脚双臂V字 — full_single_P030（标准系・站姿）
- 样子：站立踮起脚尖，双臂上举成 V 字，全身拉长。
- 视角：正面 front。
- 为什么适合：踮脚时脚背拱起、细跟完全离地悬空，跟的细直黑最明显；全身照脸也清楚。
- 提示词句：standing on tiptoe, both arms raised in a V shape, heels lifted off the floor

### 8. 俯卧托腮・双腿上抬 — full_sexy_P047（性感系・趴卧）
- 样子：俯卧，单手托腮，双腿向后上抬，小腿交叉，脚底朝镜头。
- 视角：正面 front / 斜侧。
- 为什么适合：脚底红底 + 两只细跟朝镜头；脸托腮正对镜头，F14 好验。
- 提示词句：lying on her stomach, chin resting on one hand, both legs raised behind her, soles and heels toward the camera

### 9. 伸腿・侧肘支撑坐 — full_sexy_P023（性感系・坐姿）
- 样子：坐着，一腿伸直向前，另一腿弯曲，侧肘撑地，身体微侧。
- 视角：侧面 side。
- 为什么适合：伸直那条腿的侧面跟线最完整；坐姿不挡脸。
- 提示词句：sitting with one leg stretched straight forward and the other bent, leaning on one elbow, side view

### 10. 蹲姿・踮脚双手触地 — full_single_P065（标准系・蹲姿）
- 样子：蹲姿，踮起脚尖，双手轻触地面，膝盖分开，脚跟抬起。
- 视角：正面 front / 斜侧。
- 为什么适合：踮脚蹲姿让细跟和脚背拱线同时突出；是标准系里少数脚不被挡的蹲姿。
- 提示词句：crouching on tiptoe, both hands lightly touching the floor, heels raised

## 不用的姿势（记一笔，免得以后重复试）

- 全身性感系 P018–P020、P022、P029（M 字 / 大幅 V 字开腿）：脚被腿挡、脸易出画，不符合“脚在前、脸清楚”。
- 特殊系 P066–P080（桥式、劈叉、肩倒立、团身仰翻）：脚和脸不能同时清楚。
- 跪立・四肢着地 P031–P045：鞋跟多半贴地或被挡，红底看不见。
- 上半身单人全部、双人缠绵全部：无脚 / 非单人。

## 通用鞋块（每次生图照抄，姿势句插在动作描述里）

black lace side-open D'Orsay stiletto, pointed toe, small peep toe opening showing only the
tips of one or two toes with white toenail polish, lace semi-sheer on the vamp with skin
faintly visible through the lace, no platform, extremely thin needle heel 140 mm, about
4 mm thick, perfectly straight, jet black, tiny black heel tip directly under the heel cup,
vivid red sole as a thin red stripe along the bottom edge only.
