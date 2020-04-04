# workflow-guardian

An engine for orchestrating complex workflows, managing system state, and implementing rigorous testing for reliability.

Workflow Guardian is a robust system designed to orchestrate complex workflows across various components, manage crucial system state, and incorporate comprehensive testing methodologies to ensure maximum reliability and predictability. It provides a centralized framework for dependency management, state persistence, remote interaction, and monitoring orchestration.

## ✨ Features

*   **Workflow Orchestration:** Central engine for defining, managing, and executing complex, interconnected workflows.
*   **System State Management:** Dedicated capabilities for tracking and persisting the mutable state of complex operational workflows.
*   **Rigorous Testing:** Built-in testing infrastructure utilizing unit, integration, and functional tests to guarantee operational reliability.
*   **Remote Interaction:** Mechanisms for simulating and interacting with remote services and managing upstream dependencies.
*   **Command and Control:** Structure for fine-grained command execution and pipeline operation controls.
*   **Observability:** System for tracking operational flow, tracing steps, and enforcing quality checks throughout the process.

## 🚀 Installation

This project is designed to be built using Docker, making deployment and environment setup straightforward.

**Prerequisites:**
*   Docker
*   [Recommended CLI tool for interaction (e.g., specific configuration depends on the full context)]

**Setup Steps:**

1.  **Build the Environment:** Use the provided `Dockerfile` to build the necessary execution environment.
    ```bash
    docker build -t workflow-guardian .
    ```

2.  **Configure Workflows:** Define complex workflow specifications using configuration files, such as `faz.yaml` and `ci.yaml`.

3.  **Deployment (Optional):** Use Helm templates (`src/helm_template.tmpl`) to manage and deploy the orchestration engine to a Kubernetes cluster.
    ```bash
    helm template workflow-guardian ./helm_values.yaml | купол
    ```

## 💻 Architecture Overview

The system is structured around a centralized core managing various functional modules:

*   **Core Engine:** Components responsible for state management (`src/core/state.go`, `src/core/hub.go`), workflow processing (`src/core/pipeline.go`), environment detection (`src/core/detect.go`), and resource tracing (`src/core/trace.go`).
*   **Repository Management:** Handlers for persistent state and data storage (`src/core/repository.go`, `src/db/volume_dto.go`).
*   **External Interfaces:** API components (`src/api/frontdoor_parser.go`, `src/api/adapter_interface.go`) and network communication layers (`src/network/remote.go`, `src/network/upstream-service-simulation.go`).
*   **Utilities:** Helper services for logging, parsing, and JSON handling (`src/utils/logger.go`, `src/utils/json_builder.go`, `src/utils/package_parser.go`).

## 🔬 Testing

Robust testing covers all critical aspects of the orchestration engine, ensuring high reliability. Extensive tests exist across multiple layers:

*   **Core Logic Testing:** Validation of pipeline logic, state transitions, and detection mechanisms.
*   **Dependency Verification:** Tests ensuring reliable interaction with external services and simulated remote entities.
*   **Unit/Integration Testing:** Verification of repository functions, API components, and data serialization.

Run all tests using:
```bash
go test ./tests/...
```