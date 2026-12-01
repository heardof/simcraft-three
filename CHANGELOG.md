# Changelog

## v5.0.0 (2026-12-01)

### 专家团 22 → 32 人，11 部门：补齐十个关键缺口
v4 把「运镜」并进动画总监、「场景道具」并进角色设计师，导致置景无人逐元素负责、运镜只写四个字；
灯光/材质/特效/转场/绑定/性能/管线/合成八个专业岗位从来没有过人——这正是画面「假、塑料、不会动、渲染慢」的根因。

新增岗位（各配施工规范与机器闸门）：
- **set-dresser 场景置景总监**：八层 L0–L7 分解，每元素 12 字段，禁止「等/其他/若干」占位
- **lighting-artist 灯光指导**：三点光 + HDRI IBL + 阴影参数 + 实用光源 + 曝光与雾
- **material-artist 材质着色专家**：PBR 通道与色彩空间、清漆/绒感/透射/虹彩、做旧两档
- **fx-artist 特效与仿真专家**：粒子/体积/流体/布料/软体，全部确定性纯函数
- **cinematographer 摄影指导**（从动画总监拆出）：推进三段式 + 关键帧表 + 缓动库 + 景深 + 轴线
- **transition-designer 转场设计师**：12 类转场库，每条含动机/时长/handles/实现参数
- **rigger-animator 绑定与角色动画专家**：骨骼体检四项、接地、朝向、群像变异、口型
- **perf-engineer 实时性能专家**：面数/draw call/纹理内存预算与单帧耗时实测、并行渲染方案
- **asset-pipeline 资产管线专家**：格式转换、Draco/KTX2 压缩、单位朝向原点归一、许可台账
- **compositor 合成与调色专家**：后处理栈顺序、Bloom/DOF/Grain、调色基准与确定性

新增部门：场景部、工程部、合成部（引擎与 TD 从动画部移入工程部）。

### modeler 升级为 3D 建模总专家（覆盖全类目）
C1 自然环境地形植被 / C2 载具工业设备 / C3 道具静物 / C4 生物奇幻生物 /
C5 科学可视化 / C6 抽象视觉艺术 / C7 人物 / C8 建筑地标，每类必须有覆盖策略。
真实度分级 T1 超写实 / T2 风格化（仅远景）/ T3 程序化（数学·数据·抽象或书面兜底）。

### 已实测核验的真实资产源（references/ASSET-SOURCES.md）
- Poly Haven API：522 个真实摄影测量模型（CC0，1k–8k），nature 110 / props 176 / industrial 98 / plants 57
- Khronos glTF-Sample-Assets：ToyCar 5.4MB、SheenChair 4.1MB、Fox、Sponza 等影视级 PBR（实测 200）
- three.js 官方：ferrari.glb 1.68MB 真实跑车、LittlestTokyo.glb 4.13MB 真实街区、Horse/RobotExpressive
- gobkit：445 个 CC0（人物/动物/昆虫/恐龙），低模仅远景
- NASA-3D-Resources / NIH 3D：航天与医学模型（GitHub API 本环境 403，需逐个确认直链）

### 四道新闸门（老项目自动降级 N/A，向后兼容）
- **G-REAL** `19-asset-realism.py`：解析 GLB 实测面数/贴图分辨率/PBR/动画，英雄主体真实度红线
- **G-SCENE** `20-scene-audit.py`：八层齐全、12 字段、零占位词、留白量化、落地率 ≥90%
- **G-TRANSITION** `21-transition-audit.py`：边界覆盖率 100%、动机/handles、类型 ≥3 种、闪白 ≤1.6×
- **G-LOOKDEV** `22-lookdev-audit.py`：灯光 rig、雾 far、色彩空间/uv2、后处理顺序与确定性 grain

### 新增施工规范文档
SCENE-CONSTRUCTION.md / CAMERA-MOTION.md / TRANSITIONS.md / LIGHTING-LOOKDEV.md /
FX-SIMULATION.md / ASSET-SOURCES.md，MODELING.md 重写为全类目矩阵。

### 调度修复
visual-pm 输入补入八份新规格，确保交接单在所有规格产出之后生成（此前 PM 排在建模专家之前）。

## v4.2.0 (2026-12-01)

### 新增 3D 建模专家（21 → 22 人）
- 新增 `modeler`（3D建模专家/Geometry Artist），归 3D素材部，step [3,5]，reports_to asset-supervisor
- 铁律：先搜后建；地标按真实结构（广州塔=抗扭双曲面格构+细腰+两端外扩+观景平台+天线+**裙楼接地**）；
  人物必须有脸/衣着/骨骼动画，**禁止胶囊+球**；必须交出面数、draw call、LOD 预算
