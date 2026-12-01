# 你好，我是 Zephyr

我做大模型 API 评测和 Agent 开发工具。我喜欢从能复现的问题入手：一个流式请求等了多久才收到首个 token？两个 Agent 工作台读到的是不是同一条任务？下面几个项目可以直接看实现，也可以动手验证。

## 代表项目

### LLM Eval Report · 模型接口评测报告

同一批请求，为什么常规模式得 72.4 分，快速模式反而得 78.9 分？这份从模型评测系统整理出来的公开演示保留了原有五维评分逻辑。用三份合成报告对照，可以沿着每项得分查看样本，核对跳过缓存评测后其他指标的权重怎样变化。[在线比较报告](https://mengqiking.github.io/llm-eval-report/) · [评分源码与本地复现](https://github.com/Mengqiking/llm-eval-report)

### Agent Workspace Timeline

我想让 Codex、DeepSeek Harness 和人在同一张看板上排期。在网页上挪动一项任务，两个工作台都能通过 MCP 查到新时间。调度数据存放在 SQLite，测试覆盖并发修改、失败重试和跨进程读写。[项目源码](https://github.com/Mengqiking/agent-workspace-timeline) · [接入与验收记录](https://github.com/Mengqiking/agent-workspace-timeline/blob/main/adapters/README.md)

### 健康记录与健康 Agent

“运动后的那一晚，睡得更久吗？” 这个浏览器端规则 Agent 用模拟记录把运动日和次日起床日配对。点开回答可以核对两组各有多少晚、缺失了哪些数据，再跳回具体的运动或睡眠记录。[直接体验](https://mengqiking.github.io/health-sync-demo/#agent) · [项目源码](https://github.com/Mengqiking/health-sync-demo)

### 四国军棋复盘室

站在南家的位置看，东家前排这枚棋可能是什么？在这盘 24 手的合成教学谱里，它在第 2 手沿铁路换线，候选身份随之收敛为工兵。可以退回上一手核对当时的线索，也可以切到东家，看同一枚棋在两个座位眼里有什么不同。[打开教学棋谱](https://mengqiking.github.io/junqi-replay-demo/) · [展示版源码](https://github.com/Mengqiking/junqi-replay-demo)

## 工具与笔记

- **LLM API Benchmark** · 采集流式首 token 延迟与缓存指标，并保留逐请求记录。离线示例可复现 HTTP 200 但没有有效输出的情况。[采集工具与离线示例](https://github.com/Mengqiking/llm-api-benchmark)
- **Agent Skills** · 我把重复用到的 API 接入核对、评测报告整理和文件外发前检查写成了可分别安装的工作流。[工作流目录](https://github.com/Mengqiking/agent-skills)
- **情境词汇视频** · 从词表生成带旁白和逐词高亮的视频。给目标词单独降速后，按实际音轨重新对齐字幕。[制作工具](https://github.com/Mengqiking/vocab-video-skill)
