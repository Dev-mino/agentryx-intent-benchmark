# Agentryx: Agile PM-Dev Intent Classification Benchmark

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Dataset Size](https://img.shields.io/badge/Size-100_Prompts-success)](#)
[![Task](https://img.shields.io/badge/Task-Zero--Shot_Evaluation-orange)](#)

## Overview
The **Agentryx Agile Intent Classification Benchmark** is a domain-specific evaluation dataset designed to test the routing accuracy of Large Language Models (LLMs) and Multi-Agent Orchestrators. 

While generic NLP datasets excel at customer service routing, they fail to capture the highly technical vocabulary and overlapping operational contexts shared between **Software Developers** and **Project Managers (PMs)** in an agile environment. This dataset bridges that gap.

> **Note:** This dataset is intended as a **Zero-Shot Evaluation Benchmark**, not a fine-tuning corpus.

## Dataset Structure
The dataset comprises 100 hand-crafted prompts, perfectly balanced across 5 operational intents (20 queries each).

| Intent Class | Target Persona | Description | Example Prompt |
| :--- | :--- | :--- | :--- |
| `code` | Developer | Implementation, debugging, architecture. | *"Write a React component for the agent property listing dashboard."* |
| `doc` | PM / Lead Dev | Agile artifacts, PRDs, specifications. | *"Write a PRD for the new agent onboarding flow."* |
| `meeting` | PM | Summarization, action-item extraction. | *"Summarize the weekly engineering standup meeting."* |
| `estimation`| Cross-Functional| Resource, time, cost, or complexity math. | *"How long will it take to build the real-time chat feature?"* |
| `multi` | PM / Lead Dev | High-level orchestration and holistic planning. | *"Plan the complete project from requirements to deployment."* |

## Lexical Complexity & The "Persona Overlap" Problem
To ensure rigorous evaluation, the prompts are intentionally injected with industry-standard technical jargon (e.g., *"MERN stack," "WebSocket," "Tailwind CSS," "Jira," "Sprint Velocity"*). 

The benchmark challenges the routing logic to differentiate between structurally similar but contextually distinct requests. For example, the system must correctly identify that a query about "database schemas" routes to a Documentation Agent, whereas a query about a "MongoDB aggregation pipeline" routes to a Code Agent.

## Quick Start (Python)
You can easily load this dataset using Pandas for your own LLM evaluation pipelines:

```python
import pandas as pd

# Load the dataset
url = "[https://raw.githubusercontent.com/Dev-mino/agentryx-intent-benchmark/main/Agentryx_Intent_Dataset.csv](https://raw.githubusercontent.com/Dev-mino/agentryx-intent-benchmark/main/Agentryx_Intent_Dataset.csv)"
df = pd.read_csv(url)

# Display distribution
print(df['true_intent'].value_counts())

# Sample a test prompt
sample = df.sample(1).iloc[0]
print(f"Persona: {sample['Target_Persona']}")
print(f"Prompt: {sample['prompt']}")
print(f"Expected Intent: {sample['true_intent']}")