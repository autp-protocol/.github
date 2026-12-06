<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/autp-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/autp-logo-light.svg" />
    <img src="assets/autp-logo-light.svg" alt="AUTP — Agent UI Tree Protocol" width="76" />
  </picture>
</p>

<h1 align="center">Agent UI Tree Protocol (AUTP)</h1>

<p align="center">
  面向 LLM Agent 的开放、传输无关、框架无关语义 UI 感知与安全节点级动作协议
</p>

<p align="center">
  <a href="https://github.com/autp-protocol/autp/blob/main/spec/autp-v0.1.zh-CN.md">协议规范</a> ·
  <a href="https://github.com/autp-protocol/autp/blob/main/schema/ui-tree.schema.json">JSON Schema</a> ·
  <a href="https://github.com/autp-protocol/autp/blob/main/README.zh-CN.md#%E5%A4%9A%E8%AF%AD%E8%A8%80%E5%8C%85">SDKs</a> ·
  <a href="https://github.com/autp-protocol/autp-bench/blob/main/README.zh-CN.md">基准评测</a> ·
  <a href="https://github.com/autp-protocol/.github/blob/main/CONTRIBUTING.md">参与贡献</a> ·
  <a href="https://github.com/autp-protocol/.github/blob/main/CODE_OF_CONDUCT.md">行为准则</a>
</p>

<p align="center">
  <a href="https://github.com/autp-protocol">English</a> · <strong>简体中文</strong>
</p>

---

**Agent UI Tree Protocol（AUTP）** 让纯文本大语言模型与外部 Agent Harness 无需依赖脆弱的 CSS 选择器或像素猜测截图，即可安全地感知实时应用界面状态并执行节点级语义动作。

AUTP 通过低 Token 的 **Compact DSL**（`# AUTP/0.1 rev=N`）、**乐观修订号锁派发**（`expectedRevision`）、显式**动作风险分级**（`read` / `reversible` / `confirm` / `destructive`）以及**三级渐进式接入模型**——从零框架 HTML/ARIA 自动编译（Level 0）、薄领域语义覆写（Level 1）到非 DOM / 虚拟化懒加载 Provider 与可选节点级视觉捕获（`ui.capture`，Level 2）——桥接实时语义树感知与强类型业务动作。

## 快速开始

- 阅读 [AUTP v0.1 协议规范（中文参考译本）](https://github.com/autp-protocol/autp/blob/main/spec/autp-v0.1.zh-CN.md)（[English Normative](https://github.com/autp-protocol/autp/blob/main/spec/autp-v0.1.md)）与机器可校验 [JSON Schema](https://github.com/autp-protocol/autp/blob/main/schema/ui-tree.schema.json)
- 使用多语言官方 SDK 快速接入：
  - **TypeScript / JavaScript**：[`@autp/protocol`](https://github.com/autp-protocol/autp/tree/main/packages/protocol) 与 [`@autp/dom`](https://github.com/autp-protocol/autp/tree/main/packages/dom)（npm / JSR）
  - **Python**：[`autp`](https://github.com/autp-protocol/autp/tree/main/python)（PyPI，零依赖）
  - **Rust**：[`autp`](https://github.com/autp-protocol/autp/tree/main/rust)（crates.io）
- 使用 [AUTP-Bench](https://github.com/autp-protocol/autp-bench/blob/main/README.zh-CN.md) 评测不同 GUI Agent 交互范式并复现基准实验结果

## 项目仓库

- [`autp`](https://github.com/autp-protocol/autp/blob/main/README.zh-CN.md) — AUTP v0.1 协议规范、规范 JSON Schema、零框架 Level 0 DOM/ARIA 编译器（`@autp/dom`）以及 TypeScript、Python 和 Rust SDK
- [`autp-bench`](https://github.com/autp-protocol/autp-bench/blob/main/README.zh-CN.md) — 可复现、接口受控的双轨道 GUI Agent 基准套件（桌面与 Web 轨道）、本地离线 Web 应用、评测 Runner 与论文快照
- [`.github`](https://github.com/autp-protocol/.github) — 组织主页、社区治理文档、安全策略与默认 Issue / PR 模板

### 生态与参考宿主

- [Tano](https://github.com/Dramwig/Tano) — 多面板桌面工作台应用，作为 AUTP Level 0–2 接入与 AUTP-Bench 桌面轨道的参考宿主

## 核心能力

- **低 Token 紧凑文本树（Compact DSL）**：用短生命周期句柄（`[n1]`、`[n2]`）、基础状态、合法动作与按需懒展开（`*hasMore`）编码实时语义树，Token 消耗远低于原始 DOM / AXTree。
- **零框架 Level 0 接入**：[`@autp/dom`](https://github.com/autp-protocol/autp/tree/main/packages/dom) 开箱编译标准 HTML/ARIA，支持 4 个零 JS 属性（`data-autp-id`、`data-autp-risk`、`data-autp-ignore`、`data-autp-redact`）及活跃浮层/弹窗自动发现。
- **安全边界与乐观并发**：每个动作声明由宿主策略引擎强制执行的风险等级，写操作支持 `expectedRevision` 拒绝过期状态执行。
- **传输无关的核心原语**：四个正交核心方法（`ui.capabilities`、`ui.inspect`、`ui.query`、`ui.act`）加可选 `ui.capture` 视觉逃生舱，可无损映射至 MCP Tools、JSON-RPC 2.0 或进程内桥接。

## 参与贡献

欢迎围绕协议规范、SDK、框架适配器与基准评测提交贡献！提交 Issue 或 PR 前请先阅读 [贡献指南（CONTRIBUTING.md）](https://github.com/autp-protocol/.github/blob/main/CONTRIBUTING.md)。

我们遵循 [Contributor Covenant 行为准则](https://github.com/autp-protocol/.github/blob/main/CODE_OF_CONDUCT.md)。如需私下报告安全漏洞，请查看 [安全策略（SECURITY.md）](https://github.com/autp-protocol/.github/blob/main/SECURITY.md)。

## 许可与关于

- **代码、SDK、基准套件与 JSON Schema**：采用 `MIT OR Apache-2.0` 双许可。
- **协议规范（`spec/`）**：采用 Open Web Foundation Agreement Version 1.0（`OWFa 1.0`），为合规独立实现授予永久、免版税专利许可。

AUTP 由 JiuyeTongqu (Shenzhen) Technology Co., Ltd.（主开发者：Zixi Wang，[@Dramwig](https://github.com/Dramwig)）发起并向全球社区开放共建。
