<p align="center"><img src="assets/banner.png" alt="Skill Template Library — 技能模板库 · AI Agent Skills for Explainer Video & Video Editing" width="100%"></p>

<div align="center">

# 🎬 Skill Template Library

### 技能模板库 · AI Agent Skills for Explainer Video & Video Editing

**Reusable AI agent skill templates for explainer videos, talking-head video editing,
Remotion motion graphics, and the 双稿法 (dual-draft script) workflow.**

把做视频的方法拆成可复用的技能：每个文件都有触发条件、输入、完整流程、
示例、验收清单和常见坑，拿来就能照着做——不是只有名字。

![Open Source](https://img.shields.io/badge/Open-Source-yellow.svg)
[![AI Agent Skill](https://img.shields.io/badge/AI%20Agent-Skill-blue.svg)](#目录--contents)
[![Explainer Video](https://img.shields.io/badge/Explainer-Video-purple.svg)](#这四件怎么配合--workflow)
[![Remotion](https://img.shields.io/badge/Remotion-Motion%20Graphics-black.svg)](skills/code-motion-video.md)
[![双稿法](https://img.shields.io/badge/%E5%8F%8C%E7%A8%BF%E6%B3%95-Dual--Draft%20Script-red.svg)](templates/dual-draft-script.md)

</div>

---

## ✨ 这是什么 · What is this?

一个**集合仓库**：沉淀真跑过、验证可用的 **AI agent skill（AI 智能体技能）**
与 **video editing（视频剪辑）** 模板，专攻 **explainer video（讲解视频）**——
真人口播 + 动态信息图卡片 + 字幕的那种。

新技能先拆结构、真跑一遍验证可用，再写进本库；没验证的不进。
学别人的骨架，不抄别人的皮肤和文案；来源和许可在文件里标注清楚。

## 📚 目录 · Contents

### 📝 templates/（模板 Templates）

| 模板 | 一句话 | 关键词 Keywords |
| --- | --- | --- |
| [**双稿法 Dual-Draft Script**](templates/dual-draft-script.md) | 大白话商量成文稿，拆干净稿（给念稿的人）+ 标注稿（口播 + 括号画面效果，给剪辑者 / AI），念到哪句配什么写稿时定死，返工只返一句 | 双稿法, 口播稿, script writing, storyboard, explainer video |
| [**讲解视频骨架 Explainer Skeleton**](templates/leaderai-skeleton.md) | 真人口播 + 圆形人物小窗 + 动态信息图卡片 + 单行字幕的执行骨架：粗剪对齐、分镜表、持续舞台、动效卡片、字幕、自检。骨架与皮肤分离，换自己的审美 | video editing, talking head, picture-in-picture, 分镜表, 字幕 |

### 🛠️ skills/（技能 AI Agent Skills）

| 技能 | 一句话 | 关键词 Keywords |
| --- | --- | --- |
| [**代码动效视频 Code Motion Video**](skills/code-motion-video.md) | 纯代码生成动效讲解 / 发布片：定时文稿排练、代码画卡片图标连线、配乐卡点、节奏复盘，成片 + 源码双份交付。改一个字不用整条重生成，不烧视频生成额度 | Remotion, motion graphics, code-made video, AI agent skill |
| [**视频复刻 Replica Video**](skills/replica-video.md) | 把参考视频一比一复刻练手感：解析原片、逐秒对照、真实图标扣原图、原音轨先行卡点、分段验收、按完整度自评。先复刻，再原创，最后做精 | video replica, 复刻, frame-by-frame, video editing |
| [**自拍 Vlog 提示词 Selfie Vlog Prompt**](skills/selfie-vlog-prompt.md) | 真人自拍 Vlog 视频提示词八段骨架：规格头、一句话剧情、人物首帧锁定、服装、场景光线、逐秒微动作、声音分层、负面提示词。拆结构不搬原文，迷糊时拉下来照填 | selfie vlog, 自拍Vlog, video prompt, 真人视频提示词 |
| [**语音操电脑 Voice Computer Control**](skills/voice-computer-control.md) | 意向层操电脑六段骨架：按住说话下意图、屏幕上下文、规划分两档、后台执行、安全门与叫停、Guide/Dry-run/执行三模式。人管目的机器管手，学骨架不盲装 | voice computer control, computer use agent, 语音操电脑, desktop agent |

## 🔗 这四件怎么配合 · Workflow

一条讲解视频（explainer video）的完整链路：

```mermaid
flowchart LR
    A["🗣️ 创作者说大白话"] --> B["📝 双稿法<br/>干净稿 + 标注稿"]
    B --> C["🎙️ 真人口播录制<br/>不生成视频"]
    C --> D["🎬 讲解视频骨架<br/>粗剪对齐 · 分镜表 · 圆窗"]
    D --> E["💻 代码动效视频<br/>Remotion 画卡片 · 改字改一行"]
    E --> F["✅ 验收交付<br/>成片 + 源码"]
    G["🔁 视频复刻<br/>练手感 · 拆结构"] -.-> B
```

1. 创作者说大白话 → **双稿法**商量成文稿，拆干净稿 / 标注稿；
2. 创作者照干净稿自己录真人口播（不生成视频，不烧额度）；
3. **讲解视频骨架**执行剪辑：粗剪对齐 → 分镜表 → 圆窗 + 持续舞台；
4. 主画面信息图用**代码动效视频**画：卡片逐句弹出，改字只改一行；
5. 拿不准效果时，先用**视频复刻**把参考片一比一做一遍练手感，
   学到的结构拆回本库，皮肤换自己的。

## 🚀 怎么用 · Quick Start

- **给 AI agent 用**：把对应 `.md` 文件喂给你的 AI agent（Claude Code / Codex /
  Muse 等），它照着触发条件、流程和验收清单执行即可。
- **给人用**：照文件里的流程一步步做，每步有示例，做完过验收清单。
- **拉取本库**：

  ```bash
  git clone https://github.com/rewindare-dotcom/skill-template-library.git
  ```

## 📏 沉淀规矩 · Principles

- ✅ 新技能先拆结构、真跑一遍验证可用，再写进本库；没验证的不进。
- 🦴 学骨架不抄皮肤：结构可借，审美和文案换自己的，来源与许可标注清楚。
- 🔑 大模板放仓库，本地只留索引钥匙，用时拉取。
- ✔️ 每个文件自带验收清单；做完逐项过，不过不交付。

## 🔍 关键词 · Keywords

`AI agent skill` · `video editing` · `Remotion` · `explainer video` · `双稿法` ·
`dual-draft script` · `motion graphics` · `talking-head video` · `口播讲解视频` ·
`代码动效视频` · `视频复刻` · `分镜表` · `AI 智能体技能` · `技能模板库` ·
`selfie vlog` · `自拍Vlog` · `video prompt` · `真人视频提示词` ·
`voice computer control` · `computer use agent` · `语音操电脑` · `desktop agent`

---

<div align="center">

**Skill Template Library** — 拆结构，攒技能，换内容复用。

</div>
