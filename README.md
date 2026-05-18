# Large Language Models in Pavement Safety Analysis

This project evaluates the use of open-weight Large Language Models (LLMs) for identifying pavement-related crash factors from unstructured police crash narratives. The goal is to extract useful pavement safety information that may not be available in structured crash report fields.

## Overview

Police crash reports often include narrative descriptions written by officers. These narratives may contain important information about road surface conditions, vehicle behavior, weather, and crash causes. This project uses prompt-based LLM classification to detect pavement-related crash mechanisms from these narratives.

The study focuses on identifying the following categories:

- Hydroplaning
- Potholes
- Rough pavement
- Curve-related loss of control
- No explicit pavement issue

## Dataset

The analysis uses 24,854 real police crash narratives. Each narrative was manually labeled with pavement-related categories and then evaluated using multiple open-weight LLMs.

## Models Evaluated

The project compares several lightweight and open-weight language models, including:

- Qwen2.5-3B
- Qwen3-4B-Instruct
- Qwen7B
- Mistral-7B-Instruct
- Ministral-8B-Instruct
- Gemma-2B
- Gemma-7B
- Phi-3.5-Instruct
- Phi-4-Mini

## Methodology

Each crash narrative is passed to a structured prompt that asks the model to classify the narrative into one or more pavement-related categories. The models are used in a zero-shot setting, meaning no fine-tuning or additional training is performed.

The prompt is designed to make the model act like a multi-label classifier and return a fixed output format.

## Evaluation Metrics

The model predictions are compared with ground-truth labels using:

- Precision
- Recall
- F1-score

These metrics help evaluate how accurately each model identifies pavement-related crash causes.

## Key Findings

The results show that small, open-weight LLMs can effectively extract pavement-related safety indicators from crash narratives when guided by a clear structured prompt. Qwen3-4B achieved the strongest overall performance, especially for hydroplaning, potholes, and rough pavement categories.

## Applications

This framework can help transportation agencies:

- Extract pavement safety information from crash narratives
- Identify crashes related to hydroplaning, potholes, rough pavement, and curves
- Improve crash database quality
- Support pavement maintenance and safety improvement planning
- Reduce manual review effort for large crash datasets

## Keywords

Large Language Models, Pavement Safety, Crash Narratives, Prompt Engineering, Natural Language Processing, Open-Weight Models, Hydroplaning Detection
