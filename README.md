# Dexter 🤖

Dexter 是一个面向金融研究的自主智能体。它会制定研究计划，结合实时市场数据开展分析，并在过程中复核和调整自己的结论。你可以把它理解为专门用于金融研究的 Claude Code。

<img width="665" height="452" alt="Dexter 终端界面截图" src="https://github.com/user-attachments/assets/02418111-5f48-4a66-be5d-dc9bf9806284" />

## 目录

- [👋 项目概览](#-项目概览)
- [✅ 使用前准备](#-使用前准备)
- [💻 安装](#-安装)
- [🚀 运行](#-运行)
- [📊 评测](#-评测)
- [🐛 调试](#-调试)
- [📱 在 WhatsApp 中使用](#-在-whatsapp-中使用)
- [🤝 参与贡献](#-参与贡献)
- [📄 许可证](#-许可证)

## ⚠️ 免责声明

本项目仅供**学习、娱乐和信息参考**，不适用于实际交易或投资。

- 项目输出不构成金融、投资、税务或法律建议。
- 项目不保证输出的准确性、完整性或对任何用途的适用性。
- 输出可能存在错误、遗漏或时效性问题。
- 项目创建者和贡献者不对任何财务损失或损害承担责任。
- 做出投资决定前，请咨询持牌财务顾问。
- 过往表现不代表未来结果。

使用本软件即表示你同意仅将其用于学习和信息参考，并承担由此产生的风险。

## 👋 项目概览

Dexter 会把复杂的金融问题拆成清晰的研究步骤，使用实时市场数据执行各项任务，检查中间结果并持续完善分析，最终给出有数据支撑的答案。

### 主要功能

- **任务规划** — 自动将复杂问题拆分为结构化的研究步骤。
- **自主执行** — 选择并调用合适的工具来收集金融数据。
- **结果复核** — 检查分析结果，必要时继续迭代，直至任务完成。
- **实时金融数据** — 获取利润表、资产负债表和现金流量表等数据。
- **执行保护** — 内置循环检测和步骤上限，防止任务无限运行。

[![在 X 上关注](https://img.shields.io/twitter/follow/virattt?style=social)](https://twitter.com/virattt) [![加入 Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=social&logo=discord)](https://discord.gg/jpGHv2XB6T)

<img width="1042" height="638" alt="Dexter 金融研究交互示例" src="https://github.com/user-attachments/assets/2a6334f9-863f-4bd2-a56f-923e42f4711e" />

## ✅ 使用前准备

- [Bun](https://bun.com) 运行时，版本需为 v1.0 或更高。
- OpenAI API 密钥可在 [OpenAI 平台](https://platform.openai.com/api-keys) 创建。
- Financial Datasets API 密钥可在 [Financial Datasets](https://financialdatasets.ai) 创建。
- [Exa](https://exa.ai) API 密钥为可选项，用于网页搜索。

### 安装 Bun

如果还没安装 Bun，请按操作系统运行相应命令。

**macOS / Linux**

```bash
curl -fsSL https://bun.com/install | bash
```

**Windows**

```bash
powershell -c "irm bun.sh/install.ps1|iex"
```

安装完成后，重新打开终端并检查 Bun 版本。

```bash
bun --version
```

## 💻 安装

1. 克隆仓库并进入项目目录。

   ```bash
   git clone https://github.com/virattt/dexter.git
   cd dexter
   ```

2. 使用 Bun 安装依赖。

   ```bash
   bun install
   ```

3. 创建 `.env` 并按需填写环境变量。

   ```bash
   # 复制环境变量示例文件
   cp env.example .env

   # 使用云模型服务时，在 .env 中填写对应的 API 密钥
   # OPENAI_API_KEY=your-openai-api-key
   # 其他云模型服务（可选）
   # ANTHROPIC_API_KEY=your-anthropic-api-key
   # GOOGLE_API_KEY=your-google-api-key
   # XAI_API_KEY=your-xai-api-key
   # OPENROUTER_API_KEY=your-openrouter-api-key

   # 金融市场数据
   # FINANCIAL_DATASETS_API_KEY=your-financial-datasets-api-key

   # 使用本地 Ollama 时配置（可选）
   # OLLAMA_BASE_URL=http://127.0.0.1:11434

   # 网页搜索优先使用 Exa，Tavily 作为备用
   # EXASEARCH_API_KEY=your-exa-api-key
   # TAVILY_API_KEY=your-tavily-api-key
   ```

## 🚀 运行

在终端启动 Dexter 的交互模式。

```bash
bun start
```

开发时可使用监听模式，让 Dexter 在源文件改动后自动重启。

```bash
bun dev
```

## 📊 评测

Dexter 内置一套金融问题，用于评估智能体的回答。评测使用大语言模型判断答案是否正确，并通过 LangSmith 跟踪结果。

运行全部评测题目。

```bash
bun run src/evals/run.ts
```

随机抽取 10 道题进行评测。

```bash
bun run src/evals/run.ts --sample 10
```

评测界面会实时显示进度、当前题目和累计正确率。结果会记录到 LangSmith，供后续分析。

## 🐛 调试

Dexter 会把工具调用写入日志，便于排查问题和查看历史记录。每次查询都会在 `.dexter/scratchpad/` 下生成一个新的 JSONL 文件。

```text
.dexter/scratchpad/
├── 2026-01-30-111400_9a8f10723f79.jsonl
├── 2026-01-30-143022_a1b2c3d4e5f6.jsonl
└── ...
```

日志每行是一条 JSON 记录，主要有三种类型。

- **`init`** — 用户的原始问题。
- **`tool_result`** — 工具调用记录，包括参数、原始结果和模型生成的摘要。
- **`thinking`** — 智能体的推理步骤。

下面是一条工具调用记录。

```json
{"type":"tool_result","timestamp":"2026-01-30T11:14:05.123Z","toolName":"get_income_statements","args":{"ticker":"AAPL","period":"annual","limit":5},"result":{...},"llmSummary":"获取了苹果公司近 5 个财年的利润表，营收从 2740 亿美元增长至 3940 亿美元"}
```

这些记录可以帮助你查看 Dexter 获取了哪些数据，以及它如何解读这些数据。

## 📱 在 WhatsApp 中使用

把 WhatsApp 账号连接到 Dexter 网关后，就可以通过 WhatsApp 提问。在和自己的对话中发送消息，Dexter 会在同一个对话里回复。

```bash
# 扫描二维码，连接你的 WhatsApp 账号
bun run gateway:login

# 启动网关
bun run gateway
```

然后打开 WhatsApp，找到与自己的聊天窗口，发送一个问题给 Dexter。

详细的安装步骤、配置选项和故障排查见 [WhatsApp 网关说明](src/gateway/channels/whatsapp/README.md)。

## 🤝 参与贡献

1. 在 GitHub 上 Fork 本仓库。
2. 创建功能分支。
3. 提交修改。
4. 将分支推送到你的仓库。
5. 发起拉取请求（Pull Request）。

请让每个拉取请求聚焦于一项改动，以便审查和合并。

## 📄 许可证

本项目采用 MIT 许可证。
