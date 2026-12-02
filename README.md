# Awesome-AI-Agent-Evaluation-Benchmarking

# Awesome AI Agent Evaluation & Benchmarking [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Agent Evaluation Benchmarking (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI agent evaluation & benchmarking frameworks, LLM-as-a-Judge & trajectory scoring libraries, RAG & context retrieval evaluation tools, agent tracing & observability platforms, red-teaming & safety guardrails suites, standard agent benchmark suites (SWE-bench, GAIA, OSWorld, Tau-bench), and commercial SaaS evaluation platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Agent & LLM Evaluation Frameworks (LLM-as-a-Judge & Trajectory Evals)](#agent--llm-evaluation-frameworks-llm-as-a-judge--trajectory-evals)

  - [Agent Tracing, Telemetry & Observability Platforms with Evals](#agent-tracing-telemetry--observability-platforms-with-evals)

  - [RAG, Groundedness & Retrieval Evaluation Libraries](#rag-groundedness--retrieval-evaluation-libraries)

  - [AI Red-Teaming, Safety, Hallucination & Guardrail Testing](#ai-red-teaming-safety-hallucination--guardrail-testing)

  - [Open-Source Agent Benchmark Suites & Harnesses](#open-source-agent-benchmark-suites--harnesses)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Agent & LLM Evaluation Frameworks (LLM-as-a-Judge & Trajectory Evals)



* [DeepEval](https://confident-ai.com) - Open-source LLM and agent evaluation framework providing Pytest-style unit testing with 14+ research-backed metrics for tool correctness, task completion, faithfulness, and hallucination. ([Source Code](https://github.com))

* [Promptfoo](https://promptfoo.dev) - Open-source CLI and library for evaluating, regression-testing, and red-teaming LLM prompts, multi-turn agents, and tool-calling accuracy side-by-side. ([Source Code](https://github.com))

* [Inspect AI (UK AISI)](https://aisi.org.uk) - Open-source framework created by the UK AI Safety Institute for evaluating large language models and multi-step tool-using agents across custom sandboxes and scorers. ([Source Code](https://github.com))

* [OpenAI Evals](https://github.com) - Open-source framework for evaluating LLMs and LLM systems with an open registry of benchmarks and custom model-graded evaluation templates.

* [EleutherAI lm-evaluation-harness](https://github.com) - Unified open-source framework to test generative language models across hundreds of academic and reasoning evaluation tasks.

* [Lighteval (Hugging Face)](https://github.com) - Lightweight, all-in-one open-source evaluation suite for benchmarking LLMs locally or on clusters with custom metric definitions.

* [Giskard](https://giskard.ai) - Open-source testing and quality assurance framework for AI agents and RAG systems, automatically scanning for hallucinations, prompt injections, and robustness issues. ([Source Code](https://github.com))

* [Agenta](https://agenta.ai) - Open-source LLMOps platform featuring prompt playgrounds, human-in-the-loop annotation, LLM-as-a-Judge evaluators, and side-by-side experiment comparison. ([Source Code](https://github.com))

* [AutoEval / OpenEvals (LangChain)](https://github.com) - Open-source collection of pre-built evaluators for scoring agent trajectories, tool calls, conciseness, and correctness.



### Agent Tracing, Telemetry & Observability Platforms with Evals



* [Arize Phoenix](https://arize.com) - Open-source AI observability and evaluation platform built on OpenTelemetry for tracing multi-step agent trajectories, spans, and running automated LLM evals. ([Source Code](https://github.com))

* [Comet Opik](https://comet.com) - Open-source LLM and agent evaluation and tracing platform enabling nested trace inspection, dataset management, and automated CI/CD evaluation pipelines. ([Source Code](https://github.com))

* [Langfuse](https://langfuse.com) - Open-source LLM engineering platform providing nested agent trace visualization, prompt versioning, user feedback collection, and model-based evaluation scoring. ([Source Code](https://github.com))

* [OpenLIT](https://openlit.io) - OpenTelemetry-native LLM and AI agent observability stack capturing traces, token costs, GPU metrics, and hallucination/guardrail evaluations. ([Source Code](https://github.com))

* [Traceloop OpenLLMetry](https://traceloop.com) - Set of open-source OpenTelemetry extensions giving instant end-to-end visibility into LangChain, CrewAI, AutoGen, and vector DB agent executions. ([Source Code](https://github.com))

* [Lunary](https://lunary.ai) - Open-source observability, prompt management, and evaluation toolkit for production AI agents and chatbots. ([Source Code](https://github.com))

* [Helicone](https://helicone.ai) - Open-source LLM observability gateway logging requests, latency, costs, and custom evaluation scores with minimal proxy integration. ([Source Code](https://github.com))



### RAG, Groundedness & Retrieval Evaluation Libraries



* [Ragas](https://ragas.io) - Leading open-source evaluation framework for Retrieval-Augmented Generation (RAG) and agentic retrieval pipelines measuring faithfulness, answer relevancy, and context recall. ([Source Code](https://github.com))

* [TruLens](https://trulens.org) - Open-source software for systematically evaluating and tracking LLM and agent applications using Feedback Functions for groundedness, context relevance, and harmlessness. ([Source Code](https://github.com))

* [Continuous Eval](https://github.com) - Open-source data-centric evaluation pipeline for modular RAG and multi-step agent systems combining deterministic, semantic, and LLM-based metrics.

* [RAGChecker](https://github.com) - Open-source fine-grained diagnostic framework from Amazon Science for evaluating both retrieval and generation modules in RAG agents.



### AI Red-Teaming, Safety, Hallucination & Guardrail Testing



* [Garak (NVIDIA)](https://garak.ai) - Open-source LLM vulnerability scanner and red-teaming probe suite testing models and agents for prompt injection, data leakage, jailbreaks, and toxicity. ([Source Code](https://github.com))

* [PyRIT (Microsoft)](https://github.com) - Python Risk Identification Tool for generative AI, an open-source automation framework for red-teaming AI agents and multi-turn conversational systems.

* [NeMo Guardrails](https://github.com) - Open-source toolkit by NVIDIA for adding and testing programmable topical, safety, fact-checking, and jailbreak guardrails on LLM agents.

* [Guardrails AI](https://guardrailsai.com) - Open-source Python framework for validating structured outputs, detecting PII/hallucinations, and enforcing reliability contracts on agent responses. ([Source Code](https://github.com))

* [CyberSecEval (Meta Purple Llama)](https://github.com) - Open-source benchmark suite evaluating LLM and agent cybersecurity risks, insecure code generation, and prompt injection susceptibility.



### Open-Source Agent Benchmark Suites & Harnesses



* [SWE-bench](https://swebench.com) - Standard open-source benchmark evaluating autonomous coding agents on real-world GitHub issues and pull requests across popular Python repositories. ([Source Code](https://github.com))

* [OSWorld](https://github.io) - Open-source scalable real-computer environment for benchmarking multimodal GUI and computer-use agents across Ubuntu, Windows, and macOS tasks. ([Source Code](https://github.com))

* [WebArena](https://webarena.dev) - Realistic, self-hosted web environment benchmark for evaluating autonomous web-browsing agents across e-commerce, forums, GitLab, and CMS tasks. ([Source Code](https://github.com))

* [Tau-bench (τ-bench)](https://github.com) - Benchmark emulating dynamic conversations between a user and a tool-augmented agent governed by domain-specific policy rules (retail, airline).

* [GAIA Benchmark](https://huggingface.co) - Benchmark for General AI Assistants evaluating real-world questions requiring multi-step reasoning, web browsing, and tool-use proficiency.

* [AgentBench](https://github.com) - Comprehensive multi-dimensional benchmark evaluating LLMs as agents across operating systems, databases, knowledge graphs, web shopping, and games.

* [Berkeley Function Calling Leaderboard (BFCL)](https://berkeley.edu) - Open-source benchmark and evaluation dataset specifically measuring LLM tool-calling and parallel function execution accuracy. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The LLM observability and AI agent evaluation market is valued at roughly **$2.69B–$3.31B in 2026** (up from ~$1.97B–$2.71B in 2025) and is projected to reach **$9.26B by 2030** (~36% CAGR). The sector is **highly fragmented**, with AI-native evaluation startups, traditional APM giants, and cloud/MLOps platforms competing across tracing, automated evals, and guardrails—though strategic M&A consolidation is beginning to accelerate.

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Databricks Mosaic AI Agent Evaluation](https://databricks.com) | Enterprise evaluation framework integrated into Databricks MLflow and Unity Catalog offering proprietary AI judges, human review apps, and root-cause quality diagnostics. | Starts at **$0.07/DBU** (Foundation Model Serving) to **$0.40–$0.55+/DBU** (interactive ML/fine-tuning) | **Free Edition** (forever, no credit card): limited notebook, Spark, and lightweight data science quotas; cloud trials rely on AWS/Azure/GCP credits | **$190B valuation** ($7B ARR) |
| [LangSmith](https://langchain.com) | Unified DevOps platform for LangChain and custom agents featuring trace debugging, online/offline evaluation datasets, annotation queues, and prompt testing. | **Plus:** **$39/seat/month** (includes 10,000 base traces/mo; overages $2.50/1k base traces) | **Developer Plan** (forever): **1 seat**, **5,000 base traces/month**, **14-day** trace retention | **$3B valuation** (LangChain Series C) |
| [Braintrust](https://braintrust.dev) | End-to-end AI evaluation, prompt playground, and observability platform enabling teams to score agent traces, manage golden datasets, and gate CI/CD deployments. | **Pro:** **$249/month** (includes 5 GB data, 50,000 scores/mo, $100 gateway credits) | **Starter Plan** (forever): **1 GB/month** processed data, **10,000 scores/month**, **14-day** retention, **$10/month** gateway credits, 1 human-review scorer/project | **$800M valuation** (Series B) |
