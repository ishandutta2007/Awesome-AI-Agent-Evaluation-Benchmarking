<p align="center">
  <img src="assets/banner.svg" alt="Awesome AI Agent Evaluation & Benchmarking" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🤖 Awesome AI Agent Evaluation & Benchmarking

> **The definitive curated directory of open-source AI agent evaluation frameworks, LLM benchmarking suites, LLM-as-a-Judge libraries, RAG groundedness tools, agent observability platforms, red-teaming suites, and commercial SaaS evaluation platforms.** 🌟 *Star this repository if you find it useful!* 🌟

Whether you are building autonomous coding agents, multi-step tool-calling workflows, or enterprise Retrieval-Augmented Generation (RAG) pipelines, reliable **AI agent evaluation** and **LLM benchmarking** are essential for production readiness. This list tracks the top open-source and commercial tools for trajectory scoring, hallucination detection, safety guardrails, and standardized agent benchmarks (SWE-bench, OSWorld, WebArena, Tau-bench, BFCL).

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [⚖️ Agent & LLM Evaluation Frameworks (LLM-as-a-Judge & Trajectory Evals)](#️-agent--llm-evaluation-frameworks-llm-as-a-judge--trajectory-evals)
  - [📡 Agent Tracing, Telemetry & Observability Platforms with Evals](#-agent-tracing-telemetry--observability-platforms-with-evals)
  - [📚 RAG, Groundedness & Retrieval Evaluation Libraries](#-rag-groundedness--retrieval-evaluation-libraries)
  - [🛡️ AI Red-Teaming, Safety, Hallucination & Guardrail Testing](#️-ai-red-teaming-safety-hallucination--guardrail-testing)
  - [🏆 Open-Source Agent Benchmark Suites & Harnesses](#-open-source-agent-benchmark-suites--harnesses)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🛠️ Open-Source Software

*(All repositories below are sorted by GitHub_Stars_Count, descending.)*

### ⚖️ Agent & LLM Evaluation Frameworks (LLM-as-a-Judge & Trajectory Evals)

* [Promptfoo](https://promptfoo.dev) [![GitHub_Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers) - Open-source CLI and library for evaluating, regression-testing, and red-teaming LLM prompts, multi-turn agents, and tool-calling accuracy side-by-side. ([Source Code](https://github.com/promptfoo/promptfoo))
* [DeepEval](https://confident-ai.com) [![GitHub_Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers) - Open-source LLM and agent evaluation framework providing Pytest-style unit testing with 14+ research-backed metrics for tool correctness, task completion, faithfulness, and hallucination. ([Source Code](https://github.com/confident-ai/deepeval))
* [OpenAI Evals](https://github.com/openai/evals) [![GitHub_Stars](https://img.shields.io/github/stars/openai/evals?style=social&color=white)](https://github.com/openai/evals/stargazers) - Open-source framework for evaluating LLMs and LLM systems with an open registry of benchmarks and custom model-graded evaluation templates.
* [EleutherAI lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) [![GitHub_Stars](https://img.shields.io/github/stars/EleutherAI/lm-evaluation-harness?style=social&color=white)](https://github.com/EleutherAI/lm-evaluation-harness/stargazers) - Unified open-source framework to test generative language models across hundreds of academic and reasoning evaluation tasks.
* [Giskard](https://giskard.ai) [![GitHub_Stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers) - Open-source testing and quality assurance framework for AI agents and RAG systems, automatically scanning for hallucinations, prompt injections, and robustness issues. ([Source Code](https://github.com/Giskard-AI/giskard))
* [Agenta](https://agenta.ai) [![GitHub_Stars](https://img.shields.io/github/stars/Agenta-AI/agenta?style=social&color=white)](https://github.com/Agenta-AI/agenta/stargazers) - Open-source LLMOps platform featuring prompt playgrounds, human-in-the-loop annotation, LLM-as-a-Judge evaluators, and side-by-side experiment comparison. ([Source Code](https://github.com/Agenta-AI/agenta))
* [Inspect AI (UK AISI)](https://aisi.org.uk) [![GitHub_Stars](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?style=social&color=white)](https://github.com/UKGovernmentBEIS/inspect_ai/stargazers) - Open-source framework created by the UK AI Safety Institute for evaluating large language models and multi-step tool-using agents across custom sandboxes and scorers. ([Source Code](https://github.com/UKGovernmentBEIS/inspect_ai))
* [Lighteval (Hugging Face)](https://github.com/huggingface/lighteval) [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/lighteval?style=social&color=white)](https://github.com/huggingface/lighteval/stargazers) - Lightweight, all-in-one open-source evaluation suite for benchmarking LLMs locally or on clusters with custom metric definitions.
* [UpTrain](https://github.com/uptrain-ai/uptrain) [![GitHub_Stars](https://img.shields.io/github/stars/uptrain-ai/uptrain?style=social&color=white)](https://github.com/uptrain-ai/uptrain/stargazers) - Open-source unified platform to evaluate and improve LLM applications with 20+ pre-configured checks for groundedness, response completeness, and context relevance.
* [OpenEvals (LangChain)](https://github.com/langchain-ai/openevals) [![GitHub_Stars](https://img.shields.io/github/stars/langchain-ai/openevals?style=social&color=white)](https://github.com/langchain-ai/openevals/stargazers) - Open-source collection of pre-built evaluators for scoring agent trajectories, tool calls, conciseness, and correctness.

---

### 📡 Agent Tracing, Telemetry & Observability Platforms with Evals

* [Langfuse](https://langfuse.com) [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers) - Open-source LLM engineering platform providing nested agent trace visualization, prompt versioning, user feedback collection, and model-based evaluation scoring. ([Source Code](https://github.com/langfuse/langfuse))
* [Comet Opik](https://comet.com) [![GitHub_Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers) - Open-source LLM and agent evaluation and tracing platform enabling nested trace inspection, dataset management, and automated CI/CD evaluation pipelines. ([Source Code](https://github.com/comet-ml/opik))
* [Arize Phoenix](https://arize.com) [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers) - Open-source AI observability and evaluation platform built on OpenTelemetry for tracing multi-step agent trajectories, spans, and running automated LLM evals. ([Source Code](https://github.com/Arize-ai/phoenix))
* [NeoMundi](https://neomundi.io/) — Compare observations from repeated n8n missions and inspect the signed receipts associated with measured model calls. ([Source code](https://github.com/neomundi-io/n8n-nodes-neomundi))
* [Traceloop OpenLLMetry](https://traceloop.com) [![GitHub_Stars](https://img.shields.io/github/stars/traceloop/openllmetry?style=social&color=white)](https://github.com/traceloop/openllmetry/stargazers) - Set of open-source OpenTelemetry extensions giving instant end-to-end visibility into LangChain, CrewAI, AutoGen, and vector DB agent executions. ([Source Code](https://github.com/traceloop/openllmetry))
* [Helicone](https://helicone.ai) [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers) - Open-source LLM observability gateway logging requests, latency, costs, and custom evaluation scores with minimal proxy integration. ([Source Code](https://github.com/Helicone/helicone))
* [AgentOps](https://github.com/AgentOps-AI/agentops) [![GitHub_Stars](https://img.shields.io/github/stars/AgentOps-AI/agentops?style=social&color=white)](https://github.com/AgentOps-AI/agentops/stargazers) - Open-source Python SDK for AI agent monitoring, LLM cost tracking, session replays, and benchmarkable agent failure diagnostics.
* [OpenLIT](https://openlit.io) [![GitHub_Stars](https://img.shields.io/github/stars/openlit/openlit?style=social&color=white)](https://github.com/openlit/openlit/stargazers) - OpenTelemetry-native LLM and AI agent observability stack capturing traces, token costs, GPU metrics, and hallucination/guardrail evaluations. ([Source Code](https://github.com/openlit/openlit))

---

### 📚 RAG, Groundedness & Retrieval Evaluation Libraries

* [Ragas](https://ragas.io) [![GitHub_Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers) - Leading open-source evaluation framework for Retrieval-Augmented Generation (RAG) and agentic retrieval pipelines measuring faithfulness, answer relevancy, and context recall. ([Source Code](https://github.com/explodinggradients/ragas))
* [TruLens](https://trulens.org) [![GitHub_Stars](https://img.shields.io/github/stars/truera/trulens?style=social&color=white)](https://github.com/truera/trulens/stargazers) - Open-source software for systematically evaluating and tracking LLM and agent applications using Feedback Functions for groundedness, context relevance, and harmlessness. ([Source Code](https://github.com/truera/trulens))
* [RAGChecker](https://github.com/amazon-science/RAGChecker) [![GitHub_Stars](https://img.shields.io/github/stars/amazon-science/RAGChecker?style=social&color=white)](https://github.com/amazon-science/RAGChecker/stargazers) - Open-source fine-grained diagnostic framework from Amazon Science for evaluating both retrieval and generation modules in RAG agents.
* [ARES](https://github.com/stanford-futuredata/ARES) [![GitHub_Stars](https://img.shields.io/github/stars/stanford-futuredata/ARES?style=social&color=white)](https://github.com/stanford-futuredata/ARES/stargazers) - Automated RAG Evaluation System from Stanford FutureData using lightweight synthetic data and prediction-powered inference to score context relevance and faithfulness.
* [Continuous Eval](https://github.com/relari-ai/continuous-eval) [![GitHub_Stars](https://img.shields.io/github/stars/relari-ai/continuous-eval?style=social&color=white)](https://github.com/relari-ai/continuous-eval/stargazers) - Open-source data-centric evaluation pipeline for modular RAG and multi-step agent systems combining deterministic, semantic, and LLM-based metrics.

---

### 🛡️ AI Red-Teaming, Safety, Hallucination & Guardrail Testing

* [Garak (NVIDIA)](https://garak.ai) [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/garak?style=social&color=white)](https://github.com/NVIDIA/garak/stargazers) - Open-source LLM vulnerability scanner and red-teaming probe suite testing models and agents for prompt injection, data leakage, jailbreaks, and toxicity. ([Source Code](https://github.com/NVIDIA/garak))
* [Guardrails AI](https://guardrailsai.com) [![GitHub_Stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers) - Open-source Python framework for validating structured outputs, detecting PII/hallucinations, and enforcing reliability contracts on agent responses. ([Source Code](https://github.com/guardrails-ai/guardrails))
* [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers) - Open-source toolkit by NVIDIA for adding and testing programmable topical, safety, fact-checking, and jailbreak guardrails on LLM agents.
* [CyberSecEval (Meta Purple Llama)](https://github.com/meta-llama/PurpleLlama) [![GitHub_Stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama?style=social&color=white)](https://github.com/meta-llama/PurpleLlama/stargazers) - Open-source benchmark suite evaluating LLM and agent cybersecurity risks, insecure code generation, and prompt injection susceptibility.
* [LLM Guard](https://github.com/protectai/llm-guard) [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers) - Open-source security toolkit by Protect AI for sanitizing, detecting, and red-teaming prompt injections, PII leakage, and toxic outputs in LLM workflows.
* [PyRIT (Microsoft)](https://github.com/Azure/PyRIT) [![GitHub_Stars](https://img.shields.io/github/stars/Azure/PyRIT?style=social&color=white)](https://github.com/Azure/PyRIT/stargazers) - Python Risk Identification Tool for generative AI, an open-source automation framework for red-teaming AI agents and multi-turn conversational systems.

---

### 🏆 Open-Source Agent Benchmark Suites & Harnesses

* [Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/) [![GitHub_Stars](https://img.shields.io/github/stars/ShishirPatil/gorilla?style=social&color=white)](https://github.com/ShishirPatil/gorilla/stargazers) - Open-source benchmark and evaluation dataset specifically measuring LLM tool-calling and parallel function execution accuracy. ([Source Code](https://github.com/ShishirPatil/gorilla))
* [SWE-bench](https://swebench.com) [![GitHub_Stars](https://img.shields.io/github/stars/SWE-bench/SWE-bench?style=social&color=white)](https://github.com/SWE-bench/SWE-bench/stargazers) - Standard open-source benchmark evaluating autonomous coding agents on real-world GitHub issues and pull requests across popular Python repositories. ([Source Code](https://github.com/SWE-bench/SWE-bench))
* [AgentBench](https://github.com/THUDM/AgentBench) [![GitHub_Stars](https://img.shields.io/github/stars/THUDM/AgentBench?style=social&color=white)](https://github.com/THUDM/AgentBench/stargazers) - Comprehensive multi-dimensional benchmark evaluating LLMs as agents across operating systems, databases, knowledge graphs, web shopping, and games.
* [OSWorld](https://os-world.github.io/) [![GitHub_Stars](https://img.shields.io/github/stars/xlang-ai/OSWorld?style=social&color=white)](https://github.com/xlang-ai/OSWorld/stargazers) - Open-source scalable real-computer environment for benchmarking multimodal GUI and computer-use agents across Ubuntu, Windows, and macOS tasks. ([Source Code](https://github.com/xlang-ai/OSWorld))
* [WebArena](https://webarena.dev) [![GitHub_Stars](https://img.shields.io/github/stars/web-arena-x/webarena?style=social&color=white)](https://github.com/web-arena-x/webarena/stargazers) - Realistic, self-hosted web environment benchmark for evaluating autonomous web-browsing agents across e-commerce, forums, GitLab, and CMS tasks. ([Source Code](https://github.com/web-arena-x/webarena))
* [Tau-bench (τ-bench)](https://github.com/sierra-research/tau-bench) [![GitHub_Stars](https://img.shields.io/github/stars/sierra-research/tau-bench?style=social&color=white)](https://github.com/sierra-research/tau-bench/stargazers) - Benchmark emulating dynamic conversations between a user and a tool-augmented agent governed by domain-specific policy rules (retail, airline).
* [BrowserGym](https://github.com/ServiceNow/BrowserGym) [![GitHub_Stars](https://img.shields.io/github/stars/ServiceNow/BrowserGym?style=social&color=white)](https://github.com/ServiceNow/BrowserGym/stargazers) - Unified open-source evaluation ecosystem by ServiceNow for web agents, supporting MiniWoB++, WebArena, VisualWebArena, and WorkArena.
* [WorkArena](https://github.com/ServiceNow/WorkArena) [![GitHub_Stars](https://img.shields.io/github/stars/ServiceNow/WorkArena?style=social&color=white)](https://github.com/ServiceNow/WorkArena/stargazers) - Open-source benchmark suite evaluating browser-based AI agents on realistic enterprise knowledge-work tasks in ServiceNow.

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The LLM observability and AI agent evaluation market is valued at roughly **$2.69B–$3.31B in 2026** (up from ~$1.97B–$2.71B in 2025) and is projected to reach **$9.26B by 2030** (~36% CAGR). The sector is **highly fragmented**, with AI-native evaluation startups, traditional APM giants, and cloud/MLOps platforms competing across tracing, automated evals, and guardrails—though strategic M&A consolidation is beginning to accelerate.

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Databricks Mosaic AI Agent Evaluation](https://databricks.com) | Enterprise evaluation framework integrated into Databricks MLflow and Unity Catalog offering proprietary AI judges, human review apps, and root-cause quality diagnostics. | Starts at **$0.07/DBU** (Foundation Model Serving) to **$0.40–$0.55+/DBU** (interactive ML/fine-tuning) | **Free Edition** (forever, no credit card): limited notebook, Spark, and lightweight data science quotas; cloud trials rely on AWS/Azure/GCP credits | **$190B valuation** ($7B ARR) |
| [LangSmith](https://langchain.com) | Unified DevOps platform for LangChain and custom agents featuring trace debugging, online/offline evaluation datasets, annotation queues, and prompt testing. | **Plus:** **$39/seat/month** (includes 10,000 base traces/mo; overages $2.50/1k base traces) | **Developer Plan** (forever): **1 seat**, **5,000 base traces/month**, **14-day** trace retention | **$3B valuation** (LangChain Series C) |
| [Braintrust](https://braintrust.dev) | End-to-end AI evaluation, prompt playground, and observability platform enabling teams to score agent traces, manage golden datasets, and gate CI/CD deployments. | **Pro:** **$249/month** (includes 5 GB data, 50,000 scores/mo, $100 gateway credits) | **Starter Plan** (forever): **1 GB/month** processed data, **10,000 scores/month**, **14-day** retention, **$10/month** gateway credits, 1 human-review scorer/project | **$800M valuation** (Series B) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Agent-Evaluation-Benchmarking&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Agent-Evaluation-Benchmarking&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting and exploring **Awesome AI Agent Evaluation & Benchmarking**! 🙏

If this repository helped you discover the right evaluation framework, benchmark, or observability tool:
- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize for your team
- 📢 **Share** it with fellow AI engineers and researchers

Want to support ongoing curation and maintenance?

[![Sponsor](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors)](https://github.com/sponsors/ishandutta2007)
