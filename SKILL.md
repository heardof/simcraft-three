---
name: my-3d-video
description: 通用「视觉动画」生成器（Three.js 真 3D + 动态图形）。覆盖科普/教学动画、数据可视化动画、品牌 MG 动效宣传片、仿真/流程演示动画；支持口播、无口播（音乐节拍驱动）、无缝循环（simcraft code-loop）三种模式；已整合 simcraft 技能包（vendor/simcraft，MIT）：循环渲染/接缝质检/冻结闪烁检测/爆款拆解/录音清理。渲染管线：Three.js/WebGL → Puppeteer 无头逐帧 seek 截帧 → ffmpeg h264+aac。内置 8 部门 22 位专家制作团队（制片人/总导演/视效项目经理/故事总监/领域专家/编剧/艺术总监/角色与场景设计/分镜/动画总监/信息设计/Three.js引擎专家/技术动画TD/素材总监/3D模型搜寻/**3D建模专家**/PBR材质搜寻/音频总监/剪辑/字幕/渲染交付/总检验）；画面设计与写代码之间由视效项目经理（visual-pm）单通道沟通：设计→工程交接单 handoff-spec.json，实现→设计差异台账 design-code-diff.json。每位专家有提示词+任务+验收标准，由 16-team-dispatch.py 生成任务书、独立子代理派发，无一空座；总导演一票否决创意、总检验一票否决放行；用户只在 5 个节点拍板。触发：喊「my-3d-video」或说「做个视觉动画/3D动画/科普动画/数据动画/MG动效/流程演示动画」。
version: 4.2.0
license: MIT
---

# my-3d-video · 视觉动画制作团队（Three.js 真 3D + MG）

把任意主题变成一支**真 3D 场景 + 动态图形 + 专业声音 + 音画严格同步**的视觉动画。
不限科普教学：数据可视化动画、品牌 MG 动效、仿真/流程演示同样适用。
**渲染管线：Three.js（WebGL）→ Puppeteer 无头 Chromium 逐帧 seek 截帧 → ffmpeg h264+aac。**
**21 人精简团队（原 28 人合并 8 个重叠岗位），新增视效项目经理打通「画面设计 ↔ 写代码」。**

## 〇、两种工作模式

| 模式 | 时间轴驱动 | 适用 |
|---|---|---|
| **口播模式**（默认） | edge-tts 逐句配音 → ffprobe 实测 → plan.json | 科普/教学/讲解片 |
| **无口播模式** | 音频总监出 beat-map.json 节拍表 → plan.json（lines 为节拍行，display 为画面提示） | MG 动效/品牌片/数据动画/仿真演示 |
| **循环模式**（simcraft） | 页面契约 window.LOOP/render(ms)，render-loop.mjs 抖动抗锯齿+运动模糊 | 生成艺术/无缝循环背景/shader 视觉 |

无口播模式跳过 04-voice 的 TTS，05-plan 用节拍表重建时间轴；BGM 在 07-export 混入。
仿真数据接入：外部仿真/事件流先转成 `src/sim-events.json`（{t, scene, event, value}），
由信息设计专家映射为节拍行与图表元素，再走同一管线（详见 references/HANDOFF-PROTOCOL.md 附录）。

## 一、团队（单一事实源：`config/production-team.json`，21 人）

