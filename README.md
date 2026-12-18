# AI大头兵 · AI 编程与多智能体实战资料库

欢迎来到「AI大头兵」开源实战教程仓库。本仓库收录了抖音 / B站所有实操视频对应的完整文字版教程、多 Agent 编排指令、自动化配置提示词与本地排错工具箱。

## 在线文档站（推荐，支持全文搜索与一键复制）

- **在线阅读地址**：`https://ai.lowpriceradar.com`

## 教程目录

| 编号 | 教程主题 | 核心内容 | 本地源文件 |
| :--- | :--- | :--- | :--- |
| 01 | Orca 保姆级实战手册：多 Agent 编排指令 & Bot 团队搭建 | 5 种 `/orchestration` 编排指令、程序员 3 Bot & 自媒体 3 Bot 模板 | [查看](./docs/tutorials/orca-guide.md) |
| 02 | Orca Bot 自动化配置教程与通用提示词 | 一段通用提示词自动探测本机代理环境并生成 `SOUL.md` | [查看](./docs/tutorials/orca-bot-setup.md) |
| 03 | Antigravity + Google Flow 38 镜快闪大片教程 | 0 积分 2K 静帧锁构图 + Veo 3.1 + FFmpeg 代码自动合片 | [查看](./docs/tutorials/antigravity-flow-38shots.md) |
| 04 | Gemini Neon 4 智能体构建指南 | 生产级 Agent 架构、图工程、记忆、评估与防失控检查清单 | [查看](./docs/tutorials/gemini-neon4-agent.md) |
| 05 | AI 模型从夯到拉锐评（完整图文版） | 主流大模型真实编程与推理横评 | [查看](./docs/tutorials/ai-model-tier-list.md) |
| 06 | Nano Banana 3 全自动批量生图实战手册 | Flow Art Skill 零代码安装、多账号池管理与 4 窗口并行 0 点数出图 | [查看](./docs/tutorials/nano-banana-3-batch.md) |
| 工具箱 | 常用 Prompt 与本地排错工具箱 | 零基础通用 Prompt、环境自检命令与终端代理配置 | [查看](./docs/toolbox/index.md) |

## 本地预览与构建

```bash
npm install
npm run docs:dev
```

构建生产静态文件（输出目录 `docs/.vitepress/dist`）：

```bash
npm run docs:build
```

部署说明与跳板文案模板详见 [`DEPLOY.md`](./DEPLOY.md)。
