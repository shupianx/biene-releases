# Biene

<p align="center">
  <img src="icon.png" alt="Biene" width="120" />
</p>

<p align="center">
  本地优先的 Agent 助手桌面应用 · Local-first AI coding assistant
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.3.6-blue" />
  <img alt="status" src="https://img.shields.io/badge/status-early%20testing-orange" />
  <img alt="platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-lightgrey" />
</p>

---

Biene 是一个桌面端的多智能体 Agent 助手。把"和模型对话"、"在工作区改代码"、"灵活组装搭配多智能体"、"在多个 agent 之间分发任务"等环节做成一体的本地体验——没有云端会话，所有历史和配置都留在你机器上。

## 主要特性

- 🤖 **多智能体网格** — 同时运行多个 agent，每个有独立工作区、独立上下文，甚至独立的技能。
- 🔁 **Agent 间协作** — agent之间可进行交流或者发起协作，共同完成任务。
- 🔌 **多模型来源** —
  - Anthropic API（Claude）
  - 任何 OpenAI 兼容端点（DeepSeek、Qwen、Kimi、自部署 …）
  - ChatGPT OAuth
- 🖼️ **多工具支持** — 支持基本工具调用以及cowork和process等特殊工具。
- 🛡️ **权限审批** — 文件写入 / Bash 命令 / agent 协作都会申请权限。
- 🧠 **思考模式** — 支持 Anthropic thinking 与 OpenAI 推理 token 的可视化和透传。
- 📚 **技能（Skills）** — 拒绝一股脑塞入，从技能仓库灵活组装你的agent
- 💾 **本地持久化** — 每个 agent 一个独立目录，自由发挥。
