# 自媒体 AI 内容工厂（整合版）

整合三套能力：

1. 上游采集与入库 — 参考 caodoris471/self-media-content-base 的三条工作流与八平台采集思路
2. 流程骨架与质量闸门 — 以 yanhua1010/self-media-content-workflow 为底座（MIT）
3. 视频制片能力 — 接入 knowledge-talk-video（Remotion、RVM 抠像、录屏演示、-14 LUFS）

## 两仓库对比

| 维度 | caodoris471/content-base | yanhua1010/content-workflow | 本仓库 |
|---|---|---|---|
| 定位 | 素材收集→改写→飞书入库 | 全链路模块化 Skill 套件 | 采集+流程+成片闭环 |
| License | 无 LICENSE（不可直接复用代码） | MIT（可安全复用） | MIT |
| 视频 | 不做成片 | 有规范但不绑定渲染器 | Remotion 真出片 |

关键取舍：caodoris471 没有 LICENSE，本仓库不复制其源码，只抽象工作流设计；yanhua1010 是 MIT，可直接借鉴模块化设计。

## 架构

采集层（链接/博主/资讯→八平台采集→转写→来源留存）
↓
编排层（brief→strategy→trend→copywriting→video→delivery→publishing→analytics）
↓
制片层（口播清理→story.json→Remotion→RVM/录屏演示→渲染→合规体检→交付）
↓
工具适配（Cap 录屏/粤语转字幕/tts_voice/rea-video）

## 目录

- SKILL.md — 整合后的工作流入口
- COMPARISON.md — 两仓库详细对比
- references/tool-map.md — 老曹九段方法→工具映射
- references/cantonese-and-cap.md — 粤语转字幕+Cap 录屏
- references/video-production.md — 视频制片规范

## 合规

只借鉴选题与表达结构，不搬运他人素材。采集只读；凭证走环境变量。自有代码 MIT，第三方依赖遵循各自许可。
