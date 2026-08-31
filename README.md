# CogniCode Autonomous IDE 💻🤖

![Live Demo](https://img.shields.io/badge/Live_Demo-Interactive_Agent_IDE-emerald.svg)
![SWE-Bench](https://img.shields.io/badge/SWE--Bench_Lite-48.6%25_Resolved-purple.svg)
![Architecture](https://img.shields.io/badge/Execution-Docker_%2B_gVisor_Sandboxes-blue.svg)

**CogniCode** is an open-source, autonomous AI software engineering agent capable of decomposing complex software requirements, writing unit-tested code, executing terminal commands, fixing regressions, and deploying microservices inside secure sandboxes.

---

## 🌐 Live Interactive Demo
👉 **[Launch CogniCode Web IDE Demo](https://tareq0001.github.io/CogniCode-Autonomous-IDE/)**

---

## 🏛 System Architecture

```mermaid
graph TD
    A[User Feature Request / Bug Ticket] --> B[Task Graph Decomposer: DSPy]
    B --> C[Workspace AST & Dependency Indexer]
    C --> D[Autonomous Code Synthesis Loop: Claude 3.5 Sonnet]
    D --> E[Isolated Sandbox Runtime: gVisor / Docker]
    E --> F[Automated Test Runner & Regresion Checker]
    F -->|Tests Pass| G[Atomic Git Pull Request]
    F -->|Tests Fail| D
```

### Key Highlights
- **Automated Root-Cause Diagnosis:** Parses stack traces and inspects AST call graphs to pinpoint exact defect lines.
- **Sub-Second Execution Feedback:** Ephemeral micro-containers test generated diffs before committing.
- **Tree-of-Thought Code Synthesis:** Evaluates multiple code architecture paths concurrently.

---

## 🛠 Tech Stack
- **Agent Intelligence:** Python 3.12, DSPy, LangGraph, Anthropic API
- **Execution & Security:** Docker, gVisor, WebSockets, Monaco Editor
- **Frontend Demo:** Single-Page Web IDE with syntax highlighting & simulated terminal