| 部门 | 专家（id） | 核心职责 | 步骤 |
|---|---|---|---|
| **制片部** | 制片人 `producer` | 需求单 + 兼制作统筹（任务图/依赖/并行分组由脚本生成，人确认） | 0,1,8 |
| | 总导演 `director` | 创意愿景；每步审「好不好」；一票否决；第8步亲自以受众视角试片 | 0-3,5,7,8 |
| | **视效项目经理 `visual-pm`** | **设计↔代码唯一沟通接口**：交接单/差异台账/冲突仲裁 | 3,5,7 |
| **创意部** | 故事总监 `story-supervisor` | 故事骨架 + 兼受众设计（词汇/句长/理解点或情绪记忆点） | 2 |
| | 领域专家 `domain-expert` | 知识点与证据台账，禁编造（纯视觉片可标记 inactive） | 2 |
| | 编剧 `screenwriter` | 画面文字确认后写口播，逐句对齐画面元素 | 6 |
| **美术部** | 艺术总监 `art-director` | 风格圣经 + 兼视觉开发对标（taste-recipe 量化指标） | 3,5 |
| | 角色与场景设计师 `character-designer` | 角色规格 + 每场背景/道具（原两岗合一） | 3 |
| | 分镜师 `storyboard-artist` | 逐镜头：景别/构图/唯一焦点/画面文字/转场 | 3 |
| | 素材总监 `asset-supervisor` | 统筹素材：2D 亲自找；汇总 3D素材部成果复核版权 | 4 |
| **3D素材部** | **3D 建模专家 `modeler`** | **搜不到或不够用才建**：地标按真实结构建（广州塔=扭转双曲面格构+细腰+裙楼接地）、人物必须有脸有骨有动画；出 geometry-spec + 面数/LOD 预算 | 3,5 |
| | 3D 模型搜寻 `model-scout` | 跨站搜现成 GLB/GLTF，禁止重复造轮子 | 4 |
| | PBR 材质搜寻 `texture-scout` | CC0 PBR 三件套 + HDRI | 4 |
| **动画部** | 动画总监 `animation-director` | 过程演示步骤表/缓动/焦点 + 兼运镜布局（camera-plan） | 3,5 |
| | 信息设计 `info-designer` | 图表选型/逐步揭示/标注来源；仿真事件→视觉映射 | 3,5 |
| | Three.js 引擎专家 `three-engineer` | 引擎规格（GLTF/PBR/性能预算/确定性 seek）+ 评审 TD 代码 | 3,5 |
| | 技术动画 TD `technical-director` | 落地 scenes.mjs/main.mjs 并过全部机器闸门 | 5 |
| **音频部** | 音频总监 `voice-director` | 配音选角/情绪 + BGM/SFX/混音；无口播模式出节拍表 | 6,7 |
| **后期部** | 剪辑师 `editor` | 时间轴重建/节奏/转场 + 兼完成片抽帧审片 | 7 |
| | 字幕师 `subtitle-specialist` | 逐字对应/≤22字行/0倒挂（无口播模式可 inactive） | 7 |
| **质检部** | 渲染交付 `render-engineer` | node render.mjs 导出 + ffmpeg 验证 + 交付清单 | 8 |
| | 总检验 `chief-inspector` | 每步闸门 + 语义抽查，签字/否决 | 0-8 |

**本轮合并掉的 8 个岗位**（职责并入上表对应专家，不是删功能）：
制作统筹→制片人；视觉开发→艺术总监；受众顾问→故事总监；场景道具→角色与场景设计师；
运镜布局→动画总监；声音设计→音频总监；完成片→剪辑师；适龄审片员→总导演。

完整提示词与任务见 `references/TEAM-ROSTER.md`（由 `16-team-dispatch.py roster` 生成）。
建模与人物接入的硬规则见 `references/MODELING.md`（先搜后建、朝向 +Z、脚底 bbox 落地、单位归一化、fog 远平面、接地裙楼）。

## 二、★ 视效项目经理协议（设计 ↔ 代码的单通道沟通）

**痛点**：设计师说「塔要更通透」，TD 听不懂；TD 说「面数超预算」，设计师听不懂。
**解法**：所有跨域沟通必须经 `visual-pm` 翻译并落盘，禁止口头传话、禁止越界直改。

1. **第3步末 · 交接单** `src/handoff-spec.json`：visual-pm 把 style-bible/storyboard/animation-spec/camera-plan
   翻译成逐元素工程参数：Mesh 名/几何/坐标/尺寸/色值 HEX/材质参数/缓动/时长/焦点句 index，
   每项附一句「设计意图」人话备注。**TD 只认交接单，不认口头描述。**
2. **第5步 · 差异台账** `src/design-code-diff.json`：visual-pm 对照交接单与实际 scenes.mjs，
   逐项标 一致/偏差/缺失；偏差给两个选项（改代码回归设计 / 改设计接受实现）并仲裁；
   创意级冲突升级 director，合规级问题升级 chief-inspector。
3. **双向翻译纪律**：设计师的修改意见 → visual-pm 转成工程参数 → TD；
   TD 的实现困难 → visual-pm 转成设计影响（哪个元素/什么观感损失）→ 设计师。
4. **分权**：visual-pm 不做创意判断（导演的权）、不签闸门（CI 的权），只翻译、对齐、仲裁。
5. 详细格式与仿真数据接入见 `references/HANDOFF-PROTOCOL.md`。

## 三、专家调度协议（强制）

1. **主线程只扮演制片人**：调度、汇总、向用户汇报；不替专家做专业判断，禁止一人分饰多角。
2. **每位专家用独立子代理执行**，任务书由脚本生成：
   ```bash
   python scripts/16-team-dispatch.py step 3            # 第3步任务书 + 并行分组
   python scripts/16-team-dispatch.py brief visual-pm   # 单个专家完整任务书
   mkdir -p src/team-briefs && python scripts/16-team-dispatch.py brief <id> --max-chars 2500 > src/team-briefs/<id>.md
   ```
   子代理 prompt 只需：你是 my-3d-video 团队专家，工作目录 `<项目目录>`，先读 `src/team-briefs/<id>.md`，
   按任务逐项完成、按格式写文件、写 `src/team-reports/<id>.json` 报告，返回 ≤200 字摘要。
