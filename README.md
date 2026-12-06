# Less Context, Similar Performance?
## Context-Window Reduction in LLM-Based Emotion Recognition in Conversation

### Project Overview

This repository contains the adapted implementation of PRC-Emo for Emotion Recognition in Conversation (ERC) under limited computational resources. The study investigates the impact of reducing the classification context window from five to two on emotion recognition performance and token consumption.

The implementation uses Qwen2.5-7B-Instruct for emotion classification and Qwen3-14B for supplementary knowledge extraction. The experiments were conducted on the IEMOCAP dataset using Google Colab.

### Repository Structure

| Folder | Description |
|---|---|
| PRC_Emo_Organized_Notebooks | Organized implementation notebooks covering environment setup, knowledge extraction, retrieval, preprocessing, model training, evaluation, token efficiency and statistical analysis. |
| scripts | Adapted Python scripts used throughout the implementation. |
| external_knowledge | Supplementary knowledge artifacts used during prompt construction, where redistribution is permitted. |
| results | Experimental results, performance metrics and statistical analysis. |

### Implementation Workflow

1. Environment setup and pretrained model preparation.
2. Speaker characteristics and emotion interpretation extraction.
3. Demonstration retrieval and data preprocessing.
4. Curriculum-based fine-tuning with context windows of five and two.
5. Model evaluation across four experimental configurations.
6. Token consumption analysis.
7. Statistical analysis using paired bootstrap confidence intervals.


### Requirements and Reproducibility

The implementation was developed using Python and Google Colab with PyTorch, Transformers, PEFT, BitsAndBytes, Sentence Transformers and FAISS.

The notebooks should be followed according to their numbered stages. Google Drive paths must be adjusted according to the user's environment.

The pretrained model weights, full training checkpoints and restricted dataset files are not included in this repository. Users must obtain the required models and datasets separately and regenerate any missing intermediate files using the provided implementation.

The notebooks retain saved experimental outputs. They were reorganized after experimentation and have not been rerun end to end in their reorganized form.

### Original Implementation

This work is based on:

*Do LLMs Feel? Teaching Emotion Recognition with Prompts, Retrieval, and Curriculum Learning.*

Original PRC-Emo repository:
https://github.com/LiXinran6/PRC-Emo

### Acknowledgments

This work was conducted as part of the Advanced Large Language Models course at the Lebanese American University (LAU).
