# How Good Are the Tests in HumanEval-X? (Java Evaluation)

An automated evaluation tool for measuring the quality of Java test suites in the [HumanEval-X](https://huggingface.co/datasets/zai-org/humaneval-x) benchmark using **Mutation Testing (PIT)**, **Code Coverage (JaCoCo)**, and additional quality metrics.

## Repository Structure

### Source Code (`src/`)
> **TODO (Stage 2):** Update packages and main classes once the Maven/Gradle project is implemented.

| Package / Module | What is it |
| :--- | :--- |
| `TODO` | JSONL loader & Java source/test generator |
| `TODO` | Evaluation runner (JaCoCo, PIT, 3rd metric) |
| `TODO` | Report & CSV/JSON output generator |

### Project Paths

| Path | What is it |
| :--- | :--- |
| `data/` | HumanEval-X Java dataset (`humaneval.jsonl`) |
| `src/` | Evaluation tool source code and build configuration |
| `results/` | Generated evaluation outputs (CSV/JSON tables and charts) |
| `deliverables/` | Written report (PDF), 5-slide presentation, and narrated video/link |
| `docs/` | Project instructions and checklist |
| `README.md` | Setup instructions, dependencies, and reproduction steps |

## Prerequisites & Dependencies

* **Java:** `TODO` *(e.g., JDK 17+)*
* **Build Tool:** `TODO` *(Maven / Gradle + version)*
* **Testing & Analysis:** JUnit 5, JaCoCo, PIT
* **Additional Libraries:** `TODO` *(e.g., Jackson/Gson for JSONL parsing)*

## Setup & Reproduction

Run the entire evaluation pipeline end-to-end with a single command:

```bash
# TODO (Stage 2): Replace with the single end-to-end command
