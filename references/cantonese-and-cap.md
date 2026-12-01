# 粤语转字幕 + Cap 录屏

## 一、粤语转普通话字幕

### 他的原话（转写）

> 「因为我嘅视频系用粤语嚟讲嘅，所以呢个视频我仲我用咗一个 skill 去帮我将我嘅粤语自动转成普通话字幕嘅，如果有需要嘅人都可以去用埋呢个 skill。」

**注意**：他**没有说工具名**，只说「一个 skill」。所以不要瞎猜某个具体产品。

### 这件事本质是什么

**不是语音克隆配音，是「粤语识别 → 翻译成中文 → 烧字幕」**：

```
粤语口播音频
  → ASR 识别成粤语文字（SenseVoice 支持粤语）
  → LLM 翻译成普通话
  → 按时间轴生成字幕
  → Remotion 烧录
```

### 开源对应

| 方案 | 做什么 | 适合 |
|---|---|---|
| **SenseVoice**（我们已装） | 粤语 ASR，实测可用 | 识别这一步，零新增成本 |
| faster-whisper | 多语言 ASR，含粤语 | content-base 用的就是这个 |
| LLM 翻译 | 粤语文字 → 普通话 | 用宿主模型即可 |
| VideoLingo | 字幕 + 配音一体化，接 GPT-SoVITS | 要「换配音」时才用 |
| GPT-SoVITS / Fish Speech | 语音克隆 | 要保留音色换语言时才用 |

**结论**：他视频里说的是「转字幕」，我们用 SenseVoice + LLM 就能做，**不需要语音克隆**。如果用户以后要「粤语原声 → 普通话配音」，才上 VideoLingo / GPT-SoVITS。

### 落地步骤

1. `asr_fine.py` 识别粤语，拿到逐段时间轴
2. LLM 把每段粤语文字翻成普通话（保留时间码）
3. 写进 `story.json` 的字幕页
4. Remotion `Caption` 组件烧录

## 二、Cap 录屏（鼠标跟随放大）

### 纠正

之前蓝图里写「用 Remotion 代码模拟鼠标跟随放大」是**错的**。Cap 是老曹直接用的工具，用户已安装在 `D:\Program Files\Cap`。

### Cap 实际能力（CLI 已核实）

```
cap-cli.exe
  record          录制 / 列出采集目标
  export          导出 .cap 工程为视频
  export-preview  导出预览帧
  project         检查 / 验证 .cap 工程
  screenshot      截屏
  recordings      列出录制库
  upload          上传并拿分享链接
  mcp             本地 MCP server
  doctor/selftest 环境诊断
  guide           机器可读的能力与 schema 清单
```

关键参数：`--json` 可以在任意命令上加，输出机器可读结果（给 Agent 用）。

### 他视频里的效果怎么来的

- Studio 模式录制
- 鼠标移动 → 画面自动跟随放大
- 点击 → 自动加放大动画
- 编辑器里可手动调 1.5x / 2x 倍数
- 中间不要的画面直接剪掉

**这些是 Cap 原生功能**，不用后期手动做，也不用 Remotion 模拟。

### 我们的用法

```bash
# 看能力清单
"/d/Program Files/Cap/cap-cli.exe" guide

# 录制
"/d/Program Files/Cap/cap-cli.exe" record --json

# 导出视频
"/d/Program Files/Cap/cap-cli.exe" export <project.cap> --json
```

录完的素材再进 Remotion 做包装（字幕、章节、花字、抠像）——**Cap 负责采，Remotion 负责包装**，两者分工。
