---
name: ai-content-factory
display_name: 自媒体 AI 内容工厂
description: 整合采集、编排与视频制片的自媒体内容流水线。参考 content-base 的素材入库设计、content-workflow 的模块化编排，接入 knowledge-talk-video 的 Remotion 成片能力。用于把链接、对标视频、行业资讯转成有来源的稿件与可发布视频。
version: 1.0.0
---

# 自媒体 AI 内容工厂

## 定位

不是从零重造，而是**编排已有能力**：

- **采集**：按 `caodoris471/self-media-content-base` 的工作流设计执行（链接整理 / 对标博主 / 行业资讯），工具从运行环境发现
- **编排**：按 `yanhua1010/self-media-content-workflow` 的状态流与人工确认点推进
- **制片**：调用本地 `knowledge-talk-video` 技能完成 Remotion 成片

## 五个人工确认点（不可跳过）

1. 方向确认（人设 / 赛道 / 母题）
2. 平台确认（主平台 + 最多两个扩展）
3. 标题确认（出 3 个候选）
4. 终稿确认（事实、口播、画面对齐）
5. 发布授权（终稿确认 ≠ 发布授权）

## 状态流

```
需求澄清 → 等待方向确认 → 研究与证据 → 等待平台确认 → 预检
→ 创作中 → 等待标题确认 → 素材生成 → 质量审校 → 等待终稿确认
→ 待发布 → 草稿/发布包 → 待复盘 → 已复盘
```

## 路由表

| 用户要什么 | 走哪条 |
|---|---|
| 整理一条链接 / 博主 / 资讯 | 采集层 → 转写 → 改写 → 入库 |
| 写口播稿 / 分镜 / 字幕 | 编排层 brief + copywriting |
| 出一条真人/动画成片 | 制片层 knowledge-talk-video |
| 粤语口播转普通话字幕 | `references/cantonese-and-cap.md` |
| 录操作教程（鼠标跟随放大） | Cap，见 `references/cantonese-and-cap.md` |
| 多平台版本 / 发布包 | 编排层 delivery + publishing |

## 硬规则

1. **先问后做**：人设和赛道是硬门槛，没填不进入采集
2. **来源可追溯**：每条素材保留原始链接与发布时间
3. **不搬运**：学结构框架，素材用自己有版权的
4. **事实分级**：事实 / 判断 / 推断 / 建议分开写
5. **只读采集**：验证码、限流、风控即停，不自动点赞评论关注私信
6. **凭证不外泄**：环境变量传递，不写进任务卡或仓库
7. **响度统一 −14 LUFS**：见 `references/video-production.md`

## 完成状态

每轮结束报告：当前任务、已完成阶段、产物路径、已知降级项、下一步唯一动作。
状态用 `AWAITING_USER` / `DONE` / `DONE_WITH_CONCERNS` / `BLOCKED` / `NEEDS_CONTEXT`。
