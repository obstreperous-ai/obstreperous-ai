# obstreperous-ai

> **Experimental Notice:** Repositories under this account are controlled experiments in agentic tooling and declarative orchestration, not maintained software projects. Issue generation, code implementation, assessment, and final review are conducted hands-off without manual editing or human sign-off. Nothing here is intended for production or personal use—particularly repositories exploring security-sensitive domains or cloud infrastructure.

## Method

This account is a sandbox investigating how far hands-off, issue-driven agentic workflows can maintain architectural coherence across non-trivial tasks. Separation of concerns is an integral principle of the workflow, applied once an initial concrete substrate exists—attempting to enforce it during the seed phase destabilises bootstrapping.

The human role is restricted to orchestration, issue assignment, and copy-paste relay between stages rather than authorship or manual code review:

1. **Seeding:** Meta-prompting (via Grok) to establish an initial repository skeleton and baseline seed issues.
2. **Decomposition:** Post-seed issue generation (via Claude from structured meta-prompts), breaking the direction of travel into discrete, tracked work items once the repository context is concrete.
3. **Execution:** Unsupervised agentic implementation across the issue queue to complete an iteration.
4. **Evaluative review:** Additional meta-prompting (via Grok) to synthesise role-scoped GitHub Copilot custom agent profiles under `.github/agents/` (UI, QA, security). This final phase functions as an evaluation experiment—testing whether a stronger model equipped with an appropriate specialist profile can critically reflect on and assess the strengths and gaps of a completed meta-prompted iteration.

Experiments are structured as **comparative grids** implementing the same problem across languages, frameworks, and agentic toolchains. Minor inconsistencies across sibling repositories—including variations in self-description and capitalisation—are intentionally left unedited as observed artifacts of the runs.

---

## Experimental Grids

### 1. AWS CDK Infrastructure Grid (`cdk-sleep`)
A 5×3 matrix testing declarative cloud infrastructure generation across all five AWS CDK languages and three agentic toolchains (GitHub Copilot, AWS Kiro, and Amazon Q Developer).

| Language | GitHub Copilot | AWS Kiro | Amazon Q Developer |
|---|---|---|---|
| **Python** | [cdk-sleep-py-copilot](https://github.com/obstreperous-ai/cdk-sleep-py-copilot) | [cdk-sleep-py-kiro](https://github.com/obstreperous-ai/cdk-sleep-py-kiro) | [cdk-sleep-py-qdev](https://github.com/obstreperous-ai/cdk-sleep-py-qdev) |
| **TypeScript** | [cdk-sleep-ts-copilot](https://github.com/obstreperous-ai/cdk-sleep-ts-copilot) | [cdk-sleep-ts-kiro](https://github.com/obstreperous-ai/cdk-sleep-ts-kiro) | [cdk-sleep-ts-qdev](https://github.com/obstreperous-ai/cdk-sleep-ts-qdev) |
| **Java** | [cdk-sleep-java-copilot](https://github.com/obstreperous-ai/cdk-sleep-java-copilot) | [cdk-sleep-java-kiro](https://github.com/obstreperous-ai/cdk-sleep-java-kiro) | [cdk-sleep-java-qdev](https://github.com/obstreperous-ai/cdk-sleep-java-qdev) |
| **C#** | [cdk-sleep-csharp-copilot](https://github.com/obstreperous-ai/cdk-sleep-csharp-copilot) | [cdk-sleep-csharp-kiro](https://github.com/obstreperous-ai/cdk-sleep-csharp-kiro) | [cdk-sleep-csharp-qdev](https://github.com/obstreperous-ai/cdk-sleep-csharp-qdev) |
| **Go** | [cdk-sleep-go-copilot](https://github.com/obstreperous-ai/cdk-sleep-go-copilot) | [cdk-sleep-go-kiro](https://github.com/obstreperous-ai/cdk-sleep-go-kiro) | [cdk-sleep-go-qdev](https://github.com/obstreperous-ai/cdk-sleep-go-qdev) |

### 2. SQL Loader Grid (`sql-loader`)
A 6-stack matrix comparing containerised CLI/service implementations for running SQL load scripts across compiled, JVM, and scripting runtimes.

| Repository | Stack |
|---|---|
| [sql-loader-rust](https://github.com/obstreperous-ai/sql-loader-rust) | Rust |
| [sql-loader-go](https://github.com/obstreperous-ai/sql-loader-go) | Go |
| [sql-loader-java-spring](https://github.com/obstreperous-ai/sql-loader-java-spring) | Java / Spring |
| [sql-loader-kotlin-spring](https://github.com/obstreperous-ai/sql-loader-kotlin-spring) | Kotlin / Spring |
| [sql-loader-node](https://github.com/obstreperous-ai/sql-loader-node) | Node.js |
| [sql-loader-python](https://github.com/obstreperous-ai/sql-loader-python) | Python |

### 3. Password Saver Grid (Desktop UI & Local Security)
A 4-stack matrix probing two domains generally assumed to require close human supervision—reactive desktop UI and local security invariants.

| Repository | Stack |
|---|---|
| [rust-slint-password-saver](https://github.com/obstreperous-ai/rust-slint-password-saver) | Rust / Slint |
| [dart-flutter-password-saver](https://github.com/obstreperous-ai/dart-flutter-password-saver) | Dart / Flutter |
| [python-pyqt-password-saver](https://github.com/obstreperous-ai/python-pyqt-password-saver) | Python / PyQt |
| [java-javafx-password-saver](https://github.com/obstreperous-ai/java-javafx-password-saver) | Java / JavaFX |

---

## Forks & Private Work

* **Forked repositories** under this account are baseline tutorial and reference materials used to track common ecosystem defaults, not active forks.
* **Further investigations**—including comparative evaluation logs and ongoing work on maintaining pipeline alignment and coherence—are held privately.


---
*Profile manifest composed collaboratively with Gemini from repository inventory and experimental notes.*
