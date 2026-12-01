# 老曹九段方法 → 工具映射

来源：2026-12-01 对 9 段视频号录屏做全量 SenseVoice 转写。

| # | 他讲的 | 他用的 / 提到的 | 我们的对应 | 状态 |
|---|---|---|---|---|
| 1 | 个人IP口播动画 Skill 五步法 | Claude Code 6.1 / Claude Opus 5.5；七个灵感网站 | WorkBuddy Agent + Remotion + `knowledge-talk-video` | 已有 |
| 2 | 按字幕逐帧改片 | 嵌入自动化剪辑的逐帧修改 Skill | rea-video 时间码 + 按 clip 重渲 | 部分 |
| 3 | 一句话剪辑、反对过度复杂 | 直接大白话指挥 AI | 我们一直这么做 | 已有 |
| 4 | 封面两技巧 | MagicPath / Magic Layer；Billfish（免费）替代 Eagle | ImageEdit + 组件化；本地素材目录 | 已有 |
| 5 | 知识库十分钟搭建 | 「用魔法打败魔法」让 AI 自己搭 | ima 知识库 + 工作区记忆 | 已有 |
| 6 | 一次产出 N 条 | 抓 TikTok 爆款 → 拆框架 → 写稿 → 配镜头 → 配音字幕 | yt-dlp + rea-video + TTS（缺素材库与镜头匹配） | 部分 |
| 7 | 爆款自动化剪辑 Skill | 拆爆款口播框架 + 真素材重组；飞书追溯；CMD 草稿导入剪映 | 见下节 | 部分 |
| 8 | 录屏鼠标跟随放大 | **Cap**（用户已装 `D:\Program Files\Cap`） | Cap CLI / MCP，不是代码模拟 | 已有 |
| 9 | 口播动画 Skill 完整版 | 5秒样片 → 调风格 → 沉淀 Skill → AI 判断哪句要画面 | `knowledge-talk-video` 同结构 | 已有 |

## 爆款混剪 Skill 的九个环节

1. 输入：条数 / 语言 / 时长 / 产品图 + 卖点
2. 抓爆款：TikTok 关键词，建议先做 200 条素材
3. 拆框架：只拆口播结构，不搬画面
4. 写新稿：按框架 + 自己卖点
5. AI 配音：多语言，与字幕同步
6. 镜头匹配：按新稿找对应画面 ← **最大缺口**
7. 包装：动效 / 字幕 / 声效 / 转场 / 配音，去重
8. 追溯：每条参考了哪条爆款、用了哪些镜头
9. 先出 1 条样片，再做剩下 99 条

**与 Happy 的区别**（他自己说的）：Happy 生成新画面新动效；他这套拆框架 + 重组真素材。所以我们**不需要视频生成模型**。

## 七个灵感入口

| 网站 | 看什么 |
|---|---|
| Pinterest | 人物与配色 |
| React Bits | 文字与交互 |
| 21st.dev | 卡片与布局 |
| LottieFiles | 轻量小动画 |
| Dribbble | 节奏与转场 |
| Remotion | 组合成视频 |
| Motion Canvas | 图形与流程 |

## 工具层级

- **必须有**：Agent、Python 3.12、FFmpeg、Node.js（Remotion）、Cap
- **已有**：SenseVoice ASR、rea-video、tts_voice.py、compliance_check.py、BGM 库
- **待补**：爆款素材库（片段 + 标签）、镜头语义匹配、批量去重、追溯 CSV
- **不用补**：视频生成模型、剪映草稿（Remotion 改代码更快）
