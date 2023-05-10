# sys-auditor

A robust framework for assessing and validating application pipelines, security authorizations, and system-level interactions using behavioral testing protocols.

sys-auditor provides a sophisticated analytical tool designed to monitor, evaluate, and validate the security, operational flows, and system calls of software environments. It operates by leveraging behavioral testing protocols to ensure that applications adhere to defined security policies and operational norms.

## Features

*   **Pipeline Validation:** Assess and validate entire application pipelines and workflow execution integrity.
*   **Security Authorization Audit:** Audit security authorizations across systems and application hubs.
*   **System Interaction Monitoring:** Analyze low-level interactions by tracking system calls (e.g., Linux syscalls) and resource usage.
*   **Behavioral Testing:** Employ behavioral testing protocols to validate the observable behaviors of services.
*   **Configuration Driven:** Utilize structured configuration files (TOML) to define rules, module settings, and manifest details for deep auditing.
*   **Notification System:** Provide real-time feedback and notifications regarding audit results and deviations.
*   **Security Deep Dive:** Implement advanced scanning capabilities for authorization design, embedded assets, and data models.
*   **Tool Integration:** Facilitate interaction with external data sources and configuration systems (e.g., OLLAMA).

## Installation

### Prerequisites

This framework is implemented primarily in Go and relies on specified configuration files.

*   Go programming language (Version X.Y or later)
*   Required dependencies (to be defined in internal configuration modules)

### Setup Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/themegafartingpoopman/sys-auditor.git
    cd sys-auditor
    ```

2.  **Configuration Setup:**
    The system requires configuration across multiple TOML files to define rules, environment parameters, and auditing manifests. Review and populate the following files based on your target system:
    *   `supabase_config.toml`: System and resource baseline configurations.
    *   `module_config.toml`: Module-specific settings and operational constraints.
    *   `rules_manifest.toml`: Definitions for the rules used in behavioral assessment.

3.  **Build and Run:**
    Compile the source code to build the auditor executable.

    ```bash
    go build .
    ./sys-auditor [command_options]
    ```

## Usage

The framework is used primarily by defining rules and policies in the TOML manifest files and then executing the central `evaluator` to assess the operational state.

*   **Defining Rules:** Utilize `rules_manifest.toml` and `module_config.toml` to establish the desired behavioral and security specifications for the target application environment.
*   **Pipeline Assessment:** Use `pipeline_test.go` logic to execute tests against defined pipelines, comparing the actual system behavior against the prescribed rules.
*   **Authorization Audit:** Run the `hub_security_audit.go` module to review authorization schemes defined in external scopes and internal structure validation.
*   **System Analysis:** Implement `syscall_linux.go` and related modules to track and evaluate system-level interactions during a running process.
*   **Notification & Reporting:** Audit results, deviations, and findings are processed and reported via the notification module (`ntfy_notification.go`).

## Project Structure

The codebase is structured around core behavioral analysis and orchestration modules:

*   **`src/`**: Contains the core logic, assessment engines, utility functions, data models, and specific audit checks (`evaluator.go`, `rest.go`, `syscall_linux.go`, `hub_security_audit.go`, `app_reconciler.go`, etc.).
*   **Config Files (`.toml`)**: Manages system-level constraints and auditing metadata.