3. **按并行分组派发**；`director` 与 `chief-inspector` 固定最后一组。
4. **无一空座**：某步任一 active 专家缺报告 → CI 不得签字。
5. **分权**：导演管「好不好」，CI 管「过不过」，不得同一子代理兼任。
6. **实事求是**：输入缺失/素材找不到 → 报告写 BLOCKED，禁止编造。

## 四、铁律：分镜写了 ≠ 代码实现了

- **G-ASSET-USE**：素材引用率 100%（`12-asset-usage-audit.py`，含 .glb/.gltf/.hdr）
- **G-ELEM-LAND**：每场元素落地率 ≥80%（`11-landing-audit.py`，解析 scenes.mjs）
- **G-TRANS**：场景边界淡入淡出（main.mjs applyFade）、camera 运镜被消费，禁止裸切
- **G-ALIGN**：导出前 landing-report 全绿 + audit-truth 通过（`13-audit-truth.py`）
- **G-CLOCK**：步骤由当前口播句/节拍 `ctx.step` 驱动，禁止 `Math.floor(ctx.lp*N)`；
  禁止 Date.now()/performance.now()/requestAnimationFrame——一切由 seek(frame) 确定性驱动（`14-clock-audit.py`）
- **G-HANDOFF**（新）：第5步签字前 design-code-diff.json 必须无未仲裁偏差（visual-pm 负责，CI 复核）

## 五、讲解焦点铁律（讲到哪高亮哪）

- `FOCUS_MAP[全局句/节拍index] = Mesh.name`，确定、可 seek
- 焦点：scale ×1.08 + emissive 提亮；非焦点：opacity ×0.42、动画冻结
- main.mjs 每帧先复位材质/缩放基线，再 update，再施加焦点与转场（防逐帧累加）
- 详见 `references/FOCUS-DIRECTING.md`

## 六、画面优先规则（顺序不可颠倒）

1. 先出 3D 画面静态稿（单帧验证 `node render.mjs --start=N --end=N+1`）
2. 提取所有画面文字 → `screen-text.json`
3. **停下给用户过目**（数据/文案）
4. 按意见改画面
5. 然后才写口播（或节拍表）、配音、字幕
6. 绑定时间轴（plan.json）

## 七、第 0 步：项目隔离

`python scripts/00-init.py <主题名> [--audience <受众>] [--duration <秒>] [--title <片名>]`
- 建 `videos/<时间戳-主题名>/`，物化 index.html / render.mjs / src/main.mjs / src/scenes.mjs / package.json
- 首次 `npm install`（three + puppeteer）；每视频独立目录零共享

## 八、0-8 步工作流

| 步骤 | 到岗专家（并行组顺序） | 产出 | 用户拍板 |
|---|---|---|---|
| **0 需求** | producer（含统筹）→ director → CI | production-brief / pipeline-plan / creative-vision | — |
| **1 定主题** | producer → director → CI | 需求单定稿（含模式选择：口播/无口播） | **① 主题** |
| **2 内容** | story-supervisor（含受众）→ domain-expert → director → CI | story-spine / outline / evidence-ledger / learning-design | **② 内容大纲** |
| **3 分镜与视觉** | art-director（含对标）→ character-designer（含场景）→ storyboard-artist → (animation-director（含运镜）∥ info-designer ∥ three-engineer) → **visual-pm 交接单** → director → CI | style-bible / taste-recipe / characters / environments / storyboard / animation-spec / camera-plan / engine-spec / **handoff-spec** | — |
| **4 素材** | (model-scout ∥ texture-scout) → asset-supervisor → CI | model-review / texture-review / credits / asset-review + public/ | — |
| **5 画面与文字** | three-engineer 评审 → technical-director 实现 → **visual-pm 差异仲裁** → (art-director ∥ animation-director ∥ info-designer) 审 → director → CI | main.mjs / scenes.mjs / **design-code-diff** / landing-report / screen-text | **③ 关键帧 ④ 画面文字** |
| **6 声音** | screenwriter（口播模式）→ voice-director（含声音设计/节拍表）→ director → CI | voice-lines / casting / narration-full.mp3 或 beat-map / sound-plan | — |
| **7 剪辑字幕** | (editor（含完成片）∥ subtitle-specialist ∥ voice-director 混音) → visual-pm 复核 → director → CI | plan / edit-decision-list / subtitles / finish-report | — |
| **8 导出交付** | render-engineer → director 试片 → producer → CI | out/final.mp4 / render-report / audience-test / inspection-log | **⑤ 成片** |

