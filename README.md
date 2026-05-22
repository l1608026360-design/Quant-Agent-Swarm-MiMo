# 🧠 Quant-Agent Hub: Multi-Agent Swarm for Financial Insights

## ⚠️ 访问限制声明 (Access Restriction Notice)

本项目涉及**核心量化交易策略（Alpha Factors）**、**实盘交易 API 密钥**以及**内部风控阈值**。为保护知识产权及资金安全，核心交易引擎、Swarm 通信中枢代码已设为 **Private（私有）** 状态。

本公开仓库仅用于展示基于 **小米 MiMo 大模型** 驱动的底层系统架构、Agent 拓扑逻辑以及 Token 吞吐量测算模型，供生态合作伙伴与 API 提供方（Xiaomi Open Platform）进行技术评估。

## 📖 项目概述 (Project Overview)

**Quant-Agent Hub** 是一个基于海量长文本并发解析与多智能体（Multi-Agent）辩论机制的金融宏观策略推演系统。

传统量化模型高度依赖结构化时间序列数据，面对突发非结构化宏观事件（如美联储 FOMC 会议纪要、地缘冲突、长篇财报）时存在严重的滞后性。本项目利用小米 MiMo 大模型卓越的长文本理解与逻辑推理能力，构建了一个包含 512 个微型 Agent 的“蜂群（Swarm）”系统，对全球资讯进行全天候的情感降噪与多空沙盘推演。

## ⚙️ 核心架构与 MiMo 整合 (Architecture & MiMo Integration)

系统高度依赖 MiMo 模型的 `mimo-1m-context` 超长上下文能力。

### 1. Data Swarm (数据感知层)

* **并发监听**：100+ Agent 全天候监听 Bloomberg, Reuters, SEC Filings 等数据源。

* **向量召回 (RAG)**：通过 Pinecone 向量数据库，实时召回过去 15 年间高度相似的宏观历史切片。

### 2. Analysis Swarm (认知与解析层 - 核心消耗点)

* **百万级上下文输入**：将清洗后的当日财报、新闻与召回的历史切片打包，构建规模在 100k - 250k tokens 的超级 Prompt。

* **并行解析**：依托 MiMo API 的高并发池，并行抽取数十个金融标的的情绪因子（Sentiment Factors）。

### 3. Debate Swarm (策略博弈与共识层)

* **实例化对立 Agent**：生成 300+ 个带有预设立场（如：激进多头、保守空头、宏观对冲）的 Agent。

* **多轮思维链辩论 (CoT Debate)**：Agent 之间基于 MiMo 的推理能力进行多轮（Depth > 3）交叉辩论。

* **信号收敛**：当超过 80% 的 Agent 逻辑推演达成一致时，输出带有置信度（Confidence Score）的交易信号。

## 📈 算力与 Token 消耗测算 (Token Consumption Metrics)

系统采用“暴力穷举”式的多智能体博弈架构，单日吞吐量极大。以下为内部集群运行的日均测算数据：

| **模块** | **并发量 / 频率** | **预估单日 Token 消耗** | **依赖 MiMo 特性** | 
| :--- | :--- | :--- | :--- |
| **RAG 长文本解析** | 日均吞吐 12,400 份文档 | ~ 24,000,000 Tokens | 超长上下文窗口、信息抽取 | 
| **Swarm 辩论通讯** | 峰值 512 Agent 高频交互 | ~ 30,000,000 Tokens | 逻辑推理、角色扮演、低延迟 | 
| **风控与特征对齐** | 实时串流验证 | ~ 820,000 Tokens | JSON 结构化输出、指令遵循 | 
| **系统总计测算** | - | **≈ 54.8 百万 Tokens / 天** | - | 

> **🔥 评估结论：** 系统满载实盘回测状态下，预计每月需要消耗 **15 亿 - 16 亿** MiMo API Tokens，对并发限流（Rate Limit）的阈值要求极高。

## 🛠 技术栈 (Tech Stack)

* **LLM Engine**: Xiaomi MiMo Open Platform (`mimo-1m-context`)

* **Agent Framework**: LangGraph / AutoGen (Customized Swarm Version)

* **Vector Database**: Pinecone (Dimension: 1536)

* **Frontend Monitoring**: React 18, Tailwind CSS, Recharts, WebSocket

* **Backend & Router**: Python 3.10, FastAPI, Celery Distributed Task Queue

*(End of Public Documentation)*
