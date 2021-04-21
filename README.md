# sys-fabric

**A comprehensive framework for testing, validating, and managing dynamic runtime states within a system architecture.**

`sys-fabric` provides a highly structured and tested framework designed to govern the lifecycle, validation, and evolution of dynamic states in complex systems. It focuses on managing real-time data flow, structural evolution, and system configuration governance, ensuring system integrity through rigorous testing and state management protocols.

## Features

*   **Dynamic State Management:** Core components designed to track and manage complex, frequently changing runtime states (e.g., game state, motion protocols).
*   **Runtime Validation:** A comprehensive testing suite focused on validating state changes, budget adherence, data persistence integrity, and system configuration rules.
*   **System Architecture Modeling:** Facilitates the modeling and execution of system behavior through modules focused on load distribution and architecture (Ladon architecture).
*   **Configuration Governance:** Management of system rules and configurations via TOML-based manifests and configurable system parameters.
*   **Data Persistence Integration:** Seamless interaction with storage systems, notably utilizing database adapters for persistence layer management.
*   **Asynchronous Processing:** Mechanisms for handling data streams and trigger events (stream processing, cron triggers).
*   **Agent Communication Testing:** Built-in capabilities for testing interactions and consistency across distributed system agents (cross-agent testing).

## Architecture Overview

The `sys-fabric` framework is built on distinct functional layers, enabling fine-grained control over state flow, persistence, and testing methodologies.

### Core Management Modules

These modules form the heart of the system, handling the state execution and structural logic:

*   **`core/runtime_manager.py`**: Manages and orchestrates the dynamic runtime states of the system.
*   **`core/game_state_manager.py`**: Handles the intricate management of specific state entities within the architecture.
*   **`core/stream_processor.py`**: Manages and processes incoming real-time data streams.
*   **`core/motion_protocol.py`**: Defines and governs the protocols for movement and interaction defined by the system.
*   **`core/ladon_architecture.py`**: Encapsulates the architectural patterns and structure applied across the framework.
*   **`core/lockdiff.py`**: Implements logic for determining and managing state differences and locking mechanisms.

### Data & Interface Layers

These layers manage external data interaction and system boundaries:

*   **`src/db/postgres_adapter.py`**: Handles interfacing and persistence operations with PostgreSQL databases.
*   **`src/api/gdb_api.py`**: Provides the main gateway for system interaction and data retrieval.
*   **`utils/*.py`**: Utility modules providing essential services for I/O operations, data retrieval, JSON handling, and system administration tasks (e.g., cron triggers, user data initializers).

## Setup and Installation

### Prerequisites

*   Python 3.x
*   Basic knowledge of manifest files and TOML configuration.

### Installation

Due to the nature of this repository, no external dependency installation (e.g., `pip install`) is required beyond the system runtime environment.

1.  Clone the repository:
    ```bash
    git clone https://github.com/mohakim1928/sys-fabric.git
    cd sys-fabric
    ```

2.  Ensure your environment meets necessary runtime conditions. Configuration details are defined within `rules_manifest.toml`.

### Running Tests

The framework includes extensive test coverage. State checks and validation rules can be activated via the test suite:

```bash
# Example: Running tests for all documented states
python -m unittest discover tests
```

### Framework Initialization

To utilize the dynamic state management and architectural tools, import core objects from `src/core/`.

## Usage Example

To initiate the runtime system and manage dynamic state, a user would interact with the core runtime manager and schema tools:

```python
from src.core.runtime_manager import RuntimeManager
from src.core.game_state_manager import GameStateManager
from src.db.postgres_adapter import PostgresAdapter

# Initialize required adapters and managers
adapter = PostgresAdapter(...)
manager = RuntimeManager(config=...)
state_manager = GameStateManager(manager=manager, data_repo=adapter)

# Step 1: Read system configuration rules
rules = load_manifest('rules_manifest.toml')

# Step 2: Initialize and validate runtime state based on rules
result = manager.validate_runtime_state(current_state=..., rules=rules)

# Step 3: Process a dynamic event stream
stream = fetch_data_stream()
processed_data = manager.process_stream(stream, state_manager.get_current_state())

print(f"Runtime operation resulted in status: {result}")
print(f"Stream processing output size: {len(processed_data)}")
```