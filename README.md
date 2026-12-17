# Awesome LLM Agent Trajectory Analysis: Failure Attribution, Enhancement, Self-Evolving, Optimization, Repair, Debugging

<div align="center">
  <img src="assets/cover.png" alt="Awesome LLM Agent Trajectory Analysis Cover" width="850"/>
</div>

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
[![Survey PDF](https://img.shields.io/badge/Survey-PDF-blue)](./LLMAgentTraceAnalysisSurvey.pdf)
[![Hugging Face Dataset](https://img.shields.io/badge/Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/RobinChen2001/A-Survey-for-LLM-Agent-Trajectory-Analysis)
[![IEEE TSE 2026](https://img.shields.io/badge/IEEE%20TSE-2026-00629B?logo=ieee)](https://ieeexplore.ieee.org/abstract/document/11626967)

A curated repository for **LLM Agent Trajectory Analysis**, based on the survey:
**A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement** ([IEEE Transactions on Software Engineering (TSE), 2026](https://ieeexplore.ieee.org/abstract/document/11626967)).

🔥🔥 Our paper is now published in **IEEE Transactions on Software Engineering (TSE 2026)**! Check out ["A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement"](https://ieeexplore.ieee.org/abstract/document/11626967) on [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11626967), [ResearchGate](https://www.researchgate.net/publication/401193207_A_Survey_for_LLM_Agent_Trajectory_Analysis_From_Failure_Attribution_to_Enhancement), [GitHub](./LLMAgentTraceAnalysisSurvey.pdf), or [Hugging Face](https://huggingface.co/datasets/RobinChen2001/A-Survey-for-LLM-Agent-Trajectory-Analysis).

This repository targets key search topics in this area, including **LLM agent failure attribution**, **trajectory-based debugging**, **root cause analysis**, **agent repair**, and **enhancement/optimization of LLM agent systems**.

This repo organizes the field along five dimensions:
1. Failure Taxonomy
2. Failure Attribution
3. System Enhancement and Optimization
4. Trajectory Monitoring and Analysis Tools
5. Datasets and Benchmarks

## Contact

For questions, suggestions, or collaboration opportunities, please feel free to reach out:

**Junjie Wang**  
📧 Email:  [junjie@iscas.ac.cn](mailto:junjie@iscas.ac.cn)

**Mengzhuo Chen**  
📧 Email:  [chenmengzhuo2023@iscas.ac.cn](mailto:chenmengzhuo2023@iscas.ac.cn)

## Table of Contents

- [Why This Topic](#why-this-topic)
- [Keywords / Search Terms](#keywords--search-terms)
- [Survey at a Glance](#survey-at-a-glance)
- [Paper Collection Protocol](#paper-collection-protocol)
- [Awesome Paper List](#awesome-paper-list)
  - [Failure Taxonomy](#failure-taxonomy)
  - [Failure Attribution Methods for LLM Agents](#failure-attribution-methods-for-llm-agents)
  - [Enhancement, Optimization, and Repair](#enhancement-optimization-and-repair)
  - [Trajectory Monitoring, Debugging, and Analysis Tools](#trajectory-monitoring-debugging-and-analysis-tools)
  - [Datasets and Benchmarks for Failure Attribution and Repair](#datasets-and-benchmarks-for-failure-attribution-and-repair)
  - [Others and Empirical Studies](#others-and-empirical-studies)
- [Open Challenges](#open-challenges)
- [How to Contribute](#how-to-contribute)
- [Citation](#citation)
- [Contact](#contact)
- [License](#license)

## Why This Topic

LLM-based agent systems increasingly behave like a new software paradigm. Their failures are often not deterministic code bugs, but are embedded in long, language-heavy, multi-step trajectories (reasoning, communication, tool use, environment feedback). This makes trajectory analysis the core path for:
- Diagnosing failures
- Attributing root causes
- Guiding system-level fixes and optimization

## Keywords / Search Terms

`LLM agent failure attribution`, `failure attribution`, `agent failure analysis`, `trajectory analysis`, `trajectory-based debugging`, `root cause analysis`, `agent repair`, `enhancement optimization`, `LLM agent optimization`, `agent debugging`, `AgentOps`, `LLM multi-agent systems`

## Survey at a Glance

- Time window covered: early 2025 to **April 2026**
- Total collected papers: **55**
- Core technical focus:
  - Failure attribution (22 papers)
  - Enhancement/optimization (14 papers)
- Supporting foundations:
  - Failure taxonomy (9 papers)
  - Monitoring/analysis tools (7 papers)
  - Benchmarks/datasets (10 papers)

Key observations from the survey:
- Attribution methods have evolved from prompting-based inspection to causal inference, specialized tracer models, and intervention-driven runtime analysis.
- Step-level attribution remains challenging (around 40% in common benchmark settings).
- Benchmark diversity and observability are still bottlenecks.

## Paper Collection Protocol

The survey uses:
- Automated search on ACM DL, IEEE Xplore, arXiv, DBLP
- Manual search in major SE/AI venues
- Backward snowballing
- Inclusion/exclusion criteria + quality checklist

From 1,652 initially retrieved papers, 55 were retained for final analysis.

## Awesome Paper List

### Failure Taxonomy

- TRAIL: Trace Reasoning and Agentic Issue Localization <a href="https://arxiv.org/abs/2505.08638" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://github.com/patronus-ai/trail-benchmark" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Aegis: Taxonomy and Optimizations for Overcoming Agent-environment Failures in LLM Agents <a href="https://arxiv.org/abs/2508.19504" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Exploring Autonomous Agents: A Closer Look at Why They Fail When Completing Tasks <a href="https://arxiv.org/abs/2508.13143" target="_blank"><img src="https://img.shields.io/badge/ASE_2025-blue" alt="ASE 2025 Badge"></a>
- Where LLM Agents Fail and How They Can Learn From Failures <a href="https://arxiv.org/abs/2509.25370" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://github.com/ulab-uiuc/AgentDebug" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Why Do Multi-Agent LLM Systems Fail? <a href="https://arxiv.org/abs/2503.13657" target="_blank"><img src="https://img.shields.io/badge/ICLR_Workshop_2025-blue" alt="ICLR Workshop 2025 Badge"></a> <a href="https://github.com/multi-agent-systems-failure-taxonomy/MAST" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- How Do LLMs Fail In Agentic Scenarios? A Qualitative Analysis of Success and Failure Scenarios of Various LLMs in Agentic Simulations <a href="https://arxiv.org/abs/2512.07497" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_2025-blue" alt="NeurIPS 2025 Badge"></a>
- AgentRx: Diagnosing AI Agent Failures from Execution Trajectories <a href="https://arxiv.org/abs/2602.02475" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Demystifying the Lifecycle of Failures in Platform-Orchestrated Agentic Workflows <a href="https://arxiv.org/abs/2509.23735v2" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- AgentEval: DAG-Structured Step-Level Evaluation for Agentic Workflows with Error Propagation Tracking <a href="https://arxiv.org/abs/2604.23581" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy <a href="https://arxiv.org/abs/2606.24177" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/AutoResearch-Factory/Agon" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>

### Failure Attribution Methods for LLM Agents

#### Pattern Analysis-Based

- Who is Introducing the Failure? Automatically Attributing Failures of Multi-Agent Systems via Spectrum Analysis (FAMAS) <a href="https://arxiv.org/abs/2509.13782" target="_blank"><img src="https://img.shields.io/badge/ESEC%2FFSE_2026-blue" alt="ESEC/FSE 2026 Badge"></a>
- Traceability and Accountability in Role-Specialized Multi-Agent LLM Pipelines <a href="https://arxiv.org/abs/2510.07614" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://sites.google.com/view/mas-gain2025/home" target="_blank"><img src="https://img.shields.io/badge/Dataset-Page-0A66C2" alt="Dataset Page Badge"></a>
- CORRECT: Condensed eRror Recognition via Knowledge Transfer in Multi-Agent Systems <a href="https://arxiv.org/abs/2509.24088" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Scope Delineation Before Localization (SDBL) <a href="https://arxiv.org/abs/2512.15374" target="_blank"><img src="https://img.shields.io/badge/AAAI_2026-blue" alt="AAAI 2026 Badge"></a> <a href="https://github.com/JarvisPei/SCOPE" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- AgentEval: DAG-Structured Step-Level Evaluation for Agentic Workflows with Error Propagation Tracking <a href="https://arxiv.org/abs/2604.23581" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- ProMAS: Proactive Error Forecasting for Multi-Agent Systems Using Markov Transition Dynamics <a href="https://arxiv.org/abs/2603.20260" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>

#### LLM Reasoning-Based

- Which Agent Causes Task Failures and When? <a href="https://arxiv.org/abs/2505.00212" target="_blank"><img src="https://img.shields.io/badge/ICML_2025-blue" alt="ICML 2025 Badge"></a> <a href="https://github.com/ag2ai/Agents_Failure_Attribution" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Where Did It All Go Wrong? A Hierarchical Look into Multi-Agent Error Attribution (ECHO) <a href="https://arxiv.org/abs/2510.04886" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_2025-blue" alt="NeurIPS 2025 Badge"></a>
- RAFFLES: Reasoning-based Attribution of Faults for LLM Systems <a href="https://arxiv.org/abs/2509.06822" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_Workshop_2025-blue" alt="NeurIPS Workshop 2025 Badge"></a>
- Automatic Failure Attribution and Critical Step Prediction based on Causal Inference (CDC-MAS) <a href="https://arxiv.org/abs/2509.08682" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Abduct, Act, Predict: Scaffolding Causal Inference for Automated Failure Attribution in Multi-Agent Systems <a href="https://arxiv.org/abs/2509.10401" target="_blank"><img src="https://img.shields.io/badge/NeurIPS_2025-blue" alt="NeurIPS 2025 Badge"></a> <a href="https://github.com/ResearAI/A2P" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- From Flat Logs to Causal Graphs: Hierarchical Failure Attribution for LLM-based Multi-Agent Systems <a href="https://arxiv.org/abs/2602.23701" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- AgentRx: Diagnosing AI Agent Failures from Execution Trajectories <a href="https://arxiv.org/abs/2602.02475" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- CodeTracer: Towards Traceable Agent States for Failure Attribution <a href="https://arxiv.org/abs/2604.11641" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- ERRORPROBE: Towards Self-Improving Error Diagnosis in Multi-Agent Systems <a href="https://arxiv.org/abs/2604.17658" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- LongRCA Bench: Diagnosing Responsible Roles and Root Causes in Long-Horizon Agent Failures <a href="https://arxiv.org/abs/2608.15242" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- SearchAuditor: Auditing and Attributing Failures in Long-Horizon Search Agents <a href="https://arxiv.org/abs/2608.05212" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- TrajAudit: Automated Failure Diagnosis for Agentic Coding Systems <a href="https://arxiv.org/abs/2605.26563" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- TRAJDEBUG: Tracing Error Lifecycle to Identify Critical Failures in Long-Horizon Agent Trajectories <a href="https://arxiv.org/abs/2608.06346" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>

#### Model Fine-Tuning-Based

- AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems? <a href="https://arxiv.org/abs/2509.03312" target="_blank"><img src="https://img.shields.io/badge/ICLR_2026-blue" alt="ICLR 2026 Badge"></a> <a href="https://github.com/bingreeky/AgenTracer" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- GraphTracer: Graph-Guided Failure Tracing in LLM Agents <a href="https://arxiv.org/abs/2510.10581" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Aegis: Automated Error Generation and Attribution for Multi-Agent Systems <a href="https://arxiv.org/abs/2509.14295" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>

#### Dynamic Runtime-Based

- DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems <a href="https://arxiv.org/abs/2512.06749" target="_blank"><img src="https://img.shields.io/badge/ICLR_2026-blue" alt="ICLR 2026 Badge"></a> <a href="https://mbjinx.github.io/DoVer_Web/" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- AgentDebug (Where LLM Agents Fail and How They can Learn From Failures) <a href="https://arxiv.org/abs/2509.25370" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://github.com/ulab-uiuc/AgentDebug" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- TraceElephant: Seeing the Whole Elephant for Failure Attribution in LLM-based Multi-Agent Systems <a href="https://arxiv.org/abs/2604.22708" target="_blank"><img src="https://img.shields.io/badge/ACL_2026-blue" alt="ACL 2026 Badge"></a> <a href="https://github.com/TraceElephant/TraceElephant" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Demystifying the Lifecycle of Failures in Platform-Orchestrated Agentic Workflows <a href="https://arxiv.org/abs/2509.23735v2" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>

### Enhancement, Optimization, and Repair

#### Structural and Workflow Optimization

- Aegis: Taxonomy and Optimizations for Overcoming Agent-Environment Failures in LLM Agents <a href="https://arxiv.org/abs/2508.19504" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Maestro: Joint Graph & Config Optimization for Reliable AI Agents <a href="https://arxiv.org/abs/2509.04642" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Failure-Driven Workflow Refinement (CE-Graph) <a href="https://arxiv.org/abs/2510.10035" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Instruction-Level Weight Shaping (ILWS) <a href="https://arxiv.org/abs/2509.00251" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>

#### Agent Internal Optimization

- SCOPE: Prompt Evolution for Enhancing Agent Effectiveness <a href="https://arxiv.org/abs/2512.15374" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://github.com/JarvisPei/SCOPE" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- AgentDevel: Reframing Self-Evolving LLM Agents as Release Engineering <a href="https://arxiv.org/abs/2601.04620" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- ReCreate: Reasoning and Creating Domain Agents Driven by Experience <a href="https://arxiv.org/abs/2601.11100" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/zz-haooo/ReCreate" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- SEAlign: Alignment Training for Software Engineering Agent <img src="https://img.shields.io/badge/ICSE_2026-blue" alt="ICSE 2026 Badge">
- Trajectory-Informed Memory Generation for Self-Improving Agent Systems <a href="https://arxiv.org/abs/2603.10600" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Trace2Skill: Distill Trajectory-Local Lessons into Transferable Agent Skills <a href="https://arxiv.org/abs/2603.25158" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction (MixUA) <a href="https://arxiv.org/abs/2611.10439" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>

#### Runtime and Supervisory Optimization

- Improving the Efficiency of LLM Agent Systems through Trajectory Reduction (AgentDiet) <a href="https://arxiv.org/abs/2509.23586" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems (SUPERVISOR AGENT) <a href="https://arxiv.org/abs/2510.26585" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Wink: Recovering from Misbehaviors in Coding Agents <a href="https://arxiv.org/abs/2602.17037" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Process-Centric Analysis of Agentic Software Systems <img src="https://img.shields.io/badge/OOPSLA_2026-blue" alt="OOPSLA 2026 Badge">
- Steer, Don't Solve: Training Small Critic Models for Large Code Agents <a href="https://arxiv.org/abs/2606.21811" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/shubhamrgandhi/critic-training" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>

### Trajectory Monitoring, Debugging, and Analysis Tools

#### System-Level Monitoring and Passive Diagnosis

- AgentSight: System-Level Observability for AI Agents using eBPF <a href="https://dl.acm.org/doi/10.1145/3766882.3767169" target="_blank"><img src="https://img.shields.io/badge/Workshop_2025-blue" alt="Workshop 2025 Badge"></a> <a href="https://github.com/eunomia-bpf/agentsight" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Taming Uncertainty via Automation: Observing, Analyzing, and Optimizing Agentic AI Systems <a href="https://arxiv.org/abs/2507.11277" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- AgentDiagnose: An Open Toolkit for Diagnosing LLM Agent Trajectories <a href="https://aclanthology.org/2025.emnlp-demos.15/" target="_blank"><img src="https://img.shields.io/badge/EMNLP_2025-blue" alt="EMNLP 2025 Badge"></a> <a href="https://github.com/oootttyyy/AgentDiagnose" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Agent Trajectory Explorer: Visualizing and Providing Feedback on Agent Trajectories <a href="https://doi.org/10.1609/aaai.v39i28.35350" target="_blank"><img src="https://img.shields.io/badge/AAAI_2025-blue" alt="AAAI 2025 Badge"></a>

#### Interactive Analysis and Active Debugging

- Interactive Debugging and Steering of Multi-Agent AI Systems (AGDebugger) <a href="https://doi.org/10.1145/3706598.3713581" target="_blank"><img src="https://img.shields.io/badge/CHI_2025-blue" alt="CHI 2025 Badge"></a> <a href="https://github.com/microsoft/agdebugger" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- XAgen: An Explainability Tool for Identifying and Correcting Failures in Multi-Agent Workflows <a href="https://arxiv.org/abs/2512.17896" target="_blank"><img src="https://img.shields.io/badge/CHI_2025-blue" alt="CHI 2025 Badge"></a>
- DiLLS: Interactive Diagnosis of LLM-based Multi-agent Systems via Layered Summary of Agent Behaviors <a href="https://arxiv.org/abs/2602.05446" target="_blank"><img src="https://img.shields.io/badge/CHI_2026-blue" alt="CHI 2026 Badge"></a>
- onPanda: Efficient Annotation of On-Policy Alignment Data for LLMs and Agents via Token-Level Correction <a href="https://arxiv.org/abs/2609.24983" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/on-panda/on-panda" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a> <a href="https://on-panda.github.io/agent-trajectory-annotation" target="_blank"><img src="https://img.shields.io/badge/Project-Page-0A66C2" alt="Project Page Badge"></a>

### Datasets and Benchmarks for Failure Attribution and Repair

#### Production Web-Agent Trajectory Benchmarks

- ClawBench: A Benchmark for Real-World Web Agent Tasks <a href="https://arxiv.org/abs/2604.08523" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/TIGER-AI-Lab/ClawBench" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a> <a href="https://claw-bench.com/" target="_blank"><img src="https://img.shields.io/badge/Project-Page-0A66C2" alt="Project Page Badge"></a>: 283 real-world web tasks across 163 websites, with replay video, screenshots, HTTP traffic, browser actions, and agent messages. This provides complementary multi-layer trajectories for studying web-agent failures and process quality; it is not a failure-attribution method itself.

#### Process and Span-Level Error Localization

- AgentProcessBench: Diagnosing Step-Level Process Quality in Tool-Using Agents <a href="https://arxiv.org/abs/2603.14465" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/RUCBM/AgentProcessBench" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>: 1,000 tool-augmented agent trajectories with 8,509 human-labeled step annotations for step-level process quality diagnosis.

- CodeTracer / CodeTraceBench: Towards Traceable Agent States <a href="https://arxiv.org/abs/2604.11641" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://huggingface.co/datasets/NJU-LINK/CodeTraceBench" target="_blank"><img src="https://img.shields.io/badge/HuggingFace-Dataset-yellow" alt="Hugging Face Dataset Badge"></a>: 4,316 coding-agent trajectories with human-verified stage- and step-level annotations for failure localization.

- TELBench / DRIFT: Where Do Deep-Research Agents Go Wrong? Span-Level Error Localization in Agent Trajectories <a href="https://arxiv.org/abs/2606.02060" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/NJU-LINK/DRIFT" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a> <a href="https://huggingface.co/datasets/NJU-LINK/TELBench" target="_blank"><img src="https://img.shields.io/badge/HuggingFace-Dataset-yellow" alt="Hugging Face Dataset Badge"></a>: 1,000 expert-verified deep-research trajectories with semantic spans and harmful error-span annotations.

#### Context Retrieval Benchmarks

- ContextBench: A Benchmark for Context Retrieval in Coding Agents <a href="https://arxiv.org/abs/2602.05892" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/EuniAI/ContextBench" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>: 1,136 issue-resolution tasks across 66 repositories and 8 programming languages, with 4,548 files, 23,116 blocks, and 522,115 lines of human-verified gold contexts.

#### Real-World Failure Collection

- Who&When <a href="https://arxiv.org/abs/2505.00212" target="_blank"><img src="https://img.shields.io/badge/ICML_2025-blue" alt="ICML 2025 Badge"></a> <a href="https://github.com/ag2ai/Agents_Failure_Attribution" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>: 127 trajectories
- TRAIL <a href="https://arxiv.org/abs/2505.08638" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://github.com/patronus-ai/trail-benchmark" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>: 148 trajectories
- AgentErrorBench <a href="https://arxiv.org/abs/2509.25370" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a> <a href="https://github.com/ulab-uiuc/AgentDebug" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>: 200 trajectories
- TraceElephant <a href="https://arxiv.org/abs/2604.22708" target="_blank"><img src="https://img.shields.io/badge/ACL_2026-blue" alt="ACL 2026 Badge"></a> <a href="https://github.com/TraceElephant/TraceElephant" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>: 220 trajectories, full observability + reproducible environment
- ClawBench: Can AI Agents Complete Everyday Online Tasks? <a href="https://arxiv.org/abs/2604.08523" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/TIGER-AI-Lab/ClawBench" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a> <a href="https://huggingface.co/datasets/NAIL-Group/ClawBenchV1Trace" target="_blank"><img src="https://img.shields.io/badge/HuggingFace-Dataset-yellow" alt="Hugging Face Dataset Badge"></a>: 153 live-website tasks with five-layer trajectory bundles covering video, screenshots, HTTP traffic, browser actions, and agent messages
- Demystifying the Lifecycle of Failures in Platform-Orchestrated Agentic Workflows <a href="https://arxiv.org/abs/2509.23735v2" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>: 307 trajectories, lifecycle-level annotation + repair strategy
- AgentRx <a href="https://arxiv.org/abs/2602.02475" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>: first unrecoverable failure step annotation
- CodeTraceBench <a href="https://arxiv.org/abs/2604.11641" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>: software-engineering agent traces for debugging and patching
- MP-Bench <a href="https://arxiv.org/abs/2603.25001" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>: multi-perspective attribution with failure reason and ideal action annotations
- SciΠvot <a href="https://arxiv.org/abs/2610.21082" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/AutoResearch-Factory/SciPIvot" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a> <a href="https://huggingface.co/datasets/sun1245/SciPIvot" target="_blank"><img src="https://img.shields.io/badge/HuggingFace-Dataset-yellow" alt="Hugging Face Dataset Badge"></a>: 248 decision points where senior researchers corrected LLM agents, from six months of real research on 26 projects in six fields

#### Synthetic Data via Error Injection

- Aegis <a href="https://arxiv.org/abs/2509.14295" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>: 9,533 trajectories
- CORRECT-Error <a href="https://arxiv.org/abs/2509.24088" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>: 2,000+ trajectories

### Others and Empirical Studies

- Understanding Software Engineering Agents: A Study of Thought-Action-Result Trajectories <a href="https://arxiv.org/abs/2506.18824" target="_blank"><img src="https://img.shields.io/badge/ASE_2025-blue" alt="ASE 2025 Badge"></a>
- MAESTRO: Multi-Agent Evaluation Suite for Testing, Reliability, and Observability <a href="https://arxiv.org/abs/2601.00481" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://github.com/sands-lab/maestro" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Trajectory Guard — A Lightweight, Sequence-Aware Model for Real-Time Anomaly Detection in Agentic AI <a href="https://arxiv.org/abs/2601.00516" target="_blank"><img src="https://img.shields.io/badge/AAAI_Workshop_2026-blue" alt="AAAI Workshop 2026 Badge"></a>
- From Features to Actions: Explainability in Traditional and Agentic AI Systems <a href="https://arxiv.org/abs/2602.06841" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a> <a href="https://vectorinstitute.github.io/unified-xai-evaluation-framework/" target="_blank"><img src="https://img.shields.io/badge/GitHub-Repo-181717?logo=github" alt="GitHub Repo Badge"></a>
- Signals: Trajectory Sampling and Triage for Agentic Interactions <a href="https://arxiv.org/abs/2604.00356" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Beyond Final Code: A Process-Oriented Error Analysis of Software Development Agents in Real-World GitHub Scenarios <a href="https://arxiv.org/abs/2503.12374" target="_blank"><img src="https://img.shields.io/badge/arXiv_2025-red" alt="arXiv 2025 Badge"></a>
- Beyond Resolution Rates: Behavioral Drivers of Coding Agent Success and Failure <a href="https://arxiv.org/abs/2604.02547" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- The Long-Horizon Task Mirage? Diagnosing Where and Why Agentic Systems Break <a href="https://arxiv.org/abs/2604.11978" target="_blank"><img src="https://img.shields.io/badge/arXiv_2026-red" alt="arXiv 2026 Badge"></a>
- Evaluating Code Slop in Long-Horizon Coding Agents <a href="https://openreview.net/forum?id=VLgFkLRUfV" target="_blank"><img src="https://img.shields.io/badge/COLM_Workshop_2026-blue" alt="COLM Workshop 2026 Badge"></a>
- What Makes an LLM a Good Optimizer? A Trajectory Analysis of LLM-Guided Evolutionary Search <a href="https://arxiv.org/abs/2604.19440" target="_blank"><img src="https://img.shields.io/badge/ACL_2026_Findings-blue" alt="ACL 2026 Findings Badge"></a>
- Precise Records, Unstable Meanings: Measurement Validity and Unsupported Claims Derived from AI Agent Telemetry <a href="https://doi.org/10.5281/zenodo.21652317" target="_blank"><img src="https://img.shields.io/badge/Preprint_2026-red" alt="Preprint 2026 Badge"></a>

## Open Challenges

- Improve attribution accuracy through stronger causal modeling of trajectories.
- Move from attribution accuracy metrics to repair-utility and enhancement-oriented metrics.
- Build richer, larger, and more diverse full-observability benchmarks.
- Shift evaluation from binary success/failure to multi-dimensional capability assessment.
- Evolve from fragmented tools toward integrated AgentOps governance.
- Expand from controlled benchmarks to production and domain-specific settings (coding, GUI, web, embodied agents).
- Extend failure definitions beyond task completion to constraint fulfillment, alignment, and safety.

## How to Contribute

Contributions are welcome. You can help by:
- Adding new papers (2026+)
- Improving taxonomy/category mapping
- Adding benchmark metadata and reproducibility resources
- Fixing links and metadata errors

Please open a PR with:
- Paper title
- Link (arXiv/DOI/project)
- Venue and date
- Suggested category (one of the five dimensions)
- Short note (optional)

## Citation

```bibtex
@article{wang2026surveytrajectory,
  author={Wang, Junjie and Wang, Yawen and Chen, Mengzhuo and Xie, Xiaofei and Chen, Chunyang and Mu, Fangwen and Liu, Zhe and Wang, Qing},
  journal={IEEE Transactions on Software Engineering},
  title={A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement},
  year={2026},
  pages={1-23},
  doi={10.1109/TSE.2026.3717765},
  url={https://ieeexplore.ieee.org/abstract/document/11626967}
}
```

## License

This repository is released under the [MIT License](./LICENSE).
