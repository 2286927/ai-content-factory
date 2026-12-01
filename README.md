# 自媒体 AI 内容工厂（整合版）

把三套东西整合成一条可执行的流水线：

1. **上游采集与入库** — 参考 `caodoris471/self-media-content-base` 的三条工作流（链接整理 / 对标博主 / 行业资讯）与八平台采集思路
2. **流程骨架与质量闸门** — 以 `yanhua1010/self-media-content-workflow` 为底座（MIT，模块化、工具无关、有验收）
3. **视频制片能力** — 接入本地技能 `knowledge-talk-video`（Remotion 渲染、RVM 抠像、录屏演示、响度 −14 LUFS）

## 为什么这样整合

| 维度 | caodoris471/content-base | yanhua1010/content-workflow | 本仓库 |
|---|---|---|---|
| 定位 | 素材收集 → 改写 → 飞书入库 | 全链路模块化 Skill 套件 | 采集 + 流程 + 成片闭环 |
| 强项 | 八平台采集引擎、飞书字段映射、质检闸门 | 10 个独立模块、人工确认点、发布包、MIT | 两者取长 + 视频制片 |
|  License | **无 LICENSE**（不可直接复用代码） | **MIT**（可安全复用） | MIT（本仓库自有代码） |
| 耦合 | WorkBuddy + 飞书强绑定 | 工具无关、适配器发现 | 工具无关，保留本地适配 |
| 视频 | 不做成片 | 有制片规范但不绑定渲染器 | Remotion 真出片 |

**关键取舍**：`caodoris471` 没有 LICENSE，所以本仓库**不复制它的源码**，只把它的工作流设计抽象成接口规范；`yanhua1010` 是 MIT，其模块化设计思想可以直接借鉴。

## 架构

```
采集层（参考 content-base 的设计，不复制代码）
  链接 / 博主 / 资讯 → 八平台采集 → 转写 → 来源留存
        ↓
编排层（借鉴 content-workflow 的路由 + 五个人工确认点）
  brief → strategy → trend → copywriting → [video] → delivery → publishing → analytics
        ↓
制片层（本仓库的 knowledge-talk-video 技能）
  口播清理 → story.json → Remotion 组件 → RVM 抠像 / 录屏演示 → 渲染 → 合规体检 → 交付
        ↓
工具适配（Cap 录屏 / 粤语转字幕 / tts_voice / rea-video）
```

## 目录

- `SKILL.md` — 整合后的工作流入口（给 Agent 读）
- `COMPARISON.md` — 两个上游仓库的详细对比与取舍理由
- `references/tool-map.md` — 老曹九段方法 → 开源工具 → 本地能力映射
- `references/cantonese-and-cap.md` — 粤语转字幕方案 + Cap 录屏方案
- `references/video-production.md` — 视频制片规范（从本地技能抽象）

## 快速开始

1. 把本仓库作为 Skill 安装到 Agent 的 skills 目录
2. 确认本机有：Python 3.12、FFmpeg、Node.js（Remotion）、Cap（录屏）
3. 复制 `references/` 里的模板，填入自己的人设、赛道、平台和目标位置
4. 先用一条素材跑通「采集 → 改写 → 成片 → 体检」闭环

## 合规

- 只借鉴选题与表达结构，**不搬运他人素材**
- 采集工具默认只读；验证码、限流、风控出现即停止
- 凭证只走环境变量，不写入任务卡或仓库
- 本仓库自有代码 MIT；第三方依赖遵循各自许可
