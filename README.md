# logic-vault

A comprehensive system integrating cryptographic key management, spatial simulation, and rule-based inference designed for secure data handling and controlled runtime execution.

logic-vault provides a unified framework for managing sensitive data within geometrically simulated environments, using sophisticated rule engines and secure key structures to ensure integrity and controlled access during data processing.

## Features

*   **Cryptographic Key Management:** Handles secure storage, caching (JWKS), and backend operations for cryptographic keys, securing all managed data.
*   **Spatial Simulation:** Implements modules for spatial simulation (`cubeshim`, `cagra_index`) allowing data analysis and relationship testing in a geometric context.
*   **Rule-Based Inference:** Features a dynamic rule implementation engine for deriving conclusions and enforcing policies based on analyzed data.
*   **Data and Schema Handling:** Includes modules for parsing schemas, classifying data types, and performing structured data extraction.
*   **Runtime Execution and Control:** Facilitates runtime execution mechanisms (`shell_runner`) and diagnostic reporting to allow for transparent processing and verification.
*   **Security and Diagnostics:** Incorporates tools for file extraction verification, differential report generation (`diff_report`), and runtime behavior classification.

## Setup Instructions

This project requires a Rust environment.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/joshyzhangy198/logic-vault.git
    cd logic-vault
    ```

2.  **Build the project:**
    Use Cargo to build the binaries and tests.
    ```bash
    cargo build
    ```

3.  **Run Tests:**
    Tests are integrated within the project structure and can be executed via cargo:
    ```bash
    cargo test
    ```

4.  **Setup Guide Review:**
    For detailed system configuration and dependency management, refer to the dedicated setup guide.
    (Details are found in `setup_guide.txt`)

## Getting Started

### Development

The core logic is implemented across modules (`src/`). To compile or build the final logic, run:
```bash
cargo build --release
```

## Architecture Overview

The system is structured around interconnected logic units:

*   **`src/keychain_backend.rs` / `src/jwks_cache.rs`:** Manages the cryptographic assets and key access.
*   **`src/cubeshim.rs` / `src/cagra_index.rs`:** Deals with the spatial and geometric simulation of the data.
*   **`src/rule_implementation.rs`:** The engine that processes spatial and extracted data to infer results.
*   **`src/main_logic.rs`:** Orchestrates the workflow between key management, simulation, and inference.

This framework combines strict security protocols with dynamic computational capabilities, ensuring data can be handled securely within a simulated, rule-governed environment.