- 产出 `src/geometry-spec.json`、`src/modeler-report.json`；新增 `references/MODELING.md`
- 新增五个数值修正铁律（单位归一化/脚底 bbox 落地/朝向 +Z/动画选段/确定性 seek），
  以及雾 far、接触阴影、景深分层三条场景级联调规则

### 实战反哺（广州塔人潮片）
- 现成人物库：gobkit `api/free`（CC0，445 个，贴图含完整五官）；人群选纯市民，避开职业道具型
- 记录并固化了 6 个会让画面直接"废掉"的坑（模型 0.13 单位、原点在身体中心、加 PI 就背对镜头、
  部分 Idle 为卧姿、雾 far 小于主体距离、地标无基座显悬空）

## v4.1.0 (2026-12-01)

### simcraft 整合（github.com/dotslashsimran/simcraft，MIT，vendored）
- 新增第三种工作模式：**无缝循环**（code-loop 页面契约 + render-loop.mjs 抖动抗锯齿/运动模糊渲染器，playwright→puppeteer 移植）
- 新闸门 **G-LOOP**（17-loop-check.py：接缝/冻结/闪烁三检）与 **G-MOTION**（18-motion-audit.py：冻结+闪烁热力图，所有成片必过）
- 18-motion-audit 两处标定：冻结阈值 0.15@320x180（原版误杀电影级慢运镜）；闪烁检测流式分块（原版长片 OOM）
- art-director 接入 reverse-engineer-video 对标拆解；voice-director 接入 clean-audio 真人录音清理
- three-engineer 引擎规格写入循环铁律（相位纯函数/整数圈/噪声走圆/首尾同速）

## v4.0.0 (2026-12-01)

### 团队瘦身与沟通协议
- 专家团 28→21：合并 8 个重叠岗位（制作统筹→制片人、视觉开发→艺术总监、受众顾问→故事总监、场景道具→角色与场景设计师、运镜布局→动画总监、声音设计→音频总监、完成片→剪辑师、审片员→总导演）
- 新增 **视效项目经理 visual-pm**：设计↔代码唯一沟通接口，交接单 handoff-spec.json + 差异台账 design-code-diff.json + G-HANDOFF 闸门
- 定位改写为通用视觉动画（科普/数据可视化/MG/仿真演示），新增无口播节拍模式
- 调度器支持显式 after 排序约束；仿真数据接入口 sim-events.json

## v3.1.0 (2026-11-30)

- 新增 Three.js 引擎专家 + 3D素材部（model-scout / texture-scout）：现成 GLB/PBR/HDRI 优先，禁止重复造轮子
- 渲染管线全面替换 Remotion：Three.js → Puppeteer 逐帧 seek → ffmpeg；焦点基线复位防指数放大等实战修复

## v1.1.0 (2026-11-29)

### 素材规则升级（用户定制）
- **素材优先铁律**：凡能用素材表达的一律用素材，禁止把语义直接用文字写在画面上（如"凌晨两点半"用深夜机房/时钟素材，不是写文字）
- **3D角色铁律**：讲解人物必须使用网络 3D 动画人物素材（Pexels/Unsplash/Pixabay 3D render），禁止手画 SVG 简笔画角色
- **素材多元化铁律**：每场景至少跨 2 个素材站，全片至少覆盖 3 站（新增 Lucide 图标源、Pixabay 音频源）
- 素材收集专家 prompt 注入上述三条铁律；总检验专家加入检查项

## v1.0.0 (2026-11-29)

首个开源版本。

### 核心能力
- Agent Skills 标准格式（SKILL.md + references + scripts + templates）
- 8 步引导式工作流：主题 → 内容 → 分镜 → 素材 → 画面 → 配音 → 字幕 → 导出
- 9 类专家团 + 总导演 + 总检验专家（逐步签字、一票否决）
- 每视频独立项目目录（PROJECT-ISOLATION）

### 质量闸门
- G-ASSET-USE：素材引用率 100%
- G-ELEM-LAND + G-TRANS：元素落地率≥80% + 转场
- G-AUDIT-TRUTH：APPROVED 需机器证据
- G-CLOCK：演示动画时钟一致性（禁止每句重播全部步骤）
- 字幕带清洁 + 讲解焦点（讲到哪高亮哪）

### 从实战沉淀的坑（都写进了规则）
- 音画抢跑：画面进度均分 vs 语音真实时长
- 字幕倒挂 / 0 帧闪烁
- 分镜写了但代码没实现（占位符渲染）
- 素材下载了零引用
- 场景 id 中英文不匹配全 fallback
- 过程演示用句内进度驱动导致循环跳动
- 焦点 div 零尺寸导致样式失效
- 字幕被焦点层 z-index 盖住

### 工具
- 22 个 Python 脚本（00 初始化 → 15 总检验）
- 13 份参考规范文档
- Studio 一键中文化补丁
