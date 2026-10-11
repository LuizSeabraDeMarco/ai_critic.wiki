# AI Critic Wiki

**Task-aware auditing for machine learning models.**

Welcome to the official documentation of **AI Critic**, a Python library designed to evaluate machine learning models across multiple dimensions beyond predictive performance.

AI Critic helps developers and ML practitioners investigate not only how well a model performs, but also how it behaves under challenging conditions, whether its predictions are reliable, and what potential issues may affect its deployment.

## What is AI Critic?

Traditional model evaluation often focuses on metrics such as accuracy, precision, recall, and F1-score. While these metrics are essential, they do not provide a complete picture of a model's behavior.

AI Critic extends the evaluation process through a multi-dimensional auditing approach covering:

- **Performance:** Evaluate predictive quality using task-relevant metrics.
- **Robustness:** Investigate how models respond to noise, feature dropout, and outliers.
- **Explainability:** Analyze feature importance and the concentration of model decisions.
- **Calibration:** Assess the reliability of predicted probabilities.
- **Data Quality:** Identify potential issues such as missing values, duplicates, constant features, and data leakage risks.
- **Fairness:** Examine differences in model performance across categorical groups.
- **Complexity:** Measure structural characteristics and inference latency.

The objective is to make model evaluation more comprehensive, interpretable, and useful for engineering decisions.

## Installation

Install AI Critic from PyPI:

```bash
pip install ai-critic
```

## Quick Start

The exact API depends on the installed version and the evaluation workflow you choose.

Start by checking the installed version and exploring the package's available interfaces:

```python
import ai_critic

print(ai_critic.__version__)
print(dir(ai_critic))
```

For available classes, parameters, and supported evaluation workflows, consult the package's [[README](https://github.com/LuizSeabraDeMarco/ai_critic#readme)](https://github.com/LuizSeabraDeMarco/ai_critic#readme) and the examples provided in the repository.

## Documentation

Use the following sections as the documentation grows:

- **Getting Started:** Installation, requirements, and initial setup.
- **Core Concepts:** Understanding the auditing dimensions.
- **Evaluation Metrics:** Supported metrics and how to interpret them.
- **Robustness Testing:** Understanding perturbation-based evaluation.
- **Explainability and Calibration:** Interpreting model behavior and probability reliability.
- **Fairness and Data Quality:** Identifying potential risks and limitations.
- **Complexity Analysis:** Understanding model structure and inference performance.
- **Examples:** Practical workflows for evaluating machine learning models.
- **Limitations:** Understanding what audit results can and cannot establish.

## Design Philosophy

AI Critic is built around a simple principle:

> A model should be evaluated by more than its predictive score.

A useful audit should help practitioners understand model behavior, identify potential weaknesses, and make better-informed decisions about testing and deployment.

AI Critic is an evaluation and diagnostic tool. Its findings should be interpreted in context and do not, by themselves, establish that a model is safe, fair, or ready for production.

## Project Links

- [[GitHub Repository](https://github.com/LuizSeabraDeMarco/ai_critic)](https://github.com/LuizSeabraDeMarco/ai_critic)
- [[PyPI Package](https://pypi.org/project/ai-critic/)](https://pypi.org/project/ai-critic/)

## Contributing

Contributions, bug reports, feature suggestions, and technical discussions are welcome through the project's GitHub repository.

Before contributing, review the existing implementation, open issues, and project guidelines.