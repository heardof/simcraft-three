# simcraft-three (my-3d-video)

通用「视觉动画」生成技能：Three.js 真 3D + 动态图形，内置 22 人动画制作专家团队（含 3D 建模专家）。
A general-purpose visual-animation skill: real 3D via Three.js + motion graphics, with a built-in 22-expert animation production team (incl. a 3D modeling expert).

Fork 自 hearof-video（Remotion 管线改造为 Three.js），
并整合 [simcraft](https://github.com/dotslashsimran/simcraft)（MIT，完整 vendored 于 `vendor/simcraft/`）。

## 能做什么

- 科普/教学动画、数据可视化动画、品牌 MG 动效、仿真/流程演示动画
- 三种模式：**口播**（edge-tts 配音驱动时间轴）/ **无口播**（音乐节拍驱动）/ **无缝循环**（simcraft code-loop，抖动抗锯齿+运动模糊）
- 渲染管线：Three.js (WebGL) → Puppeteer 无头逐帧 `seek(frame)` 截帧 → ffmpeg h264+aac；无显卡可用（SwiftShader 软渲染）

## 专家团队（config/production-team.json 单一事实源）

8 部门 22 专家：制片人 / 总导演 / **视效项目经理** / 故事总监 / 领域专家 / 编剧 / 艺术总监 /
角色与场景设计 / 分镜 / 动画总监 / 信息设计 / Three.js 引擎专家 / 技术动画 TD / 素材总监 /
**3D 建模专家** / 3D 模型搜寻 / PBR 材质搜寻 / 音频总监 / 剪辑 / 字幕 / 渲染交付 / 总检验。

- **设计↔代码单通道沟通**：视效项目经理产出交接单 `handoff-spec.json` 与差异台账 `design-code-diff.json`，设计师不直接改代码、TD 不擅改设计意图。
- **专家调度**：`scripts/16-team-dispatch.py step|brief|roster` 生成任务书，宿主 Agent 用独立子代理逐岗派发。
- **机器闸门**：素材引用率 / 元素落地率 / 时钟确定性 / 设计-代码差异（G-HANDOFF）/ 运动质检（G-MOTION）/ 循环三检（G-LOOP），总检验一票否决。

## 快速开始

```bash
# 1) 安装为 Agent 技能：把本目录放进宿主 Agent 的技能目录（如 ~/.claude/skills/ 或豆包 .user_skills/）
# 2) 建项目（物化渲染模板）
python3 scripts/00-init.py 我的主题 --duration 60
cd videos/<项目目录> && npm install   # three + puppeteer
# 3) 按 SKILL.md 的 0-8 步工作流推进；导出：
python3 scripts/07-export.py
# 无缝循环模式（render-loop.mjs 需物化到项目目录运行）：
cp <skill>/scripts/render-loop.mjs . && node render-loop.mjs scene.html out/loop.mp4 --preview
python3 <skill>/scripts/17-loop-check.py out/loop.mp4
# 成片运动质检：
python3 <skill>/scripts/18-motion-audit.py out/final.mp4
```

依赖：Node 20+、Python 3.9+（edge-tts / imageio-ffmpeg / numpy / pillow）、ffmpeg。
浏览器自动探测：`PUPPETEER_EXECUTABLE_PATH` → `/usr/local/bin/browser`（若存在）→ puppeteer 自带 Chromium。
无需任何 API key（配音走免费的 edge-tts）。

## 目录

- `SKILL.md` — 技能主文档（工作流/铁律/闸门）
- `config/` — 团队、总检验闸门、主题配置
- `scripts/` — 00-18 号管线脚本 + render-loop.mjs
- `templates/` — index.html / main.mjs / scenes.mjs / render.mjs / storyboard 模板
- `references/` — 焦点导演法 / 资产规范 / 设计-代码交接协议 / simcraft 整合说明 / 团队名册
- `vendor/simcraft/` — simcraft 24 技能包（MIT，见其 LICENSE）

## License

MIT（本技能）；vendor/simcraft 保留原 MIT LICENSE 与出处。