返工：单步≤3 轮、全局≤9 轮，超限升级用户。

## 九、素材铁律

- **现成 3D 资产优先**（model-scout）：城市/建筑/车辆/角色先跨站搜 GLB/GLTF（Poly Pizza/Kenney/Quaternius/Sketchfab CC/Fab 免费区/Smithsonian/NASA），禁止一上来程序化生成；兜底须书面注明搜过哪些站。
- **真实材质**（texture-scout）：ambientCG/Poly Haven CC0 PBR 三件套（1k–2k）+ HDRI。
- 许可红线：CC0 直接用；CC-BY 署名进 credits.json；NC/ND 拒收。
- 每场 ≥3 类视觉元素；数据场景必须配图表。

## 九c、3D 建模与人物铁律（v4.2.0）

新增 `modeler`（3D建模专家）。顺序是**先搜后建**：先由 `model-scout` 找现成 CC0 rigged 资产，
搜不到或明显不达标才建，且禁止胶囊+球当人——人物必须有脸、有衣着、有骨骼动画。

现成人物首选 `https://gobkit.com/api/free`（CC0，445 个，贴图含完整五官，2.2k–4.4k 面）。
人群场景选**纯市民**（学生/店员/外卖/上班族），避开职业道具型（喇叭/牌子/伞）。

五个必做的数值修正（漏一个画面就废）：

1. 单位归一化 `unitScale = 1.72 / bbox高`（gobkit 模型只有 0.13，不换算就是彩色小点）
2. 脚底落地 `position.y -= bbox.min.y`（原点在身体中心，否则人一半埋进地里像躺着）
3. 朝向默认朝 **+Z**，**不要**再加 `Math.PI`（加了就全员背对镜头，用户会直接说「没有脸」）
4. 动画选段：同库 Idle 姿态不一（有卧姿），人群用 `Walk` + `Special`（均站立）
5. 确定性：`mixer.setTime(t + offset)`，禁 `Date.now` / `requestAnimationFrame`

场景级连带坑：雾 `far` 必须大于最远主体距离（否则地标被吞成灰影）；人群要加
`InstancedMesh` 接触阴影；地标底部必须有裙楼接地，腰宽:总高 ≈ 1:20～1:24。

全量规则与验收清单见 `references/MODELING.md`。

## 九b、simcraft 整合（v4.1.0）

完整 vendored 技能包在 `vendor/simcraft/`（24 技能，MIT），同时安装为独立技能 `simcraft`。
- **循环渲染**：`node scripts/render-loop.mjs <page.html> out/loop.mp4 [--preview] [--gif]`（puppeteer 移植版，接缝帧自动落盘）
- **G-LOOP**（循环模式）：`python3 scripts/17-loop-check.py out/loop.mp4` 接缝/冻结/闪烁三检
- **G-MOTION**（所有成片）：`python3 scripts/18-motion-audit.py out/final.mp4` >0.5s 冻结判死 + 闪烁热力图
- art-director 用 reverse-engineer-video 拆解对标片；voice-director 用 clean-audio 清理真人录音
- 详见 `references/SIMCRAFT.md`

## 十、总检验（一票否决）

`scripts/15-chief-inspector.py all|check <n>|sign <n> PASS "备注"`
- 每步 6+ 项检查（机器 + 语义抽查≥3 样本）；先核对 team-reports 齐备
- 机器闸门 FAIL → 必须 VETO；G-HANDOFF 复核差异台账；第8步 G-MOTION 必过、循环模式加 G-LOOP
- 签字链 SHA256；字幕带清洁（带内无其他文字，间距≥40px）

## 十一、一键编排

- `scripts/run.py all|check|team`；`16-team-dispatch.py list|step|brief|board|verify|roster`
- `09-review-log.py` 导演日志；`10-package.py` 打包/回滚
- 导出 `python scripts/07-export.py`（内部 node render.mjs，SwiftShader 软渲染无需显卡）

## 依赖

- Node 20+：项目内 npm install（three ^0.170、puppeteer ^23）
- Python 3.9+：edge-tts imageio-ffmpeg pymupdf pillow；系统 ffmpeg
- 无需 API key；专家执行依赖编排层可派发子代理

完整引导 `references/GUIDE.md`；设计↔代码协议 `references/HANDOFF-PROTOCOL.md`；名册 `references/TEAM-ROSTER.md`。