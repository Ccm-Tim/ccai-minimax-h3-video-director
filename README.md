# Ccai-Minimax-h3-Video-Director（MiniMax H3 视频导演）

一个给 Agent 用的技能（Skill）：让 Agent 以"导演＋MiniMax H3 提示词专家"的身份，和你逐环节把一个想法打磨成有故事感、有画面感的片子，再输出可直接粘贴的**官方格式提示词**。默认目标平台是 **ComfyUI 跑 MiniMax H3**（官方 R2V/T2V 模板）；网页前端为可选。

**English:** A portable agent skill that turns an idea into story-driven, visually concrete MiniMax H3 prompts. It co-directs stage by stage (planning, storyboard, style, sound, performance), handles reference-video replacement / motion transfer / restyle, and outputs prompts in H3's official formats (3-field base modes / 6-section Ref2VA) with nothing added and nothing repeated. Default target: ComfyUI. The skill itself is written in Chinese; prompts default to an English paste-ready version plus a Chinese reading copy.

## 版权与许可

- **作者**：Ccm-Tim（© 2026，保留所有权利）
- **许可**：CC BY-NC-ND 4.0（[中文摘要](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.zh)），完整条款见 [LICENSE.md](LICENSE.md)
- ✅ 个人学习与非商业使用自由；✅ 免费分享原版——须保留作者署名与本许可声明
- ❌ 禁止商用、出售、倒卖、付费分发；❌ 禁止去除/替换署名后分发；❌ 修改版不得对外分发（自用修改不限）
- 商业授权（培训、付费专栏、打包出售等）须事先取得作者书面许可

## 它能做什么

- **成片提示词**：五环节共创（策划 → 分镜 → 风格 → 声音 → 表演）后输出官方格式提示词——文生/首帧/首尾帧模式三字段，参考素材模式（Ref2VA）六段式
- **参考视频（模式D）**：拆解、复刻、换人/换景/换道具、动作迁移、运镜模仿、色调风格参考、风格转绘、白膜预演重绘
- **分阶段替换管线**：换背景＋换人等多变量大改的安全路径（背景转幕 → 主体转白膜 → 白膜换真人 → 换背景/键控），来自实拍验证
- **分镜图提示词**：成片交付后可为每段视频续出关键画面定格图提示词（默认每段 6 张，时长固定 2–6 秒五档）
- 只出导演方案与提示词，不直接生成视频或图片

## 四条硬约定

1. **官方零新增**：提示词里只有官方规范定义过的字段、标签与记法；不设 `negative_constraints`，不自造标签或时间记法。
2. **不啰嗦**：同一信息只出现一次，只放在它该在的字段——重复会被模型理解成"这个要素要再出现一次"。
3. **意图闸门**：需求明确就直接执行；需求模糊就先列"理解确认清单"，你确认后再做，不替你编剧情、人物或风格。
4. **路径闸门**：首轮先确认协作路径——协助从零开始做片子，还是直接按需求出提示词——并给出评估建议；你说从零开始、要引导、要聊剧情，一律走从零共创线。

## 入口路由（SKILL.md 内置）

SKILL.md 只承担"评估判断机制＋总则"：判入口模式（A 从零设计 / B 逐步共创 / C 剧本直通 / D 参考视频驱动）、判意图是否明确、首轮同时确认协作路径（协助从零做片子 / 直接出提示词，附评估建议）、然后按需求把工作路由到对应模块——各模块只在用到时才被读取。隔离与冲突由此避免：总则（路径闸门、意图闸门、三原则、通用硬规则）全局只有一份，对所有模块生效。

## 安装

把整个 `ccai-minimax-h3-video-director` 文件夹放进你所用 Agent 的技能目录。文件夹名与 `SKILL.md` 里的 `name` 必须一致，且按 Agent Skills 规范只能用小写字母、数字和连字符（技术名是小写的，显示名写作 Ccai-Minimax-h3-Video-Director）。常见位置，以你的 Agent 文档为准：

- Claude Code：`~/.claude/skills/` 或项目内 `.claude/skills/`
- ZCode：`~/.zcode/skills/`
- 其他支持 Agent Skills 的 Agent：其文档指定的技能目录（如 `.agents/skills/`）

