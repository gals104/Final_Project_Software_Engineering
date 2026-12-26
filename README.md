# How Good Are the Tests in HumanEval-X? (Java Evaluation)

An automated evaluation tool for measuring the quality of Java test suites in the [HumanEval-X](https://huggingface.co/datasets/zai-org/humaneval-x) benchmark using **Mutation Testing (PIT)**, **Code Coverage (JaCoCo)**, and additional quality metrics.

## Repository Structure

```text
.
├── data/           # HumanEval-X Java dataset (humaneval.jsonl)
├── src/            # Evaluation tool source code and Maven/Gradle configuration
├── results/        # Generated evaluation outputs (CSV/JSON tables and charts)
├── deliverables/   # Written report (PDF), 5-slide presentation, and video/link
├── docs/           # Project instructions and checklist
└── README.md
