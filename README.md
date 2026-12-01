# 你好，我是 Zephyr

我做大模型 API 评测和 Agent 开发工具。我喜欢从能复现的问题入手：一个流式请求等了多久才收到首个 token？两个 Agent 工作台读到的是不是同一条任务？下面几个项目可以直接看实现，也可以动手验证。

## 代表项目

### LLM API Benchmark

比较模型接口的首 token 延迟（TTFT）和缓存命中率。遇到 HTTP 200 却没有有效输出的流式请求，报告会把 TTFT 记为缺失。仓库自带离线样例，运行 `python scripts/demo.py` 就能把报告里的数字对回逐请求记录。[源码与离线示例](https://github.com/Mengqiking/llm-api-benchmark)

### Agent Workspace Timeline

我想让 Codex、DeepSeek Harness 和人在同一张看板上排期。在网页上挪动一项任务，两个工作台都能通过 MCP 查到新时间。调度数据存放在 SQLite，测试覆盖并发修改、失败重试和跨进程读写。[项目源码](https://github.com/Mengqiking/agent-workspace-timeline) · [接入与验收记录](https://github.com/Mengqiking/agent-workspace-timeline/blob/main/adapters/README.md)

### 健康记录与健康 Agent

“运动后的那一晚，睡得更久吗？” 这个浏览器端规则 Agent 用模拟记录把运动日和次日起床日配对。点开回答可以核对两组各有多少晚、缺失了哪些数据，再跳回具体的运动或睡眠记录。[直接体验](https://mengqiking.github.io/health-sync-demo/#agent) · [项目源码](https://github.com/Mengqiking/health-sync-demo)

## 工具与笔记

- **Agent Skills** · 我把重复用到的 API 接入核对、评测报告整理和文件外发前检查写成了可分别安装的工作流。[工作流目录](https://github.com/Mengqiking/agent-skills)
- **情境词汇视频** · 从词表生成带旁白和逐词高亮的视频。给目标词单独降速后，按实际音轨重新对齐字幕。[制作工具](https://github.com/Mengqiking/vocab-video-skill)