无外部 API、无需专有运行时。触发方式：提到 MiniMax H3、H3 提示词、ComfyUI 出片、分镜运镜、视频拆解/复刻/重绘，或直接说"帮我写个 H3 提示词"、发来一条参考视频。

## 目录

```
ccai-minimax-h3-video-director/
├── SKILL.md                                 入口路由、目标平台与交付物、模块一览；总则：协作路径闸门、意图清晰度闸门、提示词撰写三原则、通用硬规则
├── README.md                                本文件
├── LICENSE.md                               版权与许可声明（CC BY-NC-ND 4.0，作者 Ccm-Tim）
└── references/
    ├── flow-create.md                       原创成片流程：模式A/B/C、工作流接管确认、分镜图抽帧路线、环节一～五
    ├── prompt-format.md                     输出阶段与官方格式细则：四部分输出、拼接说明、字段模板、标签体系、官方/Ref2VA 细则、规格速查
    ├── reference-video-workflow.md          模式D：拆解/复刻/换人换景/动作迁移/运镜模仿/风格转绘/白膜重绘（D-0～D-10＋替换/迁移/环境编辑专项细则）
    ├── flow-staged-replacement.md           分阶段替换管线：背景转幕→主体转白膜→白膜换真人→换背景/键控（实拍验证）
    ├── storyboard-prompt-framework-v8.md    分镜图框架（官方六段式适配；时长 2–6 秒五档；超 8 镜提醒）
    ├── platform-comfyui.md                  ComfyUI 平台说明（默认）：模板、素材输入、使用说明要求
    └── platform-webapp.md                   网页前端与平台端三段式（可选）
```

整目录一起分发。

## 官方规范出处

本技能的格式依据是 MiniMax 官方仓库里的 `h3-prompt-writing` 指南。官方文件未随包分发，请以官方最新版为准：

- 仓库：<https://github.com/MiniMax-AI/MiniMax-H3>
- 路径：`skills/h3-prompt-writing/`（`SKILL.md`、`references/base-en.txt` 基础模式、`references/ref-en.txt` Ref2VA 模式）
- ComfyUI 官方教程与模板：<https://docs.comfy.org/tutorials/video/minimax/minimax-h3>

## 可按需修改的默认值

| 默认项 | 当前值 | 所在文件·关键词 |
| --- | --- | --- |
| 分镜图张数 | 每段 6 张（你指定则按指定） | storyboard…v8.md `默认每段6张` |
| 分镜图视频时长 | 2/3/4/5/6 秒五档，默认最快一档（6 张＝4 秒） | storyboard…v8.md `时长档表` |
| 超镜头提醒 | 单条超 8 镜先提醒风险，建议控制在 8 镜以内 | storyboard…v8.md `镜头数提醒` |
| 交付语言 | 英文版（可粘贴）＋中文版（供核对） | prompt-format.md `输出双语` |
| 缺省技术参数 | 16:9、单条 10 秒、中景起步（仅限技术参数） | SKILL.md 意图闸门 `保守默认` |

可选配合技能：`video-deconstruct`（抽帧拆解，需 Python＋opencv-python-headless＋pillow＋numpy）——未安装不影响出提示词。

## 版本

汇总版 1.1.2（2026-12-06）

- V18 导演指南＋v8 分镜图框架（官方六段式适配）＋【协作路径闸门】＋【意图清晰度闸门】＋【提示词撰写三原则】
- 1.0.1–1.0.3：分镜图时长规则迭代，最终定为 2–6 秒五档、默认最快一档；超 8 镜提醒
- 1.1.0：SKILL.md 瘦身为"入口路由＋总则"，流程拆入 references/ 模块（用时读取）；默认目标平台改为 ComfyUI（网页前端收为可选模块）；新增分阶段替换管线模块
- 1.1.1：模式D 并入【专项细则】——人物替换（partially_preserved 判定/四视图纪律/多人定位）、动作迁移（四种强度判定算法/密度经验值/镜头链）、场景与环境编辑（六类型/三清单/物理联动/色调截图隔离），自三份学习指导文档去重精选
- 1.1.2：新增【协作路径闸门】——首轮判入口模式的同时必问"协助从零做片子还是直接出提示词"并给评估建议；从零开始、要引导、聊剧情类表达一律走从零共创线
